---
title: Yönlü türevler ve Gâteaux türevi
source: content/N3-real-analysis/11-banach-derivatives/03-bder-gateaux.md
source_hash: "c99ca419"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fréchet türevi, kalan için bütün yönlerde aynı anda tek bir sınır ister. Daha zayıf bir kavram ise yönlere tek tek bakar. $t \mapsto a + t v$ doğrusu boyunca $f$ dönüşümü $Y$ içinde bir eğri olur ve bu eğrinin $t = 0$ noktasındaki türevi $Y$'nin bir vektörüdür.

## Doğrular boyunca türevler

$U \subseteq X$ açık olsun, $f \colon U \to Y$ olsun ve $a \in U$, $v \in X$ olsun. $f$'nin $a$ noktasında $v$ yönündeki [yönlü türevi]{.idx}, varsa, $Y$ içindeki
$$ \partial_v f(a) = \lim_{t \to 0} \frac{f(a + t v) - f(a)}{t} $$ {#eq:bder-directional}
limitidir. Burada $t$ gerçek sayıdır ve $t \ne 0$'dır. $X = \mathbb{R}^n$ ve $v = e_i$ için bu, kısmi türevdir.

::: definition def:bder-gateaux (Gâteaux türevi)
Her $v \in X$ için $\partial_v f(a)$ varsa ve $v \mapsto \partial_v f(a)$ dönüşümü doğrusal ve sınırlıysa $f$, $a$ noktasında Gâteaux türevlenebilirdir. Bu sınırlı doğrusal dönüşüm, $f$'nin $a$ noktasındaki **Gâteaux türevi** (Gâteaux derivative) olarak adlandırılır.
:::

::: lean def:bder-gateaux
:::

Bazı kitaplar doğrusallığı ya da sınırlılığı istemez. Biz ikisini de istiyoruz; böylece Gâteaux türevi, Fréchet türevi gibi $L(X, Y)$'nin bir elemanı olur.

::: proposition prop:bder-frechet-gateaux (Fréchet türevlenebilirlik Gâteaux türevlenebilirliği gerektirir)
$f$, $a$ noktasında türevlenebilir olsun. O zaman $f$, $a$ noktasında Gâteaux türevlenebilirdir ve her $v \in X$ için $\partial_v f(a) = Df(a) v$ olur.
:::

::: proof
$v = 0$ için iki taraf da $0$'dır. $v \ne 0$ için @eq:bder-frechet içinde $h = t v$ yazın. O zaman şu eşitlik geçerlidir:
$$ \Big\lVert \frac{f(a + t v) - f(a)}{t} - Df(a) v \Big\rVert = \frac{\lVert r(t v) \rVert}{\lVert t v \rVert} \, \lVert v \rVert , $$
ve sağ taraf $t \to 0$ iken $0$'a yakınsar.
:::

::: lean prop:bder-frechet-gateaux
:::

Yani bir Fréchet türevi, yönlere tek tek bakılarak hesaplanabilir. Pratik yöntem budur: $\partial_v f(a)$'yı gerçek değişken $t$'nin türevi olarak hesaplayın, sonucun $v$ bakımından doğrusal ve sınırlı olduğunu kontrol edin, sonra kalanı sınırlayın. @sec:bder-examples kısmındaki türevler bu yolla bulunur. $F(f) = \int_0^1 f^2$ için
$$ \frac{d}{dt} \Big|_{t = 0} \int_0^1 (f + t h)^2 \, dx = \frac{d}{dt} \Big|_{t = 0} \Big( \int_0^1 f^2 + 2 t \int_0^1 f h + t^2 \int_0^1 h^2 \Big) = 2 \int_0^1 f h . $$

## Fréchet türevi olmayan bir Gâteaux türevi

@prop:bder-frechet-gateaux önermesinin karşıtı düzlemde bile geçersizdir. Bir dönüşümün bir noktada Gâteaux türevi olabilir ve o noktada sürekli olmayabilir.

::: proposition prop:bder-gateaux-not-frechet (Fréchet olmadan Gâteaux)
$(x, y) \ne (0, 0)$ için $f(x, y) = x^3 y / (x^6 + y^2)$ ve $f(0, 0) = 0$ olsun. O zaman $f$'nin orijinde Gâteaux türevi $0$'dır, ama $f$ orada sürekli değildir; dolayısıyla orada türevlenebilir değildir.
:::

::: proof
$v = (u, w) \ne 0$ olsun. $t \ne 0$ için
$$ \frac{f(t u, t w)}{t} = \frac{t u^3 w}{t^4 u^6 + w^2} . $$
$w = 0$ için oran $0$'dır. $w \ne 0$ için oran, $t \to 0$ iken $0 / w^2 = 0$'a yakınsar. Böylece her $v$ için $\partial_v f(0) = 0$ olur ve sıfır dönüşümü doğrusal ve sınırlıdır. $x \ne 0$ olmak üzere $y = s x^3$ eğrisi üzerinde
$$ f(x, s x^3) = \frac{s x^6}{x^6 + s^2 x^6} = \frac{s}{1 + s^2} . $$
$s = 1$ için bu değer $\frac12$'dir ve bu değer orijine istediğimiz kadar yakın noktalarda alınır. Demek ki $f$, $0$ noktasında sürekli değildir ve @prop:bder-unique gereğince orada türevlenebilir değildir.
:::

::: lean prop:bder-gateaux-not-frechet
:::

@fig:bder-gateaux-fail içindeki resim seviye eğrilerini gösterir. $f$ fonksiyonu her $y = s x^3$ kübik eğrisi üzerinde sabittir. Eğimi $m \ne 0$ olan bir doğrunun $(x, m x)$ noktası, $s = m / x^2$ olan kübik eğri üzerindedir ve $x \to 0$ iken $s / (1 + s^2) \to 0$ olur. Böylece $f$, her doğru boyunca $0$'a yakınsar; ama kübik eğriler orijine $x$ eksenine teğet olarak girer ve $\frac12$ değerini yanlarında taşır.

::: figure fig:bder-gateaux-fail {fig=n3-bder-gateaux-fail width=0.95}
$f(x, y) = x^3 y / (x^6 + y^2)$ fonksiyonu. (a) $f = s/(1 + s^2)$ olan $y = s x^3$ eğrileri; değer $y = x^3$ üzerinde $\frac12$, $y = -x^3$ üzerinde $-\frac12$'dir. (b) $y = x$ doğrusu boyunca $t = 0$ noktasında $0$'a yakınsayan değerler ve $y = x^3$ eğrisi boyunca sabit $\frac12$ değeri.
:::

Yönlü türevler var olup doğrusal olmayabilir de. $f(0, 0) = 0$ olmak üzere $f(x, y) = x^2 y / (x^4 + y^2)$ için, $w \ne 0$ olan $v = (u, w)$ yönünde $\partial_v f(0) = u^2 / w$ bulunur (@exr:bder-gateaux-examples). Bu fonksiyonun her yönde yönlü türevi vardır ve Gâteaux türevi yoktur.

::: pitfall
Gâteaux türevi bir zincir kuralı vermez. $g(t) = (t, t^3)$ dönüşümü pürüzsüzdür ve @prop:bder-gateaux-not-frechet önermesindeki $f$'nin orijinde Gâteaux türevi $0$'dır. Ama $t \ne 0$ için $f(g(t)) = \frac12$ ve $f(g(0)) = 0$ olur; dolayısıyla $f \circ g$, $0$ noktasında sürekli bile değildir. @sec:bder-rules kısmındaki zincir kuralı, dıştaki dönüşümün Fréchet türevini ister.
:::

Gâteaux türevi yine de işe yarar. $a$ çevresinde varsa ve noktaya sürekli biçimde bağlıysa bir Fréchet türevidir. Bunu @sec:bder-c1 kısmında ortalama değer eşitsizliğiyle ispatlıyoruz.

::: check chk:bder-gateaux
1. $(x, y) \ne 0$ için $f(x, y) = x y^2 / (x^2 + y^2)$ ve $f(0) = 0$ olsun. $v = (u, w)$ için $\partial_v f(0)$ değerini hesaplayın. $v$ bakımından doğrusal mıdır?
2. $X \ne \{0\}$ normlu uzayının $f(x) = \lVert x \rVert$ normunun $0$ noktasında Gâteaux türevi olmadığını gösterin.
3. $C[0, 1]$ üzerinde $\delta(f) = f(0)^2$ olsun. $\partial_h \delta(f)$ değerini hesaplayın.
:::
