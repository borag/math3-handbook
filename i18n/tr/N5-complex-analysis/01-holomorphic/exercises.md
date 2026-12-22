---
title: Alıştırmalar
source: content/N5-complex-analysis/01-holomorphic/exercises.md
source_hash: "ac04a0b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hol-arithmetic {level=1}
Her sayıyı $a + bi$ biçiminde yazın.

1. $(3 - 2i) + (1 + 5i)(2 - i)$.
2. $\dfrac{1 + i}{2 - 3i}$.
3. $i^{2027}$ ve $(1 - i)^{10}$.
:::

::: exercise exr:hol-moduli {level=1}
1. Kuvvetleri açmadan $|3 + 4i|$, $|(1 + i)^7|$ ve $\left| \dfrac{(2 + i)^3}{(1 - 2i)^2} \right|$ değerlerini hesaplayın.
2. $z \neq 0$ ve her tam sayı $n$ için $\overline{1/z} = 1/\bar z$ ve $|z^n| = |z|^n$ olduğunu gösterin.
3. $\{ z : |z - 1| = |z + 1| \}$ ve $\{ z : |z - i| < |z + i| \}$ kümelerini betimleyin.
:::

::: exercise exr:hol-polar-roots {level=1}
1. $1 - \sqrt3 i$ ve $-5$ sayılarını kutupsal biçimde yazın ve esas argümanlarını verin.
2. @eq:hol-de-moivre ile $(1 - \sqrt3 i)^{6}$ değerini hesaplayın.
3. $i$ sayısının üç küp kökünü $a + bi$ biçiminde ve $z^4 = -16$ denkleminin dört çözümünü bulun.
:::

::: exercise exr:hol-cr-check {level=1}
Her fonksiyonu $u + iv$ olarak yazın, Cauchy-Riemann denklemlerini kontrol edin ve fonksiyonun nerede holomorf olduğuna karar verin. $f'$ nerede varsa onu hesaplayın.

1. $f(z) = z^3 - 2z$.
2. $\mathbb{C} \setminus \{0\}$ üzerinde $f(z) = 1/z$.
3. $f(x + iy) = x^2 + iy^2$.
:::

::: exercise exr:hol-parallelogram {level=2}
1. $|z + w|^2 + |z - w|^2 = 2|z|^2 + 2|w|^2$ paralelkenar yasasını ispatlayın ve adının nedenini açıklayın.
2. $z, w \neq 0$ için $|z + w| = |z| + |w|$ eşitliğinin ancak ve ancak bir gerçek $t > 0$ için $w = tz$ olduğunda sağlandığını ispatlayın.
3. $|z| < 1$ ve $|w| < 1$ olsun. $|1 - \bar w z|^2 - |z - w|^2 = (1 - |z|^2)(1 - |w|^2)$ olduğunu gösterin ve $\left| \dfrac{z - w}{1 - \bar w z} \right| < 1$ sonucunu çıkarın.
:::

::: exercise exr:hol-inversion-sphere {level=2}
$R$, $\mathbb{R}^3$ uzayında $X_1$ ekseni etrafında $\pi$ açısıyla dönme olsun: $R(X_1, X_2, X_3) = (X_1, -X_2, -X_3)$.

1. $P$ stereografik izdüşüm olmak üzere, $z \neq 0$ için $R(P(z)) = P(1/z)$ olduğunu ve $R$'nin $P(0)$ ile $P(\infty)$ noktalarının yerlerini değiştirdiğini gösterin.
2. $0 \mapsto \infty$ ve $\infty \mapsto 0$ olmak üzere $z \mapsto 1/z$ dönüşümünün kiriş uzaklığının bir izometrisi olduğunu çıkarın.
3. @thm:hol-stereographic-circles teoreminden, $1/z$ dönüşümünün $\mathbb{C}$ içindeki çemberler ve doğrular kümesini kendi üzerine taşıdığını çıkarın.
:::

::: exercise exr:hol-where-differentiable {level=2}
1. $f(z) = |z|^2$ fonksiyonunun $0$ noktasında karmaşık türevlenebilir olduğunu ve başka hiçbir noktada olmadığını gösterin.
2. $f(z) = z \operatorname{Re} z$ fonksiyonunun karmaşık türevlenebilir olduğu noktaları bulun. Herhangi bir açık küme üzerinde holomorf mudur?
3. $f(x + iy) = \sqrt{|xy|}$ olsun. $f$'nin $0$ noktasında @eq:hol-cauchy-riemann denklemlerini sağladığını ama $0$ noktasında karmaşık türevlenebilir olmadığını gösterin.
:::

