# Stock Market Time Series Forecasting

This project demonstrates time series forecasting techniques for stock market data, specifically focusing on Goldman Sachs (GS) stock prices. The implementation includes both traditional statistical methods (ARIMA) and deep learning approaches (LSTM) for time series prediction.

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Methodology](#methodology)
- [Results](#results)
- [Dependencies](#dependencies)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## Project Overview
Time series forecasting is crucial in financial markets for making informed investment decisions. This project explores different time series components (trend, seasonality, noise) and implements forecasting models to predict stock prices.

## Features
- Data visualization of stock price trends and patterns
- Time series decomposition into trend, seasonality, and residual components
- Stationarity testing using Augmented Dickey-Fuller test
- ARIMA (AutoRegressive Integrated Moving Average) modeling
- LSTM (Long Short-Term Memory) neural network for sequence prediction
- Performance evaluation using metrics like MSE, MAE, and RMSE

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Time_Series_forcasting
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

3. Install the required packages:
```bash
pip install -r requirements.txt
```

## Usage

1. Ensure you have the required data file (`gs.us.txt`) in the project directory.
2. Open and run the Jupyter notebook `Stock Market Time Series Forecasting.ipynb`:
```bash
jupyter notebook "Stock Market Time Series Forecasting.ipynb"
```

3. The notebook is organized into sections:
   - Data loading and exploration
   - Time series visualization
   - Stationarity testing
   - ARIMA modeling
   - LSTM implementation
   - Model evaluation

## Methodology

### Data Preprocessing
- Data loading and cleaning
- Train-test split (90-10%)
- Feature scaling using MinMaxScaler
- Sequence creation for time series data

### Models
1. **ARIMA (AutoRegressive Integrated Moving Average)**
   - Automated parameter selection using `auto_arima`
   - Rolling forecast implementation
   - Performance evaluation

2. **LSTM (Long Short-Term Memory)**
   - Multiple LSTM layers with dropout for regularization
   - Adam optimizer with mean squared error loss
   - Sequence prediction using time steps

## Results

The project includes visualizations comparing actual vs predicted stock prices for both ARIMA and LSTM models. Performance metrics (MSE, MAE, RMSE) are calculated to evaluate model accuracy.

## Dependencies

- Python 3.7+
- NumPy
- pandas
- Matplotlib
- scikit-learn
- statsmodels
- Keras with TensorFlow backend
- Plotly (for interactive visualizations)
- Jupyter Notebook

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Dataset sourced from [Kaggle](https://www.kaggle.com/borismarjanovic/price-volume-data-for-all-us-stocks-etfs)
- Built with ❤️ for educational purposes
