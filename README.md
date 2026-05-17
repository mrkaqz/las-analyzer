# LAS Drilling Data Analyzer

> A browser-based MWD/RSS drilling data analysis tool — no installation required.

**Live demo:** https://mrkaqz.github.io/las-analyzer/

---

## What it does

Drop any LAS 2.0 file from a directional drilling job and instantly get:

| Result | Description |
|--------|-------------|
| **DLS @ 100% PropEff** | What dogleg severity the RSS tool delivers at full steering efficiency, calculated as `DLS_CONT × (100 ÷ PropEff)` per row then averaged |
| **Shock Rate average** | Mean SHKR (1/s) across the selected depth interval |
| **Stick Slip average** | Mean STICK (c/min) across the selected depth interval |

Secondary DLS channels (`DLS_RSS_CONT`, `DLS_MWD_CONT`) are also shown alongside the primary result for comparison.

---

## Features

- 📂 **Drag & drop or browse** — loads any standard LAS 2.0 file locally in the browser (no data leaves your machine)
- 🔍 **Auto curve detection** — reads the `~CURVE` section to find column positions automatically; works with any LAS file that contains the expected mnemonics
- 📏 **Depth range filter** — restrict analysis to any start/end depth interval; all results and charts update instantly
- 🔢 **Outlier filter (4 modes)** — remove unrealistic DLS spikes before they skew the average:
  - **Hard Cap** — exclude anything above a fixed threshold (default 20 deg/100ft)
  - **IQR** — exclude above Q3 + multiplier × IQR (robust, no distribution assumption)
  - **MAD** — exclude based on Median Absolute Deviation (best for skewed data)
  - **Percentile** — exclude above the Nth percentile of valid data
- 📊 **Crossplot charts** — scatter plots coloured by depth gradient (blue = shallow → red = deep):
  - PropEff (%) vs DLS@100% — shows the efficiency↔DLS relationship
  - Shock Rate vs Stick Slip — shows whether the two problems correlate
- 📋 **Sample data table** — per-row DLS@100% values with depth, PropEff and raw DLS
- ⚡ **Single HTML file** — no build step, no backend, no dependencies beyond Chart.js CDN

---

## Required LAS Curve Mnemonics

| Mnemonic | Unit | Used for |
|----------|------|----------|
| `DEPT` | ft | Depth index |
| `PROPEFF` | % | Steering proportion (0–100%) |
| `DLS_CONT` | deg/100ft | Primary DLS channel |
| `DLS_RSS_CONT` | deg/100ft | Secondary DLS (shown for reference) |
| `DLS_MWD_CONT` | deg/100ft | Secondary DLS (shown for reference) |
| `SHKR` | 1/s | Shock rate |
| `STICK` | c/min | Stick slip indicator |

Missing channels are handled gracefully — the app shows `N/A` where data is unavailable.

---

## How to use

1. Open https://mrkaqz.github.io/las-analyzer/ in Chrome or Edge
2. Drop your `.las` file onto the upload zone (or click **Browse File**)
3. The well information bar and all result cards populate immediately
4. Adjust the **Depth Range** inputs to focus on a specific interval, then click **Apply**
5. Change the **Outlier Filter** mode and parameters to tune outlier removal, then click **Apply**
6. Hover over any dot on the crossplots to see exact depth, PropEff and DLS values

---

## Calculation logic

### DLS @ 100% PropEff
```
For each valid row where 0 < PropEff ≤ 100% and DLS_CONT ≤ threshold:
  DLS_at_100 = DLS_CONT × (100 / PropEff)

Result = average of all DLS_at_100 values
```
Example: PropEff = 50%, DLS_CONT = 2.5 deg/100ft → DLS@100% = **5.0 deg/100ft**

### Outlier threshold (IQR mode)
```
1. Remove values > Hard Cap (physical sanity check)
2. Q1 = 25th percentile, Q3 = 75th percentile of remaining data
3. Threshold = Q3 + multiplier × (Q3 - Q1)
```

---

## Tech stack

- Vanilla HTML / CSS / JavaScript — zero build tooling
- [Chart.js 4.4](https://www.chartjs.org/) — scatter crossplots
- FileReader API — local file parsing (no upload to any server)

---

## Version history

| Version | Changes |
|---------|---------|
| v2.1.0 | Crossplot charts with depth colour gradient |
| v2.0.0 | Outlier filter modes (IQR, MAD, Percentile, Hard Cap); DLS_CONT as primary channel; secondary DLS channels |
| v1.1.0 | Configurable depth range filter |
| v1.0.0 | Initial release — LAS parser, DLS@100%, Shock, Stick Slip averages |

---

## License

MIT
