# Overview
```bash
.
├─ README.md                     # project overview and usage notes
├─ requirements.txt              # Python dependencies
├─ artifacts/
│  └─ isolation_forest.pkl       # saved Isolation Forest model artifact
└─ src/
   ├─ deploy/
   │  └─ coral_inference.py      # Coral inference entrypoint
   ├─ models/
   │  ├─ isolation_forest.py     # Isolation Forest training/inference
   │  └─ isolation_forest_timeseries.py  # time-series Isolation Forest variant
   └─ utils/
      ├─ data.py                 # data loading/preprocessing helpers
      └─ visualization.py        # plotting and visualization helpers
```

# Details
Below are the details of important functions in each relevant package. These were automatically generated using [pydoc](https://docs.python.org/3/library/pydoc.html). 

## Inference

### `src/deploy/coral_inference.py`
```
NAME
    coral_inference

FUNCTIONS
    stream_scores(csv_path: pathlib._local.Path, artifact_path: pathlib._local.Path) -> None
        Simulate streaming sensor data and print anomaly scores using a pre-trained model.

        Args:
            csv_path: Path to the CSV containing sensor readings.
            artifact_path: Path to a joblib artifact with model, scaler, feature_cols, and threshold.

        Raises:
            FileNotFoundError: If the artifact path does not exist.

        Returns:
            None. Streams scores and logs inference results.
```
## Model Training

### `src/models/isolation_forest_timeseries.py`
```
NAME
    isolation_forest_timeseries

FUNCTIONS
    run_isolation_forest(
        driving_df: pandas.core.frame.DataFrame,
        threshold_quantile: float = 0.8,
        window_size: int = 25,
        contamination: float = 0.01,
        random_state: int = 42
    ) -> tuple[pandas.core.frame.DataFrame, float]
        Train IsolationForest on rolling-mean windows and flag anomalies.

        Args:
            driving_df: Preprocessed driving data.
            threshold_quantile: Quantile of anomaly scores used to set the alert threshold.
            window_size: Rolling window length for mean features.
            contamination: Expected proportion of anomalies for the IF model.
            random_state: Seed for reproducibility.

        Returns:
            result_df: Window-aligned copy with new anomaly_score, any_bms_fault, anomalous_flag.
            threshold: Score cutoff derived from threshold_quantile.

        Raises:
            KeyError: If required columns (Time, BMS Disch Enable) are missing.
            ValueError: If no numeric features, no normal windows, or too few samples for the window_size.
```

### `src/models/isolation_forest.py`
This is the current model saved and used for inference.

```
NAME
    isolation_forest

FUNCTIONS
    run_isolation_forest(
        driving_df: pandas.core.frame.DataFrame,
        contamination: float = 0.01,
        threshold_quantile: float = 0.8,
        random_state: int = 42
    ) -> tuple[pandas.core.frame.DataFrame, float, sklearn.preprocessing._data.MinMaxScaler, sklearn.ensemble._iforest.IsolationForest, list[str]]
        Train IsolationForest on normal data and score all points.

        Args:
            driving_df: Preprocessed driving data.
            contamination: Expected proportion of anomalies for the IF model.
            threshold_quantile: Quantile of anomaly scores used to set the alert threshold.
            random_state: Seed for reproducibility.

        Returns:
            result_df: Copy of input with new anomaly_score, any_bms_fault, anomalous_flag.
            threshold: Score cutoff derived from threshold_quantile.
            scaler: Fitted MinMaxScaler.
            iso: Fitted IsolationForest model.
            feature_cols: List of original feature column names used for training.

        Raises:
            KeyError: If required columns (Time, BMS Disch Enable) are missing.
            ValueError: If no usable numeric features or no normal samples are available.
```
## Helper Functions

### `src/utils/data.py`
```
NAME
    data

FUNCTIONS
    load_driving_data(csv_path: pathlib._local.Path) -> pandas.core.frame.DataFrame
        Load and clean a driving CSV to a filtered DataFrame.

        Args:
            csv_path: Path to the raw sensor CSV.

        Returns:
            DataFrame with cleaned column names, sorted by time, and limited to samples where car is driving (RPM >0.5).

        Raises:
            FileNotFoundError: If the CSV path does not exist.
```

### `src/utils/visualization.py`
```
NAME
    visualization

FUNCTIONS
    early_detection_stats(
        driving_df: pandas.core.frame.DataFrame,
        lookback_seconds: float = 1.0
    ) -> tuple[int, int, float]
        Count faults detected before their flag and compute average lead time (seconds).

        Args:
            driving_df: DataFrame containing Time, any_bms_fault, and anomalous_flag columns.
            lookback_seconds: Time window before each fault start to credit early detections.

        Returns:
            A tuple of (num_fault_segments, num_detected_early, mean_lead_time_seconds).

    plot_features_over_time(df: pandas.core.frame.DataFrame) -> None
        Plot every numeric feature over time as stacked Plotly subplots.

        Args:
            df: DataFrame containing a Time column and numeric feature columns to plot.

        Returns:
            None. Displays an interactive Plotly figure.

    plot_new_anomaly_windows(
        driving_df: pandas.core.frame.DataFrame,
        anomaly_times: list[float],
        window_seconds: float = 1.0,
        feature_cols: list[str] | None = None
    ) -> None
        Expand the first model-only anomaly into per-feature windows.

        This is a proof of concept that models what the FSAE team would see for each fault found.

        Args:
            driving_df: Full driving dataframe with Time and numeric feature columns.
            anomaly_times: List of timestamps (seconds) where the model flagged anomalies without BMS faults.
            window_seconds: Window size in seconds to display before and after an anomaly.
            feature_cols: Optional subset of numeric columns to plot; defaults to all numeric columns except Time.

        Returns:
            None. Displays an interactive Plotly figure with one column per anomaly and one row per feature.

    plot_results(
        driving_df: pandas.core.frame.DataFrame,
        threshold: float,
        window_seconds: float = 1.0,
        feature_cols: list[str] | None = None
    ) -> None
        Visualize anomaly scores, flags, and key pack signals.

        Produces a multi-row Plotly figure with anomaly scores (and threshold), predicted flags,
        and selected pack signals. If model-only anomalies exist (flagged but no BMS fault),
        the first one is expanded via `plot_new_anomaly_windows`.

        Args:
            driving_df: Dataframe containing time-series data with anomaly_score, anomalous_flag, any_bms_fault.
            threshold: Anomaly score cutoff used for flagging.
            window_seconds: Time span window to show around the first model-only anomaly.
            feature_cols: Optional explicit list of numeric feature columns for window plots; defaults to all numeric.

    print_evaluation(
        driving_df: pandas.core.frame.DataFrame,
        lookback_seconds: float = 1.0
    ) -> None
        Print high-level evaluation metrics for anomaly flags vs. BMS faults.

        Includes recall on faults, false positives on normal operation, a confusion matrix,
        model-only anomaly count, and early detection stats within the lookback window.

        Args:
            driving_df: DataFrame with any_bms_fault and anomalous_flag columns.
            lookback_seconds: Time window before each fault start to count early detections.

        Returns:
            None. Metrics are logged.
```

#### Example Output
<img width="1393" height="808" alt="image" src="https://github.com/user-attachments/assets/2787667c-2db6-4869-ad5a-41379f19e77d" />
<img width="1393" height="808" alt="image" src="https://github.com/user-attachments/assets/450a3f7e-3e81-488f-8482-ff93e3d64019" />
<img width="1393" height="808" alt="image" src="https://github.com/user-attachments/assets/20bf688f-2aa5-41a6-9b33-2587fc8ff32a" />
<img width="827" height="251" alt="image" src="https://github.com/user-attachments/assets/d1248f76-bf25-4e87-81f8-7b0fc805836b" />


