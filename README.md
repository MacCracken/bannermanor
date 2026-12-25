# BannerManor

`figlet`-equivalent ASCII-art banner generator for MOTDs, script
intros, splash text — in
[Cyrius](https://github.com/MacCracken/cyrius). Binary: **`bnrmr`**
(vowel-dropped per the `commandress` → `cmdrs` compression pattern).

## The frame

*Banner* (heraldic flag, welcome announcement, MOTD) + *Manor* (the
lord's estate, the home one returns to) = the heraldic welcome
ceremony at the entrance to your digital home. The MOTD as the banner
unfurled at the manor gate when the lord arrives. Every login = arriving
back at your manor with your banner being raised.

The mechanical lane is *what BannerManor does* (figlet-equivalent);
the manor-gate framing is *what BannerManor is*.

## Positioning

Fourth member of the terminal-aesthetics set:

- [`commandress`](https://github.com/MacCracken/commandress) (`cmdrs`) — prompt rendering
- [`darshini`](https://github.com/MacCracken/darshini) — file listing display
- [`hapi`](https://github.com/MacCracken/hapi) — dotfile / symlink management
- **`BannerManor`** (`bnrmr`) — ASCII banner generation
- [`iam`](https://github.com/MacCracken/iam) — system info / login MOTD

## Status

**1.11.0**. Stable. CLI flag surface, CYML font format (schema 1),
default font set, and `.flf` adapter contract are all frozen at their
v1.0.0 shape — see the v1.0.0 [`Breaking`](CHANGELOG.md) section for
what locked.

## Quick usage

```sh
bnrmr "AGNOS"                          # default font (block), full width
bnrmr --font slim "HELLO"              # narrower font from the default set
bnrmr --font big "1.0"                 # chunky 7×7 banner
bnrmr --font clean "Welcome home"      # real lowercase, with descenders
bnrmr --align center --color cyan "WELCOME"
bnrmr --font ./modular.flf "BNRMR"     # legacy .flf path
bnrmr --list-fonts                     # what's available, and where
BNRMR_FONTS=~/fonts bnrmr -f mine HI   # a font of your own
```

`--font NAME` looks for `NAME.cyml` in `$BNRMR_FONTS`, then `./fonts`,
then `<prefix>/share/bannermanor/fonts` beside an installed
`<prefix>/bin/bnrmr`; `block` is also built in, so `bnrmr -f block`
works anywhere (since 1.6.0, [ADR 0003](docs/adr/0003-font-search-path.md)).

Errors go to stderr with exit 1, and so does a failed write, so
`bnrmr --font "$FONT" "$HOST" > /etc/motd` never puts an error message
into the file, and a full disk is not reported as success (since 1.5.0).

The banner clamps to the terminal width by default; piped or
redirected output (`bnrmr ... | cat`) emits the full untruncated banner.
On AGNOS bnrmr asks the kernel what fd 1 is
([ADR 0004](docs/adr/0004-terminal-probes-ask-about-fd-1.md)): the console
is a terminal (since 1.7.0), and so is a terminal emulator's window (since
1.11.0, on agnos 1.57.17 or later), cut to that window's own width. A
redirected banner is uncut there too.

## v1.0 contract

The frozen surface:

- **CLI flags**: `--font` (`-f`), `--width` (`-w`), `--align`,
  `--pad`, `--color`, `--list-fonts`, `--help` (`-h`), `--version`.
- **Default font set** (in-tree): `block` (5×5), `slim` (4×5),
  `big` (7×7) — all with full printable-ASCII coverage and
  lowercase-folds-to-uppercase behavior. The freeze lets fonts be added
  in 1.x: `clean` (7×8, since 1.8.0) has real lowercase with descenders.
- **CYML font format**, schema 1 — see
  [`docs/adr/0001-cyml-font-format.md`](docs/adr/0001-cyml-font-format.md).
  Authoring walkthrough at [`docs/guides/fonts.md`](docs/guides/fonts.md).
- **Legacy `.flf` read path** — `--font path.flf` loads any figlet
  font that fits the 128-col × 64-row envelope (64 × 32 through 1.4.2). Uniform-width fit,
  no smushing, ASCII 32..126, 1 MB file cap.
- **Color via [darshana](https://github.com/MacCracken/darshana)** —
  16 ANSI named colors + `rainbow`. Written only to a terminal, never
  into a pipe or a file. On AGNOS that means the console (since 1.7.0) and
  a terminal emulator's window (since 1.11.0).

## Build

```sh
cyrius deps                            # resolve stdlib + darshana + bayan-cyml + cmdit
cyrius build src/main.cyr build/bnrmr  # compile (binary: bnrmr)
cyrius test                            # 3341 assertions
sh scripts/golden.sh                   # the frozen-output contract, byte for byte
cyrius fuzz tests/bannermanor.fcyr     # font-parser regression gate
cyrius bench tests/bannermanor.bcyr    # render path, CPU and write side
```

Toolchain pin: `cyrius = "6.7.24"` in `cyrius.cyml` is the source of
truth.

## Install

```sh
sh scripts/install.sh            # /usr/local: bin/bnrmr, share/bannermanor/fonts, man page
sh scripts/install.sh ~/.local   # any prefix works; no configuration needed
```

Or download a release tarball and unpack it anywhere: it holds the same
`bin/`, `share/bannermanor/fonts/` and `share/man/man1/` layout, and its
`bin/bnrmr` finds the fonts beside it. `man bnrmr` (or
`man -l man/bnrmr.1` in a checkout) documents everything.

## Docs

- [`CHANGELOG.md`](CHANGELOG.md) — per-release history
- [`docs/guides/`](docs/guides/) — getting started, font authoring
- [`docs/adr/`](docs/adr/) — design decisions (why X over Y)
- [`docs/development/state.md`](docs/development/state.md) — live state snapshot
- [`docs/development/roadmap.md`](docs/development/roadmap.md) — what ships next, and why
- [`docs/benchmarks.md`](docs/benchmarks.md) — render-path benchmark trend
- [`docs/architecture/`](docs/architecture/) — non-obvious invariants
- [`docs/audit/`](docs/audit/) — security audit reports

## License

GPL-3.0-only
