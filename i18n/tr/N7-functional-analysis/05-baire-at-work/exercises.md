---
title: "Alıştırmalar"
source: content/N7-functional-analysis/05-baire-at-work/exercises.md
source_hash: "55b4bd73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:omap-difference-norm {level=1}
$T_k p = k \big( p(1/k) - p(0) \big)$, @prop:omap-polynomials önermesindeki gibi olsun. $g(0) = -1$ ve $[1/k, 1]$ üzerinde $g = 1$ olan parçalı doğrusal bir $g$ fonksiyonuyla, $C[0, 1]$ üzerinde $\lVert T_k \rVert = 2k$ olduğunu gösterin. Sonra @thm:sw-weierstrass ile polinomlar üzerinde de $\lVert T_k \rVert = 2k$ olduğunu gösterin.
:::

::: exercise exr:omap-projection-norms {level=1}
$P$, $\mathbb{R}^2$'nin $y = x$ doğrusu boyunca birinci eksen üzerine izdüşümü olsun. $P(x, y)$ için bir formül bulun ve Öklid normu için $\lVert P \rVert = \sqrt2$ olduğunu gösterin. Sonra $\lVert \cdot \rVert_\infty$ ve $\lVert \cdot \rVert_1$ normları için $\lVert P \rVert$ değerini bulun. Her doğru üzerine normu $1$ olan bir izdüşüm bulan @exr:hahn-projection-norm alıştırmasıyla karşılaştırın.
:::

::: exercise exr:omap-c1-norms {level=1}
$C^1[0, 1]$ üzerinde $\lVert f \rVert_a = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ ve $\lVert f \rVert_b = |f(0)| + \lVert f' \rVert_\infty$ olsun. $\lVert f \rVert_b \le \lVert f \rVert_a \le 2 \lVert f \rVert_b$ olduğunu gösterin. İki norm da tamdır. Kısım 5.4'ün hangi sonucu, denkliği yalnızca birinci eşitsizlikten verir?
:::

::: exercise exr:omap-trapezoid {level=2}
1. $n$ aralıklı bileşik yamuk kuralının düğümleri $j/n$, ağırlıkları $\frac{1}{2n}, \frac{1}{n}, \dots, \frac{1}{n}, \frac{1}{2n}$'dir. @prop:omap-quadrature ile, her $f \in C[0, 1]$ için yakınsadığını gösterin.
2. $[0, 1]$'i $n$ eşit aralığa bölün ve her birine $9$ düğümlü kapalı Newton-Cotes kuralını uygulayın. Bazı ağırlıklar negatif olduğu hâlde, bu bileşik kuralların her $f \in C[0, 1]$ için yakınsadığını gösterin.
:::

::: exercise exr:omap-derivative-closed {level=2}
@prop:omap-derivative-closed önermesinin 1. maddesini ispatlayın. $f_n \in C^1[0, 1]$ olsun ve düzgün olarak $f_n \to f$ ve $f_n' \to g$ olsun. $f_n(x) = f_n(0) + \int_0^x f_n'$ formülüyle $f \in C^1[0, 1]$ ve $f' = g$ olduğunu gösterin.
:::

::: exercise exr:omap-weakly-bounded {level=2}
@prop:omap-weakly-bounded önermesini ispatlayın. $J \colon X \to X^{**}$ kanonik gömme olsun (@def:hahn-bidual) ve @thm:baire-uniform-boundedness teoremini $x \in A$ olan $J x$ fonksiyonellerine uygulayın. İspatta hangi uzay tam olmalıdır? $X$'in tam olmasının gerekmediğini gösterin.
:::

::: exercise exr:omap-inverse-closed {level=2}
1. $T \in B(X, Y)$ birebir olsun. Tanım kümesi $T$'nin görüntü kümesi olan $T^{-1}$'in, $Y$'den $X$'e kapalı bir operatör olduğunu gösterin.
2. Tanım kümesi @prop:bop-volterra-range önermesindeki $R$ olan $D F = F'$'nün $L^2[0, 1]$ üzerinde kapalı bir operatör olduğunu ve sınırlı olmadığını çıkarın.
:::

