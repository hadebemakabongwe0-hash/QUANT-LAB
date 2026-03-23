# Quantitative Trading System

Institutional-grade, local-first quantitative trading system built in Python.

## Architecture

```
quant_system/
├── bot/
│   ├── bot_v6.py              # Live trading bot
│   └── execution/
│       ├── mt5_connector.py   # MT5 broker (Broker ABC + MT5Broker)
│       └── paper_broker.py    # Simulated broker for testing
├── research/
│   ├── feature_engineering.py # Feature computation & store
│   ├── train_model.py         # ML model training (RandomForest)
│   └── backtester.py          # Event-driven backtest engine
├── data/
│   ├── feature_store.parquet  # Computed features
│   └── trades_log.csv         # Trade log
├── models/
│   └── regime_model.pkl       # Trained classifier
└── dashboard/
    └── app.py                 # Streamlit monitoring dashboard
```

## Quick Start

### 1. Install dependencies
```bash
pip install numpy pandas scikit-learn streamlit
# For live trading: pip install MetaTrader5 (Windows only)
```

### 2. Generate features & train model
```bash
cd quant_system
python research/feature_engineering.py   # generates synthetic data + features
python research/train_model.py           # trains model
```

### 3. Run backtest
```bash
python research/backtester.py
```

### 4. Paper trading
```bash
python bot/bot_v6.py --paper --interval 5
```

### 5. Live trading (requires MT5)
```bash
python bot/bot_v6.py --live
```

### 6. Dashboard
```bash
streamlit run dashboard/app.py
```

## Risk Management
- Max 2% risk per trade
- Max 5% daily loss limit
- Max 3 consecutive losses before halt
- Position sizing scaled by model confidence

## Retraining Loop
1. Bot logs all trades to `data/trades_log.csv`
2. Run `feature_engineering.py` to update feature store
3. Run `train_model.py` to retrain
4. Bot automatically loads latest model on restart
