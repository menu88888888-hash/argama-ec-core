# Gemini API / Computer Use / 楽天RMS 閲覧確認ログ

確認日: 2026-12-01 JST
目的: ARGAMA EC CORE の既存Gemini連携と、楽天RMS閲覧経路の確認。
制約: RMS側の保存・公開・削除・設定変更は禁止。認証情報/APIキーは記録しない。

## 1. Gemini API 既存連携
- EC CORE GitHubリポジトリの現行コミット履歴を確認したが、Gemini APIクライアント実装・google-genai導入・APIキー設定コードは確認できなかった。
- 別のChatGPTライブラリ資料には、Gmail営業メールをGemini APIで分類する argama_ai_v1.gs の試作が存在する。ただしEC COREリポジトリへの統合済みとは確認できない。
- このChatGPT実行環境では GEMINI_API_KEY / GOOGLE_API_KEY は参照できなかった。
- そのため、既存キーを用いた実API疎通は未実施。APIキー値は出力していない。

## 2. Gemini Computer Use
- Google公式資料でGemini Computer Use自体は利用可能。
- 現行公式ドキュメントではGemini 3.8 Flashが推奨モデル。
- クライアント側で画面キャプチャ、アクション実行、Playwright等の実行環境、エージェントループを実装する必要がある。
- 公式料金表ではComputer Useは無料枠では利用不可で、有料枠の通常トークン料金対象。
- ユーザー指示「追加課金の可能性がある場合は実行前に報告」に従い、Computer Useの実API呼び出しは未実施。

## 3. 楽天RMSアクセス確認
- 接続ブラウザのタブ一覧から、以下のログイン済みRMSタブの存在を確認:
  - RMSメインメニュー
  - RPP管理
  - R-Storefront 店舗トップページ設定
- R-Storefrontタブの本文読み取りを試したが、Browser connector側で UNAVAILABLE / Sheep MCP session closed: RPC INTERNAL が発生し、ページ内容取得は失敗。
- RMS側の権限エラーとは断定できず、今回観測した直接原因はブラウザ連携セッションの切断。

## 4. 店舗トップページ設定 / R-Cabinet
- 店舗トップページ設定(R-Storefront)のタブ存在は確認できた。
- R-Cabinetの開いているタブは確認できなかった。
- 現在利用できるChatGPT Browser connectorはこのチャットではタブの一覧/読取のみで、新規遷移操作は行えないため、R-Cabinetへの新規遷移試験は未実施。
- Gemini Computer UseによるRMS/R-Cabinet操作試験は、課金可能性があるため未実施。

## 5. 結論
- Gemini API: 既存キーの存在は過去のユーザー設定として知られているが、この実行環境からは参照不能。疎通未確認。
- Gemini Computer Use: 機能自体は利用可能だが無料枠対象外。承認前の有料呼び出しは実施しない。
- 楽天RMS: ログイン済みタブの存在は確認。本文取得はブラウザ連携エラーで失敗。
- 店舗トップページ: R-Storefrontのログイン済みタブを確認。
- R-Cabinet: 未確認。

## 6. 次の最小手順
1. EC COREを実行しているWindows/Codex環境で GEMINI_API_KEY の存在だけを確認（値は表示しない）。
2. 無料枠で利用可能な通常Geminiモデルへ1回だけ短い疎通リクエストを送り、HTTP/SDK結果をログ化。
3. Gemini Computer Useを使う場合は、課金許可を得た後に1回だけRMSの閲覧専用テストを実施。
4. allowlistを mainmenu.rms.rakuten.co.jp, store.rms.rakuten.co.jp, R-Cabinet公式ドメインに限定し、クリック/入力アクションは閲覧に必要なものだけ許可。
5. 保存・公開・削除・設定変更系の操作はブロックしたままにする。
