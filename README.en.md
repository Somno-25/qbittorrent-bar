# qBittorrent for Metrix.Bar

[简体中文](README.md) | English

A native [Metrix.Bar](https://metrix.bar) dashboard for qBittorrent: watch transfer speeds in the
menu bar, manage the queue from a flyout panel, and add `.torrent` files by dropping them on the
icon.

Everything runs locally. The dashboard talks directly to your qBittorrent WebUI; no data goes
through any third-party service, and credentials live in the macOS/Windows keychain.

Available in the registry:

```text
metrixbar://install/qbittorrent?registry_url=https%3A%2F%2Fawesome.metrix.bar%2Fdashboards%2Findex.json
```

Or open the detail page at [awesome.metrix.bar](https://awesome.metrix.bar/dashboards/qbittorrent)
and choose **Install**.

## Preview

The panel in light and dark themes (sample data):

| Light | Dark |
| --- | --- |
| ![Panel in light theme](previews/preview-1.png) | ![Panel in dark theme](previews/preview-2.png) |

## Features

**Menu bar**

- Default `auto` mode shows `↓ 12.3 MB/s` while downloading, `↑ 480 KB/s` while only seeding, and
  `空闲` when idle
- Can be pinned to download rate, upload rate, or active torrent count instead
- On a failed refresh the last value stays visible and the icon is marked with an error, rather
  than going blank

**Panel**

- Speed overview: live download and upload rates plus connection status (connected / firewalled /
  disconnected)
- Torrent list: name, state badge (downloading, seeding, idle seeding, stalled, checking, queued,
  paused, error), progress bar with percentage, live ↓/↑ rates and remaining time
- One button per row pauses or resumes that torrent without opening the WebUI
- The progress bar **turns green once complete** and uses the accent colour while in progress
- Row count is configurable (1–40) and **the panel height follows it**; the remainder is summarised
  as "N more torrents not shown", with the total count and "N transferring" in the list header
- Footer: today's and all-time upload/download totals, free disk space, and an alternative speed
  limits switch
- First load shows "Connecting…"; a failed connection shows the reason and a Retry button rather
  than a blank panel

**Interactions**

- Drag and drop `.torrent` files onto the menu bar icon, optionally into a configured save path;
  up to 20 files at once, each validated, with a combined result ("added 3 torrents, 1 failed") and
  a reason for any failure
- OS share menu: pick "Add to qBittorrent" in a browser or any app to send magnet links, torrent
  URLs, or `.torrent` files straight to the queue (macOS / Windows 11, requires Metrix.Bar 0.4.1+)
- A system notification fires when a torrent finishes downloading (can be turned off)
- Context menu: refresh (⌘R), pause all / resume all, alternative speed limits, open the WebUI
- Hovering the icon shows a full summary (↓/↑ rates, torrent count, free disk)

## Install

**From the registry (recommended)**

Use the deep link above, or add the registry in Metrix.Bar under **Settings → Registries**:

```text
https://awesome.metrix.bar/dashboards/index.json
```

Registry installs receive update prompts for later versions.

**Manually**

Download [`qbittorrent.bar`](qbittorrent.bar) from this repository and open it with Metrix.Bar.
Manually installed copies do not check for updates; re-download to upgrade.

## Configuration

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| WebUI address | text | `http://127.0.0.1:8080` | qBittorrent WebUI URL, e.g. `https://qb.example.com:8443`. The Web UI must be enabled in qBittorrent |
| API key | secret | empty | qBittorrent 5.x API key (`qbt_` prefix). Preferred; no username or password needed |
| Username | text | `admin` | WebUI username when no API key is set |
| Password | secret | empty | WebUI password when no API key is set |
| Drop save path | text | empty | Absolute path used when adding torrents by drag and drop. Empty uses qBittorrent's default directory |
| Menu bar metric | select | auto | auto / download / upload / active count |
| List rows | integer | 8 | Maximum torrents shown in the panel (1–40) |
| Completion alerts | select | on | Send a system notification when a torrent finishes downloading |

Setup:

1. In qBittorrent open **Settings → Web UI**, enable the Web user interface, note the port
2. **Preferred:** create an API key under **Settings → Web API** (starts with `qbt_`)
3. Otherwise fill in the WebUI username and password to use the login flow
4. The drop save path must be an absolute path *on the machine running qBittorrent*, not on the
   machine running Metrix.Bar

> If qBittorrent runs on another machine or a NAS, use an address reachable from this machine —
> `127.0.0.1` only works when both run on the same host.

## How it works

**Incremental sync.** The dashboard uses `/api/v2/sync/maindata?rid=N` instead of fetching the
whole torrent list every time. It takes one full snapshot, then merges deltas (including
`torrents_removed` and partial `server_state` patches) into local state. For a 500+ torrent library
that drops a poll from roughly 1.2 MB to roughly 2 KB. A full rebuild runs every five minutes to
prevent drift.

**Adaptive polling.** 3 s while downloading, 10 s while only seeding, 20 s when idle.

**Dual authentication.** With an API key the dashboard sends `Authorization: Bearer qbt_...`
(qBittorrent 5.x); otherwise it logs in through `/api/v2/auth/login` and uses the SID cookie. An
expired cookie (HTTP 403) triggers one automatic re-login and retry.

**Two API generations for pause/resume.** `torrents/stop` and `torrents/start` on 5.x, falling back
to `pause` and `resume` on 404 for 4.x.

## Troubleshooting

**The menu bar says idle while torrents are downloading.** Check that the WebUI address is
reachable. The panel shows the underlying error. A certificate error means self-signed HTTPS;
install a trusted certificate or use plain `http://` on the LAN.

**How are the "today" figures calculated?** The first sample of the day records a baseline from the
all-time counters and the difference is used afterwards. A day the dashboard never ran starts
counting from the next launch; no values are reconstructed retroactively.

**Dropping a file does nothing.** File drops onto the menu bar icon are best supported on macOS.
Confirm the file is a `.torrent` rather than a magnet link, and that the drop save path exists and
is writable on the qBittorrent host.

**403 or unauthorized.** The API key was rotated or revoked — generate a new one under
**Settings → Web API**. When using a password, confirm it is unchanged and that the client address
is not excluded by "bypass authentication for localhost".

**Supported versions.** qBittorrent 4.x and newer; 5.x is recommended because API keys avoid
handing the dashboard your password.

**Large libraries.** The panel only renders the configured number of rows (up to 40), and data
comes from incremental sync, so polling stays cheap with hundreds of torrents.

## Privacy and security

- The dashboard can only reach the origin you enter as the WebUI address; network permissions are
  declared in the `.bar` file and shown for confirmation on install and update
- API keys and passwords are `secret` inputs stored by Metrix.Bar in the system keychain — never in
  the `.bar` source and never logged
- No telemetry, analytics, or remote reporting

## License

MIT — see [LICENSE](LICENSE). © 2026 Somno

Not affiliated with or endorsed by the qBittorrent project.
