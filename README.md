# pirbaba-registry

The hosted package registry for the [Pirbaba](https://github.com/Pirbaba-lang/pirbaba-lang)
programming language, served as static files by GitHub Pages:

**Registry URL: `https://pirbaba-lang.github.io/pirbaba-registry`**

## Consume

```sh
export PIRBABA_REGISTRY=https://pirbaba-lang.github.io/pirbaba-registry
pirbaba search gui
pirbaba info gui
pirbaba add gui@0.14.3        # Linux GUI library
pirbaba fetch
pirbaba build main.prr app    # use gui;
# Windows target:  pirbaba add gui_win32@0.14.3 && pirbaba fetch
#                  pirbaba build --target windows main.prr app.exe
# macOS target:    pirbaba add gui_cocoa@0.14.3 && pirbaba fetch
#                  pirbaba build --target macos main.prr app
```

Offline/local use also works: clone this repo and point
`PIRBABA_REGISTRY` at the clone directory (the repo root is a
local-directory registry too).

## Packages

| package | latest | licence | description |
|---|---|---|---|
| `clap` | 0.5.0 | MIT | clap 4 CLI argument parser clone in Pirbaba; trilingual API |
| `gui` | 0.14.3 | MIT | Pirbaba GUI library: native X11/Wayland window, renderer, widgets, Bangla shaping; trilingual API |
| `gui_win32` | 0.14.3 | MIT | Pirbaba GUI Windows (Win32) window backend, subset target |
| `gui_cocoa` | 0.14.3 | MIT | Pirbaba GUI macOS (Cocoa) window backend, subset target |

`gui` 0.14.0 is **yanked** (candles move-out bug, fixed in
0.14.1); yanked versions are excluded from new resolution,
existing locks still fetch them. Versions are immutable:
a published `<name>/<version>` tree never changes; fixes
ship as a new version. Packages are source-only (prebuilt
`.prlib` publishing is blocked on compiler caps — see
pirbaba-gui `docs/PUBLISHING.md`). **0.14.3 is
Ed25519-signed** (depth15); project public key in
`keys/gui-signing.pub`:

```
e331d60d5b798deeb11de1b02d59dabb764071918b9af15bc8330dffea8ab709
```

Verify: `PIRBABA_ED25519_PUBKEY=<hex> pirbaba add gui@0.14.3`.
Versions <=0.14.2 are unsigned.

## How it works

The Pirbaba HTTP registry protocol read path is plain GETs
(`GET /index/<name>`, `/packages/<name>/<version>/meta`,
`/packages/<name>/<version>/files[/<rel>]`, `/owners/<name>`,
`/search/<query>`), so a static file tree is a conforming
read-only registry. Layout:

- `<name>/<version>/` — package trees in local-directory
  registry format (source of truth, with `.pirbaba-*`
  checksum/yanked/description/license stamps), plus
  `.pirbaba-index/<name>` sparse index files.
- `index/`, `packages/`, `owners/`, `search/` — generated
  static HTTP tree (`scripts/build_static.prr`). The file
  list for a version is stored as `packages/<name>/<version>/files.html`
  and served at `GET .../files` via GitHub Pages
  pretty-URL serving, because a static tree cannot hold
  both a file `files` and a directory `files/`.
- `search/<token>` — one file per keyword token (package
  names + description words). Static hosting cannot answer
  arbitrary substring queries: a query that is not a
  generated token returns 404 and the client reports
  "registry has no search endpoint". Exact-name and
  keyword searches work (`search gui`, `search win32`,
  `search wayland`, ...).

## Publish (maintainers)

There is no anonymous publish API: publishing is a git
commit to this repo, which is also the audit trail.

```sh
# 1. publish into a clone of this repo (local-directory format)
cd your-package
pirbaba publish --registry /path/to/pirbaba-registry
# 2. regenerate the static HTTP tree
cd /path/to/pirbaba-registry
pirbaba build scripts/build_static.prr /tmp/build_static && /tmp/build_static .
# 3. commit + push; GitHub Pages redeploys automatically
git add -A && git commit -m "publish <name> <version>" && git push
```

Yank/unyank the same way (`pirbaba yank <name> <version>
--registry <clone>`, regenerate, commit, push). Never edit
a published version tree in place. Pages propagation can
take a minute or two after push.

## Honest limits

- Read-only static hosting; publish/yank/owners changes
  are git pushes by maintainers, not HTTP PUTs.
- Search answers keyword tokens only (above).
- Signed from gui/gui_win32/gui_cocoa 0.14.3 (above);
  older versions unsigned. Integrity is the sha256 tree
  checksum in `meta`/index and the consumer's
  `pirbaba.lock`, plus the Ed25519 signature when the
  consumer pins `PIRBABA_ED25519_PUBKEY`.
- No download counts, accounts, or categories — not
  crates.io.
- The pirbaba registry client has no proxy support yet
  (`HTTPS_PROXY` ignored, raw DNS + direct TCP): in a
  proxy-only network the hosted URL is unreachable from
  the client — use a local clone there until pirbaba-lang
  adds CONNECT proxy support.
