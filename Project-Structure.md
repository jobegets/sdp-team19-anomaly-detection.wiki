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
   │  └─ coral_inference.py      # Coral inference entrypoint
   ├─ models/
   │  ├─ isolation_forest.py     # Isolation Forest training/inference
   │  └─ isolation_forest_timeseries.py  # time-series Isolation Forest variant
   └─ utils/
      ├─ __init__.py             # marks util as a package
      ├─ data.py                 # data loading/preprocessing helpers
      └─ visualization.py        # plotting and visualization helpers

# Details
Below are the details of important functions in each relevant package. These were automatically generated using [pydoc](https://docs.python.org/3/library/pydoc.html). 

## `src/deploy/coral_inference.py`
```md

```



```