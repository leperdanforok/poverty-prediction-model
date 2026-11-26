# Can Satellites See Poverty?

**Predicting poverty rates for Indonesia's 514 kabupaten/kota from open, non-survey data**

> Status: work in progress (started November 2026)

---

## The question

Indonesia's official poverty rates for each kabupaten/kota come from Susenas, BPS's large household survey. It is the gold standard, but it is expensive to run and published with a lag.

This project asks: **how well can district-level poverty be estimated from data that does not come from household surveys at all**, such as night-time satellite imagery, population grids and terrain? And, just as important, **where does that approach fail?**

## Why I'm doing this

<!-- TODO: write this section yourself, in your own voice.
     A few honest sentences on why this question matters to you
     (e.g. what you saw working with welfare recipient data). -->

## Approach

1. **Target**: percentage of the population below the poverty line (P0), BPS, 2025, all 514 kabupaten/kota.
2. **Features**: non-survey sources only (satellite night-time lights, population, built-up area, terrain).
   Survey-derived indicators such as IPM or per-capita expenditure are deliberately **excluded**: they come from the same surveys as the target, so using them would be leakage in disguise.
3. **Baselines**:
   - national mean
   - province mean (each kab/kota gets its province's average). This is the baseline to beat.
4. **Models**: linear model first, then gradient boosting (LightGBM).
5. **Validation**: leave-one-province-out cross-validation. Neighbouring regions look alike, so random train/test splits would overstate accuracy.
6. **Error analysis**: where the model misses, and what those misses have in common.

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
# TODO: add download + build steps as the scripts are written
```

Satellite features are computed with Google Earth Engine, which needs a Cloud project registered for noncommercial use. See `DATA_SOURCES.md`.

## Data sources

See [`DATA_SOURCES.md`](DATA_SOURCES.md) for every dataset, its license and how to cite it.

## Author

Viddie Johnpitra Pilat
<!-- TODO: add links (portfolio, LinkedIn, Instagram) -->

## License

Code: MIT (see [`LICENSE`](LICENSE)).
Data: each dataset stays under its own license (see [`DATA_SOURCES.md`](DATA_SOURCES.md)).
