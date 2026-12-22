# VTium packages for Alpine Linux

This repository reserves a home for Alpine Linux packages of [vtium](https://github.com/vtium/vtium). Packaging starts after alpha 18. There are no APK downloads or repository URLs to add to `/etc/apk/repositories` yet.

The [official package signing fingerprints](https://packages.vtium.org/#signing-keys) do not yet list an Alpine key. Before the first APK release, publish its fingerprint there and link to it from the verification instructions. Do not use another distribution’s key for Alpine.

The first trial needs an Alpine build against musl and a signed APK repository. A booted Alpine guest must exercise login under OpenRC, a live upgrade, and recovery of the getty login prompt after removal. Each architecture needs its own test.

Follow the [packaging work](https://github.com/vtium/vtium/issues/349) and the [Alpine guest](https://github.com/vtium/vtium/issues/377).
