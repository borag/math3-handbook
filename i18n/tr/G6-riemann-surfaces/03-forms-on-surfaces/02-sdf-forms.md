---
title: "(1, 0) ve (0, 1) tipinde formlar"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/02-sdf-forms.md
source_hash: "1b2299e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Riemann yüzeyi pürüzsüz bir yüzeydir, bu yüzden G4'ün diferansiyel formları onun üzerinde vardır. Karmaşık yapı her karmaşık $1$-formu, biri $dz$ gibi, öteki $d\bar{z}$ gibi davranan iki parçaya ayırır. Dış türev de aynı biçimde ayrılır.

## Karmaşık formlar

$X$ bir Riemann yüzeyi olsun. @prop:rsurf-orientable gereğince bu, her $z = x + i y$ karmaşık haritasının pozitif olduğu yönlendirilmiş pürüzsüz bir yüzeydir. $X$ üzerinde bir karmaşık $k$-form, @def:dfm-k-form anlamındaki iki $\alpha$ ve $\beta$ $k$-formunun $\omega = \alpha + i \beta$ toplamıdır. $k = 1$ için onun bir noktadaki $\omega_p$ değeri $\mathbb{R}$-doğrusal bir $T_p X \to \mathbb{C}$ dönüşümüdür, yani [[cotangent-space|kovektörlerin]] karmaşık katsayılı bir bileşimidir (@def:tgt-cotangent-space). Kama çarpımı, dış türev (@def:dfm-exterior-derivative), geri çekmeler ve integraller $\mathbb{C}$-doğrusallıkla genişler ve $\bar{\omega} = \alpha - i \beta$'dır. Aksini söylemedikçe bu bölümde formlar pürüzsüz ve karmaşıktır.

