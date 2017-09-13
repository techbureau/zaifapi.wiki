## ZaifPublicApi クラス

現物の公開情報にアクセスします。

## 使い方　

```python
from zaifapi import ZaifPublicApi 

zaif = ZaifPublicApi()


zaif.last_price('btc_jpy') # 終値
zaif.ticker('xem_jpy') # ティッカー

             .
             .
             .
```

## メソッド一覧

### last_price

現在の終値を取得します。

### ticker

ティッカーを取得します。

### trades

全ての取引履歴を取得します。

### depth

板情報を取得します。

### currency_pairs

通貨ペア情報を取得します。

### currencies

通貨情報を取得します。

