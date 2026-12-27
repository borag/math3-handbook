---
title: Alıştırmalar
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/exercises.md
source_hash: "ff8f0653"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dcfr-matrix-product {level=1}
$[2; 3, 4]$ sürekli kesrini üç matrisin çarpımı olarak yazın. Değerini ve ondan önceki yakınsayanı bu çarpımdan okuyun.
:::

::: exercise exr:dcfr-root-three {level=1}
$\sqrt3$ sayısının yaklaşım sabitini hesaplayın.
:::

::: exercise exr:dcfr-neighbors {level=1}
$(1, 5, 13)$ üçlüsünün Markov üçlüleri ağacındaki üç komşusunu bulun.
:::

::: exercise exr:dcfr-seven-points {level=1}
$\xi = \sqrt2 - 1$ ve $N = 7$ için yayların uzunluklarını ve her birinin kaç kez ortaya çıktığını bulun.
:::

::: exercise exr:dcfr-hurwitz {level=2}
$S_n = x_{n+1} + q_{n-1}/q_n$ olsun. $n \geq 1$ olmak üzere art arda gelen üç $S_{n-1}, S_n, S_{n+1}$ sayısından en az birinin $\sqrt5$'ten büyük olduğunu gösterin. Buradan $1/k(\xi) \geq \sqrt5$ sonucunu yeniden çıkarın.
:::

::: exercise exr:dcfr-negative {level=2}
$\xi$ ile $-\xi$ sayılarının denk olduğunu gösterin ve $-\xi$'nin kısmi bölümlerini $\xi$'ninkilerden bulun.
:::

::: exercise exr:dcfr-root-thirteen {level=2}
Lagrange spektrumunun $\sqrt{13}$ sayısını içerdiğini gösterin.
:::

::: exercise exr:dcfr-coprime {level=2}
Bir Markov üçlüsünün iki elemanının $1$'den büyük bir ortak böleni olmadığını gösterin.
:::

::: exercise exr:dcfr-edges {level=2}
$F_n$ Fibonacci sayıları olsun ve $P_0 = 0$, $P_1 = 1$, $P_{n+1} = 2P_n + P_{n-1}$ olsun. $n \geq 1$ için $(1, F_{2n-1}, F_{2n+1})$ ve $(2, P_{2n-1}, P_{2n+1})$ üçlülerinin, sıralama farkıyla, Markov üçlüleri olduğunu gösterin.
:::

::: exercise exr:dcfr-first-integral {level=2}
@eq:dcfr-integrals içindeki $A_1$ ve $A_2$ değerlerini hesaplayın. $A_2$'den $\frac{19}{7} < e < 2.7265$ olduğunu çıkarın.
:::

::: exercise exr:dcfr-square {level=2}
$\xi^2$ irrasyonel olsun. $\mu(\xi) \leq 2\mu(\xi^2)$ olduğunu gösterin.
:::

::: exercise exr:dcfr-moebius {level=2}
$\xi$ irrasyonel olsun ve $a, b, c, d$, $ad - bc \neq 0$ koşulunu sağlayan tam sayılar olsun. $\frac{a\xi+b}{c\xi+d}$ sayısının irrasyonellik üssünün $\xi$'ninkiyle aynı olduğunu gösterin.
:::

::: exercise exr:dcfr-e-quotient {level=2}
$\frac{e+1}{e-1} = [2; 6, 10, 14, \dots]$ olduğunu gösterin. Önce $A_{n+1} = (4n+2)A_n + A_{n-1}$ bağıntısını @eq:dcfr-e-recurrences bağıntılarından çıkarın.
:::

::: exercise exr:dcfr-third {level=3}
Lagrange spektrumunun üçüncü elemanının $\sqrt{221}/5$ olduğunu ve bu elemanın yalnızca $[\overline{2; 2, 1, 1}]$ sayısına denk olan sayılara ait olduğunu gösterin.
:::

::: exercise exr:dcfr-uncountable {level=3}
Yaklaşım sabiti $\frac13$ olan sayılamaz sayıda çok sayı bulunduğunu gösterin. $2, 2$ bloklarını, gittikçe uzayan ve $1$'lerden oluşan dizilerle birbirinden ayırın.
:::

::: exercise exr:dcfr-prime-power {level=4 source=zhang2007}
$m = p^n$ bir Markov sayısı olsun; burada $p$ asal ve $n \geq 1$'dir. $m$'nin tek bir Markov üçlüsünün en büyük elemanı olduğunu gösterin. İki $(a, b, m)$ ve $(a', b', m)$ üçlüsü için $(ab')^2 - (a'b)^2$ ve $(aa')^2 - (bb')^2$ sayılarını $m^2$ modülüne göre inceleyin.
:::

::: exercise exr:dcfr-table {level=2 compute=true}
Kare olmayan $d \leq 50$ sayıları için $1/k(\sqrt d)$ değerlerinin bir tablosunu @prop:dcfr-period yardımıyla yapın. Bir formül tahmin edin ve onu ispatlayın.
:::

::: exercise exr:dcfr-lean {level=2 lean=true}
Markov üçlüleri ağacının iniş adımını Lean'de ispatlayın.

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring

example (x y z : ℤ) (hx : 0 < x) (hxy : x < y) (hyz : y < z)
    (h : x ^ 2 + y ^ 2 + z ^ 2 = 3 * x * y * z) :
    x ^ 2 + y ^ 2 + (3 * x * y - z) ^ 2 = 3 * x * y * (3 * x * y - z) ∧
      0 < 3 * x * y - z ∧ 3 * x * y - z < y := by
  sorry
```
:::
