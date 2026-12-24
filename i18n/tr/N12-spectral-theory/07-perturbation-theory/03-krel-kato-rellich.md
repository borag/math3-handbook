---
title: "Kato ile Rellich'in teoremi"
source: content/N12-spectral-theory/07-perturbation-theory/03-krel-kato-rellich.md
source_hash: "439309d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: theorem thm:krel-kato-rellich (Kato-Rellich teoremi)
$A$ öz-eşlenik olsun; $B$ simetrik olsun ve göreli sınırı $1$'den küçük olacak biçimde $A$-sınırlı olsun, öyle ki @eq:krel-relative bir $a < 1$ ile geçerli olsun.

1. $D(A)$ tanım kümesiyle $A + B$ öz-eşleniktir.
2. $D$, $A$'nın bir öz tanım kümesiyse $D$ üzerindeki $A + B$ esasen öz-eşleniktir ve kapanışı 1. maddedeki $A + B$'dir.
3. $A \ge m$ ise, yani $D(A)$ üzerinde $\langle x, A x \rangle \ge m \lVert x \rVert^2$ ise, $A + B \ge m - \frac{a|m| + b}{1 - a}$'dır.
:::

Bu, **Kato-Rellich teoremi**dir. $a < 1$ sınırı $a = 1$'e gevşetilemez: $B = -A$'nın göreli sınırı $1$'dir ve $A$ sınırlı olmadığında $D(A)$ üzerindeki $A + B = 0$ kapalı değildir.

::: proof
*Madde 1.* $A$ ve $B$ simetrik olduğundan $A + B$, yoğun $D(A)$ tanım kümesi üzerinde simetriktir. @prop:krel-relative-resolvent gereğince iki işaret için de $\lVert B (A \mp i\mu)^{-1} \rVert \le c < 1$ olan bir $\mu > 0$ vardır. O zaman Neumann serisi gereğince $I + B (A \mp i\mu)^{-1}$, $\mathcal{H}$ üzerinde tersinirdir ve
$$ A + B \mp i\mu = \big( I + B (A \mp i\mu)^{-1} \big) (A \mp i\mu) $$
$D(A)$'yı $\mathcal{H}$ üzerine götürür. Demek ki $\mu^{-1}(A + B)$ simetriktir ve $\operatorname{ran}(\mu^{-1}(A + B) \mp i) = \mathcal{H}$'dir; @thm:sadj-basic-criterion gereğince öz-eşleniktir, $A + B$ de öyledir.

*Madde 2.* $x \in D(A)$ için $x_n \to x$ ve $A x_n \to A x$ olan $x_n \in D$ seçin. @eq:krel-relative gereğince $B x_n \to B x$'tir, dolayısıyla $(A + B) x_n \to (A + B) x$'tir. Demek ki $D$ üzerindeki $A + B$'nin kapanışı, $D(A)$ üzerindeki $A + B$'yi içerir. Bu ise 1. madde gereğince kapalıdır ve ikisi eşittir.

