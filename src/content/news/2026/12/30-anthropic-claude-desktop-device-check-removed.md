---
title: "Anthropic、Claudeデスクトップ版の端末情報収集モジュールを削除　事前説明なく試験、批判受け謝罪"
description: "Anthropicは、Claudeデスクトップ版に組み込んでいた端末識別用のモジュールを削除し、謝罪した。不正アカウント対策の試験だったと説明し、収集した情報は削除するとしている。"
pubDate: 2026-12-30
category: ai
sources:
  - name: "CyberScoop"
    url: "https://cyberscoop.com/anthropic-removes-system-fingerprinting-check-claude-apps-apology/"
  - name: "Engadget"
    url: "https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/"
  - name: "The Next Web"
    url: "https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic"
  - name: "Gizmodo"
    url: "https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174"
tags:
  - Anthropic
  - Claude
  - プライバシー
  - 端末識別
---

Anthropicは、Claudeのデスクトップアプリに組み込んでいた端末識別用のモジュールを削除し、謝罪した。利用者への事前の説明がないまま端末の情報を集めていたことが外部の解析で判明し、批判が広がっていた。

モジュールは「Umber Finch」と呼ばれ、暗号化されたファイルとしてアプリに含まれていた。オープンソースの拡張機能「LiteLoaderCC」の開発者らが解析して公表した。報道によると、端末のIDやハードウェアのシリアル番号、ウイルス対策ソフトやVPNの状態のほか、5秒間のキーボードとマウスの操作回数を収集していた。押されたキーの内容は対象外だった。

同社のアディ・オスマニ氏は、アカウントの大量作成やアクセス権の転売を検知するための試験だったと説明した。そのうえで、より透明性を持って行うべきであり、コードも必要以上に広範だったと認めた。

試験は12月15日から27日まで実施され、対象はデスクトップアプリを使う個人向けプランのアカウントの10％未満だったという。TeamとEnterpriseの利用者は含まれていない。同社は収集した情報を削除するとし、無効化したコードを取り除くため、アプリを最新版に更新するよう呼びかけている。
