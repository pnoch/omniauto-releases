# OmniAuto releases

Test-build downloads for OmniAuto. The application source lives in a separate
private repository.

## Live site

<https://omniauto.siamcreations.app/> is maintained in
[`pnoch/omniauto-website`](https://github.com/pnoch/omniauto-website) and served
by GitHub Pages. This repository hosts the rolling `android-latest` release
that the site links to.

## Android download

The site reads the rolling `android-latest` release in this repository through
the GitHub API and links the first `.apk` asset. Publish a new test build by
uploading the APK to that release, then deleting the old asset from the same
release. Name it `omniauto-<version>-debug-test-<hash>.apk`; the page shows the
version and size automatically. Update the SHA-256 line in the website's
`index.html` after uploading.

- **Current build:** `omniauto-0.3-debug-test-2c1259f2.apk`
- **SHA-256:** `2c1259f2f3e03abc6352e285ef822e95ac3faa03361eb43f07506173effcb83b`
- Debug-signed test build, not a production release.

## Legacy files

`docs/` and `CNAME` are from the earlier Pages setup and are not served
anymore. The live page is in `pnoch/omniauto-website`.

## DNS / HTTPS

The `omniauto` CNAME in the IONOS zone points to `pnoch.github.io`; HTTPS is
enforced on `omniauto-website`.