::: exercise exr:omap-c0-multipliers {level=2}
1. $a$, her $x \in c_0$ için $\sum_n a_n x_n$ yakınsak olan gerçek bir dizi olsun. $a \in \ell^1$ olduğunu gösterin. $f_N(x) = \sum_{n \le N} a_n x_n$ fonksiyonellerini ve @thm:omap-banach-steinhaus teoremini kullanın.
2. $\sum_n a_n x_n$ her $x \in \ell^1$ için yakınsak olsun. $a \in \ell^\infty$ olduğunu gösterin.
:::

::: exercise exr:omap-hamel-graph {level=2}
$X$ sonsuz boyutlu bir Banach uzayı ve $f$, @exr:bop-unbounded-functional alıştırmasının sınırsız fonksiyoneli olsun. $f$'nin grafiğinin $X \times \mathbb{R}$ içinde kapalı olmadığını gösterin. $X \times \mathbb{R}$ üzerinde doğrusal bir fonksiyonelin çekirdeği olduğundan, yoğun olduğunu gösterin.
:::

::: exercise exr:omap-bilinear-c00 {level=2}
Sup normlu $c_{00}$ üzerinde $b(x, y) = \sum_k k x_k y_k$ olsun. $b$'nin her değişkende sınırlı olduğunu ve $(0, 0)$'da sürekli olmadığını gösterin. @prop:omap-bilinear önermesinin hangi varsayımı bozulur?
:::

::: exercise exr:omap-partial-sums {level=2}
$E_n x = (x_1, \dots, x_n, 0, 0, \ldots)$ olsun.

1. $\ell^2$ üzerinde kuvvetli olarak $E_n \to I$ olduğunu ve her $n$ için $\lVert E_n - I \rVert = 1$ olduğunu gösterin.
2. $c_0$ içindeki her $x$ için $E_n x \to x$ olur mu? $\ell^\infty$ içindeki her $x$ için olur mu?
:::

::: exercise exr:omap-l1-incomplete {level=2}
@prop:omap-equivalent-norms ile, $\lVert f \rVert_1 = \int_0^1 |f|$ normlu $C[0, 1]$'in tam olmadığını gösterin. Sonra $\lVert \cdot \rVert_1$ için, $C[0, 1]$ içinde limiti olmayan açık bir Cauchy dizisi bulun.
:::

::: exercise exr:omap-lebesgue-compute {level=2 compute=true}
@alg:omap-lebesgue algoritmasını kullanın.

1. $L_1 = \frac13 + \frac{2 \sqrt3}{\pi}$ olduğunu önce elle, sonra programla kontrol edin.
2. $n = 10, 100, 1000$ için $L_n$'yi ve $L_n - \frac{4}{\pi^2} \log n$ farklarını hesaplayın. Bunların limitini tahmin edin.
3. $L_{1000}$'in altı doğru basamağı için her parçada kaç $m$ adım gerekir?
:::

::: exercise exr:omap-lean {level=2 lean=true}
Lean'de Mathlib ile `E` ve `F` gerçek Banach uzayları ve `T : E →L[ℝ] F` örten olsun. @thm:omap-open-mapping teoremindeki gibi `IsOpenMap T`'yi ispatlayın. Sonra `T` birebir de olsun ve @thm:omap-bounded-inverse teoremindeki gibi, `T (S y) = y` eşitliğini her `y` için sağlayan bir `S : F →L[ℝ] E` kurun.
:::

::: lean exr:omap-lean
:::

::: exercise exr:omap-open-from-inverse {level=3}
@thm:omap-bounded-inverse teoreminin 1. maddesini varsayın ve @thm:omap-open-mapping teoremini çıkarın. $T \in B(X, Y)$ örten ve $M$ onun çekirdeği olsun.

1. $\tilde T [x] = T x$'in $X/M$'den $Y$ üzerine sınırlı ve birebir örten bir dönüşüm olduğunu ve $X/M$'nin bir Banach uzayı olduğunu gösterin (@thm:bsp-quotient-banach).
2. $\pi$ bölüm dönüşümünün, $X$'in açık birim yuvarını $X/M$'nin açık birim yuvarı üzerine gönderdiğini gösterin. $\pi$'nin açık bir dönüşüm olduğunu çıkarın.
3. $T = \tilde T \pi$'nin açık bir dönüşüm olduğunu gösterin.
:::

