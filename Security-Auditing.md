## Reproducible Builds

Cobit [is patched](https://github.com/cobit-wallet/cobit/commit/3197cf25a617b1fc872fa8f1a18cbf8237c321ce)
to reduce non-determinism in the build process and enable making reproducible builds.

We're currently able to achieve reproducible builds on Ubuntu 16.04 systems running NodeJS 6.11.2. (*@todo gitian?*)

## Code Review & Cross-Signing

The Cobit Developers publish independent code reviews that attest to the integrity of the codebase and verify the  expected shasums for the distribution files. The audits can be found at:

- [Nadav Ivgi (@shesek)](#)
- [Assaf Bahat (@assafbahat)](#)
- [Udi Wertheimer (@udiWertheimer)](#)
- [Saul Kredi (@tbdtbdtbd)](#)

*Note on iOS and Mac builds:* [@udiWertheimer](https://github.com/udiWertheimer) is the only auditor currently able to build the iOS and Mac distribution files.
These files are not cross-signed by the other auditors.