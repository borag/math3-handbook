---
title: Eğrilik
source: content/N2-multivariable-calculus/03-curves/04-cur-curvature.md
source_hash: "a9aaac17"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğru bükülmez, küçük bir çember keskin, büyük bir çember ise yumuşak bükülür. Eğrilik bunu bir sayıyla ifade eder. Birim hızlı bir eğride hız vektörü birim teğettir ve eğrilik, eğri boyunca ilerlerken birim teğetin dönme hızıdır.

## Birim hızlı bir eğrinin eğriliği

$\boldsymbol{\beta}$, birim hızlı ve $C^2$ sınıfından bir eğri olsun ve birim teğetini $\mathbf{T}(s) = \boldsymbol{\beta}'(s)$ ile gösterelim. $\mathbf{T} \cdot \mathbf{T} = 1$ olduğundan @eq:cur-product-rules çarpım kuralı $2\mathbf{T} \cdot \mathbf{T}' = 0$ verir. Yani birim hızlı bir eğrinin $\mathbf{T}' = \boldsymbol{\beta}''$ ivmesi eğriye ortogonaldir: hareketin yönünü değiştirir, hızını değiştirmez.

::: definition def:curvature (Eğrilik)
$C^2$ sınıfından birim hızlı bir $\boldsymbol{\beta}$ eğrisi için $\kappa(s) = \lVert \boldsymbol{\beta}''(s) \rVert = \lVert \mathbf{T}'(s) \rVert$ sayısına eğrinin $s$ noktasındaki **eğrilik** (curvature) değeri denir. $C^2$ sınıfından regüler bir $\boldsymbol{\gamma}$ eğrisinin $t$ anındaki eğriliği, yay uzunluğuyla yeniden parametrizasyonunun (@thm:arc-length-parametrization) $s(t)$ noktasındaki eğriliğidir.
:::

::: lean def:curvature
:::

Birim hızlı iki parametrizasyon birbirinden bir $s \mapsto \pm s + c$ dönüşümüyle elde edilir. Bu yüzden noktaların sırası farkıyla $\boldsymbol{\beta}''$ değerleri aynıdır ve eğrilik seçime bağlı değildir. Yönü ters çevirirsek $\mathbf{T}$ işaret değiştirir ama $\lVert \mathbf{T}' \rVert$ değişmez.

::: example ex:cur-line-circle (Doğrular ve çemberler)
1. $\lVert \mathbf{u} \rVert = 1$ olmak üzere $\boldsymbol{\beta}(s) = \mathbf{a} + s\mathbf{u}$ doğrusunda $\boldsymbol{\beta}'' = \mathbf{0}$ olur, yani eğriliği 0'dır. Tersine, bir aralıkta $\kappa = 0$ ise $\mathbf{T}' = \mathbf{0}$ olur, dolayısıyla @prop:zero-derivative-constant gereğince $\mathbf{T}$ sabittir ve eğri bir doğrunun parçasıdır.
2. Yarıçapı $r$ olan çemberin yay uzunluğuyla yazılışı $\boldsymbol{\beta}(s) = (r\cos(s/r), r\sin(s/r))$ biçimindedir. Bu durumda $\boldsymbol{\beta}''(s) = -\tfrac{1}{r}(\cos(s/r), \sin(s/r))$ olur ve eğrilik her noktada $1/r$'dir. Küçük bir çemberin eğriliği büyüktür.
:::

## Herhangi bir parametre için formüller

Yay uzunluğu parametresi nadiren açık biçimde yazılabilir (@pit:cur-arc-length-explicit), bu yüzden eğriliği verilen parametre cinsinden ifade etmemiz gerekir. $\mathbb{R}^3$ içinde vektörel çarpım bir formül verir; bir düzlem eğrisi de üçüncü koordinatı 0 olan bir uzay eğrisidir.

