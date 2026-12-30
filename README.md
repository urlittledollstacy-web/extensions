# SCANCORE extensions

Add-ons for [SCANCORE](https://github.com/medium-gh/scancore) and other Aniyomi-compatible readers.

## Oppai Stream

Anime from [oppai.stream](https://oppai.stream): the A-Z series hub as the catalogue,
recent episodes from the site's popular page, and its own search.

**This source carries adult content.** The index marks it NSFW, so turn on adult
sources in the app before it appears.

### Install

Add this repository URL under Extensions, then install the extension from the list:

```
https://raw.githubusercontent.com/urlittledollstacy-web/extensions/main/repo.json
```

Or install the APK directly:

```
https://raw.githubusercontent.com/urlittledollstacy-web/extensions/main/apk/com.mediumdev.scancore.oppai-v16.1.apk
```

### Notes

- Built against Aniyomi extension lib 16 (`versionName 16.1`).
- Videos come from the site's own player data: a direct file, or the DASH manifest,
  checked before it is offered.
- Signed with a key kept outside this repository. An update signed with a different
  key will not install over the old version; uninstall first.

## Building

The extension lives in SCANCORE's tree at `host/oppai`. From `host/`:

```
./gradlew :oppai:apk
```

The APK lands in `oppai/build/apk/`. It is signed with `-PoppaiKeystore=<path>`,
`-PoppaiStorePass=...`, `-PoppaiKeyPass=...` (or the defaults in `build.gradle.kts`).
