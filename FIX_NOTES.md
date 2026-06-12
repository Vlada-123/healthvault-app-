# HealthVault APK fix — server URL (localhost) crash

## Problem
The released APK (`healthvault-app-v1_0_10.apk`) crashes / fails on startup on real
devices. Root cause: the embedded Expo config had the server origin disabled:

```
extra.router.origin = false
```

With `origin = false`, Expo's fetch layer does **not** set up a base server URL
(`window.location` is not initialized), so every relative API call (e.g.
`/api/auth/session`, `/api/auth/me`, `/api/oauth/mobile`) resolves against the
local dev server (`http://localhost:8081`) instead of the production backend.
On a device there is no localhost server, which breaks the app at launch.

The production backend baked into the JS bundle is:

```
https://healthvault-pexusuzy.manus.space
```

## Fix
Set the origin to the production server in the embedded config that
`expo-constants` reads at runtime (`assets/app.config`):

```diff
- "router":{"origin":false}
+ "router":{"origin":"https://healthvault-pexusuzy.manus.space"}
```

This value is read at runtime by Expo's fetch origin resolution
(`getOrigin()` -> `Constants.expoConfig.extra.router.origin`), so changing the
embedded `app.config` is sufficient — no other code changes are required.

## How the fixed APK was produced
1. Replaced `assets/app.config` inside the APK with the corrected `origin`.
2. Re-aligned the archive (`zipalign -p 4`), preserving the page-aligned,
   uncompressed native libraries (`extractNativeLibs=false`, unchanged).
3. Re-signed with a new release keystore (APK Signature Scheme v1+v2+v3).

Everything else (DEX, native libraries, resources) is byte-for-byte identical to
the original build.

## Output
- `healthvault-app-v1_0_10-fixed.apk` — installable on any device (sideload).

## Signing note (Google Play)
The fixed APK is signed with a newly generated self-signed key (the original was
signed by "CN=Manus App", whose private key is not available). For sideloading
this is fine. For Google Play, use **Play App Signing** (upload this build as your
upload key), or keep using this same key for all future updates — Google Play does
not allow changing the signing key of an already-published app.
