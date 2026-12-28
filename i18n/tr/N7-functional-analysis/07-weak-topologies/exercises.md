---
title: "Alıştırmalar"
source: content/N7-functional-analysis/07-weak-topologies/exercises.md
source_hash: "a1c8a1be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:wtop-unit-vectors {level=1}
$e_n$ birim vektörler olsun. @prop:wtop-orthonormal, $\ell^2$ içinde $e_n \rightharpoonup 0$ olduğunu gösterir.

1. $1 < p < \infty$ olsun. @thm:bop-dual-ellp ile $\ell^p$ içinde $e_n \rightharpoonup 0$ olduğunu gösterin.
2. $c_0^* = \ell^1$ (@sec:bop-dual) ile $c_0$ içinde $e_n \rightharpoonup 0$ olduğunu gösterin.
3. $(e_n)$'nin $\ell^1$ içinde zayıf yakınsamadığını gösterin. $\ell^\infty = (\ell^1)^*$'ın (@thm:bop-dual-ell1), $b = (1, -1, 1, -1, \ldots)$ ile verilen fonksiyonelini kullanın.
:::

::: exercise exr:wtop-operators {level=1}
$X$ ve $Y$ normlu uzaylar ve $T \in B(X, Y)$ olsun.

1. $T$'nin, zayıf topolojiyle $X$'ten zayıf topolojiyle $Y$'ye sürekli olduğunu gösterin. $Y$'nin bir $U(T x_0; g_1, \dots, g_n; \varepsilon)$ temel kümesinin ters görüntüsünü bulun.
2. $x_n \rightharpoonup x$'in $T x_n \rightharpoonup T x$ verdiğini çıkarın.
3. $\ell^2$ üzerinde $T x = (x_2, x_3, \ldots)$ olsun. $x \in \ell^2$ için $T^n x$'in ve $T^n e_{n+1}$'in zayıf limitini bulun.
:::

::: exercise exr:wtop-dirac-sequence {level=1}
$[0, 1]$ üzerindeki işaretli Radon ölçülerinin uzayı olan $C[0, 1]^*$ içinde çalışın (@thm:rmk-dual).

1. $u$, $|u(x) - u(y)| \le L |x - y|$ koşulunu sağlasın. $|\delta_{1/n}(u) - \delta_0(u)| \le L/n$ olduğunu gösterin. $u(x) = \sqrt{x}$ için $\delta_{1/n}(u) - \delta_0(u)$ değerini bulun. Demek ki $\delta_{1/n} \to \delta_0$ zayıf-yıldız yakınsar, ama ortak bir hız yoktur.
2. $\eta_n = n (\delta_{1/n} - \delta_0)$ olsun. Her $u \in C^1[0, 1]$ için $\eta_n(u) \to u'(0)$ olduğunu ve $(\eta_n)$'nin $C[0, 1]^*$ içinde zayıf-yıldız yakınsamadığını gösterin.
3. $\mu_n = \frac1n \sum_{j=1}^n \delta_{j/n}$ olsun ve $\lambda$, $[0, 1]$ üzerindeki Lebesgue ölçüsü olsun. $\mu_n \to \lambda$ zayıf-yıldız yakınsadığı hâlde $\lVert \mu_n - \lambda \rVert = 2$ olduğunu gösterin.
:::

::: exercise exr:wtop-plane-balls {level=1}
$\mathbb{R}^2$'nin $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ ve $\lVert \cdot \rVert_\infty$ normları için kapalı birim yuvarlarını çizin ve uç noktalarını bulun. Her durumda yuvarın, uç noktalarının dışbükey örtüsü olduğunu kontrol edin.
:::

