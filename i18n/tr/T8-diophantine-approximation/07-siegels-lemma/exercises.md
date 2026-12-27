---
title: Alıştırmalar
source: content/T8-diophantine-approximation/07-siegels-lemma/exercises.md
source_hash: "ba25c025"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dsie-exponents-four {level=1}
@sec:dsie-opening kısmındaki beş üssü $n = 4$ için hesaplayın. Hangi $s$ değerleri Siegel'in minimumunu verir?
:::

::: exercise exr:dsie-one-equation {level=1}
$3x + 5y + 7z = 0$ denkleminin tam sayı çözümlerinin kafesi için bir taban bulun ve @eq:dsie-covolume eşitliğini bu kafes için kontrol edin.
:::

::: exercise exr:dsie-index-two-terms {level=1}
$x^2y + xy^3$ polinomunun $(0, 0)$ noktasındaki indeksini $\frac12$ ve $\frac14$ ağırlıklarıyla, yani $d = (2, 4)$ için hesaplayın.
:::

::: exercise exr:dsie-liouville-constant {level=1}
@eq:dsie-liouville içindeki $c(\alpha)$ sabitini $\alpha = \sqrt[3]{2}$ için hesaplayın. Onu $\frac11$ ve $\frac54$ için $q^3\lvert\alpha - p/q\rvert$ ile karşılaştırın.
:::

::: exercise exr:dsie-cross-product {level=2}
$(a, b, c) \neq 0$, en büyük ortak böleni $g$ olan tam sayılar olsun. $ax + by + cz = 0$ denkleminin tam sayı çözümlerinin, eş hacmi $\sqrt{a^2 + b^2 + c^2}/g$ olan bir kafes oluşturduğunu vektörel çarpımla gösterin.
:::

::: exercise exr:dsie-index-power {level=2}
$\operatorname{ind}(P^r) = r\operatorname{ind}P$ olduğunu gösterin. $(x^3 - y^2)^5$ polinomunun $(0, 0)$ noktasındaki indeksini $d = (3, 2)$ için ve $d = (1, 1)$ için hesaplayın.
:::

::: exercise exr:dsie-index-derivative {level=2}
$P = 2x^3 + 2 - 3x^2y$, $\alpha = \sqrt[3]{2}$ ve $d = (2, 1)$ olsun. $P$'nin ve $\partial_{10}P$'nin $(\alpha, \alpha)$ noktasındaki indeksini hesaplayın. @prop:dsie-index-rules içindeki kural 3 burada bir eşitlik midir?
:::

::: exercise exr:dsie-degree-five {level=2}
$\alpha = \sqrt[5]{2}$, $\delta = \frac15$ ve $m = 10$ olsun. $k$'yi, @prop:dsie-thue-polynomial içindeki bilinmeyenlerin ve denklemlerin sayılarını ve Siegel lemmasındaki üssü hesaplayın.
:::

::: exercise exr:dsie-determinant-family {level=2}
@eq:dsie-two-parameters ile verilen polinomlar için $W$ determinantını hesaplayın. Hangi $p_1/q_1$ kesirleri için $P$ ve $\partial_{10}P$'nin her ikisi bir $(p_1/q_1, y)$ noktasında sıfır olabilir?
:::

::: exercise exr:dsie-gap-five-halves {level=2}
$\tau = \frac52$ olsun. $q \leq q'$ olan iki farklı çözümün $q' > \frac12q^{3/2}$ eşitsizliğini sağladığını gösterin. Kaç çözümün paydası $10$ ile $10^6$ arasında olabilir?
:::

::: exercise exr:dsie-cubic {level=2}
$m \neq 0$ bir tam sayı olsun. $x^3 - 2y^3 = m$ denkleminin tam sayılarda yalnızca sonlu sayıda çözümü olduğunu @thm:dsie-thue yardımıyla çıkarın.
:::

