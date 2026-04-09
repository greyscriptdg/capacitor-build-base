# Assets Directory

This directory is used by the CI/CD pipeline to generate app icons.

## How It Works

When a build is triggered via GitHub Actions:

1. The pipeline downloads the customer's icon from `icon_url` input and saves it here as `logo.png`
2. ImageMagick resizes it into all required Android icon densities
3. `@capacitor/assets` generates all iOS icon sizes

## Required Icon Spec

| Property | Value |
|----------|-------|
| Format | PNG |
| Size | 1024 × 1024 px |
| Background | Solid color (no transparency for Android adaptive icons) |
| Min file size | 1,000 bytes (pipeline rejects smaller files) |

## Generated Android Icons

| Density | Size | Path |
|---------|------|------|
| mdpi | 48×48 | `android/app/src/main/res/mipmap-mdpi/` |
| hdpi | 72×72 | `android/app/src/main/res/mipmap-hdpi/` |
| xhdpi | 96×96 | `android/app/src/main/res/mipmap-xhdpi/` |
| xxhdpi | 144×144 | `android/app/src/main/res/mipmap-xxhdpi/` |
| xxxhdpi | 192×192 | `android/app/src/main/res/mipmap-xxxhdpi/` |

Adaptive foreground icons are also generated at 108/162/216/324/432px.

## Do Not Commit

Do not manually place files in this directory. The CI/CD pipeline manages it automatically.
