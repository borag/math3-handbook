---
title: "Alıştırmalar"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/exercises.md
source_hash: "e6968ac9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:refl-norming-x {level=1}
$L^3[0, 1]$ içinde $f(t) = t$ olsun. $\lVert f \rVert_3$ değerini ve @def:refl-norming tanımının $u_f$ normlayan fonksiyonunu bulun. $\lVert u_f \rVert_{3/2} = 1$ ve $\int_0^1 f u_f = \lVert f \rVert_3$ olduğunu kontrol edin. Sonra $u_f$'yi $L^{3/2}$'nin bir vektörü olarak görün ve onun $L^3$ içindeki normlayan fonksiyonunu bulun.
:::

::: exercise exr:refl-c-attain {level=1}
$\psi(x) = \sum_{k \ge 1} 2^{-k} x_k$ olsun.

1. $\psi$'nin normunun $\ell^\infty$ üzerinde ve yakınsak dizilerin $c$ uzayı üzerinde $1$ olduğunu ve ikisinde de normuna ulaşıldığını gösterin.
2. $x_0 = e_1$ olsun. $x_0$'ın $\ker \psi$'ye uzaklığını $c$ içinde ve $c_0$ içinde bulun. Her uzayda $\ker \psi$'nin bu uzaklıktaki bütün noktalarını bulun.
3. $c$ uzayı refleksif değildir. 1\. maddenin Kısım 6.7'deki James teoremiyle neden çelişmediğini açıklayın.
4. $c$ üzerinde $\chi(x) = \psi(x) - \lim_k x_k$ olsun. $\lVert \chi \rVert = 2$ olduğunu ve $\chi$'nin normuna ulaşılmadığını gösterin.
:::

::: exercise exr:refl-finite-dim {level=1}
$X$, sonlu $n$ boyutlu bir normlu uzay olsun. $X^*$ ve $X^{**}$'ın boyutunun $n$ olduğunu ve $J$ kanonik gömmesinin örten olduğunu gösterin. Demek ki $X$ refleksiftir.
:::

::: exercise exr:refl-l1-not-attained {level=1}
$\varphi(f) = \int_0^1 t f(t) \, dt$ olsun.

1. $L^1[0, 1]$ üzerinde $\lVert \varphi \rVert = 1$ olduğunu ve $\lVert f \rVert_1 \le 1$ olan hiçbir $f$ için $\varphi(f) = 1$ olmadığını gösterin.
2. $1 < p < \infty$ iken $L^p[0, 1]$ üzerinde $\lVert \varphi \rVert$ değerini ve birim yuvarda $\varphi(f) = \lVert \varphi \rVert$ olan $f$'yi bulun.
:::

::: exercise exr:refl-functional-norms {level=1}
$w(t) = \cos(\pi t)$ ve $\varphi(f) = \int_0^1 f w$ olsun. $\varphi$'nin normunu $L^1[0, 1]$, $L^2[0, 1]$, $L^\infty[0, 1]$ ve $C[0, 1]$ üzerinde bulun. Bu dört uzayın hangilerinde $\varphi$'nin normuna ulaşılır?
:::

::: exercise exr:refl-half-line {level=1}
Lebesgue ölçüsüyle $(0, \infty)$ üzerinde $\varphi(f) = \int_0^\infty e^{-t} f(t) \, dt$ olsun.

1. $1 < p < \infty$ için $L^p(0, \infty)$ üzerinde $\lVert \varphi \rVert$ değerini ve $\lVert f \rVert_p = 1$ olan, norma ulaşılan $f$'yi bulun.
2. $L^1(0, \infty)$ ve $L^\infty(0, \infty)$ üzerinde $\lVert \varphi \rVert$ değerini bulun. Norma ulaşılır mı?
:::

::: exercise exr:refl-bidual-c {level=2}
$c$, $\lVert \cdot \rVert_\infty$ normlu yakınsak diziler uzayı olsun. @exr:bop-dual-c gereğince her $f \in c^*$, tek bir $a = (a_0, a_1, \ldots) \in \ell^1(\mathbb{N}_0)$ için $f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$'dir ve $\lVert f_a \rVert = \lVert a \rVert_1$ olur.

