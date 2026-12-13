---
title: AIの使い方診断：はい・いいえの問診で分かる、あなたの強さと強くなるための指針
tags:
  - 生成AI
  - AIエージェント
  - ClaudeCode
  - GitHubCopilot
  - プロンプトエンジニアリング
private: false
updated_at: '2026-12-13T13:19:23+09:00'
id: 751c1051f8aa840cd6da
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# AIの使い方診断：はい・いいえの問診で分かる、あなたの使い方の特徴

## はじめに

生成AI、うまく使えていますか？
はい・いいえの問診に答えるだけで、生成AIの使い方のタイプと今の強さ、強くなるための指針が分かる診断を作って見ました。
生成AIを活用するときにポイントって、誰も教えてくれないですよね。
ただ、何が最適なのかは、ケースバイケースだと思うので、一つの例として見ていただければと。

指針は、次の4社の公式ガイドをもとにしています（2026年12月に確認）。

- Anthropic（Claude、Claude Code）
- OpenAI（ChatGPT、Codex）
- Google（Gemini、Gemini CLI）
- GitHub（GitHub Copilot）

:::note info
診断名は、**使い方の癖**を表すものです。
:::

:::note warn
問診の項目と順番は、各社のガイドをもとに整理したものです。
各社が定めたものではありません。
各指針の「指針の根拠」を開くと、出典が見られます。
:::

## 問診の受け方

1. 問診票を選びます。
   - **チャットの問診票**：ChatGPT・Claude・Gemini などで、調べもの・文章作成・相談をする人
   - **開発の問診票**：Claude Code・GitHub Copilot・Codex などのAIエージェントに、コードを書かせる人
2. 上の質問から順に答えます。**いつもできていれば「はい」、ときどきなら「いいえ」** です。
   手順書やスキルを使っていないなど、**当てはまらない質問は「はい」** で進みます。
3. 「いいえ」で止まったところが、あなたの診断結果です。その指針を試します。

---

## チャットの問診票

```mermaid
flowchart TD
  S(["問診スタート"]) --> C1
  C1{"C1. 目的・背景・出力の形を<br>書いて頼んでいる？"}
  C1 -->|"はい"| C2
  C1 -->|"いいえ"| R1["ひとこと質問タイプ"]
  C2{"C2. 手元の資料や<br>ほしい出力の例を渡している？"}
  C2 -->|"はい"| C3
  C2 -->|"いいえ"| R2["口頭説明タイプ"]
  C3{"C3. 「分からなければ分からないと答えて」<br>と伝え、出典を付けさせている？"}
  C3 -->|"はい"| C4
  C3 -->|"いいえ"| R3["うのみタイプ"]
  C4{"C4. 大事な回答は、出典を開いて<br>確かめてから使っている？"}
  C4 -->|"はい"| OK(["異常なし"])
  C4 -->|"いいえ"| R4["出典スルータイプ"]
  click R1 href "#ひとこと質問タイプ"
  click R2 href "#口頭説明タイプ"
  click R3 href "#うのみタイプ"
  click R4 href "#出典スルータイプ"
  click OK href "#チャットで異常なしの人へ"
```

---

**▼ 診断結果**

### ひとこと質問タイプ

**メラ級**

呪文は唱えられるようになりました。
ただ、どの敵をねらうか言わないので、火の玉はあさっての方へ飛んでいきます。

**特徴**
- 「メールを書いて」と頼み、誰に何を伝えるメールかが伝わっていない
- 一般的で長い答えが返ってきて、読む気がなくなる

**より強くなるための指針**
AIは、あなたの状況を知りません。人に頼むときと同じく、**目的・背景・読み手・出力の形（長さ・形式・口調）** を書きます。
「分かりやすく」のようなあいまいな言葉は、「3行で」「表で」など具体的にします。

```text
生成AIを使ったことがない営業部の10人に、何ができるかを5分で説明したいです。
目的は、使ってみようと思ってもらうことです。
スライド3枚分の見出しと、各スライドの箇条書き3つを、専門用語を使わずに書いてください。
```

<details><summary>指針の根拠</summary>