::: exercise exr:omap-hellinger-ubp {level=3}
@thm:omap-hellinger-toeplitz teoremini, kapalı grafik teoremi yerine @thm:baire-uniform-boundedness ile ispatlayın. $\lVert x \rVert \le 1$ için $f_x(y) = \langle T x, y \rangle$ olsun. $|f_x(y)| \le \lVert T y \rVert$ olduğunu gösterin ve $\lVert f_x \rVert$ değerini bulun.
:::

::: exercise exr:omap-fourier-injective {level=3}
$f \in L^1[-\pi, \pi]$'nin bütün Fourier katsayıları $0$ ve $G(x) = \int_{-\pi}^x f$ olsun.

1. $G$'nin mutlak sürekli olduğunu ve $G(-\pi) = G(\pi) = 0$ olduğunu gösterin. Kısmi integrasyonla, $k \ge 1$ için $G$'nin $a_k$ ve $b_k$ katsayılarının $0$ olduğunu gösterin.
2. $G$'nin $a_0$ katsayısı için $c = a_0 / 2$ olsun. $G - c$'nin her $e^{i n x}$'e ortogonal olduğunu gösterin ve @thm:hilb-trig-complete teoreminden $G = c$ olduğunu çıkarın. $c = 0$ olduğunu gösterin.
3. Hemen her yerde $f = 0$ olduğunu çıkarın.
:::

::: exercise exr:omap-quotient-isometric {level=3}
@prop:omap-quotient-ell1 önermesinin ispatında, her $a \in \ell^1$ için $\lVert \tilde T [a] \rVert = \lVert [a] \rVert$ olduğunu gösterin.

1. Her $t > 0$ için $T(t B_{\ell^1})$'in kapanışının $t B_X$'i içerdiğini gösterin.
2. $\lVert y \rVert < 1$ ve $\eta > 0$ olsun. @thm:omap-open-mapping teoreminin ispatının 2. adımını $1, \eta, \eta/2, \ldots$ yarıçaplarıyla izleyerek $T b = y$ ve $\lVert b \rVert_1 < 1 + 2 \eta$ olan bir $b$ bulun.
3. $\lVert [a] \rVert \le \lVert T a \rVert$ olduğunu çıkarın ve ispatı bitirin.
:::

::: exercise exr:omap-condensation-1927 {level=4 source=banachsteinhaus1927}
Banach ve Steinhaus buna tekilliklerin yoğunlaşması adını verdi.

1. $X$ bir Banach uzayı olsun. Her $m \ge 1$ için $Y_m$ bir normlu uzay ve $T_{m, n} \in B(X, Y_m)$, $\sup_n \lVert T_{m, n} \rVert = \infty$ olsun. Her $m$ için $\sup_n \lVert T_{m, n} x \rVert = \infty$ olan $x$'lerin $X$'in rezidüel bir kümesini oluşturduğunu gösterin.
2. Fourier serisinin kısmi toplamları, $\pi$'nin $[-\pi, \pi]$ içindeki her rasyonel katında sınırsız olan bir $f \in C_{2\pi}$ olduğunu gösterin.
:::

::: exercise exr:omap-polya-1933 {level=4 source=polya1933}
Pólya 1933'te @prop:omap-quadrature önermesini şu iki olguyla birlikte ispatladı.

1. $[0, 1]$ üzerinde $n$ düğümlü Gauss kuralının düğümleri, derecesi daha düşük olan bütün polinomlara ortogonal olan $n$ dereceli bir polinomun $x_1, \dots, x_n$ sıfırlarıdır. Ağırlıkları, $\ell_j$ Lagrange polinomlarıyla $w_j = \int_0^1 \ell_j$'dir. Derecesi $2n$'den küçük polinomlar için kesindir. $w_j = \int_0^1 \ell_j^2 > 0$ olduğunu gösterin ve Gauss kurallarının her $f \in C[0, 1]$ için yakınsadığını çıkarın.
2. $Q_n$ kurallarının ağırlıkları pozitif olsun ve kurallar her $f \in C[0, 1]$ için yakınsasın. Riemann integrallenebilir her $f$ için $Q_n f \to \int_0^1 f$ olduğunu gösterin. $\varepsilon > 0$ için, $\int_0^1 (h - g) < \varepsilon$ olan sürekli $g \le f \le h$ bulun.
:::
