---
title: "Bağlantı: iki kişi arasındaki oyunlar"
source: content/P7-mathematical-statistics/02-decision-theory/10-dcsn-link.md
source_hash: "586014f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki kişi arasındaki oyunlar {#sec:dcsn-link-games link=C4}

C4 bir [[matrix-game|matris oyunu]]nu ele alır. Bir oyuncu bir satır, öteki bir sütun seçer ve matrisin o yerdeki elemanı ikinci oyuncunun ödediği miktardır. İkisi de rastgele seçim yapabilir. [[minimax-theorem|Minimaks teoremi]] oyunun bir değeri olduğunu söyler (@thm:lpsx-minimax). Sonlu sayıda parametresi ve sonlu sayıda kuralı olan bir karar problemi böyle bir oyundur. Satırlar parametreler, sütunlar kurallar, elemanlar risklerdir. Birinci oyuncunun bir karma stratejisi bir önsel, ikinci oyuncunun bir karma stratejisi rastgeleleştirilmiş bir kuraldır. Birinci oyuncunun optimal bir stratejisi en elverişsiz bir önseldir.

İki kitap teoremi farklı yollarla ispatlar. C4 doğrusal programların dualitesini kullanır; bu, stratejileri hesaplamak için kesin bir yöntem de verir. Burada ise dışbükey bir küme, bütün koordinatları değerin altında olan vektörlerin kümesinden ayrılır; bu yol sonsuz sayıda kural için de geçerlidir.