1. $c^{**}$'ın $\ell^\infty(\mathbb{N}_0)$'a izometrik olduğunu gösterin; burada $b$, $f_a \mapsto \sum_{k \ge 0} a_k b_k$ ile etki eder.
2. $x \in c$ için $J x$'e karşılık gelen $b$ dizisini bulun.
3. $J(c)$'nin, $b_k \to b_0$ olan $b$'lerin kümesi olduğunu gösterin. $J(c)$ dışında bir $b$ ve onun $c^*$ üzerinde verdiği fonksiyoneli bulun.
4. $T x = (\lim x, x_1 - \lim x, x_2 - \lim x, \ldots)$, @prop:bsp-c-c0 önermesinin $c$'den $c_0$ üzerine izomorfizması olsun. 1\. madde ve @prop:refl-c0-bidual gereğince $T^{**}$, $\ell^\infty(\mathbb{N}_0)$'ı $\ell^\infty$ içine gönderir. $T^{**} b$'yi bulun ve $T^{**}$'ın $J(c)$'yi $J(c_0) = c_0$ üzerine gönderdiğini gösterin. Buradan $c$'nin refleksif olmadığını yeniden çıkarın.
5. $b = (0, 1, 1, \ldots)$ olsun. $b$'nin $J(c)$'ye uzaklığının $\frac12$ olduğunu gösterin. $T^{**} b$'nin $\ell^\infty$ içinde $c_0$'a uzaklığını bulun ve onu $\mathbf{1}$'in $c_0$'a uzaklığıyla karşılaştırın. Buradan $\lVert T^{**} \rVert \ge 2$ olduğunu çıkarın.
:::

::: exercise exr:refl-l1-dual {level=2}
@thm:refl-l1-dual teoremini $[0, 1]$ üzerindeki Lebesgue ölçüsü için ispatlayın. $\varphi \in L^1[0, 1]^*$ olsun.

1. $\nu(A) = \varphi(\mathbf{1}_A)$'nın, $\nu \ll m$ olan işaretli bir ölçü olduğunu gösterin ve $\varphi(\mathbf{1}_A) = \int_A g$ olan integrallenebilir bir $g$ bulun.
2. Hemen her yerde $|g| \le \lVert \varphi \rVert$ olduğunu gösterin.
3. $\varphi = \varphi_g$ ve $\lVert g \rVert_\infty = \lVert \varphi \rVert$ olduğunu gösterin.
4. $\mu$, $[0, 1]$'in Borel kümeleri üzerindeki, $\sigma$-sonlu olmayan sayma ölçüsü olsun ve $N \subseteq [0, 1]$, Borel kümesi olmayan bir küme olsun. $\varphi(f) = \sum_{t \in N} f(t)$'nin $L^1(\mu)$ üzerinde sınırlı bir fonksiyonel olduğunu ve hiçbir $g \in L^\infty(\mu)$ için $\varphi_g$ olmadığını gösterin.
:::

::: exercise exr:refl-subspace {level=2}
@thm:refl-subspace teoremini ispatlayın. $\Phi \in M^{**}$ olsun.

1. $\tilde\Phi(f) = \Phi(f|_M)$'nin bir $\tilde\Phi \in X^{**}$ tanımladığını, dolayısıyla bir $x \in X$ için $\tilde\Phi = J x$ olduğunu gösterin.
2. $x \in M$ olduğunu gösterin. $x \notin M$ ise @prop:hahn-distance önermesini kullanın.
3. $J_M$, $M$'nin kanonik gömmesi olmak üzere, $\Phi = J_M x$ olduğunu gösterin. Her $h \in M^*$, @thm:hahn-norming gereğince $X$'e genişler.
:::

::: exercise exr:refl-ell1-explicit {level=2}
@thm:bop-dual-ell1 gereğince $(\ell^1)^{**}$, $(\ell^\infty)^*$'dır ve $J x$, $\varphi_x(b) = \sum_k x_k b_k$'dir. @exr:hahn-ellinfty-annihilator gereğince her $\Phi \in (\ell^\infty)^*$; $x_k = \Phi(e_k)$, $x \in \ell^1$ ve $c_0$ üzerinde $\Psi = 0$ olmak üzere, tek bir biçimde $\Phi = \varphi_x + \Psi$ yazılır.

1. $\lVert \Phi \rVert = \lVert x \rVert_1 + \lVert \Psi \rVert$ olduğunu gösterin.
2. $\Phi$'nin $J(\ell^1)$'e uzaklığının $\lVert \Psi \rVert$ olduğunu ve $J x$'in tek en yakın nokta olduğunu gösterin.
3. $\Phi$ bir Banach limiti olsun. $x$'i, $\lVert \Phi - J x \rVert$ değerini ve $\Phi$'nin $J(\ell^1)$'e uzaklığını bulun. Buradan $\ell^1$'in refleksif olmadığını çıkarın.
4. $\mathbb{N}$ üzerindeki sayma ölçüsü için @thm:refl-ba, $\Phi$'yi $\lambda(A) = \Phi(\mathbf{1}_A)$ küme fonksiyonu yoluyla yazar. $\lambda$'nın, ancak ve ancak $\Psi = 0$ ise sayılabilir toplamsal olduğunu gösterin.
:::

