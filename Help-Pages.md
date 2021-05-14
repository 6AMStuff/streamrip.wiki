These can be accessed using the `--help` option. They are put here for convenience.

```
❯ rip --help
Usage: rip [OPTIONS] COMMAND [ARGS]...

  Streamrip: The all-in-one Qobuz, Tidal, SoundCloud, and Deezer music
  downloader.

  To get started, try:

      $ rip -u https://www.deezer.com/en/album/6612814

  For customization down to the details, see the config file:

      $ rip config --open

Options:
  -c, --convert CODEC  alac, mp3, flac, or ogg
  -u, --urls URLS      Url from Qobuz, Tidal, SoundCloud, or Deezer
  -q, --quality INT    0: < 320kbps, 1: 320 kbps, 2: 16 bit/44.1 kHz, 3: 24
                       bit/<=96 kHz, 4: 24 bit/<=192 kHz

  -t, --text PATH
  -nd, --no-db
  --debug
  --version            Show the version and exit.
  --help               Show this message and exit.

Commands:
  config    Manage the streamrip configuration file.
  discover  Search for albums in Qobuz's featured lists.
  filter    Filter an artists discography (qobuz only).
  lastfm    Search for tracks from a last.fm playlist on a given source.
  search    Search and download media in interactive mode.
```

```
❯ rip config --help
Usage: rip config [OPTIONS]

  Manage the streamrip configuration file.

Options:
  -o, --open       Open the config file
  -d, --directory  Open the config directory
  -q, --qobuz      Set Qobuz credentials
  -t, --tidal      Re-login into Tidal
  --reset          RESET the config file
  --help           Show this message and exit.
```

```
❯ rip discover --help
Usage: rip discover [OPTIONS]

  Search for albums in Qobuz's featured lists.

  Avaiable options for `--list`:

      * most-streamed

      * recent-releases

      * best-sellers

      * press-awards

      * ideal-discography

      * editor-picks

      * most-featured

      * qobuzissims

      * new-releases

      * new-releases-full

      * harmonia-mundi

      * universal-classic

      * universal-jazz

      * universal-jeunesse

      * universal-chanson

Options:
  -l, --list TEXT
  --help           Show this message and exit.
```

```
❯ rip lastfm --help
Usage: rip lastfm [OPTIONS] URL

  Search for tracks from a last.fm playlist on a given source.

  Examples:

      $ rip lastfm https://www.last.fm/user/nathan3895/playlists/12059037

      Download a playlist using Qobuz as the source

      $ rip lastfm -s tidal
      https://www.last.fm/user/nathan3895/playlists/12059037

      Download a playlist using Tidal as the source

Options:
  -s, --source TEXT  Qobuz, Tidal, Deezer, or SoundCloud. Default: Qobuz.
  --help             Show this message and exit.
```

```
❯ rip search --help
Usage: rip search [OPTIONS] [QUERY]...

  Search and download media in interactive mode.

  The QUERY must be surrounded in quotes if it contains spaces. If your
  query contains single quotes, use double quotes, and vice versa.

  Example usage:

      $ rip search 'fleetwood mac rumours'

      Search for a Qobuz album that matches 'fleetwood mac rumours'

      $ rip search -t track 'back in the ussr'

      Search for a Qobuz track with the given query

      $ rip search -s tidal 'jay z 444'

      Search for a Tidal album that matches 'jay z 444'

Options:
  -t, --type TEXT    album, playlist, track, or artist
  -s, --source TEXT  qobuz, tidal, soundcloud, or deezer
  --help             Show this message and exit.
```