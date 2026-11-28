# Can Satellites See Poverty?

**Predicting poverty rates for Indonesia's 514 kabupaten/kota from open, non-survey data**

> Status: work in progress (started November 2026)

---

## The question

Indonesia's official poverty rates for each kabupaten/kota come from Susenas, BPS's large household survey. It is the gold standard, but it is expensive to run and published with a lag.

This project asks: **how well can district-level poverty be estimated from data that does not come from household surveys at all**, such as night-time satellite imagery, population grids and terrain? And, just as important, **where does that approach fail?**

## Why I'm doing this
I was once browsing Google Earth and noticed something striking: you could see clear lines of densely built-up areas, and differences in wealth were visible from satellite imagery alone. Since satellite data goes back many years, I started wondering whether predictive modelling could estimate poverty from satellite imagery. This project is my attempt to find out.

## Approach

1. **Target**: percentage of the population below the poverty line (P0), BPS, 2025, all 514 kabupaten/kota, fetched through the BPS Web API.
2. **Features**: non-survey sources only (satellite night-time lights, a population grid, travel time to cities, terrain).
   Survey-derived indicators such as IPM or per-capita expenditure are deliberately **excluded**: they come from the same surveys as the target, so using them would be leakage in disguise.
3. **Baselines**:
   - national mean
   - province mean (each kab/kota gets its province's average). This is the baseline to beat.
4. **Models**: linear model first, then gradient boosting (LightGBM).
5. **Validation**: leave-one-province-out cross-validation. Neighbouring regions look alike, so random train/test splits would overstate accuracy.
6. **Error analysis**: where the model misses, and what those misses have in common.

## Data preparation

### Target: BPS poverty rate (P0), 2025
Notebook: `notebooks/01_bps_target.ipynb` → `data/clean/poverty_2025.csv`

- Fetched from the BPS Web API (table 621, year 2025). The API returns 552 regions with their BPS region codes.
- Removed the 38 province rows (codes ending in `00`, e.g. `7100` = Sulawesi Utara), leaving **514 kab/kota**, matching the official count.
- No missing values. Province code taken from the region code (`7101 // 100 = 71`) and province names from the province rows.

### Boundaries: geoBoundaries ADM2
Notebook: `notebooks/02_boundaries.ipynb` → `data/clean/crosswalk_bps_geoboundaries.csv`

- geoBoundaries gbOpen, Indonesia ADM2, simplified geometry, boundaries as of 2020. The file has no BPS codes, so regions were matched **by name**.
- The file has 519 polygons. **5 are not kab/kota** (Danau, Danau Toba, Hutan, Waduk Cirata, "Wadung" Kedungombo: lakes, reservoirs and a forest area) and were dropped.
- **2 names were fixed by hand** to match BPS spelling: Karang Asem → Karangasem, Mahakam Hulu → Mahakam Ulu. Fixes live in code, not in edited files.
- Result: **514 / 514 matched, 0 unmatched** on either side. The crosswalk links each BPS code to its geoBoundaries `shapeID`, so everything downstream joins on the BPS code.
- The boundary file's own province names are not used, since they predate the 2022 Papua province split. Provinces come from BPS.

### Features: satellite and gridded data
Notebook: `notebooks/03_features.ipynb` → `data/clean/features.csv`

All features are computed in Google Earth Engine for each kab/kota, at 100 m resolution, sending regions in batches of 25.

| Feature | Definition | Source |
|---|---|---|
| `light_pw` | Night-time light **where people live**: average radiance weighted by population | VIIRS 2024 × GHSL population 2020 |
| `share_dark` | Share of the population living in pixels with zero light (the dataset's own noise cut-off, no arbitrary threshold) | VIIRS 2024 × GHSL 2020 |
| `light_pc` | Total light ÷ population | VIIRS 2024, GHSL 2020 |
| `density` | Population per km² | GHSL 2020 |
| `access_pw` | Travel time to the nearest city for the average resident (minutes, population-weighted) | Malaria Atlas Project 2015 × GHSL 2020 |
| `slope_pw` | Terrain slope where people live (degrees, population-weighted) | SRTM × GHSL 2020 |

**Why population weighting.** A plain average of light over a region mostly measures how much of it is empty forest or farmland. Comparing Bolaang Mongondow (large, mostly rural) with Kota Kotamobagu (small, mostly built up):

| | Bolmong | Kotamobagu | Gap |
|---|---|---|---|
| Plain average light | 0.12 | 1.87 | ~15× |
| Light where people live (`light_pw`) | 1.70 | 7.01 | ~4× |
| Poverty rate (P0) | 6.98% | 5.14% | |

Most of the 15× gap was Bolmong's empty land, not its people. Weighting by population gives a far more believable comparison.

**Data issues found and fixed.** The first feature build produced impossible values (negative population, `share_dark` above 100%) for 38 kab/kota, almost all coastal or island regions. Two causes:
- **GHSL population marks sea pixels with a negative no-data value** instead of leaving them empty. Boundary shapes that include some sea were summing those negatives as if they were people. Fixed by clamping population at 0.
- **VIIRS radiance can be slightly negative** in very dark places because of sensor noise (Mamberamo Tengah's total light came out at −62). This also made `share_dark`, which counts people in zero-light pixels, slightly undercount. Fixed by clamping radiance at 0.

After the fix, every feature has zero negative values, `share_dark` stays within 0–1, and nothing is missing. The check is at the end of notebook 03.

## First look at the target

![Poverty rate by kab/kota, 2025](outputs/figures/map_p0_2025_log.png)

- **Heavily skewed.** Mean 10.57%, median 8.75%; 75% of kab/kota are below 12.8%, but the maximum is 42.56% (Supiori).
- **The 10 poorest kab/kota are all in Papua, Papua Tengah and Papua Pegunungan.** A province-level baseline will be strong, and leave-one-province-out validation will be a hard test for the highland cluster.
- **The least poor are mostly kota** (plus places like Badung, Bali), which suggests an urban effect night-time lights should capture.
- **Considered and rejected: "years since the kab/kota was created" as a feature.** Many of the poorest regions are newer Papua highland kabupaten, but newer kota such as Tomohon and Kotamobagu are among the least poor in Sulawesi Utara, so newness alone does not explain poverty. Remoteness looks like the bigger factor.
- **Map colour scale:** a log scale, because a linear scale lets Papua's extreme values wash out differences elsewhere, and equal-count classes (quintiles) lump all of Papua into one colour.

## Feature exploration

**Correlation with poverty** (Spearman, which works on rankings so Papua's extreme values don't dominate):

| Feature | Correlation with P0 | Reading |
|---|---|---|
| `light_pw` | −0.47 | Brighter where people live → less poverty (strongest) |
| `access_pw` | +0.41 | Further from a city → more poverty |
| `share_dark` | +0.39 | More people living in the dark → more poverty |
| `light_pc` | −0.39 | Same direction as `light_pw`, weaker; likely diluted by non-residential light (mines, roads, industry) |
| `density` | −0.36 | More urban → less poverty |
| `slope_pw` | +0.31 | Steeper terrain where people live → more poverty |

Every feature points in the expected direction, but each one alone is only a moderate signal.

**The features overlap heavily.** `light_pw` and `share_dark` correlate at −0.88, and `density` and `access_pw` at −0.90: near-duplicates. The two pairs also overlap with each other (0.71–0.80), so underneath, four of the six features mostly measure one thing: **urban vs. remote**. `slope_pw` overlaps least with the others (0.24–0.46), so it carries the most distinct information: terrain rather than urbanness.

**Plan:** compare a **lean set** (one feature per cluster, plus slope) with the **full set**. If the lean set performs about as well, the duplicates add nothing.

## Results

_To be added._

| Model | MAE | RMSE | R² |
|---|---|---|---|
| National mean | | | |
| Province mean | | | |
| Linear model | | | |
| LightGBM | | | |

## Limitations

- P0 at kab/kota level is itself a **survey estimate**. Smaller regions have smaller samples and noisier numbers, which puts a ceiling on how accurate any model can be.
- About 514 observations is **small data**; complex models overfit easily.
- A region where the model misses is a **limit of the model**, not a judgement on that region or its local government.
- **GHSL population is modelled**, not counted: census totals are spread across detected buildings. A local check (Bolmong, Kotamobagu) suggests totals may be off by roughly 5–10%. This barely affects population-weighted features, but it does affect `light_pc` and `density`.
- **Time mismatch:** night lights are from 2024, travel time from 2015 and population from 2020, while the target is March 2025.
- **`light_pc` mixes household and non-residential light** (mining, industry, main roads), which can make a rural region look richer than it is.
- Boundaries are the **simplified** geoBoundaries version, so very small islands and region edges are approximate.

## Repository structure

```
.
├── data/
│   ├── raw/            # downloaded by scripts, not committed
│   └── clean/          # small processed files, committed
├── notebooks/          # numbered, meant to run top to bottom
├── src/                # reusable code: download, cleaning, plotting
├── outputs/
│   └── figures/
├── DATA_SOURCES.md
├── LICENSE
└── README.md
```

## Reproduce

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

1. Register for a free BPS Web API key at https://webapi.bps.go.id and put it in a `.env` file in the project root:
   ```
   BPS_API_KEY=your_key_here
   ```
2. Register a Google Earth Engine Cloud project for noncommercial use (the free Community tier is enough) and add its ID to `.env`:
   ```
   GEE_PROJECT=your-project-id
   ```
   The first run of `ee.Authenticate()` opens a browser to log in.
3. Run the notebooks in order: `01_bps_target.ipynb`, `02_boundaries.ipynb`, `03_features.ipynb`. The Earth Engine steps in notebook 03 take roughly 15–30 minutes each.

<!-- TODO: move the download steps into scripts in src/ -->

## Data sources

See [`DATA_SOURCES.md`](DATA_SOURCES.md) for every dataset, its license and how to cite it.

## Author

Viddie Johnpitra Pilat
<!-- TODO: add links (portfolio, LinkedIn, Instagram) -->

## License

Code: MIT (see [`LICENSE`](LICENSE)).
Data: each dataset stays under its own license (see [`DATA_SOURCES.md`](DATA_SOURCES.md)).
