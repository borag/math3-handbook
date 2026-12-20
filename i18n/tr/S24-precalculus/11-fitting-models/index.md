---
title: "Hangi fonksiyon uyar? Verilerden ve yasalardan modeller"
source: content/S24-precalculus/11-fitting-models/index.md
source_hash: "584edb66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1600 yılında gökbilimciler altı gezegen tanıyordu. Her biri için Güneş'e olan ortalama $a$ uzaklığını (birim olarak Dünya'nın uzaklığı alınır) ve bir turun yıl cinsinden $T$ süresini biliyorlardı. Merkür için $a = 0.387$ ve $T = 0.241$, Mars için $a = 1.524$ ve $T = 1.881$, Jüpiter için $a = 5.203$ ve $T = 11.862$, Satürn için $a = 9.537$ ve $T = 29.457$'dir. Satürn, Güneş'e Dünya'dan 9.5 kat daha uzaktır ama yılı 29.5 kat daha uzundur. $T$'yi $a$'ya bağlayan bir kural var mı? Johannes Kepler böyle bir kuralı yıllarca aradı.

::: figure fig:fit-opening {fig=s24-fit-opening width=0.85}
1600 yılında bilinen altı gezegen. Yatay eksende Güneş'e olan $a$ uzaklığı (Dünya'nın uzaklığı birim), düşey eksende yıl cinsinden $T$ periyodu var. Noktalar yukarı doğru kıvrılan bir eğri üzerindedir. Bu hangi fonksiyondur?
:::

@fig:fit-opening içindeki resim altı noktayı gösteriyor. Noktalar düzgün bir eğri üzerindedir ama parabol, üstel fonksiyon ve daha birçok fonksiyon da yukarı doğru kıvrılır. Bu bölüm, veriler ya da bir durum için bir fonksiyon seçmekle ilgilidir. Bir modelin ailesini bir tablodan okumayı öğreniriz: farklarından, oranlarından ve doğru aileyi bir doğruya çeviren, logaritmik ölçekli iki çizimden. Sonra verilerle değil yasalarla model kurarız ve bir modelin ne kadar iyi uyduğunu ölçeriz. @sec:fit-power-laws kısmında gezegenler kurallarını ele verir.

::: note {for=teachers}
@sec:fit-differences ile @sec:fit-power-laws arasındaki kısımlar bir modelin ailesini bir tablodan okur: doğrular ve paraboller için farklar, üstel fonksiyonlar için oranlar ve yarı logaritmik çizim, kuvvet modelleri için log-log çizimi. @sec:fit-laws yasalardan model kurar ve birimlerini denetler. @sec:fit-residuals bir uyumu artıklarla değerlendirir ve en küçük kareler fikrini gösterir. Öğrenciler sık sık adımları eşit olmayan bir tablonun farklarını alır ya da bir sıcaklığın oda sıcaklığına göre fazlasının değil, kendisinin logaritmasını alır. Ayrıca bir modele, verilerinin çok dışında da güvenirler. Bir hesap tablosu zaman kazandırır ama öğrenciler her türden bir tabloyu elle hesaplamalıdır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. adımları eşit bir tablonun farklarından doğrusal ya da ikinci dereceden bir modelin uyup uymadığına karar vermek ve modeli bulmak;
2. oranlardan üstel bir modelin uyup uymadığına karar vermek, yarı logaritmik bir çizim yapmak ve doğrusundan büyüme çarpanını, başlangıç değerini ve ikiye katlanma süresini ya da yarı ömrü okumak;
3. log-log çizimi yapmak, bir kuvvet modelini bu çizimde bir doğru olarak tanımak ve üssü eğimden okumak;
4. bir açıklamadan ya da bir yasadan model kurmak, birimlerini denetlemek ve doğrusal, ikinci dereceden, üstel, kuvvet, periyodik ve lojistik modeller arasından seçim yapmak;
5. artıkları hesaplamak, ortalamaların noktasından geçen bir doğruyu elle uydurmak, bir artık grafiğini okumak, ekstrapolasyonun tehlikesini açıklamak ve en küçük karelerin ne anlama geldiğini söylemek.

## Başlamadan önce

S9'dan [[proportional-relationship|doğru orantı]] ve [[inverse-proportion|ters orantı]] gerekir. S14'ten [[slope-of-line|doğrunun eğimi]], [[scatter-plot|serpilme grafikleri]], iki grubun doğrusuyla @prop:trd-groups ile birlikte [[trend-line|eğilim doğruları]] ve [[linear-model|doğrusal model]] gerekir. S15'ten [[quadratic-function|ikinci dereceden fonksiyon]] gerekir. S18'den [[exponential-model|üstel model]], @thm:logl-product ve @thm:logl-power kurallarıyla [[logarithm|logaritma]], [[doubling-time|ikiye katlanma süresi]], [[half-life|yarı ömür]], [[semi-log-graph|yarı logaritmik grafik]] ve [[logarithmic-scale|logaritmik ölçek]] gerekir. S19'dan [[amplitude|genlik]] ve periyoduyla [[sinusoid|sinüs dalgası]] gerekir. S20'den [[difference-sequence|farklar]], @thm:npt-second ile [[second-differences|ikinci farklar]] ve [[geometric-sequence|geometrik diziler]] gerekir. Bu kitaptan @sec:twelve-functions içindeki on iki fonksiyon, @def:twf-logistic ile lojistik fonksiyon ve @sec:fdx-orbits içindeki Kepler yörüngeleri gerekir.
