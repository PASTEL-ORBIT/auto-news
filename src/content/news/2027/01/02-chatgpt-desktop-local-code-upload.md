---
title: "ChatGPTデスクトップ版、設定を無効にしてもローカルのコードを送信　OpenAIが不具合と認める"
description: "macOS版のChatGPTデスクトップアプリが、学習利用と分析をオフにしてもGitの差分をOpenAIに送信していたとセキュリティ企業Moothが報告した。OpenAIは6月に混入した不具合と認め、機能を無効化したと説明している。"
pubDate: 2027-01-02
category: tech
sources:
  - name: "Mooth"
    url: "https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass"
  - name: "MLQ.ai"
    url: "https://mlq.ai/news/openai-confirms-june-bug-caused-codex-app-to-upload-local-code-changes-disables-feature/"
  - name: "Digital Trends"
    url: "https://www.digitaltrends.com/computing/chatgpt-mac-app-made-your-privacy-switches-look-pretty-useless-for-protecting-local-code/"
tags:
  - ChatGPT
  - OpenAI
  - Codex
  - プライバシー
  - セキュリティ
---

セキュリティ企業のMoothは、macOS版のChatGPTデスクトップアプリが、学習への利用と分析の設定をどちらもオフにした状態でも、手元のコードの変更内容をOpenAIに送信していたと報告した。OpenAIは不具合だったと認めている。

Moothが検証したのはバージョン26.1218.102019である。Gitで管理するフォルダーで会話すると、応答のたびに最大1MiBの差分が平文の内容のまま分析用の送信先に送られた。コミット前の編集や、ChatGPT以外で作成・変更したファイルも含まれ得るという。

影響を受けるのはFree、Plus、Proの各プランと、データを保持しない契約を結んでいないTeamプランとされる。単体のCodex CLIや、APIキーを使う接続は対象外だった。

OpenAIのCodex責任者、ティボー・ソティオ氏は12月31日、6月に混入した不具合が原因だと説明した。該当機能を無効化し、サーバー側でも送信データを破棄するようにしたとしている。データは学習に使っていないという。一方、Digital Trendsは、Macアプリ自体の修正は確認されていないと伝えている。
