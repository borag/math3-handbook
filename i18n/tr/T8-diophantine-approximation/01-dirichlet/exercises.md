---
title: Alıştırmalar
source: content/T8-diophantine-approximation/01-dirichlet/exercises.md
source_hash: "0b947f78"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dgeo-sqrt2-sqrt5 {level=1}
$(\sqrt2, \sqrt5)$ ikilisi için bütün en iyi $q \leq 50$ paydalarını ve sonuncusu için iki kesri bulun.
:::

::: exercise exr:dgeo-ellipse {level=1}
$K$, $\frac{x^2}9 + 4y^2 \leq 1$ elipsi olsun. $\mathbb{Z}^2$ için $\lambda_1$ ve $\lambda_2$'yi bulun ve @thm:dgeo-second-theorem içindeki her iki sınırı kontrol edin.
:::

::: exercise exr:dgeo-square-polar {level=1}
$\mathbb{R}^2$ içindeki $|x|_\infty \leq 1$ karesinin kutupsal cismini, sonra da bulduğunuz cismin kutupsal cismini bulun.
:::

::: exercise exr:dgeo-independent {level=1}
$1, \sqrt2, \sqrt3$ sayılarının $\mathbb{Q}$ üzerinde doğrusal bağımsız olduğunu gösterin.
:::

::: exercise exr:dgeo-pigeonhole {level=2}
$A$ gerçek bir $n \times m$ matris olsun ve $M, k \geq 1$, $(M + 1)^m > k^n$ koşulunu sağlayan tam sayılar olsun. $|q|_\infty \leq M$ ve $|Aq - p|_\infty < \frac1k$ olacak şekilde $q \in \mathbb{Z}^m$, $q \neq 0$ ve $p \in \mathbb{Z}^n$ bulunduğunu güvercin yuvası ilkesiyle ispatlayın.
:::

::: exercise exr:dgeo-plane-basis {level=2}
$K$ düzlemde bir elips, $\Lambda$ da düzlemde bir kafes olsun. $|v_i|_K = \lambda_i$ olan bağımsız $v_1, v_2 \in \Lambda$ vektörlerinin $\Lambda$'nın bir tabanı olduğunu gösterin. Bunun $|x| + |y| \leq 1$ karesi ve $\Lambda = \mathbb{Z}^2 + \mathbb{Z}(\frac12, \frac12)$ için yanlış olduğunu gösterin.
:::

::: exercise exr:dgeo-four {level=2}
$\Lambda = \mathbb{Z}^4 + \mathbb{Z}(\frac12, \frac12, \frac12, \frac12)$ ve $K$ birim yuvar olsun. Minimumları bulun. Minimumlara ulaşan ve taban olmayan dört vektör ile minimumlara ulaşan ve taban olan dört vektör bulun.
:::

::: exercise exr:dgeo-double-dual {level=2}
Her $\Lambda$ kafesi için $(\Lambda^*)^* = \Lambda$ olduğunu gösterin. $\Lambda' \subseteq \Lambda$, indeksi $k$ olan bir alt kafes olsun. $\Lambda^* \subseteq \Lambda'^*$ olduğunu ve indeksin aynı olduğunu gösterin.
:::

::: exercise exr:dgeo-box {level=2}
$K$, $c_1 \geq \dots \geq c_n > 0$ olmak üzere $|x_i| \leq c_i$ kutusu olsun. $\mathbb{Z}^n$ için minimumları ve $\lambda_1 \cdots \lambda_n\operatorname{vol} K$ çarpımını bulun.
:::

::: exercise exr:dgeo-digits {level=2}
$2^k$ sayısı $31$ ile ve $3^k$ sayısı $27$ ile başlayacak şekilde sonsuz çoklukta $k$ bulunduğunu gösterin. Bunların ilkini bulun.
:::

::: exercise exr:dgeo-line {level=2}
$\alpha = (\sqrt2, 1 - \sqrt2)$ olsun. $a \cdot \alpha \in \mathbb{Z}$ olan bütün $a \in \mathbb{Z}^2$ vektörlerini ve $\alpha$'nın katlarının modulo $1$ yaklaştığı bütün $\beta$ noktalarını bulun.
:::

