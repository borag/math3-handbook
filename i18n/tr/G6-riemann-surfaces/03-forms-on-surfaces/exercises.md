---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/exercises.md
source_hash: "83a973d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sdf-dz-infinity {level=1}
$\mathbb{P}^1$ üzerinde $w = 1/z$ olsun.

1. $dz$'nin $\infty$'daki mertebesini ve her $n \in \mathbb{Z}$ için $z^n \, dz$'nin $0$'daki ve $\infty$'daki mertebelerini bulun.
2. $p$ ve $q$ ortak sıfırı olmayan polinomlar ve $p \neq 0$ olmak üzere $R = p/q$ olsun. $\operatorname{ord}_\infty (R \, dz) = \deg q - \deg p - 2$ olduğunu gösterin.
3. Buradan, @thm:sdf-degree teoremini kullanmadan, $\deg (R \, dz) = -2$ sonucunu çıkarın.
:::

::: exercise exr:sdf-rational-residues {level=1}
$\mathbb{P}^1$ üzerinde $\omega = dz/(z^2 + 1)$ olsun.

1. $\omega$'nın $i$'deki ve $-i$'deki rezidülerini, $\infty$'daki mertebesini ve rezidüsünü bulun.
2. Aynısını $z \, \omega$ için yapın ve @eq:sdf-residue-theorem eşitliğini ikisi için de kontrol edin.
:::

::: exercise exr:sdf-rotation-form {level=1}
$\mathbb{C}$ üzerinde $\omega = x \, dy - y \, dx$ olsun.

1. $\omega$'yı $dz$ ve $d\bar{z}$ cinsinden yazın ve $(1, 0)$ ve $(0, 1)$ tipindeki parçalarını bulun. $\omega$'nın bir tipi var mıdır?
2. $\partial \omega$, $\bar{\partial} \omega$ ve $d \omega$'yı hesaplayın ve $d\omega = 2 \, dx \wedge dy$ olduğunu kontrol edin.
3. $\star \omega$'yı hesaplayın.
:::

::: exercise exr:sdf-cubic {level=1}
$X$, cinsi $1$ olan kompakt $y^2 = x^3 - x$ yüzeyi olsun.

1. $dx/y$'nin $X$ üzerinde, $\infty$'da da, sıfırı ve kutbu olmadığını haritalarda gösterin.
2. $dx$'in ve $dy$'nin $X$ üzerindeki sıfırlarını ve kutuplarını ve ikisinin derecelerini bulun.
:::

::: exercise exr:sdf-dbar-rules {level=2}
$f$ ve $g$, bir $X$ Riemann yüzeyi üzerinde pürüzsüz fonksiyonlar olsun.

1. $\bar{\partial} f = 0$'ın ancak ve ancak her $p$ için $df_p \colon T_p X \to \mathbb{C}$, $\mathbb{C}$-doğrusal ise sağlandığını, haritada hesap yapmadan gösterin.
2. $\bar{\partial} (f g) = f \, \bar{\partial} g + g \, \bar{\partial} f$ olduğunu gösterin.
:::

::: exercise exr:sdf-orders-infinity {level=2}
$X$, $y^2 = x^5 - 1$ yüzeyi olsun. @exr:rsurf-pole-orders gereğince $\operatorname{ord}_\infty x = -2$ ve $\operatorname{ord}_\infty y = -5$'tir.

1. $v$ haritasını kullanmadan, @eq:sdf-order-df ile $\operatorname{ord}_\infty (dx)$'i ve $\operatorname{ord}_\infty (dx/y)$'yi bulun.
2. Bütün $i$ ve $j$ tam sayıları için $\operatorname{ord}_\infty (x^i y^j \, dx)$'i bulun.
3. $x^i y^j \, dx$'in $X$ üzerinde holomorf olduğu bütün $i \geq 0$ ve $j \in \mathbb{Z}$ değerlerini bulun.
:::

::: exercise exr:sdf-residue-algebra {level=2}
Bu, @prop:sdf-residue-chart önermesinin kutuplar için, integral kullanmayan ikinci bir ispatıdır. $z$ ve $w$, $p$ merkezli haritalar olsun ve $\omega = \sum_{n \geq -m} c_n w^n \, dw$, $p$ yakınında meromorf bir diferansiyel olsun.

