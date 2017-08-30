## Reproducible Builds

Cobit [is patched](https://github.com/cobit-wallet/cobit/commit/3197cf25a617b1fc872fa8f1a18cbf8237c321ce)
to reduce non-determinism in the build process and support reproducible builds.

Non-determinism is not removed entirely and could still be caused by different compilation environments. Cobit is currently able to achieve reproducible builds on Ubuntu 16.04 systems running NodeJS 6.11.2.

## Code Review

The Cobit Developers publish independent code reviews that attest to the integrity of the codebase and verify the  expected shasums for the distribution files. The audits are available here:

- [Nadav Ivgi (@shesek)](#)
- [Assaf Bahat (@assafbahat](#)
- [Udi Wertheimer (@udiWertheimer)](#)
- [Saul Kredi (@tbdtbdtbd)](#)