# cubecli stream

Manage CubePath Stream: video libraries, uploads, player and analytics

## `cubecli stream analytics`

Show playback analytics of a library or one video

Show what the embedded player reported: loads, views, viewers, time watched,
startup time, rebuffering and errors, with the top videos, countries, embedding sites
and devices. For one video it also shows the qualities watched and the errors seen.

The window defaults to the last 7 days and reaches back at most 30 days. --since and
--until take an ISO 8601 time (UTC when it has no zone) or a span back from now such
as 24h or 7d. Only the player of the embed page reports: the <cubepath-player>
component on your own page sends nothing, and ?analytics=0 turns it off. The numbers
are for information; they are never used to bill.

Usage: `cubecli stream analytics <library> [video] [flags]`

- `--since string`: Start of the window: ISO 8601 or a span back from now (24h, 7d)
- `--until string`: End of the window: ISO 8601 or a span back from now (default: now)

Examples:

```
  cubecli stream analytics 7f3a...
  cubecli stream analytics 7f3a... 91bc... --since 24h
  cubecli stream analytics 7f3a... --since 2026-12-01 --until 2026-12-08 --json
```

## `cubecli stream library create`

Create a video library

Create a video library. It is set up in the background (status "provisioning"
for about a minute, then "active"); a video can be uploaded once it is active.

--protection signed (default) serves the files only through the player page, with
short-lived signed URLs. --protection public serves them from the CDN zone as they
are: anyone with a file URL can watch it.

