---
title: "Hangi ölçüler?"
source: content/N13-harmonic-analysis/09-weights/01-hwt-opening.md
source_hash: "94e0aeaf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$w > 0$, $\mathbb{R}^n$ üzerinde ölçülebilir bir fonksiyon ve $1 < p < \infty$ olsun. Şunu sağlayan bir $C$ sabitinin olup olmadığını soruyoruz:
$$ \int (Mf)^p \, w \, dx \le C \int |f|^p \, w \, dx \qquad \text{şu ölçülebilir fonksiyonların hepsi için: } f . $$ {#eq:hwt-question}

## İki deneme fonksiyonu

$n = 1$, $p = 2$ ve $w(x) = |x|^a$ olsun.

::: example ex:hwt-test (Doğru üzerinde $p = 2$ için iki sınır)
*$0$'da fazla tekil.* $a \le -1$ ve $f = 1_{[1, 2]}$ olsun. $|x| < 1$ için $(x - 3, x + 3)$ yuvarı $[1, 2]$'yi içerir, dolayısıyla $Mf(x) \ge \frac16$'dır. $[1, 2]$ üzerinde $|x|^a \le 1$ olduğundan @eq:hwt-question eşitsizliğinin sağ tarafı en çok $C$'dir. Sol taraf en az $\frac{1}{36} \int_{-1}^1 |x|^a \, dx = \infty$'dur.

*$0$'da fazla küçük.* $a \ge 1$ olsun ve $|x| < \frac12$ için $f(x) = \frac{1}{|x| \log (1/|x|)}$, başka yerde $f = 0$ olsun. Orada $|x|^{a - 2} \le |x|^{-1}$ olduğundan
$$ \int |f|^2 \, |x|^a \, dx \le 2 \int_0^{1/2} \frac{dx}{x \log^2 (1/x)} = \frac{2}{\log 2} . $$
Ama $\int_0^{1/2} f \, dx = \infty$'dur, çünkü $-\log \log \frac1x$, $(0, \frac12)$ üzerinde $f$'nin bir ters türevidir. Demek ki her $x$ için $Mf(x) = \infty$'dur ve $Mf$, $L^2(|x|^a \, dx)$'te değildir. Demek ki $L^2(|x|^a \, dx)$'teki bir fonksiyonun yerel integrallenebilir olması gerekmez.
:::

Genel $p$ ve $n$ için yanıtın biçimi aynıdır.

::: proposition prop:hwt-power (Kuvvet ağırlıkları) {lean="none: Mathlib has the integral of a power of the norm, but no weighted bound of a maximal function"}
$1 < p < \infty$ ve $a \in \mathbb{R}$ olsun. $M$ operatörü, $|x|^a \, dx$ ölçüsüyle $L^p(\mathbb{R}^n)$ üzerinde ancak ve ancak $-n < a < n(p - 1)$ ise sınırlıdır.
:::

Örnek, $p = 2$ ve $n = 1$ için gerekliliktir. Geri kalanı, @thm:hwt-muckenhoupt ile, @exr:hwt-power içindedir.

## Deneme fonksiyonlarının ortak yanı

@eq:hwt-question bir $w$ için geçerli olsun. $Q$ bir küp olsun ve $f \ge 0$, $Q$'nun dışında $0$ olsun. $x \in Q$ için, merkezi $x$ ve yarıçapı $\sqrt n \, \ell(Q)$ olan yuvar, sıfır ölçülü bir küme farkıyla, $Q$'yu içerir. Demek ki
$$ Mf(x) \ge \frac{1}{\omega_n n^{n/2}} \, f_Q \qquad (x \in Q) . $$ {#eq:hwt-lower}
$w(E) = \int_E w \, dx$, bir $E$ kümesinin ölçüsü olsun. @eq:hwt-question gereğince
$$ (f_Q)^p \, w(Q) \le C \, (\omega_n n^{n/2})^p \int_Q f^p \, w \, dx . $$ {#eq:hwt-test-cube}
Eşitsizlik, $w$'nin küçük olduğu yerde $f$ büyükse en zordur. $f$'yi, $Q$ üzerinde $f^p w = f$, yani $f = w^{-1/(p - 1)}$ olacak biçimde seçeriz. O zaman sağdaki integral $|Q| f_Q$'dur. $f_Q$ sonluysa böleriz ve şunu elde ederiz:
$$ \Big( \frac{1}{|Q|} \int_Q w \, dx \Big) \Big( \frac{1}{|Q|} \int_Q w^{-1/(p - 1)} \, dx \Big)^{p - 1} \le C \, (\omega_n n^{n/2})^p . $$ {#eq:hwt-necessary}
Demek ki $M$ için bir sınır, bu çarpımlar için bütün küpler üzerinde ortak bir sınır verir. $[0, 1]$ üzerinde $w = |x|^a$ için birinci çarpan $a \le -1$ iken, ikincisi $a \ge p - 1$ iken sonsuzdur. Bunlar önermenin iki sınırıdır.

::: definition def:hwt-weight (Ağırlık) {lean="none: Mathlib uses measures with a density and has no name for these functions"}
$\mathbb{R}^n$ üzerinde, hemen her $x$ için $0 < w(x) < \infty$ olan yerel integrallenebilir bir $w$ fonksiyonuna **ağırlık fonksiyonu** (weight function) ya da ağırlık denir. $L^p(w)$, $w \, dx$ ölçüsünün $L^p$ uzayıdır ve $\lVert f \rVert_{L^p(w)} = \big( \int |f|^p \, w \, dx \big)^{1/p}$'dir.
:::

$w \, dx$ ölçüsü bir Radon ölçüsüdür ve sıfır ölçülü kümeleri $dx$'inkilerle aynıdır. Bölüm 1'de bir ağırlık bir küme üzerinde $0$ olabiliyordu. Bundan sonra hemen her yerde pozitiftir. Özel olarak $L^\infty(w) = L^\infty$'dur ve “hemen her yerde” sözünün tek bir anlamı vardır.

::: check chk:hwt-opening
1. $M$, $|x|^a \, dx$ ölçüsüyle $L^3(\mathbb{R}^2)$ üzerinde hangi $a$'lar için sınırlıdır?
2. $[0, 1]$ üzerinde $w = 1$, başka yerde $w = 0$ olsun. @eq:hwt-question bu $w$ için neden geçersizdir?
3. @eq:hwt-necessary, $f_Q$'nun sonlu olmasını nerede kullanır ve bu bilinmiyorsa ne yapabiliriz?
:::
