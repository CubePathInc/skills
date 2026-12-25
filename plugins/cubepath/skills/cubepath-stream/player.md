# Subtitles, chapters, poster, watermark and player appearance

Companion of the `cubepath-stream` skill. Exact flags: [reference/stream.md](reference/stream.md).
All of these need `video:write` and an `active` library; a video in the trash or
withdrawn by CubePath cannot be changed.

## Subtitles

```bash
cubecli stream video subtitles add <library> <video> es talk.es.srt --label "Español" --default
cubecli stream video subtitles list <library> <video> --json
cubecli stream video subtitles update <library> <video> es --default=false
cubecli stream video subtitles delete <library> <video> es      # confirm first
```

- `.vtt` or `.srt`, UTF-8 (or UTF-16 with a BOM), at most 1 MiB, up to 20 languages
  per video. The language is a BCP 47 tag such as `es`, `en` or `pt-BR`.
- Adding a language that exists **replaces** it (the label and default stay unless
  given). `--default` makes those the subtitles that start on and takes it from the
  others; with none marked, they start off.
- The file is converted to plain WebVTT: only text and bold/italic/underline stay,
  no styles or positions. At most 20,000 cues of 1,000 characters each.
- Subtitles count toward the storage quota. They are written by the user:
  there are no automatic subtitles.

## Chapters

```bash
cubecli stream video chapters show <library> <video> --json
cubecli stream video chapters set <library> <video> --file chapters.txt
cubecli stream video chapters set <library> <video> --clear     # confirm first
```

`chapters.txt` has one chapter per line, a time and a title (JSON with
`{"chapters": [{"start_seconds": 0, "title": "Intro"}]}` works too):

```
0:00 Intro
1:30 First topic
1:02:15 Questions
```

`set` **replaces every chapter**: read them first with `show` when the user wants
to add one. Up to 100, a second apart at least, titles 1-100 characters, none
past the end of the video.

## Poster

By default the poster is the still taken at 10% of the video. Six stills (at 5,
10, 25, 50, 75 and 90%) exist for each video encoded recently; a video encoded
before them needs `stream video reencode` to get them.

```bash
cubecli stream video poster show <library> <video>
cubecli stream video poster set <library> <video> --frame 4
cubecli stream video poster set <library> <video> cover.jpg      # JPEG, PNG or WebP, 5 MiB at most
cubecli stream video poster reset <library> <video>              # confirm first: deletes the chosen file
```

A chosen or uploaded poster survives a re-encode.

## Watermark

An image laid over every quality of the videos **encoded from then on** (not the
stills): videos already encoded keep their files until `stream video reencode`.

```bash
cubecli stream library watermark set <library> logo.png --position top-right --scale 15 --opacity 80
cubecli stream library watermark set <library> --opacity 50      # change the layout of the current image
cubecli stream library watermark remove <library>                # confirm first
```

PNG, JPEG or WebP, at most 1 MiB and 4096x4096, at least 16 px on the short side
and no more than 10:1 between its sides. `--position` is `top-left`, `top-right`,
`bottom-left`, `bottom-right` (default) or `center`; `--scale` is 5-30 (percent of
the width, default 15); `--opacity` 10-100 (default 80).

## Player appearance

```bash
cubecli stream library player <library>                      # show the current settings
cubecli stream library player <library> --color "#ff5500" --lang en --rates 0.5,1,1.5,2
cubecli stream library player <library> --control pip=false --control airplay=false --compact
cubecli stream library player <library> --reset
```

Saving **replaces the whole appearance**: whatever you leave out goes back to its
default, so read the current settings first and pass them all again when changing
one. Keys: `lang` (`auto`, `es`, `en`), `color` (`#rgb` or `#rrggbb`), `controls`
(`play`, `big_play`, `volume`, `time_current`, `duration`, `progress`, `captions`,
`settings`, `pip`, `airplay`, `cast`, `fullscreen`, each true or false),
`controls_off`, `rates` (1-12 speeds from 0.25 to 4 in steps of 0.05, including 1)
and `compact`. They apply to the embed page, not to the `<cubepath-player>`
component on the user's own page; the component takes its settings from the
`meta` of `cubecli stream video playback`, which already carries the saved ones.
