---
title: Özel eğriler
source: content/G3-curves-and-surfaces/01-space-curves/06-scv-special.md
source_hash: "f508098f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal denklemler, eğri sınıflarını $\kappa$ ve $\tau$ üzerindeki koşullarla tanımlamayı mümkün kılar. Bu kısım bunu dört sınıf için yapar. Bunlar bir küre üzerindeki eğriler, teğeti sabit bir yönle sabit açı yapan eğriler, asal normal doğrularını ikinci bir eğriyle paylaşan eğriler, ayrıca involütler ve evolütlerdir. Bu kısmın tamamında $\boldsymbol{\beta}$, $\kappa > 0$ olan birim hızlı bir eğridir. $\kappa$ ile $\tau$'nun türevini aldığımız yerlerde eğri $C^4$ sınıfındandır.

## Küre üzerindeki eğriler

::: definition def:scv-spherical-curve (Küresel eğri)
İzi, $r > 0$ olmak üzere $\lVert \mathbf{x} - \mathbf{c} \rVert = r$ küresi üzerinde bulunan eğriye **küresel eğri** (spherical curve) denir.
:::

::: lean def:scv-spherical-curve
:::

Bir küre üzerindeki çemberin eğriliği sabittir ve en az $1/r$'dir. Büyük çemberin eğriliği $1/r$'dir. Diğer küresel eğrilerde eğrilik değişir ve burulmanın buna uyması gerekir. Eğrilik yarıçapı için $\rho = 1/\kappa$ yazın. $\tau \ne 0$ olan yerlerde $\sigma = 1/\tau$ yazın.

::: theorem thm:scv-spherical (Küre üzerindeki eğriler)
$\boldsymbol{\beta}$'nın aralığında $\tau \ne 0$ olsun. O zaman $\boldsymbol{\beta}$, ancak ve ancak şu eşitlik sağlanıyorsa bir küresel eğridir:
$$ \rho\tau + (\rho'\sigma)' = 0 . $$ {#eq:scv-spherical}
Bu durumda kürenin merkezi $\mathbf{c} = \boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$'dir, yarıçapı da $r^2 = \rho^2 + (\rho'\sigma)^2$ koşulunu sağlayan $r$'dir.
:::

::: proof
$\boldsymbol{\beta}$, merkezi $\mathbf{c}$ ve yarıçapı $r$ olan küre üzerinde olsun ve $\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$ alalım. $\mathbf{y} \cdot \mathbf{y} = r^2$ eşitliğinin Frenet denklemleriyle üç kez türevini alalım:
$$ \mathbf{T} \cdot \mathbf{y} = 0 , \qquad \kappa\,\mathbf{N} \cdot \mathbf{y} + 1 = 0 , \qquad \tau\,\mathbf{B} \cdot \mathbf{y} = -\rho' . $$
Üçüncü denklemde $(\mathbf{N} \cdot \mathbf{y})' = (-\kappa\mathbf{T} + \tau\mathbf{B}) \cdot \mathbf{y} + \mathbf{N} \cdot \mathbf{T}$ ve $\mathbf{N} \cdot \mathbf{y} = -\rho$ eşitliklerini kullandık. Böylece $\mathbf{y} = -\rho\mathbf{N} - \rho'\sigma\mathbf{B}$ olur. Bu da merkezi ve yarıçapı verir. $\mathbf{B} \cdot \mathbf{y} = -\rho'\sigma$ eşitliğinin bir kez daha türevini alalım: $-\tau\,\mathbf{N} \cdot \mathbf{y} = -(\rho'\sigma)'$, yani $\tau\rho = -(\rho'\sigma)'$.