--resolutions picks the qualities every video is encoded to (240, 360, 480, 720,
1080, 1440, 2160; all of them by default). Nothing is encoded above the original.
--project chooses the project of the library (required with a token limited to
projects; default: the organization's first project). Each project with Stream
has its own storage, so libraries in different projects do not share files. A
library cannot be moved to another project afterwards.

Creating a library creates its storage and CDN zone, billed at Object Storage and
CDN prices.

Usage: `cubecli stream library create <name> [flags]`

- `--drm-systems stringSlice`: DRM systems with --drm: widevine,playready,fairplay (default all)
- `--drm`: Encrypt the videos encoded from now on with DRM (needs the video_drm permission and signed protection; licenses have a cost)
- `--no-drm`: Turn DRM off for the videos encoded from now on
- `--protection string`: signed (player page only) or public (files served by the CDN) (default signed)
- `--resolutions intSlice`: Qualities to encode: 240,360,480,720,1080,1440,2160 (default all)
- `-p, --project int`: Project ID of the library (required with a token limited to projects; default: the organization's first project)

Examples:

```
  cubecli stream library create "Courses"
  cubecli stream library create "Promo" --protection public --resolutions 480,720,1080
```

## `cubecli stream library delete`

Delete a library and every video in it

Delete a library. A library without videos goes at once; one with videos (also
those in the trash) stops playing immediately and its videos are purged for good in
the background. There is no restore.

Usage: `cubecli stream library delete <library> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli stream library domains`

Show or set the sites allowed to embed the player

Show the allowed domains of a library, or change them. With no domain the
player can be embedded anywhere. It is a soft lock: it makes browsers refuse the
embed on other sites (frame-ancestors, CORS and the Referer check), but it does not
stop anyone who is not using a browser, so it is not access control. For that, use
a signed library.

--set replaces the list, --add and --remove (together if you like) edit it, --clear
empties it. Domains are
host names only (no scheme, port, path or wildcard), at most 50.

Usage: `cubecli stream library domains <library> [flags]`

- `--add stringSlice`: Add these domains
- `--clear`: Remove every domain: any site can embed
- `--remove stringSlice`: Remove these domains
- `--set stringSlice`: Replace the list with these domains

Examples:

```
  cubecli stream library domains 7f3a...
  cubecli stream library domains 7f3a... --set example.com,www.example.com
  cubecli stream library domains 7f3a... --add blog.example.com
```

## `cubecli stream library list`

List the video libraries of the organization

Usage: `cubecli stream library list`

## `cubecli stream library player`

Show or set the player appearance of a library

Show the player settings of a library, or replace them. The settings are applied
as a whole: what you pass here replaces the previous settings, so anything left out
goes back to its default. --reset clears them all.

The keys are lang (auto, es, en), color (#rgb or #rrggbb), controls (show or hide
each of play, big_play, volume, time_current, duration, progress, captions,
settings, pip, airplay, cast, fullscreen), controls_off, rates (1 to 12 playback
speeds from 0.25 to 4 in steps of 0.05, including 1) and compact. --file takes a
JSON object with those keys (or {"ui": {...}}).

Usage: `cubecli stream library player <library> [flags]`

- `--color string`: Main colour, #rgb or #rrggbb
- `--compact`: Compact layout
- `--control stringArray`: Show or hide a control: <id>=true|false (repeatable)
- `--controls-off`: Hide every control
- `--file string`: JSON with the settings ("-" for stdin); replaces the other flags
- `--lang string`: Player language: auto, es or en
- `--rates float64Slice`: Playback speeds, 1 included: 0.5,1,1.5,2
- `--reset`: Back to the default settings

Examples:

```
  cubecli stream library player 7f3a...
  cubecli stream library player 7f3a... --color "#ff5500" --lang en --rates 0.5,1,1.5,2
  cubecli stream library player 7f3a... --control pip=false --control airplay=false
  cubecli stream library player 7f3a... --reset
```

## `cubecli stream library show`

Show a library: protection, qualities, allowed domains and player settings

Usage: `cubecli stream library show <library>`

## `cubecli stream library update`

Rename a library or change its protection or qualities

Rename a library, switch it between signed and public, or change the qualities.
New qualities apply to the videos encoded from then on: nothing already encoded is
encoded again (use "stream video reencode"). Switching to public makes the files
of every video reachable by anyone who has their URL; it asks for confirmation.

--drm turns on DRM (Widevine, PlayReady and FairPlay, or the ones in --drm-systems)
for the videos encoded from then on; --no-drm turns it off. It needs the video_drm
permission of the organization and signed protection. Every license has a cost.

Usage: `cubecli stream library update <library> [flags]`

- `--drm-systems stringSlice`: DRM systems with --drm: widevine,playready,fairplay (default all)
- `--drm`: Encrypt the videos encoded from now on with DRM (needs the video_drm permission and signed protection; licenses have a cost)
- `--name string`: New name
- `--no-drm`: Turn DRM off for the videos encoded from now on
- `--protection string`: signed or public
- `--resolutions intSlice`: Qualities for the next encodings: 240,360,480,720,1080,1440,2160
- `-f, --force`: Skip confirmation prompt

## `cubecli stream library watermark remove`

Remove the watermark

Usage: `cubecli stream library watermark remove <library> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli stream library watermark set`

Set the watermark image, or change how it is laid

With an image file, upload it as the watermark of the library (replacing the
previous one). Without a file, change the position, size or opacity of the one it
has. Position: top-left, top-right, bottom-left, bottom-right (default) or center.
--scale is the percent of the width of each quality (5-30, default 15) and
--opacity 10-100 (default 80). The image needs at least 16 px on its short side and
no more than 10:1 between its sides.

Usage: `cubecli stream library watermark set <library> [image] [flags]`

- `--opacity int`: Opacity in percent (10-100)
- `--position string`: top-left, top-right, bottom-left, bottom-right or center
- `--scale int`: Percent of the width of each quality (5-30)

Examples:

```
  cubecli stream library watermark set 7f3a... logo.png --position top-right
  cubecli stream library watermark set 7f3a... --opacity 50
```

## `cubecli stream usage`

Show what the organization used of Stream, per library and month

Show the encoding (attempts, videos, seconds of source and output) and the delivery
(bytes and requests served) of each library, per calendar month in UTC, up to 24
months. The current month also shows what each library holds now: storage, videos
and views of the last 30 days. It counts only; nothing is charged here. Storage and
delivery are billed as Object Storage and CDN usage, and encoding is free within the
monthly quota of the plan.

Usage: `cubecli stream usage [flags]`

- `--from string`: First month, YYYY-MM (default: the current one)
- `--to string`: Last month, YYYY-MM, included (default: the first one)

Examples:

```
  cubecli stream usage
  cubecli stream usage --from 2026-10 --to 2026-12
```

## `cubecli stream video abort`

Cancel an upload that is still open

Cancel the upload of a video that has not been completed (one a crashed or killed
"stream video upload" left behind). The video is left "failed". An upload open for
24 hours is cancelled by the platform on its own.

Usage: `cubecli stream video abort <library> <video> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli stream video chapters set`

Replace the chapters of a video from a file

Replace all the chapters with the ones in --file ("-" reads stdin). The file is
either JSON ({"chapters":[{"start_seconds":0,"title":"Intro"}]} or just the list) or
plain text with one chapter per line, a time and a title:

  0:00 Intro
  1:30 First topic
  1:02:15 Questions

--clear removes every chapter.

Usage: `cubecli stream video chapters set <library> <video> [flags]`

- `--clear`: Remove every chapter
- `--file string`: JSON or text file with the chapters ("-" for stdin)
- `-f, --force`: Skip confirmation prompt (with --clear)

Examples:

```
  cubecli stream video chapters set 7f3a... 91bc... --file chapters.txt
```

## `cubecli stream video chapters show`

List the chapters of a video

Usage: `cubecli stream video chapters show <library> <video>`

## `cubecli stream video delete`

Move a video to the trash (kept 7 days)

Move a video to the trash. It stops playing and listing at once and its files
leave the CDN; they are kept seven days, during which "stream video restore" brings
it back, and then purged for good.

Usage: `cubecli stream video delete <library> <video> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli stream video embed`

Print the code to embed a video in a web page

Print the iframe that embeds the player page of a video. It works for signed and
public libraries alike: the player page issues the short-lived access itself, so
there is no signed URL to make or renew, and a video that is not ready yet answers
an error page until it is.

If the library has allowed domains, only those sites can show the player (a soft lock
that browsers enforce). --component prints the <cubepath-player> web component
instead, filled in with the answer of "stream video playback". In a signed library
that link expires: generate it on your server for each visit. The component counts
no analytics.

Usage: `cubecli stream video embed <library> <video> [flags]`

- `--component`: Print the <cubepath-player> web component (see 'video playback')
- `--height int`: iframe height in pixels (default 360)
- `--width int`: iframe width in pixels (default 640)

Examples:

```
  cubecli stream video embed 7f3a... 91bc...
  cubecli stream video embed 7f3a... 91bc... --width 960 --height 540
  cubecli stream video embed 7f3a... 91bc... --component
  cubecli stream video playback 7f3a... 91bc... --html
```

## `cubecli stream video import`

Create a video from a public URL

Create a video by having CubePath download a file from a public http(s) URL. The
video is "fetching", then "encoding", then "ready"; a URL that cannot be downloaded
leaves it "failed". The URL must be on the default port, without credentials, and
resolve to public addresses only. The size is not known until it is downloaded, so
the storage quota can only be checked against what you already use.

Usage: `cubecli stream video import <library> --url <url> [flags]`

- `--timeout duration`: How long --wait waits before giving up (default 2h0m0s)
- `--title string`: Title (default: the file name in the URL)
- `--url string`: http(s) address of the file (required)
- `--wait`: Wait until the video is ready or failed

Examples:

```
  cubecli stream video import 7f3a... --url https://example.com/talk.mp4 --title "Talk" --wait
```

## `cubecli stream video list`

List the videos of a library (newest first)

Usage: `cubecli stream video list <library> [flags]`

- `--limit int`: Videos per page (1-200) (default 50)
- `--offset int`: Videos to skip
- `--status string`: Only videos in this state: created, uploading, fetching, uploaded, encoding, ready or failed
- `--trash`: List the videos in the trash instead

## `cubecli stream video playback`

Get the playback link of a video for the <cubepath-player> web component

Ask the API for what the <cubepath-player> web component needs on your own page:
the manifest URL, poster, storyboard and the player settings (meta). In a signed
library the manifest URL carries a playback token that expires; in a public library
there is no token and the link does not expire.

--html prints the script and the <cubepath-player> element with the values escaped.
Without it the command prints the manifest URL and when the link expires. --json
prints the API answer as it is.

Use it to try the component. On a real site your server calls the same route
(GET /video/libraries/<library>/videos/<video>/playback, API key with video:read)
for each visit and writes the answer into the page; do not paste an expiring link
into a static page. The component sends no analytics. Only the first request for a
quality list needs the token: chunks already loading keep working for up to about
seven hours whatever --expires-in is.

Usage: `cubecli stream video playback <library> <video> [flags]`

- `--expires-in int`: Seconds the playback token is valid, 300 to 21600 (signed libraries) (default 21600)
- `--html`: Print the <cubepath-player> element instead of the URL

Examples:

```
  cubecli stream video playback 7f3a... 91bc...
  cubecli stream video playback 7f3a... 91bc... --html
  cubecli stream video playback 7f3a... 91bc... --expires-in 3600 --json
```

## `cubecli stream video poster reset`

Go back to the automatic poster

Usage: `cubecli stream video poster reset <library> <video> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli stream video poster set`

Use an uploaded image or one of the stills as the poster

Usage: `cubecli stream video poster set <library> <video> [image] [flags]`

- `--frame int`: Use still 1-6 of the video instead of a file

Examples:

```
  cubecli stream video poster set 7f3a... 91bc... cover.jpg
  cubecli stream video poster set 7f3a... 91bc... --frame 3
```

## `cubecli stream video poster show`

Show the current poster and the stills you can pick

Usage: `cubecli stream video poster show <library> <video>`

## `cubecli stream video reencode`

Encode a ready or failed video again

Start a new encoding of a video from its stored original, with the qualities and
watermark the library has now. A ready video keeps playing the old version until
the new one is ready. It counts against the monthly encoding quota.

Usage: `cubecli stream video reencode <library> <video> [flags]`

- `--timeout duration`: How long --wait waits before giving up (default 2h0m0s)
- `--wait`: Wait until the video is ready or failed

## `cubecli stream video restore`

Take a video out of the trash (within its 7 days)

Usage: `cubecli stream video restore <library> <video>`

## `cubecli stream video show`

Show a video: state, qualities, subtitles and embed URL

Usage: `cubecli stream video show <library> <video>`

## `cubecli stream video subtitles add`

Add the subtitles of a language, or replace them

Add the subtitles of a language from a .vtt or .srt file. <lang> is a BCP 47 tag
such as es, en or pt-BR. If the language already has subtitles they are replaced,
keeping the label and default flag unless you pass them. --label is the name in the
player menu (default: the name of the language). --default makes these the ones that
start on and takes that from the others.

Usage: `cubecli stream video subtitles add <library> <video> <lang> <file> [flags]`

- `--default`: Start with these subtitles on (--default=false to clear)
- `--label string`: Name shown in the player menu

Examples:

```
  cubecli stream video subtitles add 7f3a... 91bc... es talk.es.srt --label "Español" --default
```

## `cubecli stream video subtitles delete`

Delete the subtitles of a language

Usage: `cubecli stream video subtitles delete <library> <video> <lang> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli stream video subtitles list`

List the subtitles of a video

Usage: `cubecli stream video subtitles list <library> <video>`

## `cubecli stream video subtitles update`

Rename the subtitles of a language or make them the default

Usage: `cubecli stream video subtitles update <library> <video> <lang> [flags]`

- `--default`: Start with these subtitles on (--default=false to clear)
- `--label string`: Name shown in the player menu

## `cubecli stream video update`

Change the title or the description of a video

Change the title (1-255 characters) and/or the description (plain text, up to
1000 characters). An empty --description removes it.

Usage: `cubecli stream video update <library> <video> [flags]`

- `--description string`: New description ("" removes it)
- `--title string`: New title

## `cubecli stream video upload`

Upload a video file and start its encoding

Upload a video file to a library. The file goes straight to storage in parts,
several at a time, and a part that fails is retried (with a fresh URL) before the
upload gives up. When every part is in, the encoding starts; --wait follows it
until the video is ready or failed.

The file must be between 1 byte and 10 GiB, the library must be active, and the
storage quota of the plan must have room for it. Ctrl-C cancels the upload and
discards the parts already sent. Storage is billed at Object Storage prices.

Usage: `cubecli stream video upload <library> <file> [flags]`

- `--parallel int`: Parts uploaded at the same time (1-16) (default 4)
- `--timeout duration`: How long --wait waits before giving up (default 2h0m0s)
- `--title string`: Title (default: the file name without its extension)
- `--wait`: Wait until the video is ready or failed

Examples:

```
  cubecli stream video upload 7f3a... talk.mp4
  cubecli stream video upload 7f3a... talk.mp4 --title "Opening talk" --parallel 8 --wait
```

## `cubecli stream video wait`

Wait until a video is ready or failed

Wait until a video has been encoded. Exits 0 when it is ready and with an error
when it fails or --timeout passes, so it can gate a script.

Usage: `cubecli stream video wait <library> <video> [flags]`

- `--timeout duration`: How long to wait before giving up (default 2h0m0s)
