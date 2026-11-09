# Whale Companion

> A whale-girl companion for DeepSeek Harness: your account balance at a glance, with a face that changes.

[中文](README.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

![version](https://img.shields.io/badge/version-1.4.0-4FD1C5)
![license](https://img.shields.io/badge/license-MIT-blue)
![platform](https://img.shields.io/badge/platform-DeepSeek%20Harness-1E3A5F)
![art](https://img.shields.io/badge/art-fan--made%20%C2%B7%20non--commercial-FFB3C3)

![Sixteen whale-girl expressions](assets/gallery.webp)

## Highlights

- **Always there** — rendered in Harness' frame-wide `shell.overlay` layer. She survives session switches, the welcome screen and every panel; the layer is click-through, so she only ever occupies her corner.
- **Live balance** — reads the DeepSeek account wallets every 30 seconds, refreshes when the page becomes visible again, and on click.
- **Large** — a 204px portrait above a 38px balance figure, in a 234px-wide vertical card that grows upward instead of crowding the composer.
- **Sixteen expressions** — click for the next one, `Shift + click` for a random one; auto-in-order, auto-random or manual rotation, paused while you hover.
- **No dependencies, no build step** — plain JavaScript, images embedded as WebP data URIs, works offline.
- **No credentials** — the plugin never reads or stores a token; the balance request is made by Harness' own account service.

## Layout

```
        ┌──────────────────┐
        │                  │   204 × 204 rounded portrait
        │     whale-chan    │   click: next · shift+click: random
        │                  │
        └──────────────────┘
        ┌──────────────────┐
        │ Balance           │   23px label
        │ ¥0.00             │   38px figure
        │ + bonus ¥4.65     │   22px green (only when there is bonus credit)
        │ ‹  auto · order › │   22px controls (brighten on hover)
        └──────────────────┘
```

- Recharge funds and bonus credit are separate wallets, shown the same way the official account page does; only positive bonus credit is listed.
- Signed out (for example with only an API key): "sign in to see the balance".
- A failed read keeps the last amount and dims the card instead of flashing zero.
- Amounts longer than nine characters step down one size so they never overflow.

## Install

Requires DeepSeek Harness with the account feature available (the desktop app on Windows/macOS, or the Web UI).

**1. Through the UI (recommended)**

1. Download `whale-companion-1.4.0.zip` from [Releases](../../releases) and unzip it to a stable folder;
2. Open **Plugins → Add plugin** (or the arrow → **Install a third-party plugin**);
3. Paste the folder's absolute path, or this repository's Git URL, accept the trust prompt, install;
4. Refresh the page if nothing changed.

**2. Ask the agent**

> Install the local plugin bundle at `C:\Users\you\Documents\whale-companion`

The agent calls `plugin_manager`'s `install_bundle`; `application: applied` means it is live.

**3. npm / tarball**

```bash
pnpm add /path/to/whale-companion-1.4.0.tgz
```

Or rename the package to your own scope, publish it, and let friends install it by package name.

**Uninstall**: Settings → Plugins → disable or remove "Whale companion", or run `remove_bundle` for `@local/whale-companion`.

## Usage

| Action | Result |
| --- | --- |
| Left click the portrait | Next expression (restarts the auto timer) |
| `Shift` + click | Random expression |
| Hover the card | `‹` `›` and the mode button appear; auto rotation pauses |
| Click the mode button | auto · in order (60s) → auto · random → manual |
| Click the balance figure | Refresh now |

## About the balance

The balance comes from the signed-in DeepSeek account and has two wallets:

- **Recharge funds**: the main line, formatted to two decimals per currency;
- **Bonus credit**: the green `+ bonus` line, only when a positive bonus exists.

Neither one is "this session's spend"; use Harness' own usage indicator for that.

## Artwork and rights

All sixteen portraits come from the public fan archive [Blue Whale Archive](https://fisharchive.cc/#wall) (fisharchive.cc, by EDMOK):

- Source of truth: the archive's open manifest, [`stickers/index.json`](https://fisharchive.cc/stickers/index.json).
- Rule: a sticker is eligible only when its longer-to-shorter side ratio is **≤ 1.2**. The
  manifest currently lists 289 stickers and 208 qualify (165 squares plus 43 near-squares).
- Included: `004 008 009 033 056 071 073 080 084 089 099 104 107 184 185 187`, hand-picked
  from those 208 for expression range.
- Every art is centre-cropped to a square 420px WebP; the two near-squares (`008` at 0.91,
  `084` at 0.89) are cropped the most.

The archive publishes its material under CC BY-NC-SA 4.0 and keeps each artwork with its
own creator; the character 「蓝色大肥鱼 / 鲸鱼娘 / DeepSeek娘」 originates with 上善无形 and
the DeepSeek-element redesign with ZipZipPipe. This plugin is a personal, non-commercial
fan project and claims no rights over the art; commercial use needs the original authors'
permission. Full notice and takedown route: [NOTICE.md](NOTICE.md).

## FAQ

**Why do I only see ¥0.00 plus a bonus?**
The recharge wallet really is at zero; bonus credit is a separate wallet, exactly as the official account page shows it.

**Why is there no whale?**
Check that the plugin is enabled and the page was refreshed. Without a signed-in account the widget still renders, showing the sign-in hint instead of a figure.

**Does it upload my balance or credentials?**
No. The request goes through Harness' account service; the plugin only receives amounts and currencies, never a token, and reports nothing anywhere.

**Can I use my own images?**
Yes — edit the `ARTS` data URIs at the top of `client.js`. Square, at least 256px, compressed WebP works best.

**Does it get in the way?**
It occupies a 234 × ~400 strip in the bottom-right corner and sits below modals; an open right sidebar can be partly covered at its bottom edge.

## Development

```text
whale-companion/
├─ index.js            # Host half: empty apply; all rendering is on the client
├─ client.js           # Client half: UI, rotation, balance reads, embedded images
├─ cordis.patch.yml    # loader row inserted by the bundle
├─ assets/             # plugin icon and the sixteen-tile overview
├─ locale/             # Plugin Manager title and description
├─ docs/               # release copy and repo setup notes (not installed)
└─ package.json        # dsh.bundle / dsh.client declarations
```

- No build step. After editing `client.js`, reinstall the bundle (`remove_bundle` → `install_bundle`) and refresh; client bundles are cached per loader row.
- Only theme tokens (`--dsw-alias-*`) and plain React; no Harness Client packages are imported.
- See [CONTRIBUTING.md](CONTRIBUTING.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Latest: **1.4.0** — art source switched to the Blue Whale Archive; sixteen expressions re-picked under the 1:1.2 rule, embedded as 420px squares.

## License

- Code: [MIT](LICENSE)
- Artwork: original creators, non-commercial fan use, **not covered by MIT** (see [NOTICE.md](NOTICE.md))

---

<sub>Community plugin, not affiliated with DeepSeek. Harness plugin mechanics are documented by the Harness project itself.</sub>
