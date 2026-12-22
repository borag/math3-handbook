---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/exercises.md
source_hash: "025b19f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:padl-digits {level=1}
$\frac72$'nin $\mathbb{Q}_5$'teki basamaklarını bulun.
:::

::: exercise exr:padl-sizes {level=1}
$\lvert 50 \rvert_5$ ve $\bigl\lvert \frac{3}{50} \bigr\rvert_5$'i hesaplayın.
:::

::: exercise exr:padl-squares-seven {level=1}
$2$, $3$ ve $5$ sayılarından hangileri $\mathbb{Q}_7$'de karedir?
:::

::: exercise exr:padl-geometric {level=1}
$\mathbb{Q}_7$'de $\sum_{n \geq 0} 7^n$ toplamını ve basamaklarını bulun.
:::

::: exercise exr:padl-seventeen {level=2}
Her $k \geq 3$ için $x^2 \equiv 17 \pmod{2^k}$'nin $2^k$ modülünde tam olarak dört çözümü olduğunu gösterin.
:::

::: exercise exr:padl-factorials {level=2}
Her $\mathbb{Q}_p$'de $\sum_{n \geq 0} n \cdot n! = -1$ olduğunu gösterin.
:::

::: exercise exr:padl-product {level=2}
@prop:padl-product önermesini ispatlayın.
:::

::: exercise exr:padl-squares {level=2}
@prop:padl-squares önermesini ispatlayın.
:::

::: exercise exr:padl-circle {level=2}
$x^2 + y^2 = 3$'ün $\mathbb{Q}_3$'te hiçbir çözümü olmadığını gösterin.
:::

::: exercise exr:padl-not-isomorphic {level=2}
$p \neq q$ asal olsun. $\mathbb{Q}_p$ ve $\mathbb{Q}_q$ cisimlerinin izomorf olmadığını gösterin. İpucu: bunların yalnızca birinde kare olan bir tam sayı bulun.
:::

::: exercise exr:padl-periodic {level=3}
@prop:padl-periodic önermesini ispatlayın.
:::

::: exercise exr:padl-equivalent {level=3}
@prop:padl-equivalent önermesinin 3. maddesinin 1. maddesini gerektirdiğini ispatlayın.
:::

::: exercise exr:padl-quadratic-extensions {level=3}
$\mathbb{Q}_p$'nin, $\mathbb{Q}_p$ üzerinde izomorfizma farkıyla, kaç kuadratik genişlemesi vardır?
:::

::: exercise exr:padl-density {level=3}
$S$ sonlu bir asallar kümesi olsun. $\mathbb{Z}$'nin $\prod_{p \in S}\mathbb{Z}_p$'de ve $\mathbb{Q}$'nun $\mathbb{R} \times \prod_{p \in S}\mathbb{Q}_p$'de yoğun olduğunu gösterin. Burada $x$, $(x, \dots, x)$ yerine yazılır.
:::

::: exercise exr:padl-exponential {level=3}
$\sum x^n/n!$ serisinin $\mathbb{Q}_p$'de ancak ve ancak $\lvert x \rvert_p < p^{-1/(p - 1)}$ ise yakınsadığını gösterin.
:::

::: exercise exr:padl-skolem {level=4 source=skolem1934a}
$u_0, u_1, \dots$, bütün $m \geq 0$ için $u_{m + d} = c_1u_{m + d - 1} + \dots + c_du_m$ olan tam sayılar olsun; burada $c_1, \dots, c_d$ tam sayıdır ve $c_d \neq 0$'dır. $u_m = 0$ olan bütün $m$'lerin kümesinin, sonlu bir küme ile sonlu sayıda $\{r, r + M, r + 2M, \dots\}$ kümesinin birleşimi olduğunu gösterin. Yöntem Skolem'indir [@skolem1934a]. İpucu: bir $A$ matrisiyle $u_m = wA^mz$ yazın ve $M$'yi, $A^M$, $p$ modülünde birim matris olacak biçimde seçin.
:::

::: exercise exr:padl-compute {level=2 compute=true}
$x^2 = 2$'nin $\mathbb{Z}_7$'de $3$'e denk olan kökünün ilk $100$ basamağını hesaplayın. Her basamak kaç kez ortaya çıkar?
:::

::: exercise exr:padl-lean {level=2 lean=true}
Rasyonel sayılar için güçlü üçgen eşitsizliğini $v_p$ üzerine olgulardan ispatlayın. Mathlib'de $p$-adik mutlak değer `padicNorm`'dur ve `padicValRat.min_le_padicValRat_add`, $x + y \neq 0$ ise $v_p(x + y) \geq \min(v_p(x), v_p(y))$ olduğunu söyler.

```lean
import Mathlib.NumberTheory.Padics.PadicVal.Basic
import Mathlib.NumberTheory.Padics.PadicNorm

example (p : ℕ) [Fact p.Prime] (x y : ℚ) :
    padicNorm p (x + y) ≤ max (padicNorm p x) (padicNorm p y) := by
  sorry
```
:::
