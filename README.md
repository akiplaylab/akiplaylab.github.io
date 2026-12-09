# AkiPlayLab

AkiPlayLab の公式サイトと共通ドキュメントを管理するリポジトリです。

- [公式サイト](https://akiplaylab.github.io/)
- [制作方針](https://akiplaylab.github.io/principles/)（[原本](principles/index.html)）
- [プライバシーポリシー](https://akiplaylab.github.io/privacy/)（[原本](privacy/index.html)）

## 構成

静的 HTML・共通 CSS・共通 SVG のみで構成し、GitHub Pages の標準機能で公開します。各文書の HTML を原本とし、公開用の別文書を管理しません。独自のビルド処理、JavaScript、外部ライブラリ、アクセス解析タグは使用しません。

## 更新

- 対象の HTML を UTF-8 で編集し、PR で内容を確認します。
- プライバシーポリシーの内容を変更する場合は、表示用・機械可読用の両方の最終更新日を更新します。アプリ固有の取り扱いは同じページに追記します。
- 変更に関係するページのスマートフォン幅・PC 幅での表示、リンク、文字化けを確認します。

## 公開

GitHub の Settings → Pages → Build and deployment で Deploy from a branch を選択し、main の / (root) を保存します。`.nojekyll` により HTML と CSS をそのまま配信します。マージ後、Pages デプロイと公開 URL を確認します。

旧 privacy プロジェクトサイトからの切り替えと既存 URL の確認は [Issue #2](https://github.com/akiplaylab/akiplaylab.github.io/issues/2) で管理します。

## 計測の記述を確認するとき

対象アプリの実装と GA4 管理画面の設定を照合します。拡張計測、広告関連機能、データ保持、データ共有などは設定に依存します。[Google Analytics 利用規約](https://marketingplatform.google.com/about/analytics/terms/jp/) の開示・同意要件を参照し、提供先の地域やサービスに応じて適用される同意や外部送信の通知・公表等の要件を別途確認します。
