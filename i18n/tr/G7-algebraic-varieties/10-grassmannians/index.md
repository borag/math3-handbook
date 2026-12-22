---
title: "Grassmann varyeteleri"
source: content/G7-algebraic-varieties/10-grassmannians/index.md
source_hash: "049b3a0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzayda, hiçbir özel konumu olmayan dört doğru alın. Kaç doğru bunların dördünü de keser? Karmaşık sayılar üzerinde yanıt ikidir (@fig:grsm-opening). Problem, her noktanın bir doğruyu temsil ettiği başka bir uzayda kısa bir hesaba dönüşür.

::: figure fig:grsm-opening {fig=g7-grsm-opening width=0.72}
Uzayda ince çizilmiş dört doğru ve bunların hepsini kesen, kalın çizilmiş iki doğru. Sekiz nokta, ortak noktalardır. Bunlar, resmin bütün noktalarını sonlu bir yere taşıyan bir projektif dönüşümden sonra @ex:grsm-golden örneğindeki doğrulardır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir alt uzayı Plücker koordinatlarıyla betimlemek ve alt uzayı koordinatlarından bulmak;
- bir Grassmann varyetesinin haritalarını kullanarak boyutunu bulmak ve onun pürüzsüz ve indirgenemez olduğunu göstermek;
- iki doğrunun kesişip kesişmediğine Klein kuadriğiyle karar vermek ve doğru demetlerini, bir noktadan geçen doğruları ve bir düzlemdeki doğruları betimlemek;
- bir üzerinde bulunma varyetesi kurmak, boyutunu bulmak ve her kübik yüzeyin bir doğru içerdiğini ispatlamak için bunu kullanmak;
- bir Grassmann varyetesinin Schubert hücrelerini listelemek ve sonlu bir cisim üzerindeki noktalarını saymak;
- verilen dört doğruyu kesen bütün doğruları bulmak ve yanıtı Schubert hesabıyla kontrol etmek.

## Ön koşullar

Bu kitaptan ilk beş bölüm gerekir.

- Bölüm 1: indirgenemez kümeler, afin varyeteler üzerinde regüler fonksiyonlar.
- Bölüm 2: projektif varyeteler ve projektif Nullstellensatz.
- Bölüm 3: morfizmalar, çarpımların kapalı alt kümeleri ve bir projektif varyetenin kapalı olan görüntüsü.
- Bölüm 4: liflerin boyutu (@thm:vdim-fibres) ve bir varyetenin indirgenemezliği için test (@thm:vdim-irreducible).
- Bölüm 5: pürüzsüz noktalar ve pürüzsüz formlar.

A2'den $\Lambda^r V$ dış kuvveti, [[decomposable-k-vector|ayrışabilir vektörler]] ve [[plucker-coordinates|Plücker koordinatları]] (Bölüm 12) ile çift doğrusal formlar (Bölüm 10) gerekir. A1'den bir matrisin [[echelon-form|basamak biçimi]], determinantlar ve [[eigenvector|özvektörler]] gerekir.
