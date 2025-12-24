<h1 align="center">Student Performance Analysis - End-to-End ML Project</h1>

## Overview

This project is an end-to-end machine learning pipeline for analyzing and predicting student performance. It covers data ingestion, preprocessing, model training, evaluation, and deployment using a Flask web application. The project demonstrates best practices in structuring ML code, modularization, and reproducibility.

## Features

- Exploratory Data Analysis (EDA) in Jupyter Notebooks
- Data ingestion, transformation, and model training modules
- CatBoost and other ML models for regression tasks
- Modular codebase with clear separation of concerns
- Exception handling and logging
- Flask web app for user-friendly predictions

## Project Structure

```
├── app.py                  # Flask application entry point
├── requirements.txt        # Python dependencies
├── setup.py                # Project setup script
├── artifacts/              # Data splits and intermediate files
├── catboost_info/          # CatBoost training logs and artifacts
├── notebook/               # Jupyter notebooks for EDA and model training
│   ├── 1 . EDA STUDENT PERFORMANCE .ipynb
│   └── 2. MODEL TRAINING.ipynb
├── src/                    # Source code
│   ├── components/         # Data ingestion, transformation, model trainer
│   ├── pipeline/           # Training and prediction pipelines
│   ├── exception.py        # Custom exception handling
│   ├── logger.py           # Logging utility
│   └── utils.py            # Helper functions
├── templates/              # HTML templates for Flask app
│   ├── home.html
│   └── index.html
```

## How to Run

1. **Clone the repository**

   ```bash
   git clone <repo-url>
   cd mlproject-main
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Flask app**

   ```bash
   python app.py
   ```

   The app will be available at `http://0.0.0.0:5000/` by default.

4. **Use the Web Interface**
   - Go to the home page and enter student details to get performance predictions.

## Notebooks

- `notebook/1 . EDA STUDENT PERFORMANCE .ipynb`: Exploratory data analysis
- `notebook/2. MODEL TRAINING.ipynb`: Model training and evaluation

## Main Modules

- **src/components/data_ingestion.py**: Loads and splits the data
- **src/components/data_transformation.py**: Preprocesses features
- **src/components/model_trainer.py**: Trains and evaluates ML models
- **src/pipeline/train_pipeline.py**: Orchestrates the training pipeline
- **src/pipeline/predict_pipeline.py**: Handles prediction logic for the web app

## Deployment

The project is deployed as a Flask web application. Users can input student data via a web form and receive predicted scores.

## Author

- Krish (krishnaik06@gmail.com)

## License

This project is for educational purposes.
