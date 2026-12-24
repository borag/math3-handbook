---
title: Doğrultulabilir kümeler üzerinde alan ve koalan
source: content/N20-geometric-measure-theory/04-rectifiable-sets/04-rcfb-area.md
source_hash: "6177c97a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 3.3 ve 3.6, $\mathbb{R}^m$'nin alt kümeleri üzerinde integral alır. Şimdi tanım kümesi doğrultulabilir bir kümedir. Bir yüzey üzerinde türev yalnızca teğet düzlemin yönlerinde anlamlıdır ve burada da aynısı yeterlidir.

## Teğetsel türev

$E \subset \mathbb{R}^n$, kompakt kümeler üzerinde sonlu ölçülü, $m$-doğrultulabilir bir küme ve $f \colon \mathbb{R}^n \to \mathbb{R}^k$ Lipschitz olsun. Yalnızca $E$ üzerinde verilen bir Lipschitz dönüşümü, @thm:lipf-kirszbraun gereğince $\mathbb{R}^n$'ye genişler.

::: lemma lem:rcfb-tangential (Teğetsel türev)
$\mathcal{H}^m$-hemen her $x \in E$ noktasında $f$'nin $x + T_xE$ afin düzlemine kısıtlaması $x$'te türevlenebilirdir. $g = g_i$, @lem:rcfb-pieces içindeki bir grafik dönüşümü ise bu türev şunu sağlar:
$$ D(f \circ g)(u) = d^E f(g(u)) \circ Dg(u) \qquad \text{hemen her nokta için: } u \in g^{-1}(E) . $$ {#eq:rcfb-chain}
$E$ üzerinde eşit olan iki Lipschitz dönüşümü, hemen her $x \in E$ noktasında aynı türeve sahiptir.
:::

Burada $d^E f(x) \colon T_xE \to \mathbb{R}^k$ bu türevi, yani $f$'nin $x$'teki *teğetsel türevini* gösterir. Onun Jacobi determinantı $J^E f(x) = J_{d^E f(x)}$, @def:arco-jacobian içindeki determinanttır ve $T_xE$'nin bir ortonormal tabanıyla hesaplanır.

::: proof
$G$ grafik, $g$ de onun grafik dönüşümü olsun. $f \circ g$ dönüşümü Lipschitz'dir, bu yüzden @thm:lipf-rademacher gereğince hemen her $u$'da türevlenebilirdir. $g$ dönüşümü sıfır ölçülü kümeleri sıfır ölçülü kümelere gönderir. Tersinin Lipschitz sabiti $1$'dir, bu yüzden o da sıfır ölçülü kümeleri sıfır ölçülü kümelere gönderir. Böylece hemen her $x = g(u) \in E \cap G$ noktasında bu türev vardır ve $T_xE = T_xG$ olur. $w \in \mathbb{R}^m$ için $v = Dg(u)w \in T_xG$ olsun. $g(u + w) = x + v + o(|w|)$ ve $f$ Lipschitz olduğundan şunu elde ederiz:
$$ f(x + v) = f(g(u + w)) + o(|w|) = f(x) + D(f \circ g)(u) w + o(|w|) . $$
$v$ ile $w$'nin normları karşılaştırılabilirdir. Böylece $f$, $x$'te $x + T_xG$ boyunca türevlenebilirdir ve @eq:rcfb-chain geçerlidir. Son iddia için $h$ iki dönüşümün farkı olsun. O zaman $g^{-1}(E)$ üzerinde $h \circ g = 0$ olur ve bu kümenin hemen her noktasında $D(h \circ g) = 0$ olur (@exr:lipf-level).
:::

$f$'nin tam türevi $E$'nin hiçbir noktasında var olmayabilir: $x_2 = 0$ ekseni üzerinde $|x_2|$ fonksiyonunu alın. Teğetsel türev bu fonksiyonun köşesini görmez.

::: theorem thm:rcfb-area (Doğrultulabilir kümeler üzerinde alan formülü)
$E \subset \mathbb{R}^n$, kompakt kümeler üzerinde sonlu ölçülü, $m$-doğrultulabilir bir küme olsun; $f \colon \mathbb{R}^n \to \mathbb{R}^N$ Lipschitz ve $N \ge m$ olsun; $h \ge 0$ da $E$ üzerinde ölçülebilir bir fonksiyon olsun. O zaman şu eşitlik geçerlidir:
$$ \int_E h \, J^E f \, d\mathcal{H}^m = \int_{\mathbb{R}^N} \sum_{x \in E, \, f(x) = y} h(x) \, d\mathcal{H}^m(y) . $$ {#eq:rcfb-area}
$h = 1$ için sağdaki integralin içindeki fonksiyon, $E$'nin $f$ tarafından $y$'ye gönderilen noktalarının sayısıdır.
:::

::: proof
@lem:rcfb-pieces içindeki $K_i$ parçalarını $\varepsilon = 1$ ile alalım ve $A_i = g_i^{-1}(K_i)$ olsun. Sıfır ölçülü bir $Z \subset E$ kümesi sol tarafa hiçbir şey eklemez. Sağ tarafa da hiçbir şey eklemez, çünkü $f(Z)$ sıfır ölçülü bir kümedir. Bu yüzden formülü her $K_i$ için ispatlamak ve toplamak yeterlidir. $g_i$, $A_i$, $K_i$ yerine $g$, $A$, $K$ yazarız. @thm:lipf-kirszbraun gereğince $g$'yi $\mathbb{R}^m$ üzerinde bir Lipschitz dönüşümüne genişletiriz; bu, $A$'nın yakınında hiçbir şeyi değiştirmez.

@eq:rcfb-chain içindeki doğrusal dönüşümlerin Jacobi determinantları $J(f \circ g)(u) = J^E f(g(u)) \, Jg(u)$ eşitliğini sağlar, çünkü $Dg(u)$, $T_xE$ üzerine bir izomorfizmadır. $g$ dönüşümü birebirdir. Böylece @cor:arco-change, önce $g$ için, sonra $f \circ g$ için, şunu verir:
$$ \int_K h \, J^E f \, d\mathcal{H}^m = \int_A h(g(u)) \, J(f \circ g)(u) \, du = \int_{\mathbb{R}^N} \sum_{u \in A, \, f(g(u)) = y} h(g(u)) \, d\mathcal{H}^m(y) . $$
Son toplam, $f(x) = y$ olan $x = g(u) \in K$ noktaları üzerinden alınır.
:::

::: example ex:rcfb-shadow (Doğrultulabilir bir kümenin gölgesi)
$E \subset \mathbb{R}^2$, $0 < \mathcal{H}^1(E) < \infty$ koşulunu sağlayan $1$-doğrultulabilir bir küme ve $p_\theta(x) = x \cdot (\cos \theta, \sin \theta)$ olsun. $T_xE$'nin açısı $\alpha(x)$ ise $J^E p_\theta(x) = |\cos(\theta - \alpha(x))|$ olur. $p_\theta(E)$ izdüşümü sıfır ölçülü bir küme ise @eq:rcfb-area eşitliğinin sağ tarafı $0$'dır. Bu yüzden hemen her $x \in E$ noktasında $T_xE$, $\theta$ yönüne ortogonaldir. Bu, iki farklı yön için geçerli olamaz. Dolayısıyla en çok bir istisna dışında bütün $\theta \in [0, \pi)$ değerleri için $p_\theta(E)$'nin uzunluğu pozitiftir.
:::

## Dilimler

::: theorem thm:rcfb-coarea (Doğrultulabilir kümeler üzerinde koalan formülü)
$E \subset \mathbb{R}^n$, kompakt kümeler üzerinde sonlu ölçülü, $m$-doğrultulabilir bir küme olsun; $1 \le k \le m$ olsun ve $f \colon \mathbb{R}^n \to \mathbb{R}^k$ Lipschitz olsun. O zaman $E$ üzerindeki her ölçülebilir $h \ge 0$ için şu eşitlik geçerlidir:
$$ \int_E h \, J^E f \, d\mathcal{H}^m = \int_{\mathbb{R}^k} \Big( \int_{E \cap f^{-1}(y)} h \, d\mathcal{H}^{m-k} \Big) dy . $$ {#eq:rcfb-coarea}
$k < m$ olsun. O zaman hemen her $y \in \mathbb{R}^k$ için $E_y = E \cap f^{-1}(y)$ dilimi, kompakt kümeler üzerinde sonlu ölçülü, $(m - k)$-doğrultulabilir bir kümedir ve $\mathcal{H}^{m-k}$-hemen her $x \in E_y$ noktasında $T_xE_y = \ker d^E f(x)$ olur.
:::

::: proof
*Sıfır ölçülü kümeler.* $\mathcal{H}^m(Z) = 0$ ise Eilenberg eşitsizliği (@thm:arco-eilenberg) gereğince hemen her $y$ için $\mathcal{H}^{m-k}(Z \cap f^{-1}(y)) = 0$ olur.

*$h = 1$ için formül.* $\varepsilon > 0$ sayısını sabit tutalım ve @lem:rcfb-pieces içindeki parçaları alalım. $A_i = g_i^{-1}(K_i)$ olsun. Önceki gibi, $g_i$'yi $A_i$'nin yakınında değiştirmeden $\mathbb{R}^m$ üzerinde bir Lipschitz dönüşümüne genişletiriz. $\Phi_i = f \circ g_i$ olsun ve şunları tanımlayalım:
$$ a_\varepsilon(y) = \sum_i \mathcal{H}^{m-k} \big( A_i \cap \Phi_i^{-1}(y) \big) , \qquad b(y) = \mathcal{H}^{m-k} \big( E \cap f^{-1}(y) \big) . $$
Koalan formülü (@thm:arco-coarea), $a_\varepsilon$'un ölçülebilir olduğunu ve $\int a_\varepsilon \, dy = \sum_i \int_{A_i} J\Phi_i \, du$ eşitliğini söyler. $q = \sqrt{1 + \varepsilon^2}$ olsun. $q$'nun kuvvetleri farkıyla karşılaştırma yaparız.

- @eq:rcfb-graph-map ve @prop:haus-lipschitz gereğince hemen her $y$'de $a_\varepsilon \le b \le q^{m-k} a_\varepsilon$ olur.
- $x = g_i(u)$ olmak üzere $L = d^E f(x)$ ve $S = Dg_i(u)$ olsun. O zaman $J_{LS}^2 = \det(L S S^{\mathsf T} L^{\mathsf T})$ olur. $S S^{\mathsf T}$'nin $T_xE$ üzerindeki özdeğerleri $1$ ile $q^2$ arasındadır. Bu yüzden $J_L \le J_{LS} \le q^k J_L$ olur.
- Aynı şekilde $1 \le Jg_i \le q^m$ olur ve bu yüzden $\mathcal{H}^m \llcorner K_i$ ile $A_i$ üzerindeki Lebesgue ölçüsünün $g_i$ altındaki görüntüsü arasındaki fark en çok $q^m$ çarpanı kadardır.

Bunlar birlikte, $\int a_\varepsilon \, dy$ integralinin $q^{-m} \int_E J^E f \, d\mathcal{H}^m$ ile $q^k \int_E J^E f \, d\mathcal{H}^m$ arasında olduğunu verir. $\varepsilon = \frac1j \to 0$ için ilk satır, $b$'nin, ölçülebilir fonksiyonların hemen her yerdeki limiti olduğunu gösterir, bu yüzden $b$ ölçülebilirdir. Bu satır ayrıca $\int b \, dy = \int_E J^E f \, d\mathcal{H}^m$ eşitliğini verir.

*Genel $h$.* Bunu $E$'nin ölçülebilir alt kümelerine uygulayalım; @cor:rcfb-locality gereğince bunların teğet düzlemleri aynıdır. Bu, bir gösterge fonksiyonu durumudur. Toplamlar ve artan limitler bütün $h \ge 0$ fonksiyonlarını verir.

*Dilimler.* $k < m$ olsun. $R = 1, 2, \dots$ olmak üzere $E \cap B(0, R)$ için formülün sol tarafı sonludur. Bu yüzden hemen her $y$ için dilim, kompakt kümeler üzerinde sonlu ölçülüdür.

$E \setminus \bigcup_i K_i$ kümesi sıfır ölçülüdür ve hemen hemen bütün dilimleri de öyledir. Bu yüzden $i$'yi sabit tutarız ve $g_i$, $A_i$, $K_i$ ve $U_i$ yerine $g$, $A$, $K$ ve $U$ yazarız. $\Phi \colon \mathbb{R}^m \to \mathbb{R}^k$, $U$ üzerinde $\Phi = f \circ g$ olan bir Lipschitz dönüşümü olsun (@thm:lipf-kirszbraun). @thm:lipf-lusin gereğince $C^1$ sınıfından öyle $\Phi_j$ dönüşümleri vardır ki $\mathbb{R}^m$'nin hemen her noktası $\{\Phi = \Phi_j, \, D\Phi = D\Phi_j\}$ kümelerinden birinde bulunur. $A$'nın üç alt kümesini dışarıda bırakırız:

- diğer noktaların oluşturduğu sıfır ölçülü küme;
- @eq:rcfb-chain eşitliğinin geçerli olmadığı sıfır ölçülü küme;
- $Z = A \cap \{J\Phi = 0\}$ kümesi.

@thm:arco-eilenberg gereğince, sıfır ölçülü kümelerin hemen hemen bütün dilimleri sıfır ölçülüdür. Aynısı $Z$ için de doğrudur, çünkü $\int \mathcal{H}^{m-k}(Z \cap \Phi^{-1}(y)) \, dy = \int_Z J\Phi \, du = 0$ olur. $A \cap \Phi^{-1}(y)$'nin diğer bütün noktaları şu kümelerden birinde bulunur:
$$ N_j = \{ u \in U : \Phi_j(u) = y, \ J\Phi_j(u) \ne 0 \} . $$
Kapalı fonksiyon teoremi (@thm:bder-implicit-function) gereğince $N_j$, teğet uzayı $\ker D\Phi_j(u)$ olan, $C^1$ sınıfından ve $m - k$ boyutlu bir altmanifolddur. $g$ dönüşümü $C^1$ sınıfındandır, $Dg(u)$ birebirdir ve $g^{-1}$ Lipschitz'dir. Bu yüzden $g(N_j)$ de $C^1$ sınıfından bir altmanifolddur ve $x = g(u)$ noktasındaki teğet uzayı $Dg(u) \ker D\Phi_j(u)$ olur. $g$ dönüşümü, $m - k$ boyutunda sıfır ölçülü kümeleri sıfır ölçülü kümelere gönderir. Böylece hemen her $y$ için $g(N_j)$ kümeleri $K \cap f^{-1}(y)$'nin hemen hemen tamamını örter. @thm:rcfb-c1 gereğince dilim doğrultulabilirdir.

*Dilimlerin teğet düzlemleri.* $u$, dışarıda bırakmadığımız noktalardan biri olsun ve $D\Phi(u) = D\Phi_j(u)$ olsun. @eq:rcfb-chain gereğince $D\Phi(u) = d^E f(x) \circ Dg(u)$ olur ve $Dg(u)$, $T_xE$ üzerine bir izomorfizmadır. Bu yüzden $Dg(u) \ker D\Phi(u) = \ker d^E f(x)$ olur. Bu, $g(N_j)$'nin $x$'teki teğet uzayıdır. @thm:rcfb-tangent teoreminin 2. maddesi gereğince bu, böyle hemen her noktada dilimin yaklaşık teğet düzlemidir.
:::

$k = m$ için dilimler, hemen her $y$ için, her kompakt kümede sonludur ve teorem alan formülüyle uyuşur. @fig:rcfb-coarea, bir fonksiyonun düzeyleriyle kesilen bir yüzeyi gösterir.

::: example ex:rcfb-sphere-height (Küre ve yüksekliği)
$E \subset \mathbb{R}^3$ birim küre ve $f(x) = x_3$ olsun. Teğetsel türev, $e_3$'ün teğet düzleme izdüşümüdür, bu yüzden $J^E f(x) = \sqrt{1 - x_3^2}$ olur. $t$ yüksekliğindeki dilim, uzunluğu $2\pi \sqrt{1 - t^2}$ olan bir çemberdir. Teorem şunu verir:
$$ \int_E \sqrt{1 - x_3^2} \, d\mathcal{H}^2 = \int_{-1}^1 2\pi \sqrt{1 - t^2} \, dt = \pi^2 . $$
$h = (1 - x_3^2)^{-1/2}$ ile sol taraf kürenin alanı olur, sağ taraf ise $\int_{-1}^1 2\pi \, dt = 4\pi$'dir. Bu, Arşimet'in kuşakların alanları hakkındaki teoremidir.
:::

::: figure fig:rcfb-coarea {fig=n20-rcfb-coarea width=0.9}
(a) Yüksekliğinin düzeyleriyle birlikte bir yüzey. (b) Birim küre için $t$ yüksekliğindeki düzeyin uzunluğu. Bu eğrinin altındaki alan, $J^E f$'nin küre üzerindeki integralidir ve $\pi^2$'dir.
:::

## Açık bir küme içindeki kümeler

Sonraki bölümler açık bir $\Omega \subset \mathbb{R}^n$ kümesinde çalışır. $E \subset \Omega$, $\Omega$'nın her kompakt alt kümesi üzerinde sonlu ölçülü, $m$-doğrultulabilir bir küme olsun; $f$ de $\Omega$ üzerinde, $\Omega$'nın her kompakt alt kümesi üzerinde Lipschitz olan bir dönüşüm olsun. O zaman @thm:rcfb-tangent, @lem:rcfb-tangential, @thm:rcfb-area ve @thm:rcfb-coarea, $E$ ve $f$ için geçerlidir; dilimlerin ölçüsü $\Omega$'nın kompakt alt kümeleri üzerinde sonludur.

Gerçekten $\Omega$, kapanışları $\Omega$ içinde olan sayılabilir çoklukta $B_1, B_2, \dots$ açık yuvarının birleşimidir. $E \cap B_j$ kümesinin ölçüsü sonludur ve @thm:lipf-kirszbraun gereğince $\mathbb{R}^n$ üzerinde, $B_j$ üzerinde $f_j = f$ olan bir $f_j$ Lipschitz dönüşümü vardır. $x \in B_j$ için $E$'nin $x$'teki teğet düzlemi ve teğetsel türev yalnızca $E \cap B_j$ ve $f_j$'ye bağlıdır. Bu yüzden ilk iki sonuç her yuvarda geçerlidir. Formüller için, @cor:rcfb-locality gereğince aynı teğet düzlemlere sahip olan ayrık $E \cap B_j \setminus (B_1 \cup \dots \cup B_{j-1})$ parçalarını kullanın ve toplayın. $B_j$ içindeki dilim, $E \cap B_j$'nin $f_j$ ile elde edilen bir dilimidir. $\Omega$'nın kompakt bir alt kümesi sonlu sayıda yuvarın içinde kalır.

Aynı şekilde, sonraki kısımdaki @thm:rcfb-measure, $\Omega$ üzerindeki bir $\mu$ Radon ölçüsü için geçerlidir: onu $\mu \llcorner B_j$ ölçülerine uygulayın ve $E$, onun verdiği kümelerin her birinin $B_j$ ile kesişiminin birleşimi olsun. Örtüşmelerde fonksiyonlar hemen her yerde aynıdır, çünkü her ikisi de $\Theta^m(\mu, x)$'e eşittir.

::: check chk:rcfb-area
1. $E$, düzlemde açısı $\alpha$ olan bir doğru parçası ve $f(x, y) = x$ olsun. $J^E f$ nedir?
2. @ex:rcfb-sphere-height içinde hangi noktalarda $J^E f = 0$ olur?
3. Koalan formülünün ispatı neden $\varepsilon \to 0$ limitine ihtiyaç duyar da alan formülünün ispatı duymaz?
:::
