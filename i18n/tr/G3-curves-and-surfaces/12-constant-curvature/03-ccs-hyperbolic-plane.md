---
title: Hiperbolik düzlem
source: content/G3-curves-and-surfaces/12-constant-curvature/03-ccs-hyperbolic-plane.md
source_hash: "5e7526ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minding teoremine göre $K = -1$ olan bütün yüzeyler her noktanın yakınında birbirine benzer. Bu kısım hepsi için tek bir model verir. Bu model, @def:egr-abstract-metric anlamında bir soyut yüzeydir: düzlemin bir kümesi ve üzerinde bir birinci temel form vardır, ama uzaya giden bir dönüşüm yoktur.

## Yarı düzlem modeli

::: definition def:ccs-hyperbolic-plane (Hiperbolik düzlem)
Açık yarı düzlem $\{ (u, v) : v > 0 \}$ üzerinde şu birinci temel formla verilen soyut yüzeye **hiperbolik düzlem** (hyperbolic plane) denir ve bu yüzey $\mathbb{H}$ ile gösterilir:
$$ E = G = \frac{1}{v^2} , \qquad F = 0 , \qquad ds^2 = \frac{du^2 + dv^2}{v^2} . $$ {#eq:ccs-hyperbolic-metric}
:::

::: lean def:ccs-hyperbolic-plane
:::

$\boldsymbol{\alpha}(t) = (u(t), v(t))$, $a \le t \le b$ eğrisinin uzunluğu $\int_a^b \sqrt{u'^2 + v'^2}\,/\,v\;dt$ ifadesidir. Bu uzunluk, $1/v$ ağırlığıyla alınmış Öklid uzunluğudur, bu yüzden $u$ ekseninin yakınında uzunluklar sınırsız büyür. Bir $R$ bölgesinin alanı $\iint_R du\,dv/v^2$ ifadesidir. Metrik her noktada Öklid metriğinin bir katıdır, bu yüzden $\mathbb{H}$ içindeki iki eğrinin açısı, onların Öklid açısıdır. Karmaşık sayılar bir formülü kısalttığında bir noktayı $z = u + iv$ diye yazarız.

::: theorem thm:ccs-hyperbolic-curvature (Hiperbolik düzlemin eğriliği ve izometrileri)
Hiperbolik düzlemin her noktasında Gauss eğriliği $K = -1$'dir. $\mathbb{H}$'yi kendi üzerine götüren şu dönüşümler izometridir: $b \in \mathbb{R}$ için $z \mapsto z + b$ ötelemeleri, $c > 0$ için $z \mapsto cz$ homotetileri, $u + iv \mapsto -u + iv$ yansıması ve birim çembere göre $z \mapsto z/\lvert z \rvert^2$ evirmesi.
:::

::: proof
Koordinatlar $\lambda = 1/v^2$ ile izotermaldir. @thm:egr-isothermal gereğince
$$ K = -\frac{\Delta \log\lambda}{2\lambda} = -\frac{v^2}{2}\,\frac{\partial^2}{\partial v^2}(-2\log v) = -\frac{v^2}{2} \cdot \frac{2}{v^2} = -1 . $$
Bu dönüşümlerin her biri $\mathbb{H}$'nin kendi üzerine bir difeomorfizmasıdır, bu yüzden @thm:ffm-isometry-criterion gereğince her birinin $\lvert dz \rvert / v$ ifadesini koruduğunu göstermek yeter. Bir öteleme ve yansıma, $\lvert dz \rvert$ ve $v$'yi korur. Bir homoteti ikisini de $c$ ile çarpar. Evirme $w = z/\lvert z \rvert^2 = 1/\bar z$ olduğundan $\lvert dw \rvert = \lvert dz \rvert/\lvert z \rvert^2$ ve $\operatorname{Im} w = v/\lvert z \rvert^2$ olur, oran da $\lvert dz \rvert/v$ kalır.
:::

::: lean thm:ccs-hyperbolic-curvature
:::

## Jeodezikler

$E = G = \lambda$, $F = 0$ için Christoffel sembolleri $\Gamma^1_{11} = -\Gamma^1_{22} = \Gamma^2_{12} = \lambda_u/2\lambda$ ve $\Gamma^2_{22} = -\Gamma^2_{11} = \Gamma^1_{12} = \lambda_v/2\lambda$ olur. $\lambda = v^{-2}$ için bu, $\Gamma^2_{11} = 1/v$, $\Gamma^1_{12} = \Gamma^2_{22} = -1/v$ verir, diğerleri $0$'dır. Böylece jeodezik denklemleri şunlardır:
$$ u'' - \frac{2u'v'}{v} = 0 , \qquad v'' + \frac{u'^2 - v'^2}{v} = 0 . $$ {#eq:ccs-hyperbolic-geodesics}

::: theorem thm:ccs-hyperbolic-geodesics (Hiperbolik düzlemin jeodezikleri) {lean="none: Lean checks only that the curves on the half circles solve the geodesic equations with unit speed, not that each geodesic runs along a vertical half line or a half circle, nor that exactly one of these curves passes through each point in each direction"}
$\mathbb{H}$'nin birim hızlı jeodezikleri, $u = a$ düşey yarı doğruları boyunca ve $(u - a)^2 + v^2 = r^2$, $v > 0$ yarım çemberleri boyunca uzanır. Her noktadan her doğrultuda bu eğrilerden tek bir tanesi geçer ve bu eğri üzerindeki birim hızlı jeodezik her $t \in \mathbb{R}$ için tanımlıdır.
:::

::: proof
$(u, v)$ birim hızlı bir jeodezik olsun, yani $u'^2 + v'^2 = v^2$. @eq:ccs-hyperbolic-geodesics denkleminin birincisi $(u'/v^2)' = (u'' - 2u'v'/v)/v^2 = 0$ olduğunu söyler. Bu yüzden bir $c$ sabiti için $u' = cv^2$ olur.

$c = 0$ ise $u$ sabittir, $v' = \pm v$ ve $v = v_0 e^{\pm t}$ olur. Jeodezik bir düşey yarı doğru boyunca uzanır ve her $t$ için tanımlıdır.

$c \ne 0$ ise $a = u + v'/(cv)$ olsun. İkinci denkleme göre $vv'' - v'^2 = -u'^2 = -c^2v^4$ olur, dolayısıyla
$$ a' = u' + \frac{vv'' - v'^2}{cv^2} = cv^2 - \frac{c^2v^4}{cv^2} = 0 . $$
Böylece $a$ sabittir, $u - a = -v'/(cv)$ ve
$$ (u - a)^2 + v^2 = \frac{v'^2 + c^2v^4}{c^2v^2} = \frac{v'^2 + u'^2}{c^2v^2} = \frac{1}{c^2} . $$
Jeodezik, merkezi $(a, 0)$ ve yarıçapı $r = 1/\lvert c \rvert$ olan yarım çember boyunca uzanır ve $u' \ne 0$ olduğundan $u$ monotondur.

Bir $q$ noktasından düşey doğrultuda bir düşey yarı doğru geçer. Başka her doğrultuda, $q$'dan geçen ve doğrultuya ortogonal olan doğru $u$ eksenini tek bir $(a, 0)$ noktasında keser. Bu merkezli ve $q$'dan geçen yarım çember, bu eğriler arasında $q$'da bu teğete sahip olan tek eğridir. Bu ilk değerlere sahip jeodezik (@thm:geo-existence) eğrilerden biri boyunca uzanır, dolayısıyla bu eğri boyunca uzanır. $u = a + r\cos\phi$, $v = r\sin\phi$ yazımındaki $\phi$ açısında uzunluk elemanı $d\phi/\sin\phi$'dir ve bunun integrali $\phi = 0$ ve $\phi = \pi$ noktalarında ıraksar. Bu yüzden bir yarım çember üzerindeki jeodezik, uçlardan birine ulaşmak için sonsuz zamana ihtiyaç duyar ve her $t$ için tanımlıdır.
:::

@fig:ccs-half-plane içindeki resim bir noktadan geçen jeodezikleri gösteriyor. $\mathbb{H}$'nin herhangi iki noktası tek bir jeodezik üzerinde yer alır. Bir $\gamma$ jeodeziğinin dışındaki bir noktadan, $\gamma$'yı kesmeyen sonsuz sayıda jeodezik geçer. Yani Öklid'in paralellik aksiyomu $\mathbb{H}$'de sağlanmaz, düzlem geometrisinin diğer aksiyomları sağlanır. Bu, Beltrami'nin 1868'de bulduğu Öklid dışı geometri modelidir [@beltrami1868]. $(0, v_1)$ ve $(0, v_2)$ noktalarının uzaklığı $\lvert \log(v_2/v_1) \rvert$'dir (@exr:ccs-distance).

## Üçgenler

$\mathbb{H}$ içindeki bir [jeodezik üçgen]{.idx}, üç jeodezik yayıyla sınırlanmış basit bir bölgedir ve köşelerinde $\alpha$, $\beta$, $\gamma$ olmak üzere üç iç açısı vardır.

::: proposition prop:ccs-hyperbolic-area (Hiperbolik üçgenin alanı)
$\mathbb{H}$ içinde açıları $\alpha$, $\beta$, $\gamma$ olan bir $T$ jeodezik üçgeninin alanı $\pi - (\alpha + \beta + \gamma)$'dır. Özel olarak $\alpha + \beta + \gamma < \pi$ olur ve her üçgenin alanı $\pi$'den küçüktür.
:::

::: proof
Yarı düzlem tek bir haritadır ve $T$ onun içinde basit bir bölgedir. @thm:lgb-angle-sum gereğince $\alpha + \beta + \gamma = \pi + \iint_T K\,dA = \pi - \operatorname{area}(T)$ olur.
:::

::: lean prop:ccs-hyperbolic-area
:::

::: figure fig:ccs-half-plane {fig=g3-ccs-half-plane width=1.0}
Solda: $\mathbb{H}$'nin $(0, 1)$ noktasından geçen, yönleri birbirinden $15^\circ$ ayrı jeodezikleri. Sağda: açıları $\alpha$, $\beta$, $\gamma$ olan bir jeodezik üçgen ve $u = \pm 1$ doğruları arasında $u^2 + v^2 = 1$ yarım çemberinin üstündeki bölge. Bu bölgenin alanı $\pi$'dir.
:::

Üç köşe $u$ eksenine giderken açılar $0$'a, alan da $\pi$'ye yakınsar. Kenarları yalnızca $u$ ekseninde ve sonsuzda buluşan, @fig:ccs-half-plane içindeki resimdeki $\lvert u \rvert < 1$, $v > \sqrt{1 - u^2}$ bölgesi için şu bulunur:
$$ \int_{-1}^{1} \int_{\sqrt{1 - u^2}}^{\infty} \frac{dv}{v^2}\, du = \int_{-1}^{1} \frac{du}{\sqrt{1 - u^2}} = \pi . $$
Yani hiperbolik düzlemin bir üçgeni kenarları bakımından büyük olabilir ama alanı bakımından asla büyük olamaz.

## Yarı düzlemde psödoküre

$\mathbf{x}(s, \theta)$, @prop:ccs-pseudosphere önermesindeki, metriği $ds^2 + e^{-2s}d\theta^2$ olan psödoküre haritası olsun. $v = e^s$ ve $u = \theta$ alalım. O zaman $ds = dv/v$ ve $e^{-2s}d\theta^2 = du^2/v^2$ olur, dolayısıyla metrik @eq:ccs-hyperbolic-metric biçimine gelir.

::: example ex:ccs-pseudosphere-map (Psödoküre, hiperbolik düzlemin bir parçasının bölüm uzayı olarak)
$\mathbb{H}$'nin $v > 1$ bölgesinden psödoküre üzerine giden $\Phi(u, v) = \mathbf{x}(\log v, u)$ dönüşümü bir yerel izometridir ve $\Phi(u + 2\pi, v) = \Phi(u, v)$ olur. $0 \le u < 2\pi$, $v > 1$ şeridini psödoküre üzerine birebir götürür. Düşey doğrular meridyenlere, $v = \text{sabit}$ yatay doğruları paralellere, $v = 1$ doğrusu ise kenara gider.
:::

Böylece psödokürenin jeodezikleri, $\mathbb{H}$'nin jeodeziklerinin $v > 1$ içindeki parçalarının görüntüleridir. Yarıçapı $r > 1$ olan bir yarım çember, kenardan ayrılan, $s = \log r$ paraleline kadar tırmanan ve kenara geri dönen bir jeodezik verir. @fig:ccs-pseudosphere-map içindeki resim şeridi, bir üçgeni ve bunların görüntülerini gösteriyor. Yalnızca meridyenler sonsuza kadar tırmanır.

::: figure fig:ccs-pseudosphere-map {fig=g3-ccs-pseudosphere-map width=1.0}
Solda: yarı düzlemin $0 \le u \le 2\pi$, $1 \le v \le 5$ şeridi, koordinat çizgileri ve bir jeodezik üçgen. Sağda: bunların $\Phi$ altında psödoküre üzerindeki görüntüleri. Üçgenin açıları ve alanı iki resimde de aynıdır.
:::

::: check chk:ccs-hyperbolic-plane
1. $(0, 1)$ noktasından $(a, 1)$ noktasına giden yatay doğru parçasının hiperbolik uzunluğunu bulun.
2. $(0, 1)$ ve $(2, 1)$ noktalarından geçen jeodeziği bulun.
3. $\mathbb{H}$ içindeki bir jeodezik üçgenin açıları $\pi/2$, $\pi/4$ ve $\pi/6$'dır. Alanını bulun.
:::
