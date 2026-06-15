# macIrfanView — Updates

Auto-update feed and release downloads for **macIrfanView**, a fast native macOS image viewer.

This repository contains **no source code** — only the [Sparkle](https://sparkle-project.org)
appcast and signed, notarized release binaries.

- **Appcast (Sparkle feed):** https://benaicoder.github.io/macIrfanView-updates/appcast.xml
- **Downloads:** see the [Releases](../../releases) tab.

Each release `.zip` is built **universal** (Apple Silicon + Intel), signed with a Developer ID,
notarized by Apple, and stapled. Updates are delivered and verified via Sparkle using EdDSA
(Ed25519) signatures.

## Install

Download the latest `macIrfanView-X.Y.Z.zip` from **Releases**, unzip, and drag
`macIrfanView.app` into `/Applications`. The app keeps itself up to date thereafter —
**macIrfanView → Check for Updates…**, or automatically in the background.

## System requirements

macOS 14 (Sonoma) or later, on Apple Silicon or Intel.
