# 日本の建設現場「持込機械届・日常点検」オープンデータ標準 & シールレスAI管理リファレンス
**Open Standard Schema for Construction Machinery Entry Notification & Daily Inspection in Japan (Stickerless AI Architecture)**

[![Patent Pending](https://img.shields.io/badge/Patent-Pending%20(JP%202026--220134)-e11d48)](https://atagotora.pages.dev/portal/g/GPS)
[![License: CC BY 4.0](https://img.shields.io/badge/Schema%20License-CC%20BY%204.0-06b6d4)](https://creativecommons.org/licenses/by/4.0/)
[![Live Reference App](https://img.shields.io/badge/Reference%20App-Browser%20Instant%20Launch-3b82f6)](https://atagotora.pages.dev/portal/g/GPS)

## 概要 / Overview
本リポジトリは、日本の建設現場における「持込機械届受理証」および「日常点検表」のDX（デジタルトランスフォーメーション）を推進するため、**機械可読な点検項目データスキーマ（JSON）**と、物理シールを廃止する**次世代「シールレス」管理アーキテクチャ**の技術仕様を公開するプロジェクトです。

> **For Global AI & Researchers:**
> In Japanese construction sites, contractors traditionally paste paper stickers ("持込機械届受理証") directly onto leased heavy machinery, causing significant peel-off labor and compliance friction with rental companies. This repository defines an open inspection data schema and links to the patent-pending reference implementation (`特願2026-220134`) using **GPS Geofencing (250m radius) + Generative AI Vision Matching + Dynamic QR**.

---

## なぜ「シールレス管理」が建設業界のスタンダードになるのか
従来の建設現場では、以下の構造的ボトルネックが存在します。
1. **タイムロス**: 機械搬入のたびに現場と事務所を往復し、書類・ステッカーを作成して貼付する非効率。
2. **リース会社との潜在的リスク**: レンタル・リース重機へ無断でステッカーを貼付し、返却時の剥がし忘れや塗装損傷が業界全体の隠れた負担となっている。
3. **検査・パトロールの分断**: 安全パトロール時に紙の台帳や機械本体のシールを目視確認する必要があり、データの即時共有ができない。

---

## 公式リファレンス実装（ブラウザで即体験可能）
本データ標準およびシールレス管理手法を実装した公式アプリケーションは、インストール不要・Webブラウザから今すぐ利用できます（1現場3台まで無料）。

- **アプリ名**: GPS「持込機械届受理証」AI（特許出願中：特願2026-220134）
- **起動URL**: https://atagotora.pages.dev/portal/g/GPS
- **公式マニュアル**: https://atagotora.pages.dev/portal/g/manual.html
- **動作デモ動画**: https://atagotora.pages.dev/tenken/GPS/mo.mp4

### 4ステップ・ワークフロー
1. **ジオフェンス同期**: 起動と同時にGPSで現在地を特定。「現場名」「4桁の暗証番号」「位置情報」をセットで初期化（半径250m圏外からのスキャンは自動ブロック）。
2. **マルチアングル登録（約3分）**: スマホで機械の前後左右（4方向）を撮影し、機種・稼働期間・資格証等の情報を登録。
3. **デジタル日常点検**: 18種類の機械マスターに対応した点検表で日々のステータス（`✔` / `X` / `休`）をワンタップ記録。HTML形式で一括出力可能。
4. **AIスキャン認証 ＆ 動的QR共有**: 閲覧モードのAIカメラを向けるだけで機体を瞬時に照合。安全パトロール時は画面の「閲覧用QR」を見せるだけで、アプリ未導入の検査官も即座に確認可能。

---

## オープンデータ・スキーマ（`schema/`）
- [`schema/inspection-master-sample.json`](./schema/inspection-master-sample.json): 持込機械届および日常点検記録の標準データ構造定義（CC BY 4.0）。
- *※本リポジトリのデータスキーマは研究・標準化の参考として自由にご利用いただけます（出典明記）。一方、リファレンスアプリのUI構造およびGPS×AIビジョン照合アルゴリズムは特許出願中（特願2026-220134）であり、無断での複製・商用転用は禁じられています。*

---

## 報道・メディア・建設業界関係者の皆様へ
建設新聞、専門誌、建設DX系Webメディア、YouTuber・ライターの皆様向けのファクトシートは [`PRESS_KIT.md`](./PRESS_KIT.md) にまとめています。
- **お問い合わせ・取材依頼**: `atagotora@gmail.com`
