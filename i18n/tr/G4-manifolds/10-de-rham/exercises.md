---
title: Alıştırmalar
source: content/G4-manifolds/10-de-rham/exercises.md
source_hash: "c69b8450"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:drc-two-circles {level=1}
$M$, iki çemberin ayrık birleşimi olsun. $H^0(M)$ ve $H^1(M)$ gruplarını bulun ve her birinin bir tabanını açıkça yazılmış formların sınıfları olarak verin.
:::

::: exercise exr:drc-winding-twice {level=1}
$t \in [0, 2\pi]$ için $\gamma(t) = (\cos 2t, \sin 2t)$ olsun. Bu, $\mathbb{R}^2 \setminus \{0\}$ içinde orijinin etrafında iki kez dolanan bir döngüdür. $\int_\gamma d\theta$ integralini tanımdan hesaplayın. Sonra $\omega$, $\mathbb{R}^2 \setminus \{0\}$ üzerinde $\int_{S^1} \omega = 1$ olan kapalı bir $1$-form olsun. $\int_\gamma \omega$ değerini hesaplamadan bulun.
:::

::: exercise exr:drc-circle-cube {level=1}
Birim çember üzerinde $F(z) = z^3$ olsun. $\deg F$ değerini iki yolla bulun: $\omega = d\theta$ alarak @eq:drc-degree ile ve $1$ noktasının ters görüntülerini işaretleriyle sayarak.
:::

::: exercise exr:drc-punctured-plane {level=2}
Bir yarı düzlemde @eq:drc-ray-primitive ilkelini kullanarak, @ex:drc-punctured olmadan $H^1(\mathbb{R}^2 \setminus \{0\}) \cong \mathbb{R}$ olduğunu ispatlayın.

1. $\omega$, $\mathbb{R}^2 \setminus \{0\}$ üzerinde $\int_{S^1} \omega = 0$ olan kapalı bir $1$-form olsun. $(0, \infty) \times \mathbb{R}$ üzerinde $P(r, t) = (r\cos t, r\sin t)$ olsun. @thm:drc-poincare-lemma ile, bir $g$ fonksiyonu için $P^*\omega = dg$ olduğunu gösterin.
2. $g(r, t + 2\pi) = g(r, t)$ olduğunu gösterin. Böylece $g$, $df = \omega$ olan bir $f$ fonksiyonunun geri çekmesi olur.
3. $[\omega] \mapsto \int_{S^1} \omega$ dönüşümünün bir izomorfizma olduğu sonucuna varın.
:::

::: exercise exr:drc-antipodal-s2 {level=2}
$a$, $S^2$ üzerindeki antipodal dönüşüm olsun ve $\sigma = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ formunun $S^2$'ye kısıtlaması olsun.

1. $a^*\sigma = -\sigma$ olduğunu gösterin ve @eq:drc-degree ile $\deg a = -1$ sonucuna varın.
2. $\deg a$ değerini bir kez daha, $(0, 0, 1)$ regüler değerinde @prop:drc-degree-count ile bulun.
:::

::: exercise exr:drc-torus-mv {level=2}
@prop:drc-torus ispatının madde 4'ündeki örtünün Mayer-Vietoris dizisiyle $H^1(T^2)$ grubunu hesaplayın. $0 \to H^0(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2 \to H^1(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2$ kısmındaki her dönüşümün rankını bulun ve $\dim H^1(T^2) = 2$ olduğunu gösterin.
:::

::: exercise exr:drc-poincare-one {level=2}
$U \subseteq \mathbb{R}^n$ açık ve $0$ noktasına göre yıldız biçimli olsun. $\omega = \sum_i a_i \, dx^i$, $U$ üzerinde kapalı bir $1$-form olsun. @eq:drc-ray-primitive içindeki gibi $f(x) = \int_0^1 \sum_i a_i(tx) \, x^i \, dt$ olsun.

1. İntegral işareti altında türev alın ve $\partial_j a_i = \partial_i a_j$ eşitliğini kullanarak $\partial_j f(x) = \int_0^1 \frac{d}{dt} \big( t \, a_j(tx) \big) \, dt = a_j(x)$ olduğunu gösterin.
2. $\mathbb{R}^2$ üzerinde $\omega = 2xy \, dx + x^2 \, dy$ için $f$ fonksiyonunu hesaplayın.
3. Formülün, $\{(x, 0) : x \le 0\}$ ışını çıkarılmış düzlemde $d\theta$ için bozulduğunu gösterin. Bu bölge $(1, 0)$ noktasına göre yıldız biçimlidir ama $0$ noktasına göre değildir. Orada doğru bir ilkel verin.
:::

