# Contributing to GFlow4AI

Thank you for helping. Issues and pull requests are welcome in English or Vietnamese.

## Before you start

- For bugs, include the app version, operating system, chip, steps to reproduce, expected result and actual result. For Chrome or API problems on macOS, include the failing step from the [local check](README.md#check-your-mac). Leave out raw reports and personal paths.
- **Never post secrets.** No Google passwords or cookies, proxy credentials, API keys (`fsk_…`), tunnel tokens or unblurred screenshots of them. Security problems go through [SECURITY.md](SECURITY.md), not public issues.
- **Bigger changes:** open an issue first so we can agree on the approach before you spend time on it.

## What we will not merge

GFlow4AI drives the user's own signed-in Google Flow session in the Chrome they installed. Changes that spoof browser fingerprints, patch Chromium, solve or bypass CAPTCHAs, get around Google's limits or policies, share accounts, or submit an already-accepted Flow job a second time are out of scope.

## Project layout

| Folder | What lives there |
| --- | --- |
| `desktop/` | The Electron app for macOS and Windows, with its own package and tests. See the [Mac setup guide](README.md#run-on-your-mac) or [desktop notes in Vietnamese](desktop/README.md). |
| `src/studio/` | Every app screen (React), used by both the desktop renderer and the `/studio` web sample. No Electron or Node imports here; screens talk to the `StudioApi` interface in `src/studio/api.ts`. |
| `src/studio/domain/` | Pure rules shared by UI, sample and desktop (proxy parsing, credit rules, Flow model registry, remote-access checks). Every rule has a test next to it. |
| `src/studio/guide/` | The user guide, English and Vietnamese, shown in the app and on the website. |
| `src/site/`, `src/routes/` | The website. |

## Development

```bash
# website + shared UI
bun install
bun run test
bun run dev            # http://localhost:8080 — the app UI with sample data is at /studio

# desktop app
cd desktop
bun install            # ELECTRON_SKIP_BINARY_DOWNLOAD=1 if you only run tests
bun run typecheck
bun run test
```

## Pull requests

Target the `macos` branch of [this fork](https://github.com/kyle-bartlett/gflow4ai) for Mac changes. For changes to the original project, see [upstream guidelines](https://github.com/andrew-babo/gflow4ai/blob/main/CONTRIBUTING.md).

- Keep a pull request to one change. Add or update a test for any rule you change (credit maths, queue behaviour, proxy handling, API permissions).
- Interface text exists in English and Vietnamese — add both.
- Flow must be recognised by icons and layout, not by words, so accounts in any language keep working.
- Colours come from the tokens in `src/studio/studio.css`; do not hard-code colours in components.
- Do not add Electron, native or browser-automation dependencies to the root package; they belong in `desktop/`.
- CI must pass: tests, type check and build for both packages.

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE).