::: exercise exr:hol-harmonic-conjugate {level=2}
1. $u = x^3 - 3xy^2$ fonksiyonunun harmonik olduğunu gösterin ve $u + iv$ fonksiyonunun $\mathbb{C}$ üzerinde holomorf olmasını sağlayan bütün $v$ fonksiyonlarını bulun. $u + iv$ fonksiyonunu $z$'nin fonksiyonu olarak yazın.
2. Aynısını $u = e^{x} \cos y - 2xy$ için yapın.
3. $u = x^2 + 2y^2$ fonksiyonunun hiçbir holomorf fonksiyonun gerçek kısmı olmadığını gösterin.
:::

::: exercise exr:hol-grid-compute {level=2 compute=true}
$f(z) = (z - 1)/(z + 1)$ dönüşümü için `examples/N5/cplx` paketini ya da kendi programınızı kullanın.

1. $|x|, |y| \le 4$ için $a = 0, \pm\tfrac12, \pm1, \pm2$ değerlerinde $x = a$ doğrularının ve aynı değerlerde $y = b$ doğrularının görüntülerini çizin. Hangi doğrular $-1$ kutbundan geçer ve program bunlara nasıl davranır?
2. Sanal eksenin ve sağ yarı düzlemin görüntülerini tahmin edin ve tahmininizi ispatlayın.
3. $z = 2 + i$ noktasında Cauchy-Riemann denklemlerinin sapmasını $h = 10^{-2}, 10^{-4}, 10^{-6}$ adımlarıyla hesaplayın ve sapmanın $h$ ile nasıl değiştiğini açıklayın.
:::

::: exercise exr:hol-lean {level=2 lean=true}
Mathlib'de bir $z$ karmaşık sayısının @def:hol-modulus tanımındaki modül olan `‖z‖` normu ve `ComplexConjugate` kapsamının gösterimiyle `conj z` eşleniği vardır. Lean'de şunları ispatlayın:

1. `‖z * w‖ = ‖z‖ * ‖w‖` ve `‖z + w‖ ≤ ‖z‖ + ‖w‖`;
2. @eq:hol-z-zbar olan `z * conj z = ((‖z‖ ^ 2 : ℝ) : ℂ)`;
3. @exr:hol-parallelogram alıştırmasındaki paralelkenar yasası.

Mathlib lemmalarını `exact?` ile ya da belgelerde bulun.
:::

::: lean exr:hol-lean
:::

::: exercise exr:hol-cr-polar {level=3}
$f$, $a = r_0(\cos\theta_0 + i \sin\theta_0) \neq 0$ noktasında karmaşık türevlenebilir olsun ve $f(r\cos\theta + i r\sin\theta) = U(r, \theta) + i V(r, \theta)$ yazın.

1. $(r_0, \theta_0)$ noktasında $U_r = \frac1r V_\theta$ ve $V_r = -\frac1r U_\theta$ olduğunu gösterin. $f$'nin $a$ noktasından geçen ışın boyunca ve çember boyunca fark bölümlerini karşılaştırın.
2. $f'(a) = (\cos\theta_0 - i\sin\theta_0)(U_r + i V_r)$ olduğunu gösterin.
3. Madde 1'i kullanarak $f(z) = \ln|z| + i \operatorname{Arg} z$ fonksiyonunun $\mathbb{C} \setminus (-\infty, 0]$ üzerinde bu denklemleri sağladığını gösterin ve $f'$ değerini hesaplayın.
:::

::: exercise exr:hol-line-constant {level=3}
$U$ bir bölge ve $f \in H(U)$ olsun.

1. $f$'nin bütün değerlerinin $w \neq 0$ olmak üzere $\{ c + tw : t \in \mathbb{R} \}$ doğrusu üzerinde olduğunu varsayın. $f$'nin sabit olduğunu gösterin. @prop:hol-modulus-constant önermesini $(f - c)/w$ fonksiyonuna uygulayın.
2. $\operatorname{Re} f$ ve $\operatorname{Im} f$ fonksiyonlarının, gerçek $(a, b) \neq (0, 0)$ için $a \operatorname{Re} f + b \operatorname{Im} f = 0$ koşulunu sağladığını varsayın. $f$'nin sabit olduğunu gösterin.
3. $f$ ve $\bar f$ fonksiyonlarının ikisinin de $U$ üzerinde holomorf olduğunu varsayın. $f$'nin sabit olduğunu gösterin.
:::