1. $0$'da meromorf olan bir $F$ fonksiyonunun $F'(z)$ türevinde $z^{-1}$'li terim olmadığını gösterin. Buradan, $n \neq -1$ için $w^n \, dw$'nin $z$ haritasındaki rezidüsünün $0$ olduğu sonucunu çıkarın.
2. $h(0) \neq 0$ olmak üzere $w = z \, h(z)$ yazın ve $dw/w$'nin $z$ haritasındaki rezidüsünün $1$ olduğunu gösterin.
3. Sonucu çıkarın.
:::

::: exercise exr:sdf-zeros-pencil {level=2}
$X$, $y^2 = x^5 - 1$ yüzeyi olsun ve $a \in \mathbb{C}$ için $\omega_a = (x - a) \, dx/y$ olsun.

1. $x \, dx/y$'nin sıfırlarını ve mertebelerini bulun.
2. Her $a$ için $\omega_a$'nın sıfırlarını bulun.
3. Her $p \in X$ noktası için, $dx/y$ ile $x \, dx/y$'nin, katsayılarının ikisi birden $0$ olmayan ve $p$'de sıfır olan, bir çarpan farkıyla, tek bir bileşimi olduğunu gösterin.
:::

::: exercise exr:sdf-pullback {level=2}
$F \colon X \to Y$, sabit olmayan ve $p$'deki katlılığı $e_p$ olan holomorf bir dönüşüm, $\omega \neq 0$ da $Y$ üzerinde meromorf bir diferansiyel olsun.

1. $F^* \omega$'nın $X$ üzerinde meromorf bir diferansiyel olduğunu ve $\operatorname{ord}_p (F^* \omega) = e_p ( \operatorname{ord}_{F(p)} \omega + 1 ) - 1$ olduğunu gösterin.
2. $\operatorname{Res}_p (F^* \omega) = e_p \operatorname{Res}_{F(p)} \omega$ olduğunu gösterin.
3. Madde 1'i $\mathbb{P}^1$ üzerindeki $\omega = dz$ ve $n \geq 1$ olmak üzere $F(z) = z^n$ için $0$'da ve $\infty$'da kontrol edin.
:::

::: exercise exr:sdf-imaginary-period {level=2}
$e_1 > e_2 > e_3$ gerçek sayılar ve $h(x) = (x - e_1)(x - e_2)(x - e_3)$ olsun.

1. $x = - t$ ve @eq:sdf-agm-period ile $\int_{-\infty}^{e_3} dx/\sqrt{- h(x)} = \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$ olduğunu gösterin.
2. $T(x) = e_2 + (e_1 - e_2)(e_3 - e_2)/(x - e_2)$ olsun. $T$'nin $(-\infty, e_3)$'ün $(e_2, e_1)$ üzerine artan bir dönüşümü olduğunu ve $c = (e_1 - e_2)(e_2 - e_3)$ ile $h(T(x)) = c^2 \, h(x)/(x - e_2)^4$ olduğunu gösterin. Buradan, $\int_{e_2}^{e_1} dx/\sqrt{- h(x)}$'in değerinin aynı olduğu sonucunu çıkarın.
3. $[e_2, e_1]$ doğru parçasının, iki yaprakta gidiş ve dönüş olarak dolaşılan yükseltmesinin, $dx/y$'nin periyodu $\pm 2 \pi i/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$ olan kapalı bir ilmek olduğunu gösterin.
:::

::: exercise exr:sdf-hurwitz-from-degree {level=3}
@thm:sdf-degree teoreminin ispatı Riemann-Hurwitz formülünü yalnızca $\mathbb{P}^1$'e giden dönüşümler için kullanır. $F \colon X \to Y$, cinsleri $g$ ve $h$ olan kompakt Riemann yüzeyleri arasında derecesi $n$ olan holomorf bir dönüşüm olsun ve $Y$'nin sabit olmayan bir meromorf fonksiyonu olduğunu varsayın.

