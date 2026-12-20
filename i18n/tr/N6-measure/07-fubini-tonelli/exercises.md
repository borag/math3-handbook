---
title: Alıştırmalar
source: content/N6-measure/07-fubini-tonelli/exercises.md
source_hash: "f2e4fd84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fub-disc {level=1}
$E$, $\mathbb{R}^2$ içindeki kapalı birim daire olsun. $E_x$ ve $E^y$ kesitlerini bulun ve @eq:fub-cavalieri ile $m_2(E)$ değerini bulun.
:::

::: exercise exr:fub-xy-triangle {level=1}
$\int x y \, dm_2$ integralini birim kare üzerinde ve $\{0 \le y \le x \le 1\}$ üçgeni üzerinde, her seferinde iki sırayla da bulun.
:::

::: exercise exr:fub-dirac-product {level=1}
$a \in X$ ve $b \in Y$ olsun. $\delta_a \otimes \delta_b = \delta_{(a, b)}$ olduğunu gösterin. σ-sonlu bir $\nu$ ve ölçülebilir $f \ge 0$ için $\int f \, d(\delta_a \otimes \nu) = \int f(a, y) \, d\nu(y)$ olduğunu gösterin.
:::

::: exercise exr:fub-rectangle-algebra {level=2}
Ölçülebilir dikdörtgenlerin sonlu ayrık birleşimlerinin, $X \times Y$ kümesinin alt kümelerinden oluşan bir cebir oluşturduğunu gösterin.
:::

::: exercise exr:fub-bad-cube {level=2}
$(0, 1]^2$ üzerinde $f(x, y) = \dfrac{x - y}{(x + y)^3}$ olsun. İki ardışık integralin $\frac12$ ve $-\frac12$ olduğunu gösterin. Fubini teoreminin hangi koşulu sağlanmıyor?
:::

::: exercise exr:fub-power-log {level=2}
$0 \le a < b$ için $\displaystyle\int_0^1 \frac{x^b - x^a}{\ln x} \, dx = \ln \frac{1 + b}{1 + a}$ olduğunu gösterin. İntegrantı, $x^y$ fonksiyonunun $y \in [a, b]$ üzerindeki integrali olarak yazın.
:::

::: exercise exr:fub-sinc {level=2}
$R > 0$ olsun. Fubini teoremini $(0, R) \times (0, \infty)$ üzerinde $e^{-xy} \sin x$ fonksiyonuna uygulayarak şunu gösterin:
$$ \int_0^R \frac{\sin x}{x} \, dx = \frac{\pi}{2} - \int_0^\infty e^{-Ry} \, \frac{y \sin R + \cos R}{1 + y^2} \, dy . $$
Buradan $R \to \infty$ iken $\int_0^R \frac{\sin x}{x} \, dx \to \frac{\pi}{2}$ olduğunu çıkarın. Bu, @exr:mct-sinc-limit alıştırmasının ikinci bir ispatıdır.
:::

::: exercise exr:fub-layer-exp {level=2}
$[0, \infty)$ üzerinde $f(x) = e^{-x}$ için @eq:fub-layer-cake katmanlı pasta formülünü kontrol edin.
:::

::: exercise exr:fub-layer-powers {level=2}
$\mu$ σ-sonlu, $f$ ölçülebilir ve $0 < p < \infty$ olsun. $\int |f|^p \, d\mu = \int_0^\infty p t^{p - 1} \lambda_f(t) \, dt$ olduğunu gösterin.
:::

::: exercise exr:fub-uniform-pair {level=2}
$X$ ve $Y$, $[0, 1]$ üzerinde bağımsız ve düzgün olsun. @thm:fub-tonelli ile $\mathbb{E}[|X - Y|]$ değerini bulun ve @def:fub-convolution ile $X + Y$ için yoğunluğu bulun.
:::

::: exercise exr:fub-graph-null {level=2}
$f : \mathbb{R} \to \mathbb{R}$ Borel ölçülebilir olsun. $f$'nin grafiği olan $\{(x, f(x)) : x \in \mathbb{R}\}$ kümesinin, $m_2$-ölçüsü $0$ olan bir Borel kümesi olduğunu gösterin.
:::

::: exercise exr:fub-complete-proof {level=3}
@thm:fub-complete teoremini iki adımda ispatlayın.

1. $E$ bir $\lambda$-sıfır kümesi olsun. Hemen her $x$ için $E_x$ kümesinin $\nu$-ölçülebilir olduğunu ve $\nu(E_x) = 0$ olduğunu gösterin.
2. $f$, $\lambda$-ölçülebilir olsun. Bir $\lambda$-sıfır kümesinin dışında $f = g$ olan ve $\mathcal{A} \otimes \mathcal{B}$-ölçülebilir bir $g$ fonksiyonunu kullanın ve ispatı tamamlayın.
:::