::: exercise exr:refl-compute {level=2 compute=true}
@alg:refl-modulus algoritmasının paketini kullanın.

1. Düzlemde $\ell^p$ için, $p = 3$ ve $p = 4$ ile, $\varepsilon = \frac12$, $1$ ve $\frac32$'de $\delta_X(\varepsilon)$ değerini hesaplayın. @prop:bsp-clarkson önermesinin ispatındaki $1 - (1 - (\varepsilon/2)^p)^{1/p}$ sayısıyla karşılaştırın.
2. Aynısını $p = \frac32$ için yapın ve Clarkson'ın ikinci eşitsizliğinden gelen sınırla karşılaştırın; bu, $p$ yerine $q = 3$ konmuş aynı formüldür.
3. $p = 1.1$, $1.01$ ve $1.001$ için $\delta_X(1)$ değerini hesaplayın ve eğilimi @chk:refl-milman-pettis sorusunun $\ell^1$ uzayıyla açıklayın.
:::

::: exercise exr:refl-lean {level=2 lean=true}
Mathlib ile Lean'de `E` gerçek bir normlu uzay olsun. İkinci duale kanonik gömme `NormedSpace.inclusionInDoubleDual ℝ E`'dir. Bunun, @prop:hahn-bidual-isometry önermesindeki gibi, her `x : E`'nin normunu koruduğunu ve birebir olduğunu ispatlayın.
:::

::: lean exr:refl-lean
:::

::: exercise exr:refl-hexagon {level=2}
Düzlemde $\lVert \cdot \rVert_H$, birim yuvarı, köşeleri $(\pm 1, 0)$ ve $(\pm \frac12, \pm \frac{\sqrt3}{2})$ olan düzgün altıgen olan norm olsun.

1. Altıgenin her kenarının $\lVert \cdot \rVert_H$ normunda uzunluğunun $1$ olduğunu gösterin.
2. $0 < \varepsilon \le 1$ için $\delta_X(\varepsilon) = 0$ ve $1 < \varepsilon \le 2$ için $\delta_X(\varepsilon) > 0$ olduğunu gösterin.
3. $x = (1, 0)$ ve $y = (-\frac12, -\frac{\sqrt3}{2})$ olsun. $\lVert x - y \rVert_H = 2$ olduğunu gösterin ve $\lVert \frac12 (x + y) \rVert_H$ değerini bulun. $1 < p < \infty$ iken $\ell^p$ için $\delta_X(2) = 1$ olduğu hâlde burada neden değildir?
4. Uzay refleksif midir? Düzgün dışbükey midir?
:::

::: exercise exr:refl-product {level=2}
$X$ ve $Y$ normlu uzaylar olsun ve $X \times Y$'ye $\lVert x \rVert + \lVert y \rVert$ normunu verin.

1. $(f, g) \mapsto \big( (x, y) \mapsto f(x) + g(y) \big)$ dönüşümünün, $\max(\lVert f \rVert, \lVert g \rVert)$ normlu $X^* \times Y^*$'dan $(X \times Y)^*$ üzerine bir izometrik izomorfizma olduğunu gösterin.
2. $X$ ve $Y$ refleksif olsun. $X \times Y$'nin refleksif olduğunu gösterin.
3. $L^2[0, 1] \times \ell^3$'ün refleksif olduğunu, $\ell^2 \times c_0$'ın ise olmadığını gösterin.
:::

::: exercise exr:refl-kernel-l1 {level=2}
$L^1[0, 1]$ içinde, @exr:refl-l1-not-attained alıştırmasındaki gibi, $\varphi(f) = \int_0^1 t f(t) \, dt$ ve $x_0 = 1$ olsun. $x_0$'ın $\ker \varphi$'ye uzaklığını bulun. Bu uzaklığa hiçbir $f \in \ker \varphi$'de ulaşılmadığını gösterin ve $\lVert x_0 - f_n \rVert_1$ bu uzaklığa yakınsayacak biçimde $f_n \in \ker \varphi$ bulun.
:::

::: exercise exr:refl-lp-dual-convex {level=3}
Bu alıştırma @thm:refl-lp-dual teoremini $1 < p < \infty$ ve her ölçü için, düzgün dışbükeylikle ve Radon-Nikodym teoremi olmadan ispatlar. $\lVert \varphi \rVert = 1$ olmak üzere $\varphi \in (L^p)^*$ olsun.

