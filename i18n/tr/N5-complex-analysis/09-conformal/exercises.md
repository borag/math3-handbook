---
title: Alıştırmalar
source: content/N5-complex-analysis/09-conformal/exercises.md
source_hash: "44b059c3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:conf-images {level=1}
1. $\operatorname{Im} z = 1$ doğrusunun $z \mapsto \frac{1}{z}$ altındaki görüntüsünü bulun.
2. Birim çemberin $T(z) = \frac{z + 1}{z - 2}$ altındaki görüntüsünü ve $\mathbb{D}$ diskinin görüntüsünü bulun.
3. Sanal eksenin $T(z) = \frac{z - 1}{z + 1}$ altındaki görüntüsünü bulun.
:::

::: exercise exr:conf-zero-one-inf {level=1}
$0, 1, \infty$ noktalarını şu noktalara gönderen Möbius dönüşümünü bulun:

1. $i, -1, -i$;
2. $\infty, 0, 1$;
3. $1, 2, 3$.

Her durumda determinantı $1$ olan matrisi yazın.
:::

::: exercise exr:conf-fixed-types {level=1}
Her dönüşümün sabit noktalarını ve türünü, ayrıca bir sabit noktadaki çarpanı bulun.

1. $T(z) = \frac{z}{2z + 1}$.
2. $T(z) = \frac{3z - 1}{z + 1}$.
3. $T(z) = \frac{iz + 1}{z + i}$.
4. $T(z) = 2z + 3$.
:::

::: exercise exr:conf-concyclic {level=2}
$z, z_1, z_2, z_3$, $\mathbb{C}$ içinde birbirinden farklı noktalar olsun.

1. $2\pi$ modülünde $\arg (z, z_1, z_2, z_3) = \arg \frac{z - z_1}{z - z_3} - \arg \frac{z_2 - z_1}{z_2 - z_3}$ olduğunu gösterin.
2. Çevre açı teoremini kullanarak, @thm:conf-circles kullanmadan, dört nokta bir çember üzerinde olduğunda çapraz oranın gerçek olduğunu gösterin.
3. Dört nokta bir doğru üzerinde olduğunda çapraz oranın gerçek olduğunu gösterin.
:::

::: exercise exr:conf-half-plane-disc {level=2}
1. $i$'yi $0$'a gönderen ve $\mathbb{H}$'yi $\mathbb{D}$ üzerine götüren konform dönüşümlerin $e^{i\theta} \frac{z - i}{z + i}$ dönüşümleri olduğunu gösterin.
2. $f(i) = 0$ ve $f'(i) > 0$ olacak biçimde $\mathbb{H}$'yi $\mathbb{D}$ üzerine götüren konform dönüşümü bulun.
3. Sağ yarı düzlemi $\mathbb{D}$ üzerine götüren ve $1$'i $0$'a gönderen bir konform dönüşüm bulun.
:::

::: exercise exr:conf-sector-power {level=2}
1. $0 < \arg z < \frac{\pi}{4}$ diliminin $z^3$ altındaki görüntüsünü ve aynı dilimden $\overline{\mathbb{D}}$ diski çıkarıldığında elde edilen kümenin görüntüsünü bulun.
2. $0 < \arg z < \frac{\pi}{4}$ dilimini $\mathbb{D}$ üzerine götüren ve $e^{i\pi/8}$'i $0$'a gönderen bir konform dönüşüm bulun.
3. $\mathbb{C} \setminus [0, \infty)$ kümesini $\mathbb{D}$ üzerine götüren bir konform dönüşüm bulun.
:::

::: exercise exr:conf-distance-zero-r {level=2}
1. $0 \le r < 1$ için $\int_0^r \frac{2 \, dt}{1 - t^2} = \log \frac{1 + r}{1 - r}$ olduğunu ve bunun $d(0, r)$ olduğunu gösterin.
2. $d(0, z) = d(0, |z|)$ olduğunu gösterin ve $d(0, \frac{i}{2})$ ile $d(\frac12, \frac{i}{2})$ değerlerini hesaplayın.
3. $0 < r < s < 1$ için $d(0, r) + d(r, s) = d(0, s)$ olduğunu gösterin.
:::

::: exercise exr:conf-finite-order {level=2}
1. $T$, çarpanı $e^{i\alpha}$ olan eliptik bir dönüşüm olsun. $T^n$'nin ancak ve ancak $n \alpha$, $2\pi$'nin bir katı ise özdeşlik dönüşümü olduğunu gösterin.
2. $T(z) = \frac{1}{1 - z}$ dönüşümünün $T^3 = \operatorname{id}$ eşitliğini sağladığını gösterin ve sabit noktalarını ve izini bulun.
3. Matrisi gerçek, determinantı $1$ ve izi $\tau$ olan, $|\tau| < 2$ koşulunu sağlayan bir Möbius dönüşümünün, bir Möbius dönüşümü aracılığıyla bir dönmeye eşlenik olduğunu gösterin.
:::

