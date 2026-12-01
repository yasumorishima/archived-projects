# Archived Projects

このリポジトリは、過去のプロジェクトの記録と保管を目的としています。

## 📦 保管中のリポジトリ

### [note Auto-Posting — Playwright](https://github.com/yasumorishima/quarto-blog/tree/main/note)
- **言語:** JavaScript (Node.js)
- **説明:** Markdown ファイルを note.com に自動投稿するPlaywrightスクリプト。テキスト・画像・Markdown表（→PNG変換）に対応。表のPNG変換はGitHub Actionsで自動実行。
- **技術スタック:** Playwright, Node.js, GitHub Actions
- **保管場所:** [quarto-blog/note/](https://github.com/yasumorishima/quarto-blog/tree/main/note)
- **使い方:** `node note-post.js <記事>.md` → Chromeが開いて自動入力 → 手動で公開
- **保管理由:** note投稿ワークフローとして完成。スクリプト・README・ハマりポイントをquarto-blogリポに記録済み。


### [gas-calendar-tool](https://github.com/yasumorishima/gas-calendar-tool)
- **言語:** Google Apps Script, JavaScript
- **説明:** Batch calendar event registration tool with senior-friendly mobile UI.（シニア向けモバイルUIでGoogleカレンダーへのイベント一括登録を実現するGASツール）
- **技術スタック:** Google Apps Script, JavaScript, Google Calendar API
- **保管理由:** 個人・家族向けツールとして完成・運用済み。現在は優先度が下がったため保管。

### [dune-analytics](https://github.com/yasumorishima/dune-analytics)
- **言語:** SQL (DuneSQL/Trino), Python
- **説明:** On-chain data analysis for JPYC stablecoin on Ethereum, Polygon, and Avalanche. Tracks issuance/redemption/circulation with weekly GitHub Actions automation.（JPYCステーブルコインの発行・償還・流通量を3チェーンで追跡するオンチェーンデータ分析）
- **技術スタック:** SQL (DuneSQL/Trino), Dune Analytics, Python (dune-client), GitHub Actions
- **記事:** [Zenn](https://zenn.dev/shogaku/articles/dune-jpyc-v2-api-automation)
- **保管理由:** JPYC分析ダッシュボードとして完成・公開済み。現在は優先度が下がったため保管。

### [selenium-automation-guide](https://github.com/yasumorishima/selenium-automation-guide)
- **言語:** Python
- **説明:** Practical troubleshooting guide for Selenium browser automation, born from real-world problem solving.（実務から生まれたSeleniumブラウザ自動化のトラブルシューティングガイド）
- **技術スタック:** Python, Selenium, webdriver-manager
- **保管理由:** 業務自動化プロジェクトとして実装・運用済み。現在は優先度が下がったため保管。

### [business-automation-workflow](https://github.com/yasumorishima/business-automation-workflow)
- **言語:** Python, Google Apps Script, VBA
- **説明:** End-to-end automation: Gmail PDF extraction → Excel conversion (VBA + Power Query) → Google Sheets aggregation → Python data integration.（メール添付PDF処理からデータ統合までのエンドツーエンド自動化）
- **技術スタック:** Google Apps Script, VBA, Power Query, Python, pandas
- **保管理由:** 実務で運用済みのワークフロー自動化プロジェクト。現在は優先度が下がったため保管。

### [open-chat-bots](https://github.com/yasumorishima/open-chat-bots)
- **言語:** TypeScript
- **説明:** SDKs for building Bots for OpenChat with examples
- **ライセンス:** GNU Affero General Public License v3.0
- **最終更新:** 2025-03-23
- **保管理由:** OpenChat Botathon イベントでの学習・実験プロジェクト。イベント終了後に保管。

#### 📌 プロジェクト背景
- **イベント:** OpenChat Botathon（2024年3月開催）
- **主催:** OpenChat Dev Team on ICP (Internet Computer Protocol)
- **テーマ:** AI + Blockchain の融合技術
- **元リポジトリ:** [open-chat-labs/open-chat-bots](https://github.com/open-chat-labs/open-chat-bots)
- **参加目的:** ICP 上で動作する OpenChat Bot の開発手法を学習

このプロジェクトは、分散型 SNS プラットフォーム OpenChat におけるボット開発の実践経験を提供しました。
AI と Blockchain 技術を組み合わせた先進的な取り組みへの参加実績として価値があります。

### [raspi-remote-control](https://github.com/yasumorishima/raspi-remote-control)
- **カテゴリ:** 環境構築ガイド / 備忘録
- **説明:** Android → Raspberry Pi → Windows PC のリモートCLI操作環境構築ガイド
- **技術スタック:** Raspberry Pi 5, Tailscale VPN, SSH, OpenSSH Server, Mosh
- **作成時期:** 2025年
- **保管理由:** 外出先からスマートフォンでWindows PCのPowerShell/cmdを操作する環境を構築した際の実践的な備忘録。トラブルシューティングや費用対効果の分析も含む。

#### 📌 ガイド概要
- **目的:** AndroidデバイスからRaspberry Piを中継点として、Windows PCのCLIをセキュアにリモート操作
- **主な内容:**
  - Raspberry Pi 5 の初期設定
  - Windows PC への OpenSSH Server インストール
  - Tailscale VPN によるセキュアな接続
  - 実際に遭遇したトラブルと解決策
  - 省電力設定とセキュリティ強化
  - 費用対効果の分析（初期費用約2万円、月額700-1200円）

### [retro-rpg-game](https://github.com/yasumorishima/retro-rpg-game)
- **言語:** JavaScript, HTML
- **説明:** Udemyコース「JavaScriptとHTMLで、レトロ風RPGを作る講座」で作成したゲーム。タイトル画面、マップ移動、戦闘などの機能を持つレトロ風RPG
- **最終更新:** 2023-03-27
- **保管理由:** Udemy 教材での学習完了。コース内容を実践し、基本的な RPG の仕組みを習得したため保管。

### [gas-schedule-creator](https://github.com/yasumorishima/gas-schedule-creator) 🔒 *(private, original version of the schedule tool)*
- **言語:** Google Apps Script, HTML
- **説明:** スケジュール一括作成のGASツール（初期版）
- **保管理由:** 公開版の [gas-calendar-tool](https://github.com/yasumorishima/gas-calendar-tool) に引き継ぎ済み（自動デプロイ付き）。最終更新 2026-07-02。

### [document-extraction-lab-archive](https://github.com/yasumorishima/document-extraction-lab-archive) 🔒 *(private, earlier copy of the lab)*
- **言語:** Python
- **説明:** PDF・スキャン・画像からのデータ抽出の実験とノウハウ（旧版）
- **保管理由:** 内容は公開版の [document-extraction-lab](https://github.com/yasumorishima/document-extraction-lab) に含まれている。

### [raspi-server](https://github.com/yasumorishima/raspi-server) 🔒 *(private, old Raspberry Pi server scripts)*
- **言語:** Python
- **説明:** Raspberry Pi 上のサーバー用スクリプト（streamlit-keepalive など）
- **保管理由:** keepalive は [wbc-scouting](https://github.com/yasumorishima/wbc-scouting) の GitHub Actions に移行、構成の記録は [rpi5-infra](https://github.com/yasumorishima/rpi5-infra) 🔒 に集約。最終更新 2026-02。

### [pypi-packages](https://github.com/yasumorishima/pypi-packages)
- **説明:** PyPI パッケージの一覧・管理用リポジトリ
- **保管理由:** 同じ6件の一覧はプロフィールの [PyPI Packages](https://github.com/yasumorishima#-pypi-packages) 節にあり、こちらの版情報は 2026-02 時点のまま。

### [zundamon-video](https://github.com/yasumorishima/zundamon-video) 🔒 *(private, video template)*
- **言語:** TypeScript
- **説明:** Remotion + VOICEVOX の動画テンプレート
- **保管理由:** 2026-02-08 からアーカイブとして保管中。
