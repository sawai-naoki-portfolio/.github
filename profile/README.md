## 澤井直輝 ポートフォリオ

[![vector Core](https://github.com/sawai-naoki-portfolio/vector/actions/workflows/core.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/vector/actions/workflows/core.yml)
[![LiveDesign test](https://github.com/sawai-naoki-portfolio/LiveDesign/actions/workflows/test.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/LiveDesign/actions/workflows/test.yml)
[![SWING-LLM CI](https://github.com/sawai-naoki-portfolio/SWING-LLM/actions/workflows/ci.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/SWING-LLM/actions/workflows/ci.yml)
[![bokitan-app test](https://github.com/sawai-naoki-portfolio/bokitan-app/actions/workflows/test.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/bokitan-app/actions/workflows/test.yml)
[![AssetsChecker test](https://github.com/sawai-naoki-portfolio/AssetsChecker/actions/workflows/test.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/AssetsChecker/actions/workflows/test.yml)
[![Tech-Tan test](https://github.com/sawai-naoki-portfolio/Tech-Tan/actions/workflows/test.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/Tech-Tan/actions/workflows/test.yml)
[![PromptVault test](https://github.com/sawai-naoki-portfolio/PromptVault/actions/workflows/test.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/PromptVault/actions/workflows/test.yml)
[![SportsStadium core](https://github.com/sawai-naoki-portfolio/SportsStadium/actions/workflows/core.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/SportsStadium/actions/workflows/core.yml)
[![aPieceOfCake core](https://github.com/sawai-naoki-portfolio/aPieceOfCake/actions/workflows/core.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/aPieceOfCake/actions/workflows/core.yml)
[![fanT CI](https://github.com/sawai-naoki-portfolio/fanT/actions/workflows/ci.yml/badge.svg)](https://github.com/sawai-naoki-portfolio/fanT/actions/workflows/ci.yml)

個人で企画し、生成 AI（Claude Code）を使って開発した 11 作品です。
スマートフォンアプリ（Flutter・React Native）・Web サービス（Node.js）・ゲーム（Unity・Unreal Engine）・AI（Python / PyTorch）と分野は違いますが、どの作品も
**「ロジックを UI から切り離してテストする」「やらないことを決めて理由を残す」「設計を図と文書で説明できるようにする」**
ことを大切にしています。

まず見ていただきたいのは、配当を全列挙などの計算で検証したゲーム [VECTOR CASINO RESORT](https://github.com/sawai-naoki-portfolio/vector)、ノードをつないでゲームを作れる Web サービス [LiveDesign](https://github.com/sawai-naoki-portfolio/LiveDesign)、Google Play で公開済みのアプリ [簿記単](https://github.com/sawai-naoki-portfolio/bokitan-app) の 3 作品です。

**このページの見方**

1. 下の作品一覧で、作品ごとの概要・技術・規模・開発時期をつかむ
2. 気になった作品の「設計ドキュメント」（`Doc/README.md`）で、伝えたいことと技術的な課題・解決を読む（3 分ほど）
3. さらに詳しく見るときは、各作品の `Doc/design.md`（設計書・UML 図）と `Doc/test-report.md`（テスト仕様・結果）へ

### 作品一覧

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/vector"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/vector/main/Doc/screenshots/showdown.jpg" alt="VECTOR CASINO RESORT"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/vector">VECTOR CASINO RESORT</a></h3>
10 のオリジナルカジノゲームとカジノ RPG。配当を全列挙・動的計画法（厳密に解けないものはシミュレーション）で検証し、最善に近い打ち方でもハウスがわずかに有利になるよう数学で設計。<br>
<b>Unity 6 / C#</b> ・ C# 約 28,000 行 ・ テスト 152 件 ・ CI<br>
2025 年 4 月に原型、2026 年 10 月に作り直し ・ 未公開（Google Play 公開準備中）<br>
<a href="https://github.com/sawai-naoki-portfolio/vector/blob/main/Doc/README.md">設計ドキュメント</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/LiveDesign"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/LiveDesign/main/Doc/screenshots/creator-blueprint.png" alt="LiveDesign"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/LiveDesign">LiveDesign</a></h3>
配信画面をデザインし、TikTok LIVE のギフトやコメントで動かす Web サービス。ノードをつなぐだけでゲームを作れる実行環境を一から実装。<br>
<b>Node.js / JavaScript</b> ・ 約 19,600 行 ・ テスト 687 件 ・ CI<br>
2026 年 8 月〜10 月 ・ 未公開（手元や Docker で起動可）<br>
<a href="https://github.com/sawai-naoki-portfolio/LiveDesign/blob/main/Doc/README.md">設計ドキュメント</a> ・ <a href="https://github.com/sawai-naoki-portfolio/LiveDesign/blob/main/Doc/api.md">API 仕様書</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/AssetsChecker"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/AssetsChecker/main/Doc/screenshots/01-allocation.png" alt="Privacy Asset Checker" width="60%"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/AssetsChecker">Privacy Asset Checker</a></h3>
サーバーを持たない資産管理アプリ。AES-256 暗号化 DB、暗号化バックアップ、LAN／分割 QR による端末間の引き継ぎ。<br>
<b>Flutter / Dart</b> ・ 約 9,200 行 ・ テスト 81 件 ・ CI<br>
2026 年 7 月 ・ 未公開（Google Play 公開準備中）<br>
<a href="https://github.com/sawai-naoki-portfolio/AssetsChecker/blob/main/Doc/README.md">設計ドキュメント</a>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/Tech-Tan"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/Tech-Tan/main/Doc/screenshots/03_quiz.png" alt="テク単" width="60%"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/Tech-Tan">テク単</a></h3>
情報処理技術者試験（IP / FE / AP）の単語帳と過去問演習。用語 2,176 語・過去問 9,820 問。表記ゆれに強い検索と大量データの遅延読み込み。<br>
<b>Flutter / Dart</b> ・ 約 10,100 行 ・ テスト 93 件 ・ CI<br>
2026 年 7 月 ・ 未公開<br>
<a href="https://github.com/sawai-naoki-portfolio/Tech-Tan/blob/main/Doc/README.md">設計ドキュメント</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/PromptVault"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/PromptVault/main/Doc/screenshots/04_variable_form.png" alt="PromptVault" width="60%"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/PromptVault">PromptVault</a></h3>
LLM のプロンプトを 1 タップでコピーする管理アプリ。独自の <code>{{変数}}</code> 記法とパーサ、広告でコア体験を壊さない設計。<br>
<b>Flutter / Dart</b> ・ 約 4,300 行 ・ テスト 143 件 ・ CI<br>
2026 年 7 月 ・ 未公開<br>
<a href="https://github.com/sawai-naoki-portfolio/PromptVault/blob/main/Doc/README.md">設計ドキュメント</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/SportsStadium"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/SportsStadium/main/Doc/screenshots/10-basketball.jpg" alt="スポーツスタジアム"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/SportsStadium">スポーツスタジアム</a></h3>
バスケ・テニス・ビーチバレーの 3D スポーツゲーム。自前のボール物理と先読み AI、メッシュ・テクスチャ・音をすべて実行時に生成。<br>
<b>Unity 6 / C#</b> ・ 約 11,000 行 ・ テスト 58 件 ・ CI（Unity 非依存部分）<br>
2026 年 10 月 ・ 未公開<br>
<a href="https://github.com/sawai-naoki-portfolio/SportsStadium/blob/main/Doc/README.md">設計ドキュメント</a>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/SWING-LLM"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/SWING-LLM/main/Doc/screenshots/03-tool-calc.png" alt="SWING-LLM"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/SWING-LLM">SWING-LLM</a></h3>
LLM・音声合成・画像生成の 3 つの AI を、既製のモデルを使わずゼロから自作。MLA＋MoE の LLM、止まっても壊れない学習パイプラインと評価ゲート、同意が必須の声のクローンと電子透かし。<br>
<b>Python / PyTorch / FastAPI</b> ・ 約 29,600 行 ・ テスト 762 件 ・ CI<br>
2026 年 6 月〜10 月 ・ 未公開（学習済みの重みは含まない）<br>
<a href="https://github.com/sawai-naoki-portfolio/SWING-LLM/blob/main/Doc/README.md">設計ドキュメント</a> ・ <a href="https://github.com/sawai-naoki-portfolio/SWING-LLM/blob/main/Doc/api.md">API 仕様書</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/bokitan-app"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/bokitan-app/main/Doc/screenshots/01_search.png" alt="簿記単" width="60%"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/bokitan-app">簿記単</a></h3>
簿記用語 1,373 語と仕訳問題 270 問の単語帳アプリ。同梱データを貸借一致などで検証するテスト、消去法で解けない勘定科目の選択肢、起動直後の操作で保存データを失わない読み込み待ち。<br>
<b>Flutter / Dart</b> ・ 約 8,300 行 ・ テスト 34 件 ・ CI<br>
2025 年 5〜7 月に初期開発、2026 年 7 月・10 月に改修 ・ <b>Google Play で公開済み</b><br>
<a href="https://play.google.com/store/apps/details?id=com.bokitan.bookkeeping_vocabulary_notebook">Google Play</a> ・ <a href="https://github.com/sawai-naoki-portfolio/bokitan-app/blob/main/Doc/README.md">設計ドキュメント</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/aPieceOfCake"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/aPieceOfCake/main/Docs/Screenshots/05_stage1_cut.png" alt="ピース・オブ・ケーキ"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/aPieceOfCake">ピース・オブ・ケーキ</a></h3>
小人のパティシエ見習いが巨大なケーキの上を進む横スクロールのパズルアクション。ケーキを切って足場にし、食べて能力を得る。ルールは Unity 非依存の決定的なコードで、HTML 試作品とフレーム単位で一致することをテストで確認。<br>
<b>Unity 6 / C#</b> ・ C# 約 6,600 行 ・ テスト 53 件 ・ CI（Unity なしで実行）<br>
2026 年 10 月 31 日〜11 月 1 日 ・ 未公開<br>
<a href="https://github.com/sawai-naoki-portfolio/aPieceOfCake/blob/main/Docs/README.md">設計ドキュメント</a>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/sawai-naoki-portfolio/fanT"><img src="https://raw.githubusercontent.com/sawai-naoki-portfolio/fanT/main/docs/screenshots/ios/04-camera-film-sheet.png" alt="fanT" width="40%"></a>
<h3><a href="https://github.com/sawai-naoki-portfolio/fanT">fanT</a></h3>
平成デジカメの質感で盛れる加工カメラアプリ（コードネーム）。Expo / React Native アプリ、Cloud Functions、アプリと同じシェーダーでフィルムを作るフィルムスタジオを、TypeScript のモノレポで開発。<br>
<b>TypeScript / Expo / React Native</b> ・ TypeScript 約 33,800 行 ・ テストファイル 82 本 ・ CI 5 本<br>
2026 年 10 月 24〜31 日 ・ 未公開・開発中（実機での動作確認はまだ）<br>
<a href="https://github.com/sawai-naoki-portfolio/fanT/blob/main/docs/README.md">設計資料</a>
</td>
<td width="33%" valign="top">
<h3><a href="https://github.com/sawai-naoki-portfolio/RealTennis">RealTennis</a></h3>
物理ベースのリアルなテニスゲーム。ボール物理とスコアなどのシミュレーションを分けたモジュール構成で、設計書を先に更新してから実装。<br>
<b>Unreal Engine 5.8.4 / C++</b> ・ C++ 167 ファイル・約 16,000 行 ・ 自動テスト（CQTest の <code>TEST_METHOD</code>）307 件<br>
2026 年 11 月 4〜22 日 ・ 未公開・開発中（画像・Content は含まない）<br>
<a href="https://github.com/sawai-naoki-portfolio/RealTennis/blob/main/Docs/README.md">設計ドキュメント</a>
</td>
<td width="33%" valign="top"></td>
</tr>
</table>

公開状況は作品ごとに違います。**簿記単は [Google Play で公開済み](https://play.google.com/store/apps/details?id=com.bokitan.bookkeeping_vocabulary_notebook)** です。それ以外の 10 作品は、ストアや Web ではまだ公開していません（VECTOR と Privacy Asset Checker は Google Play 公開準備中、fanT と RealTennis は開発中）。各リポジトリの README に、手元で動かす手順があります。

### 開発の進め方（生成 AI の活用）

11 作品とも、生成 AI のコーディングアシスタント **Claude Code** を使って開発しました。

| | 内容 |
|---|---|
| 自分で行ったこと | 企画（何を・誰のために作るか）、仕様決め、設計の判断（何を作らないかを含む）、AI が書いたコードのレビュー、テストでの検証 |
| AI を活用したこと | 実装と、README・設計資料（`Doc/`）などのドキュメント作成 |
| 動作を確かめる仕組み | ロジックを UI から切り離した単体テスト、GitHub Actions の CI（VECTOR・LiveDesign・Privacy Asset Checker・テク単・PromptVault・SWING-LLM・簿記単・ピース・オブ・ケーキ・fanT。スポーツスタジアムは Unity 非依存の部分のみ、RealTennis は文書・設定・Python の検査のみ）、配当の全列挙とシミュレーションによる裏付け（VECTOR）、依存の向きを強制する構造テスト（LiveDesign）、学習パイプラインに組み込んだ評価ゲート（SWING-LLM） |

| 作品 | 開発時期（コミットの記録） |
|---|---|
| VECTOR CASINO RESORT | 2025 年 4 月に Unity・C# に初めて挑戦して原型を制作（14 日間）、2026 年 10 月 21〜22 日に設計から作り直し |
| LiveDesign | 2026 年 8 月 11 日〜10 月 18 日 |
| Privacy Asset Checker | 2026 年 7 月 28〜30 日 |
| テク単 | 2026 年 7 月 28〜29 日 |
| PromptVault | 2026 年 7 月 28 日 |
| スポーツスタジアム | 2026 年 10 月 20〜21 日 |
| SWING-LLM | 2026 年 6 月 23 日〜7 月 17 日、10 月 25 日 |
| 簿記単 | 2025 年 5〜7 月（初期開発）、2026 年 7 月・10 月（改修・リリース準備・ドキュメント整備） |
| ピース・オブ・ケーキ | 2026 年 10 月 31 日〜11 月 1 日 |
| fanT | 2026 年 10 月 24〜31 日 |
| RealTennis | 2026 年 11 月 4〜22 日（元のリポジトリの 192 コミットの記録） |

### PR 運用の実例

公開版は [RealTennis](https://github.com/sawai-naoki-portfolio/RealTennis)（Unreal Engine 5.8 / C++。履歴は移していません）です。元の開発リポジトリ naoki-sawai-dev/RealTennis（非公開）では、`main` へは PR 経由でのみ変更を入れる規約で開発しています。対応内容ごとにブランチを切り、細かくコミットし、CI（文書・設定の検査と C++ のビルド・自動テスト）が通ってからマージします。PR 番号は #191 まで進んでいます（2026-11-04〜11-22 の 192 コミット）。このリポジトリは非公開のため、ここに挙げた PR の記録を直接ご確認いただくことはできません。

| PR | タイトル | 何を直したか／なぜか（タイトルから読み取れる範囲） |
|---|---|---|
| #187 | docs: サーブの理想打点をトス頂点の5 cm下に統一 | サーブの理想打点を、トス頂点の 5 cm 下に統一した |
| #188 | art: 試合用センターコートAとコートサイドの備品を制作 | 試合用のセンターコート A と、コートサイドの備品を制作した |
| #189 | feat: サーブとラリーの入力 Context を切り替える（W-3.7） | サーブとラリーで入力 Context を切り替えるようにした（W-3.7） |
| #190 | docs: サーブの打点とトスの横ずれから球速を決める基準を定義 | サーブの打点とトスの横ずれから、球速を決める基準を定義した |
| #191 | art: クレー・芝・屋内・高地のスタジアムと練習場を制作 | クレー・芝・屋内・高地のスタジアムと練習場を制作した |

公開版の作品にも、CI の追加などを PR 経由でマージした記録があります。

- [fanT PR #1](https://github.com/sawai-naoki-portfolio/fanT/pull/1)・[#3](https://github.com/sawai-naoki-portfolio/fanT/pull/3)
- [SportsStadium PR #1](https://github.com/sawai-naoki-portfolio/SportsStadium/pull/1)（Unity 非依存テストの CI）
- [Tech-Tan PR #1](https://github.com/sawai-naoki-portfolio/Tech-Tan/pull/1)・[#2](https://github.com/sawai-naoki-portfolio/Tech-Tan/pull/2)（#2 は CI の追加）
- [AssetsChecker PR #1](https://github.com/sawai-naoki-portfolio/AssetsChecker/pull/1)（CI の追加）
- [PromptVault PR #1](https://github.com/sawai-naoki-portfolio/PromptVault/pull/1)（CI の追加）

### 見どころ

| 作品 | 分野 | 主な技術 | 見どころ |
|---|---|---|---|
| [VECTOR CASINO RESORT](https://github.com/sawai-naoki-portfolio/vector) | ゲーム | Unity 6, C#, .NET 8, GitHub Actions | 数学による配当設計（厳密 RTP の検証）、Unity 非依存のルールエンジン、テンプレートメソッドで 10 ゲームを共通化、HMAC によるセーブ保護 |
| [LiveDesign](https://github.com/sawai-naoki-portfolio/LiveDesign) | Web サービス | Node.js 22, Express 5, WebSocket, SQLite, OAuth 2.0, Docker | ノード式プログラミングの実行器、`eval` を使わない式の解釈、Web セキュリティ（CSRF・XSS・総当たり・セッション）、依存の向きをテストで強制 |
| [Privacy Asset Checker](https://github.com/sawai-naoki-portfolio/AssetsChecker) | モバイル | Flutter, Riverpod, SQLCipher, Keychain / Keystore, Kotlin / Swift | サーバーを持たない設計（通信は課金と LAN 引き継ぎだけ）、暗号の検証（既知ベクタ・平文残留）、LAN／分割 QR の引き継ぎプロトコル、課金の取りこぼし対策 |
| [テク単](https://github.com/sawai-naoki-portfolio/Tech-Tan) | モバイル | Flutter, Riverpod, AdMob | 選択肢 3 形式の正規化、表記ゆれの正規化（収録率 32.7% → 46.8%）、大容量の過去問 JSON（解説込みで約 19MB）の遅延読み込み、データ整合性テスト、第三者著作物の権利処理 |
| [PromptVault](https://github.com/sawai-naoki-portfolio/PromptVault) | モバイル | Flutter, Riverpod 3, Hive, 課金, AdMob | 独自の変数記法とパーサ、Free / Pro の機能差を 1 か所に集約、確認ダイアログより「元に戻す」、差し替え可能な設計でテスト |
| [スポーツスタジアム](https://github.com/sawai-naoki-portfolio/SportsStadium) | ゲーム | Unity 6, URP, Input System | 解析解で積分する決定論的なボール物理、成否を確率で決めて物理に任せるシュート、3 種目で共通の役割分担、最後まで自動対戦する PlayMode テスト |
| [SWING-LLM](https://github.com/sawai-naoki-portfolio/SWING-LLM) | AI | Python 3.12, PyTorch, FastAPI, WebSocket, SentencePiece, FAISS, GitHub Actions | MLA・MoE・MTP の LLM を部品から自作、止まっても壊れない学習パイプライン（アトミックな保存・中断できるコーパス作成）、評価ゲートで弱点も数値で記録、声のクローンの同意ゲートと電子透かし、サンドボックスと Web の境界防御 |
| [簿記単](https://github.com/sawai-naoki-portfolio/bokitan-app) | モバイル | Flutter, Riverpod, shared_preferences, AdMob, GitHub Actions | 起動直後の操作で保存データが巻き戻らない読み込み待ち、同梱データを直接検証するテスト（貸借一致・ID 重複）で見つけた問題データの誤りを修正、誤答候補を混ぜた最低 10 択の勘定科目で消去法を防止、JSON のパースを別 isolate へ、広告 ID をソースに置かない注入 |
| [ピース・オブ・ケーキ](https://github.com/sawai-naoki-portfolio/aPieceOfCake) | ゲーム | Unity 6, C# | Unity 非依存で決定的なルール（HTML 試作品とフレーム単位で一致）、全 5 ステージを参照解法で自動プレイして ★3 を確認するテスト、不正なステージデータの拒否、3D モデルを Blender スクリプトで生成 |
| [fanT](https://github.com/sawai-naoki-portfolio/fanT) | モバイル / Web / サーバー | TypeScript, Expo SDK 58 (React Native), Skia (SkSL), Cloud Functions, Firebase, zod, pnpm + Turborepo, GitHub Actions | アプリとフィルムスタジオで同じシェーダーを使う設計、配信コンテンツと API の型を zod で検証、カメラ・描画ライブラリを `engine/` に限定して lint で強制、CI 5 本（検査・コンテンツ配信・ネイティブビルド・スクリーンショット・依存関係の監査） |
| [RealTennis](https://github.com/sawai-naoki-portfolio/RealTennis) | ゲーム | Unreal Engine 5.8.4, C++（ブループリントも併用）, Python, GitHub Actions | ボール物理・スコアのシミュレーション（`TennisSim`）とゲーム本体（`Tennis`）をモジュールで分離、C++ 167 ファイルに対し自動テスト 307 件、設計書（`Docs/`・Markdown 68 ファイル）を先に更新してから実装、文書・設定の検査を行う CI |

### スキル

| 分野 | 技術 | 使った作品 |
|---|---|---|
| モバイル（Flutter / Dart、Expo / React Native） | Riverpod 2 / 3、SQLite + SQLCipher（AES-256）、Hive、Keychain / Keystore、生体認証・ローカル通知・QR、アプリ内課金・AdMob、MethodChannel（Kotlin / Swift）、Expo・VisionCamera・Skia（SkSL シェーダー） | Privacy Asset Checker・テク単・PromptVault・簿記単・fanT |
| Web・サーバー（Node.js / TypeScript） | Express 5、WebSocket、node:sqlite・マイグレーション、scrypt・セッション・OAuth 2.0、CSRF / XSS / CSP 対策、Canvas・Web Audio、ノード式ビジュアルプログラミングの実行器、Docker・Caddy、Cloud Functions・Firebase・zod、pnpm + Turborepo のモノレポ | LiveDesign・fanT |
| ゲーム（Unity / C#、Unreal Engine / C++） | Unity 6・URP・uGUI、Input System、自前のボール物理・先読み AI、手続き的生成（メッシュ・テクスチャ・音）、テンプレートメソッド・SOLID、HMAC によるセーブ改ざん検知、決定的なルールエンジンと参照解法による自動プレイ、Unreal Engine 5.8・C++ のシミュレーションと自動テスト（CQTest） | VECTOR CASINO RESORT・スポーツスタジアム・ピース・オブ・ケーキ・RealTennis |
| AI・機械学習（Python / PyTorch） | Transformer（Multi-Head Latent Attention・Sparse MoE・RoPE・KV キャッシュ・投機的デコード）、事前学習・SFT・DPO・GRPO・LoRA、RAG（BM25・FAISS・RRF・Self-RAG）、TTS（ニューラル音声コーデック・Flow Matching）、画像生成（VAE・DiT・Rectified Flow）、評価設計、FastAPI・WebSocket | SWING-LLM |
| 数理・アルゴリズム | 確率の全列挙・動的計画法、後ろ向き帰納（最善手）、モンテカルロ検証、表記ゆれの正規化、PBKDF2・AES-GCM | VECTOR CASINO RESORT・テク単・Privacy Asset Checker |
| 品質・開発プロセス | 単体・結合・ウィジェット・PlayMode テスト、GitHub Actions（CI）、構造テスト（依存の向き）、静的解析、要件定義・画面定義・UML、生成 AI を使った開発 | 全作品（CI は VECTOR・LiveDesign・Privacy Asset Checker・テク単・PromptVault・SWING-LLM・簿記単・ピース・オブ・ケーキ・fanT と RealTennis（文書・設定・Python の検査のみ。C++ のテストは公開版の CI に含まない）、スポーツスタジアム（Unity 非依存の部分のみ）、PlayMode テストはスポーツスタジアム、構造テストは LiveDesign） |

### テストの実行結果（公開版の作成時に再実行したもの、および GitHub Actions で成功を確認したもの）

| 作品 | コマンド | 結果 |
|---|---|---|
| LiveDesign | `npm test`（Node.js 22.22） | 7 ファイル・687 件すべて成功 |
| VECTOR CASINO RESORT | `dotnet test Tools/CoreTests` と `Tools/Simulator`（.NET 8） | テスト 137 件すべて成功。厳密に計算できるゲームの RTP が設計値と一致 |
| スポーツスタジアム | `TennisScoreTests`（Unity 非依存の部分を .NET 8 で） | 9 件すべて成功 |
| SWING-LLM | `python -m tests.run_unit_tests`・ruff・mypy（Python 3.12、CPU） | 80 ファイル・762 件で失敗 0（学習済みの重み・外部 API が必要な 7 件はスキップ）。静的解析も問題なし |
| 簿記単 | `flutter test`・`flutter analyze`（Flutter 3.47.8） | 34 件すべて成功。静的解析の指摘なし |
| Privacy Asset Checker | GitHub Actions `test.yml`（`flutter analyze`・`flutter test`） | main で成功（手元では再実行していない） |
| テク単 | GitHub Actions `test.yml`（`flutter analyze`・`flutter test`） | main で成功（手元では再実行していない） |
| PromptVault | GitHub Actions `test.yml`（`flutter analyze`・`flutter test`） | main で成功。143 件 pass、画像生成用の 7 件は skip（`Doc/test-report.md`）。手元では再実行していない |
| スポーツスタジアム（CI） | GitHub Actions `core.yml`（Unity 非依存の `TennisScoreTests` を .NET 8 で） | main で成功。Unity の EditMode / PlayMode は CI では実行していない |
| ピース・オブ・ケーキ | `dotnet test Tools/CoreTests`（Unity 非依存のルールと EditMode テストを .NET 8 で） | 53 件すべて成功。GitHub Actions `core.yml` でも同じテストを実行 |
| fanT | GitHub Actions `ci.yml` | main で成功。モバイルの Vitest は 50 ファイル・257 テストすべて成功（`docs/requirements/08-implementation-status.md`）。手元では再実行していない |

VECTOR CASINO RESORT・LiveDesign・SWING-LLM・簿記単・fanT は、プッシュごとに GitHub Actions でも同じテストを実行しています（上のバッジ）。Privacy Asset Checker・テク単・PromptVault も、GitHub Actions（`test.yml`）で `flutter analyze` と `flutter test` を実行し、各 main で成功を確認しました。スポーツスタジアムの CI（`core.yml`）が実行するのは、Unity 非依存の `TennisScoreTests`（9 件）だけです。ピース・オブ・ケーキの CI（`core.yml`）は、テスト 53 件すべてを Unity なしで実行します（Unity の JSON 読み込みは代用品に置き換え）。
再実行していないのは、Unity 上での EditMode / PlayMode テスト（スポーツスタジアム、ピース・オブ・ケーキ、VECTOR の Unity 側）です（作業環境に Unity がないため）。RealTennis の自動テスト 307 件（`TEST_METHOD` の数）も、Unreal Engine がないため実行していません。公開版の CI は文書・設定・Python の検査で、C++ のビルドとテストは含みません。テストの内容と件数は、各リポジトリの `Doc/test-report.md`（ピース・オブ・ケーキは `Docs/06_Testing.md`）にあります。

<details>
<summary><b>公開にあたって</b></summary>

それぞれ別のリポジトリで開発していた作品から、**作品を理解・評価するのに必要なものだけ**を移植しています。開発の履歴（コミット）は元のリポジトリにあり、公開版には含めていません。

| 移植していないもの | 理由 |
|---|---|
| ビルド成果物・依存パッケージ・IDE の個人設定 | 再生成できるため |
| AI アシスタント向けの作業メモ | 作品そのものではないため |
| テク単の、収集元サイトが書いた過去問の解説文 | 第三者の著作物のため。自前で書き直した解説（100 問）だけを収録し、スクリーンショットの解説文もぼかしている |
| テク単の、使っていないデスクトップ／Web 向けのプラットフォームフォルダ | 対象は Android / iOS のため |
| ピース・オブ・ケーキの、開発用 AI パッケージ（unity-mcp） | 開発時のツールで、作品の動作には不要なため。外部リポジトリの main に追従する指定で、取り込んでも同じ状態を再現できないため |
| SWING-LLM の学習済みの重み | 学習で生成するため |
| SWING-LLM の学習用に集めた論文の本文と Wikipedia のコーパス | 第三者の著作物のため。パイプラインが取得し直す |

VECTOR CASINO RESORT のパッケージ名（`com.dorachan121.vector`）やストア用の資料に出てくる「dorachan121」は旧個人アカウント名で、現在の個人アカウント名は「naoki-sawai-dev」です。

</details>

### 作者

- **名前:** 澤井直輝
- **連絡先:** naoki.sawai1201@gmail.com
