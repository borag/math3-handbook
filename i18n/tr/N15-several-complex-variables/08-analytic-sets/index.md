---
title: "Analitik kümeler"
source: content/N15-several-complex-variables/08-analytic-sets/index.md
source_hash: "10b8a102"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$w^2 = z^3$, $zw = 0$ ve $x^2 = y^2z$ denklemleri karmaşık noktalardan oluşan üç küme betimler. @fig:aset-three bunların gerçek noktalarını gösterir. Her küme noktalarının çoğunda pürüzsüzdür ve her birinin kötü noktaları vardır: bir köşe, bir kesişme ve iki yaprağın buluştuğu bütün bir doğru.

::: figure fig:aset-three {fig=n15-aset-three width=1.0 panels=3}
Üç kümenin gerçek noktaları. Solda: $w^2 = z^3$ sivri noktalı eğrisi. Ortada: $zw = 0$ haçı. Sağda: düşey $z$-ekseniyle, $-0.6 \le z \le 1$ için $x^2 = y^2z$ şemsiyesi. $z < 0$ için yalnızca eksenin gerçek noktaları vardır.
:::

Kapalı fonksiyon teoremi, bir sıfır kümesini, denklemlerin türevlerinin doğrusal bağımsız olduğu bir noktanın yakınında betimler. Öteki noktalarda ne söyleyebiliriz? Hangi noktalar pürüzsüzdür? Kümenin kaç denkleme ihtiyacı vardır ve boyutu nedir?

Bu bölümdeki cevabın iki yanı vardır. Geometri yanında, bir sıfır kümesi her noktanın yakınında parçaların sonlu bir birleşimidir ve her parça, bir $\mathbb{C}^d$'nin açık bir kümesi üzerinde sonlu sayıda yaprakla durur. Cebir yanında, küme bir filizler idealini belirler. Önceki bölüm bu ideallerin iyi davrandığını gösterdi ve burada Rückert'in bir teoremi, idealin ve kümenin, kuvvetler farkıyla, aynı bilgiyi içerdiğini söyler. İki yanı birlikte kullanarak bütün kümeleri inceleriz. Son hedef Chow teoremidir: projektif uzayda her analitik küme polinomlarla verilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sıfır kümesinin düzenli noktalarını ve indirgenemez bileşenlerini bulmak;
- $\mathbb{C}^n$'nin açık kümeleri arasındaki birebir holomorf bir dönüşümün holomorf bir tersi olduğunu ispatlamak;
- indirgenemez bir filizi, içinde sonlu sayıda yaprağı olan bir örtü olduğu koordinatlarla betimlemek;
- bir sıfır kümesi üzerinde hangi fonksiyonların sıfır olduğuna karar vermek ve kümenin boyutunu dört yoldan hesaplamak;
- holomorf fonksiyonları küçük boyutlu kümelerin üzerine genişletmek;
- projektif uzaydaki bir küme için izdüşümlerinden polinom denklemleri bulmak.

## Ön koşullar

Bölüm 1: @def:hsev-submanifold, @prop:hsev-equations, @thm:hsev-equivalent, @thm:hsev-identity, @thm:hsev-inverse, @thm:hsev-maximum. Bölüm 2: @thm:hart-riemann, @cor:hart-connected.

Bölüm 7'nin neredeyse tamamı: @cor:wprp-families, @lem:wprp-regular, @lem:wprp-good, @thm:wprp-preparation, @thm:wprp-division, @thm:wprp-noetherian, @cor:wprp-dimension, @lem:wprp-factors, @prop:wprp-coprime, @prop:wprp-discriminant, @lem:wprp-hensel, @thm:wprp-noether, @ex:wprp-umbrella, @ex:wprp-split.

N5: @prop:argp-univalent-derivative, @prop:cif-integral-holomorphic, @thm:laur-riemann-removable. A4: @thm:noeth-hilbert-basis, @prop:pring-irreducible-over-fraction-field. A5: @thm:sepn-primitive-element, @thm:sepn-multiple-root, @thm:splf-symmetric-fundamental.

A7: @def:prsp-krull-dimension, @thm:intx-integral-criteria, @cor:intx-dimension, @prop:pdec-minimal-exists, @prop:hsam-hypersurface, @thm:hsam-dimension.

Bu bölümde $n \ge 1$'dir ve $\Omega$, $\mathbb{C}^n$'de açık bir kümedir. Bir bölge açıktır, bağlantılıdır ve boş değildir. Başka bir merkez belirtilmedikçe polidisklerin merkezi $0$'dır. $0 \le d \le n$ olan bir $d$ sayısı için $z' = (z_1, \dots, z_d)$ ve $z'' = (z_{d + 1}, \dots, z_n)$ yazarız. Bölüm 7'de $z'$'nin $n - 1$ koordinatı vardı. $\mathbb{C}^0$ uzayı bir noktadır.

Programlar `examples/N15/analytic-sets/` içindedir.
