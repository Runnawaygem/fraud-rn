# React Native: Step-up face check

Asks for a face check only when a login or payment looks risky. This is the React Native version, written in TypeScript.

Risk rules run on the backend. The capture page opens only when they fire.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Feel free to copy any of this into your own project.
