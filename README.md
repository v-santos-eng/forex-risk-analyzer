# Forex Risk Analyzer

![Python](https://img.shields.io/badge/python-3776AB?logo=python&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue)

Sizes a forex position from the risk you accept per trade, then shows what spread, commission, swap and Brazilian taxes do to the result.

The part that sets it apart is the tax model: Brazilian income tax (IR, 15% on profit by default) and IOF (0.38% by default) are charged inside every simulated trade, so the numbers come out net of tax instead of gross.

## The problem

Position-size calculators usually stop at lots and margin. For a trader taxed in Brazil that leaves out two lines that change the answer, and it says nothing about what a given win rate and reward ratio produce after costs over months of trading.

## What it does

- Sizes positions three ways: fixed risk per trade, Kelly criterion and volatility adjustment (`position_calculator.py`).
- Charges spread, commission, swap, IOF and IR on each trade before reporting profit or loss (`forex_analyzer.py`).
- Simulates months of trades from the inputs you set: capital, risk per trade, leverage, win rate, reward ratio, trades per month.
- Compares leverage levels side by side and flags settings that break its own risk limits, such as risk per trade above 5% or leverage above 100:1.
- Reports Sharpe ratio, profit factor, maximum drawdown, expectancy and the other metrics computed in `calculate_performance_metrics`.
- Runs as a Streamlit dashboard (`forex_dashboard.py`) and exports reports to Excel and PDF.

## Stack

Python · NumPy · pandas · Matplotlib · Seaborn · Streamlit · Plotly · openpyxl · ReportLab

## Running it

```bash
pip install -r requirements.txt
python exemplo_completo.py        # worked examples, writes an Excel report
streamlit run forex_dashboard.py  # dashboard at http://localhost:8501
```

Or from Python:

```python
from forex_analyzer import ForexAnalyzer, TradingParameters

params = TradingParameters(
    capital_inicial=10000.0,
    porcentagem_risco=2.0,
    alavancagem=50,
    win_rate=65.0,
    rr_ratio=1.5,
)
results = ForexAnalyzer(params).simulate_trading_scenario(months=48)
print(f"Total return: {results['total_return']:.2f}%")
```

Parameter names are in Portuguese, as in the code. The dashboard command is not verified here; it needs the Streamlit and Plotly packages from `requirements.txt`.

## About the data

There is no market data in this repository and the simulation reads none. Each trade is drawn at random from the win rate and reward ratio you set, so the output is arithmetic on your assumptions, not a forecast and not a backtest. Tax rates are parameters with the defaults above; check the current rules before relying on them.

The Portuguese manual, formulas and worked examples are in [docs/](docs/).

## License

MIT. See [LICENSE](LICENSE).

This is an analysis tool, not financial advice. Trading involves risk of loss.