::: exercise exr:conf-sine-rectangle {level=2}
1. $y > 0$ sabit olmak üzere $\{ x + iy : -\frac{\pi}{2} \le x \le \frac{\pi}{2} \}$ doğru parçasını $\sin$ fonksiyonunun, odakları $\pm 1$ olan bir elipsin üst yarısı üzerine götürdüğünü gösterin.
2. $\{ -\frac{\pi}{2} < x < \frac{\pi}{2}, \ 0 < y < 1 \}$ dikdörtgeninin $\sin$ altındaki görüntüsünü bulun.
3. $J(z) = z + \frac1z$ dönüşümünün $\{ 1 < |z| < 2 \}$ dairesel halkasını, bir elipsin iç bölgesinden $[-2, 2]$ doğru parçası çıkarılarak elde edilen küme üzerine götürdüğünü gösterin.
:::

::: exercise exr:conf-harmonic-measure {level=2}
$\mathbb{H}$ üzerinde $u(z) = \frac{1}{\pi} \big( \arg (z - 1) - \arg (z + 1) \big)$ olsun. Argümanlar $(0, \pi)$ aralığında alınsın.

1. $u$'nun harmonik ve sınırlı olduğunu, $(-1, 1)$ üzerinde limitinin $1$, $|x| > 1$ üzerinde limitinin $0$ olduğunu gösterin.
2. $u$'nun seviye eğrilerinin $-1$ ve $1$ noktalarından geçen çember yayları olduğunu gösterin.
:::

::: exercise exr:conf-schwarz-general {level=3}
@thm:conf-schwarz-lemma teoreminin şu biçimlerini ispatlayın.

1. $f \colon \mathbb{D} \to \mathbb{D}$ holomorfsa ve $0$'da mertebesi $m$ olan bir sıfırı varsa $|f(z)| \le |z|^m$ olur.
2. $f$, $|z| < R$ diski üzerinde holomorfsa, $|f| \le M$ ve $f(0) = 0$ ise $|f(z)| \le \frac{M |z|}{R}$ ve $|f'(0)| \le \frac{M}{R}$ olur.
3. Liouville teoremini (@thm:cif-liouville) 2. maddeden çıkarın.
:::

::: exercise exr:conf-automorphisms-proof {level=3}
@thm:conf-disc-automorphisms teoreminin ikinci bir ispatını verin.

1. $g$, $\mathbb{D}$'nin $g(0) = 0$ koşulunu sağlayan bir otomorfizması olsun. $|g'(0)| \le 1$ eşitsizliğini $g$'ye ve $g^{-1}$'e uygulayın ve $|g'(0)| = 1$ olduğunu gösterin.
2. Schwarz lemmasında $f'(0)$ için eşitlik durumuyla sonuçlandırın ve ispatı metindeki gibi bitirin.
3. $\mathbb{D}$'nin bir $a$ noktasını sabit bırakan otomorfizmalarının $\varphi_{-a} \circ (e^{i\theta} \varphi_a)$ dönüşümleri olduğunu gösterin.
:::

