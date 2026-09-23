# せどりツール クロスセル運用メモ

EC新着監視（既存サービス）の利用者に **メルカリ/ヤフフリ用 sedori ツール**
を追加販売するためのリポ内仕掛けと、有効化の手順をまとめます。

## 全体像

```
[既存EC契約者]                    [新規 sedori 契約者]
       │                                  │
       │ streamlit_new_item.py            │
       │ プラン契約・解約 メニューで       │
       │ 「🛒 せどりツールも追加できます」│
       │ バナー → Stripe Checkout          │
       │                                  │
       └─────────────┬────────────────────┘
                     ▼
         [Stripe Subscription]
                     │
                     │ invoice.payment_succeeded
                     ▼
         [sedori GAS doPost]   ← 次フェーズで実装
                     │
                     ▼
    [sedori スプシ licenses シート]
         に行追加（PRO-2026-XXXX）
                     ▼
         [顧客にメールでライセンスキー送付]
                     ▼
         顧客がツールを起動して使用開始
```

## ファイル変更点

| ファイル | 追加した内容 |
|---------|-------------|
| `streamlit_new_item.py` | `ENABLE_SEDORI` フラグ + `SEDORI_PLANS` 定義 + 契約中ユーザー向けクロスセルバナー（3プランの Checkout ボタン）+ 通知設定ページ下部の広告バナー（紫グラデーション）+ せどりツール単独解約ボタン（下記参照） |
| `streamlit_admin.py` | `ENABLE_SEDORI` フラグ + サイドバーメニュー「せどりツール利用状況」+ `show_sedori_dashboard()` 関数 |

## せどりツール単独解約（本体プランとは別解約）

本体プラン（EC新着通知）と sedori 追加プランは別の Stripe サブスクリプションなので、
本体だけ／sedori だけ、それぞれ独立して解約できるようにしている。

- UI: 「プラン契約・解約」→「🎫 せどりツール ライセンス & ダウンロード」欄の
  「せどりツールプランのみ解約する」ボタン（`streamlit_new_item.py` 内、
  `sedori_plan_id in SEDORI_PLAN_IDS` ブロック内、ライセンス表示の直後）
- 解約対象は `sedori_subscription_id`（本体の `subscription_id` とは別カラム）。
  `cancel_stripe_subscription_at_period_end()` を本体解約ボタンと同じ関数で呼び、
  成功したら `sedori_subscription_id` / `sedori_plan_id` を空にする。
- ガード: 旧データ等で sedori が本体と同一サブスクの場合（`sedori_subscription_id` が
  本体と同じ、または別カラムが空）はボタンを出さず、「プランを解約する」への案内のみ表示する
  （誤って本体まで解約してしまうのを防ぐため）。
- ライセンス照会（`lookup_sedori_license`）が失敗していても解約ボタンは表示される
  （発行遅延などでライセンスが見つからない状態でも解約自体はできる必要があるため）。

## 通知設定ページの広告バナー

`通知設定` ページの保存ボタン下に **紫グラデーションの広告バナー** を常時表示する（ENABLE_SEDORI に依存しない）。

- 表示内容：フルプラン 5機能一覧（メルカリ/ヤフフリ新着・自動値下げ・コピー出品）
- 価格：通常 ¥20,000 → **今だけ ¥6,000/月**（モニター限定）
- リンク：`https://discord-notify-tool.streamlit.app` へ遷移（別タブ）
- 対象：ログイン済みユーザー全員（有料無料問わず）

## feature flag の挙動

```python
# 両ファイル冒頭の定数セクションに同じ実装
try:
    ENABLE_SEDORI = bool(st.secrets.get("sedori", {}).get("enabled", False))
except Exception:
    ENABLE_SEDORI = os.environ.get("ENABLE_SEDORI", "false").lower() == "true"
```

| 環境 | 設定方法 | 結果 |
|------|---------|------|
| ローカル検証 | `ENABLE_SEDORI=true streamlit run streamlit_new_item.py` | 即表示 |
| Streamlit Cloud（本番）| Secrets に `[sedori] enabled = true` を追加 → アプリを再起動 | デプロイOK時に切替 |
| 何もしない（デフォルト）| - | sedori 機能は完全に非表示。既存運用に影響なし |

> **main にコミットしても本番には出ない設計**。デプロイは Streamlit Cloud の Secrets で制御。

## デプロイのタイミングで本番化する手順

1. Stripe で 4商品作成（→ [sedori-tool-package のガイド](../../sedori-tool-package/doc/ライセンス発行運用ガイド.md)）
2. 発行された **price_id** を取得：`price_xxxx_pricedown`, `price_xxxx_arrival`, `price_xxxx_full`, `price_xxxx_all`
3. Streamlit Cloud の **Secrets** を編集（Settings → Secrets）：

```toml
[sedori]
enabled = true
price_id_pricedown  = "price_xxxx_pricedown"
price_id_arrival    = "price_xxxx_arrival"
price_id_sedori_full = "price_xxxx_sedori_full"
price_id_all_full   = "price_xxxx_all_full"
```

4. 「Save」 → 「Reboot app」 → クロスセルバナーが既存ユーザーに表示開始

## ロールバック

問題が出たら Secrets で `enabled = false` に戻す → Reboot。
即座にバナー非表示、既存運用に戻る。

## 検証

ローカルで `ENABLE_SEDORI=true` を付けて起動 → 既存EC契約中アカウントでログイン →
「プラン契約・解約」 メニューを開く → クロスセルバナーが見えれば OK。

管理者アカウントでログイン → サイドバー「せどりツール利用状況」が見えれば OK。

## 次の実装フェーズ

- [ ] GAS の `gas/Code.gs` に `doPost()` を追加して Stripe Webhook を受け、
      自動で sedori スプシ `licenses` シートに行追加 + メール送信
- [ ] 顧客向けメール本文テンプレを作成（ライセンスキー + 設定手順URL）
- [ ] index.html のランディングに sedori 紹介セクション
- [ ] sedori 利用状況ダッシュボードに「契約後 30日 retention」「解約率」を追加
