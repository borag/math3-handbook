---
title: Alıştırmalar
source: content/T8-diophantine-approximation/11-metric-approximation/exercises.md
source_hash: "20c11f4a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dmet-twelve {level=1}
$[0, 1)$ içinde paydası $12$ olan indirgenmiş kesirleri listeleyin. $\operatorname{leb}(A_{12})$ değerini $\psi(12) = \frac14$ için ve $\psi(12) = \frac12$ için bulun.
:::

::: exercise exr:dmet-square {level=1}
$\psi(q) = \frac1{q^2}$ olsun. $\operatorname{leb}(W(\psi)) = 0$ olduğunu, $q \geq 10$ olan $A_q$ kümelerinin birleşiminin ölçüsünün $\frac29$'den küçük olduğunu ve $W(\psi)$ kümesinin hiçbir rasyonel sayı içermediğini gösterin.
:::

::: exercise exr:dmet-coprime {level=1}
$\gcd(q, r) = 1$ olsun. $qr$ modülüne göre, $qr$ ile aralarında asal olan her $k$'nin, $q$ modülüne göre $q$ ile aralarında asal bir $a$ ve $r$ modülüne göre $r$ ile aralarında asal bir $b$'den oluşan tek bir ikili için $ar - bq$ biçiminde olduğunu gösterin. $\operatorname{leb}(A_4 \cap A_5)$ değerini $\psi(4) = \psi(5) = \frac12$ için ölçülerin çarpımıyla karşılaştırın.
:::

::: exercise exr:dmet-vwa {level=1}
$[0, 1)$ içindeki çok iyi yaklaşılabilir sayıların kümesinin ölçüsünün $0$ olduğunu gösterin.
:::

::: exercise exr:dmet-primes {level=2}
$q$ asal değilse $\psi(q) = 0$ olsun. $\sum_p\psi(p)\frac{\varphi(p)}p$ ve $\sum_p\psi(p)$ serilerinin ya her ikisinin de yakınsadığını ya da her ikisinin de ıraksadığını gösterin. $\operatorname{leb}(W(\psi))$ değerini $\psi(p) = \frac1p$ için ve $\psi(p) = p^{-1.1}$ için bulun.
:::

::: exercise exr:dmet-block {level=2}
@ex:dmet-counterexample içinde $N = 30$ ve $\varepsilon = \frac1{10}$ alın. $\psi$'nin değerlerini listeleyin, iki toplamı hesaplayın ve $30$'un en az bir $q > 1$ böleni için $\lVert q\xi\rVert < \psi(q)$ koşulunu sağlayan $\xi \in [0, 1)$ sayılarının kümesinin ölçüsünü bulun.
:::

::: exercise exr:dmet-digit {level=2}
$E$, ondalık açılımında $7$ rakamı sonsuz kez geçen $\xi \in [0, 1)$ sayılarının kümesi olsun. $\operatorname{leb}(E)$ değerinin $0$ ya da $1$ olduğunu yoğunluk noktalarıyla ispatlayın. Sonra bu değeri bulun.
:::

::: exercise exr:dmet-constant {level=2}
$K \geq 1$ olsun. @lem:dmet-quasi-independence içinde bütün $q \neq r$ için $\operatorname{leb}(A_q \cap A_r) \leq K\operatorname{leb}(A_q)\operatorname{leb}(A_r)$ olsun. $\operatorname{leb}(E) \geq \frac1K$ olduğunu gösterin. Eşitliğin sağlandığı bir örnek verin.
:::

::: exercise exr:dmet-parts {level=2}
$F(q) = \sum_{n\leq q}\frac{\varphi(n)}n$ olsun. Öyle bir $c > 0$ bulunduğunu gösterin ki bütün $q \geq 1$ için $F(q) \geq cq$ olsun. @cor:dmet-khinchin sonucunun ıraksaklık yarısını @thm:dmet-duffin-schaeffer teoreminden kısmi toplama ile çıkarın.
:::

