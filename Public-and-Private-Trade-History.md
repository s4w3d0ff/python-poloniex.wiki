Poloniex has 2 api commands with the same name (`returnTradeHistory`). To work around this issue, this wrapper uses the names `returnTradeHistory` for private trade history, and `marketTradeHist` for public trade history.

**Public** trade history:
```python
print(polo.marketTradeHist('BTC_ETH'))
```
**Private** trade history (requires api keys):
```python
print(polo.returnTradeHistory('BTC_ETH'))
```