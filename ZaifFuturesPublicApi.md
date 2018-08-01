## ZaifFuturesPublicApiクラス

先物の公開情報を取得します。

## 使い方

```python
from zaifapi import ZaifFuturesPublicApi

zaif = ZaifFuturesPublicApi()
zaif.last_price(group_id=1, currency_pair='btc_jpy')

zaif.trades(group_id=3, currency_pair='btc_jpy')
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

### groups

先物取引の情報を取得します。

### swap_history

確定したスワップポイントの履歴を取得します。
