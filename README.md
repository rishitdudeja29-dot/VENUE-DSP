# VENUE DSP PLAYER

A static, browser-based Spotify Premium controller for an iPhone in landscape. Audio still plays from the Spotify app/device; connect the iPhone to the car DSP by Bluetooth or AUX.

## Deploy to Vercel
1. Upload this folder to a GitHub repository (or deploy with Vercel CLI).
2. In Vercel, choose **Add New → Project**, import the repository, and deploy. No build command is needed; output directory is the project root.
3. After deployment, copy the production URL, e.g. `https://your-project.vercel.app/`.
4. In Spotify Developer Dashboard → your app → Settings, add that exact URL with a trailing slash as a Redirect URI: `https://your-project.vercel.app/`
5. Save. Open the deployed URL in Safari and tap **CONNECT SPOTIFY**.
6. Approve the requested permissions. Open Spotify on the iPhone, start playback, return to the dashboard and tap Refresh Player.

## Important
- The Client ID is public and is embedded in `app.js`; never add a Client Secret.
- Spotify's current development-mode access restrictions may require the account to be added as an allowed user in the app's User Management, and app access depends on the app's assigned tier.
- The Spotify account needs Premium for playback control endpoints.
- Spotify playback must already be active on a Spotify Connect device. For this setup, play audio in Spotify on the iPhone and send sound to the DSP over Bluetooth/AUX.
- Spotify may not allow volume changes for the iPhone playback device; use the DSP/head-unit volume.
- Use only while parked; don't interact with the dashboard while driving.
