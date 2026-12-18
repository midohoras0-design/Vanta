# VANTA – Abasthan Node.js Package

This archive contains the minimal Node.js server setup ready for Abasthan deployment.

## Contents
- `package.json` – Node.js configuration (`npm start` runs `node server.js`)
- `server.js` – Zero-dependency HTTP server listening on `process.env.PORT || 3000` and `0.0.0.0`
- `public/index.html` – Placeholder file (replace with your complete, untruncated VANTA `index.html`)
- `public/assets/README.txt` – Reminder to place extracted images here if replacing inline base64 data

## Deploying on Abasthan
1. Extract `vanta-abasthan.zip`.
2. Replace `public/index.html` with your full, untruncated VANTA `index.html`.
3. Upload the project to Abasthan and set the start command to `npm start`.
