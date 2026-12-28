---
title: Dış türev
source: content/N2-multivariable-calculus/16-differential-forms/04-df-exterior-derivative.md
source_hash: "5d29955c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:df-differential ile verilen $df$ diferansiyeli bir fonksiyonu bir 1-forma dönüştürür. Dış türev, $d$ işlemini her dereceden forma genişletir. Dereceyi 1 artırır.

::: definition def:exterior-derivative (Dış türev)
$\omega = \sum_I a_I \, dx_I$, $U$ üzerinde $C^1$ sınıfından bir $k$-form olsun. Şu $(k + 1)$-forma $\omega$'nın **dış türev**i (exterior derivative) denir:
$$ d\omega = \sum_I da_I \wedge dx_I = \sum_I \sum_{j=1}^{n} \frac{\partial a_I}{\partial x_j} \, dx_j \wedge dx_I . $$ {#eq:df-d}
$k = 0$ için bu, $df$ diferansiyelidir.
:::

::: lean def:exterior-derivative
:::

Yani katsayıların türevini alırız ve her $dx_I$'yı olduğu gibi bırakırız. Kural, $dx_I$'nın çarpanları artan sırada olmadığında da geçerlidir, çünkü onları sıralamak $dx_I$'yı ve $d(a_I \, dx_I)$'yı aynı işaretle değiştirir. İfadeleri kısa tutmak için, bundan sonra bu bölümdeki formlar ve dönüşümler, bir sınıf belirtmediğimizde, pürüzsüz, yani $C^\infty$ sınıfındandır.

## Gradyan, rotasyonel ve diverjans

$\mathbb{R}^3$ içinde $f$ bir fonksiyon, $\mathbf{F} = (P, Q, R)$ bir alan olsun. Bir 1-form için @eq:df-d şunu verir:
$$ d(P \, dx + Q \, dy + R \, dz) = (P_y \, dy + P_z \, dz) \wedge dx + (Q_x \, dx + Q_z \, dz) \wedge dy + (R_x \, dx + R_y \, dy) \wedge dz , $$
çünkü $P_x \, dx \wedge dx$, $Q_y \, dy \wedge dy$ ve $R_z \, dz \wedge dz$ terimleri 0'dır. Terimleri @prop:df-wedge-rules yardımıyla bir araya getirin. @eq:df-two-form-flux eşitliğindeki, $\mathbf{F} \cdot (\mathbf{u} \times \mathbf{v})$ değerini veren 2-formu kullanarak üç formül elde ederiz:
$$ \begin{aligned} df &= f_x \, dx + f_y \, dy + f_z \, dz , \\ d(P \, dx + Q \, dy + R \, dz) &= (R_y - Q_z) \, dy \wedge dz + (P_z - R_x) \, dz \wedge dx \\ &\quad + (Q_x - P_y) \, dx \wedge dy , \\ d(P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy) &= (P_x + Q_y + R_z) \, dx \wedge dy \wedge dz . \end{aligned} $$ {#eq:df-grad-curl-div}
Son satırda $dy \wedge dz \wedge dx$ ve $dz \wedge dx \wedge dy$, $dx \wedge dy \wedge dz$'ye eşittir, çünkü üç çarpanın devirli kaydırılması iki yer değişimidir. Böylece bir fonksiyonun dış türevi, gradyanının iş formudur. $\mathbf{F}$'nin iş formunun dış türevi, $\operatorname{curl} \mathbf{F}$'nin akı formudur. $\mathbf{F}$'nin akı formunun dış türevi $\operatorname{div} \mathbf{F} \, dx \wedge dy \wedge dz$'dir. @fig:df-forms-table içindeki resim bu sözlüğü gösterir. Düzlemde $d(P \, dx + Q \, dy) = (Q_x - P_y) \, dx \wedge dy$, @def:scalar-curl ile verilen skaler rotasyoneldir.

::: figure fig:df-forms-table {fig=n2-forms-table width=1.0}
$\mathbb{R}^3$ üzerinde her dereceden formlar (üst satır) ve bunlara karşılık gelen fonksiyonlar ve alanlar (alt satır). Üst satırdaki $d$ dış türevi, alt satırda gradyan, rotasyonel ve diverjans olur. Bir 1-form, katsayılarından oluşan alana iş formu aracılığıyla, bir 2-form ise alanına akı formu aracılığıyla karşılık gelir.
:::

## İki kural

::: proposition prop:df-d-product (Çarpım kuralı) {lean="none: the statement uses the wedge product of forms, which this library has not defined yet"}
$\alpha$ bir $k$-form ve $\beta$ bir $l$-form olsun; ikisi de $U$ üzerinde $C^1$ sınıfından olsun. O zaman
$$ d(\alpha \wedge \beta) = d\alpha \wedge \beta + (-1)^k \, \alpha \wedge d\beta . $$ {#eq:df-d-product}
:::

::: proof
İki taraf da $\alpha$ ve $\beta$ bakımından doğrusaldır, bu yüzden $\alpha = f \, dx_I$ ve $\beta = g \, dx_J$ alın. O zaman $\alpha \wedge \beta = fg \, dx_I \wedge dx_J$ olur ve $d(fg) = g \, df + f \, dg$ şunu verir:
$$ d(\alpha \wedge \beta) = g \, df \wedge dx_I \wedge dx_J + f \, dg \wedge dx_I \wedge dx_J . $$
İlk terim $(df \wedge dx_I) \wedge (g \, dx_J) = d\alpha \wedge \beta$'dır. İkinci terimde $dg$ 1-formunu $dx_I$'nın $k$ çarpanının ötesine taşıyın. @prop:df-wedge-rules gereğince bu, $(-1)^k$ işaretini verir ve terim $(-1)^k (f \, dx_I) \wedge (dg \wedge dx_J) = (-1)^k \alpha \wedge d\beta$ olur.
:::

::: theorem thm:d-squared-zero ($d \circ d = 0$)
$\omega$, $U$ üzerinde $C^2$ sınıfından bir $k$-form olsun. O zaman $d(d\omega) = 0$.
:::

::: proof
Doğrusallık nedeniyle $\omega = f \, dx_I$ alın. $f_j = \partial f / \partial x_j$ ve $f_{jl} = \partial f_j / \partial x_l$ yazın. O zaman $d\omega = \sum_j f_j \, dx_j \wedge dx_I$ ve
$$ d(d\omega) = \sum_{j=1}^{n} \sum_{l=1}^{n} f_{jl} \, dx_l \wedge dx_j \wedge dx_I . $$
$l = j$ olan terimler 0'dır, çünkü $dx_j \wedge dx_j = 0$. $l \ne j$ için $(j, l)$ ve $(l, j)$ terimleri birbirini götürür: Schwarz teoremine (@thm:schwarz) göre $f_{jl} = f_{lj}$ ve $dx_j \wedge dx_l = -dx_l \wedge dx_j$.
:::

::: lean thm:d-squared-zero
:::

@eq:df-grad-curl-div ile birlikte, teorem $\mathbb{R}^3$ içindeki bir fonksiyon için $\operatorname{curl} \nabla f = \mathbf{0}$ der, bir 1-form için ise $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ der. Bunlar @prop:curl-grad-zero ve @prop:div-curl-zero önermeleridir: tek bir ispatı olan tek bir teoremin iki durumu.

## Kapalı ve tam formlar

::: definition def:closed-form (Kapalı form)
$U$ üzerinde $d\omega = 0$ olan bir $k$-form $\omega$'ya **kapalı form** (closed form) denir.
:::

::: lean def:closed-form
:::

::: definition def:exact-form (Tam form)
$k \ge 1$ olsun. $U$ üzerinde $d\eta = \omega$ olan bir $(k - 1)$-form $\eta$ varsa, $U$ üzerindeki $\omega$ $k$-formuna **tam form** (exact form) denir.
:::

::: lean def:exact-form
:::

@thm:d-squared-zero gereğince her tam form kapalıdır: $\omega = d\eta$ ise $d\omega = d(d\eta) = 0$ olur. Bir 1-form $\omega = \sum_i a_i \, dx_i$ için @eq:df-d şunu verir:
$$ d\omega = \sum_{i < j} \Big( \frac{\partial a_j}{\partial x_i} - \frac{\partial a_i}{\partial x_j} \Big) \, dx_i \wedge dx_j . $$
Yani $\omega$, ancak ve ancak $(a_1, \dots, a_n)$ alanı kapalı bir alan (@def:closed-field) ise kapalıdır; $\omega$, ancak ve ancak bu alan korunumlu (@def:conservative-field) ise tamdır. Uzayda $\mathbf{F}$'nin akı formu, $\operatorname{div} \mathbf{F} = 0$ olduğunda kapalıdır ve $\mathbf{F}$'nin bir vektör potansiyeli varsa tamdır. Bölüm 12'nin sorusu, yani kapalı bir alanın ne zaman korunumlu olduğu, kapalı bir formun ne zaman tam olduğu sorusuna dönüşür. @sec:df-poincare bunu yanıtlar.

::: check chk:df-d
1. $\mathbb{R}^3$ üzerinde $d(xy \, dz + z \, dx)$ ifadesini hesaplayın.
2. $d(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)$ ifadesini hesaplayın.
3. $\omega = yz \, dx + xz \, dy + xy \, dz$ kapalı mı? Tam mı?
:::
