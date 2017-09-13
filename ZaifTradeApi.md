## ZaifTradeApi クラス

現物での取引を行うために使用します

## 使い方

```python
from zaifapi import ZaifTradeApi

zaif = ZaifTradeApi()
zaif.trade(
    currency_pair='btc_jpy',
    action='bid',
    price=500000,
    amount=0.8
)
```

## メソッド一覧

### get_info

### get_info2

### get_personal_info

### get_id_info

### trade_history

### active_orders

### withdraw_history

### deposit_history

### withdraw

### cancel_order

### trade

