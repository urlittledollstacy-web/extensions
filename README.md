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
https://raw.githubusercontent.com/urlittledollstacy-web/extensions/main/apk/com.mediumdev.scancore.oppai-v16.2.apk
```

### Notes

- Built against Aniyomi extension lib 16 (`versionName 16.2`).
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
https://raw.githubusercontent.com/urlittledollstacy-web/extensions/main/apk/com.mediumdev.scancore.hentaidb-v16.11.apk
```

### The site refuses apps, and what this does about it

Cloudflare in front of hentaidb.xyz answers **403 Forbidden** to any client whose TLS
handshake is not a browser's. It is not about headers, cookies or rate: from one
address, a request with a real Chrome header set gets 403 while a client that
performs a browser's handshake gets 200 for the same page. Apps cannot reproduce that
handshake, so series and watch pages are unreadable to them directly.

This extension therefore asks for a page directly first and, when the site refuses it,
fetches that page through a reader relay (`https://r.jina.ai/` by default), which
retrieves it the way a browser would. Both ways a host can fetch a page go through the
same fallback: the source's own calls, and the page requests a host makes itself. Browse, search, covers, subtitles and video
files are not affected: the site serves them to any client, and they are fetched
directly.

The source's settings show the build that is loaded (`HentaiDB 16.6`), so an app that still answers 403 can be told apart from one that never got updated.

- **Fetch pages through a reader relay** — on by default. Off, pages the site refuses
  fail with an explanation instead of going through the relay.
- **Reader relay address** — point it at your own relay if you would rather not use
  the default.

Worth knowing: with the relay on, the addresses of the pages you open pass through
that service. It sees which title you are reading, not your account or device.

### Notes

- Built against Aniyomi extension lib 16 (`versionName 16.11`).
- Browsing, latest and search are answered from the catalogue file the site ships
  with its home page, so they need one request and work even when pages are refused.
- Series addresses are a hash of the title's slug, the same one the site uses, so
  they are built rather than looked up.
- Opening a series costs one page fetch: the detail view and the episode list share
  it. Opening an episode costs one more.
- Each resolution is offered once, with the site's English, Arabic and Spanish
  subtitles attached when the episode has them.
- Signed with the same key as the Oppai Stream extension.

## Building

The extensions live in SCANCORE's tree at `host/oppai` and `host/hentaidb`. From `host/`:

```
./gradlew :oppai:apk :hentaidb:apk
```

The APKs land in `oppai/build/apk/` and `hentaidb/build/apk/`.
