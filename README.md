# GFlow4AI for Mac

Queue images and videos in Google Flow, watch your Chrome profiles side by side, and save the results to a local library. Use Flow Studio directly or connect an agent over MCP or REST.

**[Try the demo](https://gflow4ai.andrewbabo.com/studio?lang=en)** · **[Build from source](#run-on-your-mac)** · **[Intel and Apple Silicon status](#which-mac-do-you-have)** · [Windows edition](https://github.com/andrew-babo/gflow4ai)

[![Flow Studio’s browser wall showing three live previews and a fourth profile waiting for sign-in, using sample data](docs/assets/shots/browsers-wall.en.webp)](https://gflow4ai.andrewbabo.com/studio?lang=en)

*The browser wall in the interactive demo. It uses sample data, so you can explore without signing in.*

[Andrew Babo and contributors](https://github.com/andrew-babo/gflow4ai) built GFlow4AI. [Kyle Bartlett](https://github.com/kyle-bartlett) maintains this macOS fork and submitted the [Mac port upstream in PR #27](https://github.com/andrew-babo/gflow4ai/pull/27).

## Which Mac do you have?

Open **Apple menu → About This Mac**. Look for **Chip** or **Processor**.

| Mac | Build command | Verified on version 0.5.15 |
| --- | --- | --- |
| Apple Silicon (M-series) | `bun run mac:build:arm64` | Native arm64 app and disk image built and checked. Still needs a run on Apple Silicon hardware. |
| Intel | `bun run mac:build:x64` | Dev and packaged apps passed on macOS Ventura 13.7.8. Repeat tests under heavy load hit [Chrome timeouts](#check-your-mac). |

**Build from source for now.** This fork has no public Mac installer yet. The local check takes place before Google sign-in. A real Flow generation on Mac is still unverified.

## Run on your Mac

Install [Google Chrome](https://www.google.com/chrome/), [Node.js](https://nodejs.org/) 22.12 or newer and [Bun](https://bun.sh/). In Terminal, run these commands on macOS.

```bash
git clone --branch macos https://github.com/kyle-bartlett/gflow4ai.git
cd gflow4ai
bun install --frozen-lockfile
cd desktop
bun install --frozen-lockfile
bun run mac:dev
```

If the app opens in Vietnamese, choose **Cài đặt → Chung → Ngôn ngữ → English**. Flow Studio also looks for Chrome Canary and Chromium in your Applications folders. You can choose a custom browser in **Settings**.

### Make your first image

1. Open **Profiles → Add profile** and give the profile a name. Each profile has its own Chrome data folder.
2. Click **Sign in to Google**, sign in inside Chrome with your own Flow account, then click **Done**.
3. In **Studio**, choose **Image** and a model. Try *A paper sailboat in a rain puddle, photographed at street level*. Check the credit estimate before sending. Your account’s Flow access and limits apply.
4. Watch the job in **Queue** and open the finished file in **Library**. To watch Chrome itself, open **Browsers**.

Closing the window leaves Flow Studio running. Use **Command-Q** to quit and close its Chrome profiles. If a hidden Chrome preview stops animating, bring that window forward. Profiles and settings live in `~/Library/Application Support/Flow Studio`.

## Check your Mac

Want to try it without using Flow credits? Quit Flow Studio first, leave port `47831` free, and run this from `desktop/` after installing dependencies.

```bash
report_dir="$(mktemp -d)"
bun run mac:dev --self-test-local="$report_dir"
cat "$report_dir/report.json"
```

Look for `"failed": 0`. This starts the local API, checks MCP and REST, opens and closes disposable Chrome profiles, and captures a browser wall preview. It skips Google sign-in, Flow submissions and public tunnels.

**If Chrome times out**, try the check again when your Mac is less busy. On a heavily loaded Intel iMac we saw slow profile startup, a missing preview frame and a forced Chrome shutdown. The API checks still passed. If it happens again, [report the failing step](https://github.com/kyle-bartlett/gflow4ai/issues/new?template=bug_report.yml).

**Running on Apple Silicon?** [Share your test result](https://github.com/kyle-bartlett/gflow4ai/issues/new?template=mac_check.yml) with your chip, macOS version and which checks passed. A short summary is enough. Keep raw reports, personal paths, keys and cookies private.

## Build a Mac app

Quit the dev app, then run the command for [your chip](#which-mac-do-you-have) from `desktop/`. To build both architectures, run `bun run mac:build`. Open `desktop/release/` in Finder for the apps and DMGs. Local builds use ad-hoc signing and have no Apple notarization or automatic updates.

## Connect an agent

The local API is off by default. In **Settings → API & agent**, turn on **Enable API server** and choose **Create key**. Keep the key in your client’s private settings. Configure the client to send the key as a bearer token.

| Connection | Address on this Mac |
| --- | --- |
| MCP over HTTP | `http://127.0.0.1:47831/mcp` |
| REST status check | `GET http://127.0.0.1:47831/v1/status` |

For a first check, ask your connected agent to *list the available Flow profiles and tell me whether any jobs are queued*. See the [upstream client setup guide](https://gflow4ai.andrewbabo.com/agents) for configuration examples.

## Project links

- [Report a Mac bug](https://github.com/kyle-bartlett/gflow4ai/issues/new?template=bug_report.yml) · [Contribute](CONTRIBUTING.md) · [Security](SECURITY.md)
- [Original project and Windows downloads](https://github.com/andrew-babo/gflow4ai) · [Full feature guide](https://github.com/andrew-babo/gflow4ai/blob/f59c14e683b7ba7df1412496f8bebc94b6df58d5/README.md#what-you-can-do) · [Tiếng Việt](docs/README-vi.md) · [Screenshot credits](docs/assets/README.md)
- [MIT license](LICENSE) · Copyright © 2026 Andrew Babo

This is an independent community project. Google does not maintain or endorse it.
