---
title: GitHub Copilot と Claude Code のプロンプト・スキル・エージェント機能の比較（2026年12月版）
tags:
  - AI
  - VSCode
  - GitHubCopilot
  - LLM
  - ClaudeCode
private: false
updated_at: '2026-12-06T00:39:59+09:00'
id: c320df90b4cf655ce3f6
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# GitHub Copilot と Claude Code のプロンプト・スキル・エージェント機能の比較（2026年12月版）

:::note info
この記事を含む7本の記事の要点を、1ページにまとめました。全体をつかみたいときは「[【まとめ】AIエージェントに開発を任せるための7記事のエッセンス](https://qiita.com/gataca27/items/3a298cbb9290316d27e5)」をご覧ください。
:::

GitHub Copilot と Claude Code はどちらもエディタ統合型のAIコーディングアシスタントですが、カスタマイズの仕組みが異なり、いつも混乱してしまうので、Claude Sonnet 4.6 に整理してもらいました。  
備忘録として 2026.5時点での「カスタム指示・プロンプト・スキル・エージェント」の仕様を書いておきます。

Claude Code の `commands/` って、いつの間にか `skills/` に統合されて非推奨になっていたんですね。

> **情報の鮮度について**
> 本記事は 2026年5月時点の情報で書き、2026年12月に公式ドキュメントと照らして更新しました。両ツールともアップデートが頻繁なため、最新の公式ドキュメントも必ず参照してください。

### 2026年12月の更新で変わった点

5月から大きく変わった点を、先にまとめます。

- **VS Code に「ハーネス」ができました。** エージェントを動かす実行環境を、**Local・Copilot・Claude・Codex** から選びます。どの指示書（カスタム指示・スキル・エージェントの定義など、AI に読ませるために置いておくファイル）を読むかや、使える機能は、ハーネスごとに違います（「The harness determines which instruction files it reads.」[Custom instructions - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/custom-instructions)）。
  - **Local**：以前からのエージェントモード。**2027年2月に廃止予定**です（「The Local harness is deprecated and will be removed in February 2027.」[Custom agents - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/custom-agents)）。
  - **Copilot**：VS Code・GitHub Copilot アプリ・Copilot CLI が共有するハーネス。
  - **Claude**：VS Code に組み込まれた Claude Agent SDK で動くハーネス（「The Anthropic Claude Agent SDK is integrated into VS Code.」[Agent harnesses - VS Code Docs](https://code.visualstudio.com/docs/agents/run/agent-harnesses)）。`CLAUDE.md` と `.claude/skills/` を読みます。
- **プロンプトファイル（`.prompt.md`）は Local ハーネスだけ**になりました。公式ドキュメントは、スキルへの移行を勧めています。
- **Copilot でも `context: fork` が使えるようになりました**（実験的な機能）。
- **カスタムエージェントを、サブエージェントとして呼べる**ようになりました。`user-invocable` と `disable-model-invocation` で、人が選べるか・AI が呼べるかを決めます。
- **Copilot にもフック**ができました（VS Code ではプレビュー）。
- Claude Code でも、`claude --agent <name>` で会話全体を1つのエージェントとして動かせます（[Create custom subagents - Claude Code Docs](https://code.claude.com/docs/en/sub-agents)）。5月版の「ペルソナ切り替えの専用機能なし」を直しました。

スキルとエージェントをつないで動かす方法（指揮役のエージェント、工程のつなぎ方、フックでの確認）は、「[Claude Code のスキルとサブエージェントをどうつなぐか](https://qiita.com/gataca27/items/0f848fe6916eae5e7628)」にまとめています。

---

## サマリ情報

### 全体像の比較

このセクションでは、Claude Code と GitHub Copilot Chat のカスタム指示・コマンド・エージェントの読み込みタイミングと起動方法をまとめています。特に「常時読み込み」「/コマンド呼び出し」「文脈による自動起動」という3つの観点で違いを整理しています。

---

| カテゴリ | Claude Code | VS Code GitHub Copilot Chat |
|---|---|---|
| **適用ルール** | `CLAUDE.md`<br>セッションに常時注入。グローバル＋プロジェクトの2層でマージされるルール | `.github/copilot-instructions.md`（リポジトリ単位で注入）<br>`.github/instructions/*.instructions.md`（`applyTo` に記述している条件に一致するファイルで読み込まれる。） |
| **/コマンド** | `.claude/skills/*/SKILL.md` **（推奨）**<br>`.claude/commands/*.md`（legacy）<br>単純〜複雑なワークフロー両対応 | `.github/skills/*/SKILL.md` / `.agents/skills/*/SKILL.md`<br>`.github/prompts/*.prompt.md`（**Local ハーネスのみ**。スキルへの移行が推奨）<br>VS Code Copilot Chat の `/` スラッシュコマンド |
| **キーフレーズ** | `.claude/skills/*/SKILL.md`（description 重要）<br>Claude が description を読んで文脈に応じて自動ロード | `.github/instructions/*.instructions.md`（`applyTo` 指定で該当ファイルに自動適用）<br>`.github/copilot-instructions.md` は常時適用のルールとして注入される。<br>`/` コマンド（`.github/prompts/*.prompt.md` / `SKILL.md`）は通常手動起動だが、Agent Mode の description やファイルパターンにより自動提案／自動起動されることがある（環境依存）。 |
| **ペルソナ切り替え** | `.claude/agents/*.md` のエージェントを、会話全体のエージェントとして使う<br>`claude --agent <name>`、または設定の `agent` | `.github/agents/*.agent.md`<br>役割・ツール・モデルを定義。Planner / Reviewer など会話全体を制御 |
| ▲ **並列サブ実行** | `.claude/agents/*.md`<br>サブエージェント定義。<br>独立コンテキストで並列実行。<br>主な起動方法：`@agent-<name>`（@メンション）、`/agents` 管理画面、`context: fork` を持つ `SKILL.md` 経由の実行、および Claude の自動デリゲーション。 | `.github/agents/*.agent.md`<br>カスタムエージェントを、サブエージェントとしても使える。<br>独立コンテキストで動き、独立した作業は並列にもできる。<br>呼び出すツールは Copilot ハーネスでは `task`、Local では `runSubagent`。<br>`user-invocable: false` にすると、人の選択肢には出ずサブエージェント専用になる。 |
| ■ **スコープ** | `~/.claude/skills/`（個人・全PJ横断）<br>`.claude/skills/`（PJ固有）<br>同じ名前があるときは個人側が優先 | `.github/` リポジトリ<br>プロジェクト共有のカスタム指示 / skills / agents<br>個人スキルは `~/.copilot/skills/`（GitHub Docs では `~/.agents/skills/` も） |
| ■ **補助データ** | `.claude/skills/xxx.templates/`（`SKILL.md` なし）<br>コマンド化しない参照専用データ置き場 | `.github/prompts/` 内 Markdown リンク参照<br>`prompt.md` から `../docs/standards.md` のようにリンク |

> **▲ 並列サブ実行とは**
>
> メインのAIエージェントが複数の子エージェント（サブエージェント）を生成し、それぞれが**独立したコンテキスト（会話履歴）**を持ちながら**同時並行で動く**仕組みです。
>
> 各サブエージェントはメインの会話履歴を持たない独立したコンテキストで起動されます。大規模なコードベースの解析や複数ファイルへの同時変更など、逐次実行では時間がかかるタスクを効率よく処理できます。
>
> **Claude Code の場合**（「どのコンテキストで動かすか」を設計する）
>
> `context: fork` でサブエージェントをメイン会話から切り離して実行します。大規模な調査や実装をメインの会話履歴を汚染せずに委譲できます。
>
> ```
> メインエージェント
>   ├── Explore エージェント (context: fork) → コードベースを調査して結果を返す
>   ├── Plan エージェント    (context: fork) → 設計書を作成して結果を返す
>   └── general-purpose      (context: fork) → 実装して結果を返す
>         ↓
>   各結果をメインが集約して回答
> ```
>
> **GitHub Copilot の場合**（「どのモデル・ツールで動かすか」を設計する）
>
> `.github/agents/*.agent.md` でペルソナごとにモデルと使用ツールを指定できます。タスクの性質に合わせて最適なモデルを使い分けられます。
>
> ```
> メインエージェント (Agent Mode)
>   ├── designer.agent.md  (モデル: o3)                          → アーキテクチャ設計
>   ├── coder.agent.md     (モデル: Claude Sonnet, ツール: terminal) → 実装
>   └── reviewer.agent.md  (モデル: GPT-4o, ツール: web検索)    → ベストプラクティス確認
>         ↓
>   各結果をメインが集約して回答
> ```
>
> **両者の違い**
>
> | 比較軸 | Claude Code | GitHub Copilot |
> |--------|------------|----------------|
> | 設計の主眼 | **どのコンテキストで動かすか** | **どのモデル・ツールで動かすか** |
> | 制御方法 | `context: fork`、または Agent ツールで委譲 | サブエージェントとして委譲（Copilot ハーネスは `task` ツール）。`context: fork` は実験的 |
> | 定義ファイル | `.claude/agents/*.md` | `.github/agents/*.agent.md` |
> | 定義できる内容 | 指示・使用ツール（`tools`）・モデル（`model`）・読み込むスキル（`skills`）など | ペルソナ・使用ツール・モデル・読み込むスキル（`skills`。Copilot ハーネスのみ）など |
> | 自動デリゲーション | Claude が description を見て自動で委譲 | メインのエージェントが、カスタムエージェントをサブエージェントとして呼べる。`disable-model-invocation: true` で禁止できる |
>
> 「設計の主眼」の行は、5月版を書いたときの見方です。12月時点では、どちらもエージェントごとにツールとモデルを決められ、違いは小さくなっています。

---

### 機能対応表（詳細）

#### カスタム指示系

| ファイル | Copilot | Claude Code | 適用タイミング |
|----------|:-------:|:-----------:|----------------|
| `.github/copilot-instructions.md` | ✅ | ❌ | 常時（Copilot専用） |
| `.github/instructions/*.instructions.md` | ✅ | ❌ | applyTo条件一致時 |
| `AGENTS.md` | ✅ | ✅ | 常時（マルチエージェント共通） |
| `CLAUDE.md` | ❌ | ✅ | 常時（Claude Code専用） |

#### スキル・プロンプト系

| 機能 | Copilot | Claude Code | 備考 |
|------|:-------:|:-----------:|------|
| `SKILL.md`（Agent Skills Open Standard） | ✅ | ✅ | スキルの共通形式 |
| `.prompt.md`（手動起動プロンプト） | ⚠️ | ❌ | Copilot の Local ハーネスのみ（2027年2月に廃止予定）。スキルへの移行が推奨 |
| スキル自動起動 | ✅ | ✅ | description ベースで自動起動 |
| スキル手動起動（スラッシュコマンド） | ✅ | ✅ | `/スキル名` |
| `user-invocable` / `disable-model-invocation` | ✅ | ✅ | 人が起動できるか / AI が起動できるか |
| `context: fork`（サブエージェント分離） | ⚠️ | ✅ | Copilot は実験的。設定 `github.copilot.chat.skillTool.enabled` を有効にする |
| `agent:` フィールド（fork で使うエージェントの指定） | ❌ | ✅ | Copilot の SKILL.md の項目には見当たらない |
| カスタムエージェントにスキルを読み込ませる（`skills:`） | ⚠️ | ✅ | Copilot は Copilot ハーネスのみ（Local は不可） |
| フック | ⚠️ | ✅ | Copilot はプレビュー。`.github/hooks/*.json` など |
| エージェント間のハンドオフ（`handoffs:`） | ⚠️ | ❌ | Copilot の Local ハーネスのみ |

出典：[Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)、[Custom agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)、[Hooks](https://code.visualstudio.com/docs/agent-customization/hooks)（いずれも VS Code Docs）、[Extend Claude with skills（Claude Code Docs）](https://code.claude.com/docs/en/skills)

---

### まとめ

GitHub Copilot と Claude Code のカスタマイズ機能を整理すると、次のような設計思想の違いが見えてきます。

- **GitHub Copilot**：IDE に深く統合されたフロー重視の設計。ファイル種別ごとの細かい指示切り替えが得意。
- **Claude Code**：ターミナルファーストの自律エージェント設計。`context: fork` によるサブエージェント分離など、大規模・複雑なタスクの委譲に強み。

どちらが優れているかではなく、**タスクの性質に応じて使い分け**、あるいは**両方を組み合わせる**のが 2026年現在のベストプラクティスです。
2026年12月時点では、VS Code の中で **Claude ハーネス**を選ぶこともできます。VS Code に組み込まれた Claude Agent SDK で動き、`CLAUDE.md` や `.claude/skills/` を読み込みます。GitHub Copilot のサブスクリプション経由のモデルか、Claude の API キーで使えます（[Agent harnesses - VS Code Docs](https://code.visualstudio.com/docs/agents/run/agent-harnesses)）。

---

## GitHub Copilot のカスタマイズ機能

GitHub Copilot のカスタマイズには「カスタム指示・プロンプトファイル・エージェントスキル・AGENTS.md」の4種類があります。それぞれ役割が異なります。
このほかに、カスタムエージェントとフックがあります（この章の5・6）。

:::note warn
どの指示書を読むかは、VS Code で選んだハーネスによって変わります。たとえば、カスタム指示として Copilot ハーネスと Local ハーネスは `.github/copilot-instructions.md` か `AGENTS.md` を、Claude ハーネスは `CLAUDE.md` を読みます（[Custom instructions - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/custom-instructions)）。
Copilot ハーネスでモデルに Claude を選んでも、Claude ハーネスには切り替わりません（「Choosing a Claude model in a Copilot session, for example, doesn't switch to the Claude harness.」同ページ）。
:::

### 1. カスタム指示（Custom Instructions）

Copilot への常時適用ルールを記述するファイルです。
公式ドキュメントが明示している優先順位は3層です。すべての該当指示はモデルに渡されますが、矛盾がある場合は上位が優先されます。

```
個人設定（GitHub.com）  ← 最高優先
  ↓
リポジトリ設定（以下はすべてマージして提供）
  ・.github/copilot-instructions.md
  ・.github/instructions/*.instructions.md（applyTo 条件に合致するもの）
  ・AGENTS.md（エージェント実行時）
  ↓
組織設定  ← 最低優先
```

> **注意：** `.github/instructions/*.instructions.md` と `.github/copilot-instructions.md` の間に優先順位はありません。どちらも Repository instructions として両方提供されます。AGENTS.md はこの3層ヒエラルキーとは別枠で、エージェント実行時に参照されるものです。

#### `.github/copilot-instructions.md`（リポジトリ全体・常時ON）

リポジトリルートの `.github/` に置くだけで、そのリポジトリ上のすべてのリクエストに適用されます。

**記述例：** `.github/copilot-instructions.md`

```markdown
# Copilot Instructions

- TypeScript を使用する。any 型は禁止
- テストは Vitest で記述する
- コメントは日本語で書く
```

#### `.github/instructions/*.instructions.md`（パス指定・条件適用）

`applyTo` フロントマターでファイルパターンを指定すると、対象ファイルに対してのみ適用されます。

**記述例：** `.github/instructions/test.instructions.md`（テストファイル向け）

```markdown
---
applyTo: "**/*.test.ts"
---

# テストファイルのルール

- AAA パターン（Arrange / Act / Assert）で記述
- モックは vi.mock() を使用する
```

**記述例：** `.github/instructions/api.instructions.md`（API層向け）

```markdown
---
applyTo: "src/api/**"
---

# API層のルール

- 戻り値は必ず Result 型でラップする
- エラーは never throw、戻り値で表現
```

#### 個人設定

すべてのリポジトリに横断適用できる個人ルールはGitHub.com のアカウントに設定します。  
VS Code Copilot Chat で **`copilot-instructions.md` や `*.instructions.md` を個人ローカルに置いて管理する仕組みは、現時点では公式にサポートされていません。**
個人設定をローカルで使いたい場合は GitHub.com の Custom Instructions 設定を使う必要があります。

VS Code Copilot Chat の個人スキルは `~/.copilot/skills/` または `~/.agents/skills/` に配置します。これらは custom instructions とは別扱いで、`/` メニューから呼び出せます。

---

### 2. プロンプトファイル（Prompt Files）

**ファイル形式：** `.github/prompts/*.prompt.md`

カスタム指示が「常時適用」なのに対し、プロンプトファイルは `/{プロンプト名}` で実行する時に読み込まれます。
チャット欄で `/` を入力すると一覧が表示されます。

**対応環境：** VS Code / Visual Studio / JetBrains のみ（GitHub.com の Copilot は非対応）

:::note warn
2026年12月時点の VS Code では、プロンプトファイルは **Local ハーネスでだけ**動きます（「Prompt files run only in **Local** harness sessions」[Prompt files - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/prompt-files)）。
Local ハーネスは 2027年2月に廃止予定で、公式ドキュメントは既存のプロンプトファイルをスキルに移すこと、新しく作るならスキルにすることを勧めています（「For new reusable workflows, create an agent skill.」同ページ）。
:::

**記述例：** `.github/prompts/review.prompt.md`

```markdown
# コードレビューチェックリスト

以下の観点でコードをレビューしてください。

- [ ] セキュリティ（インジェクション・認証漏れ）
- [ ] N+1問題
- [ ] テストカバレッジ
- [ ] 命名規則の一貫性

対象ファイル: ${selection}
```

`${selection}` のような組み込みの変数や、`${input:variableName}` のような入力変数も利用できます（[Prompt files - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/prompt-files)）。5月版の `{{selection}}` は、今のドキュメントの書き方に合わせて直しました。

---

### 3. AGENTS.md

**ファイル形式：** リポジトリルートまたは任意のサブディレクトリに `AGENTS.md`

**AGENTS.md** は GitHub Copilot Chat in VS Code を含む複数の AI エージェントで共通に使える汎用フォーマットです。
VS Code Copilot Chat ではリポジトリルートだけでなくネストした `AGENTS.md` もサポートされ、`.github/copilot-instructions.md`、`.github/instructions/*.instructions.md`、さらに `CLAUDE.md` / `GEMINI.md` などの汎用ファイルも並列で参照されます。（根拠: GitHub Changelog 2025-08-28）

`AGENTS.md` はリポジトリ内の `AGENTS.md` またはネストされた `AGENTS.md` を使います。
VS Code Copilot Chat の個人スキルは `~/.copilot/skills/` または `~/.agents/skills/` がサポート対象であり、`~/.github` は公式ドキュメントで Copilot Chat のスキル配置先としては定義されていません。

**記述例：** `AGENTS.md`

```markdown
# Project Agent Instructions

## セットアップ
npm install && npm run build

## テスト
npm test

## 注意事項
- 本番 DB に直接書き込まない
- .env ファイルは絶対にコミットしない
```

`.github/copilot-instructions.md` と `AGENTS.md` が共存する場合、Copilot は**両方を読みマージ**します。
複数エージェントで同じリポジトリを扱うなら AGENTS.md に共通ルールを書き、Copilot 固有の追加設定を `.github/copilot-instructions.md` に書く、という使い分けが推奨されています。

---

### 4. エージェントスキル（Agent Skills）

**ファイル形式：** `<任意のディレクトリ>/SKILL.md`

VS Code GitHub Copilot Chat のエージェントモード（agent mode）で使える、タスク特化型の能力定義です。
**Agent Skills Open Standard** に準拠しており、`.github/skills/`・`.agents/skills/` などのプロジェクトスキルを共有できます。

VS Code では、これらのスキルがチャットの `/` コマンドとして利用可能で、必要な時にのみ自動起動されます。
扱う全リポジトリに共通で反映したい場合(個人スキル)、 `~/.copilot/skills/` あるいは `~/.agents/skills/` に置きます。

**記述例：** `SKILL.md`（基本形式）

```markdown
---
name: generate-tests
description: 指定されたソースファイルのユニットテストを生成する
---

# テスト生成スキル

対象ファイルを読み込み、以下の手順でテストを生成してください。

1. public メソッドをすべて列挙
2. 各メソッドの正常系・異常系・境界値テストを作成
3. Vitest 形式で出力
```

#### `~/.copilot/skills/` と `~/.agents/skills/` の使い分け

公式ドキュメント（VS Code Docs・GitHub Docs）では、両パスは**機能的に等価な代替パス**として並列記載されており、動作の差異は一切明記されていません。どちらのパスでも同じ `SKILL.md` フォーマット（Agent Skills Open Standard）が使われます。

実用上の使い分け指針は以下のとおりです。

| パス | 想定用途（慣例） |
|---|---|
| `~/.copilot/skills/` | GitHub Copilot 専用として管理したいスキル |
| `~/.agents/skills/` | 複数のエージェント（Copilot・Claude Code など）で共有したいスキル |

これは命名上の慣例であり、機能的な差異はありません。
迷った場合は `~/.agents/skills/` を選ぶと、将来的に他のエージェント対応ツールと共有しやすくなります。
ただし、VSCode 1.122.0 で、Agent(~/.github/agents/)から `~/.agents/skills/` 下の Skill.md を読み込む構成にしていると、「ワークスペースにありません」となり、自動的に読み込んでくれません。
VSCode 1.122.0 時点の確認では、Agents がスキルを探すのは `.copilot` と `.claude` 配下に限られます。
そのため、VSCode を使用する場合は `~/.copilot/skills/` への配置を推奨します。

**2026年12月の追記：** VS Code のドキュメントでは、スキルの置き場所がハーネスごとに示されるようになりました。

| ハーネス | プロジェクト | 個人 |
|---|---|---|
| Copilot | `.github/skills/` | `~/.copilot/skills/` |
| Claude | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Local（廃止予定） | Copilot と同じ。加えて `.claude/skills/`・`.agents/skills/` | Copilot と同じ。加えて `~/.claude/skills/`・`~/.agents/skills/` |

この表は「ハーネスごとに使える場所を1つずつ示したもので、認識されるすべての場所ではない」と書かれています（[Agent Skills reference - VS Code Docs](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)）。
VS Code の Copilot ハーネスで使うなら、上の推奨どおり `~/.copilot/skills/` に置くのが確実です。

### 5. カスタムエージェント（Custom Agents）

**ファイル形式：** `.github/agents/*.agent.md`（個人は `~/.copilot/agents/`）

エージェントの役割・使うツール・モデルを定義します。人がエージェントの一覧から選んで使うほか、**ほかのエージェントからサブエージェントとして呼ぶ**こともできます。

**記述例：** `.github/agents/design-reviewer.agent.md`

```markdown
---
name: design-reviewer
description: 設計書をレビューし、指摘を重大・軽微に分けて書く
user-invocable: false
tools: ['read', 'search']
skills:
  - design-conventions
---

あなたは設計書のレビュー担当です。設計書は直さず、指摘だけを書く。
```

主な項目は次のとおりです（[Custom agent file reference - VS Code Docs](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)）。

| 項目 | 説明 | 使えるハーネス |
|---|---|---|
| `tools` | 使えるツール。Copilot ハーネスでは `execute`・`read`・`edit`・`search`・`agent`・`web`・`todo` の別名を使う | 両方 |
| `model` | 使うモデル | 両方 |
| `user-invocable` | `false` にすると人の選択肢に出ない（サブエージェント専用になる） | 両方 |
| `disable-model-invocation` | `true` にすると、ほかのエージェントからサブエージェントとして呼べない | 両方 |
| `skills` | 読み込ませるスキル | Copilot のみ |
| `hooks` | このエージェントの間だけ有効なフック | 両方 |
| `agents` | サブエージェントとして呼べるエージェントを絞る | Local のみ |
| `handoffs` | 応答の後に、別のエージェントへ切り替えるボタンを出す | Local のみ |

5月版にあった `infer` は廃止され、`user-invocable` と `disable-model-invocation` に置き換わりました。

### 6. フック（Agent hooks）

エージェントが動く決まったタイミング（ツールの実行前後、終了時など）で、スクリプトを実行します。VS Code では**プレビュー**の機能です（[Hooks - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/hooks)）。

- 置き場所は、リポジトリなら `.github/hooks/*.json`、個人なら `~/.copilot/hooks/` です。リポジトリの `.claude/settings.json` に書いたフックも読み込まれます（[Hooks reference - GitHub Docs](https://docs.github.com/en/copilot/reference/hooks-reference)）。
- 終了時のイベント（`agentStop`・`subagentStop`）では、作業を止めずに続けさせることができます。

### 関係図

```mermaid
flowchart LR
    User(["ユーザー"])

    subgraph always["◉ 常時読み込み"]
        CI[".github/copilot-instructions.md\nAGENTS.md"]
        INST[".github/instructions/*.md\napplyTo 条件"]
    end

    subgraph invoke["◈ 手動起動"]
        PROMPT[".github/prompts/*.prompt.md\n.github/skills/*/SKILL.md\n.agents/skills/*/SKILL.md"]
    end

    subgraph agent["▲ エージェント"]
        ASKILL[".github/agents/*.agent.md\nペルソナ定義 ＋ サブエージェント"]
    end

    User -->|"セッション開始・自動"| CI
    User -->|"ファイル編集時（applyTo マッチ）"| INST
    User -->|"/コマンド名"| PROMPT
    PROMPT -->|"agent mode で実行"| ASKILL
    ASKILL -->|"サブエージェントとして再利用"| ASKILL
```

### 混乱しやすいポイント

#### prompt file vs custom instructions vs agent skills

| 比較軸 | Custom Instructions | Prompt Files | Agent Skills |
|--------|--------------------|--------------|----|
| 起動 | 常時自動 | 手動（`/` で呼ぶ） | 自動 or 手動（`/` で呼ぶ） |
| 目的 | コーディングスタイル・ルール定義 | タスクのテンプレート化 | 専門タスクの能力拡張 |
| 対象エージェント | Chat全般 | Chat（IDE内のみ） | VS Code Copilot Chat / エージェントモード |
| ファイル場所 | `.github/` | `.github/prompts/` | 任意（SKILL.md） |


**追記**
- `Prompt Files` は VS Code Copilot Chat の手動呼び出しプロンプトです。`.github/prompts/*.prompt.md` に配置し、`/` メニューから実行します。
- `Agent Skills` はより構造化された能力定義で、`.github/skills/` や `.agents/skills/` から読み込まれます。`Prompt Files` から `Agent Skills` を呼び出すのではなく、両者は同じ `/` メニューに並ぶ別カテゴリです。
- VS Code Copilot Chat の個人スキルは `~/.copilot/skills/` または `~/.agents/skills/` に配置します。`~/.github` は公式には Copilot Chat の個人スキル用ディレクトリとしては定義されていません。
- `.github/agents/*.agent.md` はスキルそのものではなく、エージェントの振る舞い・ツールセット・ロールを定義するエージェント定義です。

---

## Claude Code のカスタマイズ機能

Claude Code のカスタマイズは「CLAUDE.md・スキル・コマンド・組み込みスラッシュコマンド」で構成されます。

### 1. CLAUDE.md

**ファイル形式：** `CLAUDE.md`（プロジェクトルート / `~/.claude/CLAUDE.md`）

GitHub Copilot の `copilot-instructions.md` に相当する、**Claude に対する常時読み込み指示**です。
ユーザーレベル（`~/.claude/`）とプロジェクトレベルの両方が自動マージされます。

**記述例：** `CLAUDE.md`

```markdown
# プロジェクト指示

## 技術スタック
- TypeScript 5.x / Node.js 22
- テスト: Vitest

## ルール
- コメントは日本語で書く
- any 型は禁止
- エラーは Result 型で表現、throw しない
```

Claude Code は `AGENTS.md` も認識します。AGENTS.md が存在する場合は CLAUDE.md と合わせて参照します。

---

### 2. スキル（Skills）

**ファイル形式：** `.claude/skills/<スキル名>/SKILL.md`

Claude Code のスキルは **Agent Skills Open Standard** 準拠でありながら、**独自の拡張フィールド**を持ちます。

#### 基本形式

**記述例：** `SKILL.md`（最小構成）

```markdown
---
name: generate-tests
description: 指定されたソースファイルのユニットテストを生成する
---

# テスト生成スキル

対象ファイルを受け取り Vitest 形式のテストを生成します。
...
```

#### 独自拡張フィールド

Claude Code 固有の重要なフィールドが2つあります。

| フィールド | 値 | 説明 |
|------------|----|------|
| `context`  | `fork` | メイン会話と**切り離された独立コンテキスト**でスキルを実行 |
| `agent`    | `Explore` / `Plan` / `general-purpose` / `.claude/agents/` の自作エージェント | `context: fork` 時に使用するサブエージェントの種類 |

2026年12月時点では、Copilot も `context: fork` に対応しました（実験的）。`agent` は、今も Claude Code にしかありません。

**記述例：** `SKILL.md`（`context: fork` 使用例）

```markdown
---
name: security-audit
description: コードベースのセキュリティ監査を実行する
context: fork
agent: Explore
---

# セキュリティ監査スキル

以下の観点でコードを静的解析してください。
- 入力バリデーション漏れ
- SQLインジェクション / XSS
- 認証・認可の抜け
- 秘密情報のハードコーディング

調査結果をレポート形式でまとめてください。
```

`context: fork` を使うと、スキルはメイン会話の履歴を持たない**独立したサブエージェント**として実行されます。大規模なコードベース調査など、メイン会話のコンテキストを汚染したくないタスクに向いています。

#### スキルの起動方法

スキルには**2つの起動経路**があります。

1. **自動起動**：ユーザーのメッセージを読んで Claude が description に基づき判断して自動起動
2. **手動起動**：`/スキル名` で明示的に呼び出し

スキルを作成すると自動的にスラッシュコマンドとしても登録されます。

---

### 3. コマンド（Commands）

**ファイル形式：** `.claude/commands/<コマンド名>.md`

**現在はコマンドとスキルは統合されており、非推奨です。** `.claude/commands/deploy.md` と `.claude/skills/deploy/SKILL.md` はどちらも `/deploy` として機能し、動作は同じです。
既存の `.claude/commands/` ファイルはそのまま動作します。
新規作成するなら `.claude/skills/` 配下の SKILL.md 形式を推奨します（`context: fork` などの高度な機能が使えるため）。

---

### 4. 組み込みスラッシュコマンド

Claude Code には最初から使えるスラッシュコマンドが多数あります。代表的なものを示します。

| コマンド | 説明 |
|----------|------|
| `/help` | ヘルプを表示 |
| `/clear` | 会話をクリア |
| `/review` | プルリクエストをレビュー |
| `/simplify` | 変更済みコードを品質・効率・再利用性の観点でリファクタ |
| `/loop` | プロンプトや他のスラッシュコマンドを定期実行 |
| `/schedule` | 定期実行エージェントをスケジュール設定 |
| `/security-review` | 現在のブランチのセキュリティレビュー |
| `/init` | CLAUDE.md を新規作成 |
| `/fast` | 高速モードへ切り替え（Claude Opus 使用） |

### 関係図

```mermaid
flowchart LR
    User(["ユーザー"])

    subgraph always["◉ 常時読み込み"]
        CLAUDE["CLAUDE.md\nAGENTS.md"]
    end

    subgraph invoke["◈ 手動起動 / ◆ 自動起動"]
        SKILL[".claude/skills/*/SKILL.md\n✅ 推奨\n手動（/スキル名）＋ 自動起動対応"]
        CMD[".claude/commands/*.md\n⚠ legacy"]
    end

    subgraph sub["▲ サブ実行"]
        AGENT[".claude/agents/*.md\n独立コンテキスト・並列実行"]
    end

    BUILTIN["組み込みスラッシュコマンド\n/help /review /loop など"]

    User -->|"セッション開始・自動"| CLAUDE
    User -->|"/スキル名 または 会話"| SKILL
    User -->|"/コマンド名\n（legacy。非推奨）"| CMD
    User -->|"/help など"| BUILTIN
    CMD -. "skillsを呼び出す場合" .-> SKILL
    SKILL -->|"description マッチで自動起動"| SKILL
    SKILL -->|"context: fork\nまたは Agent ツール"| AGENT
    AGENT -->|"結果を返す"| SKILL
```

### 混乱しやすいポイント

#### commands vs skills の違い

以前は別概念でしたが、**現在は skills に統合されています。**
`.claude/commands/foo.md` と `.claude/skills/foo/SKILL.md` はどちらも `/foo` として動作します。

---

## 補足

### AGENTS.md vs CLAUDE.md

- **AGENTS.md** → マルチエージェント対応の汎用形式。Copilot・Claude Code・Gemini CLI などが共通で読む
- **CLAUDE.md** → Claude Code 専用の詳細指示。`AGENTS.md` より詳細な制御が可能

両ファイルが共存する場合、Claude Code は両方をマージして使用します。

---

### エコシステムの現状（2026年5月時点）

#### Agent Skills コミュニティ

[github/awesome-copilot](https://github.com/github/awesome-copilot) と [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) がそれぞれのエコシステムの中心です。また、[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) には 1000+ のスキルが集まっており、両エージェントで流用可能なものも多数あります。

#### スキルの互換性

SKILL.md の基本形式（`name`・`description` のフロントマター + Markdown の指示本文）はどちらのエージェントでも動作します。
2026年12月時点の VS Code のドキュメントでは、Copilot の SKILL.md の項目は `name`・`description`・`argument-hint`・`user-invocable`・`disable-model-invocation`・`context` です（[Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)）。
`context: fork` は Copilot でも使えます（実験的）。`agent:` など、この一覧にない Claude Code の項目を Copilot がどう扱うか（無視するのか）は、ドキュメントでは確認できませんでした。

---

## 参考リンク

### 公式ドキュメント

- [GitHub Copilot features（GitHub Docs）](https://docs.github.com/en/copilot/get-started/features)
- [Use prompt files in VS Code（VS Code Docs）](https://code.visualstudio.com/docs/agent-customization/prompt-files)
- [Use Agent Skills in VS Code（VS Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [Agent Skills reference（VS Code Docs）](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)
- [Custom agents in VS Code（VS Code Docs）](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [Custom agent file reference（VS Code Docs）](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)
- [Use subagents in Visual Studio Code（VS Code Docs）](https://code.visualstudio.com/docs/agents/run/subagents)
- [Custom instructions（VS Code Docs）](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Agent harnesses（VS Code Docs）](https://code.visualstudio.com/docs/agents/run/agent-harnesses)
- [Hooks（VS Code Docs）](https://code.visualstudio.com/docs/agent-customization/hooks)
- [Hooks reference（GitHub Docs）](https://docs.github.com/en/copilot/reference/hooks-reference)
- [Create custom subagents（Claude Code Docs）](https://code.claude.com/docs/en/sub-agents)
- [Adding repository custom instructions for GitHub Copilot（GitHub Docs）](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)
- [About agent skills（GitHub Docs）](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Copilot coding agent now supports AGENTS.md（GitHub Changelog）](https://github.blog/changelog/2025-08-28-copilot-coding-agent-now-supports-agents-md-custom-instructions/)
- [Extend Claude with skills（Claude Code Docs）](https://code.claude.com/docs/en/skills)

### コミュニティリソース

- [github/awesome-copilot](https://github.com/github/awesome-copilot)
- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)
- [VoltAgent/awesome-agent-skills（1000+ skills）](https://github.com/VoltAgent/awesome-agent-skills)

### 関連記事

- [Claude Code のスキルとサブエージェントをどうつなぐか：Coordinator・Sequential・Gate・Parallel の4パターン](https://qiita.com/gataca27/items/0f848fe6916eae5e7628)

### 比較記事

- [GitHub Copilot Skills vs SKILL.md — How They Compare（2026）](https://www.agensi.io/learn/github-copilot-skills-vs-skill-md-2026)
- [What Is the Agent Skills Open Standard?（2026 Explainer）](https://www.agensi.io/learn/agent-skills-open-standard)
- [Claude Code vs GitHub Copilot（2026）: Terminal Agent vs Multi-Model Platform](https://www.morphllm.com/comparisons/claude-code-vs-copilot)
