---
title: Regüler yüzeyler
source: content/G3-curves-and-surfaces/03-regular-surfaces/01-rsf-definition.md
source_hash: "0aefafa6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2 bir seferde tek bir parametrize yama ile çalıştı. Küre tek bir yama değildir. Düzlemin bir açık kümesinden bütün küreye giden bir dönüşüm homeomorfizma olamaz, çünkü küre kompakttır, açık küme ise değildir. Bu yüzden bir yüzeyi, her biri bir parçayı örten birçok yama ile tanımlarız ve parçaların birbirine uymasını isteriz. Bu kısım tanımı verir ve onu küre üzerinde üç yolla kontrol eder.

Bölüm boyunca [pürüzsüz]{.idx}, $C^\infty$ sınıfından demektir. Sonuçların çoğu aynı ispatlarla $C^3$ sınıfı için de geçerlidir ve sonraki bölümler bir parametrizasyonun en çok üçüncü türevlerine ihtiyaç duyar. do Carmo gibi biz de bir parametrizasyon için $\mathbf{x}$, kısmi türevleri için $\mathbf{x}_u$, $\mathbf{x}_v$ yazarız. $\mathbf{N}$ harfi yüzeyin birim normalidir. Bu bölümde bir eğrinin asal normaliyle bir ilgisi yoktur.

## Bir yüzeyin açık kümeleri

$S \subseteq \mathbb{R}^3$ olsun. $\mathbb{R}^3$'ün bir [[open-set|açık kümesi]] $V$ için $A = V \cap S$ ise $A \subseteq S$ kümesi [$S$'de açık]{.idx} olur. $A \subseteq \mathbb{R}^3$ kümesi üzerinde tanımlı bir $\mathbf{f} \colon A \to \mathbb{R}^k$ dönüşümü, her $\varepsilon > 0$ için, $\lVert \mathbf{q} - \mathbf{p} \rVert < \delta$ olan bütün $\mathbf{q} \in A$ noktalarında $\lVert \mathbf{f}(\mathbf{q}) - \mathbf{f}(\mathbf{p}) \rVert < \varepsilon$ olacak biçimde bir $\delta > 0$ varsa $\mathbf{p} \in A$ noktasında süreklidir; @def:continuous-rn içindeki gibi. Yalnızca $A$'nın noktaları sayılır. Öklid uzaylarının kümeleri arasında bir $\mathbf{f} \colon A \to B$ birebir örten dönüşümü, $\mathbf{f}$ ve $\mathbf{f}^{-1}$ sürekliyse bir [homeomorfizma]{.idx}dır.

## Tanım

::: definition def:rsf-regular-surface (Regüler yüzey)
Her $\mathbf{p} \in S$ için, $\mathbb{R}^3$'ün $\mathbf{p} \in V$ olan bir $V$ açık kümesi, $\mathbb{R}^2$'nin bir $U$ açık kümesi ve $V \cap S$ üzerine giden, aşağıdaki üç koşulu sağlayan bir $\mathbf{x} \colon U \to V \cap S$ dönüşümü varsa $S \subseteq \mathbb{R}^3$ kümesine **regüler yüzey** (regular surface) denir:

1. $\mathbf{x}$, $U$'dan $\mathbb{R}^3$'e bir dönüşüm olarak pürüzsüzdür;
2. $\mathbf{x}$, $U$'dan $V \cap S$ üzerine bir homeomorfizmadır;
3. her $\mathbf{q} \in U$ için $d\mathbf{x}_{\mathbf{q}} \colon \mathbb{R}^2 \to \mathbb{R}^3$ diferansiyeli birebirdir.
:::

::: lean def:rsf-regular-surface
:::

