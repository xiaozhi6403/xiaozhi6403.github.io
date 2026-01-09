# EtaTick Premium Membership Backend

This document describes a reference AWS implementation for managing EtaTick' in-app purchase subscriptions across iOS App Store and Google Play.

## DynamoDB Table Design

Create a table named `etatick_memberships` with the following schema:

| Field | Type | Notes |
| --- | --- | --- |
| `userId` | **Partition key (PK)**, `String` | Cognito user ID (`AuthService().realUserId`) |
| `platform` | `String` | `ios` or `android` |
| `productId` | `String` | Store product identifier (`etatick_premium_monthly`, `etatick_premium_annual`, …) |
| `purchaseToken` | `String` | Store verification token / receipt |
| `transactionId` | `String` | Store transaction/order identifier |
| `status` | `String` | `active`, `expired`, `cancelled` |
| `expiry` | `String (ISO-8601)` | Subscription expiry timestamp in UTC |
| `lastVerifiedAt` | `String (ISO-8601)` | Last time verification succeeded |
| `createdAt` | `String (ISO-8601)` | First purchase timestamp |
| `updatedAt` | `String (ISO-8601)` | Last update timestamp |
| `rawReceipt` | `String` | Optional: encrypted raw receipt for auditing |

Recommended GSIs:

* `purchaseToken-index` (PK: `purchaseToken`) — prevents duplicate processing.
* `status-index` (PK: `status`, SK: `expiry`) — supports scheduled cleanup or cohort analysis.

## API Gateway Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET /membership/status` | Returns membership status & expiry for the authenticated user. |
| `POST /membership/verify` | Validates a purchase receipt/token, updates DynamoDB, and returns updated status. |
| `POST /membership/check` *(Lambda only)* | Internal utility for scheduled validation / webhook triggers. |

All endpoints require Cognito-authorized JWT in the `Authorization` header.

## Lambda Handlers (Node.js 18)

Install dependencies:

```bash
npm install aws-sdk axios google-auth-library @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
```

### `verifyPurchase.js`

```javascript
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, PutCommand, UpdateCommand, GetCommand } from '@aws-sdk/lib-dynamodb';
import { OAuth2Client } from 'google-auth-library';
import axios from 'axios';

const TABLE_NAME = process.env.MEMBERSHIP_TABLE;
const APPLE_SHARED_SECRET = process.env.APPLE_SHARED_SECRET;
const GOOGLE_SERVICE_ACCOUNT = JSON.parse(process.env.GOOGLE_SERVICE_ACCOUNT_JSON);

const ddb = DynamoDBDocumentClient.from(new DynamoDBClient({}));
const googleClient = new OAuth2Client();

export const handler = async (event) => {
  const claims = event.requestContext?.authorizer?.claims;
  if (!claims?.sub) {
    return response(401, { success: false, message: 'Unauthorized' });
  }

  const body = JSON.parse(event.body ?? '{}');
  const { productId, purchaseId, verificationData, platform, restored = false } = body;
  if (!productId || !verificationData?.serverVerificationData || !platform) {
    return response(400, { success: false, message: 'Invalid payload' });
  }

  try {
    const userId = claims.sub;
    let receiptInfo;

    if (platform === 'ios') {
      receiptInfo = await verifyAppleReceipt(verificationData.serverVerificationData);
    } else if (platform === 'android') {
      receiptInfo = await verifyGoogleReceipt(productId, verificationData.serverVerificationData);
    } else {
      throw new Error(`Unsupported platform: ${platform}`);
    }

    const { expiryDate, status } = receiptInfo;
    await upsertMembership({
      userId,
      platform,
      productId,
      purchaseToken: verificationData.serverVerificationData,
      transactionId: purchaseId,
      expiry: expiryDate,
      status,
    });

    return response(200, {
      success: true,
      membership: {
        userId,
        productId,
        platform,
        expiry: expiryDate,
        status,
        restored,
      },
    });
  } catch (error) {
    console.error('verifyPurchase error', error);
    return response(500, { success: false, message: error.message });
  }
};

async function verifyAppleReceipt(base64Receipt) {
  const url = 'https://buy.itunes.apple.com/verifyReceipt';
  const payload = {
    'receipt-data': base64Receipt,
    password: APPLE_SHARED_SECRET,
    'exclude-old-transactions': true,
  };
  const { data } = await axios.post(url, payload);
  if (data.status !== 0) {
    throw new Error(`Apple verification failed: code ${data.status}`);
  }
  const latest = data.latest_receipt_info?.[0];
  if (!latest) throw new Error('No active receipt');
  return {
    expiryDate: new Date(parseInt(latest.expires_date_ms, 10)).toISOString(),
    status: 'active',
  };
}

async function verifyGoogleReceipt(productId, purchaseToken) {
  const auth = await googleClient.fromJSON(GOOGLE_SERVICE_ACCOUNT);
  auth.scopes = ['https://www.googleapis.com/auth/androidpublisher'];
  const accessToken = await auth.getAccessToken();

  const packageName = process.env.ANDROID_PACKAGE_NAME;
  const url = `https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${packageName}/purchases/subscriptions/${productId}/tokens/${purchaseToken}`;
  const { data } = await axios.get(url, {
    headers: { Authorization: `Bearer ${accessToken.token}` },
  });

  const expiryDate = new Date(parseInt(data.expiryTimeMillis, 10)).toISOString();
  const statusMap = { 0: 'pending', 1: 'active', 2: 'cancelled' };
  return {
    expiryDate,
    status: statusMap[data.paymentState ?? 1] ?? 'active',
  };
}

async function upsertMembership(record) {
  const now = new Date().toISOString();
  await ddb.send(
    new PutCommand({
      TableName: TABLE_NAME,
      Item: {
        userId: record.userId,
        platform: record.platform,
        productId: record.productId,
        purchaseToken: record.purchaseToken,
        transactionId: record.transactionId,
        status: record.status,
        expiry: record.expiry,
        lastVerifiedAt: now,
        updatedAt: now,
        createdAt: now,
      },
      ConditionExpression: 'attribute_not_exists(purchaseToken) OR purchaseToken = :token',
      ExpressionAttributeValues: {
        ':token': record.purchaseToken,
      },
    }),
  );
}

const response = (statusCode, body) => ({
  statusCode,
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(body),
});
```