Tersine, @eq:scv-spherical sağlansın ve $\mathbf{c} = \boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$ olsun. Frenet denklemleriyle,
$$ \mathbf{c}' = \mathbf{T} + \rho'\mathbf{N} + \rho(-\kappa\mathbf{T} + \tau\mathbf{B}) + (\rho'\sigma)'\mathbf{B} - \rho'\sigma\tau\mathbf{N} = \big(\rho\tau + (\rho'\sigma)'\big)\mathbf{B} = \mathbf{0} . $$
Demek ki $\mathbf{c}$ sabit bir noktadır ve $\lVert \boldsymbol{\beta} - \mathbf{c} \rVert^2 = \rho^2 + (\rho'\sigma)^2$ olur. Sağ tarafın türevi $2\rho\rho' + 2\rho'\sigma(\rho'\sigma)' = 2\rho\rho' - 2\rho'\sigma\rho\tau = 0$'dır. Yani $\mathbf{c}$'ye olan uzaklık sabittir.
:::

Bir eğrinin birbirine yakın dört noktasından geçen küre, merkezi $\boldsymbol{\beta} + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$ olan küreye yakınsar. Bu küreye [oskülatör küre]{.idx} denir (@exr:scv-osculating-sphere). Teorem, oskülatör küresi yer değiştirmeyen bir eğrinin bir küre üzerinde bulunduğunu söyler. Bu kürenin merkezi, eğrilik merkezi $\boldsymbol{\beta} + \rho\mathbf{N}$'den geçen ve doğrultusu $\mathbf{B}$ olan doğru üzerindedir. Bu doğruya [kutup ekseni]{.idx} denir.

::: example ex:scv-viviani-sphere (Viviani eğrisi kendi küresi üzerinde)
@ex:scv-viviani örneğindeki Viviani eğrisi $x^2 + y^2 + z^2 = 4$ küresi üzerindedir, çünkü $(1 + \cos t)^2 + \sin^2 t + 4\sin^2(t/2) = 2 + 2\cos t + 2 - 2\cos t = 4$. @fig:scv-spherical içindeki resimde $t = 1.2$ noktasından $\rho\mathbf{N}$ ve $\rho'\sigma\mathbf{B}$ vektörleri çizilmiştir. Toplamları kürenin merkezi olan orijinde biter. Formül $\tau \ne 0$ olan yerlerde, yani $t = \pi$ dışında geçerlidir. $t = \pi$ noktasında burulma $0$'dır ve $\rho'$ da $0$'dır, çünkü $\kappa$ orada maksimum değerini alır.
:::

::: figure fig:scv-spherical {fig=g3-scv-spherical width=0.62}
Yarıçapı $2$ olan küre üzerinde Viviani eğrisi. $t = 1.2$ noktasından $\rho\mathbf{N}$ vektörü eğrilik merkezine ulaşır, $\rho'\sigma\mathbf{B}$ vektörü ise kürenin merkezine kadar devam eder.
:::

## Genel helisler

::: definition def:scv-generalized-helix (Genel helis)
$\mathbf{T} \cdot \mathbf{u} = c$ eşitliğini bütün noktalarda birden sağlayan bir $\mathbf{u}$ birim vektörü ve bir $c$ sabiti varsa eğriye **genel helis** (generalized helix) denir: teğet, sabit bir yönle sabit açı yapar.
:::

::: lean def:scv-generalized-helix
:::

Ekseni $\mathbf{u}$ olan dairesel helis bir genel helistir. Bir başka örnek, ekseni $\mathbf{u}$ olan herhangi bir silindir üzerinde sarılan ve sabit açıyla yükselen eğridir. Lancret bu eğriler için testi 1802'de ifade etti; test 1806'da yayımlandı [@lancret1806].

::: theorem thm:scv-lancret (Lancret teoremi)
$\kappa > 0$ olan birim hızlı bir eğri, ancak ve ancak $\tau/\kappa$ oranı sabitse bir genel helistir.
:::