::: definition def:rsf-parametrization (Parametrizasyon ve koordinatlar)
@def:rsf-regular-surface içindeki gibi bir $\mathbf{x}$ dönüşümüne $S$'nin bir **yüzey parametrizasyonu** (surface parametrization) denir. Buna **koordinat haritası** (coordinate chart) da denir. $\mathbf{x}(U) = V \cap S$ açık kümesi bir [koordinat komşuluğu]{.idx}dur ve $(u, v) = \mathbf{x}^{-1}(\mathbf{p})$, $\mathbf{p}$ noktasının koordinatlarıdır. Sabit bir $v_0$ için $u \mapsto \mathbf{x}(u, v_0)$ eğrisi bir [koordinat eğrisi]{.idx}dir, $v \mapsto \mathbf{x}(u_0, v)$ eğrisi de öyledir.
:::

::: lean def:rsf-parametrization
:::

@fig:rsf-opening içindeki resim bir simit üzerindeki bir koordinat komşuluğunu gösterir. $d\mathbf{x}_{\mathbf{q}}$'nun matrisi, sütunları $\mathbf{x}_u$ ve $\mathbf{x}_v$ olan $3 \times 2$ boyutlu [[jacobian-matrix|Jacobi matrisi]]dir. Bu matris, ancak ve ancak sütunlar doğrusal bağımsızsa, yani $\mathbf{x}_u \times \mathbf{x}_v \ne \mathbf{0}$ ise birebirdir. Demek ki koşul 3, $\mathbf{x}$'in N2 anlamında bir [[regular-surface-patch|regüler yüzey yaması]] olduğunu söyler: @def:normal-vector içindeki $\mathbf{x}_u \times \mathbf{x}_v$ normali hiçbir yerde $\mathbf{0}$ olmaz.

Her koşulun bir görevi vardır. Koşul 1, $S$ üzerinde analiz yapmamızı sağlar. Koşul 3 her noktaya, $\mathbf{x}_u$ ve $\mathbf{x}_v$ ile gerilen bir teğet düzlem verir. Koşul 2 daha az göze çarpar. $\mathbf{x}$'i birebir yapar ve kendi kendine yeniden yaklaşan bir yamayı yasaklar. $(0, 2\pi) \times \mathbb{R}$ üzerindeki $(\sin 2u, \sin u, v)$ dönüşümü pürüzsüz, birebir ve regülerdir ve görüntüsü, sekiz rakamı biçimindeki bir eğri üzerine kurulan bir silindirdir. Ters dönüşümü, $u = \pi$ olan $(0, 0, v)$ noktalarında sürekli değildir, çünkü görüntünün bu noktalara yakın noktaları arasında $u$ değeri $0$'a ya da $2\pi$'ye yakın olanlar da vardır. @sec:rsf-change-of-parameters kısmında koşul 2, bir haritadan ötekine geçişi pürüzsüz yapar.

Koşul 2 için bir test gerekir. Sonraki lemma en sık kullandığımız testi verir.

::: lemma lem:rsf-continuous-inverse (Sürekli bir dönüşümden sürekli bir ters)
$U \subseteq \mathbb{R}^2$ açık olsun ve $\mathbf{x} \colon U \to \mathbb{R}^3$ sürekli ve birebir olsun. $\mathbb{R}^3$'ün $\mathbf{x}(U) \subseteq W$ olan bir $W$ açık kümesi ve her $\mathbf{q} \in U$ için $\mathbf{g}(\mathbf{x}(\mathbf{q})) = \mathbf{q}$ olan sürekli bir $\mathbf{g} \colon W \to \mathbb{R}^2$ dönüşümü olsun. O zaman $\mathbf{x}^{-1} \colon \mathbf{x}(U) \to U$ süreklidir.
:::

::: proof
$\mathbf{p} \in \mathbf{x}(U)$ için $\mathbf{x}^{-1}(\mathbf{p}) = \mathbf{g}(\mathbf{p})$ olur. Yani $\mathbf{x}^{-1}$, $\mathbf{g}$'nin $\mathbf{x}(U)$ üzerine kısıtlamasıdır ve sürekli bir dönüşümün kısıtlaması süreklidir.
:::

