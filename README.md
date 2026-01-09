# EtaTick Website

This directory contains the official website for EtaTick, deployed via GitHub Pages.

## Setup GitHub Pages

To deploy this website on GitHub Pages:

1. **Push the code to GitHub**
   ```bash
   git add docs/
   git commit -m "Add EtaTick website"
   git push
   ```

2. **Enable GitHub Pages**
   - Go to your GitHub repository settings
   - Navigate to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Choose "main" (or "master") branch
   - Select "/docs" folder
   - Click "Save"

3. **Access your website**
   - Your website will be available at: `https://[your-username].github.io/[repository-name]/`
   - For example: `https://username.github.io/EtaTick/`

## File Structure

- `index.html` - Main homepage
- `privacy.html` - Privacy Policy page
- `terms.html` - User Agreement page
- `features.html` - Features overview page
- `app-ads.txt` - App-ads.txt file for advertising networks

## Custom Domain (Optional)

If you want to use a custom domain:

1. Add a `CNAME` file in the `docs/` directory with your domain name
2. Configure DNS records for your domain to point to GitHub Pages
3. Enable "Enforce HTTPS" in GitHub Pages settings

## Updating the Website

Simply edit the HTML files and push changes to GitHub. GitHub Pages will automatically rebuild the site.
