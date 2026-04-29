# webview-capacitor-template

A Capacitor 6.x WebView app template with native Android and iOS support.

## Requirements

- Node.js 20+
- Java 17 (for Android builds)
- Xcode 15+ (for iOS builds)

## Setup

```bash
npm install
npx cap sync
```

## GitHub Actions Secrets

Add these in **Settings → Secrets and variables → Actions** before triggering a build:

| Secret | Description |
|--------|-------------|
| `KEYSTORE_BASE64` | Base64-encoded Android keystore |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias |
| `KEY_PASSWORD` | Key password |
| `R2_ACCESS_KEY_ID` | Storage access key |
| `R2_SECRET_ACCESS_KEY` | Storage secret key |
| `R2_ENDPOINT_URL` | Storage endpoint URL |
| `R2_BUCKET_NAME` | Storage bucket name |
| `BUILD_CERTIFICATE_BASE64` | Apple Distribution certificate |
| `P12_PASSWORD` | Certificate password |
| `BUILD_PROVISION_PROFILE_BASE64` | Apple provisioning profile |
| `KEYCHAIN_PASSWORD` | Temporary keychain password |
| `APPLE_TEAM_ID` | Apple Team ID |
| `PROVISIONING_PROFILE_NAME` | Provisioning profile name |
| `WEBHOOK_SECRET` | Webhook verification secret |

## License

UNLICENSED
