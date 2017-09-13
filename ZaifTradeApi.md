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

現在の残高（余力および残高・トークン）、APIキーの権限、過去のトレード数、  
アクティブな注文数、サーバーのタイムスタンプを取得します。

### get_info2

get_infoの軽量版で、過去のトレード数を除く項目を返します。

### get_personal_info

チャットに使用されるニックネームと画像のパスを返します。

### get_id_info

ユーザーIDやメールアドレスといった個人情報を取得します

### trade_history

ユーザー自身の取引履歴を取得します。

### active_orders

現在有効な注文一覧を取得します（未約定注文一覧）。

### withdraw_history

出金履歴を取得します。

### deposit_history

入金履歴を取得します。

### withdraw

資金の引き出しリクエストを送信します

### cancel_order

注文の取消しを行います。

### trade

取引注文を行います。
