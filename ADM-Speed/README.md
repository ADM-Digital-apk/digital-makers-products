# ADM Speed

Android-first internet speed test app by A.ADM.J.

- Arabic/English UI
- Ping and jitter samples
- Download and upload measurements using Cloudflare public speed-test endpoints
- Local test history
- No login, ads, or custom backend

## Build

The repository-level GitHub Actions workflow builds a debug APK on pushes to `adm-speed-apk-build` or manual dispatch. The APK is uploaded as the `ADM-Speed-APK` workflow artifact.

Note: measurements require internet access and may be affected by network conditions, endpoint availability, CORS policy, and device performance. This app does not fabricate results.
