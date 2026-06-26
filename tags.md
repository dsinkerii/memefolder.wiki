# tag system!

tags are prefixed with `@` in the search bar. combine them with plain text (semantic search), boolean operators, and parentheses!

## quick start examples

| query | what it does |
|-------|-------------|
| `@image` | show all images |
| `@video @.mp4` | show mp4 videos |
| `funny cat @image` | semantic search for "funny cat", images only |
| `@video & (@.mp4 \| @.webm)` | videos that are mp4 OR webm |
| `@audio !@.mp3` | audio files except mp3s |
| `@folder:memes @image` | images inside the `memes/` folder |
| `@audiocontent podcast @score>80` | semantic search for "podcast" using audio embeddings, min score 80 |

---

## file types

filter by media type. only one active at a time (they OR together within the type group).

| tag | matches |
|-----|---------|
| `@image` `@picture` `@photo` | images (jpg, png, webp, svg, etc.) |
| `@video` | Videos (mp4, webm, mkv, avi, mov) |
| `@audio` `@sound` | audio (mp3, wav, ogg, flac) |
| `@text` | text files |
| `@gif` | animated GIFs only |

---

## file extension

filter by exact file extension, any 2-4 letter extension works

| tag | matches |
|-----|---------|
| `@.jpg` `@.jpeg` | JPEG images |
| `@.png` | PNG images |
| `@.gif` | GIF images |
| `@.webp` | WebP images |
| `@.svg` | SVG images |
| `@.mp4` | MP4 videos |
| `@.webm` | WebM videos |
| `@.mkv` | MKV videos |
| `@.avi` | AVI videos |
| `@.mov` | MOV videos |
| `@.mp3` | MP3 audio |
| `@.wav` | WAV audio |
| `@.ogg` | OGG audio |
| `@.flac` | FLAC audio |

---

## folder tags

limit search to a specific subfolder. supports up to 5 levels deep.

| tag | effect |
|-----|--------|
| `@folder:memes` | files under `memes/` |
| `@folder:archive/2024` | files under `archive/2024/` |
| `@folder:a/b/c/d/e` | max depth (5 levels) |

folder names: letters, digits, underscores, hyphens, spaces only

---

## content mode

toggle which neural embedding model powers the semantic search.

| tag | effect |
|-----|--------|
| `@imagecontent` | use CLIP model (image + video embeddings). **default.** |
| `@audiocontent` | use CLAP model (audio + video embeddings). |

only one active at a time

---

## score filter tags

filter semantic search results by similarity score (0–100). only works when semantic search text is present.

| tag | effect |
|-----|--------|
| `@score>50` | score greater than 50 |
| `@score<50` | score less than 50 |
| `@score=50` | score exactly 50 |
| `@score>=50` | score greater or equal to 50 |
| `@score<=50` | score less or equal to 50 |

---

## boolean operators

combine and negate tags.

| operator | meaning | example |
|----------|---------|---------|
| `&` | AND | `@image & @.png` |
| `\|` | OR | `@.mp4 \| @.webm` |
| `!` | NOT | `!@.mp3` |
| `(` `)` | grouping | `@video & (@.mp4 \| @.webm)` |

---

## reserved tags (TODO)

**date/size/length/duration/width/height/FPS:**
`@date>` `@date<` `@date=` `@size>` `@size<` `@size=` `@length>` `@length<` `@duration>` `@duration<` `@width>` `@width<` `@height>` `@height<` `@fps>` `@fps<`

**Modality (metadata):**
`@has:audio` `@has:speech` `@has:text` `@has:motion`

---

## custom tags (user-defined)

Defined in **settings -> custom tags**. each has a name and description.\
during indexing, these are appended to the embedding metadata as `tags: {@name: description}` to nudge the AI model. they appear in autocomplete with purple styling.

default seed: `@dsinkerii` -> "awesome developer" 

---

## per-file tags (not search!)

you can add/remove arbitrary tags on individual files via the file preview panel. these are stored per-file in the database and are **not yet searchable** via the search bar.