*Madde 3.* $\lVert A x \rVert \le \lVert (A - m) x \rVert + |m| \lVert x \rVert$ olduğundan @eq:krel-relative, $B$ ve $A' = A - m \ge 0$ için $a$ ve $b' = a|m| + b$ ile geçerlidir. $\lambda < 0$ için fonksiyonel hesap $\lVert A' (A' - \lambda)^{-1} \rVert \le \sup_{t \ge 0} \frac{t}{t - \lambda} \le 1$ ve $\lVert (A' - \lambda)^{-1} \rVert \le \frac{1}{|\lambda|}$ verir (@prop:ston-calculus-rules). Demek ki
$$ \lVert B (A' - \lambda)^{-1} \rVert \le a + \frac{b'}{|\lambda|} < 1 \qquad \text{şunun için: } \lambda < -\frac{b'}{1 - a} . $$
Böyle bir $\lambda$ için $A' + B - \lambda = (I + B (A' - \lambda)^{-1})(A' - \lambda)$, $D(A)$'dan $\mathcal{H}$ üzerine, tersi sınırlı olan birebir örten bir dönüşümdür. Demek ki $\sigma(A' + B) \subset [-\frac{b'}{1 - a}, \infty)$'dur ve $A' + B$'nin $\mu_x$ spektral ölçüleri için $\langle x, (A' + B) x \rangle = \int \lambda \, d\mu_x \ge -\frac{b'}{1 - a} \lVert x \rVert^2$'dir (@prop:spub-integral). $m$ eklemek 3. maddeyi verir.
:::

## Kato teoremi

$-\Delta + V$ için $\lVert V u \rVert$'yi $\lVert \Delta u \rVert$ ile sınırlamamız gerekir. Üç boyutta $H^2$'deki fonksiyonlar sınırlıdır.

::: lemma lem:krel-sobolev-infinity ($H^2(\mathbb{R}^3)$'te sınırlı fonksiyonlar)
Her $u \in H^2(\mathbb{R}^3)$ için $\hat u \in L^1(\mathbb{R}^3)$'tür, dolayısıyla $u$, sınırlı ve sürekli bir fonksiyona hemen her yerde eşittir. Her $a > 0$ için
$$ \lVert u \rVert_\infty \le a \lVert \Delta u \rVert + \frac{1}{64 \pi^2 a^3} \lVert u \rVert . $$ {#eq:krel-sobolev-infinity}
:::

Süreklilik, @thm:tdis-sobolev-embedding teoreminin $s = 2 > \frac32$ durumudur. Yeni olan nokta, $a$'nın istenildiği kadar küçük olabilmesidir; @exr:krel-sobolev-infinity, @eq:krel-sobolev-infinity eşitsizliğini $\int |\hat u|$ için Cauchy-Schwarz eşitsizliğiyle ispatlar.

::: theorem thm:krel-kato (Kato teoremi)
$V = V_1 + V_2$ gerçek değerli olsun; $V_1 \in L^2(\mathbb{R}^3)$ ve $V_2 \in L^\infty(\mathbb{R}^3)$ olsun. O zaman $V$'nin $H_0 = -\Delta$'ya göre göreli sınırı $0$'dır ve $H = -\Delta + V$, $H^2(\mathbb{R}^3)$ üzerinde öz-eşlenik, $C_c^\infty(\mathbb{R}^3)$ üzerinde esasen öz-eşlenik ve alttan sınırlıdır.
:::

::: proof
$u \in H^2(\mathbb{R}^3)$ için @lem:krel-sobolev-infinity, $V_1 u \in L^2$ verir ve her $a > 0$ için
$$ \lVert V u \rVert \le \lVert V_1 \rVert_2 \lVert u \rVert_\infty + \lVert V_2 \rVert_\infty \lVert u \rVert \le a \lVert V_1 \rVert_2 \lVert \Delta u \rVert + \Big( \frac{\lVert V_1 \rVert_2}{64 \pi^2 a^3} + \lVert V_2 \rVert_\infty \Big) \lVert u \rVert $$ {#eq:krel-kato-bound}
geçerlidir. Demek ki $H^2 \subset D(M_V)$'dir ve $M_V$'nin göreli sınırı $0$'dır. $V$ gerçek değerli olduğundan $M_V$ simetriktir, $H_0$, $H^2$ üzerinde öz-eşleniktir (@prop:sadj-laplacian) ve $C_c^\infty$ onun bir öz tanım kümesidir (@prop:ubd-laplacian-core). Gerisini, $m = 0$ ile, Kato-Rellich teoremi verir.
:::

Bu teoreme **Schrödinger operatörleri üzerine Kato teoremi** (Kato's theorem on Schrödinger operators) denir. @exr:krel-atoms onu, Kato'nun makalesindeki gibi, $\mathbb{R}^{3N}$'deki atomlara genişletir.

::: example ex:krel-hydrogen (Hidrojen)
$V = -1/|x|$'i $1$ yarıçapında bölün: $V_1 = V \chi_{\{|x| < 1\}}$ ve $V_2 = V \chi_{\{|x| \ge 1\}}$ (@fig:krel-split). Kutupsal koordinatlarla $\lVert V_1 \rVert_2^2 = 4\pi \int_0^1 r^{-2} r^2 \, dr = 4\pi$ ve $\lVert V_2 \rVert_\infty = 1$'dir. Demek ki @eq:krel-hydrogen hidrojen operatörü esasen öz-eşleniktir ve kapanışı $H^2(\mathbb{R}^3)$ üzerindeki $-\Delta - 1/|x|$'tir.

Bir alt sınır için $\lVert \Delta u \rVert$'nun katsayısını $\frac12$ alın, yani @eq:krel-kato-bound içinde $a \lVert V_1 \rVert_2 = 2\sqrt\pi \, a = \frac12$ olsun. O zaman $64 \pi^2 a^3 = \sqrt\pi$'dir, dolayısıyla $b = \frac{2\sqrt\pi}{\sqrt\pi} + 1 = 3$'tür ve @thm:krel-kato-rellich teoreminin 3. maddesi $H \ge -\frac{3}{1/2} = -6$ verir. Gerçekteki alt sınır $-\frac14$'tür (Bölüm 10). Yöntem bir sınır verir, keskin sabiti vermez.
:::

::: figure fig:krel-split {fig=n12-krel-split width=0.95}
(a) @ex:krel-hydrogen örneğindeki $V = -1/r$'nin iki parçası: $r < 1$ üzerindeki $V_1$ ve sınırlı olan geri kalan $V_2$. (b) $V_1$'in karesi, kutupsal koordinatların $4\pi r^2$ ağırlığıyla, $r$'ye göre: bu, $4\pi$ sabitidir; alanı $\lVert V_1 \rVert_2^2 = 4\pi$'dir.
:::

::: check chk:krel-kato-rellich
1. $V = -1/|x|$'i $1$ yerine $R$ yarıçapında bölün. $\lVert V_1 \rVert_2$'yi ve $\lVert V_2 \rVert_\infty$'u bulun.
2. $A$ öz-eşlenik, $B$ sınırlı ve simetrik olsun. 3. madde hangi $a$ ve $b$'yi verir ve sonuç $A + B \ge m - \lVert B \rVert$ sınırı mıdır?
:::
