# Scholera — Modules & Announcements Prototype

A light-theme React + Vite prototype for the Scholera UI/UX take-home assignment.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Included workflows

- Switch between Professor and Student views.
- Professor: browse 15 modules / 120 sample materials, create a draft module, select files, view upload progress, retry a failed upload, and publish a module.
- Student: search all published course materials, filter by file type, and see the original week/module context.
- Professor: compose an announcement, review the 200-recipient audience, confirm and publish; observe sending progress and a delivery summary.
- Student: read the announcement feed and pinned notices.
- Responsive mobile layout and light theme only.
- Course data, new modules, upload metadata and announcements persist in browser localStorage across refreshes.

## Demo notes / intentional cuts

This is a working front-end prototype, not a production LMS backend. Selected file names and metadata are saved; binary files are not uploaded to a server. Upload progress and announcement delivery are simulated. A filename containing `fail` triggers the recoverable upload-failure state. Announcement delivery simulates 198 delivered and 2 failed out of 200, so the UI can demonstrate a realistic exception state.

Not built: authentication, university identity management, real cloud file storage, real email/SMS delivery, background queue infrastructure, grades, assignments, discussion forums and analytics. For a production build, replace localStorage with authenticated REST APIs, object storage, and a background notification queue. At 300+ recipients, show aggregate progress and a failed-recipient retry path rather than streaming hundreds of rows into the UI.

## Suggested deployment

Import this folder into GitHub, then import the repository into Vercel. Build command: `npm run build`; output directory: `dist`.