::: exercise exr:conf-schwarz-pick-proof {level=3}
1. @thm:conf-schwarz-pick teoremini eşitlik durumu dahil ayrıntılı biçimde ispatlayın.
2. $f \colon \mathbb{H} \to \mathbb{H}$ holomorf olsun. Cayley dönüşümünü kullanarak $\frac{|f'(z)|}{\operatorname{Im} f(z)} \le \frac{1}{\operatorname{Im} z}$ olduğunu gösterin.
3. $f \colon \mathbb{D} \to \mathbb{D}$ holomorf ve $f(0) = \frac12$ olsun. $|f(z)| \le \frac{|z| + \frac12}{1 + \frac12 |z|}$ olduğunu gösterin.
:::

::: exercise exr:conf-symmetry-orthogonal {level=3}
$C$, $|z - c| = R$ çemberi olsun ve $z \ne c$, $C$ üzerinde olmayan bir nokta olsun.

1. Merkezi $m$, yarıçapı $\rho$ olan bir çemberin ancak ve ancak $|m - c|^2 = R^2 + \rho^2$ ise $C$'yi dik kestiğini gösterin.
2. $z$ ve $z^* = c + \frac{R^2}{\overline{z - c}}$ noktalarından geçen her çemberin $C$'yi dik kestiğini ve $z^*$'ın, $z$ dışında bu özelliğe sahip tek nokta olduğunu gösterin.
3. @thm:conf-symmetry teoremini, 2. maddeden ve Möbius dönüşümlerinin çemberleri ve açıları koruduğu gerçeğinden yeniden ispatlayın.
:::

::: exercise exr:conf-lorentz {level=4 source=needham2023}
Uzay-zamanın bir $(t, x, y, w)$ noktasını $X = \begin{pmatrix} t + w & x + iy \\ x - iy & t - w \end{pmatrix}$ Hermitsel matrisiyle özdeşleştirin. Böylece $\det X = t^2 - x^2 - y^2 - w^2$ olur.

1. $A$, $\det A = 1$ olan karmaşık bir $2 \times 2$ matris olsun. $X \mapsto A X A^*$ dönüşümünün Hermitsel matrisler üzerinde determinantı koruyan doğrusal bir dönüşüm, yani bir Lorentz dönüşümü olduğunu gösterin.
2. Orijinden çıkan bir ışık ışını, determinantı $0$ olan $X = \binom{\xi}{\eta} \binom{\xi}{\eta}^*$ matrisidir. $A$'nın bu ışınlara, $T_A$ Möbius dönüşümünün $\frac{\xi}{\eta} \in \hat{\mathbb{C}}$ üzerine etkidiği gibi etki ettiğini gösterin. Böylece her Lorentz dönüşümü gökyüzüne, yani yönler küresine, bir Möbius dönüşümü olarak etki eder.
:::

::: exercise exr:conf-lemniscate {level=4 source=driscolltrefethen2002}
$\varpi = 2 \int_0^1 \frac{dt}{\sqrt{1 - t^4}}$ olsun. Bu, lemniskat sabitidir.

1. $f(z) = \int_0^z \frac{d\zeta}{\sqrt{1 - \zeta^4}}$ fonksiyonunun $[0, 1]$ ve $[0, i]$ doğru parçalarını sırasıyla $[0, \frac{\varpi}{2}]$ ve $[0, \frac{i\varpi}{2}]$ üzerine götürdüğünü ve $f(iz) = i f(z)$ olduğunu gösterin.
2. Schwarz-Christoffel formülünün disk biçimi, birim çember üzerindeki $z_k$ ön köşeleriyle $f'(z) = A \prod (1 - \frac{z}{z_k})^{-\alpha_k}$ verir. Bunu kullanarak $f$'nin $\mathbb{D}$'yi köşeleri $\pm \frac{\varpi}{2}$ ve $\pm \frac{i\varpi}{2}$ olan bir kare üzerine neden götürdüğünü açıklayın.
3. İki integrali de $t = \sin u$ ile yazın ve $K(\frac{1}{\sqrt2}) = \sqrt2 \int_0^{\pi/2} \frac{du}{\sqrt{1 + \cos^2 u}} = \frac{\varpi}{\sqrt2}$ olduğunu gösterin. Burada $K$, @eq:conf-k ile verilen fonksiyondur. @alg:conf-schwarz-christoffel programıyla $\varpi = 2.6221$ değerini hesaplayın.
:::

::: exercise exr:conf-three-points-compute {level=2 compute=true}
@alg:conf-three-points programını kullanın.

1. $1, i, -1$ noktalarını $0, 1, \infty$ noktalarına gönderen dönüşümün matrisini bulun ve üç noktadaki değerlerini kontrol edin.
2. $z = -i$, $z = 2$ ve $z = \frac{1 + i}{2}$ için $(z, 1, i, -1)$ değerini hesaplayın ve bu noktalardan hangilerinin birim çember üzerinde olduğuna karar verin.
3. Rastgele bir $T$ Möbius dönüşümü ve dört rastgele nokta alın, @thm:conf-cross-ratio teoremini sayısal olarak kontrol edin. Yuvarlama hatası ne kadar büyük?
:::

::: exercise exr:conf-lean {level=2 lean=true}
Mathlib, Schwarz lemmasını `Complex.norm_le_norm_of_mapsTo_ball` ile ifade eder: `f`, `ball 0 R` üzerinde karmaşık türevlenebilirse, onu `closedBall 0 R` içine götürürse ve `f 0 = 0` ise `‖z‖ < R` için `‖f z‖ ≤ ‖z‖` olur.

1. @thm:conf-schwarz-lemma teoremini $R = 1$ için Lean'de ifade edin ve bu lemmayla ispatlayın.
2. $f$'nin açık diski kapalı diske götürmesi neden yeterlidir?
3. `Complex.norm_deriv_le_one_of_mapsTo_ball` ile $|f'(0)| \le 1$ önermesini ifade edin ve ispatlayın.
:::

::: lean exr:conf-lean
:::