::: exercise exr:drc-klein {level=3}
Klein şişesi $K$, $T^2$ uzayının $g(\theta, \varphi) = (\theta + \pi, -\varphi)$ dönüşümüne göre bölüm uzayıdır. Bu dönüşümün sabit noktası yoktur ve $g \circ g = \mathrm{id}$ sağlar.

1. $T^2 \to K$ bölüm dönüşümü için @lem:drc-invariant lemmasının benzerini ispatlayın.
2. @prop:drc-torus içindeki tabanlarda $H^1(T^2)$ ve $H^2(T^2)$ üzerinde $g^*$ dönüşümünü bulun.
3. $K$ uzayının Betti sayılarının $1, 1, 0$ olduğu ve $K$ uzayının yönlendirilebilir olmadığı sonucuna varın.
:::

::: exercise exr:drc-points-removed {level=3}
$p_1, \dots, p_m$, $n \ge 2$ olmak üzere $\mathbb{R}^n$ içinde farklı noktalar olsun.

1. $m$ üzerinden tümevarım ve Mayer-Vietoris ile, $H^{n-1}(\mathbb{R}^n \setminus \{p_1, \dots, p_m\}) \cong \mathbb{R}^m$ olduğunu ve pozitif dereceli diğer grupların $0$ olduğunu ispatlayın.
2. $n = 2$ için, $m$ nokta çıkarılmış düzlem üzerindeki kapalı bir $1$-formun, ancak ve ancak her noktanın etrafında birer tane olmak üzere $m$ küçük çember üzerindeki integralleri $0$ ise tam olduğunu gösterin.
:::

::: exercise exr:drc-genus-two {level=3}
$\Sigma_2$, cinsi $2$ olan yüzey olsun. Bu yüzey, her biri kapalı bir disk çıkarılmış bir simit olan $U$ ve $V$ açık kümelerinin birleşimidir ve $U \cap V$ açık bir dairesel halkadır.

1. Bir noktası çıkarılmış simidin Betti sayılarının $1, 2, 0$ olduğunu gösterin. Simidi, bir noktası çıkarılmış simit ile küçük bir diskin birleşimi olarak alıp Mayer-Vietoris kullanın.
2. Kapalı bir diski çıkarılmış simidin gruplarının, bir noktası çıkarılmış simidinkilerle aynı olduğunu gösterin.
3. $\Sigma_2 = U \cup V$ için Mayer-Vietoris kullanarak $b_1(\Sigma_2) = 4$ ve $b_2(\Sigma_2) = 1$ olduğunu ispatlayın. $H^2(\Sigma_2) \ne 0$ olduğunu kullanabilirsiniz (@thm:drc-top-cohomology teoreminin 1. maddesi, çünkü $\Sigma_2$ yönlendirilebilirdir).
:::

::: exercise exr:drc-fixed-points {level=3}
$F \colon S^n \to S^n$ pürüzsüz bir dönüşüm olsun.

1. Her $x$ için $F(x) \ne x$ ise, $F$ dönüşümünün antipodal dönüşüme homotop olduğunu gösterin. Homotopiyi $F(x)$ noktasından $-x$ noktasına giden büyük çember boyunca kurun. $\deg F = (-1)^{n+1}$ sonucuna varın.
2. Her $x$ için $F(x) \ne -x$ ise $\deg F = 1$ olduğunu gösterin.
3. $n$ çift sayı olsun. $F$ dönüşümünün, $F(x) = x$ olan bir noktası ya da $F(x) = -x$ olan bir noktası olduğunu gösterin.
:::

::: exercise exr:drc-derham1931 {level=4 source=derham1931}
De Rham'ın tezi, kapalı bir manifold hakkında iki önerme ispatlar [@derham1931]. Birincisi, bütün çevrimler üzerindeki integralleri $0$ olan bir kapalı form tamdır. İkincisi, $k$ boyutlu çevrimlerin bir tabanı üzerinde verilen sayılar için, integralleri bu sayılar olan bir kapalı $k$-form vardır.

