# 2FAuth for TerraMaster TOS

Offline packaging materials for 2FAuth.

- x86_64 App ID: `2fauth-extra-tnas`
- aarch64 App ID: `2fauth-extra-tnas-arm64`
- Image: `2fauth/2fauth:9.1.0`
- Persistent path: `/2fauth/storage`

This repository is preparation only and has not been submitted to TerraMaster.

Before first start, generate a unique Laravel `APP_KEY` and replace the placeholder in the package configuration. Never commit a real key. The upstream documentation marks `APP_KEY` as mandatory; `APP_URL` is set to the local service URL for the NAS package.

Upstream: https://github.com/2fauth/2FAuth
