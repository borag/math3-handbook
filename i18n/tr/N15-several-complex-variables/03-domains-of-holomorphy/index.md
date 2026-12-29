---
title: "Holomorfluk bölgeleri ve holomorf dışbükeylik"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/index.md
source_hash: "53500cb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde bir kuvvet serisi bir çemberin her noktasında durabilir.
$$ h(z) = \sum_{k \ge 0} z^{2^k} , \qquad \lvert z \rvert < 1 , $$ {#eq:dhol-gap}
fonksiyonu için @prop:gz-lacunary, birim çemberin hiçbir noktasının, içine $h$'nin genişlediği bir komşuluğu olmadığını gösterir. $\pi \cdot \frac{j}{2^m}$ açılarında, yarıçap üzerinde $k > m$ olan bütün terimler pozitiftir, dolayısıyla modül orada sınırsız büyür (@fig:dhol-gap). Bu açılar çemberde yoğundur.

::: figure fig:dhol-gap {fig=n15-dhol-gap width=0.95 panels=2}
$\sum z^{2^k}$'nin ilk 13 teriminin toplamı. Solda: yarıçapı 0.9 ve 0.99 olan çemberler üzerinde, açıya göre modül. 0.99 için olan eğrinin tepeleri daha yüksektir; en yükseği 0'dadır ve $\pi$'de büyük bir tepe vardır. Sağda: 0, $\frac{\pi}2$ ve $\frac{3\pi}4$ açılarındaki yarıçaplar üzerinde modül, $\lvert z \rvert = 1 - 2^{-m}$ içindeki $m$ sayısına göre. $m = 6$'dan 10'a kadar her adımda yaklaşık 1 büyür.
:::

Demek ki disk, $h$'nin yaşadığı yerin tam kendisidir. Aynısı düzlemin her açık kümesi için doğrudur: üzerindeki en az bir fonksiyon daha ileri gidemez. İki değişken için bu yanlıştır. @thm:hart-figure gereğince bir Hartogs şekli üzerindeki her holomorf fonksiyon bidiske genişler, dolayısıyla Hartogs şekli hiçbir fonksiyonun yaşadığı yerin tam kendisi değildir.

Bu bölüm, $\mathbb{C}^n$'nin hangi açık kümelerinin daha ileri gidemeyen bir fonksiyon taşıdığını sorar. Cartan ile Thullen'in cevabı sınırdan söz etmez. İçerideki kompakt kümelerden söz eder. Bir $K \subset \Omega$ kompakt kümesi alın ve $\mathcal{O}(\Omega)$'daki hiçbir fonksiyonun $K$ üzerindekinden daha büyük olmadığı bütün noktaları ekleyin. Sonuç her zaman kompaktsa bir fonksiyon sınırın tamamında durur. En az bir $K$ için kompakt değilse bütün fonksiyonlar birlikte genişler.

Bu koşul kontrol edilebilir. Dışbükey kümeler, çarpımlar, kesişimler ve $\lvert f_j \rvert < 1$ eşitsizlikleriyle verilen kümeler için sağlanır. Bir tam Reinhardt bölgesi için bu koşul logaritmalardaki dışbükeyliktir, yani Bölüm 2'nin koşuludur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun daha ileri gidememesinin ne anlama geldiğini ve bunun için neden iki açık kümeye, $V$ ve $W$'ye, ihtiyaç duyulduğunu kesin olarak söylemek;
- basit kompakt kümelerin holomorf dışbükey örtüsünü hesaplamak ve ondan bir bölgenin holomorfluk bölgesi olmadığını görmek;
- Cauchy kestirimleriyle, bir örtünün bir noktasında bütün fonksiyonları aynı polidiske genişletmek;
- Cartan ile Thullen'in teoremini ispatlamak ve sınırın tamamında duran bir fonksiyon kurmak;
- verilen bir kümenin holomorfluk bölgesi olduğunu dışbükeylikle, fonksiyonlarla ya da logaritmalarla göstermek;
- $\mathbb{C}^2$'deki bazı eğriler için polinomlara göre dışbükey olup olmadıklarına karar vermek.

## Ön koşullar

Bölüm 1'den şunları kullanırız:

- polidisk ve simit, @def:hsev-polydisc, ve geometrik seri @eq:hsev-geometric;
- @thm:hsev-taylor ve Cauchy kestirimleri, @prop:hsev-estimates;
- @thm:hsev-identity, @thm:hsev-maximum, @thm:hsev-weierstrass ve @eq:hsev-exhaustion içindeki $K_m$ kümeleri;
- @thm:hsev-inverse, @def:hsev-biholomorphic ve, bir kısımda ve bir alıştırmada, @def:hsev-submanifold.

Bölüm 2'den şunları kullanırız:

- @def:hart-figure, @thm:hart-figure ve @cor:hart-isolated;
- Reinhardt bölgeleri, @def:hart-reinhardt, ile birlikte @lem:hart-tori, @thm:hart-laurent, @def:hart-log-convex, @prop:hart-log-convex ve @thm:hart-reinhardt;
- @ex:hart-bidiscs ve, alıştırmalar için, @lem:hart-abel ile @exr:hart-triangle içindeki üçgen.

Tek değişken için teoriyi N5 verir: @prop:gz-lacunary, @cor:cif-maximum-boundary ile birlikte @thm:cif-maximum-modulus, @thm:argp-open-mapping, @thm:laur-riemann-removable ve, sonsuz çarpımlar için, @thm:ent-product-convergence ile @eq:ent-product-bound kestirimi. N7'den kapalı dışbükey kümeleri, @cor:hahn-closed-convex, ve kapalı dışbükey örtüyü, @def:wtop-closed-convex-hull, kullanırız.

Önceki gibi $P(a, r)$ bir açık polidisktir ve $\overline{P}(a, r)$ onun kapanışıdır. İki değişken için $(z, w)$ yazarız ve $\Delta^2$ birim bidisktir. Bir açık kümenin *bileşeni*, bağlantılı bir bileşenidir. Yine açıktır, çünkü yuvarlar bağlantılıdır. Programlar `examples/N15/hulls/` içindedir.
