---
title: "OpenSSH 10.7が公開　クライアントの脆弱性を修正、ssh-keygenの既定鍵はECDSA P-384に変更"
description: "OpenSSH 10.7が公開された。クライアントの解放済みメモリ使用などのセキュリティ問題を修正したほか、ssh-keygenが生成する既定の鍵をEd25519からECDSA P-384に変更した。"
pubDate: 2026-12-30
category: tech
sources:
  - name: "oss-sec（公式アナウンス）"
    url: "https://seclists.org/oss-sec/2026/q4/1359"
  - name: "OpenBSD Journal"
    url: "https://undeadly.org/cgi?action=article&sid=20261228210003"
  - name: "9to5Linux"
    url: "https://9to5linux.com/openssh-10-7-is-out-with-security-fixes-post-quantum-cryptography-enhancements"
  - name: "Linuxiac"
    url: "https://linuxiac.com/openssh-10-7-released-with-an-unprecedented-number-of-bug-fixes/"
tags:
  - OpenSSH
  - セキュリティ
  - 耐量子暗号
  - オープンソース
---

リモート接続ソフト「OpenSSH」の新版となる10.7が公開された。セキュリティ問題を含む多数の不具合を修正し、耐量子暗号への対応も広げている。

修正された問題の一つは、クライアントが解放済みのメモリを使用する脆弱性である。セッション多重化を既定ではない「-O proxy」モードで使い、悪意あるサーバーに接続した場合に影響を受ける。Kerberosのチケットに関する問題も修正した。

鍵生成ツール「ssh-keygen」では、既定の鍵の種類がEd25519からECDSA（NIST P-384）に変わった。また、耐量子署名のML-DSA-87とECDSA P-384を組み合わせたハイブリッド署名に対応し、署名方式の既定の優先順位でも耐量子ハイブリッド方式を優先する。

互換性に影響する変更もある。接続先のなりすましにつながるおそれがあるとしてLDNS連携は実験的機能に格下げされ、ビルド時のオプション名も変わった。既定の鍵の種類を前提にしたスクリプトや、LDNSを有効にしてビルドしている環境では、更新時に確認が必要となる。