::: exercise exr:dmet-upper {level=2}
$0 < s \leq 1$ ve $\sum_qq\bigl(\frac{\psi(q)}q\bigr)^s < \infty$ olsun. $\dim_HW(\psi) \leq s$ olduğunu gösterin ve buradan @thm:dmet-jarnik-besicovitch teoreminin üst yarısını çıkarın.
:::

::: exercise exr:dmet-exponent-three {level=2}
$X$, $\xi \in W(3)$ olan ve $\tau > 3$ koşulunu sağlayan hiçbir $\tau$ için $W(\tau)$ içinde bulunmayan $\xi$ sayılarının kümesi olsun. $\dim_HX = \frac23$ olduğunu gösterin. İpucu: @prop:dmet-mass içindeki $\mu$ ölçüsünü kullanın.
:::

::: exercise exr:dmet-liouville {level=2}
Liouville sayılarının kümesinin Hausdorff boyutunun $0$ olduğunu @thm:dmet-jarnik-besicovitch teoreminden çıkarın (@thm:dliu-dimension-zero ile karşılaştırın).
:::

::: exercise exr:dmet-bad-null {level=2}
$\mathrm{Bad}$ kümesinin ölçüsünün $0$ olduğunu @lem:dmet-cassels ile gösterin. Sürekli kesir kullanmayın.
:::

::: exercise exr:dmet-dense {level=2}
Kazandıran bir kümenin $\mathbb{R}$ içinde yoğun olduğunu tanımdan gösterin. Bir noktası çıkarılmış $\mathbb{R}$'nin $\alpha \leq \frac12$ için $\alpha$-kazandıran olduğunu gösterin ve buradan aynısını, sayılabilir bir kümesi çıkarılmış $\mathbb{R}$ için çıkarın.
:::

::: exercise exr:dmet-sum-of-two {level=3}
Her gerçek sayının iki kötü yaklaşılabilir sayının toplamı olduğunu gösterin. Daha fazlasını gösterin: gerçek $x_1, x_2, \dots$ sayıları için öyle bir $\xi \in \mathrm{Bad}$ vardır ki her $i$ için $x_i - \xi \in \mathrm{Bad}$ olur.
:::

::: exercise exr:dmet-littlewood-half {level=3}
@eq:dmet-littlewood eşitliğini $\alpha = \sqrt2$ ve her $\beta \notin \mathrm{Bad}$ için, ayrıca hemen hemen her $(\alpha, \beta)$ ikilisi için gösterin. Hemen hemen her $\beta$ için $\liminf_{q\to\infty}q(\log q)\lVert q\sqrt2\rVert\lVert q\beta\rVert = 0$ eşitliğinin bile sağlandığını gösterin.
:::

::: exercise exr:dmet-exact-order {level=4 source=bugeaud2003}
$X$, sonsuz sayıda indirgenmiş kesir için $\lvert\xi - \frac aq\rvert < q^{-3}$ koşulunu, ama yalnızca sonlu sayıda indirgenmiş kesir için $\lvert\xi - \frac aq\rvert < q^{-3}(\log q)^{-4}$ koşulunu sağlayan $\xi \in [0, 1)$ sayılarının kümesi olsun. $\dim_HX = \frac23$ olduğunu gösterin.
:::

::: exercise exr:dmet-lean {level=2 lean=true}
@prop:dmet-convergence önermesini, toplanabilir bir $\psi$ ve $0 \leq a \leq q$ olan bütün $\frac aq$ kesirleri için Lean'de ispatlayın.

```lean
import Mathlib.MeasureTheory.OuterMeasure.BorelCantelli
import Mathlib.MeasureTheory.Measure.Lebesgue.Basic

open MeasureTheory Filter

example (ψ : ℕ → ℝ) (h0 : ∀ q, 0 ≤ ψ q) (h : Summable ψ) :
    volume {x : ℝ | ∃ᶠ q : ℕ in atTop, ∃ a ≤ q, |x - a / q| < ψ q / q} = 0 := by
  sorry
```
:::
