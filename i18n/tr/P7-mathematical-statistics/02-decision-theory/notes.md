---
title: Notlar
source: content/P7-mathematical-statistics/02-decision-theory/notes.md
source_hash: "b7fdb264"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Abraham Wald, 1939'dan başlayan makalelerinde ve 1950 tarihli bir kitabında kararları istatistiğin konusu yaptı. Bazı koşullar altında Bayes kurallarının, limitleriyle birlikte, bir tam sınıf oluşturduğunu ispatladı [@wald1949a]. Joseph Hodges ve Erich Lehmann bir oranın minimaks kestirimini buldu [@hodgeslehmann1950]. 1951'de Cramér-Rao sınırından yola çıkarak normal verilerin ortalamasının bir boyutta kabul edilebilir olduğunu ispatladılar [@hodgeslehmann1951]; Colin Blyth bunu kendi önseller dizisiyle ispatladı [@blyth1951]. Charles Stein 1955'te kabul edilebilirlik için genel bir koşul verdi [@stein1955].

Stein 1956'da, toplam kare hata için ortalamanın üç ve daha çok boyutta kabul edilebilir olmadığını ispatladı [@stein1956a]. @eq:dcsn-james-stein formülü, Willard James ve Stein'ın 1961 tarihli bir makalesindendir; bu makale iki boyuttaki kabul edilebilirliği de ispatlar. Biz onun 1981 tarihli makalesindeki kısmi integrasyonlu ispatı izliyoruz [@stein1981]. Lawrence Brown, $\mathbb{R}^d$ içindeki kabul edilebilirliği, rastgele bir hareketin başlangıcının yakınına geri dönüp dönmediği sorusuna bağladı [@brown1971a]. E. J. G. Pitman'ın konum ve ölçek üzerine makalesi 1939 tarihlidir [@pitman1939].

## Buradan nereye

Bölüm 4, bir simetri koşulu altında en iyi olan testleri arar. Bölüm 8, fonksiyonlar ve yoğunluklar için minimaks riske bir alt sınır verir. Bölüm 12'de pürüzsüz bir modelin riskleri bir noktanın yakınında karşılaştırılır. Orada bir minimaks teoremi bütün kurallar için geçerlidir ve büzme yalnızca küçük bir küme üzerinde yarar sağlar.

## Başka kitaplar

Lehmann ve Casella, eşdeğişkenliği, Bayes kurallarını, minimaks kuralları ve büzmeyi Bölüm 3-5'te ele alır [@lehmann1998]. Bradley Efron ve Carl Morris'in Scientific American dergisindeki makalesi oyuncuların hikâyesini genel okura anlatır [@efronmorris1977].

## Lean

Mathlib'de `ProbabilityTheory.bayesRisk`, `ProbabilityTheory.minimaxRisk` ve @eq:dcsn-prior-bound eşitsizliği olan `ProbabilityTheory.iSup_bayesRisk_le_minimaxRisk` vardır. Bayes kestiricileri ve sonsal çekirdek de oradadır [@mathlib2026]. Kabul edilebilir kurallar, Stein özdeşliği ve sonlu bir $\Theta$ için minimaks teoremi yoktur.
