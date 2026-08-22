# Achiever Chrome Extension

Chrome MV3 client (branded **Motivator**) for the Achiever API.

## Description

Sign-in popup, JWT in `chrome.storage`, Firebase Cloud Messaging, native Chrome notifications. Scheduling and profiles live on the website/API, not in this repo.

## Purpose

Receive push from the Achiever API and show them as Chrome notifications. Educational pet project, not production-ready.

## Localhost

Needs Node.js, npm, and a running Achiever API.

1. Set `Routes.host` in `src/artifacts/Route.ts` to your local API (e.g. `http://localhost:<port>`).
2. `npm install`
3. `npm run build` → output in `dist/`
4. Chrome → `chrome://extensions` → Developer mode → **Load unpacked** → select `dist/`

Rebuild after code changes and reload the extension.

## Server

This repo has no server process. For a non-local API:

1. Set `Routes.host` to the production API URL.
2. `npm install && npm run build`
3. Load `dist/` unpacked, or zip `dist/` for the Chrome Web Store.

FCM (Firebase) must already match the backend. Push will not work without a reachable API and valid Firebase config.

## CI/CD

None. No GitHub Actions or other pipelines in this repository.
