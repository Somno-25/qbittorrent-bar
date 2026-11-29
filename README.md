# qBittorrent for Metrix.Bar

A native [Metrix.Bar](https://metrix.bar) dashboard for qBittorrent: watch transfer speeds
in the menu bar, manage the queue from a popover panel, and add `.torrent` files by dropping
them on the icon.

Everything runs locally. The dashboard talks directly to your qBittorrent WebUI; no data goes
through any third-party service, and credentials live in the macOS/Windows keychain.

## Install

Once listed, install from the registry:

```text
metrixbar://install/qbittorrent?registry_url=https%3A%2F%2Fawesome.metrix.bar%2Fdashboards%2Findex.json
```

Until then, download `qbittorrent.bar` from this repository and open it with Metrix.Bar.

## Features

- **Menu bar** — shows `↓x/s` while downloading, `↑x/s` while only seeding, and `空闲` when idle
  (configurable: download / upload / active count).
- **Speed overview** — live download and upload rate plus connection status.
- **Torrent list** — progress bar, state badge and a per-torrent pause/resume button. The number
  of rows is configurable and the panel height follows it.
- **Traffic and disk** — today's and all-time up/down totals, plus free disk space.
- **Drag and drop** — drop `.torrent` files onto the menu bar icon to add them, optionally to a
  configured save path.
- **Context menu** — refresh, pause/resume all, toggle alternative speed limits, open the WebUI.

## Configuration

1. In qBittorrent, enable the Web UI (Settings → Web UI).
2. Preferred: create an API key in Settings → Web API (starts with `qbt_`) and paste it into the
   dashboard's **API Key** field. Otherwise use the WebUI username and password.
3. Set the WebUI address, e.g. `http://127.0.0.1:8080` or `https://qb.example.com:8443`.
4. **Save path for drops** must be an absolute path *on the machine running qBittorrent*.
   Leave it empty to use qBittorrent's default directory.

Notes:

- The **today** figures are derived from the all-time counters at the first sample of the day; if
  the dashboard did not run that day, counting starts from the first run.
- Polling adapts to activity: 3 s while downloading, 10 s while uploading, 20 s when idle, using
  incremental `sync/maindata` updates so a large torrent library stays cheap.
- Requires qBittorrent 4.x or newer; 5.x is recommended (API key support).

## License

MIT — see [LICENSE](LICENSE). © 2026 Somno.

Not affiliated with the qBittorrent project.