::: exercise exr:wtop-norms {level=2}
1. $H$ bir Hilbert uzayı olsun ve $H$ içinde $x_n \rightharpoonup x$ ve $\lVert x_n \rVert \to \lVert x \rVert$ olsun. $\lVert x_n - x \rVert \to 0$ olduğunu gösterin. $\lVert x_n - x \rVert^2$ ifadesini iç çarpımla açın.
2. $\ell^2$ içinde, $t_n$ gerçek sayılar olmak üzere $x_n = e_1 + t_n e_n$ olsun. $x_n \rightharpoonup e_1$ için, $\lVert x_n \rVert \to 1$ için ve $\lVert x_n - e_1 \rVert \to 0$ için $(t_n)$ üzerindeki koşulları bulun. 1\. maddeyle karşılaştırın.
3. $c_0$ içinde $x_n = e_1 + e_n$'nin $e_1$'e zayıf yakınsadığını, $n \ge 2$ için $\lVert x_n \rVert = \lVert e_1 \rVert = 1$ olduğunu ve $x_n$'nin $e_1$'e normda yakınsamadığını gösterin.
:::

::: exercise exr:wtop-ball-c {level=2}
$c$, sup normuyla yakınsak gerçek dizilerin uzayı olsun.

1. $\overline{B}_c$'nin uç noktalarının, her $k$ için $x_k \in \{ -1, 1 \}$ olan ve bir indisten sonra sabit olan $x$ dizileri olduğunu gösterin. İki uzay izomorf olduğu hâlde (@prop:bsp-c-c0) $c$'nin $c_0$'a izometrik izomorf olmadığını çıkarın.
2. $\overline{B}_{\ell^\infty}$'un uç noktalarını bulun.
3. $\overline{B}_{\ell^1}$'in uç noktalarının $\pm e_n$ vektörleri olduğunu gösterin. $\overline{B}_{\ell^1}$'in, bunların dışbükey örtüsünün normdaki kapanışı olduğunu gösterin ve $\ell^1 = c_0^*$ için @thm:wtop-krein-milman ile karşılaştırın.
:::

::: exercise exr:wtop-not-norm {level=2}
$\nu_n$, $[0, 1]$ üzerinde yoğunluğu $\sin(2 \pi n x)$ olan ölçü olsun; böylece $u \in C[0, 1]$ için $\nu_n(u) = \int_0^1 u(x) \sin(2 \pi n x) \, dx$ olur.

1. Her $u \in C^1[0, 1]$ için $\nu_n(u) \to 0$ olduğunu gösterin. Kısmi integrasyon yapın.
2. @prop:radn-density-parts ile $\lVert \nu_n \rVert = \int_0^1 |\sin(2 \pi n x)| \, dx = \frac{2}{\pi}$ olduğunu gösterin.
3. $C[0, 1]^*$ içinde $\nu_n \to 0$ zayıf-yıldız yakınsamasını ve $(\nu_n)$'nin normda yakınsamadığını çıkarın.
:::

::: exercise exr:wtop-sphere-l2 {level=2}
$S$, uzayın birim küresi olsun.

1. @prop:wtop-sphere-dense önermesini ispatlayın. Önce @thm:hahn-norming ile $\overline{B}_X$'in zayıf kapalı olduğunu gösterin. $\lVert x_0 \rVert < 1$ ve bir $U = U(x_0; f_1, \dots, f_n; \varepsilon)$ temel kümesi için, $f_i(y) = 0$ eşitliğini her $i$ için sağlayan bir $y \ne 0$ alın ve $t > 0$ için $\lVert x_0 + t y \rVert$'ye bakın.
2. $\ell^2$ içinde $\lVert x \rVert < 1$ olsun. $\lVert x + t_n e_n \rVert = 1$ olan $t_n > 0$ bulun ve $x + t_n e_n \rightharpoonup x$ olduğunu gösterin. Demek ki yuvarın her noktası, $S$ içindeki bir dizinin zayıf limitidir.
3. $\ell^1$ içinde $x_n \in S$ ve $x_n \rightharpoonup x$ olsun. Kısım 7.2'deki Schur teoremiyle $\lVert x \rVert = 1$ olduğunu gösterin. 1\. maddeyle karşılaştırın. Bu, diziler ve zayıf kapanış hakkında ne söyler?
:::

