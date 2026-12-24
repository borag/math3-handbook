---
title: C5'te Johnson ve Lindenstrauss lemması
source: content/P8-high-dimensional-probability/03-concentration/10-cms-link.md
source_hash: "0f2d5b77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uzaklıklar ve uzaklıkların kareleri {#sec:cms-c5-link link=C5}

C5 Bölüm 10, @cor:cms-few-dimensions sonucunu veri tabloları için bir Gauss matrisiyle ispatlar. Orada bu sonuca [[johnson-lindenstrauss-lemma|Johnson ve Lindenstrauss lemması]] denir (@thm:jll-lemma) ve kullanılan araç ki-kare dağılımıdır (@thm:jll-chi-squared).

$G$ matrisi $k$ satırlı olmak üzere, C5'teki $Gx/\sqrt k$ dönüşümü uzaklıkların karelerini $1 \pm \varepsilon$ çarpanı farkıyla korur. Bir oranın karesi $[1 - \varepsilon, 1 + \varepsilon]$ aralığındaysa oranın kendisi de bu aralıktadır. Bu yüzden C5'teki sonuç @eq:cms-distances ifadesini gerektirir.

Üstel momentlerin doğrudan bir kestirimi, yoğunlaşmanın verdiğinden daha iyi bir sabit verir. @ex:cms-million içindeki noktalar için, $\beta = 1$ ile @prop:jll-signs yalnızca $k = 17\,763$ satır ister. $\varepsilon^{-2} \log N$ mertebesi aynıdır ve bu mertebe iyileştirilemez (@prop:jll-lower-bound).