### `getMembershipStatus.js`

```javascript
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, QueryCommand } from '@aws-sdk/lib-dynamodb';

const TABLE_NAME = process.env.MEMBERSHIP_TABLE;
const ddb = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async (event) => {
  const claims = event.requestContext?.authorizer?.claims;
  if (!claims?.sub) {
    return response(401, { isMember: false, membership: null });
  }
  const userId = claims.sub;

  const result = await ddb.send(
    new QueryCommand({
      TableName: TABLE_NAME,
      KeyConditionExpression: 'userId = :userId',
      ExpressionAttributeValues: {
        ':userId': userId,
      },
      ScanIndexForward: false,
    }),
  );

  const latest = result.Items?.sort(
    (a, b) => new Date(b.expiry).getTime() - new Date(a.expiry).getTime(),
  )[0];

  if (!latest) {
    return response(200, { isMember: false, membership: null });
  }
  const isActive = new Date(latest.expiry) > new Date();

  return response(200, {
    isMember: isActive,
    membership: {
      userId,
      productId: latest.productId,
      platform: latest.platform,
      expiry: latest.expiry,
      status: latest.status,
    },
  });
};

const response = (statusCode, body) => ({
  statusCode,
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(body),
});
```

### `checkMembership.js`

This Lambda can run on a schedule (e.g., daily) to mark expired memberships and trigger notifications.

```javascript
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, ScanCommand, UpdateCommand } from '@aws-sdk/lib-dynamodb';

const TABLE_NAME = process.env.MEMBERSHIP_TABLE;
const ddb = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async () => {
  const now = new Date();
  const scan = await ddb.send(
    new ScanCommand({
      TableName: TABLE_NAME,
      FilterExpression: '#status = :active AND #expiry < :now',
      ExpressionAttributeNames: {
        '#status': 'status',
        '#expiry': 'expiry',
      },
      ExpressionAttributeValues: {
        ':active': 'active',
        ':now': now.toISOString(),
      },
    }),
  );

  const updates = scan.Items?.map((item) =>
    ddb.send(
      new UpdateCommand({
        TableName: TABLE_NAME,
        Key: {
          userId: item.userId,
          platform: item.platform,
        },
        UpdateExpression: 'SET #status = :expired, updatedAt = :now',
        ExpressionAttributeNames: { '#status': 'status' },
        ExpressionAttributeValues: {
          ':expired': 'expired',
          ':now': now.toISOString(),
        },
      }),
    ),
  );

  await Promise.all(updates ?? []);
  return { success: true, processed: updates?.length ?? 0 };
};
```

## Infrastructure Notes

1. **Security**: Store the Apple shared secret and Google service account JSON in AWS Secrets Manager. Load them via Lambda environment variables.
2. **Idempotency**: Guard against duplicate receipts using a `purchaseToken` GSI or condition expression.
3. **Receipts**: Do not store plaintext receipts indefinitely. Consider encrypting with KMS or storing only hashed tokens.
4. **Webhooks**: Apple and Google both support server notifications. Connect them to the `checkMembership` Lambda (via API Gateway or EventBridge) to react faster to renewals and cancellations.
5. **Clock Skew**: When comparing expiry times on device, always respect server results. The client should refresh after purchases/restores.
6. **Testing**: Use sandbox environments and test users for end-to-end verification before going live.

With the backend in place, configuring the API Gateway base URL in `AWSConfig.membershipApiBase` allows the Flutter app to validate and manage subscriptions. Update IAM roles so the Lambda function can read/write the DynamoDB table and (for Android) access the Android Publisher API.

