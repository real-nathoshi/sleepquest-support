# SleepQuest Support Website

This folder contains the support website and privacy policy for SleepQuest, required for App Store submission.

## Files
- `index.html` - Main support page with FAQ and contact info
- `privacy.html` - Privacy policy (required for App Store)
- `styles.css` - Dark theme stylesheet matching the app

## Publishing to GitHub Pages

### Option 1: Quick Setup (Recommended)
1. Push this repository to GitHub (if not already done)
2. Go to your repository on GitHub
3. Click **Settings** → **Pages** (in left sidebar)
4. Under "Source", select:
   - **Branch:** main
   - **Folder:** /docs
5. Click **Save**
6. Wait 1-2 minutes for deployment
7. Your site will be live at: `https://[your-username].github.io/SleepQuest/`

### Option 2: Custom Domain (Optional)
If you own a domain (e.g., sleepquest.app):
1. Follow Option 1 first
2. In GitHub Pages settings, add your custom domain
3. Configure DNS with your domain provider:
   - Add CNAME record pointing to `[your-username].github.io`
4. Enable "Enforce HTTPS" in GitHub Pages settings

## URLs for App Store Connect

Once published, you'll need these URLs for your App Store submission:

- **Privacy Policy URL:** `https://[your-username].github.io/SleepQuest/privacy.html`
- **Support URL:** `https://[your-username].github.io/SleepQuest/`

Replace `[your-username]` with your actual GitHub username.

## Testing Locally

To test the website on your computer before publishing:

1. Open `index.html` in your web browser
2. Navigation should work between pages
3. Verify all content displays correctly
4. Check mobile responsiveness (use browser dev tools)

## Customization

You can edit these files anytime:

- **Change email addresses:** Search for `@sleepquest.app` and replace with your actual email
- **Update content:** Edit the HTML files directly
- **Modify styling:** Update `styles.css` to change colors, fonts, etc.

## Notes

- All files are static HTML/CSS (no backend required)
- Website is fully responsive (works on all devices)
- Dark theme matches the app's design (#06000B background, #9D4EDD primary)
- No tracking or analytics included (privacy-focused)
- GitHub Pages is free and includes HTTPS automatically
