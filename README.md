# Ivory Dice / Dé ivoire

A small, independent six-sided dice plugin for [Island for Windows](https://github.com/HeyyCzer/windows-island). Click the ivory die to roll it; it spins in 3D, jumps, bounces and reveals the result. The last three rolls stay available when the panel is reopened.

**Version 0.1.0 · SDK 1.0 · No permissions · No runtime dependencies**

[Documentation française](README.fr.md) · [Changelog](CHANGELOG.md) · [Test notes](docs/TESTS.md)

![Ivory Dice showing a roll of six](docs/apercu-resultat.png)

*Actual Chromium rendering of the plugin, not a screenshot of the native Windows application.*

## Install from the marketplace

Once this repository is public and the files are on its default branch:

1. Open Island for Windows and go to **Settings → Plugins → Sources**.
2. Add this source: `Sasameche/windows-island-dice`.
3. Find **Ivory Dice / Dé ivoire** in the marketplace and install it.
4. Open the Dice / Dé module from the launcher. To pin it, use **Settings → Modules**.

This is an independent source, not part of the default official catalogue. No rebuild of Island for Windows is needed.

## Install locally (developer mode)

Download and extract [ivory-dice-0.1.0.zip](packages/ivory-dice-0.1.0.zip) into a permanent folder. In **Settings → Plugins → Developer mode → Choose…**, select its `plugin.json`. You can also select `plugins/ivory-dice/plugin.json` directly from a checkout of this repository.

## Features

- Six CSS 3D faces, with a 1.15-second roll animation and a subtle bounce.
- Unbiased random results generated with `crypto.getRandomValues` and rejection sampling.
- Three most recent rolls saved through the host's storage SDK.
- Keyboard-operable controls and reduced-motion support.
- No network, external assets, background process or extra permissions.

The panel interface is currently in French; the marketplace metadata is available in English and French. The motion is visually simulated, not a physics engine.

## Development and validation

Open `apercu.html` locally in a browser to preview the panel. This standalone preview keeps its history only in memory.

Node.js 18+ and Python 3 are needed only for development:

```sh
npm run validate
npm test
python tools/check_catalogue.py
```

Optional browser tests:

```sh
python -m pip install playwright
python -m playwright install chromium
python tests/browser_test.py
```

The [CI workflow](.github/workflows/checks.yml) runs local checks, package integrity checks, the upstream official manifest validator, and browser tests when it runs on GitHub. See [test notes](docs/TESTS.md) for what has actually been tested locally. Native Windows Island / WebView2 integration still needs a real-device test.

The plugin is located in `plugins/ivory-dice/`. The source index (`island-plugins.json`) and the ZIP in `packages/` are checked in deliberately so the marketplace can fetch them over HTTPS without a separate release service. Do not edit the installed package without bumping its version before publishing an update. See [publication instructions](docs/PUBLICATION.md) for repository setup and future releases.

## Upstream references

- [Plugin SDK and sandbox](https://github.com/HeyyCzer/windows-island/tree/main/docs/plugins)
- [Publishing a plugin source](https://github.com/HeyyCzer/windows-island/blob/main/docs/plugins/publishing.md)
- [Official plugin catalogue](https://github.com/HeyyCzer/windows-island-plugins)
