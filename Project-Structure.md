# Overview
```bash
.
├─ README.md                     # project overview and usage notes
├─ requirements.txt              # Python dependencies
├─ artifacts/
│  └─ isolation_forest.pkl       # saved Isolation Forest model artifact
└─ src/
   ├─ __init__.py                # marks src as a package
   ├─ deploy/
   │  └─ coral_inference.py      # Coral/Edge TPU inference entrypoint
   ├─ models/
   │  ├─ isolation_forest.py     # tabular Isolation Forest training/inference
   │  └─ isolation_forest_timeseries.py  # time-series Isolation Forest variant
   └─ utils/
      ├─ __init__.py             # utilities package init
      ├─ data.py                 # data loading/preprocessing helpers
      └─ visualization.py        # plotting and visualization helpers
```