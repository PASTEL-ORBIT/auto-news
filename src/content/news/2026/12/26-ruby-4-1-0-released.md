---
title: "Ruby 4.1.0が公開　新JIT「ZJIT」が本番利用可能に、メモリ使用量は4.0比16%減"
description: "プログラミング言語Rubyの最新版4.1.0が12月25日に公開された。JITコンパイラ「ZJIT」が本番利用可能となり、メモリ使用量の削減や耐量子計算機暗号への対応拡大も盛り込まれた。"
pubDate: 2026-12-26
category: tech
sources:
  - name: "Ruby公式サイト"
    url: "https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/"
  - name: "Phoronix"
    url: "https://www.phoronix.com/news/Ruby-4.1-Released"
  - name: "LWN.net"
    url: "https://lwn.net/Articles/1116502/"
tags:
  - Ruby
  - ZJIT
  - プログラミング言語
  - 耐量子計算機暗号
---

プログラミング言語Rubyの最新版「Ruby 4.1.0」が12月25日に公開された。JITコンパイラ「ZJIT」が本番環境で利用可能な段階に達したほか、メモリ使用量も減っている。

公式発表によると、ZJITはマイクロベンチマークを除く49種類のうち30種類で、従来の「YJIT」を上回った。一方、実際のアプリケーションに近い16種類では平均で約3%遅く、開発チームは両者を比較して速い方を使うよう勧めている。Rails向けベンチマーク「railsbench」でのメモリ使用量は96MBで、Ruby 4.0から16%減った。

並列処理機能「Ractor」はGC（不要メモリの回収）を個別に実行する方式となり、16ワーカーのベンチマークで4.0の8.6倍の速度を記録した。ただし、機能自体は引き続き実験的な位置づけとなる。標準ライブラリでは耐量子計算機暗号への対応も広がった。

互換性の面では、`Regexp`のインスタンスがすべて凍結され、`Symbol#to_s`も凍結された文字列を返すようになった。net-ftpとnet-popは同梱されなくなり、利用する場合は別途インストールが必要となる。
