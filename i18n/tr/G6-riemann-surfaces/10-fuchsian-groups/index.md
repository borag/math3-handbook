---
title: "Hiperbolik yüzeyler ve Fuchs grupları"
source: content/G6-riemann-surfaces/10-fuchsian-groups/index.md
source_hash: "df3a2ca2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hemen hemen her Riemann yüzeyi, diskin bir otomorfizmalar grubuna göre bölüm uzayıdır. Bu bölüm bu grupları inceler. Diskin tek bir çokgenin kopyalarıyla döşenmesi (@fig:fuch-opening) bir grubu gösterir: grubun elemanları karoları hareket ettirir ve kenarları yapıştırılmış tek bir karo, yüzeyin kendisidir. Karonun açıları alanı ve cinsi verir. Aynı yöntemler modüler gruba ve bölüm uzayları modüler eğriler olan alt gruplarına uygulanır.

::: figure fig:fuch-opening {fig=g6-fuch-opening width=0.75}
Diskin, açıları $\frac{\pi}{4}$ olan düzgün sekizgenlerle döşenmesi. Bütün sekizgenler hiperbolik metrikte birbirine eştir. Kenarları yapıştırılmış boyalı sekizgen, cinsi $2$ olan bir yüzeydir.
:::

Kısım 10.1 çokgenlerin alanlarını hesaplar ve sekizgeni kurar. Kısım 10.2 Fuchs gruplarını tanımlar. Kısım 10.3 her grup için bir karo, Kısım 10.4 açıları uygun olan her çokgen için bir grup bulur. Kısım 10.5 bir karonun alanını hesaplar ve en küçüğünü bulur. Kısım 10.6 bölüm uzaylarını Riemann yüzeyi yapar ve modüler eğrilerin cinsini hesaplar. Kısım 10.7, cinsi $g$ olan kaç yüzey olduğunu sorar. Kısım 10.8 modüler formlara, Kısım 10.9 G2'nin döşemelerine bir bağlantıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir jeodezik çokgenin alanını açılarından hesaplamak;
- $\operatorname{PSL}(2, \mathbb{R})$'nin bir elemanının tipine karar vermek ve ayrık bir grubun ne olduğunu açıklamak;
- Dirichlet bölgelerini bulmak ve bir noktayı elle ve Go paketi `fuchsian` ile modüler bölgeye indirgemek;
- kenar eşleştirmesi olan bir çokgenin bir karo olduğunu göstermek için Poincaré teoremini kullanmak;
- alanı imzadan hesaplamak ve onunla Hurwitz sınırını ispatlamak;
- bir modüler eğrinin cinsini hesaplamak;
- bütün simitlerin kümesini betimlemek ve daha büyük cinsli yüzeylerin parametrelerini saymak.

## Ön koşullar

Bu ciltten hiperbolik metriğe ve bölüm uzaylarının listesine (@prop:unfm-hyperbolic-metric, @thm:unfm-quotients), Riemann-Hurwitz formülüne (@thm:brc-riemann-hurwitz), Hurwitz sınırının durum listesine (@thm:brc-hurwitz-bound) ve büyük derece için Riemann-Roch teoremine (@prop:rroc-large-degree) ihtiyacınız var. N5'ten Möbius dönüşümlerinin tiplerine (@thm:conf-types) ve kafesleriyle birlikte $j$-değişmezine (@def:ell-j-invariant, @prop:ell-similar-lattices) ihtiyacınız var. G5'ten örtü dönüşümlerine ve yükseltmelere (@cor:covr-simply-connected-lift) ve çokgenlerden yapıştırılan yüzeylere (@prop:svk-surfaces, @thm:cw-classification) ihtiyacınız var. Bir alıştırma, @exr:fuch-klein-modular, ayrıca Bölüm 8'i kullanır (@prop:acrv-genus-three).
