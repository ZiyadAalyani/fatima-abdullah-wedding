# Fatima & Abdullah — Interactive Nikah Invitation

A responsive, animated wedding invitation for **Saturday, 20 February 2027 at 6:30 PM onwards**. The opening key-and-door experience is preserved, followed by a scroll-led invitation with soft falling petals, a rose-petal button, a live countdown, an event timeline, duas, separate RSVP and wishes forms, and Wedora Studio contact details.

## Running Locally on Windows

1. Install **Node.js 18 or newer** from https://nodejs.org/ if it is not installed.
2. Double-click `START_NIKAH.bat`.
3. Open **http://localhost:3000** in your browser if it does not open automatically.
4. When finished, double-click `STOP_NIKAH.bat` to stop the local background server.

### Manual Command Line Launch

```bat
node local-server.js
```
Then visit **http://localhost:3000**.
Local RSVPs and wishes are saved to `data.json`.
The local admin page is at **http://localhost:3000/admin** (default key: `change-me`).

## Deploying to Vercel

Follow the step-by-step instructions in [VERCEL_SETUP.md](VERCEL_SETUP.md) to connect your free Neon PostgreSQL database and deploy to Vercel.

## Main Details

- **Bride**: Fatima Qureshi
- **Groom**: Abdullah Siddiqui
- **Date**: Saturday, 20 February 2027
- **Countdown target**: 20 February 2027, 6:30 PM India time; changes to “Alhamdulillah, Married!” when the target is reached
- **Venue**: Al-Noor Banquet Hall, Linking Road, Bandra (W), Mumbai 400 050, Maharashtra
- **Instagram**: https://www.instagram.com/ziyad_aalyani/
- **Email**: wedorastudio.byziyad@gmail.com

## Files for GitHub / Vercel

- `.gitignore` keeps `node_modules`, `.env` and local `data.json` out of Git.
- `.env.example` lists the environment variables (`ADMIN_KEY`, `DATABASE_URL`).
- `GIT_PUSH.md` has the commands to push this project to GitHub.
- Local use needs no `npm install`; only Vercel's database API uses `@neondatabase/serverless`.