::: exercise exr:wtop-direct-nearest {level=2}
1. $\lVert \cdot \rVert_\infty$ ile $\mathbb{R}^2$ üzerinde, $x_1 = 1$ doğrusunun $0$'a en yakın bütün noktalarını bulun. Demek ki en yakın nokta tek olmak zorunda değildir.
2. $L^1[0, 1]$ içinde $A = \{ f : \int_0^1 t f(t) \, dt = 1 \}$ olsun. $A$'nın kapalı ve dışbükey olduğunu, $0$'ın $A$'ya uzaklığının $1$ olduğunu ve $A$'nın hiçbir noktasının normunun $1$ olmadığını gösterin.
3. $\ell^1$ içinde $A = \{ x : \sum_k (1 - 2^{-k}) x_k = 1 \}$ olsun. $0$'ın $A$'ya uzaklığının yine $1$ olduğunu ve bu uzaklığa ulaşılmadığını gösterin. 2\. ve 3. maddeleri @prop:wtop-direct-method ve @prop:refl-no-nearest ile karşılaştırın.
:::

::: exercise exr:wtop-mazur {level=3}
1. @thm:wtop-mazur teoreminin 2. maddesini 1. maddesinden çıkarın. Önce $\overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$ kümesinin zayıf kapalı olduğunu ve $m \ge n$ için $x_m$'yi içerdiğini gösterin.
2. $u_n \in C[0, 1]$ fonksiyonlarının ortak bir sınırı olsun ve her $t$ için $u_n(t) \to 0$ olsun. @thm:rmk-dual ve $|\nu|$ için baskın yakınsaklık teoremiyle $u_n \rightharpoonup 0$ olduğunu gösterin.
3. $u_n$, grafiği $[\frac{1}{n+1}, \frac1n]$ üzerinde $1$ yüksekliğinde bir çadır olan ve başka yerde $0$ olan fonksiyon olsun. $u_n$'lerin, @thm:wtop-mazur teoreminin 2. maddesinin söz verdiği gibi, normda $0$'a yakınsayan dışbükey bileşimlerini bulun.
4. $\varphi \colon X \to (-\infty, \infty]$ dışbükey olsun ve $c \in \mathbb{R}$ olan her $\{ \varphi \le c \}$ kümesi normda kapalı olsun. $x_n \rightharpoonup x$'in $\varphi(x) \le \liminf_n \varphi(x_n)$ verdiğini gösterin. Bunu $\ell^2$ üzerinde $\varphi(x) = \sum_k k x_k^2$ fonksiyonuna uygulayın: $\varphi$'nin kısmi toplamlarının supremumu olduğunu, dolayısıyla her $\{ \varphi \le c \}$ kümesinin kapalı olduğunu ve $x_n = e_n / \sqrt{n}$ ile $\varphi$'nin $0$'da sürekli olmadığını gösterin. $x_n \rightharpoonup x$ ve $\varphi(x_n) \le C$'nin $\varphi(x) \le C$ verdiğini çıkarın.
:::

::: exercise exr:wtop-polar-compact {level=3}
1. $X$ bir normlu uzay olsun ve $U$, $\{ \lVert x \rVert < r \} \subseteq U$ olmak üzere $0$'ın norma göre bir komşuluğu olsun. $U^\circ \subseteq \frac1r \overline{B}_{X^*}$ olduğunu ve $U^\circ$'nin zayıf-yıldız kapalı olduğunu gösterin. Zayıf-yıldız kompakt olduğunu çıkarın.
2. $X$ bir Banach uzayı ve $C \subseteq X^*$ zayıf-yıldız kompakt olsun. $C$'nin sınırlı olduğunu gösterin. @thm:baire-uniform-boundedness sonucunu $f \in C$ fonksiyonellerine uygulayın ve her $x$ için $f \mapsto f(x)$'in $C$ üzerinde sürekli olduğunu kullanın.
3. $X$ sonsuz boyutlu ve $x_1, \dots, x_n \in X$ olsun. $\{ x_1, \dots, x_n \}$'nin kutupsal kümesinin $\{ 0 \}$'dan farklı bir alt uzay içerdiğini, dolayısıyla zayıf-yıldız kompakt olmadığını gösterin.
4. $X$ bir Banach uzayı olsun. @thm:wtop-reflexive-ball ve @thm:refl-dual-reflexive ile, $\overline{B}_{X^*}$'ın, ancak ve ancak $X$ refleksif ise zayıf kompakt olduğunu gösterin.
:::