::: lean lem:rsf-continuous-inverse
:::

## Grafiklerle küre

$S^2 = \{ (x, y, z) : x^2 + y^2 + z^2 = 1 \}$ birim küre, $D = \{ (u, v) : u^2 + v^2 < 1 \}$ açık birim disk olsun. Şunu ele alın:
$$ \mathbf{x}_1(u, v) = \big( u, v, \sqrt{1 - u^2 - v^2} \big) , \qquad (u, v) \in D . $$ {#eq:rsf-hemisphere}
Görüntüsü, açık üst yarım küre $\{ z > 0 \} \cap S^2$'dir ve $\{ z > 0 \}$, $\mathbb{R}^3$'te açıktır. Karekök $1 - u^2 - v^2 > 0$ olan yerde pürüzsüzdür, bu yüzden koşul 1 sağlanır. $\mathbf{g}(x, y, z) = (x, y)$ dönüşümü $W = \{ z > 0 \}$ üzerinde süreklidir ve $\mathbf{x}_1$'i geri alır, bu yüzden @lem:rsf-continuous-inverse gereğince koşul 2 sağlanır. $\mathbf{x}_u = (1, 0, *)$ ve $\mathbf{x}_v = (0, 1, *)$ kısmi türevleri doğrusal bağımsızdır, bu yüzden koşul 3 sağlanır.

Aynı biçimde, $z < 0$ olan alt yarım küre $(u, v, -\sqrt{1 - u^2 - v^2})$ dönüşümünün görüntüsüdür. $x > 0$, $x < 0$, $y > 0$, $y < 0$ yarım küreleri de öteki iki koordinat düzlemi üzerindeki grafiklerdir. $S^2$'nin bir noktasının $0$ olmayan bir koordinatı vardır, bu yüzden nokta altı yarım küreden birinde bulunur. Böylece $S^2$, altı haritayla örtülen bir regüler yüzeydir (@fig:rsf-sphere-charts).

::: figure fig:rsf-sphere-charts {fig=g3-rsf-sphere-charts width=1.0}
Birim küreyi örten altı yarım kürenin üçü. Her biri bir koordinat düzlemindeki açık birim disk üzerinde bir fonksiyonun grafiğidir: $z > 0$, $x > 0$ ve $y > 0$. Öteki üçü bunların ayna görüntüleridir.
:::

## Küresel koordinatlar

Coğrafyacılar enlem ve boylam kullanır. Şu dönüşümü ele alın:
$$ \mathbf{x}(\theta, \varphi) = (\cos\varphi\cos\theta, \ \cos\varphi\sin\theta, \ \sin\varphi) , \qquad U = \{ 0 < \theta < 2\pi, \ -\pi/2 < \varphi < \pi/2 \} , $$ {#eq:rsf-spherical}
burada $\theta$ boylam, $\varphi$ enlemdir. O zaman $\mathbf{x}_\theta \times \mathbf{x}_\varphi = \cos\varphi\,\mathbf{x}$ olur ve bunun uzunluğu $U$ üzerinde $\cos\varphi > 0$'dır. Görüntü, küreden, kuzey kutbundan güney kutbuna giden kapalı yarım çember $C = \{ (x, 0, z) \in S^2 : x \ge 0 \}$ çıkarılarak elde edilir. Bu küme $S^2$'de açıktır, çünkü $C$, $\mathbb{R}^3$'te kapalıdır.

Ters dönüşüm süreklidir. Enlem $\varphi = \arcsin z$'dir. Boylam için, $C$ dışındaki bir noktada $\rho > 0$ olmak üzere $(x, y) = \rho(\cos\theta, \sin\theta)$ yazılır ve $\theta \in (0, 2\pi)$, kesiği pozitif $x$ ekseni boyunca olan açıdır:
$$ \theta = \pi + 2\arctan\frac{y}{x - \rho} , \qquad \rho = \sqrt{x^2 + y^2} . $$
$-(x, y)$ noktasının açısı $\theta - \pi \in (-\pi, \pi)$'dir ve bu formül onun için yarım açı formülüdür. $x - \rho$ paydası ancak ve ancak nokta $\{ y = 0, \ x \ge 0 \}$ yarı düzleminin dışındaysa negatiftir, bu yüzden formül, $\mathbb{R}^3$'ün $x - \rho < 0$ olan açık kümesinde süreklidir. Böylece @lem:rsf-continuous-inverse uygulanır. Kesiği öbür tarafa koyan, aynı biçimli ikinci bir harita $C$'yi kutuplar dışında örter ve bir yarım küre haritası kutupları örter. Kutuplar bütün meridyenlerin buluştuğu yerlerdir. Bu biçimdeki hiçbir harita kutupları içermez, çünkü orada $\cos\varphi = 0$'dır.

## Stereografik haritalar

$\mathbf{n} = (0, 0, 1)$ kuzey kutbundan yapılan stereografik izdüşüm, $S^2$'nin $\mathbf{p} = (x, y, z) \ne \mathbf{n}$ noktasını, $\mathbf{n}$ ve $\mathbf{p}$ üzerinden geçen doğrunun $z = 0$ düzlemiyle kesiştiği noktaya gönderir (@fig:rsf-stereographic). Doğru $\mathbf{n} + t(\mathbf{p} - \mathbf{n})$'dir ve üçüncü koordinatı $t = 1/(1 - z)$ için $0$ olur. Böylece
$$ \pi_{\mathbf{n}}(x, y, z) = \Big( \frac{x}{1 - z}, \ \frac{y}{1 - z} \Big) . $$ {#eq:rsf-stereo}

::: proposition prop:rsf-stereographic (Stereografik haritalar) {lean="none: Lean shows only that the map is a bijection from the plane onto the sphere without the north pole, with the projection as its inverse, not that it is a parametrization, nor the formulas for x_u and x_v, nor the second chart and the cover"}
$$ \mathbf{x}(u, v) = \frac{1}{u^2 + v^2 + 1} \big( 2u, \ 2v, \ u^2 + v^2 - 1 \big) , \qquad (u, v) \in \mathbb{R}^2 , $$ {#eq:rsf-stereo-inverse}
dönüşümü, görüntüsü $S^2 \setminus \{ \mathbf{n} \}$ olan bir $S^2$ parametrizasyonudur ve tersi $\pi_{\mathbf{n}}$'dir. $r^2 = u^2 + v^2$ ile şu eşitlikler sağlanır:
$$ \mathbf{x}_u \cdot \mathbf{x}_v = 0 , \qquad \lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = \frac{2}{1 + r^2} . $$ {#eq:rsf-stereo-metric}
Üçüncü koordinatın işareti değiştirilmiş aynı formül, görüntüsü $S^2 \setminus \{ -\mathbf{n} \}$ olan bir parametrizasyondur. Bu iki harita $S^2$'yi örter.
:::

::: proof
Üç koordinatın karelerinin toplamı $\big( 4r^2 + (r^2 - 1)^2 \big)/(r^2 + 1)^2 = 1$'dir, yani $\mathbf{x}(u, v) \in S^2$. Üçüncü koordinat $1$'den küçüktür, yani $\mathbf{x}(u, v) \ne \mathbf{n}$. $1 - z = 2/(r^2 + 1)$ olduğundan $\pi_{\mathbf{n}}(\mathbf{x}(u, v)) = (u, v)$ elde ederiz. Tersine, $\mathbf{p} \in S^2 \setminus \{\mathbf{n}\}$ için $\mathbf{x}(\pi_{\mathbf{n}}(\mathbf{p}))$ noktası hem $\mathbf{n}$ ile $\mathbf{p}$ üzerinden geçen doğru üzerindedir hem de $S^2$ üzerindedir. Bu doğru $S^2$ ile yalnızca $\mathbf{n}$ ve $\mathbf{p}$ noktalarında kesişir, bu yüzden $\mathbf{x}(\pi_{\mathbf{n}}(\mathbf{p})) = \mathbf{p}$ olur. Demek ki $\mathbf{x}$, $S^2$'de açık olan $S^2 \setminus \{\mathbf{n}\}$ kümesi üzerine tersi $\pi_{\mathbf{n}}$ olan birebir örten bir dönüşümdür. @eq:rsf-stereo formülü, $\mathbb{R}^3$'ün $z < 1$ açık kümesinde süreklidir, bu yüzden @lem:rsf-continuous-inverse gereğince koşul 2 sağlanır.

Türevler şunlardır:
$$ \mathbf{x}_u = \frac{2}{(1 + r^2)^2} \big( 1 - u^2 + v^2, \ -2uv, \ 2u \big) , \qquad \mathbf{x}_v = \frac{2}{(1 + r^2)^2} \big( -2uv, \ 1 + u^2 - v^2, \ 2v \big) . $$
Parantez içindeki iki vektörün iç çarpımı $-2uv(1 - u^2 + v^2) - 2uv(1 + u^2 - v^2) + 4uv = 0$'dır. Birincisinin uzunluğunun karesi $(1 - u^2 + v^2)^2 + 4u^2v^2 + 4u^2 = (1 + u^2 + v^2)^2$'dir; ikincisininki de $u$ ile $v$ yer değiştirilince aynıdır. Bu, @eq:rsf-stereo-metric eşitliklerini verir. İki türev ortogonaldir ve $\mathbf{0}$ değildir, bu yüzden doğrusal bağımsızdır. İkinci harita, birincinin $z = 0$ düzlemine göre ayna görüntüsüdür.
:::

::: figure fig:rsf-stereographic {fig=g3-rsf-stereographic width=0.7}
Kuzey kutbu $\mathbf{n}$'den yapılan stereografik izdüşüm. $\mathbf{n}$'den küre üzerindeki bir $\mathbf{p}$ noktasından geçen doğru, $z = 0$ düzlemini $\pi_{\mathbf{n}}(\mathbf{p})$ noktasında keser. Güney yarım küre birim çemberin içine, kuzey yarım küre dışına gider.
:::

@eq:rsf-stereo-inverse biçimindeki haritalara kürenin **stereografik harita**ları (stereographic charts) denir. @eq:rsf-stereo-metric eşitlikleri, izdüşümün açıları koruduğunu söyler. Bölüm 4 bu gerçeği kullanır. Küre için iki harita mümkün olan en azdır. Tek bir harita, düzlemin bir açık kümesinden kompakt $S^2$ kümesi üzerine bir homeomorfizma olurdu ve kompakt olan bir $\mathbb{R}^2$ açık kümesi kapalı ve sınırlı olurdu. $\mathbb{R}^2$'nin hem açık hem kapalı bir kümesi boştur ya da bütün $\mathbb{R}^2$'dir, bu yüzden bu küme boş olurdu.

::: check chk:rsf-definition
1. $z = 0$ düzleminin tek haritalı bir regüler yüzey olduğunu gösterin. $\mathbb{R}^3$'ün hangi açık kümelerinin bu düzlemle kesişimi açık birim disktir?
2. $\mathbf{p} = (0, \frac35, -\frac45)$ için $\pi_{\mathbf{n}}(\mathbf{p})$ noktasını bulun ve @eq:rsf-stereo-inverse ile kontrol edin.
3. $\mathbb{R}^2$ üzerindeki $\mathbf{x}(u, v) = (u^3, v, 0)$ dönüşümü pürüzsüzdür ve $z = 0$ düzlemi üzerine bir homeomorfizmadır. @def:rsf-regular-surface içindeki hangi koşul bozulur? Düzlem yine de bir regüler yüzey midir?
:::
