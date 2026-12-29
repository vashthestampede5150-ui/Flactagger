![flactagger](Main.png)

# flactagger

Audit a FLAC library, pick high-res album covers and add word-by-word lyrics, from a page in your browser. A fully vibe coded project.

## What is in here

| File | What it does |
|---|---|
| `flactagger.py` | The main program |
| `flacaudit.py` | A read-only report of every file with a small cover or without word-by-word lyrics |
| `flactagger-cov.user.js` | Optional Tampermonkey script that fills in artist and album on Cover Search Engine |
| `requirements.txt` | The Python packages needed |

## Setup

Install Python 3, then run this in the project folder:

    pip install -r requirements.txt
    pip install qqmusic-api-python    (optional, adds QQ Music lyrics)

For the userscript, install the Tampermonkey browser extension, create a new script, paste in the contents of
`flactagger-cov.user.js` and save.

## Run

    python flactagger.py "D:/Music" --contact you@example.com --save-config

Your browser opens http://127.0.0.1:8765/. After `--save-config`, `python flactagger.py` is enough.

## How it works

**Audit.** Lists albums whose cover is missing or has a side under 2000 px, and songs without word-by-word
lyrics. Lyrics in `.lrc` and `.ttml` files next to a song count.

**Covers.** You pick every cover yourself: on [Cover Search Engine](https://covers.musichoarders.xyz), or by
pasting, dropping or uploading an image. It is written straight away, at any size or shape. You can go through
missing covers one by one, or paste a list of albums or songs and search those.

While a cover is being written, a banner and the tab title show the progress and then the result.

**Lyrics.** Searches lrc.red first, then LRCLIB, Musixmatch, NetEase, QQ Music and Kugou. Line-by-line lyrics
are used only for songs that have none. Results are written when you press the write button.

**SYNCEDLYRICS cleanup.** "Find redundant SYNCEDLYRICS tags" lists songs whose LYRICS tag is word-by-word but whose
SYNCEDLYRICS tag is not. Untick any you want to keep, then remove the rest. Writing word-by-word lyrics also removes
such a tag. Both can be undone, and the cleanup does not take albums off the audit.

**What leaves the audit.**

- Albums written to (cover or lyrics), until you undo the write
- Albums you pressed "Skip for now" on (delete `.flactagger/skipped.json` to bring them back)
- "Keep current cover" removes an album from the cover list only

**Safety.** Each write is backed up in `.flactagger/backup` inside your music folder. Use the Undo button, or:

    python flactagger.py --undo "D:/Music/.flactagger/backup/<timestamp>"

## Tip: split screen

Put the flactagger tab and the Cover Search Engine tab side by side for a seamless experience. Use your browser's
split view if it has one, or drag the search tab out into its own window and place the two windows next to each
other. You can then click a cover on one side and watch flactagger write it and move to the next album on the other.

## Full report

    python flacaudit.py "D:/Music"

Opens a searchable page of all problem files, including skipped and changed albums. It never edits music.

## P.S.
Guys, please don't blame me for using AI, I'm just a 17 year old preparing for entrance exams, I don't even know how to code TT
