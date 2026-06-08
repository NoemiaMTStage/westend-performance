# West End Performance · SOLT 2011–2026

Interactive West End box office analytics dashboard covering 2011–2026.

## Live dashboard

👉 **[View dashboard](https://YOUR-USERNAME.github.io/westend-performance)**

> Replace `YOUR-USERNAME` with your GitHub username after publishing.

## Data coverage

| Year | Source | Granularity |
|------|--------|-------------|
| 2011–2019 | SOLT PDFs | Annual + quarterly + genre |
| 2020 | — | COVID closure |
| 2021 | SOLT PDFs | Annual + quarterly + genre |
| 2022–2026 | SOLT XLSX (decrypted) | Weekly (52/52/52/52/21 wks) |

## Pages

1. **Overview** — Calendar year KPIs (2023–2026), annual trend, quarterly, monthly breakdown, month filter
2. **Weekly trends** — Week-by-week / monthly / quarterly line chart for 2022–2026
3. **Genre breakdown** — Musicals / Plays / Other stacked, grouped or share view
4. **Advances** — Live advance bookings 2019–2026, weekly and monthly
5. **Olivier Awards** — Dedicated theatrical year analysis (post-ceremony → ceremony), KPI cards, detailed table, trend + YoY charts, week-indexed overlay
6. **Data table** — Annual / quarterly / weekly table with CSV export

## Embed in Power BI

Use the **Web content** visual (Power BI Service) or **HTML Viewer** visual (AppSource):

```
https://YOUR-USERNAME.github.io/westend-performance
```

## Publishing steps

1. Create a new GitHub repository named `westend-performance`
2. Upload all files from this folder (`index.html`, `_config.yml`, `.nojekyll`, `README.md`)
3. Go to **Settings → Pages → Source: Deploy from branch → main → / (root)**
4. Save — your site will be live within ~60 seconds at the URL above

## Notes

- Fully self-contained: all data embedded in the HTML, only Chart.js loaded from CDN
- No backend required — works as a static file on any web host
- SOLT data is commercially sensitive — ensure access permissions match your sharing policy