::: proposition prop:curvature-plane-formula (Herhangi bir parametreden eğrilik) {lean="none: the proof needs the reparametrization by arc length, which this library has not stated yet"}
$\boldsymbol{\gamma}$, $\mathbb{R}^3$ içinde $C^2$ sınıfından regüler bir eğri olsun. Eğriliği şudur:
$$ \kappa = \frac{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert}{\lVert \boldsymbol{\gamma}' \rVert^3} . $$ {#eq:cur-curvature-space}
$\boldsymbol{\gamma}(t) = (x(t), y(t))$ düzlem eğrisi için bu şuna dönüşür:
$$ \kappa = \frac{|x'y'' - y'x''|}{(x'^2 + y'^2)^{3/2}} . $$ {#eq:cur-curvature-plane}
:::

::: proof
$v = \lVert \boldsymbol{\gamma}' \rVert$ hız, yani $s(t)$ yay uzunluğu fonksiyonunun türevi olsun. $\boldsymbol{\gamma}(t) = \boldsymbol{\beta}(s(t))$ yazarız; burada $\boldsymbol{\beta}$ birim hızlı yeniden parametrizasyondur. Zincir kuralı ve çarpım kuralıyla şunları buluruz:
$$ \boldsymbol{\gamma}' = v \, \mathbf{T} , \qquad \boldsymbol{\gamma}'' = v' \, \mathbf{T} + v^2 \, \mathbf{T}' , $$
burada $\mathbf{T}$ ve $\mathbf{T}'$ değerleri $s(t)$ noktasında alınır ve $\mathbf{T}'$, $s$'ye göre türevdir. $\mathbf{T} \times \mathbf{T} = \mathbf{0}$ olduğundan (@prop:cross-rules) şu eşitlik geçerlidir:
$$ \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = v^3 \, \mathbf{T} \times \mathbf{T}' . $$
$\mathbf{T}$ ile $\mathbf{T}'$ ortogonal ve $\lVert \mathbf{T} \rVert = 1$ olduğundan @prop:cross-orthogonal önermesindeki Lagrange özdeşliği $\lVert \mathbf{T} \times \mathbf{T}' \rVert = \lVert \mathbf{T}' \rVert = \kappa$ verir. Bu, @eq:cur-curvature-space formülünü ispatlar. Düzlem eğrisi için $\boldsymbol{\gamma} = (x, y, 0)$ alırız. O zaman $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, 0, x'y'' - y'x'')$ olur ve @eq:cur-curvature-space formülü @eq:cur-curvature-plane formülüne dönüşür.
:::

$C^2$ sınıfından bir $f$ fonksiyonunun grafiği $(t, f(t))$ eğrisidir ve bu eğride $x' = 1$, $x'' = 0$ olur. Bu yüzden eğriliği şudur:
$$ \kappa = \frac{|f''|}{(1 + f'^2)^{3/2}} . $$ {#eq:cur-curvature-graph}
$f' = 0$ olan bir noktada eğrilik $|f''|$'dür. N1'deki ikinci türev, bir grafiğin bükülmesini yalnızca teğetinin yatay olduğu yerde ölçer; başka yerlerde eğim de paydada işe karışır.

::: example ex:cur-curvature-examples (Bir parabolün ve bir elipsin eğriliği)
1. $y = x^2$ parabolü için @eq:cur-curvature-graph formülü $\kappa = 2/(1 + 4x^2)^{3/2}$ verir. Eğrilik en büyük değeri olan 2'yi tepe noktasında alır ve parabol uzaklarda düzleştikçe 0'a yakınsar.
2. $a, b > 0$ olmak üzere $(a\cos t, b\sin t)$ elipsi için $x'y'' - y'x'' = (-a\sin t)(-b\sin t) - (b\cos t)(-a\cos t) = ab$ olur. Böylece şunu buluruz:
$$ \kappa(t) = \frac{ab}{(a^2\sin^2 t + b^2\cos^2 t)^{3/2}} . $$
$a > b$ için eğrilik en büyük değeri olan $a/b^2$'yi uzun eksenin $(\pm a, 0)$ uçlarında, en küçük değeri olan $b/a^2$'yi kısa eksenin uçlarında alır. $a = b = r$ için yine çemberi buluruz ve $\kappa = 1/r$ olur.
:::

## İşaretli eğrilik ve oskülatör çember

Bir düzlem eğrisi için eğrinin hangi yana büküldüğünü de söyleyebiliriz. $J(x, y) = (-y, x)$ dik açı kadar dönme olsun. Birim hızlı bir düzlem eğrisinde $\mathbf{T}'$, $\mathbf{T}$'ye ortogonaldir, dolayısıyla $J\mathbf{T}$'nin bir katıdır:
$$ \mathbf{T}'(s) = k(s) \, J\mathbf{T}(s) , \qquad k = x'y'' - y'x'' . $$ {#eq:cur-signed-curvature}
$k$ sayısı [işaretli eğrilik]{.idx}tir ve $\kappa = |k|$ olur. Eğrinin sola, yani saat yönünün tersine döndüğü yerde pozitif, sağa döndüğü yerde negatiftir. Bir [büküm noktası]{.idx}nda işaret değiştirir. Herhangi bir parametreyle verilen bir eğri için işaretli eğrilik, @prop:curvature-plane-formula ispatı gereğince $(x'y'' - y'x'')/(x'^2 + y'^2)^{3/2}$ ifadesidir.

Araba ve gemi eğrileri tasarlayanlar eğriliği bir tarak olarak çizer: @fig:cur-curvature-comb içindeki resimde olduğu gibi, eğrinin birçok noktasından normal boyunca dışarı, uzunluğu $|k|$ ile orantılı bir diş çıkar. Dişlerin taraf değiştirdiği yerde eğrinin bir büküm noktası vardır. Dişlerin uzunluğundaki bir sıçrama eğrilikteki bir sıçramayı gösterir ve göz bu sıçramayı cilalı bir yüzeyin yansımalarında bir kusur olarak görür.

::: figure fig:cur-curvature-comb {fig=n2-curvature-comb width=0.9}
$-1.3 \le x \le 1.3$ için $y = x^3 - x$ eğrisinin eğrilik tarağı. Her diş eğri üzerinde başlar ve $\boldsymbol{\gamma} - 0.1\,k\,J\mathbf{T}$ noktasında biter. Böylece uzunluğu $0.1\,|k|$ olur ve eğrinin büküldüğü tarafın tersine bakar. Dişler $(0, 0)$ büküm noktasında taraf değiştirir ve $x = \pm 1/\sqrt{3}$ noktalarındaki iki dönemecin yakınında en uzundur.
:::

Bir eğriye bir noktada en iyi uyan çemberin orada teğeti ve eğriliği eğrininkilerle aynıdır ve bu çember eğrinin büküldüğü tarafta yer alır.

::: definition def:osculating-circle (Oskülatör çember)
$\boldsymbol{\gamma}$, düzlemde $C^2$ sınıfından, eğriliği $\kappa(t) > 0$ olan regüler bir eğri olsun. $\mathbf{N}(t) = \mathbf{T}'/\kappa$, $\mathbf{T}'$ yönündeki birim vektör olsun; burada türev yay uzunluğuna göre alınır. Yarıçapı $\rho = 1/\kappa(t)$ ve merkezi $\boldsymbol{\gamma}(t) + \rho \, \mathbf{N}(t)$ olan çembere $\boldsymbol{\gamma}$ eğrisinin $t$ anındaki **oskülatör çember** (osculating circle) denir.
:::

::: lean def:osculating-circle
:::

$\rho = 1/\kappa$ sayısı [eğrilik yarıçapı]{.idx}, oskülatör çemberin merkezi de [eğrilik merkezi]{.idx}dir. Ad, Latincede öpmek anlamına gelen osculari sözcüğünden gelir. Çember $\boldsymbol{\gamma}(t)$ noktasından geçer, oradaki teğeti eğrinin teğetidir ve $1/\rho$ eğriliği eğrinin eğriliğine eşittir. @exr:cur-osculating-contact alıştırması, başka hiçbir çemberin eğriye bu kadar yakından uymadığını gösterir. Eğri boyunca $h$ kadar uzakta eğriyle çember arasındaki uzaklık en çok $h^3$ mertebesindedir; eğriye teğet olan başka her çember için bu uzaklık $h^2$ mertebesindedir.

::: example ex:cur-osculating-parabola (Bir parabolün oskülatör çemberleri)
$y = x^2$ için tepe noktasında $\kappa = 2$ olur, dolayısıyla oskülatör çemberin yarıçapı $1/2$ ve merkezi $(0, 1/2)$'dir. $(1/2, 1/4)$ noktasında $f' = 1$ ve $f'' = 2$ olur, yani $\kappa = 2/2^{3/2} = 1/\sqrt{2}$ ve $\rho = \sqrt{2}$ bulunur. Eğri orada sola döner, bu yüzden $\mathbf{N} = J\mathbf{T} = (-1, 1)/\sqrt{2}$ olur ve merkez $(1/2, 1/4) + (-1, 1) = (-1/2, 5/4)$ noktasıdır. @fig:cur-osculating-circle içindeki resim iki çemberi de gösteriyor.
:::

::: figure fig:cur-osculating-circle {fig=n2-osculating-circle width=0.6}
$y = x^2$ parabolü ile tepe noktasındaki yarıçapı $1/2$ olan ve $(1/2, 1/4)$ noktasındaki yarıçapı $\sqrt{2}$ olan oskülatör çemberleri. Her çemberin değme noktasındaki teğeti ve eğriliği parabolünkilerle aynıdır; merkezi normal üzerinde, parabolün büküldüğü taraftadır.
:::

::: check chk:cur-curvature
1. $y = \ln x$ eğrisinin $x = 1$ noktasındaki eğriliğini ve oradaki oskülatör çemberini bulun.
2. $(\cos t, \sin t, t)$ helisinin eğriliğini @eq:cur-curvature-space ile bulun.
:::
