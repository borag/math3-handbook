---
title: Çözümler
source: content/N10-dynamical-systems/12-area-preserving/solutions.md
source_hash: "7000dbc3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:apm-liouville
1. $T_K = S_2 \circ S_1$; burada tekme $S_1(\theta, r) = (\theta, r + K\sin\theta)$ ve serbest hareket $S_2(\theta, r) = (\theta + r, r)$ dönüşümleridir. Tersleri $(\theta, r - K\sin\theta)$ ve $(\theta - r, r)$ dönüşümleridir.
2. Evet, determinantı $1$'dir. Hayır: birim çember $x^2/4 + 4y^2 = 1$ elipsine gider.
3. O zaman $\beta = 4\pi$ olur ve $P$ birim dönüşümdür.
:::

::: answer chk:apm-symplectic
1. Evet, $\det = 9 - 8 = 1$. İz $6 > 2$ olduğu için matris hiperboliktir ve özdeğerleri $3 \pm 2\sqrt2$'dir.
2. Cayley-Hamilton teoremi gereğince $M^2 - tM + I = 0$ olur, dolayısıyla $M^2 = -I$ ve $M^4 = I$ bulunur.
3. $J^{\mathsf T} = -J = J^{-1}$ olduğundan $J^{\mathsf T} J J = J$ olur. $m = 1$ için özdeğerler $\pm i$'dir.
:::

::: answer chk:apm-recurrence
1. $f^n(U)$, yarıçapı $2^{-n} < \frac34$ olan diskin içinde kalır, bu yüzden $U$'nun hiçbir noktası $U$'ya geri dönmez. Dönüşüm alanları $\frac14$ ile çarpar.
2. $v(D) > 0$ olan hiçbir kompakt $D$ için $f(D) \subseteq D$ değildir, çünkü $f$, $D$ üzerindeki en büyük $x$ değerini $1$ artırır.
3. $0$ noktası kendine yakın her noktayı çekiyorsa, doğrusallık gereğince her $\mathbf{x}$ için $A^n \mathbf{x} \to 0$ olur, yani $A^n \to 0$ bulunur. Ama $\det A^n = 1$'dir.
:::