Bir $z = x + i y$ haritasında $dz = dx + i \, dy$ ve $d\bar{z} = dx - i \, dy$ koyun. O zaman $dx = \frac{1}{2} (dz + d\bar{z})$ ve $dy = \frac{1}{2i} (dz - d\bar{z})$ olur. Demek ki her $1$-form, haritanın tanım kümesi üzerinde şudur:
$$ P \, dx + Q \, dy = \tfrac{1}{2} (P - i Q) \, dz + \tfrac{1}{2} (P + i Q) \, d\bar{z} . $$ {#eq:sdf-type-split}
$2$-formlar için $dx \wedge dx = 0 = dy \wedge dy$ şunu verir:
$$ dz \wedge d\bar{z} = -2 i \, dx \wedge dy , \qquad dx \wedge dy = \tfrac{i}{2} \, dz \wedge d\bar{z} . $$ {#eq:sdf-area}

$w$ başka bir harita olsun. Kesişimde $w$, $z$'nin holomorf bir fonksiyonudur, türevi $w' = dw/dz$'dir ve Cauchy-Riemann denklemleri şunu verir:
$$ dw = w' \, dz , \qquad d\bar{w} = \overline{w'} \, d\bar{z} , \qquad dw \wedge d\bar{w} = |w'|^2 \, dz \wedge d\bar{z} . $$ {#eq:sdf-chart-change}
Demek ki $dz$'nin bir katı $dw$'nin bir katıdır ve $d\bar{z}$'nin bir katı $d\bar{w}$'nin bir katıdır.

::: definition def:sdf-type (Bir 1-formun tipi) {lean="none: Mathlib has no differential forms on a manifold, so it has no forms of type (1, 0) and (0, 1)"}
$X$ üzerindeki bir $\omega$ $1$-formu, her haritada pürüzsüz bir $f$ fonksiyonuyla $f \, dz$ ise ona **(1, 0) tipinde form** (form of type (1, 0)) denir. Her haritada $f \, d\bar{z}$ ise ona **(0, 1) tipinde form** (form of type (0, 1)) denir. $\omega$'nın tipinin $(1, 0)$ ya da $(0, 1)$ olduğunu da söyleriz. @eq:sdf-chart-change gereğince bir atlasın haritalarını kontrol etmek yeter.
:::

@eq:sdf-type-split gereğince her $1$-form, parçaları bu iki tipte olmak üzere, $\omega = \omega^{1,0} + \omega^{0,1}$'dir. Parçalar biriciktir, çünkü $dz$ ve $d\bar{z}$ her noktada $\mathbb{C}$ üzerinde doğrusal bağımsızdır. Demek ki haritaya bağlı değildirler. $\omega$'nın tipi $(1, 0)$ ise $\bar{\omega}$'nın tipi $(0, 1)$'dir. $\omega$ ve $\eta$'nın tipi aynıysa $\omega \wedge \eta = 0$'dır, çünkü $dz \wedge dz = 0$'dır.

Tipler harita olmadan da okunabilir. Bir haritada $a \, \partial_x + b \, \partial_y$ teğet vektörü $a + i b$ karmaşık sayısına karşılık gelir ve @eq:sdf-chart-change gereğince $i$ ile çarpma haritaya bağlı değildir. Bunu $J \colon T_p X \to T_p X$ ile gösterin; böylece $J \partial_x = \partial_y$ ve $J \partial_y = -\partial_x$ olur. O zaman $dz(J v) = i \, dz(v)$ ve $d\bar{z}(J v) = - i \, d\bar{z}(v)$ olur. Demek ki her $\omega_p$, $\mathbb{C}$-doğrusal olduğunda $\omega$'nın tipi $(1, 0)$'dır, her $\omega_p$ eşlenik doğrusal olduğunda ise tipi $(0, 1)$'dir (@fig:sdf-type).

::: figure fig:sdf-type {fig=g6-sdf-type width=0.95}
$\alpha = 1.2 \, dx + 0.8 \, dy$ gerçek kovektörü ve iki parçası, $v = e^{it}$ teğet vektörlerinin birim çemberinden $\mathbb{C}$'ye dönüşümler olarak. (a) $a = 0.6 - 0.4 i$ olmak üzere $\alpha^{1,0}(v) = a e^{it}$, $v$ ile birlikte döner. (b) $\alpha^{0,1}(v) = \bar{a} e^{-it}$, $v$'ye ters yönde döner. (c) Toplamları $\alpha(v) = 2 \operatorname{Re}(a e^{it})$ gerçek eksen üzerinde, $-2|a|$ ile $2|a|$ arasında kalır. Noktalar $t = 0$, $\pi/4$ ve $\pi/2$'deki değerlerdir.
:::

## ∂ ve ∂̄ operatörleri

$f$, $X$ üzerinde pürüzsüz bir fonksiyon olsun. $df$'nin iki parçasını bir haritada [[wirtinger-derivatives|Wirtinger türevleri]] (@def:hol-wirtinger) verir: $P = f_x$ ve $Q = f_y$ ile @eq:sdf-type-split şöyle okunur:
$$ df = \frac{\partial f}{\partial z} \, dz + \frac{\partial f}{\partial \bar{z}} \, d\bar{z} . $$ {#eq:sdf-df-split}

::: definition def:sdf-dolbeault ($\partial$ ve $\bar{\partial}$ operatörleri) {lean="none: Mathlib has no differential forms on a manifold and no exterior derivative of such forms"}
$X$ üzerindeki bir $f$ fonksiyonu için $\partial f$, $df$'nin $(1, 0)$ tipindeki parçası, $\bar{\partial} f$ ise $(0, 1)$ tipindeki parçasıdır. Bir $\omega$ $1$-formu için şunları koyun:
$$ \partial \omega = d(\omega^{0,1}) , \qquad \bar{\partial} \omega = d(\omega^{1,0}) . $$ {#eq:sdf-dolbeault}
$\bar{\partial}$ operatörüne $X$'in **Dolbeault operatörü** (Dolbeault operator) denir.
:::

Demek ki fonksiyonlar ve $1$-formlar üzerinde $d = \partial + \bar{\partial}$'dir. Bir haritada $\omega = f \, dz + g \, d\bar{z}$ olsun ve $f_{\bar{z}} = \partial f/\partial \bar{z}$, $g_z = \partial g/\partial z$ yazın. O zaman $\bar{\partial} \omega = df \wedge dz = f_{\bar{z}} \, d\bar{z} \wedge dz$ ve $\partial \omega = dg \wedge d\bar{z} = g_z \, dz \wedge d\bar{z}$ olur. Tanım gereğince $\partial \partial f = d((\partial f)^{0,1}) = 0$'dır ve aynı biçimde $\bar{\partial} \bar{\partial} f = 0$'dır. $d(df) = 0$ (@thm:dfm-dd-zero) olduğundan $\partial \bar{\partial} f = - \bar{\partial} \partial f$ çıkar. Bir haritada
$$ \partial \bar{\partial} f = \frac{\partial^2 f}{\partial z \, \partial \bar{z}} \, dz \wedge d\bar{z} = - \frac{i}{2} \Big( \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2} \Big) \, dx \wedge dy , $$ {#eq:sdf-laplace}
çünkü $4 \, \partial^2 f/\partial z \, \partial \bar{z}$, $\Delta f = f_{xx} + f_{yy}$ Laplasyenidir. $\Delta f$ fonksiyonu haritaya bağlıdır, ama $\partial \bar{\partial} f$ formu bağlı değildir. Demek ki bir Riemann yüzeyi üzerinde harmonik fonksiyonlardan söz edilebilir.

::: proposition prop:sdf-holomorphic-dbar (Holomorf fonksiyonlar) {lean="none: the statement uses the Dolbeault operators on forms on a surface, which Mathlib does not have"}
$f$, bir $X$ Riemann yüzeyi üzerinde pürüzsüz bir fonksiyon olsun. O zaman $f$ ancak ve ancak $\bar{\partial} f = 0$ ise holomorftur ve bu durumda $df = \partial f$'dir.
:::

::: proof
@eq:sdf-df-split gereğince $\bar{\partial} f = 0$ ancak ve ancak her haritada $\partial f/\partial \bar{z} = 0$ ise sağlanır. Pürüzsüz bir $f$ için bu, iki Cauchy-Riemann denklemidir, dolayısıyla $f$'nin her haritada holomorf olduğunu söyler (@thm:hol-cauchy-riemann). O zaman $df = \partial f + \bar{\partial} f = \partial f$ olur.
:::

Holomorf bir $F \colon X \to Y$ dönüşümü bunların hepsine uyar. Haritalarda $w = F(z)$'dir, dolayısıyla $F^* dw = F'(z) \, dz$ ve $F^* d\bar{w} = \overline{F'(z)} \, d\bar{z}$ olur. Demek ki $F^*$ tipleri korur ve $F^* d = d F^*$ (@thm:dfm-pullback-d) olduğundan $F^* \partial = \partial F^*$ ve $F^* \bar{\partial} = \bar{\partial} F^*$ da geçerlidir.

::: check chk:sdf-forms
1. $\mathbb{C}$ üzerinde $dx$'i ve $x \, dx + y \, dy$'yi $(1, 0)$ ve $(0, 1)$ tipindeki parçalarına ayırın.
2. $f = |z|^2$ için $\bar{\partial} f$'yi ve $\partial \bar{\partial} f$'yi hesaplayın.
3. $f$, $\partial f = 0$ olan pürüzsüz bir fonksiyon olsun. $\bar{f}$'nin holomorf olduğunu gösterin.
:::
