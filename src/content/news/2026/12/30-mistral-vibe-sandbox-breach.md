---
title: "Mistral AI、開発支援AI「Vibe」のサンドボックスに不正アクセス　対象の利用者に認証情報の更新を要請"
description: "Mistral AIは、11月3日と4日に作成された一部のVibeサンドボックスに第三者が不正アクセスしたと明らかにした。ソースコードなどが含まれていた可能性があり、対象の利用者に認証情報の失効や更新を求めている。"
pubDate: 2026-12-30
category: ai
sources:
  - name: "BleepingComputer"
    url: "https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/"
  - name: "SecurityWeek"
    url: "https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/"
  - name: "TechRadar"
    url: "https://www.techradar.com/pro/security/we-cannot-confirm-precisely-what-data-was-present-mistral-reveals-security-incident-hit-ai-vibe-sandboxes"
tags:
  - Mistral AI
  - セキュリティ
  - AIコーディング
  - 不正アクセス
---

フランスのMistral AIは、開発支援AI「Vibe」の一部のサンドボックスに、身元不明の第三者が不正にアクセスしたと明らかにした。対象は2026年11月3日と4日に作成された環境で、同社は12月24日から該当する利用者への通知を始めた。

同社によると、サンドボックスにはGitHubリポジトリのソースコード、Vibeにアップロードしたファイル、セッションの内容と履歴が含まれていた可能性がある。各環境にどのデータがあったかは正確に確認できないとしている。11月4日より後にVibeと共有した情報は影響を受けないという。

同社は、攻撃を数時間以内に封じ込め、盗まれた認証情報を失効させたうえで、影響を受けたサンドボックスをすべて停止したと説明している。対象の利用者には、環境内に保存していた可能性のある認証情報の失効または更新を求めた。

侵入経路や検知した時期、影響を受けた利用者の数は公表されていない。AIコーディングツールの実行環境は、ソースコードや外部サービスの認証情報を扱うことがあり、侵害された場合の影響はツールの外にも及び得る。
