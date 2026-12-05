---
title: 生成AIに関する記事のリンク集
tags:
  - 生成AI
private: false
updated_at: '2026-12-06T00:39:59+09:00'
id: ddc8e4fb74c002cf5077
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
# 概要
生成AIに関する記事で「おお。そうなのね」とか、「勉強になります」ということがいろいろあります。
社内で生成AI推進係的なことをやっていると、「あの話、どの記事だったっけな」と、思うことがあり、個人的な都合でリンク集が欲しかったので作成してみました。
内容理解して自分なりの解釈で整理したり、分類とか構成を変えていこうかと思っております。

モットーは「先人にならえ！」ということで。

:::note info
先人の記事に学びながら、私自身も AIエージェントの指示書・スキル・仕様書・連携・コンテキストについて記事を書いています。要点は「[【まとめ】AIエージェントに開発を任せるための7記事のエッセンス](https://qiita.com/gataca27/items/3a298cbb9290316d27e5)」にまとめました。
:::

# 環境構築

まずはこの設定をしてから使っています。

- **[【コピペOK】AIエージェントで良いコードを書く！誰でも使える品質向上ルールの設定方法](https://qiita.com/tomada/items/df5d3e0f611860bc2740)**  
  AI駆動開発のための基本的な品質向上ルール。そのままコピペで使える実装。

- **[【コピペOK】迷子にならない「最小のCLAUDE.md」設計図。書きすぎない技術とテンプレート（Rules編）](https://note.com/modelp/n/n09cfe4a7b9d0?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  CLAUDE.mdはシンプルに。最小限の設定で最大効果を引き出すテンプレート。

- **[GitHub Copilotを使っている人は全員"copilot-instructions.md"を作成してください](https://qiita.com/TooMe/items/873540da84567733d16b)**  
  GitHub Copilot利用者必読。copilot-instructions.mdの重要性と作成方法。

- **[AI に自分の回答を疑わせる `/criticalthink` コマンドを作ってみた](https://aba.hatenablog.com/entry/2025/10/08/201243)**  
  AIに批判的思考を促すカスタムコマンド実装例。

- **[無料で自分のPCで動かせるローカルAIモデルがわかる「LLM Checker](https://gigazine.net/news/20260606-llm-checker/)**

- **[ChatGPTを“おだて役”から“辛口参謀”に変える！ SNSで話題の「神プロンプト」10選](https://www.smartwatchlife.jp/59850/)**

- **[【入門記事】ClaudeCodeの中級者になりたい人は集合してください](https://qiita.com/K5K/items/72cc4282819ace823524?mc_cid=efbfc7b0b9&mc_eid=76fb3147c5)**

- **[簡単コピペでClaude Codeに144種類のエージェントチームを作成 ── agency-agentsという40Kスター超のAIエージェント集を使いこなす](https://qiita.com/nogataka/items/5b5747f619e6eb745436?mc_cid=efbfc7b0b9&mc_eid=76fb3147c5)**
  
- **[「エフォートは高いほど賢い」は半分ウソ――Claudeの5段階の違いと、公式が勧める使い分け](https://note.com/si_mosu/n/n8d17ed0aaba7?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  エフォートは賢さではなくトークン量の目安。公式ドキュメントと論文をもとに、Claude Code・アプリ・APIでの設定方法と使い分けを整理。

## スラッシュコマンドやSkillsなどの作り方

- **[【GitHub Copilot講座】スラッシュコマンドを使ってみよう](https://pikawaka.com/curriculums/github-copilot/how-to-use-slash-commands-github-copilot)**  
  GitHub Copilotのスラッシュコマンド基礎講座。

- **[カスタムインストラクションの一歩先！GitHub Copilot への指示を分割管理しよう](https://zenn.dev/microsoft/articles/ghcp-reusable-prompt-files)**  
  プロンプトファイルで指示を分割管理し、可読性と保守性を向上。  
  ※2026年12月時点：VS Code のプロンプトファイル（`.prompt.md`）は Local ハーネスでだけ動き、Local ハーネスは2027年2月に廃止予定です。新しく作るならスキル（`SKILL.md`）にしましょう（[Prompt files - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/prompt-files)）。

- **[Claude Code Agent Skills 入門](https://blog.serverworks.co.jp/claude-code-agent-skills-guide)**  
  Claude CodeのSkills機能の基本的な使い方と実装方法。

- **[Claude Codeの性能を引き出すワークフロー設計](https://tech.bm-sms.co.jp/entry/2026/02/04/110000)**  
  Claude Codeの能力を最大化するワークフロー設計のベストプラクティス。

- **[100行のCLAUDE.mdより35行が効く理由 — 公式仕様で解く設定の最適化](https://qiita.com/nogataka/items/d6c83ea50b82e1c2602c?utm_source=Qiita+ニュース&utm_campaign=2144fc9d6d-Qiita_newsletter_717_04_08_2026&utm_medium=email&utm_term=0_e44feaa081-2144fc9d6d-49320521&mc_cid=2144fc9d6d&mc_eid=59282b3dc9)**  
  Claude Code で LLM に、守ってほしいことを CLAUDE.md のどこにどうやって記述すると良いか？や、Conditional Rules との書き分けがわかる。

# プロンプト

- [ChatGPTの能力を“最大化”するプロンプト設計術10選：誰でも回答品質を劇的に引き上げられる理由](https://www.smartwatchlife.jp/60201/)

- [なぜプロンプトエンジニアリングは「今でも」不可欠なスキルなのか](https://forbesjapan.com/articles/detail/83156)

- [GitHub Copilotエージェントで学ぶ、新しいプログラミングの思考法：AIを使いこなす「指示力」とは？](https://note.com/miyuki_engineer/n/n17c7e8b2afc2?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- [AIに「最高の仕事」をさせる！プロンプト作成のすごい技術（2025年最新版）](https://note.com/edwardcyber/n/n25a61a4192c2?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)  
  ※2026年12月時点：推論（thinking）を備えた最新モデルでは、「ステップバイステップで考えて」という指示は不要なことが多いです。浅いと感じたら、プロンプトで工夫するより effort（推論の深さ）の設定を上げることが勧められています（[Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)、[OpenAI](https://developers.openai.com/api/docs/guides/reasoning-best-practices)）。構造化・お手本・出力形式の指定は今も有効です。

- [AIを味方につけるためのスキルマップ〜 "全部できる"より、"AIに任せる力"を持とう 〜](https://note.com/bipsolution77/n/n4a13a2acc567?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- [GitHub Copilotエージェントで学ぶ、新しいプログラミングの思考法：AIを使いこなす「指示力」とは？](https://note.com/miyuki_engineer/n/n17c7e8b2afc2?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- [【悪用厳禁】ChatGPTに「神プロンプト」を書かせる秘密の呪文](https://note.com/ronaffi/n/n503c38e843a6?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- [GitHub Copilot Agent モードで毎回打ってるプロンプトを楽に入力したい…！！！](https://zenn.dev/microsoft/articles/github-copilot-agent-prompts-template)  
  ※2026年12月時点：VS Code のプロンプトファイル（`.prompt.md`）は Local ハーネスでだけ動き、Local ハーネスは2027年2月に廃止予定です。新しく作るならスキル（`SKILL.md`）にしましょう（[Prompt files - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/prompt-files)）。

- [プロンプトエンジニアリングfor Github Copilot](https://qiita.com/hokutoh/items/4a5447833721fe8390d9)

- [GitHub Copilot: 毎回指示しているのをプロンプトファイル化する方法。これで毎回コマンド入力１回だけで実行・完結できるようにする。](https://qiita.com/masakinihirota/items/7c9691507efb46fa43a0)  
  ※2026年12月時点：VS Code のプロンプトファイル（`.prompt.md`）は Local ハーネスでだけ動き、Local ハーネスは2027年2月に廃止予定です。新しく作るならスキル（`SKILL.md`）にしましょう（[Prompt files - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/prompt-files)）。

- [プロンプト力なんて新しくない](https://note.com/kingcony/n/n27c04a47b17e?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- [なぜAIは「期待通り」に動いてくれないのか？‐プロンプトの書き方の前に押さえるべき構造と設計‐](https://note.com/taniguchi_newh/n/n5f9806f1461c?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- [あなたのAIは、なぜ思いどおりに動かないのか？――エンジニアと普通の人を分ける「言語化の壁」](https://note.com/si_mosu/n/nf884995369c2?rt=email&sub_rt=daily_report_followee_notes_card_1&position=1)

- [「人に任せると質が落ちる」と嘆く40代へ。AIに「誰がやっても同じ結果になるマニュアル」を作らせる。【コピペOK】](https://note.com/40challenge_/n/nc9b57dfbe541?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- [南陽市の一発OK!! 市民も使える！生成AI活用実例集（プロンプト集）](http://www.city.nanyo.yamagata.jp/dxchosei/5793#MENU6)

- [プロンプトに「原則」があると気づくまで3ヶ月かかった話](https://note.com/furebito/n/nfcd7d04a482b?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news) 
-  **[「あなたはプロの編集者です」と書いてもAIは賢くならない――2410問で判明した本当の使い方](https://note.com/si_mosu/n/n26afc6188896?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**

- [プロンプトを手で書くのは、もう時代遅れ。AIがAIを作る「ダイナミックワークフロー」の話](https://note.com/novel_lotus3651/n/n8b4ce1d64ed6?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- **[AI感を消す文章の書き方｜スタイルガイドと編集チェックリスト](https://colet-lab.jp/column/ai-system/ai-writing-guidelines-tone-and-manner/)**  
  「AI感」は、読者像・語り手・評価軸が決まっていないことから生まれる。スタイルガイドを作ってAIに毎回渡し、下書きは人が手で崩す、という進め方。

# skills

- **[【最新版】GitHub Copilotを使っている人は全員"SKILL.md"も導入してください](https://qiita.com/TooMe/items/230a730ce0387c77e822?utm_source=Qiita+ニュース&utm_campaign=12ae5c44dc-Qiita_newsletter_710_02_18_2026&utm_medium=email&utm_term=0_e44feaa081-12ae5c44dc-49320521&mc_cid=12ae5c44dc&mc_eid=59282b3dc9)**  
  GitHub Copilot利用者向け。SKILL.mdの必要性と実装方法を解説。

- **[Anthropic公式「スキル構築ガイド」を読み解く──Claude Codeの真の拡張はここにある](https://qiita.com/nogataka/items/cace9602e4eaea995cc9?utm_source=Qiita+ニュース&utm_campaign=18860aa62e-Qiita_newsletter_711_02_25_2026&utm_medium=email&utm_term=0_e44feaa081-18860aa62e-49320521&mc_cid=18860aa62e&mc_eid=59282b3dc9)**  
  Anthropic公式ガイドに基づくSkill構築。Claude Code拡張の本質的なアプローチ。

- **[モノレポでClaude Codeのスキルをチームごとに出し分けたい ― direnvと環境変数で30行で解決した話](https://blog.wh-plus.co.jp/entry/managing-claude-code-skills-per-team-in-monorepo)**  
  チーム別にSkillを使い分ける実装方法。シンプルながら実用的なソリューション。

- **[Claude Codeで開発を全自動化する - Orchestrator型Skillの設計と実践](https://dev.henry.jp/entry/claude-code-orchestrator)**  
  複数Skillを統合するOrchestrator型Skillで開発を全自動化する方法。

- **[生成AIが書いたドキュメントを読みたくない](https://qiita.com/take-yoda/items/e5d9ce6618523af1ffc5)**  
  AIが書くDesign docが読みにくい4つの癖（網羅と重要度を区別しない、結論が最後に来る、テンプレの見出しを律儀に埋める、自明な項目にも両論併記する）と、Skillで「何を書かないか」を指定して284行を41行に縮めた例。

# Agent

- **[Anthropicが教える"AIエージェントの正しい作り方"——5つのパターンを図解してみた](https://note.com/bright_jacana710/n/n56ceabf9ccb8?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  Anthropic公式の推奨するエージェント設計パターン。図解で理解しやすい。

- **[【2026年2月】AIエージェントのフレームワーク、いつ使う？どれを使う？LangChain？Claude Agent SDK？](https://blog.generative-agents.co.jp/entry/2026/02/05/181845)**  
  複数のエージェントフレームワークを比較。プロジェクトに応じた選択基準。

- **[なぜ AI エージェントを使った開発はすぐカオスになるのか - コンテキスト汚染を防ぐ「保証駆動開発」という考え方 #PERSOL CAREER Advent Calendar2025](https://techtekt.persol-career.co.jp/entry/tech/251209_02)**  
  エージェント開発が失敗する根本原因。保証駆動開発での解決方法。

- **[AI に作業を渡す指示書の型｜手順・対象・完了条件、禁止を先に。1 日 29 回渡して分かった失敗 3 つ](https://note.com/sin_lifeupdate/n/n5e003a7ff6a9?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  会話する本体と作業役のClaudeを分け、指示書（手順・対象・完了条件・禁止事項）で作業を渡す実践報告。失敗例3つ付き。

# コンテキストエンジニアリング

- **[安易なコンテキスト管理は逆効果](https://qiita.com/s-age/items/23034f1b4533796af08f)**  
  多くのコンテキストが必ずしも良い結果をもたらさない。逆効果になる危険性も解説。

- **[AIを真のチームメイトにするコンテキストエンジニアリング](https://kakehashi-dev.hatenablog.com/entry/2026/01/06/110000)**  
  AIと人間が効果的に協働するためのコンテキスト設計アプローチ。

- **[LLMは頭が良いのに、なぜ大きな仕事を任せると失敗するのか、についての科学的解説](https://note.com/drnaoto/n/n22a82d505cfd)**  
  LLMが複雑なタスクで失敗する科学的メカニズム。

- **[AIの裏側にある「遅効性の毒」：コンテキスト汚染のメカニズム](https://qiita.com/s-age/items/7c902b5eeaed453f0fb3)**  
  不適切なコンテキストが与える長期的な悪影響を詳細解説。

- **[コンテキストウィンドウの罠｜LLMの構造的弱点「Lost in the Middle」と「Context Rot」を整理する](https://qiita.com/ktdatascience/items/c134a55e2246a52a34b7)**

- **[ナレッジグラフでClaude Codeのトークン消費を最大49倍削減する方法](https://qiita.com/nogataka/items/d63c09cb6226913e806d)**

- **[あなたはAIを「疲弊させている」かもしれない　「トークン死」を防ぐコスト管理術](https://www.itmedia.co.jp/business/articles/2607/10/news023.html)**

# RAG
- [【超図解】RAGを「9人の社員がいる普通のオフィス」に例えたら、技術書を100冊読むより構造が理解できた話。——エンジニアの専門用語が"翻訳"できる「脳内地図」【第1章：全体像編】](https://note.com/sinyss/n/n335bfd700bb9?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

# XDDP
- [USDM要求仕様書をMarkdownで書いてExcelを生成するツール「md2usdm」を作った](https://zenn.dev/tasuku/articles/970f5919bf8943)

# 生成AIの安全性確保
- **[ハーネスエンジニアリングとは一体何なのか。](https://newspicks.com/news/16607103/body/)**  
「ハーネスエンジニアリング」と言っている人に、「どこの層のことを指してらっしゃいますか？」と、言いたくなっちゃいました。

- **[クソバズワード「ハーネスエンジニアリング」と向き合う](https://qiita.com/retore/items/3688cf515c14f7471ed4?utm_source=Qiita+ニュース&utm_campaign=005d991fbf-Qiita_newsletter_720_04_29_2026&utm_medium=email&utm_term=0_e44feaa081-005d991fbf-44971746&mc_cid=005d991fbf&mc_eid=76fb3147c5)**  

- **[AIの安定出力に欠かせない？今注目「ハーネスエンジニアリング」が成果を生み出すワケ](https://www.sbbit.jp/article/cont1/185881)**

- [「AIに絶対触らせてはいけない5つの領域」AIに仕事を任せすぎて痛い目を見た話と、そこから作ったルール](https://note.com/sabatora_/n/n903807900e9f?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- **[AI と10時間作業するために、永続メモリを設計した話](https://note.com/dev_owl/n/n64fd0c4dcdcb?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  

# バイブコーディングとスペック駆動開発など

- **[【図解】なぜCursorの「AI開発」は失敗する？成功率爆上げの"3つの手順"](https://www.sbbit.jp/article/cont1/174881)**  
  Cursor開発が失敗する原因を図解。成功率を大幅に改善する3ステップ。

- **[AI時代の新常識：「Vibe Codingの限界」と「SDD - 仕様駆動開発 / スペック駆動開発」の実践](https://qiita.com/nogataka/items/b2c2cb475fa28333b56a)**  
  Vibe Codingの課題と、それを解決するSDDアプローチの実践方法。

- **[もう雰囲気で作るだけじゃ無理かもAI時代の開発はSDD/CDDへ](https://note.com/biz_growth/n/nde067bfe3615?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  AI時代に雰囲気コーディングが成立しなくなった理由と対策。

- **[AIとの協働開発：エンジニアリングの新たな規範](https://forbesjapan.com/articles/detail/87700?read_more=1)**  
  AI時代における人間とAIの効果的な協働パターン。

- **[AIに「丸投げ」は厳禁　AWSのIDE「Kiro」はなぜ仕様駆動型開発に行き着いたのか？](https://ascii.jp/elem/000/004/366/4366125/)**  
  AWS Kiroが採用する仕様駆動開発の背景と設計思想。

- **[Vibe CodingからAgentic Engineeringへ。トップエンジニアたちのAI開発プラクティス](https://note.com/timakin/n/na765c0f94453?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  トップエンジニアが実践するAI開発の進化形。Vibe CodingからAgentic Engineeringへ。

- **[AI駆動開発、プロンプトより「記憶の設計」が9割](https://note.com/ryo_0627/n/n84af6afe97a5?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  

## SDD(仕様駆動開発)

- **[仕様書がコードを生む時代：話題のSDDを試してみた](https://tech.algomatic.jp/entry/2025/09/22/143931)**  
  話題のSDD手法を実際に試した結果。Kiro/Spec Kit/spec-workflow-mcp/cc-sddの比較も記載。

- **[Spec Kit・Kiro・cc-sddとReqordは何が違うのか — AI時代の仕様管理ツール比較](https://zenn.dev/kicchan/articles/0021_reqord_vs_sdd_tools)**  
  主要なSDD関連ツール（Spec Kit/Kiro/cc-sdd/Reqord）を詳細比較。

- **[仕様駆動開発：cc-sddとspec-kitのアーキテクチャ比較](https://note.com/ks_rogers_note/n/n0d9292ad0150)**  
  cc-sddとspec-kitのアーキテクチャの違いを技術的に解説。

- **[【仕様駆動開発】cc-sddならKiro式も簡単！Claude Code/Cursor/Gemini CLI に使える国産ツール](https://qiita.com/tomada/items/6a04114fc41d0b86ffee)**  
  国産SDD実装ツールcc-sdd。Claude Code/Cursor/Gemini CLIで使用可能。

- **[仕様駆動型開発を簡単に導入できる「OpenSpec」を利用して一貫性のあるコードを生成する方法](https://gigazine.net/news/20251026-openspec/)**  
  OpenSpecを使った導入方法。一貫性のあるコード生成を実現。

- **[仕様駆動開発ツールcc-sddを実務で使ってみた](https://tech.every.tv/entry/2025/10/10/124649)**  
  cc-sddの実務導入レポート。実際の運用経験に基づく知見。

- **[実務で使い倒したので cc-sdd の仕様駆動開発プロセスを丁寧に解説してみた](https://zenn.dev/tmasuyama1114/articles/cc_sdd_whole_flow)**

- **[コーディング変革！「仕様駆動開発（SDD）」の手引き](https://forest.watch.impress.co.jp/docs/serial/aidev/2071380.html)**  
  SDD全体の手引き。基本から応用まで段階的に学べる。

- **[AI 駆動開発の全体像#2 Vibe Coding と Spec Driven Development](https://cloud-ace-recruit.com/n/n41a451ae1e9f?external_position=original_link&external_type=smart_news&rt=external&sub_rt=smart_news)**  
  AI駆動開発シリーズ。Vibe CodingとSDDの関係を俯瞰。

- **[Claude Codeで実践する仕様(スペック)駆動開発入門](https://yoshidashingo.com/entry/sdd-with-claude_code)**  
  Claude Code利用者向けSDD入門。実装例を示した初級向け解説。

- **[生成AIに"伝わる"設計書の書き方 ― 曖昧さを消す構造・単一ソース・用語定義](https://qiita.com/nogataka/items/704b21196b8af9296f43)**  
  AIが設計書を読み違える理由と、見出し・表での構造化、同じ事実を1か所に集約する単一ソース化、用語の定義の3つの対策。修正前後の例付き。

- **[AIで仕様書を作成する方法：新規開発と既存システムの手順、精度を上げる執筆ルール](https://denno-sol.com/column/ai-specification-writing-rules/)**  
  AIで仕様書を作る手順を、新規開発と既存システム（コード・DB定義・ログなどから起こす場合）に分けて解説。段階を混ぜない・コードを再掲しないなどの5つの執筆ルールと、AIが書いた仕様書に出やすい7種類の癖の直し方。

## バイブコーディング

- **[Claude Codeで100個のファイルが爆誕した話](https://qiita.com/ktdatascience/items/dcbf914e2f341564e7ef)**  
  Vibe Codingの可能性を示す実例。100ファイル自動生成の体験レポート。

- **[Vibe Codingと品質の両立：AIに「変更容易性」を担保させる設計基盤の実践](https://techblog.roxx.co.jp/entry/2026/01/08/141021)**  
  速度とコード品質のバランス。Vibe Codingでも変更容易性を確保する方法。

# 良い適用事例

- **[テスト設計の属人化からの脱却─AIで工数半減と品質標準化を実現したQAチームの挑戦](https://buildersbox.corp-sansan.com/entry/2025/09/30/160000)**  
  QAチームの成功事例。テスト設計でAIを活用し工数半減を達成。

- **[無料で探せる生成AI導入のヒント　GUGAが1000件超の国内活用事例DBを公開](https://atmarkit.itmedia.co.jp/ait/articles/2509/11/news024.html)**  
  国内の1000件以上の活用事例。GUGA公開の事例DBで参考になる実装が多数。

- **[開発スピード「驚異の10倍」…AIで「手戻り地獄」を消し去った衝撃アプローチ大公開](https://www.sbbit.jp/article/cont1/178069)**  
  開発スピード10倍達成の事例。手戻り削減の具体的なアプローチ。

- **[Vibe CodingからAgentic Engineeringへ。トップエンジニアたちのAI開発プラクティス](https://note.com/timakin/n/na765c0f94453?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  トップエンジニアの実践事例。AI開発の進化過程を学べる。

- **[AI活用で挫折する人の9割が無視する「業務の棚卸し」5つのステップ](https://note.com/tact_edge/n/na2a49dc0dd18?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  AI導入で失敗しないための前提条件。業務棚卸しの重要性を強調。

- **[AI 駆動開発の全体像#3 問題は「真ん中」にある](https://cloud-ace-recruit.com/n/n98782a1d8c73?external_position=original_link&external_type=smart_news&rt=external&sub_rt=smart_news)**  
  AI駆動開発シリーズ完結編。プロセスの中盤にある実装課題。

- **[Claude Codeで作業効率が変わる人・変わらない人の違い](https://note.com/fit_dog9327/n/nc3bbd1547d39?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  

- **[コードレビュー、AIに"チーム"でやらせたら想像以上に良かった](https://note.com/nyle_engineer/n/nd9aa4c5f2825?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
早速、試してみようと思いました。

- **[テスト設計を自動化！Claude Artifactsを利用したQA基盤『MirraQ』](https://tech.mirrativ.stream/entry/2026/12/01/110310)**  
  Claudeのスキルと Artifacts で、テスト項目書と工数見積もりを自動生成するQA基盤の事例。「AIに任せすぎない」ための4つのルール付き。

# 気をつけたい事例
- [生成AIの「後始末」に追われるプロたち。そのコスト、一体誰が払うのか？](https://note.com/kurihara_y_dyla/n/nc1df6a06cabb?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- [AIが生み出すコードの代償：速さの裏に潜むデバッグの課題](https://forbesjapan.com/articles/detail/87347)

- [ソフトウェア開発でAI丸投げがダメな理由](https://gigazine.net/news/20251222-why-outsourcing-ai-software-development-bad/)

- [AIは生産性を大幅に向上させる──それとも逆効果か](https://forbesjapan.com/articles/detail/92023?read_more=1)

- [AIで週1～7時間の業務を削減--AIが生成した成果物の修正や検証に週1～4時間](https://japan.zdnet.com/article/35243791/)  
生成AIの成果物の現実ってこうですよね。でも、自分で１から作るより、全然効率いいんですけど。

- [Rubyの父 まつもとゆきひろさんが示す、AI時代の若いエンジニアに必要な“4つのスキル”](https://atmarkit.itmedia.co.jp/ait/articles/2511/13/news001.html)  
『AIは間違えるんですよ』。。。ですよね。

- [AIシステムはどのように失敗するのかをAnthropicが解説](https://gigazine.net/news/20260203-mess-ai/)

- [【失敗談】AIに頼りすぎて失敗した5つの経験](https://note.com/quiet_stork3999/n/n07662105a57e?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)  
すごく参考になりました。

- [新人AI禁止令と、その結果の答え合わせ](https://qiita.com/WdknWdkn/items/9b7dea889fec59194df5)

- [｢日報をAIに丸投げ｣した新人の1年後の悲惨な末路　日報はなぜあるのか？　AIを｢使うな｣ではなく｢使い方を考える｣必要がある](https://toyokeizai.net/articles/-/933473?display=b)  
生成AIを使えます。生成AIを使ったことがあります。
と言われた場合、気をつけないとな。と、思った次第。

- [生成AIを使って簡単にシステムのコードを書ける時代に潜む大きな落とし穴](https://jbpress.ismedia.jp/articles/-/93420?utm_source=smartnews&utm_medium=feed&utm_campaign=link&utm_content=title)  
ヒト側のハルシネーションというの、すごくしっくりきました。

- [なぜ多くのAIエージェントは実際の業務フローで失敗するのか](https://forbesjapan.com/articles/detail/92203?read_more=1)

- [ChatGPTに「生成AIが広まったけど、結局 言語化能力がある人が得してるだけじゃない？」と問いかけてみた](https://qiita.com/8853Tomtomtom/items/656c122f1ef714f3079d)
書かれていること、すごく共感できます。

- [エンジニアは、なぜ生成AIで仕事が楽にならないのか](https://qiita.com/KYoshiyama/items/14554853372f33c3374b?utm_source=Qiita+ニュース&utm_campaign=12ae5c44dc-Qiita_newsletter_710_02_18_2026&utm_medium=email&utm_term=0_e44feaa081-12ae5c44dc-49320521&mc_cid=12ae5c44dc&mc_eid=59282b3dc9)

- [AIで楽したかったのに、AIエージェント作りで逆に効率が落ちた話](https://note.com/work_gallery/n/n95f3330f3208?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)  

- [AIで実装は速くなった。でもチーム開発が逆に難しくなった理由](https://qiita.com/engchina/items/5a3fad5ec1c80a8be715?utm_source=Qiita+ニュース&utm_campaign=8fe93de3ff-Qiita_newsletter_719_04_22_2026&utm_medium=email&utm_term=0_e44feaa081-8fe93de3ff-44971746&mc_cid=8fe93de3ff&mc_eid=76fb3147c5)  

- [新人｢できました｣→提出物のエラー800件以上…"修正不能なゴミ"を量産する令和の新人に上司が絶句するワケ](https://toyokeizai.net/articles/-/945161?display=b)  
新人さんに限らない話ではありますが。

- [AIで仕事は本当に速くなったのか?測ったら衝撃の結果だった――5つの研究で見る「体感はアテにならない」問題](https://note.com/si_mosu/n/n4cb506e331d3?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- **[２４％の熟練プログラマが、AIで作業が高速化したと感じたのに、完成が１９％遅くなった理由](https://note.com/lolo_kiko/n/n4c1788cb6dad?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  速くなったと感じたのに実測では遅くなった、という METR の実証試験を紹介。テストを先に決める、生成役と検証役を分けるなどの品質ゲートを提案。

# 生成AI適用時のポイント

- [なぜAI活用は「空回り」で終わる？ガートナーが伝授、能力を引き出す“3つの秘策”](https://www.sbbit.jp/article/cont1/183063)

- [AIが“欲しいコード”を生成してくれる確率は1割以下？　“ガチャ要素”から逃れられない状況下での適切な使い方 [1/2]](https://logmi.jp/main/career/332729)  
  ※2025年秋の講演です。モデルの挙動は当時のものです（今のモデルで同じかは確認していません）。レビューする・小さく分ける・手順書を作るといった対策は今も有効です。

- [生成AIは意外とサボる？　エンジニアが語るAIの苦手な作業・得意な作業の例](https://logmi.jp/main/technology/332726)  
  ※2025年秋の講演です。モデルの挙動は当時のものです（今のモデルで同じかは確認していません）。レビューする・小さく分ける・手順書を作るといった対策は今も有効です。

- [設計書にソースコードを書く、参考リンクを無視…　AIの“サボり開発”を防ぐためにエンジニアが持つべき視点](https://logmi.jp/main/technology/332727)  
  ※2025年秋の講演です。モデルの挙動は当時のものです（今のモデルで同じかは確認していません）。レビューする・小さく分ける・手順書を作るといった対策は今も有効です。
-　[AIリテラシーの本質は「疑う力」だ。Anthropicの1万件調査が突きつけた現代人への警告](https://ichioshi.smt.docomo.ne.jp/articles/news/76623) 
- [AIで効率化のはずが“1人デスマーチ状態”に　開発現場にはびこる“サボるAI問題”](https://logmi.jp/main/technology/332728)  
  ※2025年秋の講演です。モデルの挙動は当時のものです（今のモデルで同じかは確認していません）。レビューする・小さく分ける・手順書を作るといった対策は今も有効です。
- [AIにコードを書かせまくると検査コストが爆発すると専門家が指摘、生成量を減らす考え方が重要](https://gigazine.net/news/20260529-ai-code-generation/)
- [AIで成果が出る人はたった2%—残り98%との決定的な差](https://note.com/mugimugi92/n/nbf64a8561c0d?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)

- **[「AIで効率化」なんて言葉、正直もう聞き飽きましたよね。現場で独り、AIと格闘して見えた「泥臭い」生存戦略。](https://note.com/usefulsmile55/n/n8cc883de1e15?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**

- **[12,000人を1年追跡した研究が示す——「AIの使い方の格差は、時間が経つほど広がる」](https://note.com/samurai_ai/n/n14e7de2dc9e3?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**

- **[ChatGPTがハルシネーションを起こす理由と「3つの防ぐ方法」](https://forbesjapan.com/articles/detail/85720)**

- **[AIコーディング(AI駆動開発) なぜ思い通りにならないのか](https://cobrain.jp/spec-driven-development/?utm_medium=email&_hsenc=p2ANqtz--tg1f4cuJ8TaBYCZIoXKFt9rnjw_Yr-W4021VQOLIIghYKEJki8hz9MpHj2apcgdlHQaOYyZOXgVstsnnGhsA9yg8JBA&_hsmi=30130473&utm_content=30130473&utm_source=hs_email)**  
ソフトウェア開発、人がやろうと、AIがやろうと仕様の明確化・詳細化が大切ですよね。

- **[アンソロピックがClaude Codeの40万件分析を公開、成果を左右する「AI活用の条件」](https://www.sbbit.jp/article/cont1/185797)**
- **[「AIでどん底に突き落とされた」米マイクロソフト現役エンジニア・牛尾剛が〈生産性10倍〉に大逆転できた理由](https://bunshun.jp/articles/-/89029)**

- **[一発で当てるな、回して当てろ ― VSCode×Copilotで学ぶループエンジニアリング入門](https://note.com/just_mimosa3473/n/n6733a2e25937?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
ループエンジニアリング新しい言葉に思えますが、「実はやってることありました」という感じです。

- **[AIエージェントに“任せられる業務”の正体 ― 「自動化できるか」は、間違った問いだった](https://note.com/witty_worm3902/n/n58218a31e114?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
適材適所というところでしょうか。ルールベースの既存ツールとは考え方が違いますよね。

- **[正直に言う。お前のClaude Codeの使い方は間違っている](https://qiita.com/tehito/items/356e5f1dba112a075be1?utm_source=Qiita+ニュース&utm_campaign=43c77f69cb-Qiita_newsletter_729_07_01_2026&utm_medium=email&utm_term=0_e44feaa081-43c77f69cb-49320521)**  
Claude Code だけでなく、生成AIを利用する時の基本。

- **[AI時代の「無知の知」──「青信号で止まるAI」を作らないために](https://forest.watch.impress.co.jp/docs/serial/aistream/2125391.html)**  
『長年業界で戦ってきたプロフェッショナルが陥りがちな『そもそもを忘れる病』です。』という言葉、刺さりました。

- **[プロンプトを手で書くのは、もう時代遅れ。AIがAIを作る「ダイナミックワークフロー」の話](https://note.com/novel_lotus3651/n/n8b4ce1d64ed6?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
『確実に同じ結果がほしい作業はスクリプト寄りに、柔軟さがほしい作業はエージェント寄りに』という言葉、今、開発してる「生成AI支援でのXDDPツール」で生成AIさんからも言われました。ついつい、モリモリで生成AIさんに任せようとしちゃうんですよね。反省。

- **[理解をあきらめないAI駆動開発 ——開発の流れに「理解の工程」を織り込む6つの実践](https://note.com/assuredjp/n/n6ec5f6544e0c?external_type=smart_news&external_position=original_link&rt=external&sub_rt=smart_news)**  
  AIがコードを書くことで溜まる「認知負債」への対策。計画の根拠を明示させる、理解してから判断するスキルなど6つの実践。

# 生成AI学習
- [AI Learning Essentials](https://www.nvidia.com/ja-jp/learn/ai-learning-essentials/)  
NVIDIAが提供する生成AI学習サイト

- [DeNA、「AIエンジニアが本気で作った」LLM勉強会資料とコードを全公開　非エンジニアも学べる](https://www.itmedia.co.jp/aiplus/articles/2512/05/news086.html)

- [DeNAが「AI活用100本ノック」を無料公開。現場のAI活用事例100本が話題に](https://www.smartwatchlife.jp/61167/)

# 性能
- [SWE-bench Verified](https://openai.com/ja-JP/index/introducing-swe-bench-verified/)  
OpenAIが開発したコーディング能力ベンチマークテスト。

- [OSWorld](https://os-world.github.io)  
PC操作能力を計測
