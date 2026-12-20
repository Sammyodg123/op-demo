# GitHub Pages deployment package

This folder contains the built static frontend. Keep `index.html`, `theme.css`, `manifest.webmanifest`, the icon files, and the `assets/` folder together at the repository root.
The interface follows the device appearance setting: dark mode uses the charcoal-and-teal theme, while light mode retains the original light styling.

## Publish with GitHub Pages

1. Create a GitHub repository and upload the contents of this folder to the repository root (not an extra enclosing folder).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and the `/(root)` folder, then save.
5. Wait for the Pages deployment to finish. GitHub will show the site URL in the Pages settings.

The included `.nojekyll` file tells GitHub Pages to serve the built assets directly.

## Important limitations

This is only the built frontend; it is not the original editable source project and does not include a backend server. The app still contains its existing Firebase project configuration, demo/OPay content and payment defaults. The bank-account lookup calls `/api/resolve-bank-account`, which GitHub Pages cannot run by itself. Do not treat this deployment as production-ready until the backend connections, access rules, payment details, and branding are reviewed and changed to your own.