::: exercise exr:wtop-sequential {level=3}
@prop:wtop-sequential önermesini ispatlayın.

1. $d$'nin $\overline{B}_{X^*}$ üzerinde bir metrik olduğunu gösterin. $d(f, g) = 0 \Rightarrow f = g$ için $x_k$'lerin $\overline{B}_X$ içinde yoğun olduğunu kullanın.
2. Zayıf-yıldız topolojisiyle $\overline{B}_{X^*}$'dan $d$ metriğiyle $\overline{B}_{X^*}$'a birim dönüşümün sürekli olduğunu gösterin. @thm:tcpt-homeomorphism ile 1. maddeyi çıkarın.
3. @thm:cpt-sequential-equivalence ile 2. maddeyi çıkarın.
:::

::: exercise exr:wtop-minkowski {level=3}
1. $A$, $\mathbb{R}^n$'nin kompakt dışbükey bir alt kümesi olsun. $A$'nın, kapanış olmadan, $\operatorname{ext} A$'nın dışbükey örtüsü olduğunu $n$ üzerinde tümevarımla ispatlayın. $A$'nın bir $p$ sınır noktası için $q_j \to p$ olan $q_j \notin A$ noktaları alın ve her $q_j$'yi $A$'dan normu $1$ olan bir fonksiyonelle ayırın (@thm:hahn-separation-strict). Bu fonksiyonellerin bir alt dizisinin $\psi$ limitini alın. O zaman $\psi(p) = \max_A \psi$ olur ve $A_\psi = \{ a \in A : \psi(a) = \psi(p) \}$ bir hiperdüzlemin içindedir. Bir iç nokta için, ondan geçen bir doğru kullanın.
2. $\mathbb{R}^3$ içinde $A$, $(x - 1)^2 + y^2 = 1$, $z = 0$ çemberi ile $(0, 0, -1)$'den $(0, 0, 1)$'e giden doğru parçasının dışbükey örtüsü olsun. $\operatorname{ext} A$'nın kapalı olmadığını gösterin.
3. $A$, zayıf topolojiyle $X$ içinde ya da zayıf-yıldız topolojisiyle $X^*$ içinde kompakt dışbükey bir küme olsun. $F \subseteq A$ kapalı olsun ve $A$, $\operatorname{conv} F$'nin kapanışı olsun. Milman'ın karşıt teoremini ispatlayın: $\operatorname{ext} A \subseteq F$. $u \in \operatorname{ext} A \setminus F$ için, $0$'ın $u \notin F + V$ olan kapalı dışbükey bir $V$ komşuluğunu alın ve $F$'yi, $x_i \in F$ olmak üzere sonlu sayıda $x_i + V$ kümesiyle örtün. $A$'nın, $\operatorname{conv}(F \cap (x_i + V))$ kümelerinin kapanışları olan $A_i$ kompakt dışbükey kümelerinin dışbükey örtüsü olduğunu gösterin.
:::

::: exercise exr:wtop-not-metrizable {level=3}
$X$ sonsuz boyutlu bir normlu uzay olsun. $X$'in zayıf topolojisinin metriklenebilir olmadığını ispatlayın.

1. $f, f_1, \dots, f_n \in X^*$ olsun ve $f_i$'lerin çekirdeklerinin kesişimi üzerinde $f = 0$ olsun. $f$'nin, $f_i$'lerin bir doğrusal bileşimi olduğunu gösterin.
2. Bir metriğin zayıf topolojiyi verdiğini varsayın. $0$ çevresindeki $\frac1m$ yarıçaplı her yuvar bir $U(0; f_{m, 1}, \dots, f_{m, k_m}; \varepsilon_m)$ temel kümesi içerir. Her $f \in X^*$'ın, $f_{m, i}$'lerin bir doğrusal bileşimi olduğunu gösterin.
3. Demek ki $X^*$, sayılabilir çoklukta sonlu boyutlu alt uzayın birleşimidir. @prop:bop-dual-complete ve @thm:baire-category ile bunun yanlış olduğunu gösterin.
:::

