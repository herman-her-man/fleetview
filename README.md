# 📡 FleetView — Device Status Monitor

> A zero-dependency, single-file web dashboard for monitoring IAdea enterprise display device fleets in real time. Drop in any data source — CSV, Excel, JSON, or TSV — and get instant green/red status visibility.

---

## ✨ Features

### Multi-Format Data Ingestion
FleetView reads from virtually any tabular data source without configuration:

| Format | Extension | Source |
|--------|-----------|--------|
| CSV | `.csv` | Local file, URL, Google Sheets |
| Excel | `.xlsx` `.xls` | Local file, remote URL |
| JSON | `.json` | Array or `{devices:[...]}` object |
| TSV | `.tsv` `.txt` | Local file or URL |

### Three Ways to Load Data
- **Paste a URL** — any publicly accessible CSV, Excel, or JSON link. Google Sheets links are automatically converted to the correct export format.
- **Upload a File** — click the `UPLOAD FILE` button to pick a local file from your machine.
- **Drag & Drop** — drag any supported file directly onto the drop zone. Format is detected automatically from the file extension.

### Status Indicators
Each device row displays a color-coded badge:
- 🟢 **ONLINE** — pulsing green LED for active devices. Triggered by values: `online`, `up`, `active`, `ok`, `1`, `true`, `running`, `connected`
- 🔴 **OFFLINE** — static red LED for inactive devices. Any other value is treated as offline.

### Summary Stats Bar
Four live metric cards update instantly on load:
- **Total Devices** — total row count in the loaded file
- **Online** — count and percentage of online devices
- **Offline** — count and percentage of offline/degraded devices
- **Avg Uptime** — average of the uptime column (if present), shown as a percentage

### Uptime Bar
If a column named `uptime_pct`, `uptime`, or `availability` is detected, each row displays a visual bar:
- Green bar — ≥ 90%
- Amber bar — 70–89%
- Red bar — below 70%

### Smart Column Detection
FleetView auto-maps common field name variants so it works with your existing data without renaming columns:

| Dashboard Column | Accepted Field Names |
|------------------|----------------------|
| Device ID | `device_id`, `id`, `device`, `name` |
| Location | `location`, `site`, `place`, `zone` |
| Status | `status`, `state` |
| Model | `model`, `device_model`, `type` |
| IP Address | `ip_address`, `ip`, `ipaddress` |
| Last Seen | `last_seen`, `last_active`, `last_update`, `timestamp` |
| Uptime | `uptime_pct`, `uptime`, `availability` |

Any columns not in the above list are still displayed as extra columns on the right.

### Last Seen Formatting
Timestamps in ISO or common date-string formats are converted to human-readable relative time:
- `just now` — under 2 minutes ago
- `14m ago` — within the hour
- `3h ago` — within the day
- `2d ago` — older than 24 hours

### Live Search
The search bar filters all visible rows in real time across every column field.

### Filter Tabs
Three tabs to quickly segment the fleet:
- **ALL** — shows every device
- **ONLINE** — shows only online devices
- **OFFLINE** — shows only offline/degraded devices

### Sortable Columns
Click any column header to sort ascending. Click again to sort descending. Numeric columns (like uptime) sort numerically; text columns sort alphabetically.

### Refresh Button
Clicking `REFRESH` in the header re-fetches the current URL or reloads the demo data, then updates the "Last Updated" timestamp.

### Demo Data
Click `DEMO DATA` to instantly load 15 pre-configured sample devices across Taipei, Tokyo, Seoul, Singapore, LA, London, Berlin, and Amsterdam — useful for testing and UI previews without a real data source.

---

## 🚀 Getting Started

FleetView is a single HTML file. No build tools, no npm install, no server required.

### Run Locally
```bash
# Just open it
open device-status-monitor.html

# Or serve it with any static server
npx serve .
python3 -m http.server 8080
```

### Deploy to GitHub Pages
```bash
# 1. Rename the file
mv device-status-monitor.html index.html

# 2. Push to GitHub
git init
git add index.html
git commit -m "init: FleetView device status monitor"
git push origin main

# 3. Enable Pages
# GitHub repo → Settings → Pages → Deploy from branch (main)
# Your live URL: https://yourusername.github.io/fleetview
```

---

## 📊 Data Format Guide

### CSV / TSV
Your file needs a header row. Column names are flexible — see the Smart Column Detection table above.

```csv
device_id,location,status,model,ip_address,last_seen,uptime_pct
IDA-001,HQ Lobby,Online,XDS-1078,192.168.1.1,2026-04-04 09:42:00,99.2
IDA-002,Meeting Room A,Offline,XDS-1078,192.168.1.2,2026-04-03 17:15:00,87.4
```

### Excel (.xlsx)
Same column structure as CSV. FleetView always reads the **first sheet**. Column headers in row 1.

### JSON
Accepts two shapes:

```json
[
  { "device_id": "IDA-001", "status": "Online", "location": "HQ Lobby" }
]
```

```json
{
  "devices": [
    { "device_id": "IDA-001", "status": "Online", "location": "HQ Lobby" }
  ]
}
```

### Google Sheets
1. Open your sheet → **File → Share → Publish to web**
2. Select **Comma-separated values (.csv)** → **Publish**
3. Copy the published URL and paste it into FleetView's URL field

FleetView auto-converts standard Google Sheets share links (`/d/SHEET_ID/edit`) into the correct CSV export URL.

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| UI | Vanilla HTML/CSS/JS — no framework |
| Excel parsing | [SheetJS (xlsx) v0.18.5](https://sheetjs.com/) via CDN |
| CORS proxy | [corsproxy.io](https://corsproxy.io) for remote URL loading |
| Fonts | IBM Plex Sans + IBM Plex Mono via Google Fonts |

---

## 📁 Project Structure

```
fleetview/
└── index.html       # Entire application — styles, markup, and logic in one file
└── README.md        # This file
```

---

## 🔒 Notes on Remote URLs

Browser security (CORS) prevents fetching files from other origins directly. FleetView routes remote URL requests through `corsproxy.io` as a public proxy. For production deployments in a corporate environment, replace this with your own proxy or host your data file on the same domain.

---

## 📄 License

MIT — free to use, modify, and deploy.

---

*Built for IAdea — shaping the future of enterprise display solutions.*
