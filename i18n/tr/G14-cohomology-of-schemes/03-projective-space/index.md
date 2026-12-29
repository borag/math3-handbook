---
title: "Projektif uzayın kohomolojisi"
source: content/G14-cohomology-of-schemes/03-projective-space/index.md
source_hash: "9452335a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç değişkenli, derecesi $m$ olan $\binom{m+2}{2} = \frac{(m+2)(m+1)}{2}$ tek terimli vardır. Formül $m$'nin bir polinomudur, dolayısıyla negatif sayıları da yerine koyabiliriz:

| $m$ | $-6$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\binom{m+2}{2}$ | $10$ | $6$ | $3$ | $1$ | $0$ | $0$ | $1$ | $3$ | $6$ | $10$ | $15$ |

Derecesi $-5$ olan hiçbir tek terimli yoktur. Ama $6$ değeri pozitif bir tam sayıdır, yani bir sayma sorusunun cevabına benzer. Neyi sayar?

$H^2(\mathbb{P}^2, \mathcal{O}(-5))$'in boyutunu sayar ve bir taban, $a, b, c \geq 1$ ve $a + b + c = 5$ olan altı $x^{-a}y^{-b}z^{-c}$ tek terimlisinin kümesidir (@fig:cpsp-plane). Tablonun sağ yarısı $H^0$, sol yarısı $H^2$, polinom ise Euler karakteristiğidir.

::: figure fig:cpsp-plane {fig=g14-cpsp-plane width=0.9}
Sağa doğru $h^0(\mathbb{P}^2, \mathcal{O}(m))$ sayıları, sola doğru $h^2(\mathbb{P}^2, \mathcal{O}(m))$ sayıları. Eğri $\frac{(m+2)(m+1)}{2}$'dir. Resim $m = -\frac{3}{2}$'ye göre simetriktir. $m = -1$ ve $m = -2$'de bütün gruplar $0$'dır.
:::

$\mathbb{P}^n$ üzerinde de aynısı olur: $\mathcal{O}(m)$'nin yalnızca $H^0$ ve $H^n$ grupları sıfırdan farklı olabilir, ikisinin de tek terimlilerden oluşan bir tabanı vardır ve bu iki taban birbirinin dualidir. Bu, tek terimlilerden oluşan bir kompleksle yapılan tek bir hesaptır ve her halka üzerinde geçerlidir. Bu bölümde onu tam kesişimler için, diferansiyel formlar için, projektif doğru üzerindeki vektör demetleri için ve herhangi bir taban üzerindeki projektif lif demetleri için kullanırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- herhangi bir $A$ halkası üzerinde bütün $H^i(\mathbb{P}^n_A, \mathcal{O}(m))$ gruplarının tabanlarını yazmak ve $H^0$'ı $H^n$ ile eşlemek;
- bir $X$ tam kesişimi için $\mathcal{O}_X(m)$'nin kohomolojisini hesaplamak ve bununla bazı eğrilerin tam kesişim olmadığına karar vermek;
- bütün $h^q(\mathbb{P}^n, \Omega^p(m))$ sayılarını Koszul kompleksinden bulmak;
- $\mathbb{P}^1$ üzerindeki bir vektör demetini bir ispatla ve bir matris algoritmasıyla doğru demetlerine parçalamak ve $\mathbb{P}^n$ üzerinde bir vektör demetinin parçalanıp parçalanmadığını test etmek;
- bir projektif lif demeti için $\mathcal{O}(m)$'nin yüksek direkt görüntülerini bulmak.

## Ön koşullar

Bölüm 1'den, boyutun üzerindeki derecelerde sıfır olma (@thm:shfc-vanishing), kapalı bir alt küme üzerindeki bir demetin kohomolojisi (@eq:shfc-closed) ve yüksek direkt görüntüler (@cor:shfc-leray) gerekir. $H^1$'deki sınıflar olarak genişlemeler (@prop:shfc-ext-one) ve kalınlaştırmalar üzerindeki doğru demetleri (@prop:shfc-thickening-picard) de gerekir. Bölüm 2'den, bir afin örtünün alterne Čech kompleksi (@prop:cech-alternating, @thm:cech-compare, @cor:cech-bound) ve onun geri çekmesi (@eq:cech-pullback) gerekir. Direkt görüntüler (@thm:cech-direct-image, @prop:cech-projection), düz taban değişimi (@thm:cech-flat-base-change) ve kup çarpımları (@eq:cech-cup) da gerekir.

G13'ten, bir dereceli modülün demeti ve burgu demetleri (@def:qcoh-graded, @lem:qcoh-graded-pieces, @thm:qcoh-serre), demetler için Nakayama lemması (@prop:qcoh-nakayama) ve bir cisim üzerindeki şemaların boyutu (@prop:mph-dimension, @prop:mph-dimension-local) gerekir. $\mathbb{P}^n$ üzerindeki doğru demetleri (@cor:lbd-pic-pn) ve projektif lif demetleri (@def:fop-projective-bundle, @pit:fop-bundle) de gerekir. Diferansiyeller için Euler dizisi ve kanonik demet (@thm:smo-euler, @lem:smo-det, @def:smo-canonical, @thm:smo-adjunction) ve konormal dizi (@eq:smo-conormal-exact) gerekir.

A6'dan, dış kuvvetlerin tabanları ve determinantlar (@thm:talg-exterior-basis, @prop:talg-det-top) ve sonlu modüllerin örten endomorfizmaları (@prop:talg-surjective-injective) gerekir. A10'dan bir düzenli dizinin Koszul kompleksi gerekir (@eq:exto-koszul-d, @thm:exto-koszul-regular). A4'ten, bir esas ideal bölgesi üzerindeki modüller (@cor:snf-torsion-free) ve polinom halkalarında tek türlü çarpanlama (@cor:pring-z-ufd) gerekir. A7'den $A/(f)$'nin boyutu gerekir (@prop:hsam-hypersurface).

Bazı yerler, Bölüm 2'nin örnekleriyle (@ex:cech-line, @ex:cech-three-pieces, @ex:cech-pairing, @ex:cech-not-flat, @ex:cech-plane-curve), burulmuş kübikle (@ex:lbd-twisted-cubic) ve G7'deki cinsle (@thm:cdiv-plane-genus) karşılaştırma yapar.
