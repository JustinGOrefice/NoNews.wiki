# Testing on a phone

Install **Expo Go** from the App Store or Play Store. The phone must reach both the Expo dev
server and the backend:

- Start the API with `uv run nonews serve --host 0.0.0.0`. By default it only accepts
  connections from this computer.
- Set `EXPO_PUBLIC_API_URL` to your computer's LAN IP (e.g. `http://192.168.1.20:8000`).
- WSL2 hides its ports from your network by default. Either enable mirrored networking
  (add `networkingMode=mirrored` under `[wsl2]` in `%UserProfile%\.wslconfig`, then run
  `wsl --shutdown`), or start Expo with `npx expo start --tunnel`. The tunnel only covers the
  Expo dev server, so the backend still needs to be reachable.

Expo Go only includes its bundled native modules. After adding a library with native code, you
need a development build: `npx expo run:ios|android` locally, or `eas build --profile development`.

## Testing the daily digest

The daily digest (About tab) is a local notification, which works in Expo Go. The new icon,
splash screen and status-bar icon don't: they appear only in a development or store build.
To check the reminder without waiting for a full day, temporarily add a time a minute or two ahead to
`DIGEST_TIMES` in `app/src/lib/digest.ts`, pick it, and leave the app. On Android the time is
approximate and can be a few minutes late. There's no digest on web.
