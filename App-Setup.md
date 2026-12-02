# App setup

Expo SDK 58 (React Native + TypeScript, Expo Router) for iOS, Android, and web.

```bash
cd app
cp .env.example .env                        # set EXPO_PUBLIC_API_URL
npm install
npx expo start                              # press w for web, or scan the QR code with Expo Go
```

Screens live in `app/src/app/` (Expo Router), and the API client is `app/src/lib/api.ts`.
See also [[Testing on a Phone]], [[Donate Button]], and [[Publishing]].
