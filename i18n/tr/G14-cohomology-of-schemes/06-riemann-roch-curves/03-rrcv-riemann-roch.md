---
title: "Riemann-Roch teoremi"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/03-rrcv-riemann-roch.md
source_hash: "0b57a0e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

Derece bize $\chi(\mathcal{E})$'yi, dualite ise $h^1(\mathcal{E})$'nin ne olduğunu söyler. Boş olmayan her projektif şemanın bir $\omega^\circ$ [[dualizing-sheaf|dualleyici demeti]] olduğunu (@def:sdua-dualizing) ve $p_a = 1 - \chi(\mathcal{O}_C)$'nin aritmetik cins olduğunu (@def:sfin-arithmetic-genus) hatırlayın.

::: lemma lem:rrcv-cm (Gömülü noktalar) {lean="none: left to a later pass"}
Bir $C$ eğrisinin ancak ve ancak Cohen-Macaulay ise gömülü noktası yoktur. Özel olarak indirgenmiş bir eğri Cohen-Macaulay'dir.
:::

::: proof
$C$ Cohen-Macaulay ise @prop:sdua-cm-rules önermesinin 2. maddesi gereğince gömülü noktası yoktur. Şimdi $C$'nin gömülü noktası olmadığını varsayalım ve $P$ kapalı bir nokta olsun. $B = \mathcal{O}_{C, P}$'nin bütün ilişkili asalları minimaldir. $C$'nin bütün bileşenlerinin boyutu $1$ olduğundan $\mathfrak{n}$ maksimal ideali minimal değildir. Asaldan kaçınma (@prop:kpit-avoidance) gereğince $\mathfrak{n}$'nin, ilişkili asalların dışında bir elemanı vardır ve bu eleman sıfır bölen değildir (@thm:pdec-zero-divisors). Demek ki $B$'nin derinliği $1 = \dim B$'dir. Gerisini @prop:sdua-cm-rules önermesinin 5. maddesi verir. İndirgenmiş bir halkanın gömülü asalı yoktur.
:::

Sıradaki ifade, **eğri üzerindeki demetler için Riemann-Roch teoremi**dir (Riemann-Roch theorem for sheaves).

::: theorem thm:rrcv-riemann-roch (Demetler için Riemann-Roch) {lean="none: Mathlib has no dualizing sheaves"}
$C$, bir $k$ cismi üzerinde, dualleyici demeti $\omega^\circ$ olan bir eğri olsun. $\mathcal{E}$, $C$ üzerinde rankı $r$ olan yerel serbest bir demet, $\mathcal{L}$ de $C$ üzerinde bir tersinir demet olsun.

