---
title: "トルコの暗号資産取引所Paribu、約1358万ドル流出の経緯を公表　外部セキュリティ製品の脆弱性が起点"
description: "Paribuがホットウォレットからの不正流出に関する予備報告を公表した。外部製品のSQLインジェクションの欠陥から従業員のGitHubセッションCookieが盗まれ、約12分間で39件の不正出金が行われたという。"
pubDate: 2026-12-28
category: tech
sources:
  - name: "ShiftDelete.Net"
    url: "https://shiftdelete.net/en/paribu-preliminary-report-attack-ai-sql-injection-github-cookie"
  - name: "COINOTAG"
    url: "https://en.coinotag.com/paribu-12-minute-hack-traced-to-github-cookie"
  - name: "Cryptonews.net"
    url: "https://cryptonews.net/news/security/33952180/"
tags:
  - セキュリティ
  - 暗号資産
  - GitHub
  - 不正アクセス
---

トルコの暗号資産取引所Paribuは、12月22日に起きたホットウォレットからの不正流出について、予備報告を公表した。被害額は約1358万ドルで、約12分間に39件の不正出金が行われた。

報道によると、侵入の起点は社外のセキュリティ製品にあったSQLインジェクションの脆弱性だった。攻撃者はこの欠陥を突いてログを閲覧し、そこに含まれていた従業員のGitHubセッションCookieを入手した。製品名は明らかにされていない。

同社はコードの変更にGPG署名を必須としていた。しかし、GitHubのWeb画面から行った変更にはGitHub自身の署名が付くため、攻撃者はこの仕組みを使って制限を回避し、デプロイ用の鍵にアクセスしたという。

Paribuは、顧客のアカウントやカストディの秘密鍵に影響はなく、損失は自社の資金で補うとしている。攻撃の速さと正確さから、高度なAIツールが使われた可能性も指摘しているが、確認はされていない。セキュリティ製品のログに認証情報が残る危険性と、署名を必須にするだけでは防げない経路があることを示す事例となった。
