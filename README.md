AI-based recommendation system for model adaptation in oil well digital twins.
# Digital Twin Well Recommender

[Live Demo](https://digital-twin-adapt--aysy0131.replit.app)
This repository contains code fragments, notebooks and experimental results for a master's thesis on an intelligent recommender system for model adaptation in digital twins of oil wells.

## Project goal

The goal of the project is to develop an intelligent recommender system that supports model adaptation in digital twins of oil wells using production data, weak labels, anomaly analysis and decision fusion logic.

## Main components

- Data preprocessing and unification
- Analyze oil well data.
- Detect abnormal well behavior.
- Assess data quality issues.
- Support model adaptation in digital twins.
- Generate recommendation logic for well monitoring.
- Weak label generation
- Core recommender model
- Anomaly layer based on the 3W dataset
- Fusion logic for final engineering action selection
- Experimental evaluation and validation

## Data sources

The experiments are based on:
- Volve production dataset
- An external Russian production dataset
- 3W dataset for undesirable events and anomaly analysis

Raw datasets are not included in this repository. The repository contains only code structure, selected notebooks and experimental outputs.

## Models

The following machine learning models were considered:
- Logistic Regression
- Random Forest
- Gradient Boosting

The final core recommender is based on Gradient Boosting. The anomaly layer is based on Random Forest.

## Results

The repository includes selected experimental outputs:
- confusion matrices
- feature importance plots
- validation results
- model comparison tables

## Technologies

- Python
- pandas
- scikit-learn
- matplotlib
- Jupyter Notebook

  ## Project Structure

```text
notebooks/     Experimental notebooks
src/           Python modules
data/          Sample or synthetic data only
results/       Metrics, outputs, and analysis
figures/       Charts and visualizations
docs/          Methodology and project notes

## Author

Ahmed Samy Mohamed Gomaa  
Master's program: Software Engineering and Artificial Intelligence Systems