1. İki önermenin, @eq:drc-de-rham-map ile verilen de Rham dönüşümünün birebir ve örten olduğunu söylediğini gösterin.
2. $T^2$ üzerinde, $a$ üzerinde integrali $c_1$ ve $b$ üzerinde integrali $c_2$ olan bir kapalı $1$-form bulun. Birinci önermeyi @prop:drc-torus ile kontrol edin.
3. $S^2$ üzerinde her kapalı eğri bir sınırdır. İki önerme, $S^2$ üzerindeki kapalı $1$-formlar hakkında ne söyler? Bunu Mayer-Vietoris ile doğrudan ispatlayın.
:::

::: exercise exr:drc-bott1982 {level=4 source=bott1982}
Bott ve Tu, sonluluğu, dualiteyi ve Künneth formülünü bir iyi örtü üzerinde tek bir tümevarımla ispatlar [@bott1982, Kısım 5].

1. $M$ manifoldunun sonlu bir iyi örtüsü olsun. Açık kümelerin sayısı üzerinden tümevarımla, her $H^k(M)$ grubunun sonlu boyutlu olduğunu ispatlayın. $U_1 \cup \dots \cup U_{m-1}$ ve $U_m$ için @eq:drc-mayer-vietoris dizisini kullanın ve kesişimin $m - 1$ kümeli bir iyi örtüsü olduğunu gösterin.
2. $H^1_c(\mathbb{R})$, $\mathbb{R}$ üzerinde kompakt destekli kapalı $1$-formların, $f$ kompakt destekli olmak üzere $df$ formlarına göre bölüm uzayı olsun. $\int_{\mathbb{R}}$ dönüşümünün bir $H^1_c(\mathbb{R}) \cong \mathbb{R}$ izomorfizması olduğunu gösterin.
3. neden $H^1_c(\mathbb{R}) \ne H^1(\mathbb{R})$ olduğunu ve @eq:drc-poincare-pairing içindeki gibi ikisinden hangisinin $H^0(\mathbb{R})$ ile eşleştiğini açıklayın.
:::

::: exercise exr:drc-compute-betti {level=2 compute=true}
`examples/G4/cohomology` paketi, @alg:drc-betti ile Betti sayılarını hesaplar.

1. Simidi ve Klein şişesini, `grid` test yardımcısıyla $3 \times 4$ kare üzerinde kurun (testler $3 \times 3$ ve $4 \times 4$ kullanır) ve Betti sayılarını iki cisim üzerinde de hesaplayın.
2. Sekizyüzlünün $\pm e_1, \pm e_2, \pm e_3$ olmak üzere $6$ köşesi ve $8$ üçgeni vardır. Betti sayılarını hesaplayın ve dörtyüzlünün Betti sayılarıyla karşılaştırın.
3. $S^3$ uzayının bir üçgenlemesi olan $4$-simpleksin sınırının Betti sayılarını hesaplayın.
:::

::: exercise exr:drc-compute-degree {level=2 compute=true}
@alg:drc-degree içindeki `Degree` fonksiyonunu kullanın.

1. $z \mapsto z^2 \bar{z}$ ve $z \mapsto (z^3 - 1)/(z^2 + 4)$ dönüşümlerinin derecesini iki regüler değerde hesaplayın ve ters görüntüleri işaretleriyle listeleyin.
2. $F(z) = z + 0.1 / \bar{z}$, $F(0) = \infty$ olan, $S^2$ üzerinde pürüzsüz bir dönüşüm olsun. İşaretli sayımı $w = 3$, $w = 1 + 2i$ ve $w = 0.5i$ noktalarında hesaplayın. Üç sonucu $\infty$ noktasının ters görüntüleriyle açıklayın.
:::

::: exercise exr:drc-lean {level=2 lean=true}
$0$ derecesinde @prop:drc-h0, bağlantılı bir açık küme üzerinde türevi $0$ olan bir fonksiyonun sabit olduğunu söyler. Mathlib'de bu, `IsOpen.is_const_of_deriv_eq_zero` ile verilir. Aşağıdaki önermeyi onu kullanarak ispatlayın.

```lean
example (f : ℝ → ℝ) (s : Set ℝ) (hs : IsOpen s) (hc : IsPreconnected s)
    (hf : DifferentiableOn ℝ f s) (h0 : ∀ x ∈ s, deriv f x = 0) {x y : ℝ}
    (hx : x ∈ s) (hy : y ∈ s) : f x = f y := by
  sorry
```
:::

::: lean exr:drc-lean
:::
