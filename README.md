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

## HentaiDB

Anime from [hentaidb.xyz](https://hentaidb.xyz): every title the site lists (2,112 of
them) for browse, latest and search, series pages for details and episodes, and the
player's own file list for video.

**This source carries adult content.** The index marks it NSFW, so turn on adult
sources in the app before it appears.

### Install

```
https://raw.githubusercontent.com/urlittledollstacy-web/extensions/main/apk/com.mediumdev.scancore.hentaidb-v16.0.apk
```

### Notes

- Built against Aniyomi extension lib 16 (`versionName 16.0`).
- Browsing, latest and search are answered from the catalogue file the site ships
  with its home page, so they need one request and work offline of the site's own
  search.
- Series addresses are a hash of the title's slug, the same one the site uses, so
  they are built rather than looked up.
- Each resolution is offered once, with the site's English, Arabic and Spanish
  subtitles attached when the episode has them.
- Signed with the same key as the Oppai Stream extension.

## Building

The extensions live in SCANCORE's tree at `host/oppai` and `host/hentaidb`. From `host/`:

```
./gradlew :oppai:apk :hentaidb:apk
```

The APKs land in `oppai/build/apk/` and `hentaidb/build/apk/`.