1. Şu geçerlidir:
$$ h^0(\mathcal{E}) - \dim_k\operatorname{Hom}(\mathcal{E}, \omega^\circ) = \deg\mathcal{E} + r(1 - p_a) . $$ {#eq:rrcv-riemann-roch}

2. $\omega^\circ$ tersinir ise $\deg\omega^\circ = 2p_a - 2$'dir ve
$$ h^0(\mathcal{L}) - h^0(\omega^\circ \otimes \mathcal{L}^\vee) = \deg\mathcal{L} + 1 - p_a . $$ {#eq:rrcv-riemann-roch-line}

3. $C$'nin gömülü noktası yoksa $h^1(\mathcal{E}^\vee \otimes \omega^\circ) = h^0(\mathcal{E})$ ve $\chi(\omega^\circ) = -\chi(\mathcal{O}_C)$'dir.
:::

::: proof

1. $\omega^\circ$'nin tanımı $h^1(\mathcal{E}) = \dim_k\operatorname{Hom}(\mathcal{E}, \omega^\circ)$'yi verir. Bunu @eq:rrcv-euler eşitliğinde yerine koyun.
2. Burada $\operatorname{Hom}(\mathcal{L}, \omega^\circ) = H^0(\omega^\circ \otimes \mathcal{L}^\vee)$'dir, dolayısıyla formül 1. maddedir. $\mathcal{L} = \mathcal{O}_C$ ve $\mathcal{L} = \omega^\circ$ için şunu söyler:
$$ h^0(\mathcal{O}_C) - h^0(\omega^\circ) = 1 - p_a , \qquad h^0(\omega^\circ) - h^0(\mathcal{O}_C) = \deg\omega^\circ + 1 - p_a . $$
   İki eşitliğin toplamı $0 = \deg\omega^\circ + 2 - 2p_a$'dır.
3. @lem:rrcv-cm ve @thm:sdua-duality gereğince dualite bütün derecelerde geçerlidir. Demek ki $H^1(\mathcal{E}^\vee \otimes \omega^\circ) \cong \operatorname{Ext}^1(\mathcal{E}, \omega^\circ)$, $H^0(\mathcal{E})$'nin dualidir. $\mathcal{E} = \mathcal{O}_C$ için bu, $\chi(\omega^\circ) = h^1(\mathcal{O}_C) - h^0(\mathcal{O}_C)$'yi verir.
:::

Madde 1 gömülü noktalarla da geçerlidir, 3. madde ise geçerli değildir. $X \subset \mathbb{P}^2_k$'nin ideali $(x_0^2, x_0x_1)$ olsun. Bu, bir $P$ gömülü noktası olan $L$ doğrusudur. $0 \to \kappa(P) \to \mathcal{O}_X \to \mathcal{O}_L \to 0$ dizisi $\chi(\mathcal{O}_X) = 2$'yi verir. $X$ üzerindeki her $\mathcal{F}$ koherent demeti için $H^1(\mathcal{F}) \to H^1(\mathcal{F}|_L)$ dönüşümü birebir örtendir, çünkü çekirdek demetinin desteği $P$'dedir. Demek ki $\omega^\circ_X$, $\omega_L \cong \mathcal{O}_L(-2)$'dir ve $\chi(\omega^\circ_X) = -1$'dir.

## Gorenstein durumu

$\omega^\circ$ tersinir ise bir eğriye *Gorenstein* deriz. Pürüzsüz eğriler, $\omega^\circ = \Omega_C$ ile, Gorenstein'dır (@cor:sdua-smooth). @eq:sdua-hypersurface ve @eq:sdua-complete-intersection gereğince bütün düzlem eğrileri ve bütün tam kesişimler de öyledir.

::: corollary cor:rrcv-vanishing (Büyük derece) {lean="none: Mathlib has no dualizing sheaves"}
$C$, bir $k$ cismi üzerinde, tamlık şeması olan bir Gorenstein eğrisi ve $\mathcal{L}$ tersinir olsun.

1. $\deg\mathcal{L} > 2p_a - 2$ ise $H^1(C, \mathcal{L}) = 0$ ve $h^0(\mathcal{L}) = \deg\mathcal{L} + 1 - p_a$'dır.
2. $\deg\mathcal{L} = 2p_a - 2$ ise $H^1(C, \mathcal{L}) \neq 0$ olması ancak ve ancak $\mathcal{L} \cong \omega^\circ$ ise geçerlidir.
:::

::: proof
$h^1(\mathcal{L}) = h^0(\omega^\circ \otimes \mathcal{L}^\vee)$'dir ve bu demetin derecesi $2p_a - 2 - \deg\mathcal{L}$'dir. Şimdi @cor:rrcv-sections sonucunu kullanın.
:::

$C$ pürüzsüz ve geometrik olarak bağlantılı olsun. O zaman $H^0(C, \mathcal{O}_C) = k$ (@prop:vlc-constants) ve $p_a = h^1(\mathcal{O}_C) = h^0(\Omega_C)$'dir. Bu sayı $C$'nin *cinsi* $g$'dir. $\mathcal{O}_C(K) \cong \Omega_C$ olan bir $K$ böleni bir *kanonik bölendir*. $h^i(\mathcal{O}_C(D))$ için $h^i(D)$, $\mathcal{O}_C(D) \cong \mathcal{O}_C(E)$ için $D \sim E$ yazarız. Teorem şu biçimi alır:
$$ h^0(D) - h^0(K - D) = \deg D + 1 - g , \qquad \deg K = 2g - 2 . $$ {#eq:rrcv-divisor-form}

::: example ex:rrcv-genus-two (Açılıştaki eğri)
$y^2 = x^5 + 1$ üzerinde $dx/y$ formunun yalnızca bir sıfırı vardır: $P$'de çift katlı bir sıfır. Demek ki $K = 2P$ ve $g = 2$'dir. Teorem $h^0(nP) - h^0((2 - n)P) = n - 1$ olduğunu söyler. İkinci terim $n = 0, 1, 2$ için $2, 1, 1$, $n \geq 3$ için $0$'dır. Bu, Kısım 6.1'deki tablodur.

$y^2 = x^5$ üzerinde dualleyici demet yine $\mathcal{O}_C(2P)$'dir. Burada $x : C \to \mathbb{P}^1_k$ sonludur ve $1, y$ ile $1, w = y/x^3$ yerel tabanlarıyla $x_\ast\mathcal{O}_C = \mathcal{O} \oplus \mathcal{O}(-3)$'tür. @prop:sdua-finite gereğince $x_\ast\omega^\circ_C$, $\mathcal{H}om(x_\ast\mathcal{O}_C, \mathcal{O}(-2)) \cong \mathcal{O}(-2) \oplus \mathcal{O}(1)$'dir. $\lambda$, $\mathcal{O}(1)$'in bir yerel tabanı olsun, dolayısıyla $\lambda(1) = 0$'dır. $y^2$ ve $w^2$ doğru üzerinde fonksiyonlar olduğundan $y\lambda$ ya da $w\lambda$, $\mathcal{O}(-2)$'nin bir yerel tabanıdır. Demek ki $\lambda$, $x_\ast\mathcal{O}_C$ üzerinde bir yerel tabandır ve $\omega^\circ_C \cong x^\ast\mathcal{O}(1) = \mathcal{O}_C(2P)$'dir.
:::

## G7'deki ispat

$k$ cebirsel kapalı, $C$ de tamlık şeması olan, fonksiyon cismi $K(C)$ olan pürüzsüz bir eğri olsun. G7, @eq:rrcv-divisor-form eşitliklerini [[repartition|repartisyonlarla]] ve demetler olmadan ispatlar (@thm:cdiv-riemann-roch). @prop:sdua-repartitions gereğince @def:cdiv-repartition tanımındaki $\mathcal{R}/(\mathcal{R}(D) + K(C))$ uzayı $H^1(C, \mathcal{O}_C(D))$'dir. Demek ki @def:cdiv-index tanımındaki $i(D)$ özel olma indeksi $h^1(D)$'dir (@prop:cdiv-index) ve G7'nin cinsi $h^1(\mathcal{O}_C)$'dir.

G7'de bu uzay üzerindeki doğrusal formlar diferansiyellerin yerini alır. @thm:sdua-residues gereğince bunların her biri, tek türlü belirli bir $\omega \in H^0(\Omega_C(-D))$ için $(r_P)_P$'yi $\sum_P\operatorname{Res}_P(r_P\omega)$'ya gönderir. G7 bunu karakteristik $0$ iken ispatlar (@prop:cdiv-canonical), şimdi ise her karakteristikte geçerlidir. Kompakt Riemann yüzeyleri için analitik teorem G6'dadır.

::: check chk:rrcv-riemann-roch

1. $C$, cinsi $g$ olan pürüzsüz bir eğri ve $D$, derecesi $g - 1$ olan bir bölen olsun. Teorem $h^0(D)$ ve $h^0(K - D)$ hakkında ne söyler?
2. Derecesi $4$ olan bir düzlem eğrisi için $\omega^\circ \cong \mathcal{O}_C(1)$'dir. $\deg\omega^\circ = 2p_a - 2$'yi kontrol edin.
3. $\mathcal{E}$, cinsi $g$ olan pürüzsüz bir eğri üzerinde, $H^1(\mathcal{E}) = 0$ ve $H^0(\mathcal{E}) = 0$ olan, rankı $2$ olan yerel serbest bir demet olsun. $\deg\mathcal{E}$'yi bulun.
:::
