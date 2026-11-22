# US LTL freight prices and transit times (Transportli)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24447432.svg)](https://doi.org/10.5281/zenodo.24447432)

> Also on Hugging Face: <https://huggingface.co/datasets/Transportli/us-ltl-freight-prices>. Canonical source and explanations: <https://transportli.com/ltl-freight/what-is-ltl-freight/>. Releases of this repository are archived on Zenodo with a DOI.

Three small tables of **real, measured** LTL (less-than-truckload) freight data from [Transportli](https://transportli.com/), a US marketplace that matches shipments with vetted carriers. The figures are aggregates of real carrier quotes on 298 US lanes (1,487 quotes), not model estimates. Every row carries a `source_url` that points to the Transportli page that explains the numbers.

- Snapshot: **November 2026**
- License: **CC BY 4.0**. Please credit **Transportli** and link to the `source_url` of the table you use (see Citation).
- Site: <https://transportli.com/> · LTL guide: <https://transportli.com/ltl-freight/what-is-ltl-freight/> · Data license: <https://transportli.com/data-license/>
- DOI (all versions, via Zenodo): <https://doi.org/10.5281/zenodo.24447432>
- Same data on GitHub: <https://github.com/Transportlicom/us-ltl-freight-prices> · Kaggle: <https://www.kaggle.com/datasets/transportli/us-ltl-freight-prices-and-transit-times> · Harvard Dataverse: <https://doi.org/10.7910/DVN/WBLQ41>
- Companion datasets: [Transportli/us-car-shipping-prices](https://huggingface.co/datasets/Transportli/us-car-shipping-prices) (car shipping prices, transit times and broker data) and [Transportli/us-container-drayage-rates](https://huggingface.co/datasets/Transportli/us-container-drayage-rates) (container drayage)

## Tables

| Config | Rows | What a row is | Source page |
|---|---|---|---|
| `ltl_weight_bands` | 6 | One shipment-weight band: median cheapest quote, price per 100 lb and per mile, median distance | [LTL guide](https://transportli.com/ltl-freight/what-is-ltl-freight/) |
| `ltl_distance_bands` | 6 | One distance band: median cheapest quote, price per mile, shipment weight and transit days (median, 25th and 75th percentile, cheapest and fastest option) | [LTL guide](https://transportli.com/ltl-freight/what-is-ltl-freight/) |
| `ltl_quote_summary` | 18 | One headline metric with its definition: median cheapest quote, spread between carriers, cheapest versus fastest, transit | [LTL cost](https://transportli.com/blog/how-much-does-ltl-freight-cost/) |

```python
# From Hugging Face (or read the CSVs in data/ directly)
from datasets import load_dataset
ds = load_dataset("Transportli/us-ltl-freight-prices", "ltl_quote_summary", split="train")
print(ds.to_pandas())
```

## How the numbers are made

The source is the set of 298 lanes with real LTL carrier quotes on our LTL state pages: 1,487 quotes in total, a median of 5 per lane, from about 40 carriers. Carrier names, lane-level rows and single quotes are **not** published.

- The **cheapest quote** of a lane is the lowest price among the carriers that quoted it. The **spread** compares the middle and the highest quote of each lane with the cheapest one.
- **Weight bands** group lanes by the shipment weight we quoted. **Distance bands** group lanes by road miles (Hawaii excluded from distance figures).
- **Transit days** are the days each carrier quoted. The "fastest option" is the quote with the fewest days on that lane.
- `ltl_quote_summary` lists each metric with its definition in the `definition` column.

## Limits

- These are **quotes, not booked prices or market averages.** A carrier sets the final rate when it accepts a shipment, and discounts, freight class, accessorials and pickup type change a real price.
- The figures describe the shipment each of our LTL guides quoted (weights run from a few pounds to several thousand), so they are not a standard shipment. A weight band compares different lanes with different shipments, not the same lane at different weights.
- The lanes are the ones we publish guides for, so large metros and busy corridors are over-represented. The data is a snapshot, not a time series.

## Citation

> Transportli, *US LTL Freight Prices and Transit Times*, November 2026. <https://transportli.com/ltl-freight/what-is-ltl-freight/> DOI: <https://doi.org/10.5281/zenodo.24447432>.

```bibtex
@misc{transportli_ltl_freight_data_2026_11,
  title  = {US LTL Freight Prices and Transit Times},
  author = {Transportli},
  year   = {2026},
  url    = {https://transportli.com/ltl-freight/what-is-ltl-freight/},
  doi    = {10.5281/zenodo.24447432},
  note   = {Snapshot November 2026. Hugging Face dataset Transportli/us-ltl-freight-prices}
}
```

## About Transportli

Transportli is a marketplace that connects customers with independent, vetted carriers. It is not a carrier and does not move freight itself, and it earns revenue by matching a shipment with a carrier. Questions and corrections: <https://transportli.com/contact-us/>.

## Changelog

- November 2026: first release.
- Updated monthly. Each GitHub release is archived on Zenodo with its own version DOI.
