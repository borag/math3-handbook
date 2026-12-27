---
title: Alıştırmalar
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/exercises.md
source_hash: "495821d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dlwt-cube-root {level=1}
$\gamma$, $\sqrt[3]{2}$'nin üç eşleniği üzerinde değişirken elde edilen $1 + \gamma e$ sayılarını birbiriyle çarpın.
:::

::: exercise exr:dlwt-log-two {level=1}
@thm:dlwt-linear teoreminin $n = 2$ durumundan $\log2$'nin aşkın olduğunu çıkarın.
:::

::: exercise exr:dlwt-arctan {level=1}
$\arctan2$'nin aşkın olduğunu gösterin.
:::

::: exercise exr:dlwt-formal-product {level=1}
$[0] + [1]$ ve $[0] - [1] + [2]$ biçimsel toplamlarının çarpımını hesaplayın. Hangi terimler sadeleşir?
:::

::: exercise exr:dlwt-pi-twice {level=2}
@thm:dlwt-linear teoreminden yararlanarak $\pi$'nin aşkın olduğuna iki ispat verin: biri $e^{i\pi}$ ile, öbürü sinüsün bir değeriyle.
:::

::: exercise exr:dlwt-pairs {level=2}
$e$ ve $e^{\sqrt2}$ sayılarının $\mathbb{Q}$ üzerinde cebirsel bağımsız olduğunu gösterin. $e$, $e^{\sqrt2}$ ve $e^{(1+\sqrt2)/2}$ sayıları da öyle midir?
:::

::: exercise exr:dlwt-arc-end {level=2}
Birim çemberin bir yayı $(1, 0)$ noktasında başlıyor ve uzunluğu cebirsel bir $s > 0$ sayısıdır. Öbür ucunun her iki koordinatının da aşkın olduğunu gösterin.
:::

::: exercise exr:dlwt-hyperbolic {level=2}
$\alpha \neq 0$ cebirsel olsun. $\sinh\alpha$, $\cosh\alpha$ ve $\tanh\alpha$ değerlerinin tanımlı ve aşkın olduğunu gösterin.
:::

::: exercise exr:dlwt-tan-fixed {level=2}
$\tan x = x$ denkleminin her gerçek $x \neq 0$ çözümünün aşkın olduğunu gösterin.
:::

::: exercise exr:dlwt-order-products {level=2}
@lem:dlwt-order içindeki sıralamada $z \prec w$ olsun. Gerçek $r > 0$ için $rz \prec rw$ olduğunu ve $-w \prec -z$ olduğunu gösterin. Hangi $u \in \mathbb{C}$ sayıları için şu doğrudur: bütün $z$ ve $w$ için, $z \prec w$ ise $uz \prec uw$ olur?
:::

::: exercise exr:dlwt-pair-three {level=2}
$C = [\sqrt2] + [-\sqrt2]$, $l = 1$ ve $p = 3$ olsun. $\operatorname{ev}(C) = 0$ kabulü altında $J_1$ ve $J_2$'yi hesaplayın ve @eq:dlwt-congruence bağıntısını kontrol edin.
:::

::: exercise exr:dlwt-omega {level=2}
$xe^x = 1$ denkleminin tek bir gerçek çözümü olduğunu ve bu çözümün aşkın olduğunu gösterin.
:::

::: exercise exr:dlwt-e-coefficients {level=2}
Şu serilerden hangileri @def:dlwt-e-function tanımının 2 ve 3 numaralı koşullarını sağlar: cebirsel $\beta$ ile $\sin\beta z$, $\ \sum z^n$, $\ \sum z^n/(n!)^2$?
:::

::: exercise exr:dlwt-log-independent {level=2}
Schanuel sanısının doğru olduğunu varsayın. $\log2$ ve $\log3$'ün cebirsel bağımsız olduğunu gösterin.
:::

::: exercise exr:dlwt-polynomial-value {level=3}
$P(x, y)$ cebirsel katsayılı bir polinom, $\alpha \neq 0$ da cebirsel olsun. $P(\alpha, y)$ polinomunun sıfır olmadığını varsayın. $P(\alpha, e^\alpha) \neq 0$ olduğunu gösterin. Bu değer ne zaman cebirseldir?
:::

::: exercise exr:dlwt-tower {level=3}
Schanuel sanısının doğru olduğunu varsayın. Önce $e$ ve $e^e$'nin, sonra da $e$, $e^e$ ve $e^{e^e}$'nin cebirsel bağımsız olduğunu gösterin.
:::

::: exercise exr:dlwt-linear-form {level=4 source=popken1929}
$\lvert a_0 + a_1e + a_2e^2\rvert$ için bir alt sınır bulun; burada $a_i$ sayıları, hepsi birden sıfır olmayan ve $H \geq 3$ olmak üzere $\lvert a_i\rvert \leq H$ koşulunu sağlayan tam sayılardır. Sınır yalnızca $H$'ye bağlı olabilir. Mutlak bir $c$ sabiti ile $H^{-c\log\log H}$ sınırının mümkün olduğunu gösterin. (@prop:dliu-hermite-fractions içindeki kesirleri uygun bir asal sayıyla kullanın.)
:::

::: exercise exr:dlwt-lean {level=2 lean=true}
Mathlib'de $\mathcal{E}$ halkası `AddMonoidAlgebra ℂ ℂ`, $\beta[\alpha]$ ise `single α β` olarak yazılır. İki üstelin çarpımı için kuralı ve $\mathcal{E}$'nin sıfır böleni olmadığını Lean'de ispatlayın.

```lean
import Mathlib.Algebra.Group.UniqueProds.VectorSpace
import Mathlib.Algebra.MonoidAlgebra.NoZeroDivisors
import Mathlib.Analysis.Complex.Basic

open AddMonoidAlgebra in
example (z w : ℂ) :
    (single z 1 * single w 1 : AddMonoidAlgebra ℂ ℂ) = single (z + w) 1 := by
  sorry

example (a b : AddMonoidAlgebra ℂ ℂ) (ha : a ≠ 0) (hb : b ≠ 0) :
    a * b ≠ 0 := by
  sorry
```
:::