::: answer chk:apm-twist
1. Hayır, $\partial\theta'/\partial r = -1$. Tersi $(\theta + r, r)$ dönüşümü $T_0$'dır ve bu bir burulma dönüşümüdür.
2. $h = \frac12 (\theta' - \theta)^2$ ve $\partial_1 \partial_2 h = -1$. @eq:apm-euler-lagrange denklemi $\theta_{k+1} - 2\theta_k + \theta_{k-1} = 0$ olur, dolayısıyla $\theta_k = \theta_0 + kr$.
3. Tip $0/1$: $r = 0$ ve $\sin\theta = 0$; noktalar $(0, 0)$ ve $(\pi, 0)$'dır. Tip $1/1$: $(0, 2\pi)$ ve $(\pi, 2\pi)$.
:::

::: answer chk:apm-kam
1. $r = 2\pi/3 + 2\pi k$ çemberleri. Bunların üzerindeki her noktanın periyodu $3$'tür.
2. $\omega = p_0/q_0$ için $p = p_0$, $q = q_0$ seçimi @eq:apm-diophantine eşitsizliğinin sol tarafında $0$ verir.
3. $M = DT_K(0, 0)$ matrisinin izi $2 + K$'dir, dolayısıyla $R = -K/4$.
:::

::: answer chk:apm-billiards
1. $p/q$ en sade biçimde olmak üzere $\alpha/\pi = p/q$ olan yörüngelerin periyodu $q$'dur. $\alpha/\pi$ irrasyonel ise sekme noktaları @thm:orb-irrational-rotation gereğince çemberde yoğundur, ama kirişler yarıçapı $\cos\alpha$ olan çemberin dışında kalır, bu yüzden hiçbir yörünge masada yoğun değildir.
2. $c^2 = a^2 - b^2$ olmak üzere odak $(c, 0)$ noktasından geçen kirişte $d = c v_2$ olur, dolayısıyla $\lambda = b^2 v_1^2 + a^2 v_2^2 - c^2 v_2^2 = b^2$.
3. $ds \, dp$ alanını korur, bu yüzden @prop:apm-no-attractor önermesinin ispatı silindirde de geçerlidir.
:::

::: answer chk:apm-chaos
1. Dönüşüm @thm:apm-poincare-section gereğince alanı korur, bu yüzden çarpanların çarpımı $6$ değil, $1$'dir.
2. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$ matrisinin determinantı $-b = 1$'dir.
3. Hiçbiri: her yörünge $J$'nin bir seviye eğrisi üzerindedir.
:::

## Alıştırmalar

::: solution exr:apm-symplectic-test
Determinantlar $1$, $1$, $1$ ve $3$'tür, dolayısıyla ilk üçü simplektiktir. Birincinin izi $4$'tür ve hiperboliktir; özdeğerleri $2 \pm \sqrt3$'tür. İkincinin izi $2$'dir ve paraboliktir. Üçüncünün izi $1$'dir ve eliptiktir; $\beta = \pi/3$'tür.
:::

::: solution exr:apm-pi-type
$DT_K(\pi, 0) = \begin{pmatrix} 1 - K & 1 \\ -K & 1 \end{pmatrix}$ matrisinin izi $2 - K$'dir. Nokta $0 < K < 4$ için eliptiktir ve $\cos\beta = 1 - K/2$ olur; $K = 4$ için paraboliktir ve çift özdeğeri $-1$'dir. $K > 4$ için iki negatif özdeğerle hiperboliktir. $K$, $4$'ü geçerken $e^{\pm i\beta}$ özdeğerleri $-1$'de buluşur ve negatif eksen boyunca ayrılır.
:::

::: solution exr:apm-circle-two
$B(s, \alpha) = (s + 2\alpha, \alpha)$ dönüşümünün periyodu, $4\alpha \in 2\pi\mathbb{Z}$ olduğunda $2$'dir; yani $\alpha = \pi/2$: her çap periyodu $2$ olan bir yörüngedir. $DB = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ olduğundan $DB^2 = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix}$ olur; izi $2$'dir, yani paraboliktir.
:::

::: solution exr:apm-inverse
$\theta' = \theta + r'$ ve $r' = r + K\sin\theta$ eşitliklerinden $\theta = \theta' - r'$ ve $r = r' - K\sin(\theta' - r')$ bulunur. Böylece $T_K^{-1}(\theta, r) = (\theta - r, \ r - K\sin(\theta - r))$ olur. $c = \cos(\theta - r)$ için Jacobi matrisi $\begin{pmatrix} 1 & -1 \\ -Kc & 1 + Kc \end{pmatrix}$ olur; determinantı $1 + Kc - Kc = 1$'dir ve $\partial\theta'/\partial r = -1$'dir.
:::

::: solution exr:apm-origin
$DT_K(0, 0) = \begin{pmatrix} 1 + K & 1 \\ K & 1 \end{pmatrix}$ matrisinin izi $2 + K$'dir. Özdeğerler $\lambda^2 - (2 + K)\lambda + 1$ denkleminin kökleridir, yani $\lambda = \big(2 + K \pm \sqrt{K^2 + 4K}\big)/2$. $K > 0$ için iz $2$'yi aşar ve nokta pozitif özdeğerlerle hiperboliktir. $-4 < K < 0$ için iz $(-2, 2)$ aralığındadır ve nokta eliptiktir.
:::

::: solution exr:apm-pendulum
1. $(v, -\sin\theta)$ alanının diverjansı $0$'dır, bu yüzden $\varphi_t$, @thm:dep-liouville gereğince alanı korur. Bu, $H = \frac12 v^2 - \cos\theta$ fonksiyonunun akışıdır.
2. Bir sabit noktada $D\varphi_t = e^{tA}$ olur; burada $A$ doğrusal kısmın matrisidir (@thm:dep-differentiable). $(0, 0)$ noktasında $A = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ ve $e^{tA} = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}$ olur; $t \in \pi\mathbb{Z}$ değilse eliptiktir, $t \in \pi\mathbb{Z}$ ise $\pm I$ olur ve paraboliktir. $(\pi, 0)$ noktasında $A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $e^{tA} = \begin{pmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{pmatrix}$ olur; $t \ne 0$ için hiperboliktir ve özdeğerleri $e^{\pm t}$'dir.
3. $\varphi_t$ düzlemin alan koruyan bir difeomorfizmasıdır, dolayısıyla @prop:apm-no-attractor uygulanır.
:::

::: solution exr:apm-flip
$\theta_0 = \pi + u$, $\theta_1 = \pi - u$ ve $\theta_{k+2} = \theta_k$ alın. @eq:apm-lagrange denklemi $k = 0$ için $2\theta_1 - 2\theta_0 = K\sin\theta_0$ olur, yani $-4u = -K\sin u$; $k = 1$ için aynı sonucu verir. Momentumlar $r_0 = 2u$ ve $r_1 = -2u$'dur ve gerçekten $T_K(\pi + u, 2u) = (\pi - u, -2u)$ olur. $\sin u / u$ fonksiyonu $(0, \pi)$ aralığında $1$'den $0$'a düşer, dolayısıyla $\sin u / u = 4/K$ denkleminin orada kökü ancak ve ancak $K > 4$ ise vardır ve o zaman tek bir kök vardır.
:::

::: solution exr:apm-joachimsthal
1. $\langle A(x + \tau v), x + \tau v \rangle = 1 + 2\tau\langle Ax, v \rangle + \tau^2 \langle Av, v \rangle$ ifadesi $\tau = 0$ için ve verilen $\tau > 0$ için $1$'e eşittir. O zaman $\langle Ax', v \rangle = \langle Ax, v \rangle + \tau\langle Av, v \rangle = -\langle Ax, v \rangle$ olur.
2. $n = Ax'$ için $v' = v - 2\langle v, n \rangle n / \langle n, n \rangle$ olur, dolayısıyla $\langle n, v' \rangle = -\langle n, v \rangle$. Buradan $\langle Ax', v' \rangle = -\langle Ax', v \rangle = \langle Ax, v \rangle$ çıkar.
:::

::: solution exr:apm-ellipse-two
1. $x$ noktasından çıkan periyodu $2$ olan bir kiriş $Ax$ normali boyunca $y = x + \tau Ax$ noktasına gider ve $y$'de de normal olmalıdır; yani $Ay = Ax + \tau A^2 x$, $Ax$'e paraleldir. Bu durumda $A^2 x = (x_1/a^4, x_2/b^4)$, $Ax = (x_1/a^2, x_2/b^2)$'ye paraleldir. Bu, $x_1 x_2 (a^{-2} b^{-4} - a^{-4} b^{-2}) = 0$ demektir; $a \ne b$ olduğundan $x_1 x_2 = 0$ olur ve $x$ bir eksen üzerindedir. İki eksen de uçlarında elipse diktir.
2. Elips yarıçapı $a$ olan diskin içindedir, bu yüzden uzunluğu $2a$ olan uzun eksen çaptır. $u$ yönündeki genişlik $2\sqrt{a^2 u_1^2 + b^2 u_2^2} \ge 2b$ olduğundan kısa eksen en dar kiriştir. @fig:apm-billiard-phase içindeki resimde kısa eksen eliptik, uzun eksen hiperboliktir.
:::

::: solution exr:apm-ellipse-compute
`Ellipse{2, 1}` ile `Bounce` ve @fig:apm-ellipse içindeki başlangıç noktaları, $1000$ sekmede $3.5 \times 10^{-14}$ kayma ile $J = -0.439989324241$ ve $1.3 \times 10^{-14}$ kayma ile $J = -0.681119179680$ verir. O zaman $\lambda = 0.774362$ ve $1.855693$ olur; @prop:apm-ellipse-caustic önermesinin ispatındaki test olan `Tangency` fonksiyonu en çok $1.7 \times 10^{-13}$ ve $4.9 \times 10^{-14}$ verir. $10^{-10}$ aralıklı iki yörünge, $40$ sekmeden sonra elipste $8.22 \times 10^{-9}$, stadyumda $2.82$ uzaklıktadır.
:::

::: solution exr:apm-lean
```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Matrix

/-- The Jacobian of the standard map has determinant one. -/
theorem standard_jacobian_det (K θ : ℝ) :
    !![1 + K * Real.cos θ, 1; K * Real.cos θ, 1].det = 1 := by
  rw [Matrix.det_fin_two_of]
  ring
```

`Matrix.det_fin_two_of`, `!![a, b; c, d]` matrisinin determinantını `a * d - b * c` olarak yazar ve `ring`, $(1 + Kc) - Kc = 1$ eşitliğini ispatlar. Dosya Mathlib ile kontrol edildi.
:::

::: solution exr:apm-eigenvalues-proof
1\. madde: $\det(M^{\mathsf T} J M) = (\det M)^2 \det J$ ve $\det J = 1$ olduğundan $\det M = \pm 1$ olur. $M^{\mathsf T} J M = J$ eşitliğini soldan $J^{-1}$ ile, sağdan $M^{-1}$ ile çarpmak $M^{-1} = J^{-1} M^{\mathsf T} J$ verir.

2\. madde: 1. madde gereğince $M^{-1}$'in karakteristik polinomu $M^{\mathsf T}$'ninkidir, o da $M$'ninkidir. Bu yüzden $\lambda \ne 0$ olduğundan $\lambda$ ve $1/\lambda$, $M$'nin aynı katlılıkta özdeğerleridir. $M$ gerçek olduğundan $\bar\lambda$ da aynı katlılıkta bir özdeğerdir.
:::

::: solution exr:apm-recurrence-flow
1. @thm:apm-recurrence teoreminin ispatı yalnızca $f$'nin birebir olduğunu ve Jordan ölçülebilir kümelerin içeriğini koruduğunu kullanır; bu, $\mathbb{R}^n$ içinde @thm:change-of-variables gereğince doğrudur.
2. @thm:dep-liouville gereğince birim zaman dönüşümü $\varphi_1$ hacmi korur. $E$, $D$ içinde yörüngeleri $\varphi_1$ altında $\varepsilon$'dan yakına hiç geri dönmeyen noktaların kümesi olsun. $E$'nin çapı $\varepsilon$'dan küçük her kompakt Jordan ölçülebilir $U$ alt kümesi için 1. madde gereğince $v(U) = 0$ olur. Dolayısıyla her $\varepsilon$ için $E$'nin iç içeriği $0$'dır.
:::

::: solution exr:apm-generating-converse
$F = (X, Z)$ yazın ve bir noktanın yakınında $y = Y(x, x')$, $y' = Y'(x, x')$ olsun.

1. $\partial_1 h = -Y$ ve $\partial_2 h = Y'$ olmalıdır. Bir disk üzerinde böyle bir $h$ ancak ve ancak karışık kısmi türevler eşitse vardır: $\partial(-Y)/\partial x' = \partial Y'/\partial x$.
2. $X(x, Y(x, x')) = x'$ eşitliğinden $\partial Y/\partial x' = 1/X_y$ ve $\partial Y/\partial x = -X_x/X_y$ bulunur. $Y'(x, x') = Z(x, Y(x, x'))$ olduğundan $\partial Y'/\partial x = Z_x - Z_y X_x / X_y = -\det DF / X_y$ olur. Böylece 1. maddedeki koşul $-1/X_y = -\det DF / X_y$ olur, yani $\det DF = 1$.
:::

::: solution exr:apm-period-three
1. $L(s_0, s_1) + L(s_1, s_2) + L(s_2, s_0)$ çevresi, kompakt bir üçlüler kümesinde süreklidir, dolayısıyla bir maksimumu vardır. Dejenere bir üçgenin çevresi en çok $2d$'dir ($d$ çaptır), bir çap üzerindeki üçgenin çevresi ise üçgen eşitsizliği gereğince daha büyüktür. Bu yüzden maksimum üç farklı noktadadır ve yeniden adlandırmayla saat yönünün tersi sıradadır. O noktada her kısmi türev sıfırdır; bu, $h = -L$ için @eq:apm-euler-lagrange denklemidir. Böylece @thm:apm-generating-function ve @prop:apm-billiard-area gereğince üçgen bir yörüngedir ve bir kez dolanır.
2. Çemberde en büyük üçgenler eşkenar üçgenlerdir; $\alpha = \pi/3$ olur ve çemberin her noktası birinin köşesidir.
:::

::: solution exr:apm-greene-compute
`PeriodicOrbit` ve `Residue`, @sec:apm-kam kısmındaki tabloyu yeniden üretir. $144/233$ tipindeki yörüngenin rezidüsü $K = 0.95$ için $0.001038$, $K = 1$ için $388$'dir. $[0.95, 1]$ aralığında rezidü $0.25$ için ikiye bölme $K = 0.971637$ verir; bu, Greene'in değerine yakındır.
:::

::: solution exr:apm-last-geometric
1. @sec:apm-kam kısmındaki taslakta alan, $C$ ve $F(C)$ altındaki eşit alanlar yoluyla devreye girer; o olmadan $F(C)$ tümüyle $C$'nin üstünde kalabilirdi. Birkhoff alanı aynı biçimde kullanır: böyle bir dönüşüm dairesel halkayı dolanan kapalı bir eğriyi kesin olarak kendisinin bir yanına itemez.
2. $F(\theta, r) = (\theta + r - \frac12, \ r + \frac18 r(1 - r))$. Bir sabit nokta için $r(1 - r) = 0$ gerekir, ama $r = 0$ ve $r = 1$ üzerinde dönüşüm $\mp\frac12$ döndürür. Alanı korumaz.
:::

::: solution exr:apm-chirikov
1. $H = \frac12 r^2 + K\cos\theta$ fonksiyonu $\theta' = r$ ve $r' = K\sin\theta$ verir. $\theta = 0$ noktasındaki eyerde $H = K$ olur. Ayırıcı eğri üzerinde $\frac12 r^2 = K(1 - \cos\theta)$ olur; bu, $r^2 = 4K$ olan $\theta = \pi$ noktasında en büyüktür.
2. Bölgeler $2\sqrt K$ ve $2\pi - 2\sqrt K$ değerlerine ulaşır, dolayısıyla $4\sqrt K > 2\pi$ olduğunda, yani $K > \pi^2/4 = 2.47$ olduğunda örtüşürler. Bu, $0.9716$'nın iki katından fazladır. Chirikov, daha yüksek mertebeden rezonansları ve kaotik katmanların genişliğini hesaba katarak bunu iyileştirir [@chirikov1979].
:::
