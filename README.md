# Portfolio-Correlation-Matrix
import yfinance as yf
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

tickers = ['NVDA','MSFT','AMZN','WMT','CAT','JPM']

prices = yf.download(
    tickers,
    period='1y',
    auto_adjust=True
)['Close']

returns = prices.pct_change().dropna()

correlation_matrix = returns.corr()

plt.figure(figsize=(10,8))

sns.heatmap(
    correlation_matrix,
    annot=True,
    cmap='RdYlGn',
    vmin= -1,
    vmax=1,
    center=0,
    fmt='.2f'
)

plt.title('Portfolio Correlation Matrix')
plt.show
