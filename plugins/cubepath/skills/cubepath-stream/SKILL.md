---
name: cubepath-stream
description: Manage CubePath Stream (video on demand) with cubecli - video libraries (signed or public), uploading video files or importing them from a URL, encoding states and qualities, the embeddable player (iframe and the web component), allowed domains, subtitles, chapters, posters, watermark, player appearance, playback analytics, and monthly usage. Use when the user wants to host, upload, encode, protect or embed videos on CubePath, add subtitles or chapters, check why a video is not ready or failed, see views and watch time, or understand what Stream costs.
---

# CubePath Stream

Follow the `cubepath-cli` skill first (session, profile, `--json`, confirmations).
Exact flags: [reference/stream.md](reference/stream.md). `video` is an alias of
`stream`, and the group also has a `video` subcommand, so write the group in
full: `cubecli stream video upload ...`.
Subtitles, chapters, poster, watermark and player appearance:
[player.md](player.md).

Stream needs the login scopes `video:read` (reads) and `video:write` (everything
else, deleting included). A 403 on a write means the session lacks `video:write`:
the user logs in again granting it. If the API answers that Stream is not
available for the organization, the user contacts support.

## How it works

- A **library** holds videos. Libraries and videos are identified by their
  **uuid**: take it from `library list` or `video list`, never guess it.
- Behind each library CubePath keeps a **hidden storage bucket** (one per
  project with Stream, in the project of the library) and a **hidden CDN zone**
  (one per library). They never show up in `cubecli objectstorage` or
  `cubecli cdn`, and you cannot and need not manage them. The files of the
  videos live in that bucket; the zone delivers them.
- A new library is `provisioning` for about a minute, then `active`. Nothing can
  be uploaded before it is `active`.
- Every video is encoded to HLS in the qualities of its library (240, 360, 480,
  720, 1080, 1440, 2160 p; all by default) and never above the size of the
  original. The player is a page at `https://player.cubepath.stream/embed/<library>/<video>`.
- **Quotas** depend on the plan: libraries, storage (GB), minutes of encoding per
  month and videos encoding at the same time. The API's refusal names the limit
  (`Your plan allows N ...`, 429): tell the user and do not retry in a loop.

## Billing

- **Storage** (originals, qualities, stills, subtitles, posters, watermark) and
  **delivery** (what the CDN zone serves) are billed at the **Object Storage and
  CDN prices**. Show the user those prices (`cubecli objectstorage tiers --json`,
  the CDN plans in the `cubepath-dns-cdn` skill) before creating the first
  library or uploading a lot; never quote prices from memory.
- **Encoding is free** within the monthly encoding quota of the plan. Past the
  quota a video stays `uploaded` and waits, or the API refuses with 429.
- `stream usage` only counts; it charges nothing and is not the invoice.

## Libraries

```bash
cubecli stream library list --json     # .[] | {uuid, name, status, protection, video_count}
cubecli stream library show <library> --json
```

Create (billable: confirm name, protection and qualities with the user first):

```bash
cubecli stream library create "Courses" --json | jq -r '.uuid'
cubecli stream library show <library> --json | jq -r '.status'   # poll every 15 s until active
cubecli stream library create "Promo" --protection public --resolutions 480,720,1080
```

