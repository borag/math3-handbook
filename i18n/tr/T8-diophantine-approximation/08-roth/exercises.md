---
title: Alıştırmalar
source: content/T8-diophantine-approximation/08-roth/exercises.md
source_hash: "0f53cb01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:drot-quadratic {level=1}
Karesel irrasyonel bir $\alpha$ için Roth teoremini bu bölümün araçlarını kullanmadan ispatlayın: $\alpha$'ya bağlı bir $c > 0$ ile bütün kesirler için $\lvert\alpha - p/q\rvert > c/q^2$ olduğunu gösterin.
:::

::: exercise exr:drot-index-example {level=1}
$(x - 1)^2(y - 1)$ polinomunun $(1, 1)$ noktasındaki indeksini $d = (2, 1)$, $d = (1, 1)$ ve $d = (3, 3)$ için hesaplayın.
:::

::: exercise exr:drot-three-power {level=1}
$\xi = \sum_{k\geq0}2^{-3^k}$ sayısının aşkın olduğunu ve bir Liouville sayısı olmadığını gösterin.
:::

::: exercise exr:drot-epsilon-zero {level=1}
$\varepsilon = 0$ alınırsa @thm:drot-roth ile verilen teoremin her cebirsel irrasyonel $\alpha$ için yanlış hâle geldiğini gösterin.
:::

::: exercise exr:drot-thue-equation {level=2}
$x^4 - 2y^4 = x + y$ denkleminin tam sayılarda yalnızca sonlu sayıda çözümü olduğunu gösterin.
:::

::: exercise exr:drot-almost-all {level=2}
Bölüm 11'deki Khinchin teoremini kullanarak hemen hemen her gerçek $\alpha$ için şunu gösterin: $\lvert\alpha - p/q\rvert < 1/(q^2\log q)$ eşitsizliğinin $q \geq 2$ olan sonsuz sayıda çözümü vardır, $\lvert\alpha - p/q\rvert < 1/(q^2(\log q)^{1+\varepsilon})$ eşitsizliğinin ise her $\varepsilon > 0$ için yalnızca sonlu sayıda çözümü vardır.
:::

::: exercise exr:drot-count-one {level=2 lean=true}
@lem:drot-counting ile verilen lemmayı $m = 1$ için doğrudan ispatlayın: $d \geq 1$ ve $0 \leq \varepsilon \leq \frac12$ için, en çok $e^{-2\varepsilon^2}(d + 1)$ tane $i$ tam sayısı, $0 \leq i \leq d$ olmak üzere, $i \leq (\frac12 - \varepsilon)d$ eşitsizliğini sağlar. Sonra bunu Lean'de ispatlayın.

```lean
import Mathlib.Analysis.SpecialFunctions.Exp

example (d : ℕ) (hd : 1 ≤ d) (ε : ℝ) (h0 : 0 ≤ ε) (h1 : ε ≤ 1 / 2) :
    (((Finset.range (d + 1)).filter (fun i : ℕ => (i : ℝ) ≤ (1 / 2 - ε) * d)).card : ℝ)
      ≤ Real.exp (-2 * ε ^ 2) * (d + 1) := by
  sorry
```
:::

::: exercise exr:drot-chebyshev {level=2}
Chebyshev eşitsizliğiyle daha zayıf bir sayma lemması ispatlayın: $\varepsilon > 0$ için, kutunun noktaları içinde $\sum_h i_h/d_h \leq m(\frac12 - \varepsilon)$ koşulunu sağlayanların payı en çok $1/(4\varepsilon^2m)$ olur. Bu, Roth teoreminin ispatı için yeterli midir?
:::

::: exercise exr:drot-expansion {level=2}
$P \in \mathbb{Z}[x_1, \dots, x_m]$ polinomunun $x_h$ değişkenine göre derecesi en çok $d_h$ olsun ve $r = (p_1/q_1, \dots, p_m/q_m)$ olsun. $q_1^{d_1}\cdots q_m^{d_m}\partial_JP(r)$ sayısının her $J$ için bir tam sayı olduğunu ve $\lvert\partial_JP(r)\rvert \leq 2^{d_1+\dots+d_m}H(P)\prod_h\max(1, \lvert r_h\rvert)^{d_h}$ olduğunu gösterin.
:::