- Anthropic："Think of Claude as a brilliant but new employee who lacks context on your norms and workflows."（[Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)）
- OpenAI："Be specific about the context, outcome, length, format, style, etc"（[Best practices for prompt engineering with the OpenAI API](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api)）
- Google："Write your prompt like you're talking with a person. Don't enter only keywords"（[Write better prompts](https://docs.cloud.google.com/gemini/docs/discover/write-prompts)）
- GitHub："Be specific about your requirements."（[Best practices for using GitHub Copilot](https://docs.github.com/en/copilot/get-started/best-practices)）

</details>

### 口頭説明タイプ

**メラミ級**

火力が上がってきました。
宝の地図を持っているのに、見せずに口で道を説明するので、仲間がときどき迷子になります。

**特徴**
- 手元に資料があるのに、自分の言葉で要約して渡す（途中で情報が抜ける）
- 「いつもの形式で」と書くが、形式を見せていない

**より強くなるための指針**
- **説明する代わりに、資料そのものを貼ります。**
- **ほしい出力の例を見せます。** 例は数個がよく、多すぎると例に引きずられます。
- 長い資料は、**資料を先に、質問を最後に**書きます。

```text
次の議事録を、<例>と同じ形でまとめてください。議事録にないことは書かないでください。

<議事録>（そのまま貼る）</議事録>

<例>
## 決まったこと
- 〇〇を△△にする（担当：佐藤、期限：12/20）
## 決まらなかったこと
- □□の予算（次回に持ち越し）
</例>
```

**もっと詳しく**
- 「[生成AIのコンテキストとトークンコストの仕組み](https://qiita.com/gataca27/items/0524aa71df7c9a62a2ea)」の5章（長い資料のどこに何を置くか）

<details><summary>指針の根拠</summary>

- Anthropic："If you already have the thing Claude needs, hand it over instead of describing it"（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）、"Include 3–5 examples for best results."、長い資料は先に、質問は最後に（[Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)「Long context prompting」）
- OpenAI："Show, and tell - the models respond better when shown specific format requirements."（[Best practices for prompt engineering with the OpenAI API](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api)）
- Google："We recommend to always include few-shot examples in your prompts."、例が多すぎると合わせすぎる（[Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies)「Optimal number of examples」）
- GitHub："Provide examples of things like input data, outputs, and implementations."（[Best practices for using GitHub Copilot](https://docs.github.com/en/copilot/get-started/best-practices)）

</details>

### うのみタイプ

**ベギラマ級**

強い呪文が使えます。
ただ、言われたことを疑わないので、宝箱がミミックでもうれしそうに開けてしまいます。

**特徴**
- もっともらしい答えを、そのまま信じる
- 存在しない論文やURLを、本物だと思って使う

**より強くなるための指針**
AIは、分からないときも答えを作ることがあります。次の2つを頼みます。

- **「分からなければ、分からないと答えて」と伝える**
- **事実に出典を付けさせ、推測と分けて書かせる**。資料を渡したときは引用させ、引用できない主張は書かせない

これは答えを判断しやすくする薬で、正しさを保証するものではありません。確かめるのは次の C4 です。

```text
分からないことは「分かりません」と書き、推測で埋めないでください。
事実には出典（URL か資料名）を付け、あなたの推測とは分けて書いてください。
```

**もっと詳しく**
- 「[生成AIの回答精度を上げるには](https://qiita.com/gataca27/items/7fc33785d46e09529307)」の8章

<details><summary>指針の根拠</summary>

- Anthropic："Explicitly give Claude permission to admit uncertainty. This technique can drastically reduce false information."、"If it can't find a quote, it must retract the claim."（[Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)）
- OpenAI：学習と評価が、推測することに報いている。"standard training and evaluation procedures reward guessing over acknowledging uncertainty."（[Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)）
- Google："Gemini can hallucinate and present inaccurate information as factual."（[Learn about responses from Gemini Apps](https://support.google.com/gemini/answer/16279220?hl=en)）

</details>

### 出典スルータイプ

**イオナズン級**

大技まで覚えました。
あとひと息です。地図はもらっているのに、開かずに進んでしまうのがおしいところ。

**特徴**
- 出典が付いているので安心して、リンクを開かない
- 「本当に合ってる？」と聞いて「合っています」と返ってきたので信じる

**より強くなるための指針**
- **出典は開いて、書いてあることを確かめます。** AIは、存在しないURLを作ることもあります。
- **大事な質問は、新しい会話で何回か聞き、答えがそろうかを見ます。** ばらつくなら疑います。
- **医療・法律・お金の判断は、専門家に確かめます。**

**もっと詳しく**
- 「[生成AIの回答精度を上げるには](https://qiita.com/gataca27/items/7fc33785d46e09529307)」の1章・8章

<details><summary>指針の根拠</summary>

- Anthropic："Inconsistencies across outputs could indicate hallucinations."、"Always validate critical information, especially for high-stakes decisions."（[Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)）
- Google："Hallucinations can also include fabricating links to web pages that don't exist and have never existed."（[Google Cloud with Gemini and responsible AI](https://docs.cloud.google.com/gemini/docs/discover/responsible-ai)）、医療・法律・金融の専門的な助言として頼らない（[Learn about responses from Gemini Apps](https://support.google.com/gemini/answer/16279220?hl=en)）
- GitHub："users should review the responses generated by GitHub Copilot Chat and verify that they match their expectations"（[Responsible use of GitHub Copilot Chat](https://docs.github.com/en/copilot/responsible-use/chat)）

</details>

### チャットで異常なしの人へ

**マダンテ級**

最強の呪文、マダンテまで覚えました。
下の「ほかによくある特徴」に当てはまるものがないか、確かめてみてください。
毎回同じ前提を書いているなら、カスタム指示などの機能に書いておけます（機能名はサービスごとに違います）。

### チャットの診断結果の一覧

| 問診 | 診断結果 | 級 | 特徴 | 指針の要点 |
|---|---|---|---|---|
| C1 | [ひとこと質問タイプ](#ひとこと質問タイプ) | メラ級 | 「〇〇について教えて」で済ませる | 目的・背景・出力の形を書く |
| C2 | [口頭説明タイプ](#口頭説明タイプ) | メラミ級 | 資料を自分の言葉で説明して渡す | 資料と例をそのまま渡す |
| C3 | [うのみタイプ](#うのみタイプ) | ベギラマ級 | もっともらしい答えを信じる | 「分からない」を許し、出典を付けさせる |
| C4 | [出典スルータイプ](#出典スルータイプ) | イオナズン級 | 出典は付けさせるが、開かない | 出典を開いて確かめる |
| | [異常なし](#チャットで異常なしの人へ) | マダンテ級 | 確かめてから使える | 下の「ほかによくある特徴」を確かめる |

### チャットのほかによくある特徴

| 特徴 | 指針 |
|---|---|
| 「〜しないで」とだけ書く | してほしいことを書く（「Markdown を使わないで」→「段落の文章で書いて」） |
| 指示の理由を書かない | 理由を書く。AIが理由から判断を広げられる |
| 「ステップバイステップで」をおまじないとして付ける | 付けるだけで良くなるとは考えない |
| 1つの会話で、関係のない話題を続ける | 話題が変わったら新しい会話にする |
| 大きな依頼を1回で頼む | 小さく分けて、1つずつ頼む |
| 1回目の答えで、あきらめる | 答えを見て、指示を足したり言い換えたりする |
| 計算をAIの答えだけで済ませる | コード実行や表計算で確かめる |
| 日本語だと英語の評判ほど良くないと感じる | 英語以外では性能が落ちることがある。確認を厚くする |

<details><summary>指針の根拠</summary>

- 「〜しないで」：OpenAI「Instead of just saying what not to do, say what to do instead」（[Help Center](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api)）、Anthropic "Tell Claude what to do instead of what not to do"（[Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)）
- 理由：Anthropic "Claude can generalize from the explanation."（同上）
- ステップバイステップ：Anthropic "ordinary prompt text rather than keywords"（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）、Google：Gemini 3 では推論の手順を答えに書かせる必要はふつうない（[Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies)）
- 新しい会話：GitHub "Start a new conversation or session when you begin a new task."（[Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering)）
- 分ける：Google "Instead of having many instructions in one prompt, create one prompt per instruction."（[Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies)）
- 言い換える：OpenAI「Iterative refinement」（[Prompt engineering best practices for ChatGPT](https://help.openai.com/en/articles/10032626-prompt-engineering-best-practices-for-chatgpt)）
- 計算：Google：計算にはコード実行を使う（[Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies)）
- 日本語：Google "Performance might be worse for non-English languages"（[Google Cloud with Gemini and responsible AI](https://docs.cloud.google.com/gemini/docs/discover/responsible-ai)）

</details>

---

## 開発の問診票

問診は3つの段階に分かれています。

```mermaid
flowchart LR
  P1["① 作業の前に渡す<br>依頼・指示書"] --> P2["② 作業の後に確かめる<br>検証・レビュー"] --> P3["③ くり返さない<br>運用"]
  P3 -. "見つかった問題を前に戻す" .-> P1
```

### ① 作業の前に渡す（依頼・指示書）

```mermaid
flowchart TD
  S(["問診スタート"]) --> D1
  D1{"D1. 仕様（目的・受け入れ条件・対象外）を<br>ファイルに書いて渡している？"}
  D1 -->|"はい"| D2
  D1 -->|"いいえ"| R1["口約束タイプ"]
  D2{"D2. 大きな作業は、計画を確かめてから<br>コードを書かせている？"}
  D2 -->|"はい"| D3
  D2 -->|"いいえ"| R2["いきなり実装タイプ"]
  D3{"D3. 常時読み込みの指示書を作り、<br>リポジトリを読んでも分からないことだけを<br>短く書いている？"}
  D3 -->|"はい"| D4
  D3 -->|"いいえ"| R3["指示書ほったらかしタイプ"]
  D4{"D4. 人向けの手順書は、AI向けに<br>書き直してから渡している？"}
  D4 -->|"はい"| D5
  D4 -->|"いいえ"| R4["手順書そのままタイプ"]
  D5{"D5. 作業の手順は、スキルに書いている？"}
  D5 -->|"はい"| D6
  D5 -->|"いいえ"| R5["案内だけタイプ"]
  D6{"D6. スキルは、工程ごと・作業の種類ごとに<br>しぼっている？"}
  D6 -->|"はい"| N(["② 作業の後に確かめるへ"])
  D6 -->|"いいえ"| R6["スキル増えすぎタイプ"]
  click R1 href "#口約束タイプ"
  click R2 href "#いきなり実装タイプ"
  click R3 href "#指示書ほったらかしタイプ"
  click R4 href "#手順書そのままタイプ"
  click R5 href "#案内だけタイプ"
  click R6 href "#スキル増えすぎタイプ"
  click N href "#②-作業の後に確かめる検証レビュー"
```

---

**▼ 診断結果**

#### 口約束タイプ

**ひのきのぼう級**

旅立ったばかりです。
行き先を口で伝えただけなので、仲間はとなりの村に着いています。

**特徴**
- 「ログイン画面のバグを直して」とだけ頼み、AIが別の場所を直す
- 会話で伝えた条件が、`/clear` や要約のあとに消えている

**より強くなるための指針**
- **目的・受け入れ条件・対象外**を書きます。受け入れ条件は「〇〇のとき△△が表示される」のように、確かめられる形にします。
- バグなら、**再現手順・エラー・関係するファイル**も書きます。
- 大きめの作業は `SPEC.md` などの**ファイル**にします。レビューでき、会話をリセットしても残ります。

```text
パスワードを空にして「ログイン」を押すと、画面が真っ白になります。
- 再現：/login → メールアドレスだけ入力 → 「ログイン」
- エラー：TypeError: Cannot read properties of undefined (reading 'length')
- ファイル：src/pages/Login.tsx
- 受け入れ条件：「パスワードを入力してください」と表示され、画面が真っ白にならない
- 対象外：デザインの変更
```

仕様が決まっていないときは、AIに質問させます。

```text
「パスワードを忘れた場合」の機能を追加したいです。
仕様書が書けるまで私に質問し、終わったら目的・受け入れ条件・対象外・未決事項を SPEC.md に書いてください。
```

**もっと詳しく**
- 「[生成AIの回答精度を上げるには](https://qiita.com/gataca27/items/7fc33785d46e09529307)」の3章
- 「[開発手順や仕様をAIに渡す方法](https://qiita.com/gataca27/items/87d54f106112d3a4a7d6)」の4章
- 「[AIに仕様を伝える方法](https://qiita.com/gataca27/items/4eb7aff7ee2bf11bce1d)」（仕様の書き方）

<details><summary>指針の根拠</summary>

- Anthropic："If you name the file, describe the symptom, and say what "fixed" looks like up front, you usually save yourself a round of corrections later."、"Interview me until you could write the spec, then write it to SPEC.md."（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）
- OpenAI："describe the result you need, how to verify it, and which decisions the model can make on its own."（[Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)）
- GitHub："describe the objective, acceptance criteria, and relevant files."（[Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering)）

</details>

#### いきなり実装タイプ

**こんぼう級**

作戦を立てずに、とりあえず殴りかかるスタイル。
ダンジョンの途中で、どこに向かっていたか分からなくなります。

**特徴**
- 大きな機能を一気に頼み、途中で方向がずれる
- 「提案して」と頼んだら変更された（またはその逆）

**より強くなるための指針**
- 大きな作業は、**計画を出させ、確かめてから**コードを書かせます。プランモードなどの機能も使えます。
- **変更してほしいのか、提案だけでよいのか**をはっきり書きます。

```text
SPEC.md を実装する計画を立ててください。まだコードは変えないでください。
変更するファイル、作業の順番（テストで確かめられる単位）、私に確認したいことを書いてください。
```

**もっと詳しく**
- 「[生成AIのコンテキストとトークンコストの仕組み](https://qiita.com/gataca27/items/0524aa71df7c9a62a2ea)」の6章（計画を立ててから実行する）

<details><summary>指針の根拠</summary>

- Anthropic："If you say "can you suggest some changes," Claude will sometimes provide suggestions rather than implementing them"（[Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)）
- OpenAI："ask the model to plan the work from start to finish, explain major tool calls before making them"（[Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)）
- GitHub："Agree on an approach with Copilot before any code is written."（[Best practices for using GitHub Copilot to work on tasks](https://docs.github.com/en/copilot/tutorials/coding-agent/get-the-best-results)）

</details>

**D3〜D6 の前に：指示書の使い分け**

指示書は、**いつ読まれるか**で使い分けます。

| 種類 | 書くもの | いつ読まれるか | ファイルの例 |
|---|---|---|---|
| 常時読み込みの指示書 | 毎回守るルール | 会話のたびに毎回 | `CLAUDE.md`、`AGENTS.md`、`.github/copilot-instructions.md` |
| スキル | 作業の手順 | 作業が合ったとき、または `/スキル名` で呼んだとき | `.claude/skills/<名前>/SKILL.md`、`.github/skills/<名前>/SKILL.md` |
| ナレッジ | 仕様・設計などの事実 | AIが必要だと判断したとき | `docs/` の Markdown |

#### 指示書ほったらかしタイプ

**どうのつるぎ級**

ぼうけんのしょがまっさらか、分厚すぎて肝心のページが見つからない状態です。

**特徴**
- 常時読み込みの指示書がなく、ビルドやテストのコマンドを毎回会話で伝えている
- 逆に、`CLAUDE.md` や `copilot-instructions.md` が数百行あり、大事なルールが守られない
- ディレクトリ構成や一般的なコーディングの心得まで書いている

**より強くなるための指針**
- **まだないなら作ります。**<br>まずはビルド・テスト・リンターのコマンドからです。Claude Code なら `/init` で下書きを作れます。
- **どの作業でも必要で、リポジトリを読んでも分からないこと**だけを書きます（コマンド、チームの決めごと、まぎらわしい箇所）。
- 目安は「**この1行は、README の誤字を直すときにも要る？**」。<br>要らなければ、スキルやナレッジに移します。

**もっと詳しく**
- 「[開発手順や仕様をAIに渡す方法](https://qiita.com/gataca27/items/87d54f106112d3a4a7d6)」の1章・3章
- 「[GitHub Copilot のカスタム指示・スキル・AGENTS.md・カスタムエージェントの使い分け](https://qiita.com/gataca27/items/aa0b87bdf13e2219d6c1)」の1章・2章

<details><summary>指針の根拠</summary>

- Anthropic："Only write down what Claude can't find by reading the repo, or what it would otherwise spend time rediscovering every session."（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）、"target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence."（[How Claude remembers your project](https://code.claude.com/docs/en/memory)）
- OpenAI："give Codex a map, not a 1,000-page instruction manual."、"Too much guidance becomes non-guidance."（[Harness engineering](https://openai.com/index/harness-engineering/)）
- GitHub：ほぼすべての作業に関係する指示はカスタム指示に、関連するときだけ要る詳しい指示はスキルに（[Adding agent skills for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)）

</details>

#### 手順書そのままタイプ

**てつのやり級**

町の人の話を、そのまま仲間に渡しています。
「北か南へ行け」と言われた仲間は、毎回ちがう方へ進みます。

**特徴**
- 社内Wikiの手順書を、そのまま貼る、またはそのまま `SKILL.md` にする
- どこで止まって人に確認すべきか、AIが判断できない
- 手順書の「AでもBでもよい」のところで、毎回違う方を選ぶ

**より強くなるための指針**
人向けの手順書は、AIから見ると**要らない内容が多く、必要な内容が足りません**。

- **削る**：一般的な知識の説明、画面操作の説明、改訂履歴。選択肢は1つに決める
- **足す**：手本にするコード、完了の条件、止まって人に確認すること

```text
次の人向けの手順書を、AIエージェント向けの SKILL.md に書き直す案を作ってください。<br>
ファイルはまだ作らないでください。
- 一般的な知識の説明、画面操作、改訂履歴は削る
- 「入力」「手順」「完了の条件」「止まって人に確認すること」の見出しで書く
- 選択肢が並ぶところと、手順書から読み取れないことは、私に質問する

<手順書>（貼る）</手順書>
```

**もっと詳しく**
- 「[開発手順や仕様をAIに渡す方法](https://qiita.com/gataca27/items/87d54f106112d3a4a7d6)」の2章
- 「[GitHub Copilot のカスタム指示・スキル・AGENTS.md・カスタムエージェントの使い分け](https://qiita.com/gataca27/items/aa0b87bdf13e2219d6c1)」の3章（人向けの手順書と SKILL.md の違い）

<details><summary>指針の根拠</summary>

- Anthropic："Default assumption: Claude is already very smart"、"Only add context Claude doesn't already have."（[Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)）
- Agent Skills："You don't need to explain what a PDF is, how HTTP works, or what a database migration does."、"Provide defaults, not menus"（[Agent Skills best practices](https://agentskills.io/skill-creation/best-practices)）
- OpenAI・Google・GitHub：人向けの手順書の書き直しについての記述は、確認できた範囲では見つかりませんでした

</details>

#### 案内だけタイプ

**はがねのつるぎ級**

「くわしくは酒場の掲示板を見よ」と伝えたのに、仲間は掲示板を見ずに出発します。

**特徴**
- `copilot-instructions.md` に「API を追加するときは `docs/procedures/add-api.md` を読むこと」と書いている
- なのに、AIが手順のファイルを読まずに作業を始める
- 結局、毎回「`add-api.md` を読んでから作業して」と会話で頼んでいる

**より強くなるための指針**
Markdown で書くこと自体は問題ありません。`SKILL.md` も Markdown です。<br>
違いは、**手順がいつ、どういう仕組みで読まれるか**です。

| | 指示書から案内する | スキルに書く |
|---|---|---|
| 毎回読まれるもの | 案内の1行 | スキルの `name` と `description` |
| 手順が読まれるとき | AIが案内に従うと判断したときだけ。リンクを書いても、中身が届くとは限らない | 依頼が `description` に合うと判断されたとき。**`/スキル名` で呼べば必ず読まれる** |
| スクリプトや補助ファイル | 置き場所の決まりはない | スキルのフォルダーにまとめ、本文から参照したものだけが読まれる |
| 向いているもの | 事実（ナレッジ）への案内 | 作業の手順 |

使い分けは次のとおりです。

- **手順**はスキルに書きます。<br>毎回同じ処理（ビルド、形式のチェックなど）は、先にスクリプトにします。
- **事実**はナレッジに置き、**いつ読むか**を書いて案内します（×「詳しくは `order-status.md` を参照」 ○「注文の状態を変える処理を書くときは `order-status.md` を読む」）。

変える前の `.github/copilot-instructions.md`：

```markdown
- TypeScript で書く。`any` は使わない。
- API を追加するときは docs/procedures/add-api.md を読み、その手順に従うこと。
```

変えた後は、2行目を消して `.github/skills/add-api/SKILL.md` に移します。

```markdown
---
name: add-api
description: REST API のエンドポイントを追加する。API の追加を頼まれたときに使う。
---

## 手順
1. src/api/users.ts を手本に、ルートとハンドラーを追加する
2. `pnpm gen:openapi` で OpenAPI の定義を作り直す
3. tests/api/ にテストを追加し、`pnpm test tests/api` を実行する

## 完了の条件
- テストとリンターが通り、実行したコマンドと出力を報告している

## 止まって人に確認すること
- 認証の要否が仕様書に書かれていないとき
- エラーコードを追加するとき（一覧は docs/knowledge/error-codes.md を読む）
```

ここで比べたのは GitHub Copilot と Claude Code のスキルです。
Codex と Gemini CLI のスキルは確認していません。

**もっと詳しく**
- 「[開発手順や仕様をAIに渡す方法](https://qiita.com/gataca27/items/87d54f106112d3a4a7d6)」の3章
- 「[GitHub Copilot のカスタム指示・スキル・AGENTS.md・カスタムエージェントの使い分け](https://qiita.com/gataca27/items/aa0b87bdf13e2219d6c1)」の1章・3章・6章

<details><summary>指針の根拠</summary>

- Anthropic："If an entry is a multi-step procedure or only matters for one part of the codebase, move it to a skill or a path-scoped rule instead."（[How Claude remembers your project](https://code.claude.com/docs/en/memory)）、"A long release procedure sitting in a skill doesn't weigh on your unrelated bug fix the way it would in `CLAUDE.md`."（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）
- GitHub：関連するときだけ要る詳しい指示はスキルに（[Adding agent skills for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)）
- VS Code：スキルは `name`・`description` → 本文 → 参照したファイルの3段階で読まれる（[Use Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)）。リンクは、中身がモデルに届くことを保証しない（[Use custom instructions in VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions)）

</details>

#### スキル増えすぎタイプ

**ほのおのつるぎ級**

強い剣を持っています。
ただ、ふくろの中が剣だらけで、仲間がちがう剣を抜いてしまいます。

**特徴**
- 「API追加」「API変更」「画面追加」……とスキルが数十個ある
- 似たスキルの中から、AIが別のものを選ぶ
- テストのやり方を変えたら、全部のスキルを直すことになった

**より強くなるための指針**
- 機能ごとの違いは、スキルではなく**仕様書**に書きます。
- スキルは**工程ごと**（仕様の確認、設計、実装、検証）を土台にし、専用のスキルは何度もする定型作業だけにします。

**もっと詳しく**
- 「[AIエージェントのスキルはどう分ける？](https://qiita.com/gataca27/items/aab5bcd6a413c9e3fd89)」の6章

<details><summary>指針の根拠</summary>

- スキルの数や分け方についての各社の記述は、確認できた範囲では見つかりませんでした。
- VS Code：スキルは検出されても、関連する依頼のたびに必ず選ばれるわけではない（[Use Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)）

</details>

### ② 作業の後に確かめる（検証・レビュー）

```mermaid
flowchart TD
  S(["① から"]) --> D7
  D7{"D7. テスト・ビルド・リンターを実行させ、<br>コマンドと出力を報告させている？"}
  D7 -->|"はい"| D8
  D7 -->|"いいえ"| R7["報告うのみタイプ"]
  D8{"D8. テストの期待値は仕様から決め、<br>テストの書き換えを確かめている？"}
  D8 -->|"はい"| D9
  D8 -->|"いいえ"| R8["テスト後追いタイプ"]
  D9{"D9. 例外を許さないルールは、<br>フック・リンター・権限で判定している？"}
  D9 -->|"はい"| D10
  D9 -->|"いいえ"| R9["IMPORTANT連打タイプ"]
  D10{"D10. 別の会話やサブエージェントで、<br>仕様と照らしてレビューさせている？"}
  D10 -->|"はい"| N(["③ くり返さないへ"])
  D10 -->|"いいえ"| R10["自己レビュータイプ"]
  click R7 href "#報告うのみタイプ"
  click R8 href "#テスト後追いタイプ"
  click R9 href "#important連打タイプ"
  click R10 href "#自己レビュータイプ"
  click N href "#③-くり返さない運用"
```

---

**▼ 診断結果**

#### 報告うのみタイプ

**ぬののふく級**

攻めはばっちり。守りはまだ布一枚です。
仲間の「敵は全部倒しました」を、確かめずに信じています。

**特徴**
- AIの「テストはすべて通りました」を、そのまま信じる
- AIが書いたコードを、毎回人が動かして確かめている（人がテストの代わり）

**より強くなるための指針**
- **合格か不合格かが返る検証**（テスト、ビルド、リンター）を渡します。コマンドは常時読み込みの指示書に書いておきます。
- **完了の報告に、実行したコマンドと出力を付けさせます。**
- **テストの削除・スキップ・期待値の書き換えは、しないよう頼みます。**

```text
終わったら npm run lint と npm test を実行し、コマンドと出力をそのまま報告に付けてください。
テストの削除・スキップ・期待値の書き換えはせず、必要なら理由を書いて私に確認してください。
```

**もっと詳しく**
- 「[生成AIの回答精度を上げるには](https://qiita.com/gataca27/items/7fc33785d46e09529307)」の4章

<details><summary>指針の根拠</summary>

- Anthropic："Give Claude something it can run that comes back pass or fail."、""All tests pass" on its own tells you very little"、検証がないと "In practice that makes you the test suite"（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）
- OpenAI："specify which tests to run."、"validate patches carefully since tools like `apply_patch` may return "Done" even on failure."（[Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)）
- GitHub："If Copilot is able to build, test and validate its changes in its own development environment, it is more likely to produce good pull requests"（[Best practices for using GitHub Copilot to work on tasks](https://docs.github.com/en/copilot/tutorials/coding-agent/get-the-best-results)）

</details>

#### テスト後追いタイプ

**かわのよろい級**

守りを固め始めました。
ただ、試験問題を受ける本人に作らせているので、いつも満点です。

**特徴**
- テストは通るのに、仕様と違う動きをしている
- 実装を見ながら、同じAIにテストを書かせている

**より強くなるための指針**
- **テストの期待値は仕様から決め、人がレビューします。**
- 後からテストを書かせるときは、**実装を見せずに、新しい会話で**仕様からテストの一覧を作らせます。
- 作業の後に、**テストの差分**を確かめます。

```text
（新しい会話で）SPEC.md の受け入れ条件から、テストケースの一覧を作ってください。
src/ は読まず、各テストがどの受け入れ条件を確かめるかを書いてください。
```

**もっと詳しく**
- 「[生成AIの回答精度を上げるには](https://qiita.com/gataca27/items/7fc33785d46e09529307)」の5章

<details><summary>指針の根拠</summary>

- GitHub："Before writing your function, use Copilot to write unit tests for the function."（[Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering)）
- Anthropic・OpenAI・Google：この記事で引用できる記述は確認できませんでした。考え方と出典は「もっと詳しく」の記事の5章にあります。

</details>

#### IMPORTANT連打タイプ

**くさりかたびら級**

「ぜったいに」「かならず」と、言葉の重ね着をしています。
重ねても、仲間はときどき忘れます。

**特徴**
- 守られないルールに「IMPORTANT」「必ず」を足していく
- 「このファイルは変えないこと」と書いたのに、ときどき変えられる

**より強くなるための指針**
指示書もスキルも、AIへの「お願い」です。**例外を許さないルールは、機械で判定します。**

| ルール | 判定のしかた |
|---|---|
| 書き方の決まり | リンター（エラーメッセージに直し方を書く） |
| 変えてはいけないファイル、実行してはいけないコマンド | 権限の設定（deny ルールなど） |
| 終わる前に必ずやること | フック（Claude Code の Stop フックなど） |

**もっと詳しく**
- 「[生成AIの回答精度を上げるには](https://qiita.com/gataca27/items/7fc33785d46e09529307)」の4章
- 「[Claude Code のスキルとサブエージェントをどうつなぐか](https://qiita.com/gataca27/items/0f848fe6916eae5e7628)」の5章（フックで完了条件を確かめる）・8章

<details><summary>指針の根拠</summary>

- Anthropic："If you keep adding emphasis to a `CLAUDE.md` line and Claude still misses it, that's a sign the line belongs in a hook."、"adding IMPORTANT probably won't fix it."（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）
- OpenAI："When documentation falls short, we promote the rule into code"（[Harness engineering](https://openai.com/index/harness-engineering/)）
- VS Code："Instructions guide the model. They don't guarantee compliance or replace tests, code review, or security controls."（[Use custom instructions in VS Code](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)）

</details>

#### 自己レビュータイプ

**はがねのよろい級**

かなり硬くなりました。
ただ、自分の装備を自分で鑑定して「問題なし」と言っています。

**特徴**
- 書いた会話のまま「見直して」と頼み、「問題ありません」が返ってくる
- レビューの指摘を全部直させて、要らない変更が増える
- AIがレビューしたので、人は読まずにマージする

**より強くなるための指針**
- **新しい会話・サブエージェント・`/review` など、別のコンテキストで**レビューさせます。
- **仕様と照らし、正しさに関わる指摘だけ**を出させます。「問題を探して」と頼まれると、AIは必ず何かを見つけます。
- **最後は、人がコードを理解してからマージします。**

```text
SPEC.md と git diff main を照らしてレビューしてください。
仕様を満たしていない点とバグになりうる点だけを、ファイル名・行番号付きで報告してください。スタイルの指摘は要りません。
```

**もっと詳しく**
- 「[生成AIの回答精度を上げるには](https://qiita.com/gataca27/items/7fc33785d46e09529307)」の6章

<details><summary>指針の根拠</summary>

- Anthropic："You get parallelism or a fresh pair of eyes out of it, but not a smarter answer."、"report gaps that affect correctness and skip style"、"A reviewer that's asked to find problems will always find *something*."（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）
- OpenAI："iterate in a loop until all agent reviewers are satisfied"（[Harness engineering](https://openai.com/index/harness-engineering/)）
- GitHub：Copilot のコードレビューは "should be supplemented with careful human code review."、"You should review all outputs generated by the agent thoroughly prior to merging."（[Responsible use of Copilot agents](https://docs.github.com/en/copilot/responsible-use/agents)）

</details>

### ③ くり返さない（運用）

```mermaid
flowchart TD
  S(["② から"]) --> D11
  D11{"D11. 関係のない作業に移るとき、<br>会話をリセットしている？"}
  D11 -->|"はい"| D12
  D11 -->|"いいえ"| R11["会話つぎたしタイプ"]
  D12{"D12. 同じ間違いが2回起きたら、<br>指示書・スキル・リンターなどに戻している？"}
  D12 -->|"はい"| OK(["異常なし"])
  D12 -->|"いいえ"| R12["同じ注意くり返しタイプ"]
  click R11 href "#会話つぎたしタイプ"
  click R12 href "#同じ注意くり返しタイプ"
  click OK href "#開発で異常なしの人へ"
```

---

**▼ 診断結果**

#### 会話つぎたしタイプ

**かわのたて級**

守りの最後の段階です。
1つの冒険で、ドラゴン退治もお使いも引っ越しも、まとめて済ませようとしています。

**特徴**
- 1つの会話で、バグ修正・別の機能・ドキュメント更新を続ける
- 捨てたはずの方針を、AIがまた使おうとする

**より強くなるための指針**
- **関係のない作業に移るときは、会話をリセットします**（`/clear`、新しいチャットなど）。
- 長い作業は、**計画と進み具合をファイルに残しながら**進めます。リセットしても続きができます。

**もっと詳しく**
- 「[生成AIのコンテキストとトークンコストの仕組み](https://qiita.com/gataca27/items/0524aa71df7c9a62a2ea)」の4章・6章

<details><summary>指針の根拠</summary>

- Anthropic："`/clear` between unrelated tasks. It costs nothing"（[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)）
- OpenAI："Context is a scarce resource."（[Harness engineering](https://openai.com/index/harness-engineering/)）
- GitHub："Start a new conversation or session when you begin a new task."（[Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering)）

</details>

#### 同じ注意くり返しタイプ

**てつのたて級**

あと一歩です。
仲間に同じ注意を毎回しているので、宿屋に泊まるたびに同じお説教が始まります。

**特徴**
- 「〇〇は使わないで」を、会話のたびに言っている
- 間違いを、その場で直させて終わりにしている

**より強くなるための指針**
2回起きたら、会話で注意するのをやめ、**原因に合った場所に書きます。**

| 原因 | 書く場所 |
|---|---|
| 依頼の条件が足りなかった | 仕様書（口約束タイプ） |
| 毎回守るルールを知らなかった | 常時読み込みの指示書（指示書ほったらかしタイプ） |
| 手順を知らなかった | スキルかスクリプト（案内だけタイプ） |
| 仕様・設計を知らなかった | ナレッジ（案内だけタイプ） |
| 知っていたのに守らなかった | フック・リンター・権限（IMPORTANT連打タイプ） |

```text
「テストを実行してから報告して」と2回注意しました。同じことが起きないよう、
仕様書・指示書・スキル・ナレッジ・フックのどれに何を書くべきかを提案してください。ファイルはまだ変えないでください。
```

**もっと詳しく**
- 「[生成AIの回答精度を上げるには](https://qiita.com/gataca27/items/7fc33785d46e09529307)」の7章
- 「[開発手順や仕様をAIに渡す方法](https://qiita.com/gataca27/items/87d54f106112d3a4a7d6)」の5章（指示書を育てる手順）

<details><summary>指針の根拠</summary>

- OpenAI："what capability is missing, and how do we make it both legible and enforceable for the agent?"（[Harness engineering](https://openai.com/index/harness-engineering/)）
- Google："Instead of repeating instructions in every prompt, you can define them once in a context file."（[Provide Context with GEMINI.md Files](https://google-gemini.github.io/gemini-cli/docs/cli/gemini-md.html)）
- GitHub："Keep durable guidance in repository, path-specific, or agent instruction files."（[Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering)）

</details>

### 開発で異常なしの人へ

**ロトの装備一式級**

伝説の装備がそろいました。
念のため、2つだけ確かめてください。

- 最後に人が確認して、確定させているか
- AIに任せない作業を決めているか。<br>GitHub は、セキュリティ・個人情報・認証に関わる作業や、要求があいまいな作業を、Copilot のクラウドエージェントに任せないよう勧めています（[Best practices for using GitHub Copilot to work on tasks](https://docs.github.com/en/copilot/tutorials/coding-agent/get-the-best-results)）。<br>見分け方は「[生成AIに任せてよい作業の見分け方](https://qiita.com/gataca27/items/5775630369563a078f37)」で説明しています。

### 開発の診断結果の一覧

| 段階 | 問診 | 診断結果 | 級 | 指針の要点 |
|---|---|---|---|---|
| ① 作業の前に渡す | D1 | [口約束タイプ](#口約束タイプ) | ひのきのぼう級 | 仕様をファイルにして渡す |
| | D2 | [いきなり実装タイプ](#いきなり実装タイプ) | こんぼう級 | 計画を確かめてから書かせる |
| | D3 | [指示書ほったらかしタイプ](#指示書ほったらかしタイプ) | どうのつるぎ級 | 作り、リポジトリで分からないことだけ書く |
| | D4 | [手順書そのままタイプ](#手順書そのままタイプ) | てつのやり級 | 削って、足して、AI向けに書き直す |
| | D5 | [案内だけタイプ](#案内だけタイプ) | はがねのつるぎ級 | 手順はスキルに書く |
| | D6 | [スキル増えすぎタイプ](#スキル増えすぎタイプ) | ほのおのつるぎ級 | 工程ごとのスキルを土台にする |
| ② 作業の後に確かめる | D7 | [報告うのみタイプ](#報告うのみタイプ) | ぬののふく級 | コマンドと出力を証拠に出させる |
| | D8 | [テスト後追いタイプ](#テスト後追いタイプ) | かわのよろい級 | 期待値は仕様から決める |
| | D9 | [IMPORTANT連打タイプ](#important連打タイプ) | くさりかたびら級 | 機械で判定する |
| | D10 | [自己レビュータイプ](#自己レビュータイプ) | はがねのよろい級 | 別のコンテキストでレビューさせる |
| ③ くり返さない | D11 | [会話つぎたしタイプ](#会話つぎたしタイプ) | かわのたて級 | 作業の切れ目でリセットする |
| | D12 | [同じ注意くり返しタイプ](#同じ注意くり返しタイプ) | てつのたて級 | 原因に合った場所に書く |
| | | [異常なし](#開発で異常なしの人へ) | ロトの装備一式級 | 最後の確認を人がしているか確かめる |

---

## まとめ

- **チャット**：具体的に頼む → 材料を渡す → 出典を付けさせる → 確かめてから使う。
- **開発**：① 作業の前に渡す → ② 作業の後に確かめる → ③ くり返さない。手順はスキル、事実はナレッジ、毎回守るルールは常時読み込みの指示書、例外を許さないルールはフックやリンターに置きます。
- **どのタイプでも、目的や仕様を決めるのは人です。**
- **AIに案を出させても、どれにするかは人が決めます。**
- **どのタイプでも、最後に確かめて確定させるのは人です。**

## 参考資料

2026年12月に内容を確認しました。Anthropic の「How Claude remembers your project」「Skill authoring best practices」、VS Code、agentskills.io の資料は、関連記事を書いたときに確認したものです。

**Anthropic**
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [How Claude remembers your project](https://code.claude.com/docs/en/memory)
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

**OpenAI**
- [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)
- [Best practices for prompt engineering with the OpenAI API](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api)
- [Prompt engineering best practices for ChatGPT](https://help.openai.com/en/articles/10032626-prompt-engineering-best-practices-for-chatgpt)
- [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)（2025-09-05）
- Ryan Lopopolo, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)（2026-02-11）

**Google**
- [Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies)
- [Write better prompts](https://docs.cloud.google.com/gemini/docs/discover/write-prompts)
- [Google Cloud with Gemini and responsible AI](https://docs.cloud.google.com/gemini/docs/discover/responsible-ai)
- [Learn about responses from Gemini Apps](https://support.google.com/gemini/answer/16279220?hl=en)
- [Provide Context with GEMINI.md Files](https://google-gemini.github.io/gemini-cli/docs/cli/gemini-md.html)

**GitHub・VS Code**
- [Best practices for using GitHub Copilot](https://docs.github.com/en/copilot/get-started/best-practices)
- [Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering)
- [Best practices for using GitHub Copilot to work on tasks](https://docs.github.com/en/copilot/tutorials/coding-agent/get-the-best-results)
- [Adding agent skills for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Responsible use of GitHub Copilot Chat](https://docs.github.com/en/copilot/responsible-use/chat)
- [Responsible use of Copilot agents](https://docs.github.com/en/copilot/responsible-use/agents)
- [Use Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [Use custom instructions in VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

**Agent Skills**
- [Agent Skills best practices](https://agentskills.io/skill-creation/best-practices)

### 関連記事

- [生成AIの回答精度を上げるには：AIの出来に頼らず、仕様・検証・レビューの仕組みで上げる](https://qiita.com/gataca27/items/7fc33785d46e09529307)
- [開発手順や仕様をAIに渡す方法：決まった処理はスクリプト、手順はスキル、事実はナレッジ、何を作るかは仕様](https://qiita.com/gataca27/items/87d54f106112d3a4a7d6)
- [AIエージェントのスキルはどう分ける？工程ごとの汎用スキルと、作業ごとの定型スキル](https://qiita.com/gataca27/items/aab5bcd6a413c9e3fd89)
- [GitHub Copilot のカスタム指示・スキル・AGENTS.md・カスタムエージェントの使い分け（VS Code / Copilot CLI）](https://qiita.com/gataca27/items/aa0b87bdf13e2219d6c1)
- [AIに仕様を伝える方法：Markdownで書く仕様駆動開発と、要求・理由・仕様を分けるUSDM](https://qiita.com/gataca27/items/4eb7aff7ee2bf11bce1d)
- [Claude Code のスキルとサブエージェントをどうつなぐか：Coordinator・Sequential・Gate・Parallel の4パターン](https://qiita.com/gataca27/items/0f848fe6916eae5e7628)
- [生成AIのコンテキストとトークンコストの仕組み](https://qiita.com/gataca27/items/0524aa71df7c9a62a2ea)
- [生成AIに任せてよい作業の見分け方 ― 4つの条件で判断する](https://qiita.com/gataca27/items/5775630369563a078f37)