::: exercise exr:dgeo-equality {level=2}
$\mathbb{R}^n$ içinde, $\mathbb{Z}^n$ kafesi için $\lambda_1 \cdots \lambda_n\operatorname{vol} K = \frac{2^n}{n!}$ olan bir $K$ dışbükey cismi bulun.
:::

::: exercise exr:dgeo-lambda-one {level=3}
$\beta$ bir Liouville sayısı (A5, @def:aclo-liouville) ve $\alpha = (\sqrt2, \beta)$ olsun. $1, \sqrt2, \beta$ sayılarının $\mathbb{Q}$ üzerinde bağımsız olduğunu ve $\omega(\alpha) = \infty$ ile $\lambda(\alpha) = 1$ olduğunu gösterin.
:::

::: exercise exr:dgeo-plane-second {level=3}
Düzlemdeki her $K$ dışbükey cismi için $\lambda_1\lambda_2\operatorname{vol} K \leq 4\operatorname{covol}(\Lambda)$ olduğunu ispatlayın. $\lambda_1 = 1$ durumuna indirgeyin. $K$'nin $v_1$'e paralel her doğru parçasını, yüksekliğinin $\lambda_2$ katına taşıyın; öyle ki parça aynı uzunlukla $\lambda_2K$ içinde kalsın. Sonra Blichfeldt lemmasını (T2, @lem:geon-blichfeldt) kullanın.
:::

::: exercise exr:dgeo-quantitative {level=3}
$\alpha \in \mathbb{R}^n$ kötü yaklaşılabilir bir vektör olsun. Öyle bir $C$ sayısı bulun ki bütün $\beta \in \mathbb{R}^n$ ve $0 < \varepsilon < 1$ için, $1 \leq q \leq C\varepsilon^{-n}$ ve her $i$ için $\lVert q\alpha_i - \beta_i \rVert \leq \varepsilon$ koşullarını sağlayan bir $q$ tam sayısı bulunsun.
:::

::: exercise exr:dgeo-khinchin-ends {level=4 source=jarnik1936}
$n = 2$ olsun; o hâlde $\frac{\omega}{\omega + 2} \leq \lambda \leq \frac{\omega - 1}2$ olur.

1. $\omega = 2$ ve $\lambda = \frac12$ olan bir nokta bulun. Eşitsizliklerin her iki ucu için $\omega = \infty$ olan noktalar bulun.
2. $2 < w < \infty$ olsun. $\omega = w$ ve $\lambda = \frac{w}{w + 2}$ olan bir nokta bulunduğunu gösterin. $\alpha_1$'i, $a_{k+1}$ kısmi bölümleri $q_k^{w-1}$ büyüklüğünde olacak şekilde alın ve hemen her $\alpha_2$'nin uygun olduğunu gösterin.
:::

::: exercise exr:dgeo-cube-roots {level=2 compute=true}
$(\sqrt[3]2, \sqrt[3]4)$ ikilisi için ilk on en iyi paydayı bulun. Bunların hangisinde $\sqrt q$ ile büyük olan hatanın çarpımı en küçüktür?
:::

::: exercise exr:dgeo-lean {level=2 lean=true}
İki gerçek sayı için Dirichlet teoremini Lean'de ispatlayın. $0 \leq k \leq N^2$ olmak üzere modulo $1$ alınan $k(x, y)$ noktalarını $N^2$ kareye dağıtın.

```lean
import Mathlib.Combinatorics.Pigeonhole
import Mathlib.Algebra.Order.Archimedean.Real.Basic
import Mathlib.Data.Finset.Prod
import Mathlib.Tactic

theorem dirichlet_two (x y : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ q : ℕ, ∃ a b : ℤ, 0 < q ∧ q ≤ N ^ 2 ∧
      |q * x - a| < 1 / N ∧ |q * y - b| < 1 / N := by
  sorry
```
:::