::: exercise exr:drot-derivative-index {level=2}
@prop:drot-index-rules içindeki kural 3'ün kesin eşitsizlik olabileceğini, $(0, 0)$ noktasında $P = x^2 + y$ ve $d = (2, 2)$ ile gösterin. Tek değişkenli durumda, sıfırın mertebesi en az $j$ olduğunda bu kuralın bir eşitlik olduğunu gösterin.
:::

::: exercise exr:drot-wronskian-three {level=2}
$\mathbb{Q}[x, y]$ içindeki $x$, $y$ ve $xy$ için sıfırdan farklı bir genelleştirilmiş Wronskiyen veren çoklu indisler bulun. $x + y$, $x - y$ ve $x$ polinomlarının her genelleştirilmiş Wronskiyeninin $0$ olduğunu gösterin.
:::

::: exercise exr:drot-char-p {level=2}
@lem:drot-wronskian ile verilen lemmanın karakteristiği $p > 0$ olan bir cisim üzerinde geçerli olmadığını gösterin.
:::

::: exercise exr:drot-lemma-one {level=2}
$m = 1$ için Roth lemmasının, Gauss lemmasının şu biçimi olduğunu gösterin: $(qx - p)^k$ polinomu $P \in \mathbb{Z}[x]$, $P \neq 0$ polinomunu bölüyorsa ve $\gcd(p, q) = 1$ ise $q^k \leq H(P)$ olur. $0 \leq p \leq q$ olmak üzere $P = (qx - p)^k$ polinomunun $q^k \leq H(P) \leq (2q)^k$ koşulunu sağladığını, dolayısıyla sınırın $2^k$ çarpanı farkıyla keskin olduğunu gösterin.
:::

::: exercise exr:drot-ten-power {level=2}
Roth teoremiyle $\sum_{k\geq1}10^{-\lfloor2.5^k\rfloor}$ sayısının aşkın olduğunu gösterin. Roth teoremi $\sum_k10^{-\lfloor1.5^k\rfloor}$ için neden yeterli değildir?
:::

::: exercise exr:drot-tower {level=3}
$\alpha$, yakınsayanları $p_n/q_n$ olan bir cebirsel irrasyonel sayı olsun. Her $\varepsilon > 0$ için, yeterince büyük bütün $n$ değerlerinde $\log\log q_n \leq \varepsilon n$ olduğunu gösterin.
:::

::: exercise exr:drot-decreasing-degrees {level=3}
@thm:drot-roth-lemma ile verilen lemmanın $m = 2$ için varsayım 2 olmadan yanlış hâle geldiğini gösterin: $d_1 = d_2 = d$ ve $P = (x_1 - x_2)^d$ alındığında, büyük $q$'lu $p/q$ kesirleri için diğer bütün varsayımlar sağlanabilir, oysa indeks $1$ olur.
:::

::: exercise exr:drot-window {level=4}
$\alpha$, derecesi $n \geq 2$ olan bir cebirsel sayı ve $0 < \varepsilon \leq 1$ olsun. $Q$, $\alpha$ ve $\varepsilon$'a bağlı olarak yeterince büyükse, @eq:drot-roth eşitsizliğinin $Q \leq q \leq Q^k$ koşulunu sağlayan ve en sade biçimde olan en çok $1 + \log k/\log(1 + \varepsilon/2)$ çözümü olduğunu gösterin. Sonra $\alpha$ bir cebirsel tam sayı olsun. Kısım 8.7'deki ispatı kullanarak, büyük $q$'lu bütün çözümlerin en çok $m - 1$ tane $[Q, Q^{2/\omega}]$ penceresinde bulunduğunu gösterin.
:::

::: exercise exr:drot-cube-root-compute {level=2 compute=true}
$\sqrt[3]2$ sayısının ilk $40$ kısmi bölümünü Kısım 8.9'daki yöntemle hesaplayın; ilk üçünü elle, diğerlerini bilgisayarla bulun. Sonra bunlardan @thm:dcfr-exponent yardımıyla yakınsayanların üslerini bulun ve @fig:drot-convergents ile karşılaştırın.
:::
