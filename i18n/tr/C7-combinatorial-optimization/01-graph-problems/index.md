---
title: Çizge problemleri ve iyi bir algoritmanın ne olduğu
source: content/C7-combinatorial-optimization/01-graph-problems/index.md
source_hash: "82dacc37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:gopt-opening sekiz kasabayı ve on iki yolu gösterir. A'dan G'ye en kısa rota hangisidir? Hangi yollar bütün kasabaları en az parayla bağlar? Her kasabayı bir kez ziyaret edip eve dönen en kısa gezi nedir? Kâğıt kalemle başlayabilirsiniz, çünkü her sorunun yalnızca sonlu sayıda adayı vardır.

::: figure fig:gopt-opening {fig=c7-gopt-opening width=0.8}
Sekiz kasaba ve on iki yol. Bir yolun yanındaki sayı, kilometre olarak uzunluğudur. Resim bir ızgara üzerindedir ve her uzunluk, iki ucun yatay ve düşey uzaklıklarının toplamıdır.
:::

Zorluk, adayların sayısıdır. Sekiz kasaba için 2520 tur, otuz kasaba için ise $10^{30}$'dan fazla tur vardır. Hiçbir bilgisayar bunların hepsini denemez. Bazı sorular için çok daha hızlı bir yöntem vardır, başkaları için kimse böyle bir yöntem bilmez ve bu iki tür haritada birbirine benzer.

Kısım 1.1 harita hakkında beş soru sorar. Kısım 1.2 bunlara ortak bir biçim verir, Kısım 1.3 ise iyi bir algoritmanın ne olduğunu söyler. Kısım 1.4'te “hayır” cevabı bir sertifika alır. Kısım 1.5 en iyi çözümün değerini çözümün kendisine dönüştürür. Kısım 1.6, en iyi bilinmediğinde bir cevabın en iyiye ne kadar yakın olduğunu sorar. Kısım 1.7 bir problemi, başka bir problem için yazılmış bir yordamla çözer. Kısım 1.8, bir problem için, en iyiye istediğiniz kadar yaklaşır. Kısım 1.9 beş soruyu bir programa verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir soruyu temel küme, olurlu kümeler ailesi ve maliyetler olarak yazmak, büyüklüğünün ne olduğunu söylemek ve bir algoritmayı küçük örneklerde eksiksiz aramayla karşılaştırarak test etmek;
- polinom zamanlı algoritmaları güçlü polinom zamanlı olanlardan ayırt etmek ve bir çalışmadaki sayıların uzunluğunu izlemek;
- iki parçalı bir eşleme probleminin ve bir eşitsizlik sisteminin “hayır” cevabı için kısa bir sertifika vermek;
- bir yordam yalnızca optimal değeri verdiğinde optimal bir çözüm bulmak ve çözümleri bir problemden öbürüne iki yönde de taşımak;
- maksimal bir eşlemeden elde edilen köşe örtüsünün, en küçük büyüklüğün en çok iki katı olduğunu ispatlamak;
- sırt çantası probleminde en iyi değere, farkı seçilen bir yüzdeyi aşmayacak kadar yaklaşmak.

## Ön koşullar

D1'den en kısa yollar, en küçük kapsayan ağaçlar ve eşlemeler gerekir (@alg:dijkstra, @alg:kruskal, @def:matching). D12'den [[polynomial-time|polinom zaman]] (@def:npc-class-p), sertifikalarıyla birlikte NP ve coNP sınıfları (@def:npc-verifier, @def:npc-class-np) ve sırt çantası problemi (@def:dyp-knapsack) gerekir. Determinantlar ve Cramer kuralı A1'den (@cor:cramer), Farkas lemması ise C4'ten (@cor:cvxs-farkas-inequalities) gelir.
