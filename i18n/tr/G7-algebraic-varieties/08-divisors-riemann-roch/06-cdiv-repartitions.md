---
title: "Repartisyonlar"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/06-cdiv-repartitions.md
source_hash: "73c322c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kutupları önceden vermek

Riemann teoremindeki eksik terimi bulmak istiyoruz. Fonksiyonların kutupları hakkında bir soru soruyoruz. $C$'nin sonlu sayıda $p$ noktasında bir fonksiyonun esas kısmını önceden veriyoruz. $k(C)$'de, esas kısımları tam olarak bunlar olan ve başka kutbu olmayan bir fonksiyon var mıdır?

Doğru üzerinde yanıt her zaman evettir. Sonlu sayıda $a$ noktasında $\sum_{j \ge 1} c_{a,j}(t - a)^{-j}$ esas kısımlarını, $\infty$'daki esas kısım olarak da sabit terimi olmayan bir polinom seçin. Bütün bu ifadelerin toplamı aranan fonksiyondur (@fig:cdiv-repartition). Bu, basit kesirlere ayırmadır.

::: figure fig:cdiv-repartition {fig=g7-cdiv-repartition width=0.95}
Doğrunun $0$, $1$, $3$ ve $4$ dört noktasındaki esas kısımlar ve bunların hepsine sahip olan tek bir fonksiyon. Bu fonksiyon $\frac{1}{t} - \frac{1}{t - 1} + \frac{1}{(t - 3)^2} - \frac{1}{t - 4}$ toplamıdır. Cinsi pozitif olan bir eğri üzerinde böyle bir fonksiyon bulunmayabilir.
:::

Kübik üzerinde yanıt hayır olabilir. $w = x/y$ yerel üreteç olmak üzere, $O$'daki esas kısmı $1/w$ olan ve başka kutbu olmayan hiçbir fonksiyon yoktur.

