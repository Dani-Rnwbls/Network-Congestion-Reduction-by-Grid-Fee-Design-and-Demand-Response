# Network congestion reduction by grid fee design and demand response

Replication package for the Monte Carlo case study of four residential grid fees on a 53-household low-voltage feeder: flat (FF), time-of-use (ToUF), capacity-based (CBF), and a day-ahead fee driven by a bidirectional LSTM forecast (DAF).

Household scheduling is a mixed-integer linear program (Gurobi). Congestion in the paper was evaluated with AC power flow (pandapower). The feeder topology is not in this archive; see [NOTICE.md](NOTICE.md). The published result tables are included, so the statistical tests and the LSTM figure can be regenerated without rerunning the optimization.

## Layout

Scripts, profiles, and result tables are in `data/`. Run the Python commands from that directory. `requirements.txt` is in this folder.

```
data/mc_data.py                      profile loader and DER/DET assignment
data/mc_opt_grid.py                  household MILP and LV network
data/mc_forecast.py                  bidirectional LSTM
data/run_mc.py                       10 seeds, cases 1–3, DAF sensitivity
data/run_wp2_economics.py            bills, DSO revenue, CBF sensitivity
data/paired_wilcoxon_contrasts.py    Wilcoxon tests and paired t intervals
data/log_lstm_history.py             LSTM loss history and convergence figure
data/Features.xlsx                   calendar features and hourly prices
data/Data/07_Combined/               hourly profiles consumed by the Monte Carlo
data/mc_*.csv, data/lstm_history_seed_*.csv
```

## Install

Python 3.12. From this directory:

```bash
python -m venv .venv
```

On Windows, activate with `.venv\Scripts\activate`. On macOS or Linux, `source .venv/bin/activate`. Then:

```bash
pip install -r requirements.txt
```

`gurobipy` also needs a local [Gurobi](https://www.gurobi.com/academia/) license. Academic licenses are free. The two commands in the next section do not need Gurobi or a GPU. TensorFlow is imported only when an LSTM is trained.

## Reproduce the published statistics and the LSTM figure

These commands read the CSV files already in `data/`. Run them from that directory:

```bash
cd data
python paired_wilcoxon_contrasts.py
python log_lstm_history.py --plot-only
```

`paired_wilcoxon_contrasts.py` prints exact two-sided Wilcoxon signed-rank tests and paired 95% Student-t intervals from `mc_grid_results.csv` and `mc_daf_sensitivity.csv`.

`log_lstm_history.py --plot-only` writes `02_Paper_Energies/Figures/Fig_LSTM_Loss.pdf` and `02_Paper_Energies/Figures/Fig_LSTM_Loss.png` in the parent of `data/`, from `lstm_history_seed_0.csv` … `lstm_history_seed_9.csv`.

## Rerun the Monte Carlo

Run these from `data/`. `raw_profiles_cache.pkl` is already in that folder, so a rerun loads it. If the cache is missing, `mc_data.py` rebuilds it from the gzip-compressed CSV profiles (`.csv.gz`) in `Data/07_Combined/`. Each seed then writes `ckpt_seed_<n>.pkl` so an interrupted run can resume. A full run solves the household MILP, trains the LSTM, and runs the power flow for 10 assignments and three dynamic-tariff penetration cases. It needs a Gurobi license, a local network in `build_lv_network()` (see [NOTICE.md](NOTICE.md)), and several hours on a workstation.

```bash
cd data
python run_mc.py --seeds 10 --workers 5
python run_wp2_economics.py --seeds 10 --workers 5
```

`run_mc.py` overwrites:

- `mc_grid_results.csv` — transformer, voltage, and line metrics
- `mc_forecast_results.csv` — LSTM test metrics
- `mc_daf_sensitivity.csv` — Case 2 day-ahead fee variants

`run_wp2_economics.py` does not retrain the LSTM. It overwrites:

- `mc_wp2_economics.csv` — DSO revenue and household bills
- `mc_wp2_cbf_sensitivity.csv` — capacity threshold and surcharge variants

To record training curves again and check them against the published forecast metrics, still from `data/`:

```bash
python log_lstm_history.py --seeds 10 --workers 4
```


## Experiment encoded in the scripts

- 53 households, hourly steps, evaluation window 1 October–31 December 2024 (92 noon-to-noon days). The LSTM is trained on the flat-fee feeder loading from 2023, validated on the first half of 2024, and tested on the second half of 2024.
- DER portfolio inside one seed is shared by all three cases. Dynamic-tariff households are nested: Case 1 = 0, Case 2 = 13 (24.5%), Case 3 = 27 (50.9%).
- Each assignment draws 27 PV, 27 heat-pump, and 27 BEV profiles, and 13 batteries among the PV households. Seeds are `0` … `9` (`numpy` Generator seed `1000 + seed`).
- Fee levels used in the scripts, net ct/kWh: FF 8.12; base 6.82; ToUF high/low 13.58/2.32; DAF high 9.37 when the daily peak exceeds 100% of the 100 kVA transformer (`DAF_PEAK_THRESHOLD = 100` on pandapower loading percent).

## Data

| Path | Contents |
| --- | --- |
| `Data/07_Combined/01_Home` | 53 base-load profiles (LoadProfileGenerator). The filename encodes household type and annual energy. |
| `Data/07_Combined/02_HP` | 50 water-to-water heat-pump profiles used as the draw pool (heatpump.ninja; temperature from a Jena weather station). Each realization assigns 27 of them. |
| `Data/07_Combined/03_PV` | 3 PV profiles: 7 kWp south, 14 kWp south, 14 kWp east/west, tilt 35° (pvlib). |
| `Data/07_Combined/04_BEV` | 23 non-commuter BEV profiles, hourly. |
| `Data/07_Combined/05_BEV_Commute` | 32 commuter BEV profiles, hourly. Commuter profiles are matched to commuting base loads. |
| `Features.xlsx` | Sheet `Std`: datetime and standardized hour, day, weekday, temperature, GHI, and price features. Sheet `Abs`: price in ct/kWh used by the household model. |

Profiles are synthetic. Upstream generation scripts (emobpy, pvlib, price download, LoadProfileGenerator export) are not required to run this package and are not included.

## Citation

See [CITATION.cff](CITATION.cff). Add the article DOI there before the Zenodo deposit. Zenodo reads this file when the GitHub repository is archived.

```
Friedrich, D., Schirmer, M., and Li, P.
Network Congestion Reduction by Grid Fee Design and Demand Response.
```

## License

The Python code is released under the MIT License ([LICENSE](LICENSE)).

The synthetic profiles and `Features.xlsx` may be shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to the paper. The feeder topology is not included; see [NOTICE.md](NOTICE.md).