::: proof
$\mathbf{T} \cdot \mathbf{u} = c$ olsun. O zaman $0 = \mathbf{T}' \cdot \mathbf{u} = \kappa\,\mathbf{N} \cdot \mathbf{u}$ olur. Yani $\mathbf{u}$, $\mathbf{T}$ ve $\mathbf{B}$'nin düzlemindedir: $\mathbf{u} = \cos\theta\,\mathbf{T} + \sin\theta\,\mathbf{B}$ ve $\cos\theta = c$ sabittir. $\sin\theta = 0$ ise $\mathbf{T} = \pm\mathbf{u}$ sabittir ve $\kappa = 0$ olur, bu dışarıda bırakılmıştır. Türev alalım:
$$ \mathbf{0} = \mathbf{u}' = (\kappa\cos\theta - \tau\sin\theta)\,\mathbf{N} , $$
bu yüzden $\tau/\kappa = \cot\theta$ sabittir. Tersine, $0 < \theta < \pi$ için $\tau/\kappa = \cot\theta$ olsun ve $\mathbf{u} = \cos\theta\,\mathbf{T} + \sin\theta\,\mathbf{B}$ alalım. Aynı hesap $\mathbf{u}' = \mathbf{0}$ verir. Demek ki $\mathbf{u}$ sabit bir birim vektördür ve $\mathbf{T} \cdot \mathbf{u} = \cos\theta$.
:::

$(3t - t^3, 3t^2, 3t + t^3)$ eğrisinde her noktada $\kappa = \tau$ olur (@exr:scv-three-curves). Bu eğri $\theta = \pi/4$ olan bir genel helistir ama dairesel helis değildir, çünkü eğriliği değişir.

## Bertrand eğrileri

::: definition def:scv-bertrand-curve (Bertrand eğrisi)
$\kappa > 0$ olan bir $\boldsymbol{\beta}$ eğrisi için, $a \ne 0$ olan bir $a$ fonksiyonu ve $\bar\kappa > 0$ olan, $\bar{\boldsymbol{\beta}}(s)$ noktasındaki asal normali $\pm\mathbf{N}(s)$ olan ikinci bir regüler $\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$ eğrisi varsa $\boldsymbol{\beta}$'ya **Bertrand eğrisi** (Bertrand curve) denir. $\bar{\boldsymbol{\beta}}$ eğrisine $\boldsymbol{\beta}$'nın bir [Bertrand eşi]{.idx} denir.
:::

::: lean def:scv-bertrand-curve
:::

İki eğri asal normal doğrularını paylaşır. Bertrand 1850'de hangi eğrilerin eşi olduğunu buldu [@bertrand1850]. $\bar{\boldsymbol{\beta}}' = (1 - a\kappa)\mathbf{T} + a'\mathbf{N} + a\tau\mathbf{B}$ vektörü $\mathbf{N}$'ye ortogonal olmak zorunda olduğundan $a$ fonksiyonu sabittir. Yani eşler arasındaki uzaklık sabittir. @exr:scv-bertrand alıştırması, $\tau \ne 0$ olan bir eğrinin, ancak ve ancak $a\kappa + b\tau = 1$ olacak şekilde $a \ne 0$ ve $b$ sabitleri varsa Bertrand eğrisi olduğunu gösterir. Her dairesel helis bir Bertrand eğrisidir ve sonsuz sayıda eşi vardır.

## İnvolütler ve evolütler

Bir ipi bir eğriye sarın ve gergin tutarak açın. İpin ucu bir involüt çizer.

::: definition def:scv-involute (İnvolüt)
$\boldsymbol{\beta}$ birim hızlı bir eğri ve $c$ bir sabit olsun. $\boldsymbol{\iota}(s) = \boldsymbol{\beta}(s) + (c - s)\mathbf{T}(s)$ eğrisine $\boldsymbol{\beta}$'nın bir **involüt**ü (involute) denir.
:::

::: lean def:scv-involute
:::

İpin $\boldsymbol{\beta}(s)$ temas noktasından itibaren uzunluğu $c - s$'dir, bu yüzden ucu $\boldsymbol{\iota}(s)$ noktasındadır. $\boldsymbol{\iota}' = \mathbf{T} + (c - s)\kappa\mathbf{N} - \mathbf{T} = (c - s)\kappa\mathbf{N}$ olduğundan involüt, $\boldsymbol{\beta}$'nın her teğet doğrusunu dik açıyla keser. $c = 0$ için $(\cos s, \sin s)$ birim çemberinin involütü $(\cos s + s\sin s, \, \sin s - s\cos s)$'dir. Bu, @fig:scv-involute içindeki sol panelde görülür.