1. $\varphi(f_n) \to 1$ olmak üzere $\lVert f_n \rVert_p \le 1$ olsun. $(f_n)$'nin bir Cauchy dizisi olduğunu @prop:bsp-clarkson ile gösterin. $f$ limiti için $\lVert f \rVert_p = 1$ ve $\varphi(f) = 1$ olur.
2. $h \in L^p$ olsun. $t \mapsto \lVert f + t h \rVert_p^p$'nin $t = 0$'da türevlenebilir olduğunu ve türevinin $p \int |f|^{p - 1} \operatorname{sgn} f \, h \, d\mu$ olduğunu gösterin. Baskın yakınsaklığı kullanın.
3. $1 + t \varphi(h) = \varphi(f + t h) \le \lVert f + t h \rVert_p$ olduğunu kullanarak $\varphi = \varphi_{u_f}$ olduğunu gösterin.
:::

::: exercise exr:refl-helly {level=3}
@lem:refl-helly lemmasını ispatlayın.

1. 1\. koşulun 2. koşulu gerektirdiğini gösterin.
2. 2\. koşulu ve $f_1, \dots, f_n$'nin doğrusal bağımsız olduğunu varsayın. $T x = (f_1(x), \dots, f_n(x))$ olsun ve $U$, $M + \eta$ yarıçaplı açık yuvarın $T$ altındaki görüntüsü olsun. $U$'nun $\mathbb{R}^n$ içinde dışbükey ve açık olduğunu gösterin. $c = (c_1, \dots, c_n) \notin U$ ise $c$'yi $U$'dan $\mathbb{R}^n$ üzerindeki bir doğrusal fonksiyonelle ayırın ve bir çelişki elde edin.
3. Doğrusal bağımsızlık varsayımını kaldırın.
:::

::: exercise exr:refl-milman-pettis-seq {level=3}
Bu alıştırma @thm:refl-milman-pettis teoremini, her $\varepsilon$ için bir vektör yerine tek bir vektör dizisiyle, yeniden ispatlar. $X$ düzgün dışbükey bir Banach uzayı ve $\lVert \Phi \rVert = 1$ olmak üzere $\Phi \in X^{**}$ olsun; $\lVert f_n \rVert = 1$ ve $\Phi(f_n) \to 1$ olan $f_n \in X^*$ seçin.

1. @lem:refl-helly gereğince $\lVert x_n \rVert \le 1 + \frac1n$ ve $k \le n$ için $f_k(x_n) = \Phi(f_k)$ olan $x_n$ seçin. $(x_n)$'nin bir Cauchy dizisi olduğunu gösterin. $m \ge n$ için $f_n \big( \frac12 (x_n + x_m) \big)$'ye bakın.
2. $x$ limit ve $f \in X^*$ olsun. $\lVert y_n \rVert \le 1 + \frac1n$, $f(y_n) = \Phi(f)$ ve $k \le n$ için $f_k(y_n) = \Phi(f_k)$ olan $y_n$ seçin. $\lVert x_n - y_n \rVert \to 0$ olduğunu gösterin ve buradan $\Phi = J x$ olduğunu çıkarın.
:::

::: exercise exr:refl-strict-not-enough {level=3}
$c_0$ üzerinde şunu tanımlayın:
$$ |||x||| = \lVert x \rVert_\infty + \Big( \sum_{k \ge 1} 2^{-k} x_k^2 \Big)^{1/2} . $$

1. $|||\cdot|||$'nin, $\lVert x \rVert_\infty \le |||x||| \le 2 \lVert x \rVert_\infty$ olan bir norm olduğunu gösterin.
2. $(c_0, |||\cdot|||)$'nin kesin dışbükey olduğunu gösterin. İkinci terim için üçgen eşitsizliğindeki eşitlik durumunu kullanın.
3. $(c_0, |||\cdot|||)$'nin düzgün dışbükey olmadığını gösterin.
:::

::: exercise exr:refl-linfty-dual-hb {level=3}
Bu alıştırma, Hahn-Banach teoremiyle ve Banach limiti olmadan, $L^1[0, 1]$'in $L^\infty[0, 1]^*$ içindeki görüntüsünün bir has alt uzay olduğunu gösterir. Sonra Kısım 6.3'teki $\Lambda$ fonksiyonelinin bu görüntüden ne kadar uzak olduğunu ölçer. $C[0, 1]$'i $L^\infty[0, 1]$'in kapalı bir alt uzayı olarak görün.

