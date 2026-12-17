# Notice on the low-voltage network model

Bus names, geodata, line lengths, bus connectivity, and cable parameters are not included in this archive. `build_lv_network()` in `data/mc_opt_grid.py` raises `NotImplementedError` until a network is supplied locally.

The case-study feeder was built from data provided by Stadtwerke Jena Netze. The manuscript states that these topology data were supplied under third-party restrictions, so they are omitted here. The published grid, forecast, and bill tables are in the CSV files. `paired_wilcoxon_contrasts.py` and `log_lstm_history.py --plot-only` read those tables and do not need the network.

The synthetic load, heat-pump, PV, and BEV profiles and `Features.xlsx` are not part of the DSO network data.
