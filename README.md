<h1>
  <img src="docs/logo.svg" alt="mw — Music Wrapped" width="400">
</h1>

Your own "Wrapped" from your Spotify, YouTube Music and Better Together data: total minutes, minutes per month, top artists and top songs, for any date range you want. It creates a 1080×1920 vertical image ready to share from your phone.

Everything runs locally: your data never leaves your computer. The only downloads are the shared [song database](data/README.md) and, for names in scripts like Japanese, Arabic or emoji, the fonts to draw them (no data of yours is sent); `--offline` skips them.

- [Use it in the browser](#use-it-in-the-browser)
- [Samples](#samples)
- [Installation](#installation)
- [Prerequisites](#prerequisites)
- [Running](#running)
- [How it counts](#how-it-counts)
- [Development](#development)
- [Credits](#credits)

## Use it in the browser

The easiest way, with nothing to install: open **[lulivi.github.io/mw](https://lulivi.github.io/mw/)**, add your [Spotify, YouTube and Better Together data](#prerequisites), choose the options and download the image (or share it, on a phone). It runs this same program in your browser, so your files are never uploaded and the image is the same as from the command line. How it works: [docs/web.md](docs/web.md).

## Samples

Made from a fictional listening history (2021–2025; YouTube Music from 2024).

<p>
  <a href="docs/samples/year.png"><img src="docs/samples/year.png" width="200" alt="Sample 1: 2025, Spotify only"></a>
  <a href="docs/samples/range.png"><img src="docs/samples/range.png" width="200" alt="Sample 2: Jun 2024 to May 2025, both sources"></a>
  <a href="docs/samples/history.png"><img src="docs/samples/history.png" width="200" alt="Sample 3: whole history, by year"></a>
  <a href="docs/samples/minutes.png"><img src="docs/samples/minutes.png" width="200" alt="Sample 4: 2025 ranked by minutes"></a>
  <a href="docs/samples/top10.png"><img src="docs/samples/top10.png" width="200" alt="Sample 5: 2025, top 10"></a>
</p>

1. One year, Spotify only: `--spotify <folder> --year 2025` (no `--ytm`)
2. Custom range, both sources (estimated minutes): `--from 2024-06-01 --to 2025-05-31 --color purple`
3. Whole history; past 24 months the chart goes by year: `--color blue`
4. Top lists by minutes: `--year 2025 --rank-by minutes --color green`
5. Top 10 lists, with the date and totals beside the figure: `--year 2025 --top 10 --color pink`

## Installation

Download the latest release into the current directory:

**Linux and macOS**

```bash
curl -fsSL https://raw.githubusercontent.com/lulivi/mw/main/scripts/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/lulivi/mw/main/scripts/install.ps1 | iex
```

They check the download against its checksum and overwrite any `mw` already there. Or pick the prebuilt binary yourself:

- macOS (Apple Silicon): [mw-aarch64-apple-darwin.tar.gz](https://github.com/lulivi/mw/releases/latest/download/mw-aarch64-apple-darwin.tar.gz)
- macOS (Intel): [mw-x86_64-apple-darwin.tar.gz](https://github.com/lulivi/mw/releases/latest/download/mw-x86_64-apple-darwin.tar.gz)
- Windows (x64): [mw-x86_64-pc-windows-gnu.zip](https://github.com/lulivi/mw/releases/latest/download/mw-x86_64-pc-windows-gnu.zip)
- Linux (x64, static): [mw-x86_64-unknown-linux-musl.tar.gz](https://github.com/lulivi/mw/releases/latest/download/mw-x86_64-unknown-linux-musl.tar.gz)
- Linux (arm64, static): [mw-aarch64-unknown-linux-musl.tar.gz](https://github.com/lulivi/mw/releases/latest/download/mw-aarch64-unknown-linux-musl.tar.gz)

Extract it to get `mw` (`mw.exe` on Windows); each archive has a `.sha256` next to it. The binaries aren't signed: on macOS, run `xattr -d com.apple.quarantine mw` once if it refuses to open.

With Rust installed, you can instead run `cargo install --git https://github.com/lulivi/mw`.

## Prerequisites

<!-- Same steps as web/www/index.html: change both. -->

### Spotify

1. Open spotify.com/account/privacy in a browser (a phone browser works too).
2. Under "Download your data", tick **Extended streaming history** and click "Request".
3. Confirm the request from the email Spotify sends you. The ZIP can take up to 30 days.
4. Use the ZIP as is (`mw` reads it), or its `Streaming_History_Audio_*.json` files.

The basic history ("Account data", `StreamingHistory_music_*.json`) also works, but it only covers the last year.

### YouTube Music

1. On takeout.google.com, click "Deselect all" and tick only **YouTube and YouTube Music**.
2. Under "All YouTube data included", keep only **history**.
3. Under "Multiple formats", change history from HTML to **JSON**.
4. Use the ZIP as is (`mw` reads it), or `watch-history.json` from it. `My Activity.json` from "My Activity" → YouTube works too, under any name.

### Better Together

In [Better Together](https://github.com/lulivi/bt), click "Download my history" and use the `bt-history-<name>.json` file as is.

## Running

```bash
# 2025 with both sources combined, straight from the ZIPs
./mw --spotify ./my_spotify_data.zip --ytm ./takeout-20250101T000000Z-001.zip --year 2025

# A custom range, Spotify only, terminal only
./mw --spotify ./my_data/spotify --from 2024-06-01 --to 2025-05-31 --no-image

# Better Together alone, or with the others
./mw --bt ./bt-history-alice.json --spotify ./my_data/spotify

# Your whole history (no dates)
./mw --spotify ./my_data/spotify --ytm ./my_data/watch-history.json
```

On Windows use `mw.exe`; after `cargo install`, just `mw`. Run `mw --help` for every option.

## How it counts

- Spotify plays shorter than 30 seconds don't count (they're skips), same as the official Wrapped. Podcasts and audiobooks are ignored.
- YouTube Music doesn't record how long you listened to each song, only that you played it. Each play counts `--ytm-avg-minutes` minutes, which is why the total is marked as estimated when YouTube Music is included ("≈" in the terminal, a note under the image on the web page).
- Songs in the [song database](data/README.md) count their song length instead, assuming you listened to the whole song. A play is matched by video ID (then the database names replace the Takeout ones, which carry wording like "Watched" in your account language) or else by artist and title. `mw` keeps a copy of the database in your cache folder and, on every run, downloads it again only if it changed: with no connection it uses that copy, and with no copy every play keeps the estimate. `--offline` uses only the copy; `--db <URL|PATH>` reads another database.
- Better Together plays count the time you listened, like Spotify's, shown as "Better Together". They are not matched with your YouTube history, so a song you played in both counts in both.
- Artists and songs are merged across sources ignoring case, accents and YouTube add-ons like " - Topic" or "(Official Video)".

## Sharing song lengths

YouTube Music doesn't say how long a song is, so `mw` looks it up in the shared
[song database](data/README.md). You can help fill it. Nothing about what you
listened to or when leaves your computer: only artists, titles and lengths.

Pass the exports you have, one or both:

```bash
./mw db export --spotify ./my_data/spotify --ytm ./my_data/watch-history.json
```

From Spotify and Better Together (`--bt <file>`) it shares the lengths of the songs you played to the end
(`spotify-durations-….json`, `bt-durations-….json`); from YouTube Music, the songs the database is
missing (`ytm-missing-….json`). Each file has only the songs the database
doesn't have yet. Send them to the maintainer; there's nothing to edit. Spotify needs the Extended streaming history.

How the files are checked and added: [docs/reviewing-contributions.md](docs/reviewing-contributions.md).

## Development

```bash
cargo build --release              # target/release/mw
cargo run --release -- --help      # build and run with arguments
./scripts/test.sh                  # cargo test
./scripts/lint.sh                  # cargo fmt --check + clippy + shellcheck + actionlint, as CI runs them
./scripts/samples.sh               # regenerate docs/samples/ after changing the image
./scripts/web.sh                   # build the web page into target/web (see docs/web.md)
./scripts/dist.sh [target…]        # cross-compile release archives into dist/ (host's target by default; needs Docker)
```

Layout: `src/sources/` (one reader per service, which tells the files apart by their contents and opens ZIPs) → `model.rs` (`Play`) → `stats.rs` (filters and aggregates) → `render.rs` (SVG → PNG with resvg). `songdb.rs` loads the song database and applies its lengths, `lengths.rs` measures song lengths from Spotify full plays and defines the contribution file, `musicbrainz.rs` looks up song lengths for `mw db resolve`, and `normalize.rs` builds the keys that merge artists and songs. The fonts are embedded in the binary so the image looks the same everywhere, except the fallback fonts in `assets/fonts/` for the characters Inter lacks: `mw` downloads only the ones a name on the image needs, from `main`, and keeps them in `<cache folder>/mw/fonts/` (with `--offline`, or when the download fails, those characters show as boxes). `main.rs` is the command line; the rest is a library that `web/` compiles to WebAssembly for the web page.

## Credits

- The mw logo and favicons, by [Lorena Jiménez](https://github.com/Lorena-J).
- [Inter](https://github.com/rsms/inter) (Regular and Bold), Copyright (c) 2016 The Inter Project Authors, SIL Open Font License 1.1: `assets/OFL-Inter.txt`.
- [Tiny5 Mono](https://github.com/Gissio/font_Tiny5Mono) Regular, for the main figure, SIL Open Font License 1.1: `assets/OFL-Tiny5Mono.txt`.
- [Noto](https://github.com/notofonts) Sans CJK JP, Noto Emoji and Noto Sans Arabic, Hebrew, Thai, Devanagari, Bengali, Tamil, Armenian, Georgian, Ethiopic and Khmer (Regular), the fallback fonts in `assets/fonts/`, SIL Open Font License 1.1: `assets/OFL-Noto.txt`.
