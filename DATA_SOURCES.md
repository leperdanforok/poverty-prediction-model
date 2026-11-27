# Data sources

Every dataset used in this project: where it comes from, its license, and how to cite it.
Raw files are **not committed**. Scripts in `src/` download them.

## Summary

| # | Dataset | Provider | Used for | License / terms | Status |
|---|---|---|---|---|---|
| 1 | Persentase Penduduk Miskin (P0) Menurut Kabupaten/Kota | BPS | Target | Public; cite BPS as source (verify terms before redistributing raw tables) | Day 1 |
| 2 | geoBoundaries ADM2, Indonesia (gbOpen) | geoBoundaries; original source BPS, WFP, OCHA ROAP | Boundaries | CC BY 3.0 IGO | Day 2 |
| 3 | VIIRS night-time lights | NOAA / Earth Observation Group | Feature | TODO: verify | Day 3 |
| 4 | Population grid (e.g. WorldPop) | WorldPop | Feature | TODO: verify | Day 3 |
| 5 | Built-up area (e.g. GHSL) | European Commission JRC | Feature | TODO: verify | Day 3 |
| 6 | Elevation / terrain (e.g. SRTM) | NASA / USGS | Feature | TODO: verify | Day 3 |

---

## 1. BPS: poverty rate (P0) by kabupaten/kota

- **What**: percentage of the population below the poverty line, per kab/kota, annual (March Susenas).
- **URL**: https://www.bps.go.id/id/statistics-table/2/NjIxIzI=/persentase-penduduk-miskin-p0-menurut-kabupaten-kota.html
- **Accessed via**: BPS Web API, `https://webapi.bps.go.id/v1/api/list/model/data/lang/ind/domain/0000/var/621/th/125/key/<YOUR_KEY>` (`th/125` = 2025). Requires a free API key.
- **Years downloaded**: 2025
- **Accessed on**: 26 November 2026
- **Cite as**: Badan Pusat Statistik (BPS). *Persentase Penduduk Miskin (P0) Menurut Kabupaten/Kota*. Accessed [date].
- **Notes**: P0 is a survey estimate; smaller regions have larger sampling error.

## 2. geoBoundaries: kabupaten/kota boundaries (ADM2)

- **What**: administrative boundary polygons for Indonesia, ADM2 level (kabupaten/kota).
- **URL**: https://www.geoboundaries.org (API: https://www.geoboundaries.org/api/current/gbOpen/IDN/ADM2/)
- **Original source**: Badan Pusat Statistik (BPS), World Food Programme, OCHA ROAP, via HDX: https://data.humdata.org/dataset/indonesia-administrative-boundary-polygons-lines-and-places-levels-0-4b
- **Boundary year represented**: 2020 (geoBoundaries ID `IDN-ADM2-22746128`)
- **File used**: simplified geometry (`simplifiedGeometryGeoJSON` from the API)
- **Unit count**: 519. Five are not kab/kota (lakes, reservoirs, a forest area) and are dropped, leaving 514.
- **Accessed on**: 27 November 2026
- **License**: Creative Commons Attribution 3.0 IGO (CC BY 3.0 IGO). Attribute geoBoundaries and the original sources (BPS, WFP, OCHA ROAP).
- **Cite as**: Runfola, D. et al. (2020). geoBoundaries: A global database of political administrative boundaries. *PLoS ONE* 15(4): e0231866. https://doi.org/10.1371/journal.pone.0231866
- **Notes**: some Indonesian boundary files include an extra polygon for Lake Toba (515 instead of 514).

## 3–6. Satellite and gridded features

TODO on day 3: for each dataset, add the exact Earth Engine asset ID, year used, license, and citation.

---

## Deliberately not used

- **GADM**: its license allows non-commercial use but does not allow redistribution without permission, which conflicts with a public repository.
- **Survey-derived indicators** (IPM, per-capita expenditure, etc.): they come from the same surveys as the target, so using them as features would be leakage.
