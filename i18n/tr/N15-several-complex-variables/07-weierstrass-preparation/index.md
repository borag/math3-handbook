---
title: "Weierstrass hazırlık teoremi ve yerel halkalar"
source: content/N15-several-complex-variables/07-weierstrass-preparation/index.md
source_hash: "145d7f92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek değişkenli holomorf bir fonksiyon, bir sıfırının yakınında, bir $z^k$ kuvveti ile sıfırı olmayan bir fonksiyonun çarpımıdır. Demek ki bu noktanın yakınında bütün fonksiyonların sıfırları aynı görünür. İki değişkenli fonksiyonların gösterecek daha çok şeyi vardır. $e^w - 1 - w + z$'nin sıfırları bir eğri, $zw$'nin sıfırları kesişen iki doğru, $w^2 - z^3$'ün sıfırları ise sivri noktası olan bir eğri oluşturur.

@fig:wprp-zeros bu fonksiyonların birincisine bakar. Sabit her $z$ için bu, $w$'nin bir fonksiyonudur. $z = 0$ için $w = 0$'da çift katlı bir sıfırı vardır. $z$, $0$'dan uzaklaşınca çift katlı sıfır iki sıfıra ayrılır ve ikisi de $|w| < 1$ diskinde kalır.

::: figure fig:wprp-zeros {fig=n15-wprp-zeros width=1.0}
Solda: $|z| = 0.25$ çemberi üzerinde 24 tane $z$ noktası. Sağda: $e^w - 1 - w + z$'nin $|w| < 1$ diskindeki sıfırları. Her $z$ iki sıfır verir. İki büyük nokta $z = 0.25$'e, iki halka $z = -0.25$'e aittir.
:::

$w$'ye göre 2. dereceden bir polinomun da iki sıfırı vardır. Küçük her $z$ için aynı sıfırları olan ve katsayıları $z$'ye göre holomorf olan böyle bir polinom var mıdır? Weierstrass'ın teoremi, her değişken sayısı ve her holomorf fonksiyon için evet der. Bu bölüm teoremi ispatlar ve sonuçlarını çıkarır.

Birinci sonuç, bölüm ve kalan için bir üst sınır veren bir kalanlı bölmedir. İkincisi cebirdir. Bir noktadaki yakınsak kuvvet serileri bir halka oluşturur ve bu halkanın, bir polinom halkasının birçok özelliği vardır: idealler sonlu üreteçlidir ve çarpanlar tek türlü belirlidir. Üçüncüsü limitler hakkındadır. Bir dizinin fonksiyonları bir noktanın yakınında bir doğrusal problemi çözüyor ve düzgün yakınsıyorsa limit de problemi çözer. Analitik kümeler ve demetler üzerine sonraki bölümler bu üç sonuca dayanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir fonksiyonun bir yönde sonlu sayıda sıfırı olacak biçimde koordinat seçmek;
- holomorf bir fonksiyonun yerine, bir sıfırının yakınında, bir değişkene göre bir polinom koymak ve katsayılarını hesaplamak;
- böyle bir polinoma bölmek ve sonucun hangi polidisk üzerinde ve hangi üst sınırla geçerli olduğunu söylemek;
- bir filizin indirgenemez olup olmadığına karar vermek ve filizlerin çarpanlarının tek türlü belirli olduğunu ispatlamak;
- bir fonksiyonu, verilen fonksiyonların bir bileşimi olarak, fonksiyona bağlı olmayan üst sınırlarla yazmak;
- $z$'ye göre kuvvet serileri üzerindeki bir polinomun köklerini $z^{1/d}$'ye göre seriler olarak yazmak;
- herhangi bir sıfır kümesinin bir noktasındaki halkayı, daha az değişkenli kuvvet serilerinin bir halkasıyla karşılaştırmak.

## Ön koşullar

Bölüm 1: @lem:hsev-termwise, @thm:hsev-equivalent, @thm:hsev-taylor, @thm:hsev-identity, @thm:hsev-maximum, @thm:hsev-weierstrass ve @thm:hsev-inverse. Bölüm bu kitaptan başka bir şey kullanmaz, dolayısıyla onu doğrudan Kısım 1.6'dan sonra okuyabilirsiniz.

N5: @thm:argp-power-sums, @prop:cif-integral-holomorphic, @prop:cif-zeros-isolated, @thm:laur-riemann-removable, @thm:gz-monodromy, @thm:cif-integral-formula.

A4: @prop:ufd-prime-criterion, @prop:noeth-factorization-exists, @cor:noeth-direct-sum, @prop:noeth-fg-module, @thm:pring-division, @thm:pring-ufd, @prop:pring-irreducible-over-fraction-field. A5: @prop:splf-newton-identities, @def:cgal-discriminant, @prop:cgal-cubic-formula, @thm:sepn-multiple-root. A6: @thm:jrad-nakayama.

A7: @thm:kpit-height, @def:rlr-regular-local, @def:rlr-regular-parameters, @thm:intx-integral-criteria, @cor:intx-dimension, @prop:intx-ufd-normal, @cor:acmp-embeds, @prop:acmp-power-series, @prop:flt-completion.

Bu bölümde $n \ge 1$'dir ve $\mathbb{C}^n$'nin bir noktası, $z' = (z_1, \dots, z_{n - 1})$ olmak üzere, $z = (z', z_n)$'dir. $\mathbb{C}^0$ uzayı bir noktadır ve onun üzerindeki bir fonksiyon bir sayıdır. $n = 2$ için koordinatlar $(z, w)$'dir. Başka bir merkez belirtilmedikçe bir $P = P' \times D$ polidiskinin merkezi $0$'dır. Burada $P'$, $\mathbb{C}^{n - 1}$'de bir polidisk ve $D = D(0, \rho)$ bir disktir. Kapalı bir kümenin yakınında holomorf olan bir fonksiyon, o kümeyi içeren bir açık küme üzerinde holomorftur. $|g|$'nin $P$ üzerindeki supremumu için $\sup_P |g|$ yazarız ve bu $\infty$ olabilir.

Programlar `examples/N15/weierstrass/` içindedir.
