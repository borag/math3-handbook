---
title: "Eğriler için Riemann-Roch"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/index.md
source_hash: "5e99488b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pürüzsüz bir projektif $C$ eğrisi ve onun üzerinde bir $P$ noktası alın. Her $n$ için, $P$'de mertebesi en çok $n$ olan bir kutbu olan ve başka kutbu olmayan fonksiyonları sayarız. Doğru üzerinde sayı $n + 1$'dir. Sonsuzda bir noktası olan $y^2 = x^5 + 1$ eğrisi üzerinde sayım iki kez bir adım atlar (@fig:rrcv-gaps). Ondan sonra her seferinde bir artar ve doğru üzerindeki sayımın iki altında kalır. Eksik iki adım neyi ölçer?

::: figure fig:rrcv-gaps {fig=g14-rrcv-gaps width=0.95}
$y^2 = x^5 + 1$'in sonsuzdaki noktası için $L(nP)$'nin boyutu. Hiçbir fonksiyonun orada $1$ ya da $3$ mertebeli bir kutbu yoktur. Kesikli çizgi, $g = 2$ ile $n + 1 - g$'dir ve $n = 3$'ten başlayarak boyutu verir.
:::

$g = h^1(C, \mathcal{O}_C)$ cinsini ölçerler; cins noktaya değil, eğriye aittir. Riemann-Roch teoremi, her doğru demeti için kesitler uzayının boyutunu verir. Derecesi $d$ olan bir doğru demeti için bu, $d + 1 - g$ artı sıfırları önceden verilmiş diferansiyel formların bir uzayının boyutudur.

Kohomolojiyle teorem iki yarıya ayrılır. Birincisi $\chi(\mathcal{L}) = d + 1 - g$'dir ve bunu $d$'nin tanımı yaparız. Asıl iş, bu dereceyi hesaplayan kurallardadır. İkincisi, $H^1$'i formlara çeviren, Bölüm 5'in dualitesidir. İki yarı da pürüzsüz bir eğri ya da cebirsel kapalı bir cisim gerektirmez.

Sonra eğrileri projektif uzaya gömer; tekil eğrileri, eğriler arasındaki dönüşümleri, kanonik eğrileri ve vektör demetlerini inceleriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cisim üzerindeki herhangi bir projektif eğri üzerinde bir vektör demetinin derecesini hesaplamak;
- yerel serbest demetler için Riemann-Roch teoremini ifade etmek ve ispatlamak;
- bir doğru demetinin bol mu, global üreteçli mi, çok bol mu olduğuna dereceden karar vermek;
- cinsi $0$ olan eğrileri ve cinsi $1$ olup bir rasyonel noktası olan eğrileri herhangi bir cisim üzerinde betimlemek;
- düğümleri ve sivri noktaları olan bir eğrinin cinsini, Picard grubunu ve dualleyici demetini bulmak;
- Hurwitz formülünü her karakteristikte kullanmak;
- cinsi $3$, $4$ ve $5$ olan kanonik eğrilerin denklemlerini bulmak.

## Ön koşullar

Bölüm 1'den direkt görüntüler (@prop:shfc-direct-image, @cor:shfc-leray), bir $H^1$ olarak Picard grubu (@cor:shfc-picard) ve genişlemeler (@prop:shfc-ext-one) gerekir.

Bölüm 2'den @thm:cech-compare, izdüşüm formülü (@prop:cech-projection) ve düz taban değişimi (@thm:cech-flat-base-change) gerekir. Çözümler ayrıca çarpımları (@thm:cech-kunneth) kullanır.

Bölüm 3'ten @cor:cpsp-numbers, tam kesişimler (@thm:cpsp-intersection) ve doğru üzerindeki demetler (@def:cpsp-splitting-type, @thm:cpsp-splitting) gerekir.

Bölüm 4'ten Euler karakteristikleri (@prop:sfin-euler), dévissage (@lem:sfin-devissage) ve aritmetik cins (@def:sfin-arithmetic-genus, @eq:sfin-plane-genus) gerekir. Ayrıca @thm:sfin-serre, @thm:sfin-proper, @cor:sfin-functions ve bol demetler (@thm:sfin-ample, @prop:sfin-ample-finite, @cor:sfin-ample-reduced) gerekir.

Bölüm 5'ten dualleyici demet (@def:sdua-dualizing, @cor:sdua-smooth, @eq:sdua-hypersurface, @eq:sdua-complete-intersection, @prop:sdua-finite) ve dualite (@prop:sdua-cm-rules, @thm:sdua-duality) gerekir. Ayrıca rezidüler (@prop:sdua-repartitions, @thm:sdua-residues, @ex:sdua-node-cusp) gerekir.

G13'ten doğru demetleri ve bölenler (@thm:lbd-cartier-pic, @thm:lbd-factorial, @prop:lbd-zeros, @thm:lbd-maps, @thm:lbd-ample, @lem:lbd-ample-rules) gerekir. Morfizmalar için @prop:mph-closed-points, @thm:mph-fibre-dimension, @thm:mph-normalization, @thm:mph-affine-local, @prop:vlc-constants, @prop:vlc-proper-rules, @prop:qcoh-nakayama, @thm:qcoh-serre ve @ex:flm-conic gerekir. Diferansiyeller için @lem:smo-det, @prop:smo-fields ve @thm:smo-sequences gerekir.

A6'dan @thm:flen-length-additive ve @thm:jrad-nakayama, A7'den @thm:pdec-zero-divisors ve @prop:kpit-avoidance gerekir.

Bölüm, sonuçlarını G7 ile karşılaştırır: bölenler (@thm:cdiv-degree, @thm:cdiv-riemann-roch, @thm:cdiv-hurwitz), repartisyonlar (@def:cdiv-repartition, @def:cdiv-index, @prop:cdiv-index, @prop:cdiv-canonical) ve düzlem eğrileri (@def:blw-delta, @thm:blw-genus). Buradaki hiçbir ispat bunlara bağlı değildir.
