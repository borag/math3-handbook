---
title: "Veriden geçen doğrular: saçılım grafikleri ve eğilim doğruları"
source: content/S14-linear-functions/09-trend-lines/index.md
source_hash: "98184dc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sekiz öğrenci kulaç uzunluğunu ve boyunu santimetre cinsinden ölçüyor. Kulacı daha uzun olan bir kişi daha uzun boylu da mıdır? Veriler tabloda veriliyor.

| kulaç (cm) | 150 | 154 | 158 | 162 | 164 | 166 | 168 | 174 |
|---|---|---|---|---|---|---|---|---|
| boy (cm) | 152 | 154 | 160 | 158 | 163 | 170 | 166 | 173 |

Her öğrenci bir sayı ikilisi verir, bu yüzden her öğrenci koordinat düzleminde bir noktadır. @fig:trd-opening sekiz noktayı gösteriyor.

::: figure fig:trd-opening {fig=s14-trd-opening width=0.6}
Sekiz öğrencinin kulaç uzunluğu ve boyu, her öğrenci için bir nokta. Noktalar tek bir doğru üzerinde durmaz ama sol alttan sağ üste doğru yükselir ve kesikli çizgiyle gösterilen $y = x$ doğrusuna yakın durur.
:::

Noktalar tek bir doğru üzerinde değil. Gerçek veriler nadiren öyle olur. Ama bir doğruyu yakından izlerler: boy, yaklaşık olarak kulaç uzunluğudur. Bu bölümde böyle bir doğru çizeceğiz, denklemini bulacağız, doğrunun veriye ne kadar iyi uyduğunu ölçeceğiz ve onunla tahminler yapacağız.

::: note {for=teachers}
Bu bölüm saçılım grafiğini ve eğilim doğrusunu tanımlar ve bunlar hakkında üç sonuç ispatlar. Ortalama noktası, en küçük ve en büyük değerler arasında yer alır. Eşit büyüklükte iki grubun ortalama noktalarından geçen doğru, bütün verinin ortalama noktasından geçer. Bir doğrunun düşey hataları, ancak ve ancak doğru ortalama noktasından geçiyorsa toplamda 0 eder. Son kısımda eğim, değişim oranı olarak ele alınır ve verinin içindeki tahminler, verinin çok dışındaki tahminlerden ayrılır. Sık görülen hatalar şunlardır: noktaları bir çizgi grafiği gibi birleştirmek, noktaların çoğunun bir yanda kaldığı bir doğru çizmek, işareti yanlış bir hata hesaplamak ve bir eğilimin bir neden gösterdiğine inanmak.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir saçılım grafiği çizmek ve noktalarının yükselip yükselmediğini, alçalıp alçalmadığını ya da hiçbir eğilim göstermediğini söylemek;
- bir veri kümesinin ortalama noktasını bulmak;
- iki grubun ortalama noktalarından geçen bir eğilim doğrusu çizmek ve denklemini bulmak;
- bir eğilim doğrusunun hatalarını hesaplamak ve doğrunun veriye ne kadar iyi uyduğunu yargılamak;
- bir eğilim doğrusuyla tahmin yapmak ve bir tahmine ne zaman güvenilmemesi gerektiğini söylemek;
- iki nicelik arasındaki bir eğilimin, birinin ötekine neden olduğunu göstermediğini açıklamak.

## Başlamadan önce

Bölüm 3 ve 4'ten $y = mx + b$ denklemini, iki noktadan geçen doğruyu ve [[linear-interpolation]] yöntemini bilmeniz gerekir. Bölüm 2'den [[slope-of-line|eğimi]] değişim oranı olarak bilmeniz gerekir. S13'ten bir sayı listesinin ortalamasını bilmeniz gerekir: sayıların toplamının, kaç sayı olduğuna bölümü. S9'dan günde kaç santimetre gibi bir [[rate]] kavramını bilmeniz gerekir.
