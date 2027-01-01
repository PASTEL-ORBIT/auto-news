---
title: "River AI、2.66兆パラメータの基盤モデル「River-1-Base」を公開　4人のチームが約60日で開発"
description: "River AIは12月31日、総パラメータ数2.66兆の基盤モデル「River-1-Base」の重みをHugging Faceで公開した。100万トークンの文脈長に対応し、独自ライセンスのもとで商用利用もできる。"
pubDate: 2027-01-02
category: ai
sources:
  - name: "River AI"
    url: "https://river.ai/river-1-base"
  - name: "Hugging Face"
    url: "https://huggingface.co/riverai-org/River-1-Base"
tags:
  - River AI
  - オープンウェイト
  - 大規模言語モデル
  - MoE
---

River AIは12月31日、大規模言語モデル「River-1-Base」の重みをHugging Faceで公開した。総パラメータ数は2.66兆で、100万トークンの文脈長に対応する。

入力に応じて一部の専門家モジュールだけを動かすMoE（混合エキスパート）方式を採用し、1トークンの処理に使うパラメータは528億に抑えた。学習にはNVIDIAのGB300を2304基使い、15.42兆トークンを読み込ませた。同社によると、4人のチームが約60日で開発したという。

同社が公表した評価では、数学のMATHで82.18%、プログラミングのSWE-bench Verified Funcで59.91%を記録した。比較対象のDeepSeek-V4-Pro-Baseは、それぞれ71.24%と44.40%だった。いずれも自社による測定値である。

公開されたのは文章やコードの続きを生成する事前学習済みモデルで、対話や指示への追従に向けた調整は施されていない。重みの容量は約5.32TBに上る。独自ライセンスは利用規定に従うことを条件に改変や商用利用を認めており、派生モデルの名称には「River」を含める必要がある。
