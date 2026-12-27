---
title: Alıştırmalar
source: content/T8-diophantine-approximation/03-liouville-e-pi/exercises.md
source_hash: "40bdee6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dliu-digits {level=1}
Bütün ondalık basamakları $0$ ya da $2$ olan bir Liouville sayısı bulun.
:::

::: exercise exr:dliu-linear {level=1}
@eq:dliu-hermite-identity eşitliğindeki $I(t)$ integralini $f(x) = x$ için iki yolla hesaplayın.
:::

::: exercise exr:dliu-e-squared {level=1}
@prop:dliu-hermite-fractions ile, ama @thm:dliu-e kullanmadan, $e^2$ sayısının irrasyonel olduğunu gösterin.
:::

::: exercise exr:dliu-shift {level=2}
Bir Liouville sayısı ile bir rasyonel sayının toplamının bir Liouville sayısı olduğunu gösterin.
:::

::: exercise exr:dliu-tree {level=2}
$\mathcal{L}$ kümesinin sayılamaz olduğunu Baire teoremini kullanmadan gösterin. Bir basamak ağacı kullanın.
:::

::: exercise exr:dliu-product {level=2}
Her pozitif sayının iki Liouville sayısının çarpımı olduğunu gösterin.
:::

::: exercise exr:dliu-rational-powers {level=2}
$a$ ve $b$ pozitif tam sayılar olsun. Hermite integraliyle $e^{a/b}$ sayısının irrasyonel olduğunu gösterin.
:::

::: exercise exr:dliu-degree-two {level=2}
$a_0, a_1, a_2$ mutlak değeri en çok $10$ olan tam sayılar olsun ve $a_0 \neq 0$ olsun. $p = 5$ ya da $p = 7$ almanın $a_0 + a_1e + a_2e^2 \neq 0$ olduğunu ispatlamaya yettiğini gösterin.
:::

::: exercise exr:dliu-sine {level=2}
$\sin1$ sayısının aşkın olduğunu gösterin. Sıfırları $i, 2i, \dots, mi$ noktalarında olan Hermite integralini kullanın.
:::

::: exercise exr:dliu-chebyshev-quotient {level=2}
$\frac{(30n)!\,n!}{(15n)!\,(10n)!\,(6n)!}$ sayısının her $n \geq 1$ için bir tam sayı olduğunu gösterin.
:::

::: exercise exr:dliu-maximum {level=2}
$\frac{x(1-x)y(1-y)}{1-xy}$ ifadesinin açık birim kare üzerindeki maksimumunu kısmi türevlerle bulun.
:::

::: exercise exr:dliu-binomial-sum {level=2}
@thm:dliu-beukers içindeki $b_n$ sayısının aynı zamanda $\sum_{k=0}^{n}(-1)^{n+k}\binom nk\binom{n+k}k^2$ toplamına eşit olduğunu gösterin.
:::

::: exercise exr:dliu-pi-and-e {level=2}
$\pi + e$ ve $\pi e$ sayılarından en az birinin aşkın olduğunu gösterin.
:::

::: exercise exr:dliu-two-bases {level=3}
@lem:dliu-sequence içinde yalnızca $s^{n(1+o(1))} \leq \lvert b_n\xi - a_n\rvert \leq r^{n(1+o(1))}$ bilinsin; burada $0 < s \leq r < 1$ olsun. $\mu(\xi) \leq \frac{\log R + \log(1/s)}{\log(1/r)}$ olduğunu gösterin.
:::

::: exercise exr:dliu-log-two {level=3}
$P_n$, @eq:dliu-legendre ile verilen polinom olsun. $\int_0^1\frac{P_n(x)}{1+x}\,dx$ integralini kullanarak $\mu(\log2) \leq 5.37$ olduğunu gösterin.
:::

::: exercise exr:dliu-e-not-liouville {level=4}
Hermite kesirlerinin yalnızca $m = 1$ durumunu kullanarak $\mu(e) = 2$ olduğunu gösterin. Özel olarak $e$ bir Liouville sayısı değildir.
:::

::: exercise exr:dliu-least-prime {level=2 compute=true}
@eq:dliu-e-small sınırının $P(e) \neq 0$ olduğunu ispatladığı en küçük asalı bulan bir program yazın. Programı $x^2 - 3x + 1$, $3x - 8$ ve $7x - 19$ için test edin.
:::

::: exercise exr:dliu-lean {level=2 lean=true}
Hermite özdeşliğini gerçek katsayılı bir polinom için Lean'de ispatlayın. Mathlib'de `f.sumIDeriv`, bütün türevlerin toplamı olan $F$'dir.

```lean
import Mathlib.Algebra.Polynomial.SumIteratedDerivative
import Mathlib.Analysis.Calculus.Deriv.Polynomial
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Topology.Algebra.Polynomial

example (f : Polynomial ℝ) (t : ℝ) :
    ∫ u in (0 : ℝ)..t, Real.exp (t - u) * f.eval u =
      Real.exp t * f.sumIDeriv.eval 0 - f.sumIDeriv.eval t := by
  sorry
```
:::