1. $\omega \neq 0$, $Y$ üzerinde meromorf bir diferansiyel olsun. @exr:sdf-pullback ile $\deg (F^* \omega) = n \deg \omega + \sum_{p \in X} (e_p - 1)$ olduğunu gösterin.
2. $X$'in de sabit olmayan bir meromorf fonksiyonu olduğunu gösterin ve buradan $2g - 2 = n(2h - 2) + \sum_p (e_p - 1)$ sonucunu çıkarın.
:::

::: exercise exr:sdf-fermat-forms {level=3}
$C$, $d \geq 3$ olmak üzere $\mathbb{P}^2$'deki $x^d + y^d = 1$ Fermat eğrisi olsun ve $a, b \geq 0$ ve $a + b \leq d - 3$ olmak üzere $\omega_{a,b} = x^a y^b \, dx/y^{d - 1}$ olsun.

1. $\omega_{a,b}$'nin mertebesinin $x = 0$ olan $d$ noktanın her birinde $a$, $y = 0$ olan $d$ noktanın her birinde $b$ olduğunu gösterin. Sonsuzdaki $d$ noktanın her birinde mertebesinin $d - 3 - a - b$ olduğunu gösterin. Başka sıfırı olmadığını gösterin.
2. Derecenin $2g - 2$ olduğunu kontrol edin.
3. $\zeta = e^{2 \pi i/d}$ olsun. $(x, y) \mapsto (\zeta x, y)$ ve $(x, y) \mapsto (x, \zeta y)$ otomorfizmalarını kullanarak $\omega_{a,b}$'lerin birbirine ortogonal olduğunu gösterin.
:::

::: exercise exr:sdf-single-pole {level=3}
$X$ kompakt bir Riemann yüzeyi olsun.

1. $p \in X$ olsun ve $\omega$, $X$ üzerinde $\operatorname{ord}_p \omega = 0$ olan holomorf bir diferansiyel olsun. $X$ üzerinde, yalnız bir kutbu olan ve bu kutbu $p$'de ve basit olan hiçbir meromorf fonksiyon bulunmadığını rezidülerle gösterin.
2. $X$, @prop:sdf-hyperelliptic-differentials önermesinin $g \geq 1$ olan $y^2 = h(x)$ yüzeyi olsun. Her $p$ noktası için böyle bir $\omega$ bulun.
3. Cinsi $g \geq 1$ olan genel bir $X$ için böyle bir $\omega$'nın varlığı Bölüm 6'yı gerektirir. Bu $X$'ler için iddiayı onun yerine @cor:brc-simple-pole ile ispatlayın.
:::

::: exercise exr:sdf-upper-bound {level=3}
$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi olsun; demek ki $H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$'dir.

1. $\omega, \eta \in \Omega(X)$ ve pürüzsüz bir $F$ fonksiyonuyla $\omega + \bar{\eta} = dF$ olsun. $\omega \wedge \bar{\omega} = d(F \bar{\omega})$ olduğunu gösterin ve @thm:sdf-positivity teoreminden $\omega = 0$ sonucunu çıkarın. $\eta = 0$ olduğunu da gösterin.
2. Buradan, $\omega + \bar{\eta} \mapsto \operatorname{per}_{\omega + \bar{\eta}}$'nin $\Omega(X) \oplus \overline{\Omega(X)}$'ten $\operatorname{Hom}(H_1(X, \mathbb{Z}), \mathbb{C})$'ye birebir bir doğrusal dönüşüm olduğu ve $\dim \Omega(X) \leq g$ olduğu sonucunu çıkarın.
:::

::: exercise exr:sdf-three-kinds {level=4 source=riemann1857}
Bir Abel integrali, kompakt bir $X$ yüzeyi üzerindeki meromorf bir $\omega$ diferansiyelinin $\int_{p_0}^p \omega$ integralidir. $\omega$ holomorf ise birinci türdendir; $\omega$'nın kutupları varsa ve bütün rezidüleri $0$ ise ikinci türdendir; aksi hâlde üçüncü türdendir.