::: definition def:scv-evolute (Evolüt)
$\boldsymbol{\beta}$, $\kappa > 0$ olan düzlemsel birim hızlı bir eğri olsun. Eğrilik merkezlerinin oluşturduğu $\mathbf{e}(s) = \boldsymbol{\beta}(s) + \rho(s)\mathbf{N}(s)$ eğrisine $\boldsymbol{\beta}$'nın **evolüt**ü (evolute) denir.
:::

::: lean def:scv-evolute
:::

::: proposition prop:scv-evolute-centres (Evolüt)
$\boldsymbol{\beta}$, bir aralıkta $\kappa > 0$ ve $\kappa' \ne 0$ olan düzlemsel birim hızlı bir eğri olsun. O zaman $\mathbf{e}' = \rho'\mathbf{N}$ olur. Yani evolüt regülerdir, $\mathbf{e}(s)$ noktasındaki teğet doğrusu $\boldsymbol{\beta}$'nın $\boldsymbol{\beta}(s)$ noktasındaki normal doğrusudur ve $s_1$'den $s_2$'ye uzunluğu $\lvert \rho(s_2) - \rho(s_1) \rvert$'dir. $\boldsymbol{\beta}$ eğrisi, kendi evolütünün bir involütüdür.
:::

::: proof
Düzlemsel bir eğri için $\mathbf{N}' = -\kappa\mathbf{T}$ olduğundan $\mathbf{e}' = \mathbf{T} + \rho'\mathbf{N} - \rho\kappa\mathbf{T} = \rho'\mathbf{N}$ olur. $\rho' = -\kappa'/\kappa^2 \ne 0$ olduğundan $\rho'$'nün işareti değişmez ve $\mathbf{e}$ regülerdir; uzunluğu $\int_{s_1}^{s_2} \lvert\rho'\rvert = \lvert \rho(s_2) - \rho(s_1) \rvert$'dir. $\rho' > 0$ olsun; diğer durum işaretler değiştirilerek aynı biçimde yapılır. $\mathbf{e}$'nin $s_1$'den itibaren yay uzunluğu $u = \rho - \rho(s_1)$'dir ve birim teğeti $\mathbf{N}$'dir. $\mathbf{e}$'nin $c = -\rho(s_1)$ sabitiyle involütü $\mathbf{e} + (c - u)\mathbf{N} = \mathbf{e} - \rho\mathbf{N} = \boldsymbol{\beta}$'dır.
:::

::: lean prop:scv-evolute-centres
:::

Demek ki evolüt, bütün normal doğruların teğet olduğu eğridir ve eğri, evolütünden açılan bir ipin ucudur. Evolütün, $\kappa' = 0$ olan yerde, yani eğrinin bir tepe noktasında bir sivri noktası vardır. $x = t$ ile parametrize edilen $y = x^2/2$ parabolü için eğrilik merkezi $(-t^3, \, 1 + 3t^2/2)$'dir (@exr:scv-evolute-parabola). Bu, sivri noktası $t = 0$ tepe noktasında olan bir yarı kübik paraboldür. Bu, @fig:scv-involute içindeki sağ panelde görülür.

::: figure fig:scv-involute {fig=g3-scv-involute width=1.0}
Solda: birim çemberin involütü ve çembere teğet beş ip. Sağda: $y = x^2/2$ parabolü, normal doğrularından bazıları ve bütün normal doğruların teğet olduğu evolütü $(-t^3, 1 + 3t^2/2)$.
:::

::: check chk:scv-special
1. Yarıçapı $r$ olan bir küre üzerindeki bir eğrinin eğriliği sabit bir $\kappa$ olsun. Eğrinin $\kappa \ge 1/r$ olan bir çember olduğunu gösterin.
2. $(t, t^2, t^3)$ burulmuş kübiği bir genel helis midir?
3. Yarıçapı $R$ olan çemberin evolütünü bulun.
:::