`--project` chooses the project of the library (required with a token limited
to projects; default: the organization's first project). A library cannot be
moved to another project later. Names are unique per organization,
case-insensitive (409 otherwise).

### Signed or public

| | `signed` (default) | `public` |
|---|---|---|
| Files | Only reachable through the player page, with short-lived signed access | Served by the CDN zone as they are: anyone with a file URL can watch |
| Use it for | Courses, paid or internal content | Marketing videos, anything already public |
| Web component | Possible, fed by your server (the link expires) | Possible, no token |

Switching to `public` exposes every video of the library, including future
ones: explain that and get an explicit yes before `library update --protection public`
(it asks for confirmation; add `-f` only after the user agrees). Switching back
to `signed` makes the files private again.

### DRM (only with the permission)

`--drm` on `library create` or `library update` encrypts the videos encoded from then on (Widevine, PlayReady and
FairPlay; narrow it with `--drm-systems widevine,playready`); `--no-drm` turns it off. It needs the `video_drm`
permission of the organization and `signed` protection, and every license has a cost, so say that before turning it
on. Videos already encoded stay as they are (`stream video reencode` redoes one). If the API answers that the plan or
permission is missing, tell the user to contact CubePath: do not retry or look for another way.

### Allowed domains

```bash
cubecli stream library domains <library>                       # show
cubecli stream library domains <library> --set example.com,www.example.com
cubecli stream library domains <library> --add blog.example.com
cubecli stream library domains <library> --clear               # any site can embed
```

Host names only (no scheme, port, path or wildcard), at most 50. It is a
**soft lock**: browsers refuse to show the player on other sites (the embed
page checks the `Origin`/`Referer`, the CDN zone answers CORS only to those
sites, and the page sets `frame-ancestors`), but it stops nobody who is not a
browser. Do not present it as access control; for that use a `signed` library.
With no domain, any site can embed.

### Change and delete

```bash
cubecli stream library update <library> --name "Courses 2027"
cubecli stream library update <library> --resolutions 720,1080   # next encodings only
```

New qualities and a new watermark apply to videos encoded from then on;
`stream video reencode` redoes one existing video.

`library delete` removes the library and **every video in it, trash included**,
with no restore. List the videos first (`stream video list <library>`), show the
user the name and count, and add `-f` only after they confirm. A library with
videos stays `deleting` while its files are purged.

## Upload a video

```bash
cubecli stream video upload <library> ./talk.mp4 --title "Opening talk" --wait
```

- Confirm file, library and the storage cost with the user first (billable).
- The file goes **straight to storage in parts**, 4 at a time by default
  (`--parallel`, 1-16). A part that fails is retried (with a fresh URL) before
  the upload gives up; Ctrl-C or a failure aborts the upload and discards the
  parts. A progress bar shows on a terminal; with `--json` the output is only
  the final JSON.
- Limits: 1 byte to **10 GiB**; the library must be `active`; the storage quota
  must have room (it counts the files, their qualities and other open uploads).
  cubecli checks the size before creating anything.
- Without `--wait` the command returns once the parts are in and the encoding has
  been requested. Follow it with `cubecli stream video wait <library> <video>`:
  it exits 0 when `ready` and with an error when `failed` (the reason is in the
  message) or after `--timeout` (default 2 h).
- If cubecli was killed mid-upload, the video stays `uploading`: run
  `cubecli stream video abort <library> <video>` (confirm) and upload again. The
  platform also expires an upload open for 24 hours.

Import from a public URL instead (CubePath downloads it; http(s) on the default
port, no credentials, public hosts only):

```bash
cubecli stream video import <library> --url https://example.com/talk.mp4 --title "Talk" --wait
```

### Video states

`created` / `fetching` -> `uploading` -> `uploaded` -> `encoding` (with a
percentage) -> `ready`, or `failed`.

```bash
cubecli stream video show <library> <video> --json | jq '{status, error, encode_progress, reencoding}'
cubecli stream video list <library> --status failed --json | jq -r '.videos[] | [.uuid, .title] | @tsv'
```

- `uploaded` for a long time: the encoding quota or the number of encodings at
  once is full, and the video starts when there is room. Do not upload it again.
- `failed` with `error`: `unsupported_media` (not a video the encoder reads),
  `download_failed` (an import URL), `source_too_large` (long side over 8192
  pixels or short side over 2160), `source_too_long` (over 4 hours),
  `source_frame_rate_too_high` (more pixels per second than 8K at 120 fps),
  `source_too_many_streams` (over 64 streams), `source_odd_dimensions` (odd width
  or height: re-export with even sizes), `timeout`, `incomplete_output`,
  `encode_failed`, `canceled`, or for an upload `size_mismatch` /
  `upload_failed`. `video show` and `video wait` also print `error_message`, a
  clear reason in the user's language: show it to the user, and treat a code that
  is not in this list as a newer one and read the message. The `source_*` codes
  are limits of the file: another file is needed, and a rejected source does not
  use encoding minutes. For `encode_failed`, `timeout` or
  `incomplete_output` with the original stored, `stream video reencode` is worth
  one try (it counts against the encoding quota; confirm first). For
  `unsupported_media` or `download_failed`, the user needs another file or URL.
- `reencode` only works on `ready` or `failed` videos that have their original. A
  `ready` video keeps playing its old version until the new one is ready.

## Trash

`stream video delete` moves a video to the **trash for 7 days**: it stops
playing and listing at once and its files leave the CDN; after the 7 days it is
purged for good. Confirm first (`-f` only after the user agrees).

```bash
cubecli stream video list <library> --trash --json
cubecli stream video restore <library> <video>    # within the 7 days (410 after)
```

`stream video update <library> <video> --title ... --description ...` renames a
video or sets its description (an empty `--description ""` removes it).

## Embed

```bash
cubecli stream video embed <library> <video> --width 960 --height 540
```

Prints an `<iframe>` pointing at the player page. It is the **same for signed and
public libraries**: the page signs the playback itself, so there is no signed URL
to create or renew, and the snippet holds no secret. The video must be `ready`;
before that the iframe shows an error page. The player is responsive inside the
iframe; give the iframe a 16:9 box (or the video's `width`/`height`).

### Web component

`--component` prints the `<cubepath-player>` web component instead. It asks the
`playback` route for the manifest URL, poster, storyboard and player settings:

```bash
cubecli stream video playback <library> <video> --html       # the element, values escaped
cubecli stream video playback <library> <video> --expires-in 3600 --json
```

```html
<script type="module" src="https://player.cubepath.stream/static/v1/cubepath-player.js"></script>
<cubepath-player src="https://..." poster="..." storyboard="..." meta="{&quot;v&quot;:1,...}"></cubepath-player>
```

- **Public library**: no token, the link never expires, and the same route gives
  the right URL (`https://<zone>/<video>/<attempt>/master.m3u8`; do not build it by
  hand, and the library is not part of the path).
- **Signed library**: the `src` carries a playback token (`pt`) that expires at
  `expires_at` (`--expires-in` 300 to 21600 seconds, default 6 h). The link is not
  for pasting into a static page: **the user's server** calls
  `GET /video/libraries/<library>/videos/<video>/playback` with an API key that has
  `video:read`, on every visit, and writes `src`, `poster`, `storyboard` and `meta`
  into the page (escape the JSON of `meta` as an HTML attribute, or assign
  `element.meta = answer.meta` from JavaScript). Do not share one page between
  users. `cubecli` is for trying it or for scripts, not for a site's page.
- The token only gates asking for lists (manifest, qualities, subtitles, storyboard);
  chunks already loading can go on for up to about 7 hours whatever `--expires-in`
  is. Expired token with the page open: changing quality or asking subtitles fails.
- 409 `video_not_ready` until the video is `ready`; 410 `video_gone` for a deleted
  or removed one.
- The component sends **no analytics** (only the iframe player does). The allowed
  domains are a soft lock enforced where the browser calls `/hls/*` and the zone.
- The user's content security policy needs `script-src https://player.cubepath.stream`,
  `connect-src https://player.cubepath.stream` plus the delivery host,
  `media-src blob:` and `worker-src blob:`.

For anything the user wants hands-off, use the iframe: it signs the playback itself.

When showing JSON output to the user, select fields with `jq` instead of pasting
whole answers: in a **signed** library `poster_url` carries a signed token in its
query string; do not print it unless the user asked for that URL.

## Analytics and usage

```bash
cubecli stream analytics <library> --json                       # last 7 days
cubecli stream analytics <library> <video> --since 24h
cubecli stream analytics <library> --since 2026-12-01 --until 2026-12-08
cubecli stream usage --from 2026-11 --to 2026-12 --json
```

- Analytics come from the **player page's own beacons**: loads, views, viewers
  (daily hashes, so a person on two days counts twice), time watched, startup
  p50/p95, rebuffer ratio, errors, top videos, countries, embedding sites and
  devices; per video also the qualities watched and a retention curve (`--json`).
  The `<cubepath-player>` component on a customer's own page sends nothing (even
  with the `playback` route), and
  `?analytics=0` on the embed URL turns the beacons off. They can be forged and
  are never used to bill.
- The window reaches back at most **30 days** (the data is kept 30 days). `--since`
  and `--until` take ISO 8601 or a span like `24h` / `7d`.
- A token limited to some projects reads the analytics of the libraries in its
  projects; a 503 means the statistics are temporarily unavailable, not
  zero views: retry later.
- `usage` is per UTC month and library: encoding (videos, seconds of source),
  delivery (bytes, requests), and for the current month storage, videos and
  views of the last 30 days. Months go back at most 24.

## What Stream does not have

DRM, live streaming, webhooks for the customer's own systems and automatic
(AI) subtitles do not exist: do not promise them or try to set them up. Follow an
encoding with `stream video wait` or by polling `video show`.

## Errors

| Message | What to do |
|---|---|
| `The library is still being set up. Try again in a moment.` (409) | The library is `provisioning`: poll `library show` until `active`. |
| `Your plan allows N video libraries / GB of video storage / minutes of video encoding per month / videos being encoded at the same time.` (429) | A plan quota. Tell the user: delete what they do not need, wait for the next month (encoding minutes), or ask support for more. |
| `You already have a video library with that name.` (409) | Names are unique per organization; pick another. |
| `A video can be 10 GiB at most.` / `The size of the file must be at least 1 byte.` | The file is out of range. |
| `This upload expired. Create the video again.` / `This upload is not open.` | Abort leftovers (`video abort`) and upload again. |
| `The uploaded file does not have the size announced ...` | The file changed while uploading; upload again. |
| `The URL uses a port that is not allowed ...` / `The URL is not valid ...` | Import URLs are http(s) on port 80 or 443, public hosts, no credentials. |
| `This video is not available.` (410) | The video is in the trash, purged or withdrawn. Within 7 days, `video restore`. |
| `The seven days of the trash are over ...` (410) | It was purged for good; upload it again. |
| `The video is not in the trash.` (409) | Nothing to restore. |
| `The library is being deleted.` | No more changes. Wait for it to be gone. |
| 403 on a write | The session lacks `video:write`: log in again granting it. |
| 403 that is not about the scope, on creating a library, uploading, or adding a subtitle, poster or watermark | Storage writes are blocked for the organization (for example an Object Storage hold): the user contacts support. |
| `The video statistics are temporarily unavailable` (503) | Retry later; it does not mean zero views. |
| `The period is not valid ...` | `since` before `until`, no future `until`, at most 30 days back. |
