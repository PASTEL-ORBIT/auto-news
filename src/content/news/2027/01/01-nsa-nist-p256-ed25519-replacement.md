---
title: "米政府、P-256やEd25519の早期置き換えを要請　NISTは2027年末で新規利用を打ち切りへ"
description: "NSAやCISA、NISTなど米政府の5機関は12月30日、AIを用いた研究で弱点が見つかった暗号方式を具体的に示した。広く使われるP-256とEd25519も早期の置き換え対象となる。"
pubDate: 2027-01-01
category: tech
sources:
  - name: "The Hacker News"
    url: "https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html"
  - name: "HOL"
    url: "https://hol.org/blog/nist-pqc-transition-p256-ed25519"
  - name: "Richard M. Hicks Consulting"
    url: "https://directaccess.richardhicks.com/2026/12/30/nist-pqc-timeline-p256-ad-cs/"
tags:
  - 暗号
  - 耐量子暗号
  - NSA
  - NIST
  - セキュリティ
---

米国家安全保障局（NSA）、CISA、米国立標準技術研究所（NIST）など米政府の5機関は12月30日、優先して置き換えるべき暗号方式を具体的に示した。12月2日の共同声明では「重大な脅威」を警告しながら、対象の方式名を明かしていなかった。

ただちに対策すべきとされたのは、電子署名方式のDSA、非推奨のDiffie-Hellmanグループ、ペアリングを用いる楕円曲線暗号の3種類である。これに加え、P-384とP-521を除く素体上の楕円曲線も速やかな置き換えを求めた。広く使われているP-256とEd25519がここに含まれる。

NISTはこれらの曲線を非推奨とし、2027年12月31日より後は新たな署名や鍵確立への使用を認めない方針だ。10月時点の計画では2030年より後に非推奨、2035年より後に使用不可とする予定で、期限は8年早まった。2048ビット以上のRSAは、2028年末より後に非推奨となる。

NISTは前倒しの理由に、量子コンピュータ開発の進展と、最近明らかになった研究成果を挙げている。耐量子暗号の標準については、研究内容を検討したうえで引き続き信頼できるとしており、Webサイトや業務システムの運用者には移行計画の見直しが求められる。
