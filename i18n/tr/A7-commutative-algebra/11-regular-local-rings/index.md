---
title: "Düzenli yerel halkalar"
source: content/A7-commutative-algebra/11-regular-local-rings/index.md
source_hash: "824dcd6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y^2 = x^3$ eğrisinin, @fig:rlr-opening içinde $\mathbb{R}$ üzerinde görüldüğü gibi, orijinde bir sivri noktası vardır, $(1, 1)$'de ise eğri pürüzsüzdür. $\mathbb{F}_5$ gibi bir cisim üzerinde ne resim ne de limit vardır, ama denklem aynıdır. Yine de her noktanın yerel halkası vardır. Bu halka bir sivri noktayı pürüzsüz bir noktadan nasıl ayırt edebilir?

::: figure fig:rlr-opening {fig=a7-rlr-opening width=0.5}
$y^2 = x^3$'ün gerçek noktaları. Pürüzsüz $(1, 1)$ noktasında eğrinin $2(y - 1) = 3(x - 1)$ teğet doğrusu vardır. Orijinde bir sivri noktası vardır ve hiçbir doğrusal terim tek başına onu betimlemez.
:::

Yanıt iki sayıyı karşılaştırır. Biri yerel halkanın Krull boyutudur. Öbürü, maksimal idealinin üreteçlerinin en az sayısıdır ve daha büyük olabilir. Bu ikisi çakıştığında yerel halka düzenlidir. Düzenli yerel halkalar tamlık bölgeleridir ve ilişkili dereceli halkaları polinom halkalarıdır. Türevlerden oluşan matrisler onları saptar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yerel halkanın kotanjant uzayını ve gömme boyutunu denklemlerin doğrusal kısımlarından hesaplamak;
- bir yerel halkanın düzenli olup olmadığına karar vermek ve $k[x_1, \dots, x_n]$'nin maksimal ideallerdeki yerelleştirmelerinin düzenli olduğunu ispatlamak;
- düzenli bir yerel halkanın bir tamlık bölgesi olduğunu ve ilişkili dereceli halkasının bir polinom halkası olduğunu ispatlamak;
- bölüm halkalarına ve tamlamaya geçmek için düzenli parametre sistemlerini kullanmak;
- bir varyetenin tekil noktalarını Jacobi matrisinin rankından bulmak ve ölçütün hangi denklemlere ihtiyaç duyduğunu söylemek;
- düzenli halkanın ne olduğunu ve onunla ilgili hangi olguların Serre teoremine dayandığını ifade etmek.

## Ön koşullar

A6'dan, bir yerel halka üzerindeki minimal üreteç kümeleriyle birlikte Nakayama lemması (Bölüm 12) gerekir. A5'ten [[formal-derivative|formal türev]] ve [[perfect-field|mükemmel cisimler]] (Bölüm 4) gerekir. Bu kitaptan [[ring-localization|yerelleştirmeler]] (Bölüm 2) ve afin bölgelerin boyutuyla birlikte Nullstellensatz (Bölüm 6) gerekir. Asaldan kaçınma ile Krull'un yükseklikler üzerine teoremleri (Bölüm 7) ve bir yerel halkanın [[adic-completion|tamlaması]] (Bölüm 8) da gerekir. Bölüm 9 boyut teoremini, [[system-of-parameters|parametre sistemlerini]] ve [[associated-graded-ring|ilişkili dereceli halkayı]] sağlar. [[discrete-valuation-ring|Ayrık değerleme halkaları]] Kısım 10.1-10.3'ten gelir.