::: exercise exr:hol-angles {level=3}
$\gamma_1, \gamma_2 \colon (-1, 1) \to U$, $\gamma_1(0) = \gamma_2(0) = a$ olan ve $\gamma_1'(0)$, $\gamma_2'(0)$ hız vektörleri sıfırdan farklı türevlenebilir eğriler olsun. $\gamma_1$'den $\gamma_2$'ye $a$ noktasındaki açı, $\gamma_2'(0) / \gamma_1'(0)$ sayısının bir argümanıdır.

1. $f$, $a$ noktasında karmaşık türevlenebilir olsun ve $f'(a) \neq 0$ olsun. $(f \circ \gamma_j)'(0) = f'(a) \gamma_j'(0)$ olduğunu ve $f$'nin $\gamma_1$'den $\gamma_2$'ye açıyı koruduğunu gösterin.
2. $z \mapsto \bar z$ dönüşümünün her açının işaretini değiştirdiğini gösterin.
3. $f(z) = z^2$ fonksiyonunun, $0$ noktasından geçen ve aralarındaki açı $\alpha$ olan iki doğruyu, aralarındaki açı $2\alpha$ olan iki ışına taşıdığını gösterin. Bunu, @fig:hol-level-curves içindeki resimde $0$ noktasında görülen $\pi/4$ açısını açıklamak için kullanın.
:::

::: exercise exr:hol-looman {level=4 source=looman1923}
Looman ve Menchoff teoremi şunu söyler: dört kısmi türevi her noktada var olan ve her noktada @eq:hol-cauchy-riemann denklemlerini sağlayan, bir açık küme üzerindeki sürekli bir fonksiyon holomorftur. Bu alıştırma kısmi türevlerin sürekli olduğu durumu ispatlar ve $f$'nin sürekliliği koşulunun kaldırılamayacağını gösterir.

1. Sürekli kısmi türevler durumunu @thm:hol-cr-sufficient teoreminden çıkarın ve genel durumun neden daha zor olduğunu açıklayın.
2. $g(x + iy) = e^{-x}(\cos y - i \sin y)$ olsun, $z \neq 0$ için $f(z) = g(1/z^4)$ olsun ve $f(0) = 0$ olsun. @ex:hol-exponential-cr ve @prop:hol-rules ile $f$'nin $\mathbb{C} \setminus \{0\}$ üzerinde holomorf olduğunu gösterin.
3. $t$ gerçek değerlerle $0$'a giderken $f(t) \to 0$ ve $f(it) \to 0$ olduğunu gösterin ve $f$'nin dört kısmi türevinin $0$ noktasında var olduğunu ve sıfır olduğunu çıkarın. Böylece @eq:hol-cauchy-riemann denklemleri her yerde sağlanır.
4. Gerçek $t \neq 0$ için $z = t(1 + i)/\sqrt 2$ olduğunda $|f(z)| = e^{1/t^4}$ olduğunu gösterin. Demek ki $f$, $0$ noktasında sürekli değildir ve $\mathbb{C}$ üzerinde holomorf değildir.
:::

::: exercise exr:hol-no-three {level=4 source=hurwitz1898}
Hurwitz, $|xy| = |x||y|$ koşulunu sağlayan $\mathbb{R}^n$ üzerinde bir çift doğrusal çarpımın yalnızca $n = 1, 2, 4, 8$ için var olduğunu ispatladı. Bu alıştırma onun $n = 3$ için var olmadığını ispatlar. $\mathbb{R}^3$ üzerinde, bütün $x, y$ için $|xy| = |x||y|$ koşulunu sağlayan çift doğrusal bir çarpım olduğunu varsayın. Burada $|\cdot|$ Öklid normudur.

1. $x \in \mathbb{R}^3$ için $L_x$, $y \mapsto xy$ doğrusal dönüşümü olsun. $L_x^{\mathsf T} L_x = |x|^2 I$ olduğunu gösterin.
2. $u, v$ ortonormal olsun. Madde 1'i gerçek $t$ için $x = u + tv$ vektörüne uygulayın ve $L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u = 0$ sonucunu çıkarın.
3. $A = L_u^{\mathsf T} L_v$ matrisinin $A^{\mathsf T} = -A$ ve $A^{\mathsf T} A = I$ koşullarını sağladığını, dolayısıyla $A^2 = -I$ olduğunu gösterin.
4. $A^2 = -I$ eşitliğinde determinantları alın ve bir çelişkiye ulaşın. Karmaşık çarpımın var olduğu $\mathbb{R}^2$ uzayında bu akıl yürütme neden işlemez?
:::
