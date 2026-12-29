# Security and update authenticity

Download only from https://github.com/levelonsol/chalo-music-beta/releases.

Each release contains a signed `chalo-music.apk`, a `chalo-update.json` with its SHA-256 checksum/version/package identity, and a signing-certificate fingerprint. The signing key is kept outside the public repository and is never distributed. Android enforces signing identity when updating an existing installation. Do not uninstall to work around a signature mismatch; report it.

Checksums help detect corruption, but a checksum hosted beside an APK is not independent proof if the hosting account is compromised. Retain the original trusted signing fingerprint and rely on Android's update signature checks. No software can be guaranteed unhackable.

The beta package is `com.chalo.music.beta`, separate from the private venue app. Its update source is fixed to this public repository. It never reads or sends private GitHub credentials, downloads an APK in the background, or invokes an installer. Release checks announce availability; the browser and Android installer handle a user-chosen download and installation. No device-owner provisioning is needed or recommended for beta setup.

## Reporting

Use this repository's **Security → Report a vulnerability** option for suspected security issues when available. Do not put exploit details, secrets or private venue files in a public issue. If the private reporting option is unavailable, post only a request for a private contact without disclosing vulnerability details.

This is an early beta, not an independently audited product. Device-specific boot and background behaviour must be tested before operational use. The development repository is private; signed binary availability does not imply open-source licensing.
