# Data sources

Every dataset used in this project: where it comes from, its license, and how to cite it.
Raw files are **not committed**. Scripts in `src/` download them.

## Summary

| # | Dataset | Provider | Used for | License / terms | Status |
|---|---|---|---|---|---|
| 1 | Persentase Penduduk Miskin (P0) Menurut Kabupaten/Kota | BPS | Target | Public; cite BPS as source (verify terms before redistributing raw tables) | Day 1 |
| 2 | geoBoundaries ADM2, Indonesia (gbOpen) | geoBoundaries; original source BPS, WFP, OCHA ROAP | Boundaries | CC BY 3.0 IGO | Day 2 |
| 3 | VIIRS Nighttime Day/Night Band Composites, annual V2.2 | Earth Observation Group, Colorado School of Mines | Feature | Public domain, no restrictions | Day 3 |
| 4 | GHS-POP R2023A population grid | European Commission, Joint Research Centre | Feature + weighting | Reuse authorised with acknowledgement | Day 3 |
| 5 | Accessibility to Cities 2015 | Malaria Atlas Project (Weiss et al. 2018) | Feature | CC BY 4.0 | Day 3 |
| 6 | SRTM 1 arc-second elevation (v3) | NASA / USGS | Feature (slope) | NASA/USGS public data | Day 3 |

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

## 3. VIIRS night-time lights (annual V2.2)

- **Earth Engine asset**: `NOAA/VIIRS/DNB/ANNUAL_V22`
- **Band used**: `average_masked` (average radiance, nW/sr/cm², background noise masked)
- **Year used**: 2024 (latest annual composite available; the target is March 2025)
- **Resolution**: ~464 m
- **License**: public domain, provided without restriction on use and distribution
- **Cite as**: Elvidge, C.D., Zhizhin, M., Ghosh, T., Hsu, F.-C., and Taneja, J. (2021). Annual time series of global VIIRS nighttime lights derived from monthly averages: 2012 to 2019. *Remote Sensing* 13(5): 922. https://doi.org/10.3390/rs13050922

## 4. GHSL population (GHS-POP R2023A)

- **Earth Engine asset**: `JRC/GHSL/P2023A/GHS_POP`, band `population_count` (inhabitants per cell)
- **Year used**: 2020 epoch (the latest estimate; 2025 and 2030 are projections)
- **Resolution**: 100 m
- **Used for**: population weighting of other features, `share_dark`, `light_pc`, `density`
- **License**: open and free; reuse is authorised provided the source is acknowledged (European Commission reuse notice)
- **Cite as**: Schiavina, M., Freire, S., Carioli, A., and MacManus, K. (2023). *GHS-POP R2023A: GHS population grid multitemporal (1975–2030)*. European Commission, Joint Research Centre. https://doi.org/10.2905/2FF68A52-5B5B-4A22-8F40-C41DA8332CFE
- **Notes**: modelled population; a local check suggests totals can be off by roughly 5–10%.

## 5. Travel time to cities (Accessibility to Cities 2015)

- **Earth Engine asset**: `projects/malariaatlasproject/assets/accessibility/accessibility_to_cities/2015_v1_0` (replaces the deprecated `Oxford/MAP/accessibility_to_cities_2015_v1_0`)
- **What**: modelled land-based travel time to the nearest densely populated area, in minutes
- **Year**: 2015
- **Resolution**: ~928 m
- **License**: CC BY 4.0
- **Cite as**: Weiss, D.J. et al. (2018). A global map of travel time to cities to assess inequalities in accessibility in 2015. *Nature* 553: 333–336. https://doi.org/10.1038/nature25181

## 6. SRTM elevation (slope)

- **Earth Engine asset**: `USGS/SRTMGL1_003`; slope computed with `ee.Terrain.slope`
- **Resolution**: ~30 m (aggregated to 100 m)
- **License**: NASA/USGS public data; see the Earth Engine catalog terms
- **Cite as**: Farr, T.G. et al. (2007). The Shuttle Radar Topography Mission. *Reviews of Geophysics* 45(2): RG2004. https://doi.org/10.1029/2005RG000183

---

## Deliberately not used

- **GADM**: its license allows non-commercial use but does not allow redistribution without permission, which conflicts with a public repository.
- **Survey-derived indicators** (IPM, per-capita expenditure, etc.): they come from the same surveys as the target, so using them as features would be leakage.
