---
title: "Notlar"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/notes.md
source_hash: "56a57c5c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hopf ve Rinow teoremlerini 1931'de yüzeyler için ispatladı [@hopfrinow1931]. Cohn-Vossen onu [@cohnvossen1936] makalesinde daha genel metrik uzaylara taşıdı. Bishop'ın notları [@bishop2013, Kısım 8], tek bir noktanın jeodeziklerinden çıkan kısa ispatın kökenini de Rham'ın makalesine [@derham1952] götürür. Myers ve Steenrod uzaklıkları koruyan bütün dönüşümlerin grubunu inceledi [@myerssteenrod1939]. Nomizu ve Ozeki her metriği bir çarpanla tam yaptı [@nomizuozeki1961]. Yerel izometriler üzerine teorem Ambrose'un adıyla da anılır [@ambrose1956].

## Buradan nereye

Bölüm 7, $\operatorname{Ric}$ için pozitif bir alt sınırı olan tam bir manifoldun kompakt olduğunu gösterir. Bölüm 8, $K \le 0$ için $\exp_p$'nin bir örtü dönüşümü olduğunu göstermek için @thm:hori-covering teoremini kullanır. Ayrıca @exr:hori-deck alıştırmasının jeodeziklerini izometrilerin eksenleri olarak kullanır. Bölüm 10 sabit eğrilikli tam manifoldları bulur. Bölüm 8 ve 9 ışınları kullanır. G17, manifold olmayan uzunluk uzaylarını inceler.

## Başka kitaplar

[@lee2018, Bölüm 6] ve [@docarmo1992, Bölüm 7], Hopf ve Rinow teoremini Kısım 6.3'ün yoluna yakın biçimde ispatlar. [@petersen2016] tamlığı Kısım 5.7'de, ışınları Kısım 7.3'te ele alır. Uzunluk uzayları için bkz. [@bridsonhaefliger1999, Bölüm I.3].

Mathlib'de kapalı yuvarları kompakt olan metrik uzaylar için `ProperSpace` sınıfı, örtüler için de `IsCoveringMap` vardır. `IsRiemannianManifold` ile bir uzaklığın bir metrikten geldiğini söyleyebilir. Hopf ve Rinow teoremi henüz yoktur [@mathlib2026].
