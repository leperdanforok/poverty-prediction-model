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
2. **Features**: non-survey sources only (satellite night-time lights, population, built-up area, terrain).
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

## First look at the target

![Poverty rate by kab/kota, 2025](outputs/figures/map_p0_2025_log.png)

- **Heavily skewed.** Mean 10.57%, median 8.75%; 75% of kab/kota are below 12.8%, but the maximum is 42.56% (Supiori).
- **The 10 poorest kab/kota are all in Papua, Papua Tengah and Papua Pegunungan.** A province-level baseline will be strong, and leave-one-province-out validation will be a hard test for the highland cluster.
- **The least poor are mostly kota** (plus places like Badung, Bali), which suggests an urban effect night-time lights should capture.
- **Considered and rejected: "years since the kab/kota was created" as a feature.** Many of the poorest regions are newer Papua highland kabupaten, but newer kota such as Tomohon and Kotamobagu are among the least poor in Sulawesi Utara, so newness alone does not explain poverty. Remoteness looks like the bigger factor.
- **Map colour scale:** a log scale, because a linear scale lets Papua's extreme values wash out differences elsewhere, and equal-count classes (quintiles) lump all of Papua into one colour.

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
2. Run the notebooks in order: `01_bps_target.ipynb`, then `02_boundaries.ipynb`.

<!-- TODO: move the download steps into scripts in src/ -->

Satellite features are computed with Google Earth Engine, which needs a Cloud project registered for noncommercial use. See `DATA_SOURCES.md`.

## Data sources

See [`DATA_SOURCES.md`](DATA_SOURCES.md) for every dataset, its license and how to cite it.

## Author

Viddie Johnpitra Pilat
<!-- TODO: add links (portfolio, LinkedIn, Instagram) -->

## License

Code: MIT (see [`LICENSE`](LICENSE)).
Data: each dataset stays under its own license (see [`DATA_SOURCES.md`](DATA_SOURCES.md)).
