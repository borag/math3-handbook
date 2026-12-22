---
title: "CW kompleksleri ve yüzeylerin sınıflandırılması"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/index.md
source_hash: "163b2135"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir noktayla başlayın. Bütün uçları bu noktada olan iki yay yapıştırın; sekiz şeklini elde edersiniz. Ona $a b a^{-1} b^{-1}$ ilmeği boyunca bir kare yapıştırın; simidi elde edersiniz (@fig:cw-opening). Her adım, boyutu bir fazla olan bir diski sınırı boyunca yapıştırır. Küreler, projektif uzaylar, çizgeler ve bütün kapalı yüzeyler bu yolla kurulur. Bu bölüm bu fikri CW kompleksi olarak kesinleştirir. Sonra çokgenlerin kelimelerini kullanarak bütün kapalı yüzeyleri listeler ve listedeki hiçbir iki yüzeyin aynı olmadığını ispatlar.

::: figure fig:cw-opening {fig=g5-cw-opening width=0.95}
Hücrelerinden simit. (a) Bir $v$ noktası, yani $0$-iskelet. (b) Uçları $v$'de olan $a$ ve $b$ ayrıtları, yani $1$-iskelet; bu, sekiz şeklidir. (c) $a b a^{-1} b^{-1}$ boyunca yapıştırılmış bir kare; bu, simidi verir.
:::

Hücrelerin alterne sayımı, burada $1 - 2 + 1 = 0$, ve yönlendirilebilirlik, bir uzayın hangi kapalı yüzey olduğunu belirler.

Kısım 5.1 hücreler yapıştırır ve küreleri onlardan kurar. Kısım 5.2 CW komplekslerini, iskeletlerini ve alt komplekslerini tanımlar ve gerçek ve karmaşık projektif uzayların hücrelerini verir. Kısım 5.3 kompakt bir kümenin sonlu sayıda hücreyle kesiştiğini, CW çiftlerinin homotopi genişleme özelliğine sahip olduğunu ve $S^\infty$'un büzülebilir olduğunu ispatlar. Kısım 5.4 temel grubun bir sunumunu hücrelerden okur. Kısım 5.5 çokgenlerin kelimelerini kapalı yüzeylere dönüştürür ve bağlantılı toplamı tanıtır. Kısım 5.6 kapalı yüzeylerin sınıflandırılmasını kesme ve yapıştırmayla ispatlar. Kısım 5.7 bunu pürüzsüz yüzeylerin cinsiyle karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- hücreler yapıştırarak uzaylar kurmak ve sonucu hücrelerden çıkan bir dönüşümle tanımak;
- CW kompleksinin tanımını iskeletleri, karakteristik dönüşümleri ve alt kompleksleriyle ifade etmek ve küreler, projektif uzaylar ve çarpımlar üzerinde hücre yapıları vermek;
- kompakt kümelerin sonluluğunu ve CW çiftlerinin homotopi genişleme özelliğini kullanmak;
- bir CW kompleksinin temel grubunun bir sunumunu hücrelerinden yazmak;
- bir çokgen kelimesinin Euler karakteristiğini ve türünü, elle ve Go paketi `surfaces` ile hesaplamak;
- bir kelimeyi kesme ve yapıştırmayla normal biçimine indirgemek ve yüzeyini adlandırmak;
- iki kapalı yüzeyin homeomorf olup olmadığına karar vermek.

## Ön koşullar

Bölüm 3'ten çizgelere ve maksimal ağaçlara (@def:svk-graph, @lem:svk-maximal-tree, @thm:svk-graph-free), [[cell-attachment|hücre yapıştırmaya]] ve bunun grup üzerindeki etkisine (@thm:svk-attach-cell, @prop:svk-higher-cells) ve değişmelileştirmeleriyle birlikte yüzeylerin gruplarına (@prop:svk-surfaces, @cor:svk-abelianization-distinguishes) ihtiyacınız var. Bölüm 2'den homotopi değişmezliğine (@thm:fgrp-homotopy-invariance) ve çemberin ve kürelerin gruplarına (@thm:fgrp-circle, @prop:fgrp-sphere) ihtiyacınız var. Bölüm 1'den diskin homotopi genişleme özelliğine (@thm:htpy-disc-hep), bölüm uzayları üzerindeki homotopilere (@lem:htpy-quotient-product) ve büzülebilir bir alt uzayın çökertilmesine (@thm:htpy-collapse) ihtiyacınız var. G1'den [[quotient-topology|bölüm uzaylarına]] ve yapıştırma uzaylarına (@thm:spq-quotient-universal, @def:spq-adjunction), varış topolojisine (@def:tmap-final), Hausdorff uzaylarındaki kompakt kümelere (@thm:tcpt-compact-closed, @thm:tcpt-homeomorphism) ve [[topological-manifold|manifoldlara]] (@def:ury-manifold) ihtiyacınız var.