::: definition def:cdiv-repartition (Repartisyon)
$C$ üzerinde bir **repartisyon** (repartition), sonlu sayıda $p$ dışında bütün $p$'ler için $r_p \in \mathcal{O}_{C,p}$ olan $r_p \in k(C)$ fonksiyonlarının bir $r = (r_p)_{p \in C}$ ailesidir. Repartisyonların kümesi $\mathcal{R}$'dir. Bir $D$ böleni için şu küme verilsin:
$$ \mathcal{R}(D) = \{ r \in \mathcal{R} : \operatorname{ord}_p r_p \ge -n_p(D) \ \text{şu noktaların hepsi için: } p \in C \} . $$ {#eq:cdiv-repartition-space}
:::

::: lean def:cdiv-repartition
:::

Repartisyonları nokta nokta toplar ve çarparız. Bir $f \in k(C)$ fonksiyonunun yalnızca sonlu sayıda kutbu vardır, dolayısıyla $r_p = f$ sabit ailesi bir repartisyondur. Böylece $k(C) \subseteq \mathcal{R}$ olur ve $\mathcal{R}$, $k(C)$ üzerinde bir vektör uzayıdır. $\mathcal{R}(D) \cap k(C) = L(D)$'dir.

$D = 0$ alın. İki repartisyon, $\mathcal{R}(0)$'ın bir elemanı kadar farklıysa esas kısımları aynıdır. Demek ki $r$'nin esas kısımları ancak ve ancak $r \in \mathcal{R}(0) + k(C)$ ise bir fonksiyona aittir. $\mathcal{R}/(\mathcal{R}(0) + k(C))$ bölüm uzayı, sorumuzun yanıtının evetten ne kadar uzak olduğunu ölçer.

::: definition def:cdiv-index (Özel olma indeksi)
$C$'nin cinsi $g$ olsun. Bir $D$ böleninin **özel olma indeksi** (index of speciality) $i(D) = l(D) - \deg D - 1 + g$'dir.
:::

::: lean def:cdiv-index
:::

Riemann teoremi gereğince bütün $D$'ler için $i(D) \ge 0$'dır ve $\deg D$ büyükse $i(D) = 0$'dır. $i(D) > 0$ olan bir bölene *özel* denir.

::: lemma lem:cdiv-index-step (İki bölen) {lean="none: Mathlib has no finiteness of the quotients of repartitions, so the dimension formula for two divisors has no statement there"}
$D \le E$ ise
$$ \dim_k \frac{\mathcal{R}(E) + k(C)}{\mathcal{R}(D) + k(C)} = i(D) - i(E) . $$ {#eq:cdiv-index-step}
:::

::: proof
Önce $\dim_k \mathcal{R}(E)/\mathcal{R}(D) = \deg E - \deg D$'dir. Yalnızca $n_p(D) < n_p(E)$ olan sonlu sayıdaki nokta önemlidir. Böyle bir noktada, $t$ bir yerel üreteç olmak üzere, $n_p(D) < j \le n_p(E)$ olan $t^{-j}$ fonksiyonları bir taban verir.

$\mathcal{R}(E)/\mathcal{R}(D)$'den @eq:cdiv-index-step içindeki bölüm uzayına giden dönüşüm örtendir. Çekirdeği, $r' \in \mathcal{R}(D)$ ve $f \in k(C)$ olmak üzere $r = r' + f$ biçimindeki $r \in \mathcal{R}(E)$'lerin sınıflarından oluşur. O zaman $f = r - r'$, $\mathcal{R}(E) \cap k(C) = L(E)$'dedir. Demek ki çekirdek $(\mathcal{R}(D) + L(E))/\mathcal{R}(D) \cong L(E)/L(D)$'dir. Söz konusu boyut şudur:
$$ (\deg E - \deg D) - (l(E) - l(D)) = i(D) - i(E) . $$
:::

::: proposition prop:cdiv-index (İndeks bir boyuttur) {lean="none: Mathlib has no finiteness of l(D) and of the quotients of repartitions, so the index as a dimension has no statement there"}
$C$ üzerindeki her $D$ böleni için
$$ \dim_k \mathcal{R}/(\mathcal{R}(D) + k(C)) = i(D) . $$ {#eq:cdiv-index}
:::

::: proof
Derecesi, bütün $E' \ge E$'ler için $i(E') = 0$ olacak kadar büyük olan bir $E \ge D$ seçin (@thm:cdiv-riemann). Lemma gereğince bütün $E' \ge E$'ler için $\mathcal{R}(E') + k(C) = \mathcal{R}(E) + k(C)$'dir. Her repartisyon, bir $E' \ge E$ için $\mathcal{R}(E')$'dedir. Demek ki $\mathcal{R} = \mathcal{R}(E) + k(C)$'dir. Şimdi $D \le E$ için lemma, boyut olarak $i(D) - i(E) = i(D)$'yi verir.
:::

$D = 0$ için $i(0) = 1 - 0 - 1 + g = g$'dir. *Cins, bir fonksiyonun esas kısımları üzerindeki bağımsız koşulların sayısıdır.* Doğru üzerinde koşul yoktur.

::: example ex:cdiv-cubic-condition (Kübik üzerindeki koşul)
$y^2 = x^3 - x$ üzerinde bir tek koşul vardır. $O$'daki esas kısmı $1/w$ olan ve başka kutbu olmayan hiçbir fonksiyon yoktur. Demek ki $O$'daki bileşeni $1/w$, başka yerlerdeki bileşenleri $0$ olan $r^O$ repartisyonu $\mathcal{R}/(\mathcal{R}(0) + k(C))$ uzayını gerer. Yerel üreteci $y$ olan $p = (0, 0)$ noktasını alın. $y/x = 1/w$ fonksiyonunun $O$'da mertebesi $1$ olan bir kutbu ve $p$'de mertebesi $1$ olan bir kutbu vardır. $p$ yakınında $(x^2 - 1)/y$'dir, dolayısıyla oradaki esas kısmı $-1/y$'dir. Demek ki $O$'daki $a/w$ ve $p$'deki $b/y$ esas kısımları ancak ve ancak $a + b = 0$ ise bir fonksiyona aittir. Kısım 8.8 bu kuralı açıklar: $a$ ve $b$, tek bir ortak çarpan farkıyla, bir diferansiyelin rezidüleridir.
:::

## Repartisyonlar üzerinde doğrusal formlar

Esas kısımlar üzerindeki bir koşul, $\mathcal{R}$ üzerinde, $\mathcal{R}(D) + k(C)$ üzerinde $0$ olan bir doğrusal formdur. $\Omega(D)$, $\mathcal{R}(D) + k(C)$ üzerinde $\omega = 0$ olan $k$-doğrusal $\omega : \mathcal{R} \to k$ dönüşümlerinin uzayı olsun. @prop:cdiv-index gereğince
$$ \dim_k \Omega(D) = i(D) . $$ {#eq:cdiv-omega-dimension}
$D \le E$ ise $\Omega(E) \subseteq \Omega(D)$'dir. $\Omega$, bütün $\Omega(D)$'lerin birleşimi olsun. $\Omega(D)$'deki bir form ile $\Omega(E)$'deki bir formun toplamı $\Omega(\min(D, E))$'dedir; burada minimum her noktada alınır. Demek ki $\Omega$, $k$ üzerinde bir vektör uzayıdır. $f \in k(C)$ ve $\omega \in \Omega$ için şöyle koyarız:
$$ (f\omega)(r) = \omega(fr) . $$ {#eq:cdiv-omega-product}
$\omega \in \Omega(D)$ ve $f \ne 0$ ise $f\omega \in \Omega(D + \operatorname{div} f)$'dir. Bunu görmek için $r \in \mathcal{R}(D + \operatorname{div} f)$ olsun. O zaman $\operatorname{ord}_p(fr_p) \ge -n_p(D)$'dir, dolayısıyla $fr \in \mathcal{R}(D)$ ve $\omega(fr) = 0$'dır. Ayrıca $f \cdot k(C) = k(C)$'dir. Demek ki $\Omega$, $k(C)$ üzerinde bir vektör uzayıdır.

::: example ex:cdiv-line-form (Doğru üzerinde bir form)
$C = \mathbb{P}^1$ ve $u = 1/t$ olsun. Bir $r$ repartisyonu için, her $a \ne \infty$'da $r_a - f$ regüler olacak biçimde bir $f \in k(t)$ vardır. Bir polinom ekleme farkıyla biriciktir. $u$'nun yüksek mertebeli terimleri farkıyla $r_\infty - f = \sum_j c_ju^j$ yazın ve $\omega(r) = c_1$ koyun. $t = u^{-1}$'in bir polinomu $c_1$'i değiştirmez, dolayısıyla $\omega$ iyi tanımlıdır. $k(t)$ üzerinde ve $\mathcal{R}(-2[\infty])$ üzerinde $0$'dır. $0$ değildir, çünkü $\infty$'daki bileşeni $u$, başka yerlerdeki bileşenleri $0$ olan repartisyon için $\omega(r) = 1$'dir. Demek ki $\omega \in \Omega(-2[\infty])$'dur.
:::

::: proposition prop:cdiv-dual (Boyut bir) {lean="none: Mathlib has no space of the linear forms on repartitions that vanish on some R(D) + k(C), so its dimension over k(C) has no statement there"}
$k(C)$ üzerindeki $\Omega$ vektör uzayının boyutu $1$'dir.
:::

::: proof
*Uzay $0$ değildir.* Derecesi $-2$ olan bir $D$ böleni için $l(D) = 0$ ve $i(D) = 0 + 2 - 1 + g = g + 1 \ge 1$'dir. Demek ki $\Omega(D) \ne 0$'dır.

*Boyut daha büyük değildir.* $\omega_1, \omega_2 \in \Omega$'nın $k(C)$ üzerinde doğrusal bağımsız olduğunu varsayın. $\omega_1, \omega_2 \in \Omega(D)$ olan bir $D$ böleni vardır. $q \in C$ ve $n \ge 1$ olsun. Sıfırdan farklı $f \in L(nq)$ için $D + \operatorname{div} f \ge D - nq$'dur, dolayısıyla $f\omega_j \in \Omega(D - nq)$'dur. Şu dönüşüm
$$ L(nq) \times L(nq) \to \Omega(D - nq) , \qquad (f_1, f_2) \mapsto f_1\omega_1 + f_2\omega_2 $$ {#eq:cdiv-dual-map}
birebirdir. Demek ki $2 \, l(nq) \le i(D - nq)$'dur. Solda Riemann teoremini kullanırız. Sağda, $n > \deg D$ ise $l(D - nq) = 0$'dır. Demek ki bütün büyük $n$'ler için
$$ 2(n + 1 - g) \le n - \deg D - 1 + g . $$ {#eq:cdiv-dual-count}
olur. $n$ büyükse bu yanlıştır.
:::

## Kanonik sınıf

::: lemma lem:cdiv-form-divisor (Bir formun en büyük böleni) {lean="none: Mathlib has no divisors of the linear forms on repartitions, so the largest divisor of a form has no statement there"}
$\omega \in \Omega$ ve $\omega \ne 0$ olsun. $\omega \in \Omega(D)$ olan $D$ bölenleri arasında bir en büyüğü vardır. Ona $\operatorname{div} \omega$ deriz. $f \ne 0$ olan $f \in k(C)$ için $\operatorname{div}(f\omega) = \operatorname{div} f + \operatorname{div} \omega$'dır.
:::

::: proof
$\omega \in \Omega(D)$ ise $i(D) \ge 1$'dir, dolayısıyla @thm:cdiv-riemann gereğince $\deg D$ üstten sınırlıdır. $\omega \in \Omega(D)$ olan, derecesi en büyük bir $D$ seçin. $\omega \in \Omega(E)$ de olsun ve $M = \max(D, E)$ her noktadaki maksimum olsun. O zaman $\mathcal{R}(M) = \mathcal{R}(D) + \mathcal{R}(E)$'dir, çünkü her noktada iki koşuldan biri daha zayıf olandır. Demek ki $\omega \in \Omega(M)$'dir. $D$'nin seçimi gereğince $\deg M \le \deg D$'dir. $M \ge D$ olduğundan $M = D$ ve $E \le D$'dir.

Yukarıda $f\omega \in \Omega(\operatorname{div}\omega + \operatorname{div} f)$ olduğunu gördük. Demek ki $\operatorname{div}(f\omega) \ge \operatorname{div} f + \operatorname{div}\omega$'dır. $1/f$ ve $f\omega$ formu için aynı eşitsizlik öteki yönü verir.
:::

::: definition def:cdiv-canonical (Kanonik bölen) {lean="none: Mathlib has no divisors of the linear forms on repartitions, so canonical divisors have no statement there"}
Sıfırdan farklı bir $\omega \in \Omega$ ile $K = \operatorname{div}\omega$ olan bir bölen, $C$'nin bir *kanonik bölenidir*. @prop:cdiv-dual ve @lem:cdiv-form-divisor gereğince kanonik bölenler $\operatorname{Cl}(C)$'de tam olarak bir sınıf oluşturur. Bu sınıfa **eğrinin kanonik sınıfı** (canonical class of a curve) denir.
:::

@ex:cdiv-line-form içindeki form için $\operatorname{div}\omega = -2[\infty]$'dur. En az bu bölendir. Daha büyük olamaz, çünkü doğru üzerinde $\deg D \ge -1$ ise $i(D) = l(D) - \deg D - 1 = 0$'dır. Demek ki $\mathbb{P}^1$ üzerinde kanonik bölenler, derecesi $-2$ olan bölenlerdir.

::: check chk:cdiv-repartitions
1. $\mathbb{P}^1$ üzerinde $\infty$'daki esas kısmı $t^2$, $0$'daki esas kısmı $3/t$ olan ve başka kutbu olmayan bir fonksiyon bulun. Böyle kaç fonksiyon vardır?
2. @ex:cdiv-cubic-condition içindeki kübik üzerinde, $O$'daki esas kısmı, $1/w$'nin bir katı farkıyla, $1/w^2$ olan ve başka kutbu olmayan bir fonksiyon bulunabilir mi?
3. $\omega \ne 0$ olmak üzere $\omega \in \Omega(D)$ ve $\omega \in \Omega(E)$ olsun. $i(\max(D, E)) \ge 1$ neden doğrudur?
:::
