# EduConnect releases

The Android app files for EduConnect, and the list the app reads to know when a new version is out.

- `releases.json`: the latest version, what changed (English, French, Arabic) and where its files are. The app checks it at most once a day and from **You › Check for updates**.
- The app files themselves are attached to this repository's Releases, one per phone processor type.

The app only installs a file whose fingerprint (SHA-256) matches the one in `releases.json`, and Android only installs it over the existing app if it carries the same signature.