::: exercise exr:wtop-alaoglu-1940 {level=4 source=alaoglu1940}
Alaoglu, @thm:wtop-alaoglu teoremini 1940'ta ispatladı. Onu, Tychonoff teoremi olmadan, ultrafiltrelerle yeniden ispatlayın.

1. $\mathcal{U}$, $\overline{B}_{X^*}$ üzerinde bir ultrafiltre ve $x \in X$ olsun. @prop:fil-image-ultrafilter ve @thm:fil-compact-ultrafilters ile, $\mathcal{U}$'nun $h \mapsto h(x)$ altındaki görüntüsünün $[-\lVert x \rVert, \lVert x \rVert]$ aralığının tek bir noktasına yakınsadığını gösterin. Bu noktaya $f(x)$ deyin.
2. $f$'nin doğrusal olduğunu ve $\lVert f \rVert \le 1$ olduğunu gösterin. $\varepsilon > 0$ için, $z = x$, $y$ ve $x + y$ için $|g(z) - f(z)| < \varepsilon$ olan bir $g \in \overline{B}_{X^*}$ bulun.
3. $\mathcal{U}$'nun zayıf-yıldız topolojisinde $f$'ye yakınsadığını gösterin ve @thm:wtop-alaoglu teoremini çıkarın.
:::

::: exercise exr:wtop-de-branges-1959 {level=4 source=debranges1959}
De Branges'ın yöntemi, noktaları ayırmayan bir cebirin kapanışını bulur. $K$ kompakt bir Hausdorff uzayı olsun, $\mathcal{A}$, $C(K)$'nin sabitleri içeren bir alt cebiri olsun ve $u \in C(K)$, her $h \in \mathcal{A}$ için $h(s) = h(t)$ olan bütün $s, t$ için $u(s) = u(t)$ koşulunu sağlasın.

1. $W$, @thm:wtop-de-branges ispatındaki küme olsun ve $\mu$, $W$'nin $0$'dan farklı bir uç noktası olsun. $|\mu|$'nün, üzerinde her $h \in \mathcal{A}$'nın sabit olduğu bir $P$ kümesi üzerinde yaşadığını gösterin ve $\int u \, d\mu = 0$ olduğunu çıkarın.
2. @thm:wtop-krein-milman ile, her $\nu \in W$ için $\int u \, d\nu = 0$ olduğunu gösterin.
3. $u$'nun $\mathcal{A}$'nın kapanışında olduğunu çıkarın ve $\mathcal{A}$'nın kapanışını betimleyin. Bunun @thm:wtop-de-branges teoremini yeniden verdiğini gösterin.
:::

::: exercise exr:wtop-empirical-compute {level=2 compute=true}
@alg:wtop-empirical algoritmasını $x_0 = 0$ ile kullanın.

1. $\theta = \sqrt2$ için $c_1, \dots, c_5$ değerlerini $n = 10^2$, $10^3$ ve $10^4$ için hesaplayın ve onları @eq:wtop-geometric sınırıyla karşılaştırın.
2. Aynı sınır $\sin(2 \pi k x)$ ile yapılan toplamlar için de geçerlidir. Çember üzerindeki trigonometrik polinomlar için @thm:sw-stone-weierstrass ile, ampirik ölçülerin her zayıf-yıldız limitinin Lebesgue ölçüsü olduğunu çıkarın.
3. $\theta = \frac25$ ve $n = 10^3$ için $c_1, \dots, c_5$ değerlerini hesaplayın. Bu durumda ampirik ölçülerin zayıf-yıldız limitini bulun.
:::

::: exercise exr:wtop-lean {level=2 lean=true}
Mathlib ile Lean'de `E` gerçek bir normlu uzay olsun. Dualin kapalı birim yuvarının, @thm:wtop-alaoglu teoremindeki gibi, zayıf-yıldız topolojisinde kompakt olduğunu ispatlayın. `WeakDual.isCompact_closedBall (𝕜 := ℝ) 0 1` kullanın.
:::

::: lean exr:wtop-lean
:::
