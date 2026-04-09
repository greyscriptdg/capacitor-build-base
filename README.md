# webview-capacitor-template

> Capacitor 6.x WebView app template used by the **GreyScript App Builder** CI/CD pipeline to generate signed APK, AAB, and IPA files automatically.

---

## What This Repo Does

This is a generic, compliance-ready Capacitor WebView wrapper. When a build is triggered via GitHub Actions:

1. Customer config is injected (app name, bundle ID, website URL, icon)
2. The app is signed with a production keystore (Android) or Apple certificate (iOS)
3. Output files are uploaded to Cloudflare R2
4. A webhook notifies the GreyScript dashboard with download links

---

## 6 Native Features (Required for App Store Approval)

| # | Feature | Why Required |
|---|---------|-------------|
| 1 | **Native Splash Screen** | Apple requires a launch screen for all apps |
| 2 | **Native Bottom Tab Bar** | Demonstrates native navigation patterns |
| 3 | **OneSignal Push Notifications** | Required functionality for app store listing |
| 4 | **Biometric Login** (Face ID / Touch ID) | Security feature required for App Store |
| 5 | **Branded Offline Screen** | Apple rejects apps that show a blank white screen offline |
| 6 | **Deep Link / Universal Link Handling** | Required for proper iOS Universal Link support |

---

## Trigger a Build (GitHub Actions API)

```bash
curl -X POST \
  -H "Authorization: token YOUR_GITHUB_PAT" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/repos/YOUR_USERNAME/webview-capacitor-template/actions/workflows/build.yml/dispatches \
  -d '{
    "ref": "main",
    "inputs": {
      "app_name":        "My Business App",
      "bundle_id":       "com.mybusiness.app",
      "app_url":         "https://mybusiness.com",
      "icon_url":        "https://mybusiness.com/icon.png",
      "job_id":          "job-abc-123",
      "webhook_url":     "https://your-saas.vercel.app/api/webhooks/build-complete",
      "onesignal_app_id": ""
    }
  }'
```

---

## Required GitHub Secrets

Add these in **Settings → Secrets and variables → Actions**:

### Android

| Secret | Description |
|--------|-------------|
| `KEYSTORE_BASE64` | Base64-encoded release keystore (`.jks`) |
| `KEYSTORE_PASSWORD` | Keystore store password |
| `KEY_ALIAS` | Key alias (e.g. `greyscript-key`) |
| `KEY_PASSWORD` | Key password |

### Cloudflare R2

| Secret | Description |
|--------|-------------|
| `R2_ACCESS_KEY_ID` | R2 API token access key |
| `R2_SECRET_ACCESS_KEY` | R2 API token secret key |
| `R2_ENDPOINT_URL` | `https://[ACCOUNT_ID].r2.cloudflarestorage.com` |
| `R2_BUCKET_NAME` | Bucket name (e.g. `greyscript-app-builds`) |

### iOS

| Secret | Description |
|--------|-------------|
| `BUILD_CERTIFICATE_BASE64` | Base64 Apple Distribution certificate (`.p12`) |
| `P12_PASSWORD` | Certificate export password |
| `BUILD_PROVISION_PROFILE_BASE64` | Base64 provisioning profile (`.mobileprovision`) |
| `KEYCHAIN_PASSWORD` | Any random string (used for temporary keychain) |
| `APPLE_TEAM_ID` | 10-char Apple Team ID (e.g. `AB12CD34EF`) |
| `PROVISIONING_PROFILE_NAME` | Profile name as shown in Apple Developer portal |

### Webhook

| Secret | Description |
|--------|-------------|
| `WEBHOOK_SECRET` | Secret token to verify webhook authenticity |

---

## Webhook Payload

After each build, Job 3 sends a POST request to `webhook_url`:

```json
{
  "job_id": "job-abc-123",
  "status": "success",
  "apk_url": "https://r2.../builds/job-abc-123/app-release.apk",
  "aab_url": "https://r2.../builds/job-abc-123/app-release.aab",
  "ipa_url": "https://r2.../builds/job-abc-123/App.ipa",
  "android_result": "success",
  "ios_result": "success"
}
```

**Status values:** `success` | `partial` (Android only) | `failed`

The webhook includes header: `x-webhook-secret: YOUR_WEBHOOK_SECRET`

---

## Build Pipeline

```
workflow_dispatch (inputs)
        │
        ├── JOB 1: android (ubuntu-latest, ~10 min)
        │     ├── Inject config (sed)
        │     ├── npx cap sync android
        │     ├── Download + resize icon (ImageMagick)
        │     ├── Gradle assembleRelease + bundleRelease
        │     └── Upload APK + AAB → Cloudflare R2
        │
        ├── JOB 2: ios (macos-latest, ~20 min)
        │     ├── Inject config (BSD sed)
        │     ├── npx cap sync ios
        │     ├── pod install
        │     ├── Install certificate + provisioning profile
        │     ├── xcodebuild archive + exportArchive
        │     └── Upload IPA → Cloudflare R2
        │
        └── JOB 3: webhook (ubuntu-latest, if: always())
              └── POST build results to dashboard webhook URL
```

---

## Sed-Replaceable Placeholders

| File | Placeholder | Replaced With |
|------|-------------|---------------|
| `capacitor.config.ts` | `com.template.app` | Customer bundle ID |
| `capacitor.config.ts` | `Template App` | Customer app name |
| `capacitor.config.ts` | `https://example.com` | Customer website URL |
| `www/config.js` | `https://example.com` | Customer website URL |
| `www/config.js` | `Template App` | Customer app name |
| `android/.../strings.xml` | `Template App` | Customer app name |
| `android/.../build.gradle` | `com.template.app` | Customer bundle ID |
| `ios/.../project.pbxproj` | `com.template.app` | Customer bundle ID |

---

*Part of the GreyScript App Builder platform — [greyscript.in](https://greyscript.in)*
