---
title: Jeodezikler ve denklemleri
source: content/G3-curves-and-surfaces/08-geodesics/03-geo-geodesics.md
source_hash: "e1c17aa0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde sabit hızla giden bir doğrunun ivmesi sıfırdır. Bir yüzeyde ise ivmenin teğet bileşeni olmamasını isteriz, böylece eğri yüzeyden bakıldığında dönmez. Bu eğriler jeodeziklerdir. Denklemlerini bir haritada yazarız, her noktadan her yönde tek bir jeodezik geçtiğini ispatlarız ve en basit yüzeylerin jeodeziklerini buluruz.

## Tanım ve denklemler

::: definition def:geo-geodesic (Jeodezik)
$I$ açık aralığında tanımlı bir $\boldsymbol{\gamma} \colon I \to S$ eğrisinin hızı eğri boyunca paralel bir alan ise, yani şu eşitlik sağlanıyorsa bu eğriye **jeodezik** (geodesic) denir:
$$ \frac{D\boldsymbol{\gamma}'}{dt} = \mathbf{0} \quad \text{şu değerlerin her biri için: } t \in I . $$ {#eq:geo-geodesic}
$U$ açık kümesinde $E$, $F$, $G$ metriğine sahip soyut bir yüzeyde (@def:egr-abstract-metric), $U$ içindeki bir $(u(t), v(t))$ eğrisi, aşağıdaki @eq:geo-equations denklemlerini sağlıyorsa jeodeziktir.
:::

::: lean def:geo-geodesic
:::

@def:geo-covariant-derivative gereğince, $S \subseteq \mathbb{R}^3$ üzerindeki bir eğri, ancak ve ancak ivmesi $\boldsymbol{\gamma}''$ her $t$ için $S$'ye normal ise jeodeziktir. Sabit eğriler, hızı $\mathbf{0}$ olan jeodeziklerdir. Bir düzlemde $D\boldsymbol{\gamma}'/dt = \boldsymbol{\gamma}''$ olur, bu yüzden jeodezikler $\mathbf{p} + t\mathbf{w}$ eğrileridir, yani sabit hızlı doğrulardır. Birim kürenin $(\cos t, \sin t, 0)$ ekvatoru bir jeodeziktir, çünkü ivmesi $-\boldsymbol{\gamma}$ normaldir.

::: proposition prop:geo-constant-speed (Jeodezikler sabit hızlıdır)
Bir jeodezik sabit hızlıdır. Yönlendirilmiş bir yüzey üzerindeki regüler bir eğri, ancak ve ancak sabit hızlıysa ve her noktada $\kappa_g = 0$ ise jeodeziktir.
:::

::: proof
@eq:geo-covariant-rules gereğince, bir jeodezik için $\langle \boldsymbol{\gamma}', \boldsymbol{\gamma}' \rangle' = 2\langle D\boldsymbol{\gamma}'/dt, \boldsymbol{\gamma}' \rangle = 0$ olur. İkinci önerme için $\boldsymbol{\gamma}$ eğrisinin sabit hızı $c > 0$ olsun ve $\boldsymbol{\alpha}(s) = \boldsymbol{\gamma}(s/c)$ onun yay uzunluğuyla yeniden parametrizasyonu olsun. O zaman karşılık gelen noktalarda $D\boldsymbol{\gamma}'/dt = c^2\,D\boldsymbol{\alpha}'/ds$ olur ve @eq:geo-split gereğince bu $c^2 \kappa_g\,\mathbf{N} \times \mathbf{T}$ eder. Bu ifade ancak ve ancak $\kappa_g = 0$ ise sıfırdır.
:::

::: lean prop:geo-constant-speed
:::

Hız koşulu gereklidir. $(\cos t^3, \sin t^3, 0)$ eğrisi ekvator boyunca gider ve ekvatorda $\kappa_g = 0$ olur, ama hızı $3t^2$ sabit değildir, bu yüzden jeodezik değildir. Jeodezik, $\kappa_g = 0$ olan bir eğri ile yay uzunluğuyla orantılı bir parametrenin birleşimidir.

Bir noktada $\kappa \ne 0$ olan bir eğri için, @eq:geo-split gereğince o noktada ancak ve ancak $\kappa\,\mathbf{n}$ vektörü $S$'ye normal ise $\kappa_g = 0$ olur. Bu, çoğu zaman hesap gerektirmeyen bir test verir.

::: proposition prop:geo-principal-normal (Asal normal testi)
$S$ üzerinde sabit hızlı bir $\boldsymbol{\gamma}$ eğrisi, ancak ve ancak eğriliğinin sıfır olmadığı her $t$ için asal normali $\pm\mathbf{N}$ ise jeodeziktir.
:::

::: proof
Sabit hızı $c > 0$ olan bir eğri için $\boldsymbol{\gamma}'' = c^2\kappa\,\mathbf{n}$ olur, çünkü yay uzunluğuyla yeniden parametrizasyonunun ivmesi $\kappa\,\mathbf{n}$ olur. Bu yüzden $\boldsymbol{\gamma}''$ vektörü, ancak ve ancak $\kappa = 0$ ya da $\mathbf{n} = \pm\mathbf{N}$ ise $S$'ye normaldir. $c = 0$ için eğri sabittir ve iki taraf da doğrudur.
:::

::: lean prop:geo-principal-normal
:::

Bir [[surface-of-revolution|dönel yüzeyin]] yay uzunluğuyla orantılı parametreli her meridyeni bir jeodeziktir. Meridyen, eksenden geçen bir $P$ düzleminde yer alır ve $P$'ye göre yansıma yüzeyi kendine götürür ve meridyeni sabit bırakır. Bu yüzden $\mathbf{N}$ ve asal normal $P$ içinde yer alır ve $\mathbf{T}$'ye diktir, dolayısıyla $\mathbf{n} = \pm\mathbf{N}$ olur. Bir kürenin her büyük çemberinin asal normali, $\mathbf{N}$ boyunca merkeze doğrudur.

::: proposition prop:geo-equations (Jeodezik denklemleri)
$\mathbf{x}$ bir harita olsun ve $\boldsymbol{\gamma}(t) = \mathbf{x}(u(t), v(t))$ olsun. O zaman $\boldsymbol{\gamma}$ ancak ve ancak şu denklemler sağlanıyorsa jeodeziktir:
$$ \begin{aligned} u'' + \Gamma^1_{11}\,u'^2 + 2\Gamma^1_{12}\,u'v' + \Gamma^1_{22}\,v'^2 &= 0 , \\ v'' + \Gamma^2_{11}\,u'^2 + 2\Gamma^2_{12}\,u'v' + \Gamma^2_{22}\,v'^2 &= 0 , \end{aligned} $$ {#eq:geo-equations}
Burada semboller $(u(t), v(t))$ noktasında alınır. Bunlara **jeodezik denklemleri** (geodesic equations) denir. İndis gösteriminde $k = 1, 2$ için $(x^k)'' + \sum_{i, j} \Gamma^k_{ij}\,(x^i)'(x^j)' = 0$ olur.
:::

::: proof
Hız $\boldsymbol{\gamma}' = u'\,\mathbf{x}_u + v'\,\mathbf{x}_v$ olur. @eq:geo-covariant-chart içinde $a = u'$ ve $b = v'$ yazın.
:::

::: lean prop:geo-equations
:::

@eq:geo-equations sistemi ikinci mertebedendir ve doğrusal değildir. Soyut bir yüzeyde jeodeziğin tanımı budur ve bu bölümde yalnızca @eq:geo-equations denklemlerini kullanan her sonuç soyut yüzeyler için de geçerlidir.

Denklemlere yalnızca $E$, $F$, $G$ girer ve @eq:geo-covariant-isometry hemen şunu verir.

::: proposition prop:geo-isometry (İzometriler jeodezikleri jeodeziklere götürür)
$\boldsymbol{\varphi} \colon S \to \bar{S}$ bir yerel izometri olsun ve $\boldsymbol{\gamma}$, $S$'nin bir jeodeziği olsun. O zaman $\boldsymbol{\varphi} \circ \boldsymbol{\gamma}$, $\bar{S}$'nin bir jeodeziğidir.
:::

::: proof
$\boldsymbol{\varphi} \circ \boldsymbol{\gamma}$ eğrisinin hızı $d\boldsymbol{\varphi}(\boldsymbol{\gamma}')$ olur ve @eq:geo-covariant-isometry gereğince kovaryant türevi $d\boldsymbol{\varphi}(D\boldsymbol{\gamma}'/dt) = \mathbf{0}$ olur.
:::

## Varlık ve teklik

$\mathbf{p} \in S$ ve $\mathbf{w} \in T_{\mathbf{p}}S$ olsun. $\boldsymbol{\gamma}(0) = \mathbf{p}$ ve $\boldsymbol{\gamma}'(0) = \mathbf{w}$ olan bir jeodezik $\boldsymbol{\gamma}$ ararız.

::: theorem thm:geo-existence (Jeodezikler vardır ve tektir)
$S$ regüler ya da soyut bir yüzey olsun.

1. Her $\mathbf{p} \in S$ ve $\mathbf{w} \in T_{\mathbf{p}}S$ için, bir $\varepsilon > 0$ sayısı ve $\boldsymbol{\gamma}(0) = \mathbf{p}$, $\boldsymbol{\gamma}'(0) = \mathbf{w}$ olan bir $\boldsymbol{\gamma} \colon (-\varepsilon, \varepsilon) \to S$ jeodeziği vardır.
2. $t = 0$ anında aynı noktaya ve aynı hıza sahip iki jeodezik, aralıklarının kesişiminde çakışır. Bu yüzden böyle bir $\boldsymbol{\gamma}_{\mathbf{w}}$ jeodeziğinin tanımlı olduğu en büyük bir $I_{\mathbf{w}} \ni 0$ açık aralığı vardır.
3. Her $\mathbf{p}$ noktasının bir $V$ komşuluğu ve öyle $\delta > 0$ ile $\varepsilon > 0$ sayıları vardır ki, her $\mathbf{q} \in V$, $\lVert \mathbf{w} \rVert < \delta$ olan her $\mathbf{w} \in T_{\mathbf{q}}S$ ve $\lvert t \rvert < \varepsilon$ için $\boldsymbol{\gamma}_{\mathbf{w}}(t)$ tanımlıdır. Bir haritada bu, $t$'nin, $\mathbf{q}$ noktasının ve $\mathbf{w}$'nin birlikte pürüzsüz bir fonksiyonudur.
4. Her $\lambda$ sayısı için, iki tarafın tanımlı olduğu yerde $\boldsymbol{\gamma}_{\lambda\mathbf{w}}(t) = \boldsymbol{\gamma}_{\mathbf{w}}(\lambda t)$ olur.
:::

::: proof
$\mathbf{x} \colon U \to S$, $\mathbf{p}$ noktasında bir harita olsun. $X = (u, v, u', v')$ ile @eq:geo-equations sistemi $X' = \mathbf{f}(X)$ olur; burada $\mathbf{f} \colon U \times \mathbb{R}^2 \to \mathbb{R}^4$ pürüzsüzdür. $U \times \mathbb{R}^2$ içindeki kapalı bir $B$ yuvarında $\mathbf{f}$'nin türevi sınırlıdır, bu yüzden ortalama değer eşitsizliği gereğince $\mathbf{f}$, $B$ üzerinde bir Lipschitz koşulunu sağlar. Picard-Lindelöf teoremi (@thm:scv-picard-lindelof), $B$ içindeki her başlangıç değeri için $0$ civarında bir aralıkta tek bir çözüm verir. Daha küçük bir yuvardaki bütün başlangıç değerleri için tek bir aralık yeter. $r$, $B$'nin yarıçapı olsun, $M > 0$ sayısı $B$ üzerinde $\lVert \mathbf{f} \rVert$'yi sınırlasın ve $B'$, aynı merkezli ve yarıçapı $r/2$ olan açık yuvar olsun. $X_0 \in B'$ için $X_0$ merkezli $r/2$ yarıçaplı kapalı yuvar $B$ içinde kalır. Sistem $t$'ye bağlı değildir, bu yüzden @thm:picard-lindelof ispatı, vektör uzunlukları Bölüm 1'deki gibi alınarak, bu yuvarda $a = r/(2M)$ ve $b = r/2$ ile işler. Bu, her $X_0 \in B'$ için aynı olan $h = \min(a, b/M) = r/(2M)$ ile $[-h, h]$ üzerinde çözümü verir. Çözüm, $t$'nin ve başlangıç değerinin pürüzsüz bir fonksiyonudur. Bu, başlangıç değerlerinin $B'$ açık kümesiyle madde 1'i ve madde 3'ü ispatlar.

Madde 2 için $\boldsymbol{\gamma}_1$ ve $\boldsymbol{\gamma}_2$, aynı başlangıç verisine sahip, $I_1$ ve $I_2$ aralıklarında tanımlı jeodezikler olsun. $J$, $\boldsymbol{\gamma}_1(t) = \boldsymbol{\gamma}_2(t)$ ve $\boldsymbol{\gamma}_1'(t) = \boldsymbol{\gamma}_2'(t)$ olan $t \in I_1 \cap I_2$ değerlerinin kümesi olsun. $J$, $0$'ı içerir ve $I_1 \cap I_2$ içinde kapalıdır. Her $t_0 \in J$ için $\boldsymbol{\gamma}_1(t_0)$ noktasındaki bir haritada uygulanan @thm:scv-picard-lindelof teoreminin teklik kısmı gereğince $J$ açıktır. $I_1 \cap I_2$ aralığı bağlantılıdır, bu yüzden $J = I_1 \cap I_2$ olur. Bütün bu jeodeziklerin aralıklarının birleşimi $I_{\mathbf{w}}$'dir ve jeodezikler bu aralıkta birbirine uyar.

Madde 4 için $\boldsymbol{\beta}(t) = \boldsymbol{\gamma}_{\mathbf{w}}(\lambda t)$ olsun. Bir haritada koordinatları $u(\lambda t)$ ve $v(\lambda t)$ olur; birinci türevleri $\lambda u'$, $\lambda v'$, ikinci türevleri $\lambda^2 u''$, $\lambda^2 v''$ olur. @eq:geo-equations denkleminin her terimi $\lambda^2$ çarpanını alır, bu yüzden $\boldsymbol{\beta}$ bir jeodeziktir. $\boldsymbol{\beta}(0) = \mathbf{p}$ ve $\boldsymbol{\beta}'(0) = \lambda\mathbf{w}$ olur, bu yüzden madde 2 gereğince $\boldsymbol{\beta} = \boldsymbol{\gamma}_{\lambda\mathbf{w}}$ olur.
:::

Madde 4, hızı zamanla değiş tokuş eder. İki kat hızla başlayan bir jeodezik, aynı izi yarı sürede kat eder. Bunu @sec:geo-exponential içinde üstel dönüşümü bütün bir yuvar üzerinde tanımlamak için kullanırız.

## Küre ve silindir

::: proposition prop:geo-sphere (Kürenin jeodezikleri)
$\mathbf{p}$, birim kürenin bir noktası olsun ve $\mathbf{w} \in T_{\mathbf{p}}S^2$, $\mathbf{w} \ne \mathbf{0}$ olsun. $\boldsymbol{\gamma}(0) = \mathbf{p}$ ve $\boldsymbol{\gamma}'(0) = \mathbf{w}$ olan jeodezik şu eğridir:
$$ \boldsymbol{\gamma}_{\mathbf{w}}(t) = \cos(\lVert \mathbf{w} \rVert t)\,\mathbf{p} + \sin(\lVert \mathbf{w} \rVert t)\,\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert} , \qquad t \in \mathbb{R} . $$ {#eq:geo-sphere}
Yani kürenin jeodezikleri, sabit hızla gidilen büyük çemberler ve sabit eğrilerdir.
:::

::: proof
$\mathbf{p}$ ve $\mathbf{w}/\lVert \mathbf{w} \rVert$ vektörleri ortonormaldir, bu yüzden eğri küre üzerinde yer alır. $t = 0$ anında doğru noktaya ve doğru hıza sahiptir ve $\boldsymbol{\gamma}'' = -\lVert \mathbf{w} \rVert^2\,\boldsymbol{\gamma}$ vektörü $\boldsymbol{\gamma}(t)$ noktasında küreye normaldir. Bu yüzden eğri bir jeodeziktir ve @thm:geo-existence gereğince bu özellikteki tek jeodeziktir. İzi, $\mathbf{p}$ ve $\mathbf{w}$ tarafından gerilen düzlemdeki büyük çemberdir.
:::

::: lean prop:geo-sphere
:::

Kürenin birbirinin tam karşısında olmayan iki noktasından tek bir büyük çember geçer. Bu çember, aralarında biri kısa biri uzun iki jeodezik yay verir ve ikisi de jeodeziktir. Yani bir jeodezik, uç noktaları arasındaki en kısa eğri olmak zorunda değildir. Birbirinin tam karşısındaki iki noktadan sonsuz sayıda büyük çember geçer.

::: proposition prop:geo-cylinder (Silindirin jeodezikleri)
$x^2 + y^2 = 1$ silindirinin jeodezikleri, $u_0$, $z_0$, $a$, $b$ sabitler olmak üzere şu eğrilerdir:
$$ \boldsymbol{\gamma}(t) = \big(\cos(u_0 + at), \sin(u_0 + at), z_0 + bt\big) $$
$a \ne 0 \ne b$ için bu bir helis, $b = 0$ için bir çember, $a = 0$ için bir doğrudur.
:::

::: proof
Düzlemden silindire giden $\boldsymbol{\varphi}(u, z) = (\cos u, \sin u, z)$ dönüşümü için $(u, z)$ koordinatlarında $E = G = 1$ ve $F = 0$ olur, bu yüzden @thm:ffm-isometry-criterion gereğince bir yerel izometridir. Düzlem jeodezikleri $(u_0 + at, z_0 + bt)$ doğrularıdır ve @prop:geo-isometry gereğince görüntüleri jeodeziktir. Silindirin her noktası bir $(u_0, z_0)$ için $\boldsymbol{\varphi}(u_0, z_0)$ olur ve $d\boldsymbol{\varphi}$, $\mathbb{R}^2$'yi oradaki teğet düzlemin üzerine götürür. Bu yüzden her başlangıç noktası ve hızı için bu eğrilerden biri bu başlangıç verisine sahiptir ve @thm:geo-existence gereğince jeodezik odur.
:::

Silindir, jeodeziklerin doğrulardan ne kadar farklı olabileceğini gösterir. Silindirin aynı doğrusu üzerinde olmayan iki noktasından sonsuz sayıda jeodezik geçer. Bunlar, $k \in \mathbb{Z}$ için $(u_0, z_0)$ noktasından $(u_1 + 2\pi k, z_1)$ noktasına giden doğru parçalarının görüntüleridir ve silindirin çevresinde $k$ kez dolanır.

::: check chk:geo-geodesics
1. Birim küre üzerindeki $\boldsymbol{\gamma}(t) = (\cos t^2, \sin t^2, 0)$ eğrisi bir jeodezik midir? İzi bir jeodeziğin izi midir?
2. @ex:egr-polar içindeki kutupsal haritada düzlem için @eq:geo-equations denklemlerini yazın. $(t, 1)$ olarak gidilen $y = 1$ doğrusu bu haritada $r = \sqrt{1 + t^2}$, $\theta = \operatorname{arccot} t$ olur. Birinci denklemi sağladığını kontrol edin.
3. Silindirin $x^2 + y^2 = 1$, $z = c$ çemberlerinden hangileri jeodeziktir?
:::
