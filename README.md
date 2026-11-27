# Samuhik Vivah 💍

Event management PWA for the Samuhik Vivah Samaroh on 20 December 2026.
Built for a venue with limited internet, so it keeps working offline and syncs later.

## Features
- Committee registers and confirms couples
- QR entry pass and check-in, with an offline queue
- Gift tracking per couple
- Volunteer attendance by team
- Public guest page with countdown, schedule and couple slots

## Roles
- **Committee:** full access
- **Volunteer:** check-in, couple list, own shift
- **Public:** guest page only, no login

## Tech stack
React, Vite, TypeScript, Tailwind CSS, Firebase (Hosting, Auth, Firestore), vite-plugin-pwa

## Development
npm install
npm run dev

## Deploy
Pushing to `main` deploys to Firebase Hosting through GitHub Actions.

## Data and privacy
No real personal data is stored in this repo. Couple details are entered through the app and kept in Firestore.
