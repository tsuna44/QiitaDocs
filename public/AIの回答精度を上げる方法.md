---
title: 生成AIの回答精度を上げるには：AIの出来に頼らず、仕様・検証・レビューの仕組みで上げる
tags:
  - 生成AI
  - AIエージェント
  - ClaudeCode
  - TDD
  - USDM
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: true
---

# 生成AIの回答精度を上げるには：AIの出来に頼らず、仕様・検証・レビューの仕組みで上げる

:::note info
AIエージェントに開発を任せるための記事を、これまでに7本書きました。要点は「[【まとめ】AIエージェントに開発を任せるための7記事のエッセンス](https://qiita.com/gataca27/items/3a298cbb9290316d27e5)」にまとめています。この記事は、その内容を「回答の精度を上げる」という観点で整理し直したものです。
:::

## はじめに

AIエージェントの回答が、思っていたものと違う、外れてはいないが微妙にずれている、と感じたことはありませんか。
また、AIエージェントが「完了しました」と報告したのに、作ったコードが実際には動かないこともあります。

Claude Code のドキュメントは、後者の原因を次のように説明しています。

> Claude stops when the work looks done.
> （Claude は、作業が終わったように**見えた**ときに止まる）

確かめる手段がなければ、AIは「終わったように見える」ことしか判断の材料にできず、確かめるのは人になります。
ドキュメントはこれを "that makes you the test suite"（あなたがテストスイートになる）と書いています。

この記事では、公式ドキュメントや記事・論文で推奨されている方法を、**精度を上げる仕組み**として整理し、プロンプト例を添えます。Claude Code を中心に説明し、GitHub Copilot は最後に補足します。

:::note warn
精度を上げても、**AIの回答は叩き台（下書き）です。** 確定させるのは人です。
仕組みの目的は、人の確認をなくすことではありません。
AIが直せる間違いを先に直させ、人の判断が必要なところに集中するためです。
:::

### 出典

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（Claude Code Docs）

## 結論

- **精度は、AIの出来に頼らず、仕組みで上げます。**
  仕組みには「作業の前に渡すもの」と「作業の後に確かめるもの」があります。
- **作業の前に、仕様（完了の条件）を決めます。**
  仕様がなければ、何をもって正しいとするかを判定できません。
- **合格か不合格かが返る検証を渡し、証拠付きで報告させます。**
  テスト、ビルド、リンター、スクリーンショットとの比較などです。
- **コード修正なら、テストの期待値を仕様書・設計書から決め、人がレビューします。**
  テストは TDD で1つずつ先に書いても、設計を固めてから後で書いてもかまいません。
  後で書くときは、実装を見せずに別のコンテキストで作らせます。テストの削除や書き換えでごまかしていないかも確かめます。
- **人が読む前に、別のコンテキストのAIにレビューさせます。**
  同じ会話の中での見直しは効果が弱いです。
- **同じ間違いが2回起きたら、原因を仕様書・ナレッジ・指示書・リンターに戻します。**
  次回以降の精度が上がります。
- **「分からない」と答えてよいと伝え、事実に出典を付けさせると、人が回答を判断しやすくなります。**
  ただし、正答率を上げる方法ではありません。AIが付ける自信度の数値は、そのまま信じません。

## この記事で使う用語

| 用語 | 意味 |
|---|---|
| コンテキスト | AIが作業中に読んでいる情報の全体。会話の履歴や、読んだファイルなど |
| セッション | AIとの1つの会話。新しいセッションには、前の会話の内容は引き継がれない |
| サブエージェント | 作業の一部を、別のコンテキストで動くAIに任せる仕組み。元の会話は見えない |
| `CLAUDE.md` | Claude Code が毎回読み込む指示書。プロジェクトのルールや、テストの実行コマンドなどを書く |
| フック | 決まったタイミング（例：AIが作業を終えようとしたとき）に、スクリプトを自動で実行する仕組み |
| スキル | 作業の手順や知識をファイルにまとめておき、必要なときにAIに読み込ませる仕組み |
| リンター | コードの書き方の問題を、自動で見つけるツール |
| 受け入れ条件 | 「これを満たせば完成」とする条件。仕様書に書く |
| ハルシネーション | AIが、事実と違う内容をもっともらしく答えること |

## 1. 前提：AIは、自分の間違いに自分では気づきにくい

「見直して」と頼むだけでは、精度はあまり上がりません。
Huang らの論文は、推論の課題で、外からのフィードバックなしにAI自身に答えを直させると、うまく直せず、**かえって成績が下がる場合もある**と報告しています。

**AI自身の見直しに頼らず、仕様・テスト・別のAIのレビューで確かめます。** それぞれの特徴は次のとおりです。

| 確かめ方 | 例 | 特徴 |
|---|---|---|
| 仕様 | 受け入れ条件、SPEC.md | 正しさの基準。これがないと、ほかの2つでも正しいかどうかは判定できない |
| 機械による検査 | テスト、ビルド、型チェック、リンター、フック | 毎回同じ結果で、速く、安い |
| 別のAIによるレビュー | 別のコンテキストのサブエージェント、別のセッション | 意味的な問題も見つけられるが、結果は毎回変わりうる。コストもかかる |

### 出典

- Jie Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet", [arXiv:2310.01798](https://arxiv.org/abs/2310.01798), ICLR 2024

## 2. 全体像：作業の前に渡すもの、作業の後に確かめるもの

Birgitta Böckeler の記事は、モデルの外側でエージェントを制御する仕組み（ハーネス）を、次の2軸で整理しています。

- **ガイド（feedforward）**：作業の**前に**渡し、最初から正しく作る確率を上げるもの
- **センサー（feedback）**：作業の**後に**確かめ、AI自身に直させるもの

それぞれに、**計算による**もの（テスト、リンターなど。毎回同じ結果で速い）と、**推論による**もの（AIのレビューなど。意味を判断できるが、結果は毎回変わりうる）があります。

Böckeler は、片方だけでは足りないとしています。センサーだけだとAIは同じ間違いを繰り返し、ガイドだけだとルールが効いたかどうかが分かりません。

この記事の方法を当てはめると、次のようになります。

| | 計算による | 推論による |
|---|---|---|
| **ガイド（作業の前）** | スクリプト、コード生成ツール | 仕様書（3章）、指示書、スキル、ナレッジ |
| **センサー（作業の後）** | テスト（5章）、ビルド、リンター、フック（4章） | 別のコンテキストのAIレビュー（6章） |

センサーで見つかった問題をガイドに戻すのが7章です。

```mermaid
flowchart LR
  G["ガイド<br>仕様書・指示書・スキル"] --> A["AIが作業する"]
  A --> S["センサー<br>テスト・リンター・AIレビュー"]
  S -- "不合格：AIが自分で直す" --> A
  S -- "同じ問題が繰り返し起きる" --> F["人がガイドやセンサーを直す（7章）"]
  F --> G
```

### 出典

- Birgitta Böckeler, [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)（martinfowler.com、2026-04-02）

## 3. 作業の前に、仕様（完了の条件）を決める

AIは、渡された内容をもとに作業します。
何をもって完成とするかが書かれていなければ、AIは「終わったように見える」ところで止まります。
正しいかどうかも、人とAIのどちらも判定できません。そのため、作業の前に仕様（完了の条件）を決めます。

### やること

- 作業を頼む前に、**目的・受け入れ条件・対象外**を書いた仕様書を作り、人がレビューする
- 受け入れ条件は、テスト・動作・ログなどで**確かめられる形**で書く
- 何を作るかが固まっていなければ、AIに質問させ、人が答えて仕様を決める。決まったことは、AIに仕様書へ書かせる
- 仕様書ができたら、**新しいセッションで**実装を始める

### プロンプト例

何を作るかが固まっていないときは、AIに質問させ、答えながら仕様を決めます：

```text
CSVエクスポート機能を追加したい。
仕様書が書けるまで、私に質問して。質問は選択肢つきで、1回に3つまで。
決まったら SPEC.md に、目的・受け入れ条件・対象外を書いて。
受け入れ条件は、テストで確かめられる形で書いて。
```

仕様書ができたら、仕様書の穴をAIに探させてから、人がレビューします：

```text
SPEC.md を読んで、実装する人が迷いそうな点を挙げて。
とくに、受け入れ条件に書かれていない異常系と境界値を挙げて。
SPEC.md はまだ直さないで。
```

### 補足

- Böckeler は、**何を作りたいかを人がはっきりさせていなければ、正しさはどのセンサーでも確かめられない**と書いています（"Correctness is outside any sensor's remit if the human didn't clearly specify what they wanted in the first place."）。<br>テストもレビューも、仕様と比べて初めて正しいと判定できます。
- インタビューで仕様を作り、新しいセッションで実装を始める方法は、Claude Code のドキュメントの "Brainstorm with Claude first" にあります。<br>新しいセッションなら、きれいなコンテキストと、書かれた完了の定義から始められます。
- Vercel の記事も、受け入れ条件を動作・自動テスト・ログなどで確かめられる形で書くよう勧めています。

:::note info
**私の実践：仕様に理由を書く**
私は、USDM（要求と、その理由から仕様を導く書き方）で仕様を書き、AIに渡しています。
仕様に理由が書いてあると、仕様に書いていないケースでも、AIが意図に沿って判断しやすいと感じています。
これは私の経験で、確かめた研究はありません。
書き方は「[AIと仕様を決め、AIに仕様を伝えるならUSDM](https://qiita.com/gataca27/items/4eb7aff7ee2bf11bce1d)」で説明しています。
:::

### 出典

- Birgitta Böckeler, [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)（martinfowler.com、2026-04-02）
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（Claude Code Docs）
- [What is spec-driven development?](https://vercel.com/i/spec-driven-development)（Vercel）

## 4. AIが自分で実行できる検証を渡す（ハーネス）

仕様があっても、AIが自分で確かめる手段がなければ、確かめるのは人になります。
合格か不合格かが返る検証を渡すと、AIは「作業 → 検証 → 修正」を自分で繰り返せます。

### やること

- 合格か不合格かが返る検証を用意し、**実行コマンドを `CLAUDE.md` に書く**
  - テスト、ビルドの終了コード、リンター、期待値（fixture）と出力を比べるスクリプト、スクリーンショットとデザインの比較など
- 「直った」とはどういう状態かを、プロンプトで先に伝える
- 報告には、**実行したコマンドと出力**（画面ならスクリーンショット）を**証拠**として付けさせる
- 例外を許さないルール（例：完了前に必ず型チェックを通す）は、`CLAUDE.md` ではなく**フック**で判定する
- 独自のリンターのエラーメッセージに、**直し方**を書いておく

### プロンプト例

完了の条件と証拠を指定する：

```text
ログイン後にトップページへ戻らない不具合を直して。
完了の条件は、`npm test -- auth` がすべて通ること。通るまで直して。
報告には、最後に実行したコマンドと出力の要約を書いて。
```

不具合なら、先に再現するテストを書かせる：

```text
src/auth/ のトークン更新で、期限切れ直後にログアウトされる。
まず、この不具合を再現する失敗するテストを書いて、失敗することを確かめて。
そのあとで直して、テストが通ることを確かめて。
```

### 補足

- Claude Code のドキュメントによると、合格か不合格かが返るものを渡せば、AIは「作業 → 検証 → 修正」のループを自分で回せ、人が見張らなくてもよくなります。リポジトリに検証の手段があるなら、`CLAUDE.md` に書く1行で最も役立つのは、その実行コマンドだとしています。
- ドキュメントは、検証を強制する方法として、プロンプトで頼む、`/goal` で完了条件を設定する、`Stop` フックで確かめる、書いていない人やAIに確かめさせる、を挙げています。
- `CLAUDE.md` のルールを守るかどうかは、最終的に Claude が判断します。「完了前に必ず型チェックする」のような行は、たいていは守られますが、毎回ではありません。強調を重ねても守られないなら、フックに移す合図です。
- OpenAI の記事では、独自のリンターのエラーメッセージに直し方を入れ、AIが読んで自分で直せるようにしています。
- テストが通っても、機能が動くとは限りません。ドキュメントは、テストや型チェックで見つからない問題のために、`/verify` で実際にアプリを動かして確かめることを勧めています。
- 検証のループをスキルにする方法は、Anthropic のブログにあります。毎回手作業で確かめていることが、ループにする候補です。
- フックで完了条件を確かめる例は、「[Claude Code のスキルとサブエージェントをどうつなぐか](https://qiita.com/gataca27/items/0f848fe6916eae5e7628)」の Gate パターンで説明しています。

### 出典

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（Claude Code Docs）
- Ryan Lopopolo, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)（OpenAI、2026-02-11）
- Delba de Oliveira, [Building verification loops in Claude Code with skills](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills)（Claude Blog、2026-07-22）

## 5. コードなら、仕様から期待値を決め、テストで確かめる

コードの検証の中心は、テストです。
ただし、間違った期待値のテストは、間違った動作でも通ります。
そのため、期待値をどこから決めるかが大事です。

### どの進め方でも必要なこと

AIにコードを書かせるとき、テストを先に書くか後で書くかにかかわらず、次の4つを守ります。

1. **期待値は、実装からではなく、仕様書・設計書から決める**
2. **期待値を、人がレビューする**
3. **合格か不合格かが返るテストで確かめる**（4章の検証）
4. **テストの削除・無効化・書き換え**でごまかしていないか、差分で確かめる

:::note info
言い換えると、**テストの期待値を決めることは、仕様を決めることです。** 期待値を書けないところは、仕様の穴です。
:::

進め方は、設計をいつ決めるかで選びます。

| 設計の決め方 | 進め方 |
|---|---|
| 書きながら、呼び出し方や構造を決めていく | A. TDD で、テストを1つずつ先に書く |
| 仕様書・設計書で、呼び出し方（インターフェース）まで先に決める | B. 設計書どおりに実装させ、テストは仕様書・設計書から別に作る |

### A. 設計を書きながら決める場合：TDD

#### TDDの考え方

TDD（テスト駆動開発）は、「テストを全部先に書いてから実装する方法」と思われることがあります。
TDD を広めた Kent Beck は、記事「Canon TDD」で、TDD の手順を次のように説明しています。

1. 確かめたい振る舞い（テストのシナリオ）を一覧にする
2. 一覧から**1つだけ**、実行できるテストにする
3. そのテストと、それまでのテストが通るようにコードを直す。途中で気づいたシナリオは一覧に足す
4. 必要なら、実装の構造を整える（リファクタリング）
5. 一覧が空になるまで 2 に戻る

この手順から、次のことが分かります。

- **最初にやるのは、振る舞いの分析です。** Beck は1の一覧づくりを "This is analysis, but behavioral analysis."（これは分析、振る舞いの分析だ）と書いています。基本のケース、タイムアウトしたとき、データがまだないとき、のように振る舞いのバリエーションを挙げ、既存の振る舞いを壊さないことも一覧に入れます。
- **テストを書くときに決めるのは、主に「どう呼び出すか」です。** 中をどう作るかは、テストが通ったあとの4で決めます。Beck は、呼び出し方の設計と実装の設計を混ぜないよう書いています。
- **期待値は、実装から写しません。** Beck は、実装が計算した値をテストの期待値にコピーすることを失敗に挙げています。期待値と実装を別々に考えて突き合わせることが、TDD の検証の価値の多くを生むからです。
- **テストを全部書いてから1つずつ通すのも、失敗です。** 最初のテストを通した時点で判断が変わると、先に書いたテストが手戻りになるからです。

Beck はほかにも、カバレッジを上げるためだけのアサーションのないテスト、テストを通すためにアサーションを消すこと、テストを通す作業とリファクタリングを混ぜることを、失敗に挙げています。

#### やること

1. 仕様書の受け入れ条件から、**テストの一覧**（振る舞いと期待値）を作らせる。テストのコードと実装は、まだ書かせない
2. 人が、一覧と期待値をレビューする
3. 一覧から1つ選んでテストを書かせ、**失敗すること**を確かめてから、それを通すのに必要なだけの実装を書かせる
4. 通ったら、必要に応じて構造を整えさせる。一覧が空になるまで 3 に戻る（Red → Green → Refactor）
5. 途中で増えたシナリオは、期待値を人が確かめてから進めさせる
6. **テストの削除・無効化・書き換え**がないか、差分で確かめる

#### プロンプト例

テストの一覧を作る：

```text
SPEC.md の受け入れ条件から、テストの一覧を TEST_LIST.md に書いて。テストのコードと実装は、まだ書かないで。
各項目には、確かめる振る舞い、入力、期待値、対応する受け入れ条件を書いて。
期待値を SPEC.md から決められない項目は、推測で埋めずに「仕様が未定」と書いて。
```

1つずつ進める：

```text
TEST_LIST.md から次のテストを1つ選んで書いて、実行して失敗することを確かめて。
そのあとで、それを通すのに必要なだけの実装を書いて、全テストを実行して。
既存のテストは変更しないで。テストが間違っていると思ったら、直さずに理由を報告して。
新しいシナリオに気づいたら、TEST_LIST.md に追加して、期待値を私が確かめるまで実装しないで。
```

#### 補足

- Beck は、AIエージェントでTDDを試した記事でも、次の指示を使っています。
  - plan.md（テストの一覧を書いたファイル。この章の TEST_LIST.md にあたる）の、まだ印の付いていない次のテストを書き、それを通すのに必要なだけのコードを書く
  - 常に Red → Green → Refactor の順に進める
  - テストは常に1つずつ書き、通してから構造を整える
  - 構造の変更と振る舞いの変更を、同じコミットに混ぜない
- 同じ記事で Beck は、コードを見て「次のテストでは、キーを逆順に追加して」のように次のテストを自分で提案し、AIがそのとおりにしたかを確かめていました。どのテストを書くかを、人が決めていた例です。
- Beck は、作業中に見張っていた兆候として、**テストを無効にしたり削除したりするごまかし**、同じことの繰り返し、頼んでいない機能の追加を挙げています。

### B. 設計を先に固める場合：テストは仕様書・設計書から別に作る

TDD でテストを書きながら決めていた「どう呼び出すか」を、設計書で先に決めておく進め方です。
この場合、テストを先に書く必要はありません。
ただし、テストを後から作るときは、**実装に引きずられた期待値**にならないようにします。

#### やること

1. 設計書どおりに実装させる
2. 仕様書・設計書から、**テストの一覧**（振る舞い・入力・期待値・対応する受け入れ条件）を作らせる。実装は読ませず、実装したのとは別のコンテキストで作らせる。実装の前に作ってもかまいません
3. 人が、一覧と期待値をレビューする
4. テストを書かせて実行させる。失敗したら、実装とテストのどちらが仕様書・設計書と違うかを報告させる。**テストを実装に合わせて直させない**
5. テストが失敗を見つけられるかを確かめる。たとえば、期待値をわざと変えたり、実装の一部をわざと壊したりして、テストが失敗するかを見る
6. **テストの削除・無効化・書き換え**がないか、差分で確かめる

#### プロンプト例

テストの一覧を作る（実装とは別のセッションやサブエージェントで）：

```text
SPEC.md と DESIGN.md から、テストの一覧を TEST_LIST.md に書いて。src/ の実装は読まないで。
各項目には、確かめる振る舞い、入力、期待値、対応する受け入れ条件を書いて。
期待値を SPEC.md と DESIGN.md から決められない項目は、推測で埋めずに「仕様が未定」と書いて。
```

テストを実行する：

```text
TEST_LIST.md のテストを書いて、実行して。
失敗したテストは、実装もテストも直さずに、どちらが SPEC.md・DESIGN.md と違うかを、根拠の箇所を付けて報告して。
```

### 補足

- テストがあると、受け入れ条件が、4章の「合格か不合格かが返る検証」になります。Claude Code のドキュメントは、人が見ていなくても作業を進められる条件に、「完了の定義があること（完了条件、仕様書、または通すべき失敗中のテスト）」を挙げています。先に書いた失敗中のテストは、完了の定義の1つです。
- Vercel の記事は、間違った仕様から作ったテストは間違った動作でも通るので、仕様もコードと同じくらい丁寧にレビューするよう勧めています。3章で仕様を、この章でテストの一覧を人がレビューするのは、このためです。
- 仕様がないままAIにテストと実装の両方を書かせると、同じAIの解釈から期待値と実装が作られます。実装を見ながら同じAIにテストを書かせても、同じことが起きます。Beck が失敗に挙げた「実装の値を期待値に写す」のと同じで、突き合わせの意味がなくなります。B でテストの一覧を別のコンテキストで作らせるのは、このためです。これは Beck の指摘をもとにした私の考えで、確かめた研究はありません。
- TDD では、テストを書いた直後に失敗することを確かめるので、何をしても通ってしまうテストに気づけます。B ではこの確認がないため、やることの5で補います。

### 出典

- Kent Beck, [Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd)（2023-12-11）
- Kent Beck, [Augmented Coding: Beyond the Vibes](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes)（2025-06-25）
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（Claude Code Docs）
- [What is spec-driven development?](https://vercel.com/i/spec-driven-development)（Vercel）

## 6. 人が読む前に、別のコンテキストのAIにレビューさせる

AIは、自分の書いたものの間違いに気づきにくいです（1章）。
同じ会話の中では、書いたときの考えに引きずられるためです。
そのため、会話を見ていない別のAIにレビューさせます。

### やること

- 書いたAIとは**別のコンテキスト**（サブエージェントや別のセッション）にレビューさせる
  - `/code-review` は、会話を見ていないサブエージェントで差分をレビューする
  - レビュー担当のエージェントを自作するなら、ツールを `Read, Grep, Glob` に限り、編集できないようにする
- **仕様書と照らして**レビューさせる
- 観点をしぼり、指摘を全部は直させない。ループを止める条件（指摘がなくなる、または何回まで）を決めておく

### プロンプト例

```text
サブエージェントで、今回の差分を SPEC.md と照らしてレビューして。
報告するのは、受け入れ条件を満たさない点と、テストのない異常系だけ。スタイルは指摘しないで。
指摘ごとに、ファイルと行、満たしていない受け入れ条件を書いて。
```

```text
レビューの指摘のうち、正しさに影響するものだけを直して、もう一度レビューさせて。
3回で指摘がなくならなければ、残った指摘を一覧にして止まって。
```

### 補足

- Claude Code のドキュメントは、会話を見ていないレビュアーは「コードを生み出した推論に引きずられない」と説明しています。同じ作業を別のサブエージェントに任せても答えはよくならないが、新しいレビュアーは役に立つ、とも書いています。
- 問題を探すよう頼まれたレビュアーは、**必ず何かを見つけます**。全部直すと、不要な抽象化や、起こりえないケースのテストが増えます。観点をしぼるのはこのためです。
- 生成するAIと評価するAIのループは、Anthropic の記事で「evaluator-optimizer」と呼ばれ、**評価の基準がはっきりしているとき**に特に効果があるとされています。仕様書と照らさせるのは、その基準を渡すためです。同じ記事は、システム全体の要求に合っているかを確かめるには、人のレビューが欠かせないとも書いています。
- AIのレビューは「推論によるセンサー」で、結果は毎回変わり、コストもかかります。機械で判定できるものは、先に4章の検証で落としておきます。

:::note info
**私の実践：レビューのループを自動で回す**
私が使っている [XDDPツール](https://github.com/tsuna44/XddpSettings) では、成果物ごとに、別のコンテキストのレビュー担当エージェントがレビューし、作成担当が直すループを回しています。
人は、そのループの後で読みます。
:::

### 出典

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（Claude Code Docs）
- Erik Schluntz, Barry Zhang, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)（Anthropic Engineering、2024-12-19）

## 7. 同じ間違いが2回起きたら、原因を上流に戻す

1〜6章は今回の作業の精度を上げる方法、この章は次回以降の精度を上げる方法です。
会話の中で注意しても、そのセッションが終わると残りません。そのため、同じ間違いが2回起きたら、原因に合った場所（仕様書・ナレッジ・指示書・リンターなど）を直します。

### やること

- 同じ間違いが繰り返されたら、会話で注意するだけで終わらせず、**原因に合った場所を直す**

  | 下流で見つかったこと | 戻す先 |
  |---|---|
  | 仕様があいまいだった、漏れていた | 仕様書 |
  | プロジェクト固有の事実（設計・用語・波及の関係）を知らなかった | ナレッジ |
  | 毎回守ってほしいルールを守らなかった | 常時読み込みの指示書（`CLAUDE.md` など） |
  | 何度書いてもルールが守られない、例外を許さない | フック、リンター、テスト |
  | 作業の手順を間違えた | スクリプト、スキル |

### プロンプト例

```text
さっきの間違い（<間違いの内容>）が次から起きないようにしたい。
原因を説明して、直す場所の候補を、SPEC.md・docs/ のナレッジ・CLAUDE.md・リンター・テストから提案して。
直すのは私が承認してから。
```

### 補足

- Böckeler は、同じ問題が何度も起きたらガイドとセンサーを改善し、再発しにくくすることを人の仕事としています。OpenAI の記事も、エージェントがつまずいたら「もっと頑張らせる」のではなく、足りないもの（ツール・ガードレール・ドキュメント）をリポジトリに戻す、と書いています。
- Claude Code のドキュメントは、`CLAUDE.md` に書くものとして「すでに2回注意したこと」を挙げています。
- 仕様書・設計書をAIへの入力にしている開発では、間違いだけでなく、**コードの変更も仕様書・設計書に戻します**。仕様書や設計書は、次の作業でAIが読む入力です。**コードと食い違った仕様書を読ませると、AIは古い前提で作業します。** 実装中やテスト中に仕様の変更が決まったら、コードと一緒に仕様書・設計書も直します。OpenAI の記事では、コードと食い違った古いドキュメントを探して修正のプルリクエストを出すエージェント（doc-gardening）を定期的に動かしています。
- 仕様書を作業のたびに使い捨てにする方法（spec-first）と、コードと一緒に保守し続ける方法（spec-anchored）の区別があると、Böckeler の別の記事や Piskala の論文が整理しています。ただし、仕様書をどう保守し続けるかは、多くの場合決まっていないと、Böckeler も Vercel の記事も書いています。

:::note info
**私の実践：コードの変更を仕様書に戻す**
私は、人がコードを直したときに、その差分を仕様書・設計書へ反映するスキルを、XDDPツールで使っています。
詳しくは、別の記事に書く予定です。
:::

### 出典

- Birgitta Böckeler, [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)（martinfowler.com、2026-04-02）
- Ryan Lopopolo, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)（OpenAI、2026-02-11）
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（Claude Code Docs）
- Birgitta Böckeler, [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)（martinfowler.com、2025-10-15）
- Deepak Babu Piskala, "Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants", [arXiv:2602.00180](https://arxiv.org/html/2602.00180v1)
- [What is spec-driven development?](https://vercel.com/i/spec-driven-development)（Vercel）

## 8. 人が判断しやすい形で回答させる

1〜7章は、精度を上げる仕組みです。
この章は、出てきた回答を**人が判断しやすくする**方法です。
AIの回答は叩き台で、最後は人が判断します。どこまでが事実で、どこからが推測かが分かれば、人は確かめる場所をしぼれます。

:::note warn
この章の方法は、**正答率を上げるためのものではありません。** 目的は、答えた内容に含まれる誤りを減らし、人がどこを確かめればよいかを分かりやすくすることです。
:::

### やること

- 分からないときは「分からない」と答えてよいと、はっきり伝える
- 根拠にする資料（コード、仕様書、文書）を先に渡し、その範囲で答えさせる
- 事実には出典（ファイルと行、URL、引用）を付けさせ、推測とは分けて書かせる
- 大事な回答は、新しいセッションで同じ質問を何回かして、答えがそろうかを見る
- AIが付ける自信度の数値は、そのまま信じない

### プロンプト例

```text
src/auth/ のトークン更新の仕組みを説明して。
コードで確かめたことには、ファイルと行を付けて。
確かめていないことは「推測：」と書いて、確かめる方法も書いて。
分からないことは「分からない」と書いて。推測で埋めないで。
```

毎回守らせたいなら、`CLAUDE.md` に書きます。私は次のように書いています。

```markdown
- 推測ではなく、事実に基づいた分析・レポートをする
- わからない時は推測ではなく、わからないと報告する
- ファイルから得た事実を述べるときは、ファイルパスと行番号を示すこと。確認していない場合は「確認していません」と明示すること
```

### 補足

- **分からないときに答えを控えるAIは、誤答が少なくなります。** OpenAI の記事は、正答数だけで採点する評価では「分かりません」より当て推量のほうが得点が上がるため、AIが推測で答えるようになる、と説明しています。記事が示す SimpleQA の結果（2つのモデルの比較）は次のとおりです。

  | | gpt-5-thinking-mini | OpenAI o4-mini |
  |---|---|---|
  | 答えなかった（保留） | 52% | 1% |
  | 正答 | 22% | 24% |
  | 誤答 | 26% | 75% |

  正答率はほぼ同じですが、答えを控えることが多い gpt-5-thinking-mini は、誤答率が3分の1ほどです。そのかわり、半分の質問には答えていません。
  これはモデルどうしの比較で、プロンプトで「分からないと答えてよい」と伝えたときの結果ではありません。プロンプトで伝える方法の根拠は、次の Anthropic のドキュメントです。
- Anthropic のドキュメントも、「分からない」と認めることを明示的に許可すると、誤った情報を大きく減らせる（"can drastically reduce false information"）としています。主張ごとに引用と出典を付けさせ、裏付けの引用が見つからない主張は取り下げさせる方法も挙げています。ただし、これらの方法でもハルシネーションはなくならないので、重要な情報は確かめるよう書いています。
- **根拠の資料を渡さずに「根拠を示して」と頼むと、逆効果になることがあります。** CIO 日本の記事は、入力に根拠がないのに根拠を求めると、AIは推測で空白を埋め、「誤った内容に説得力が付く」と指摘しています。
- **自信度の数値は過大になりやすく、間違いの見分けにも使いにくいです。**
  - Xiong らの論文では、AIが言葉で答える自信度は、ほとんどが80〜100%で、5の倍数に偏っていました。GPT-4 でも、自信度で正しい回答と間違った回答を見分けられた度合い（AUROC）は平均62.7%で、論文はランダムな推測（50%）に近いと書いています。
  - Sun らの論文では、調べた5つの LLM がすべて過信していて、自分の答えが正しい確率を20〜60%高く見積もっていました。さらに、LLM の回答を参考にした人は、正答率は上がったものの、**過信の度合いが2倍以上**になりました。AIの回答を人が判断するときに、とくに気をつけたい点です。
  - 一方、Tian らの論文は、RLHF（人の評価をもとにした追加の学習）で調整したモデルでは、言葉で答えさせた自信度のほうが、モデル内部の確率より実際の正答率に近いと報告しています。ただし、対象は短い事実の質問応答です。
  - Zhao らの論文は、モデルが間違えた答えにも高い自信度を付けることを確かめたうえでモデルの内部を調べ、自信度を押し上げる部分が、中〜後半の層に集まっていることを示しています。ただし、調べたのは 3B〜7B の小さなモデルです。
  - Xiong らと Tian らが調べたのは、GPT-4 など2023年ごろのモデルです。今のモデルで同じ結果になるかは、確認できていません。
- **同じ質問を何回かして答えがそろうかを見るほうが、間違いを見分けやすくなります。** Xiong らの論文では、複数の回答の一致度を使うと、自信度だけの場合より見分けの成績が上がりました（GSM8K、GPT-3.5 で AUROC 54.8% → 92.7%）。Anthropic のドキュメントも、同じプロンプトを何回か実行して比べ、食い違いがあればハルシネーションを疑う方法（Best-of-N verification）を挙げています。
- この章の方法は、AIの自己申告に頼ります。テストやビルドで確かめられるものは、4章・5章の検証で確かめます。

### 出典

- [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)（OpenAI、2025-09-05）
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)（Claude Docs）
- 石井大智, [LLMに「根拠」を求めるプロンプト設計：正確性を上げる現実的アプローチ](https://www.cio.com/article/4125280/)（CIO 日本、2026-02-10）
- Miao Xiong et al., "Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs", [arXiv:2306.13063](https://arxiv.org/abs/2306.13063), ICLR 2024
- Fengfei Sun et al., "Large Language Models are overconfident and amplify human bias", [arXiv:2505.02151](https://arxiv.org/abs/2505.02151)
- Katherine Tian et al., "Just Ask for Calibration: Strategies for Eliciting Calibrated Confidence Scores from Language Models Fine-Tuned with Human Feedback", [arXiv:2305.14975](https://arxiv.org/abs/2305.14975), EMNLP 2023
- Tianyi Zhao et al., "Wired for Overconfidence: A Mechanistic Perspective on Inflated Verbalized Confidence in LLMs", [arXiv:2604.01457](https://arxiv.org/abs/2604.01457), COLM 2026

## 9. よくある失敗

| 失敗 | 対策 |
|---|---|
| 「見直して」と頼むだけで、精度が上がると思っている | 機械による検証か、別のコンテキストのレビューを使う（1章・6章） |
| 「テストは全部通りました」という報告を信じる | 実行したコマンドと出力を、証拠として出させる（4章） |
| テストが通ったので、正しいと判断する | 仕様とテストを人がレビューし、テストの差分を確かめる（5章） |
| TDD で、テストを全部書いてから実装させる | テストの一覧を作り、1つずつテストにして通す（5章） |
| 実装を見ながら、同じAIにテストを書かせる | テストの一覧は、仕様書・設計書から別のコンテキストで作らせる（5章） |
| レビューの指摘を全部直させる | 観点をしぼり、正しさに影響する指摘だけを直させる（6章） |
| 守られないルールに、「IMPORTANT」などの強調を重ねる | フックやリンターで判定する（4章） |
| 同じ注意を、毎回会話でくり返す | 2回注意したら、原因に合った場所に書く（7章） |
| AIが付けた自信度が高いので、正しいと判断する | 出典を確かめる。大事な回答は、同じ質問を何回かして答えがそろうかを見る（8章） |

## チェックリスト

- [ ] 目的・受け入れ条件・対象外を書いた仕様書を、人がレビューしたか
- [ ] 受け入れ条件は、テスト・動作・ログなどで確かめられる形か
- [ ] テスト・ビルド・リンターの実行コマンドを `CLAUDE.md` に書いたか
- [ ] 例外を許さないルールを、フックやリンターで判定しているか
- [ ] 完了の報告に、実行したコマンドと出力が付いているか
- [ ] コードなら、テストの期待値を仕様書・設計書から決め、人がレビューしたか
- [ ] テストが失敗を見つけられることを確かめたか（TDD なら、書いた直後に失敗を確かめたか）
- [ ] テストの削除・無効化・書き換えがないか、差分を確かめたか
- [ ] 別のコンテキストのAIに、仕様書と照らしてレビューさせたか
- [ ] レビューの観点と、ループを止める条件を決めたか
- [ ] 2回起きた間違いを、上流に戻したか
- [ ] 回答の事実に出典が付いていて、推測と分けて書かれているか
- [ ] 最後に人が確認して確定させたか

## GitHub Copilot の場合

考え方は同じです。

- 検証の実行コマンドは、`.github/copilot-instructions.md` または `AGENTS.md` に書く
- レビュー担当は、カスタムエージェントとして分ける
- 完了条件の確認は、フックで行う

対応する機能は、「[GitHub Copilot のカスタム指示・スキル・AGENTS.md・カスタムエージェントの使い分け](https://qiita.com/gataca27/items/aa0b87bdf13e2219d6c1)」と、「[Claude Code のスキルとサブエージェントをどうつなぐか](https://qiita.com/gataca27/items/0f848fe6916eae5e7628)」の「GitHub Copilot の場合」で説明しています。

## 参考資料

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（Claude Code Docs）
- Delba de Oliveira, [Building verification loops in Claude Code with skills](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills)（Claude Blog、2026-07-22）
- Erik Schluntz, Barry Zhang, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)（Anthropic Engineering、2024-12-19）
- Birgitta Böckeler, [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)（martinfowler.com、2026-04-02）
- Birgitta Böckeler, [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)（martinfowler.com、2025-10-15）
- Ryan Lopopolo, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)（OpenAI、2026-02-11）
- Kent Beck, [Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd)（2023-12-11）
- Kent Beck, [Augmented Coding: Beyond the Vibes](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes)（2025-06-25）
- [What is spec-driven development?](https://vercel.com/i/spec-driven-development)（Vercel）
- Jie Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet", [arXiv:2310.01798](https://arxiv.org/abs/2310.01798), ICLR 2024
- Deepak Babu Piskala, "Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants", [arXiv:2602.00180](https://arxiv.org/html/2602.00180v1)
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)（Claude Docs）
- [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)（OpenAI、2025-09-05）
- Adam Tauman Kalai et al., "Why Language Models Hallucinate", [arXiv:2509.04664](https://arxiv.org/abs/2509.04664)
- Miao Xiong et al., "Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs", [arXiv:2306.13063](https://arxiv.org/abs/2306.13063), ICLR 2024
- Katherine Tian et al., "Just Ask for Calibration: Strategies for Eliciting Calibrated Confidence Scores from Language Models Fine-Tuned with Human Feedback", [arXiv:2305.14975](https://arxiv.org/abs/2305.14975), EMNLP 2023
- Fengfei Sun et al., "Large Language Models are overconfident and amplify human bias", [arXiv:2505.02151](https://arxiv.org/abs/2505.02151)
- Tianyi Zhao et al., "Wired for Overconfidence: A Mechanistic Perspective on Inflated Verbalized Confidence in LLMs", [arXiv:2604.01457](https://arxiv.org/abs/2604.01457), COLM 2026
- 石井大智, [LLMに「根拠」を求めるプロンプト設計：正確性を上げる現実的アプローチ](https://www.cio.com/article/4125280/)（CIO 日本、2026-02-10）

### 関連記事

- [開発手順や仕様をAIに渡す方法：決まった処理はスクリプト、手順はスキル、事実はナレッジ、何を作るかは仕様書](https://qiita.com/gataca27/items/87d54f106112d3a4a7d6)
- [AIと仕様を決め、AIに仕様を伝えるならUSDM](https://qiita.com/gataca27/items/4eb7aff7ee2bf11bce1d)
- [Claude Code のスキルとサブエージェントをどうつなぐか：Coordinator・Sequential・Gate・Parallel の4パターン](https://qiita.com/gataca27/items/0f848fe6916eae5e7628)
- [生成AIのコンテキストとトークンコストの仕組み](https://qiita.com/gataca27/items/0524aa71df7c9a62a2ea)
