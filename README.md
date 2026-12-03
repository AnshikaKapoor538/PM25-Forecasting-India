# Forecasting Hourly and Day-Ahead PM2.5 in Indian Cities with Machine Learning

**Project ID:** 44C-V2  
**Institution:** Goa Institute of Management  
**Forecast horizons:** 1 hour and 24 hours  
**Baseline:** Persistence forecasting

## Project overview

This project evaluates whether machine-learning models improve hourly and day-ahead PM2.5 forecasts over a persistence baseline across Indian cities. It compares Persistence, Ridge Regression, Random Forest and LightGBM using chronological development and test periods.

The work is intended as a historical forecasting comparison. The reported results do not establish a validated real-time public-warning system or health benefit.

## Repository contents

- `PM25_Forecasting_India.ipynb` — project notebook containing data inspection, cleaning, exploratory analysis, forecasting pipeline, evaluation and diagnostic analyses.
- `requirements.txt` — package versions recorded by the notebook execution environment.

## Dataset

The analysis uses the `city_hour.csv` file from:

Rohan Rao, **Air Quality Data in India (2015–2020)**, Kaggle:  
https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india

The raw CSV is not included in this repository. Download `city_hour.csv` from the Kaggle dataset page and place it in the notebook environment as `/content/city_hour.csv`.

The notebook records the input file SHA-256 as:

`fae474062ec6b10af7c5b2ac4e32f5c240a0ef80835ee3a50332fec06e2190a4`

This hash is a check for the input dataset file; it is **not** a hash of the notebook or source code.

## Running the notebook

The notebook was prepared for Google Colab.

1. Download `city_hour.csv` from the Kaggle link above.
2. Open `PM25_Forecasting_India.ipynb` in Google Colab.
3. Upload `city_hour.csv` to the Colab session so that its path is `/content/city_hour.csv`.
4. In Colab, install the listed dependencies if they are not already available:

   ```bash
   pip install -r requirements.txt
   ```

   If using Colab, upload `requirements.txt` first or install the packages directly using the package/version list in that file.
5. Run the notebook cells sequentially from top to bottom.
6. The notebook creates intermediate cleaned data files and an `outputs/` directory in the Colab runtime. These outputs are generated during execution and are not required to be committed to this repository.

**Important:** The Colab runtime is temporary. Download any generated outputs you need to retain before the runtime is reset.

## Methodology summary

- The data are ordered by city and timestamp, with timestamp and duplicate checks.
- Negative pollutant readings are treated as missing values.
- The notebook retains its original cleaning and exploratory-analysis sections, followed by a corrected forecasting pipeline.
- Forecast targets are defined at exact `t+1` and `t+24` timestamps. Missing targets are not imputed.
- Predictor construction includes city and calendar features, current pollutant readings, PM2.5 lag features and rolling means based on prior observations.
- Chronological train, validation and test periods are used.
- LightGBM tuning uses chronological development folds. The final learned models are compared on matched eligible development samples for each horizon.
- Models are evaluated against persistence using MAE, MSE, RMSE and R². Additional analyses include paired block/city bootstrap comparisons, sensitivity checks, descriptive PM2.5 bands, severe-episode diagnostics and feature attribution.

## Test-set results

All models below are evaluated on 175,631 test observations for the corresponding horizon. Lower MAE and RMSE are better; higher R² is better.

### 1-hour forecast

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Persistence | 7.3464 | 16.1575 | 0.9001 |
| Ridge | 7.7579 | 15.6632 | 0.9061 |
| Random Forest | 7.1153 | 14.9274 | 0.9147 |
| LightGBM | 7.0191 | 14.5087 | 0.9194 |

### 24-hour forecast

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Persistence | 17.7074 | 34.9167 | 0.5371 |
| Ridge | 17.3472 | 31.3532 | 0.6267 |
| Random Forest | 17.0727 | 31.1629 | 0.6312 |
| LightGBM | 16.8338 | 30.5794 | 0.6449 |

LightGBM has the lowest MAE and RMSE among the evaluated models at both horizons. At the 1-hour horizon, Ridge has higher MAE than persistence despite lower RMSE. Results should therefore be interpreted metric by metric rather than as a blanket improvement for every model and metric.

## Interpretation and limitations

- These are retrospective test-period results on the dataset and split used in the notebook.
- Performance on observed targets does not establish performance on hours where PM2.5 targets are missing.
- The PM2.5 concentration bands and the `>250` severe threshold are descriptive hourly analysis thresholds, not official operational AQI advisories.
- Severe-event detection results should not be interpreted as evidence of a deployed or validated alerting system.
- The notebook's output and results depend on the exact input CSV, package environment and execution order.
- Small numerical differences may occur across software or hardware environments.

## Reproducibility

For reproducibility, use the Kaggle source file specified above, the package versions in `requirements.txt`, and run the notebook sequentially. The notebook records the input dataset hash and package versions in its generated provenance output.

The repository contains the notebook and instructions for obtaining the data; it does not redistribute the raw dataset.

## AI-use declaration

Generative AI assistance (ChatGPT) was used during the development and final review of this project to support selected tasks, including reviewing the project notebook for potential methodological and reproducibility issues, explaining and checking analytical outputs, identifying items requiring verification, and assisting with the preparation and editing of project documentation, including the repository README. The AI tool was not treated as an independent source of empirical evidence. The project team remains responsible for the dataset, code, model execution, interpretation of results, references and final submitted work. AI-assisted suggestions and outputs should be retained only where independently checked and verified.

The project team must ensure that the final submitted text and code comply with the course's AI-use limit and declaration requirements. This README does not certify a Turnitin percentage.
