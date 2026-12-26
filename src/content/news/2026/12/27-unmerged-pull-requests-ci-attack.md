---
title: "未マージのプルリクエストでCIを悪用する攻撃、Gemini CLIなどのOSSが標的に"
description: "GitHubのプルリクエストを送るだけで、マージされなくてもCI環境で攻撃者のコードが実行される事例が相次いだ。セキュリティ企業SafeDepによると、Gemini CLIではAPIキーが取得された。"
pubDate: 2026-12-27
category: tech
sources:
  - name: "SafeDep"
    url: "https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase"
  - name: "The Hacker News"
    url: "https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html"
  - name: "InfoWorld"
    url: "https://www.infoworld.com/article/4264387/malicious-github-pull-requests-expose-secrets-without-a-single-code-merge-2.html"
tags:
  - セキュリティ
  - サプライチェーン攻撃
  - GitHub Actions
  - オープンソース
---

オープンソースプロジェクトにプルリクエストを送り、マージされないままCI（継続的インテグレーション）環境で不正なコードを実行させる攻撃が見つかった。セキュリティ企業のSafeDepが報告した。

報道によると、1つのGitHubアカウントが12月18日から19日にかけて、11のリポジトリに計20件のプルリクエストを送った。標的にはGoogleの「Gemini CLI」のほか、Supabase、tRPC、MUI、Chakra UIなどが含まれる。その後、別のアカウントによる同様の攻撃も確認された。

Gemini CLIでは、フォークからのプルリクエストで最初に動くワークフローに機密情報へのアクセス権はなかった。しかし、続けて起動する別のワークフローが、APIキーを利用できる状態で攻撃者のコードを実行した。SafeDepは、これによりキーが取得されたとしている。キーが悪用された証拠は確認されていない。

今回の事例は、コードをマージしなくても、自動ビルドの設定次第で機密情報が危険にさらされることを示している。プロジェクトの管理者には、該当するキーの無効化や認証情報の更新が推奨されている。