::: exercise exr:dsie-degree-two {level=2}
$n = 2$ için @thm:dsie-thue ifadesinin Liouville'in sınırından çıktığını gösterin. Sonra $\alpha$ rasyonel olsun. İspatın hangi adımı başarısız olur ve hangi üsler sonlu sayıda çözüm verir?
:::

::: exercise exr:dsie-quadratic {level=2}
Bütün $p$ ve $q \geq 1$ tam sayıları için $\lvert\sqrt2 - p/q\rvert > 1/((2\sqrt2 + 1)q^2)$ olduğunu gösterin. Sabiti $c(\sqrt2)$ ile karşılaştırın. $2$ üssü neden küçültülemez?
:::

::: exercise exr:dsie-siegel-thue {level=2}
@sec:dsie-opening kısmındaki Siegel üssünün $3 \leq n \leq 6$ için Thue'nun üssüne eşit, $n \geq 7$ için ondan küçük olduğunu gösterin.
:::

::: exercise exr:dsie-quadratic-siegel {level=3}
$K$, diskriminantı $d_K$ olan bir gerçek kuadratik cisim olsun. $1 \leq M < N$ ve $A \geq 1$ olsun; $a_{ij} \in \mathcal{O}_K$ elemanları $\operatorname{house}(a_{ij}) \leq A$ koşulunu sağlasın. $1 \leq i \leq M$ için $\sum_ja_{ij}x_j = 0$ sisteminin, $x \in \mathcal{O}_K^N$, $x \neq 0$ olan ve şunu sağlayan bir çözümü olduğunu gösterin:
$$ \operatorname{house}(x_j) \leq d_K^{N/(4(N-M))}(2NA)^{M/(N-M)} . $$
:::

::: exercise exr:dsie-loglog {level=3}
$\alpha$ gerçek ve $\tau > 2$ olsun. Yalnızca $\tau$'ya bağlı öyle $c_1$ ve $c_2$ sayıları olduğunu gösterin ki $N \geq 4$ için @eq:dsie-tau eşitsizliğinin en çok $c_1 + c_2\log\log N$ çözümü $q \leq N$ koşulunu sağlasın.
:::

::: exercise exr:dsie-siegel-exponent {level=4}
$1 \leq s < n$ olsun. $(x - \alpha)^m \mid P(x, \alpha)$ olan bir $P = \sum_{h \leq s}P_h(x)y^h$ alın. $j \leq s + \theta m$ olan bir $\partial_{j0}P$ türevinin $(p_1/q_1, p_2/q_2)$ noktasında sıfır olmadığını varsayın; burada $\theta$, $m$'ye ve $p_2/q_2$'ye bağlı değildir ve $q_1 \to \infty$ iken $\theta \to 0$ olur. Siegel bunu $s + 1$ boyutlu bir determinantla ispatladı. Bu durumda @eq:dsie-tau eşitsizliğinin $\tau > \frac n{s+1} + s$ için sonlu sayıda çözümü olduğunu gösterin.
:::

::: exercise exr:dsie-lean {level=2 lean=true}
$(0, 0)$ noktasındaki indeksi Lean'de tanımlayın ve $c \neq 0$ olan bir $cx^ay^b$ tek terimlisinin indeksinin $\frac a{d_1} + \frac b{d_2}$ olduğunu ispatlayın.

```lean
import Mathlib.Algebra.MvPolynomial.Basic
import Mathlib.Order.WithBot

open MvPolynomial

noncomputable def ind (d₁ d₂ : ℚ) (P : MvPolynomial (Fin 2) ℚ) : WithTop ℚ :=
  P.support.inf fun s => ((s 0 / d₁ + s 1 / d₂ : ℚ) : WithTop ℚ)

example (d₁ d₂ c : ℚ) (hc : c ≠ 0) (s : Fin 2 →₀ ℕ) :
    ind d₁ d₂ (monomial s c) = ((s 0 / d₁ + s 1 / d₂ : ℚ) : WithTop ℚ) := by
  sorry
```
:::