::: exercise exr:fub-lebesgue-completion {level=3}
$\mathbb{R}^2$ içindeki Lebesgue kümeleri üzerinde Lebesgue ölçüsü $m_2$'nin, $\mathcal{L} \otimes \mathcal{L}$ üzerindeki $m \otimes m$ ölçüsünün tamlaması olduğunu gösterin.
:::

::: exercise exr:fub-parts {level=3}
$F$ ve $G$ artan ve sağdan sürekli olsun, ölçüleri $\mu_F$ ve $\mu_G$ olsun (@def:omeas-stieltjes) ve $a < b$ olsun. Soldan limiti $F(y-)$ ile gösterin. Şunu gösterin:
$$ \int_{(a, b]} G \, d\mu_F + \int_{(a, b]} F(y-) \, d\mu_G(y) = F(b) G(b) - F(a) G(a) . $$
$(a, b]^2$ karesinin $\mu_F \otimes \mu_G$ ölçüsünü, köşegenle ikiye ayrılmış iki parça hâlinde hesaplayın. Formülü $F = G = \mathbf{1}_{[0, \infty)}$, $a = -1$ ve $b = 1$ için kontrol edin.
:::

::: exercise exr:fub-normal {level=3}
Bir $b \ge 2$ tabanı sabitleyin. $x \in [0, 1)$ sayısının $b$ tabanındaki basamaklarının, $m$ altında $\{0, \dots, b - 1\}$ üzerinde bağımsız ve düzgün olduğunu gösterin. Sonra hemen her $x$ için, $j$ basamaklık her $w$ bloğunun ilk $n$ basamak arasında görünme sıklığının $b^{-j}$ değerine yakınsadığını gösterin. Basamakları $j$ modülündeki kalanlarına göre $j$ sınıfa ayırın; böylece aynı sınıftaki bloklar çakışmaz.
:::

::: exercise exr:fub-fubini-1907 {level=4 source=fubini1907}
Fubini'nin notu [@fubini1907], bir çift Lebesgue integralinin ardışık integrallere eşit olduğunu ispatlar. $f$, $Q = [0, 1]^2$ üzerinde Lebesgue integrallenebilir olsun.

1. @thm:fub-complete teoremini kullanarak $\int_Q f \, dm_2 = \int_0^1 \big( \int_0^1 f(x, y) \, dy \big) dx$ olduğunu gösterin. Buradaki iç integral hemen her $x$ için vardır.
2. $V \subseteq [0, 1]$ bir Vitali kümesi ve $f = \mathbf{1}_{\{1/2\} \times V}$ olsun. $f$'nin $Q$ üzerinde Lebesgue integrallenebilir olduğunu, ama $f_{1/2}$'nin Lebesgue ölçülebilir olmadığını gösterin. Demek ki “hemen her $x$” ifadesi “her $x$” olamaz.
:::

::: exercise exr:fub-tonelli-1909 {level=4 source=tonelli1909}
Tonelli'nin makalesi [@tonelli1909], $f \ge 0$ olan bir fonksiyon için hiçbir integrallenebilirlik koşulunun gerekmediğini gösterdi. Bunu kullanarak şunu ispatlayın: $\mu$ ve $\nu$ σ-sonlu ise, $f$, $X \times Y$ üzerinde ölçülebilir ise ve $\int_X \big(\int_Y |f(x, y)| \, d\nu\big) d\mu < \infty$ ise, $f$ integrallenebilirdir ve @eq:fub-fubini geçerlidir. Bunu $(0, \infty)^2$ üzerinde $f(x, y) = \frac{e^{-y} \sin(xy)}{1 + x^2}$ fonksiyonuna uygulayın ve $\int f$ değerini bulun.
:::

::: exercise exr:fub-compute {level=2 compute=true}
@alg:fub-digits algoritmasının paketiyle, her biri $b = 30$ basamaktan oluşan $U_0, \dots, U_3$ için $10\,000$ örnek üretin ve $X_i = -\ln(1 - U_i)$ alın.

1. Her $X_i$'nin ortalamasını ve $X_0 X_1$'in ortalamasını bulun. Bunlar kaç olmalı?
2. @fig:fub-strong-law içindeki resimde olduğu gibi $X_0$'ın birikimli ortalamalarını çizin.
:::

::: exercise exr:fub-lean {level=2 lean=true}
Mathlib ile Lean'de `μ` ve `ν` s-sonlu ölçüler olsun ve `f : α → β → ℝ≥0∞` fonksiyonu `Measurable (Function.uncurry f)` koşulunu sağlasın. `∫⁻ x, ∫⁻ y, f x y ∂ν ∂μ = ∫⁻ y, ∫⁻ x, f x y ∂μ ∂ν` eşitliğini `MeasureTheory.lintegral_lintegral_swap` ile ispatlayın.
:::
