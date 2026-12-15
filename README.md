# H-1B Visa Dashboard (FY 2016–2026)

Interactive static dashboard exploring 11 fiscal years (`FY 2016–2026`) of USCIS H-1B Employer Data Hub filings (`652,647` dataset rows aggregating `4,602,071` applications across `256,333` employers).

- **Live Dashboard:** https://minhchau2402.github.io/h1b-dashboard/
- **Dataset (Parquet v2, Zstd):** https://huggingface.co/datasets/chautran24134/Employer_Information_H1B/resolve/main/my_data_zstd.parquet

## Tabs
- **Home:** 11-year filing & approval trend plus 3 H-1B Lottery Gacha machines (Cities, States, Employers).
- **States:** Side-by-side U.S. choropleth maps comparing any two fiscal years, click-to-zoom state hotspot city pins, custom palettes, and 11-year top employer/profession lines.
- **Cities:** Top 10 & searchable all-cities explorer (`11,936` U.S. cities), zoomable map pins, sector approval breakdown pie chart, and clickable sector-to-top-employers modal.
- **Employers:** Searchable sponsor filter (`256,333` employers), Approved vs. Not Approved pie chart synced with Fiscal Year filter, top hub cities, and primary NAICS sectors.
- **Professions:** Filterable Growing vs. Declining NAICS sectors, 11-year indexed trajectories, 11-year approval rate line chart, and interactive U.S. hotspot map that zooms into a clicked state to reveal hotspot city signs.