1. $P$ kutupların kümesi olsun ve $p_0, p \notin P$ olsun. $p$'deki değerin, $\omega$, $p_0$ ve $p$ tarafından, $\omega$'nın $X \setminus P$ üzerindeki periyotları farkıyla belirlendiğini gösterin. Bu periyotların arasında, her $q \in P$ için $2 \pi i \operatorname{Res}_q \omega$'nın bulunduğunu gösterin.
2. $y^2 = x^3 - x$ üzerinde $dx/y$, $x \, dx/y$ ve $dx/((x - 2) y)$'nin türlerini, bütün kutupları ve rezidüleriyle birlikte bulun.
3. $\omega$ ikinci türden olsun. Her kutbun yakınında $\int \omega$'nın tek değerli bir meromorf fonksiyon olduğunu gösterin.
4. Riemann'ın, kendi yüzeyi üzerindeki bir integrali tekillikleriyle ve periyotlarının gerçek kısımlarıyla nasıl belirlediğini okuyun ve bunu @eq:sdf-pole-constraint kutup kısıtıyla karşılaştırın.
:::

::: exercise exr:sdf-fermat-periods {level=4 source=rohrlich1978}
$C$, $d \geq 3$ olmak üzere $x^d + y^d = 1$ Fermat eğrisi ve $\zeta = e^{2 \pi i/d}$ olsun. $r + s \leq d - 1$ olan $r, s \geq 1$ için $\omega_{r,s} = x^{r - 1} y^{s - d} \, dx$ olsun; bu, holomorf bir diferansiyeldir.

1. $\gamma$, $x$'in $0$'dan $1$'e gittiği ve $y \geq 0$ olan gerçek noktaların yolu olsun. $B$, @def:gz-beta tanımındaki [[beta-function|beta fonksiyonu]] olmak üzere $\int_\gamma \omega_{r,s} = \frac{1}{d} B(\frac{r}{d}, \frac{s}{d})$ olduğunu gösterin.
2. $C$ üzerinde $A(x, y) = (\zeta x, y)$ ve $B(x, y) = (x, \zeta y)$ olsun. $\kappa = \gamma - A \gamma - B \gamma + A B \gamma$ zincirinin bir çevrim olduğunu gösterin.
3. $\int_\kappa \omega_{r,s} = \frac{1}{d} (1 - \zeta^r)(1 - \zeta^s) B(\frac{r}{d}, \frac{s}{d})$ olduğunu gösterin ve $A^j B^k \kappa$ boyunca integralleri bulun.
4. Rohrlich, $A^j B^k \kappa$ çevrimlerinin $H_1(C, \mathbb{Z})$'yi ürettiğini gösterir. Buradan $d = 3$ için periyotların kafesini çıkarın.
:::

::: exercise exr:sdf-compute {level=2 compute=true}
$I = \int_1^\infty dx/\sqrt{x^3 - x}$'i, Go paketi `periods` ile ya da kendi yazacağınız bir programla iki yoldan hesaplayın.

1. $I = \pi/M(\sqrt{2}, 1)$'i kullanın. Ortalamanın kaç adımı $10$ doğru ondalık verir?
2. $x = 1 + \tan^2 s$'nin $I$'yı $\int_0^{\pi/2} 2 \, ds/\sqrt{1 + \cos^2 s}$'ye çevirdiğini gösterin ve yamuk kuralını $4$, $8$ ve $16$ eşit adımla kullanın. Neden bu kadar hızlı yakınsar?
3. `Loop`'u, merkezi $-1/2$ ve yarım kenarı $3/4$ olan, $-1$ ile $0$'ın çevresinde dönen kare üzerinde kullanın. $dx/y$'nin bunun yükseltmesi boyunca integralini $2I$ ile karşılaştırın.
:::

::: exercise exr:sdf-lean {level=2 lean=true}
$dz/z$'nin birim çember boyunca periyodu $2 \pi i$'dir. Bunu Lean'de `circleIntegral.integral_sub_inv_of_mem_ball` ile ispatlayın.

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral

open Complex

example : (∮ z in C(0, 1), z⁻¹) = 2 * Real.pi * I := by
  sorry
```
:::
