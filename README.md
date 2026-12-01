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
3. **Validation: leave-one-province-out.** Hide one whole province, train on the other 37, predict the hidden one, and repeat for all 38. The model never sees a single poverty number from the province it predicts, which mirrors the real use case: a place with no survey. Neighbouring kab/kota look alike, so a random train/test split would let the model peek at neighbours and overstate accuracy.
4. **Baselines**:
   - **national mean** of the 37 visible provinces
   - **region mean**, the baseline to beat: each hidden province gets the average of the other provinces in its region (*kawasan*). Regions follow the first digit of the BPS province code: Sumatra (with Kepulauan Riau), Java, Bali–Nusa Tenggara, Kalimantan, Sulawesi, Maluku, Papua.
   - A province's own average can't be a baseline here, because it is exactly the hidden data.
5. **Geography as input**: region (one yes/no column per region) or coordinates (longitude and latitude of a point inside each kab/kota). Both are plain geography, not survey data.
6. **Models**: Ridge regression (linear) and gradient boosting (scikit-learn's `HistGradientBoostingRegressor`), both trained on log P0.
7. **Error analysis**: where the model misses, and what those misses have in common.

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

**Lean set vs. full set:** a **lean set** (one feature per cluster plus slope: `light_pw`, `access_pw`, `slope_pw`) scored the same as all six features (R² 0.46 vs. 0.46 with Ridge + region). The duplicates add nothing, so the lean set is used from here on.

## Results

Notebook: `notebooks/04_model.ipynb`. All scores are leave-one-province-out: every prediction is for a province the model never saw.

| Model | Inputs | MAE (points) | RMSE | R² |
|---|---|---|---|---|
| National mean | – | 5.04 | 7.03 | −0.03 |
| Region mean | – | 4.21 | 5.82 | 0.29 |
| Ridge | satellites only (lean) | 4.16 | 5.83 | 0.29 |
| Ridge | lean + region | 3.51 | 5.06 | 0.46 |
| Ridge | all 6 features + region | 3.52 | 5.07 | 0.46 |
| Ridge | lean + coordinates | 3.83 | 5.37 | 0.40 |
| Gradient boosting | lean + region | 3.46 | 4.81 | 0.52 |
| **Gradient boosting** | **lean + coordinates** | **3.25** | **4.41** | **0.59** |
| Gradient boosting | lean + region + coordinates | 3.43 | 4.72 | 0.54 |

**MAE** = average miss in percentage points. **RMSE** = like MAE, but big misses count extra. **R²** = share of the differences between kab/kota the model explains (1 = perfect, 0 = no better than one flat guess).

**What the results say:**
- **Satellites alone rediscover geography.** With no idea where a province is, three satellite features match the region baseline exactly (R² 0.29).
- **Satellites and geography know different things.** Together they reach R² 0.46 with Ridge. Geography sets a region's level; satellites sort the kab/kota within it.
- **Fine-grained location helps a non-linear model.** Coordinates hurt Ridge (0.40), which can only learn a flat east–west or north–south tilt, but helped gradient boosting (0.59), which can learn patches of the map. Adding region on top of coordinates made it worse (0.54): with only 514 rows, the coarse region columns compete with the finer coordinates rather than adding to them.
- **Best result:** in provinces it has never seen, gradient boosting with satellites and coordinates explains **about 60%** of the differences in poverty, against 29% for the regional average.
- **The result is robust to settings.** Across six combinations of tree depth (2, 3, 4) and learning rate (0.05, 0.1), R² stayed between **0.56 and 0.62**. Shallower, slower models did slightly better, as expected with small data. The headline keeps the setting chosen before this check (depth 3, learning rate 0.05, R² 0.59) rather than the best of the six, to avoid picking the winner on the test itself.

Every variant tried is listed above, not just the best. Picking the winner from many variants on the same test can flatter it slightly.

## Error analysis

**The biggest misses are not random.** Using Ridge + region:

- **Much poorer than predicted** (actual 21–29%, predicted 6–11%): the four Sumba kabupaten and Sabu Raijua (NTT), southeast Maluku islands (Maluku Barat Daya, Kepulauan Aru, Maluku Tenggara Barat, Maluku Tenggara), and Supiori (Papua).
- **Much less poor than predicted:** six Maluku Utara kabupaten, Bangli and Tabanan (Bali), Sarmi and Sorong Selatan (Papua).

**Cause:** two regions lump together provinces with very different poverty: Bali (around 4%) with NTT (20–29%), and Maluku with the much less poor Maluku Utara. The model learns one adjustment per region, which lands too high for Bali and Maluku Utara and too low for NTT and Maluku. Under leave-one-province-out it can't learn that NTT is poorer than Bali, because NTT is exactly what's hidden.

**Average miss by region (percentage points):**

| Region | Ridge + region | Gradient boosting + coordinates |
|---|---|---|
| Kalimantan | 1.48 | 1.98 |
| Java | 2.03 | 2.39 |
| Sulawesi | 2.44 | 3.26 |
| Sumatra | 3.24 | 2.74 |
| Papua | 4.89 | 5.90 |
| Bali–Nusa Tenggara | 8.04 | 6.05 |
| Maluku | 11.69 | 4.54 |

- **Across Kalimantan, Java and Sulawesi, predictions are typically within about 2–3 points.** Errors concentrate in Bali–Nusa Tenggara and Maluku.
- **Coordinates fixed most of Maluku** (11.7 → 4.5) by separating Maluku Utara from Maluku, and **part of Bali–Nusa Tenggara** (8.0 → 6.1).
- **It's a trade-off, not a free win:** four regions got slightly worse, including Papua. The overall score improved because the Maluku errors were so large.
- **Sumba stays hard.** Its dry-land farming poverty isn't visible in night lights or location; rainfall and vegetation data are a possible next feature.

## Limitations

- P0 at kab/kota level is itself a **survey estimate**. Smaller regions have smaller samples and noisier numbers, which puts a ceiling on how accurate any model can be.
- About 514 observations is **small data**; complex models overfit easily.
- A region where the model misses is a **limit of the model**, not a judgement on that region or its local government.
- **GHSL population is modelled**, not counted: census totals are spread across detected buildings. A local check (Bolmong, Kotamobagu) suggests totals may be off by roughly 5–10%. This barely affects population-weighted features, but it does affect `light_pc` and `density`.
- **Time mismatch:** night lights are from 2024, travel time from 2015 and population from 2020, while the target is March 2025.
- **`light_pc` mixes household and non-residential light** (mining, industry, main roads), which can make a rural region look richer than it is.
- **Several models were compared on the same test.** The best score may be slightly optimistic; all variants are reported.
- **Gradient boosting is harder to interpret** than Ridge: it gives better predictions but no simple "each feature adds this much" story.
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
3. Run the notebooks in order: `01_bps_target.ipynb`, `02_boundaries.ipynb`, `03_features.ipynb`, `04_model.ipynb`. The Earth Engine steps in notebook 03 take roughly 15–30 minutes each.

<!-- TODO: move the download steps into scripts in src/ -->

## Data sources

See [`DATA_SOURCES.md`](DATA_SOURCES.md) for every dataset, its license and how to cite it.

## Author

Viddie Johnpitra Pilat
<!-- TODO: add links (portfolio, LinkedIn, Instagram) -->

## License

Code: MIT (see [`LICENSE`](LICENSE)).
Data: each dataset stays under its own license (see [`DATA_SOURCES.md`](DATA_SOURCES.md)).
