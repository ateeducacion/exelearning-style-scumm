# SCUMM Adventure

eXeLearning style plus an example unit about *el ciclo del agua*.

- `theme/` is the source of the style and the only thing in the release ZIP. The repo root is the
  example: an unzipped ELPX that `github-proxy.exelearning.dev` zips on demand. There is no committed
  `.elpx`.
- Style changes go in `theme/style.css` and `theme/style.js`. Reload the page served from the repo
  root (`python3 -m http.server`); there is no build step.
- Never edit `libs/`, `idevices/`, `html/`, `index.html` or `content.xml` by hand: each export
  replaces them.
- Do not change eXeLearning or the other style repositories to fix this one.
- To try the style in the app, symlink it and run `make up-local` there. Never commit the symlink:
  `ln -s "$PWD/theme" /path/to/exelearning/public/files/perm/themes/base/scumm`
- The theme contract (`config.xml`, `style.css`, `screenshot.png`, icon names) is enforced by
  `src/shared/parsers/theme-parser.ts` in eXeLearning. An icon's file name without extension is what
  projects store in `<iconName>`, so renaming one breaks existing content.

## What a refactor must keep

- Fixed pixel-art scene behind the content. The cloud drift stops with `prefers-reduced-motion`.
- Day and night modes through `html.exe-dark-mode`, like the `flux` and `universal` themes.
- Bottom panel (`.scumm-panel`, `z-index: 35`): nine verbs, sentence bar, inventory and compass. It
  stays below the tweaks panel, the fade and the intro.
- CRT scanlines, page fade (`.scumm-fade-overlay`) and a LucasArts-style intro (`#scummIntro`) once
  per session. All of them respect `prefers-reduced-motion`.
- Hard pixel shadows: no blur and no `border-radius`.
- The script works with or without jQuery and loads nothing remote.
- The LucasArts fonts have no `ñ á í ó ú ¿ ¡`. Keep the VT323 fallback before `"Courier New"` in every
  `--scumm-font*` stack, and check the coverage of any new font with
  `fc-scan --format "%{charset}\n" <font.otf>`.

## Storage keys

Clear them before checking the visual state:

- `localStorage.exeScummTweaks`: JSON with `panel`, `scanlines` and `dark`.
- `localStorage.exeDarkMode`: `on` for night mode.
- `sessionStorage.scummIntroShown`: set once the intro has played.

## Regenerate the example

```bash
python3 scripts/build_water_cycle.py          # writes /tmp/water-cycle.elp
make -C /path/to/exelearning export-elpx FORMAT=elpx \
  INPUT=/tmp/water-cycle.elp OUTPUT=/tmp/water-cycle.elpx THEME=scumm

cd /absolute/path/to/exelearning-style-scumm   # check it before the rm
rm -rf content content.dtd content.xml html idevices index.html libs search_index.js
unzip -q -o /tmp/water-cycle.elpx -x "theme/*"   # never overwrite theme/

# Load the example-only "Edit with eXeLearning" link again (idempotent)
perl -0777 -pi -e 's#</head>#<script src="edit-in-exelearning.js" defer></script>\n</head># unless /edit-in-exelearning\.js/' index.html
perl -0777 -pi -e 's#</head>#<script src="../edit-in-exelearning.js" defer></script>\n</head># unless /edit-in-exelearning\.js/' html/*.html
```

- `build_water_cycle.py` reads the 11 source illustrations from a hard-coded `imagenes-generadas/`
  folder that is not in the repo. Without it the script only prints `WARN: missing` and the unit
  comes out with no images: fix `images_src` first.
- An agent's shell may reset its directory between calls. Run the `cd` and the `rm` in the same
  call: a previous session wiped another checkout this way.
- The edit link belongs to the published example only. It lives in `edit-in-exelearning.js`; never
  put it in `theme/`, or every resource exported with the style would show it. The release workflow
  fails if `style.js` or `style.css` mention `exe-open-exelearning`.

## Release

Push a `vX.Y.Z` tag. `release.yml` zips `theme/`, without `demo.html`, as
`exelearning-style-scumm-<version>.zip`.

## Open work

From the first session; check each one before starting, since some may be done: SCUMM-style
illustrations for the 11 pages, small-screen layout of the tweaks and bottom panels, and the colours of
the editor buttons over `.box-head`.

## Licences

Original content is CC0. The LucasArts SCUMM fonts are for non-commercial use (scummbar.com), VT323 keeps
the OFL, and the bundled eXeLearning files keep their own licences.
