## ZaifLeverageTradeApiクラス

レバレッジ取引を行うために使用します

## 使い方

```python
from zaifapi import ZaifLeverageTradeApi

zaif = ZaifLeverageTradeApi()
zaif.create_position(
    type='futures',
    group_id=1,
    currency_pair='btc_jpy',
    action='bid',
    price=500000,
    amount=0.8,
    leverage=5
)
```

## メソッド一覧

### get_positions

レバレッジ取引のユーザー自身の取引履歴を取得します。

### position_history

レバレッジ取引のユーザー自身の取引履歴の明細を取得します。

### active_positions

レバレッジ取引の現在有効な注文一覧を取得します（未約定注文一覧）。

### create_position

レバレッジ取引の注文を行います。

### change_position

レバレッジ取引の注文の変更を行います。

### cancel_position

レバレッジ取引の注文の取消しを行います。

