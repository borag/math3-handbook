---
title: Alıştırmalar
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/exercises.md
source_hash: "aaf3b313"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dsun-six {level=1}
$x^3 - 3xy^2 + y^3 = 1$ denkleminin $\lvert x\rvert, \lvert y\rvert \leq 3$ olan altı tam sayı çözümünü bulun. $(x, y) \mapsto (-y, x - y)$ dönüşümünün formu değiştirmediğini ve altı çözümü, büyüklüğü $3$ olan iki yörüngeye ayırdığını gösterin.
:::

::: exercise exr:dsun-two {level=1}
$x + y = 1$ denkleminin $\mathbb{Q}$'nun $\{2\}$-birimlerindeki bütün çözümlerini, T2'nin yardımı olmadan bulun.
:::

::: exercise exr:dsun-ms-triple {level=1}
@thm:dsun-mason-stothers ifadesini $(t + 1)^2 - (t - 1)^2 = 4t$ için kontrol edin ve sınırın burada bir eşitlik olduğunu gösterin.
:::

::: exercise exr:dsun-reducible {level=2}
@prop:dsun-thue-condition içindeki iki istisnai durumu ayrıntılı olarak ispatlayın. $L$ bir doğrusal form olmak üzere $F = cL^k$ için ve $Q$, $\mathbb{Q}$ üzerinde indirgenemez olan belirsiz bir kuadratik form olmak üzere $F = cQ^k$ için, sonsuz çoklukta çözümü olan bir $m \neq 0$ bulun. Sıfırdan farklı bir değeri sonsuz kez alan indirgenebilir bir kübik form verin ve böyle her kübik formun, bir doğrusal formun küpünün bir sabit katı olduğunu gösterin.
:::

::: exercise exr:dsun-catalan-small {level=2}
$1 + 2^a = 3^b$ eşitliğini sağlayan bütün $a, b \geq 0$ tam sayılarını, $3$ ve $4$ modülüne göre denklikler ve bir çarpanlara ayırma ile bulun.
:::

::: exercise exr:dsun-two-three-five {level=2}
$2^a + 3^b = 5^c$ eşitliğini sağlayan bütün $a, b, c \geq 1$ tam sayılarını bulun. $a, b, c \geq 0$ olmasına izin verilirse hangi çözümler eklenir?
:::

::: exercise exr:dsun-mod-nine {level=2}
$x^3 - 2y^3 = 5$ denkleminin tam sayı çözümü olmadığını gösterin.
:::

::: exercise exr:dsun-six-images {level=2}
$x$, $x + y = 1$ denkleminin $K$'nin $S$-birimlerinde bir çözümü ve $y = 1 - x$ olsun. $1/x$, $1/(1 - x)$, $(x - 1)/x$ ve $x/(x - 1)$ değerlerinin de çözüm verdiğini gösterin. Hangi $x$ değerleri için altıdan az farklı değer vardır?
:::

::: exercise exr:dsun-golden {level=2}
$\mathbb{Z}[\frac{1 + \sqrt5}2]$ halkasının, $1 - u$ da bir birim olacak şekildeki bütün $u$ birimlerini bulun. Normu ve izi kullanın.
:::

::: exercise exr:dsun-norm-two {level=2}
$K$, normu $2$ olan bir asal ideali bulunan bir sayı cismi olsun. $\mathcal{O}_K$ halkasının, $1 - u$ da bir birim olacak şekilde hiçbir $u$ biriminin olmadığını gösterin.
:::

::: exercise exr:dsun-davenport {level=2}
$f, g \in \mathbb{C}[t]$ aralarında asal, $f$ sabit olmayan bir polinom ve $f^3 \neq g^2$ olsun. $\deg(f^3 - g^2) \geq \frac12\deg f + 1$ olduğunu gösterin.
:::

::: exercise exr:dsun-degenerate {level=2}
$x_1 + x_2 + x_3 + x_4 = 1$ denkleminin $\mathbb{Q}$'nun $\{2\}$-birimlerinde sonsuz çoklukta çözümü olduğunu ve bunların sonlu sayıda istisna dışında hepsinin $0$ olan bir kısmi toplamı bulunduğunu gösterin.
:::

::: exercise exr:dsun-recurrence {level=2}
$u_0 = 0$, $u_1 = 1$ ve $u_{n+2} = 2u_{n+1} - 3u_n$ olsun. @cor:dsun-recurrence için gereken varsayımın sağlandığını ve her $n \geq 1$ için $u_n \neq 0$ olduğunu gösterin.
:::

::: exercise exr:dsun-syzygy-two {level=3}
@lem:dsun-syzygy içindeki (1) maddesini $N = 2$ için, (3) maddesini de $N = 1$ için, lemmadan sonra verilen formlarla kontrol edin.
:::

::: exercise exr:dsun-abc-fermat {level=3}
abc sanısını varsayın. Öyle bir $n_0$ bulunduğunu gösterin ki $x^n + y^n = z^n$ denkleminin $n \geq n_0$ için pozitif tam sayılarda hiçbir çözümü olmasın. Ayrıca her $n \geq 4$ için $\gcd(x, y) = 1$ olan yalnızca sonlu sayıda çözüm bulunduğunu gösterin.
:::

::: exercise exr:dsun-from-units {level=4}
@thm:dsun-thue teoremini, @thm:dsun-s-unit teoreminden, Siegel'in @eq:dsun-siegel-identity özdeşliğiyle türetin [@evertsegyory2015].
:::

::: exercise exr:dsun-compute {level=2}
(Hesaplayın.) $x + y = 1$ denkleminin $\mathbb{Q}$'nun $\{2, 3, 11\}$-birimlerinde, $c \leq 10^{12}$ olan $a + b = c$ denklemlerinden gelen çözümlerini bulun. Kaç ikili vardır ve arama neyi ispatlar?
:::

::: exercise exr:dsun-lean {level=2 lean=true}
Mason ve Stothers teoremini Mathlib'deki biçimiyle kullanarak, $a^3 + b^3 = c^3$ denkleminin $\mathbb{Q}$ üzerinde sıfırdan farklı ve aralarında asal polinomlardaki bir çözümünde $\deg a = 0$ olduğunu gösterin.

```lean
import Mathlib.NumberTheory.FLT.Polynomial

open Polynomial

example {a b c : ℚ[X]} (ha : a ≠ 0) (hb : b ≠ 0) (hc : c ≠ 0)
    (hab : IsCoprime a b) (heq : a ^ 3 + b ^ 3 = c ^ 3) : a.natDegree = 0 := by
  sorry
```
:::