1. $L^\infty$ içinde $\mathbf{1}_{[0, 1/2]}$'nin $C[0, 1]$'e uzaklığının $\frac12$ olduğunu gösterin.
2. Buradan, $C[0, 1]$ üzerinde sıfır olan ve $\Theta(\mathbf{1}_{[0, 1/2]}) = \frac12$ eşitliğini sağlayan bir $\Theta \in L^\infty[0, 1]^*$ çıkarın.
3. Her $h \in L^1[0, 1]$ için $\Theta \ne \varphi_h$ olduğunu gösterin.
4. Her $h \in L^1[0, 1]$ için $\lVert \Lambda - \varphi_h \rVert = 1 + \lVert h \rVert_1$ olduğunu gösterin. $\Lambda$'nın $L^1[0, 1]$'in görüntüsüne uzaklığını bulun.
:::

::: exercise exr:refl-small-p {level=3}
$0 < p < 1$ olsun ve $L^p[0, 1]$, $d(f) = \int_0^1 |f|^p < \infty$ olan ölçülebilir $f$'lerin sınıflarının uzayı olsun. Bu bir vektör uzayıdır ve $d(f - g)$ onun üzerinde bir metriktir. $\varphi \colon L^p[0, 1] \to \mathbb{R}$ doğrusal ve bu metriğe göre sürekli olsun.

1. $d(f) < r$ olması $|\varphi(f)| < 1$ olmasını gerektirecek biçimde bir $r > 0$ bulunduğunu gösterin.
2. $\varphi(f) = 1$ olsun. $[0, 1]$'i $\int_0^s |f|^p = \frac12 d(f)$ olan bir $s$ noktasında bölün ve bir $f_1 \in \{ 2 f \mathbf{1}_{[0, s]}, 2 f \mathbf{1}_{(s, 1]} \}$ için $\varphi(f_1) \ge 1$ ve $d(f_1) = 2^{p - 1} d(f)$ olduğunu gösterin.
3. Buradan $\varphi = 0$ olduğunu çıkarın. Demek ki $L^p[0, 1]$'in duali $\{ 0 \}$'dır ve $L^p[0, 1]$ üzerindeki hiçbir norm bu metriği vermez.
:::

::: exercise exr:refl-riesz1910 {level=4 source=riesz1910}
Riesz, $L^p[a, b]$'nin dualini 1910'da, bir fonksiyonun integrali ve farklarıyla, ölçüler olmadan buldu [@riesz1910]. Bu alıştırma onun yolunu $[0, 1]$ üzerinde izler. $1 < p < \infty$ olsun, $q$, $p$'nin eşlenik üssü olsun, $\varphi \in L^p[0, 1]^*$ ve $F(x) = \varphi(\mathbf{1}_{[0, x]})$ olsun.

1. $0 = x_0 < x_1 < \dots < x_m = 1$, $\Delta F_i = F(x_i) - F(x_{i - 1})$ ve $\Delta x_i = x_i - x_{i - 1}$ olsun. Şunu gösterin:
$$ \sum_{i=1}^m \frac{|\Delta F_i|^q}{(\Delta x_i)^{q - 1}} \le \lVert \varphi \rVert^q . $$
$\varphi$'yi bir basamak fonksiyonunda test edin.
2. Toplamlar için Hölder eşitsizliğiyle $F$'nin mutlak sürekli olduğunu gösterin.
3. @thm:ldiff-ftc teoremindeki gibi $g = F'$ olsun. $\lVert g \rVert_q \le \lVert \varphi \rVert$ olduğunu gösterin. Dyadik bölüntüleri, Fatou lemmasını ve $g$'nin Lebesgue noktalarını kullanın.
4. $\varphi = \varphi_g$ olduğunu gösterin.
:::

::: exercise exr:refl-james1951 {level=4 source=james1951}
$Z$, orada verilen normla birlikte, Kısım 6.4'teki James uzayı olsun.

1. $\lVert \cdot \rVert$'nin bir norm olduğunu ve $\lVert x \rVert_\infty \le \lVert x \rVert \le 2 \lVert x \rVert_2$ olduğunu gösterin. Demek ki $\ell^2 \subseteq Z \subseteq c_0$ olur.
2. $s_n = e_1 + \dots + e_n$ olsun. $\lVert s_n \rVert = 1$ olduğunu ve $m > n$ için $\lVert s_m - s_n \rVert = \sqrt2$ olduğunu gösterin.
3. James, her $f \in Z^*$ için $\lim_n f(s_n)$ limitinin var olduğunu ispatladı. Bunu varsayın ve $\Phi(f) = \lim_n f(s_n)$ olsun. $\Phi \in Z^{**}$ ve $\Phi \notin J(Z)$ olduğunu gösterin.
4. $(s_n)$'nin hiçbir alt dizisinin normda yakınsamadığını gösterin.
:::
