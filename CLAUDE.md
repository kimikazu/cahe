# CAHE — シラバス設計支援ツール

## プロジェクト概要
改訂版ブルーム・タキソノミーとFinkのSignificant Learningタキソノミーに基づいた、大学教員向けのインタラクティブなシラバス作成支援ツール。Google Sites iframe埋め込みを想定した単一HTMLファイル。

## アーキテクチャ
- **単一ファイル構成**: `index.html` にHTML/CSS/JSをすべてインライン
- **外部依存なし**: CDN・フレームワーク不使用、オフライン動作可能
- **多言語**: `i18n` オブジェクトで日本語/英語を管理、`setLang()` でリアルタイム切替

## 理論的基盤
- **Revised Bloom's Taxonomy** (Anderson & Krathwohl, 2001): 6段階の認知プロセス次元（記憶→理解→応用→分析→評価→創造）
- **Fink's Significant Learning Taxonomy** (Fink, 2003): 基礎的知識、応用、統合、人間の次元、関心、学び方の学習
- **Constructive Alignment** (Biggs, 2003): 学習目標・教授活動・評価方法の三者整合性

## 5つの機能タブ

### 1. 学習目標ジェネレーター (`panel-objectives`)
- Bloomの6段階をクリックで複数選択 → `selectedBlooms[]`。1レベルにつき1行を表示
- Finkの6カテゴリを任意選択 → `selectedFinks[]`（各行のFink欄の候補になる）
- 各行で対象・動詞（プルダウン／自由入力）・Finkを選ぶと目標文を組み立てる。ランダム割り当てはしない
- 手で直した目標文（`edited`）は、科目名・トピック・文型・言語を変えても上書きしない
- 生成結果は `generatedObjectives[]` に保持、整合性マトリクスへ直接追加可能

### 2. シラバス構成ビルダー (`panel-syllabus`)
- 8/10/15/16回の授業計画を一覧で構成
- 各週にトピック（テキスト入力）、教授活動（select）、評価方法（select）、対応する学習目標（`alignmentRows` のチェックボックス）を設定
- どの回にも対応していない目標を `renderGoalCoverage()` で警告
- テキスト形式でエクスポート（クリップボードコピー）

### 3. 評価・ルーブリック生成 (`panel-assessment`)
- 評価方法（レポート/プレゼン/プロジェクト等）×ブルームレベルを選択
- `rubricTemplates` オブジェクトから3〜5段階（標準は4）のルーブリックを自動生成。段階数と使用レベルの対応は `rubricScales`、見出しは `i18n[lang].rubricGrades`
- 1行目は選んだブルームレベルの観点（`rubricBloom`）、以降は評価方法ごとの観点。8種類すべてに固有テンプレートあり

### 4. 整合性マトリクス (`panel-alignment`)
- 学習目標を行、Bloom/Fink/教授活動/評価方法を列としたマトリクス
- `alignmentRows[]` で状態管理
- 整合性チェック: 目標ごとに、教授活動・評価方法のどちらが未設定かを示す。加えて `alignmentHints()` がキーワードで、高次の目標に知識確認だけの評価や講義だけの活動がないかを助言する。一度実行すると表の変更に追従

### 5. オンデマンド授業設計 (`panel-ondemand`)
- FD研修会ワークシート（Work 1〜3）に対応。実施モデルは単独回／分割回／全回対面
- 状態は `onDemand`（構造は `odDefaults()`）。入力欄は `data-od="パス"` で自動的に結びつく
- `odRefresh()` が表示切替・90分の集計・自動チェック・シラバス文案を更新。関数は `od` 接頭辞
- 記入例は `OD_EXAMPLES`、シラバス定型文は `OD_AI` / `OD_COPYRIGHT` などの定数
- 回数・各回トピックは `num-weeks` と `weekData` を参照（逆方向の書き込みはしない）
- 現在は日本語のみ（英語表示時は注記を出す）
- ユーザー入力を `innerHTML` に入れるときは必ず `esc()` を通す

### 用語集 (`#glossary`)
- タブ外（全タブ共通・常時表示）の折りたたみカード
- `glossary[]`（ja/en/dja/den）を `renderGlossary()` で描画、検索フィルタ付き

## 主要なデータ構造
```javascript
bloomLevels[lang]     // 各レベルの id, name, desc, verbs[]
finkCategories[lang]  // 各カテゴリの id, name, desc
rubricTemplates[lang] // 評価方法別の criteria[], levels{4,3,mid,2,1}（midは5段階専用）
alignmentRows[]       // {id, objective, bloom, fink, activity, assessment}（bloom/finkは表示名でなくid）
generatedObjectives[] // {bloomId, object, verb（番号, -1は自由入力）, customVerb, finkId, text, edited}
alignSuggestions[lang] // レベル別の [教授活動[], 評価方法[]] の候補
i18n[lang]            // 全UIテキストの翻訳キー
```

## 今後の拡張候補
- [ ] Bloomの知識次元（事実的/概念的/手続き的/メタ認知的）の追加（現在は認知プロセス次元のみ）
- [ ] 動詞データベースの拡充（各レベル20語以上）
- [ ] CSV/PDFエクスポート機能
- [x] ルーブリックテンプレートの追加（ディスカッション、ポートフォリオ、ピア評価等に固有テンプレート）
- [ ] 学習目標のABCD形式対応（Audience, Behavior, Condition, Degree）
- [x] ローカルストレージによるデータ永続化（`saveState()`/`loadState()`、キー `cahe-syllabus-v1`、ヘッダーのリセットボタンで消去）
- [ ] オンデマンド授業設計の英語対応、整合性マトリクスとの連携
- [ ] DP（ディプロマ・ポリシー）との対応マッピング機能

## 配布
- GitHub Pages: `https://kimikazu.github.io/cahe/`
- Google Sites 埋め込み: iframe で上記URLを指定
