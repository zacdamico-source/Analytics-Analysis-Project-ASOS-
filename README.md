# ASOS Stockout Analysis: Estimating "Phantom Revenue"

An exploratory pandas analysis of about 30,000 ASOS fashion listings. It asks one question:

> **How much revenue is ASOS potentially leaving on the table because sizes are out of stock?**

Every product page lists its sizes and marks the unavailable ones as `Out of stock`. The notebook counts those sizes for each product, works out a stockout rate, and multiplies by price. The result is a rough "phantom revenue" figure, which is then compared across brands.

> **Answer: about £1.19M** of potential sales sits behind out-of-stock sizes across 15,443 full-price products. ASOS's own label accounts for 39% of it, and UK sizes 12–18 and items under £20 sell out most often.
>
> **Status:** first pass complete. The notebook runs top to bottom with charts and findings. The data-quality fixes in the [Roadmap](#roadmap) are the next step.

---

## Dataset

| | |
|---|---|
| **Source** | [Asos E-Commerce Dataset – 30,845 products](https://www.kaggle.com/datasets/trainingdatapro/asos-e-commerce-dataset-30845-products) (TrainingDataPro, Kaggle) |
| **File** | `products_asos.csv` (~56 MB, 30,845 rows, 9 columns) |
| **Scope** | Women's clothing listings scraped from asos.com (UK sizes, prices in GBP) |

| Column | Description |
|---|---|
| `url` | Product page URL |
| `name` | Product title, e.g. "New Look trench coat in camel" |
| `size` | Comma-separated sizes; unavailable ones are tagged ` - Out of stock` |
| `category` | Copy of `name` in 99.9% of rows (holds no real category information) |
| `price` | Price in GBP; sale items are stored as text like `Now  22.50` |
| `color` | Colour label (inconsistent case: `BLACK` vs. `Black`) |
| `sku` | ASOS product code |
| `description` | Stringified list of dicts (Product Details, Brand, Size & Fit, Look After Me, About Me) |
| `images` | List of image URLs |

---

## Method (`data.ipynb`)

1. **Load and clean prices.** Read the CSV, convert `price` to numbers, and drop rows that don't parse. This leaves 18,378 rows.
2. **Extract brand.** Take the word after `"by "` in the description ("Coats & Jackets by **New Look**…"). A small lookup table fixes split names (`New` → New Look, `River` → River Island, `TopshopWelcome` → Topshop, …).
3. **Filter brands.** Keep brands with more than 5 listings. This leaves 15,899 rows across 338 brands.
4. **Stockout metrics** for each listing:
   - `Stockout_Count`: the number of sizes marked `Out of stock`
   - `Stockout_Rate`: `Stockout_Count` divided by the number of sizes listed
   - `Lost_Revenue`: `price × Stockout_Count`, assuming one missed sale per unavailable size

---

## Results

From the executed notebook. Counts use unique SKUs (15,443), so repeated listings aren't counted twice.

- **53.9%** of products have at least one size out of stock; on average **27%** of a product's sizes are unavailable.
- Total phantom revenue is **£1,192,053** (£1,216,596 before removing repeated SKUs).
- **ASOS's own label: 39% of the total (about £468K).** This is mostly because it carries the most products. Its stockout rate (28%) is close to the average.
- **Highest stockout rates** among brands with 100+ products: **New Look (42%)** and **Reclaimed Vintage (42%)**. Nike, adidas and the Collusion / ASOS exclusives are the lowest, at 19–23%.
- **Mid-to-large sizes sell out most:** UK 12–18 are out of stock in 30–32% of listings, compared with 24–26% for UK 4–10.
- **Cheaper items sell out more:** 61% of products under £20 have a missing size, falling to 46% for products over £60.

| | |
|---|---|
| ![Phantom revenue by brand](figures/phantom_revenue_by_brand.png) | ![Stockout rate by brand](figures/stockout_rate_by_brand.png) |
| ![Stockouts by UK size](figures/stockout_by_size.png) | ![Stockouts by price band](figures/stockout_by_price.png) |

Top individual listings by phantom revenue:

| Brand | Product | Price | Sizes OOS | Phantom revenue |
|---|---|---:|---:|---:|
| Barbour | Barbour Beadnell wax jacket in black | £219 | 9 | £1,971 |
| Topshop | Topshop premium real leather collared zip-through jacket | £260 | 7 | £1,820 |
| ASOS | ASOS DESIGN premium real leather trench coat in brown | £220 | 7 | £1,540 |
| ASOS | ASOS EDITION geo embellished fringe plunge midi dress | £250 | 6 | £1,500 |
| Topshop | Topshop Baggy co-ord jeans in green cord | £50 | 27 | £1,350 |

> ⚠️ "Phantom revenue" is a **rough proxy, not real lost sales.** It assumes each out-of-stock size would have sold exactly one unit at full price. Read it as a way to rank brands and products, not as money ASOS actually lost.

---

## Known data issues & limitations

Fixing these is the next piece of work. They are listed so the current numbers are read with the right caution:

- **Sale items are dropped.** 12,467 rows (40%) have prices like `Now  22.50`, which fail numeric conversion and get removed. The analysis is therefore biased towards full-price items. Fix: pull out the number, e.g. `df['price'].str.extract(r'([\d.]+)')`.
- **Brand extraction is approximate.** Taking the first word after "by" splits multi-word brands into fragments: `Vero` (Vero Moda), `The`, `&` (& Other Stories), `In` (In The Style), `Noisy` (Noisy May), `Urban`, `CollusionExclusive`, `AsYouExclusive`. The lookup table also spells **"Misss Selfridge"** with a typo. The `Brand` section of `description`, or the brand part of the URL (`asos.com/<brand>/…`), would be more reliable.
- **Columns don't always line up.** In some rows the `url` points to a different product than `name` (the first rows link to a Stradivarius jacket but are named "New Look trench coat"). This looks like a scraping error in the source data.
- **Repeated rows.** There are 343 exact duplicate rows and 873 repeated product codes. These should be removed before adding up totals.
- **`category` is not a category.** It duplicates `name`, so a real category (coats, dresses, jeans…) would have to be worked out from the product title or description.
- **A single snapshot.** This is stock at the moment of scraping, so the data can't separate items that are permanently sold out from those briefly out of stock.

---

## Roadmap

- [ ] Parse sale prices instead of dropping them, and compare stockouts on sale vs. full-price items
- [ ] Get brands reliably from the description's `Brand` section or the URL, and fix the "Misss" typo
- [ ] Remove repeated product codes before adding up totals
- [ ] Standardise colours (`BLACK` / `Black` → `black`)
- [ ] Work out a product category from the title (coat, dress, jeans, …)
- [x] Charts: phantom revenue and stockout rate by brand, stockouts by size, stockouts by price band
- [x] Write up key findings at the end of the notebook

---

## Running it

```bash
cd "ASOS Analysis"
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook data.ipynb
```

**Data isn't included in the repo** (the CSV is about 56 MB). Download `products_asos.csv` from the
[Kaggle dataset](https://www.kaggle.com/datasets/trainingdatapro/asos-e-commerce-dataset-30845-products)
and put it next to `data.ipynb`. It's listed in `.gitignore`, so it won't be committed.

## Project structure

```
ASOS Analysis/
├── data.ipynb          # analysis notebook (executed, with findings)
├── figures/            # charts saved by the notebook
├── products_asos.csv   # raw dataset: download from Kaggle (git-ignored)
├── requirements.txt    # Python dependencies
├── .gitignore
└── README.md
```

**Tools:** Python, pandas, matplotlib and seaborn.
