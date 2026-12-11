# Omnie Project releases

Installers and signed updates for Omnie Project, the desktop app for running construction projects: budgets, timelines and finances from e-conomic.

This repository holds only what's built. Each release has:

- a signed and notarized macOS installer (`.dmg`, universal) and a Windows installer (`.exe`, NSIS, x64);
- the update bundles with their `.sig` signatures, which the app checks against its built-in public key before it installs anything;
- `latest.json`, the update feed the app reads, and `SHA256SUMS`.

The app checks this feed at most once a day, and only when its automatic check is on. It installs an update only after you click to install it.

The source code isn't published here.
