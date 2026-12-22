---
title: Normal eğrilik
source: content/G3-curves-and-surfaces/05-gauss-map/03-gmap-normal-curvature.md
source_hash: "1bac6342"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yüzey üzerindeki bir eğri iki nedenle bükülür. Eğri, bir enlem çemberinin küre üzerinde büküldüğü gibi, yüzeyin içinde bükülebilir; bir de yüzeyin kendisi uzayda büküldüğü için bükülür. İkinci neden normal eğriliği verir. Normal eğrilik, eğrinin teğet doğrultusuna bağlıdır, başka hiçbir şeye bağlı değildir.

## Bir eğrinin normal eğriliği

Bu bölümde $\mathbf{N}$ yüzeyin normalidir. Bu yüzden bir eğrinin asal normaline $\mathbf{n}$ diyoruz, yani Bölüm 1'deki Frenet çatısında $\mathbf{N}$ denen vektöre. $\boldsymbol{\alpha}$, $S$ üzerinde yay uzunluğu ile parametrelenmiş bir eğri olsun. $\boldsymbol{\alpha}(0) = \mathbf{p}$ ve birim teğet $\mathbf{T} = \boldsymbol{\alpha}'(0)$ olsun. Eğrinin [[curvature|eğriliği]] $\kappa$'nın sıfırdan farklı olduğu yerde $\boldsymbol{\alpha}'' = \kappa\,\mathbf{n}$ olur.

::: definition def:gmap-normal-curvature (Normal eğrilik)
İvmenin yüzeyin normali yönündeki bileşenine, $\boldsymbol{\alpha}$ eğrisinin $\mathbf{p}$ noktasındaki **normal eğrilik** (normal curvature) denir:
$$ k_n = \langle \boldsymbol{\alpha}''(0), \mathbf{N}(\mathbf{p}) \rangle = \kappa \cos\theta , $$ {#eq:gmap-kn}
Burada $\theta$, $\mathbf{n}$ ile $\mathbf{N}(\mathbf{p})$ arasındaki açıdır. $\kappa = 0$ olduğunda $k_n = 0$ olur.
:::

::: lean def:gmap-normal-curvature
:::

Normal eğrilik, eğrinin $\mathbf{T}$ doğrultusunda yandan görülen eğriliğidir: ivmesi $\mathbf{N}$ doğrusu üzerine izdüşürülür. $\boldsymbol{\alpha}''$ vektörünün kalan kısmı teğet düzlemde yer alır ve Bölüm 8 onu jeodezik eğrilik olarak inceler. $\mathbf{N}$ gibi $k_n$ sayısı da yönlendirmeyle birlikte işaret değiştirir.

## Meusnier teoremi

Her $s$ için $\boldsymbol{\alpha}'(s)$ teğeti, $\mathbf{N}(\boldsymbol{\alpha}(s))$ ile ortogonaldir. $\langle \boldsymbol{\alpha}', \mathbf{N} \circ \boldsymbol{\alpha} \rangle = 0$ ifadesinin $s = 0$ noktasındaki türevi $\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle + \langle \mathbf{T}, d\mathbf{N}_{\mathbf{p}}(\mathbf{T}) \rangle = 0$ olur, dolayısıyla
$$ k_n = -\langle d\mathbf{N}_{\mathbf{p}}(\mathbf{T}), \mathbf{T} \rangle = II_{\mathbf{p}}(\mathbf{T}) . $$ {#eq:gmap-kn-second}
Sağ taraf yalnızca $\mathbf{T}$'ye bağlıdır. Bu, aşağıdaki teoremin ilk yarısıdır; teoremi @fig:gmap-meusnier içindeki resim gösterir.

::: theorem thm:gmap-meusnier (Meusnier)
$S$ üzerinde $\mathbf{p}$ noktasından geçen ve birim teğeti aynı $\mathbf{T}$ olan bütün eğrilerin normal eğriliği aynıdır ve $II_{\mathbf{p}}(\mathbf{T})$'ye eşittir. $k_n = II_{\mathbf{p}}(\mathbf{T}) \ne 0$ ise, $\kappa \ne 0$ olan bu eğrilerin hepsinin $\mathbf{p}$ noktasındaki oskülatör çemberleri, merkezi $\mathbf{p} + \mathbf{N}(\mathbf{p})/k_n$ ve yarıçapı $1/\lvert k_n \rvert$ olan küre üzerinde yer alır.
:::

::: proof
İlk ifade @eq:gmap-kn-second eşitliğidir. İkincisi için $\boldsymbol{\alpha}$, $\kappa \ne 0$ olan böyle bir eğri olsun ve $\mathbf{c} = \mathbf{p} + \mathbf{n}/\kappa$ onun [[osculating-circle|oskülatör çemberinin]] merkezi olsun. Çemberin yarıçapı $\rho = 1/\kappa$ olup çember, $\mathbf{p}$ noktasından geçen ve $\mathbf{T}$ ile $\mathbf{n}$ tarafından gerilen düzlemdedir. $\mathbf{o} = \mathbf{p} + \mathbf{N}/k_n$ ve $R = 1/\lvert k_n \rvert$ olsun. $\mathbf{o} - \mathbf{c} = \mathbf{N}/k_n - \mathbf{n}/\kappa$ vektörü $\mathbf{T}$ ile ortogonaldir ve @eq:gmap-kn gereğince
$$ \langle \mathbf{o} - \mathbf{c}, \mathbf{n} \rangle = \frac{\cos\theta}{k_n} - \frac{1}{\kappa} = 0 . $$
Yani $\mathbf{o} - \mathbf{c}$, çemberin düzlemiyle ortogonaldir. Çemberin her $\mathbf{q}$ noktası için $\lVert \mathbf{q} - \mathbf{o} \rVert^2 = \rho^2 + \lVert \mathbf{c} - \mathbf{o} \rVert^2$ olur ve
$$ \lVert \mathbf{c} - \mathbf{o} \rVert^2 = \frac{1}{\kappa^2} - \frac{2\cos\theta}{\kappa k_n} + \frac{1}{k_n^2} = \frac{1}{k_n^2} - \frac{1}{\kappa^2} , $$
yine $\cos\theta = k_n/\kappa$ olduğundan. Böylece $\lVert \mathbf{q} - \mathbf{o} \rVert^2 = R^2$ elde edilir.
:::

::: lean thm:gmap-meusnier
:::

Teoremdeki küre, $\mathbf{p}$ noktasında $\mathbf{T}$ doğrultusundaki Meusnier küresidir. İfadenin iki yarısına da çoğu zaman **Meusnier teoremi** (Meusnier's theorem) denir. Bir eğrinin eğrilik yarıçapı $1/\kappa = \cos\theta / k_n$, $\theta = 0$ olduğunda, yani oskülatör düzlemi $\mathbf{N}$'yi içerdiğinde en büyüktür. $\mathbf{N}$'den $\theta$ açısı kadar yatık olan bir düzlem yüzeyi, eğriliği normal kesitinkinin $1/\cos\theta$ katı olan, yani daha fazla bükülen bir eğri boyunca keser.

::: figure fig:gmap-meusnier {fig=g3-gmap-meusnier width=1.0}
$z = x^2/2 + y^2/5$ paraboloidinde en alçak nokta $\mathbf{p}$'de, $\mathbf{T} = (1, 0, 0)$ doğrultusunda ve $k_n = 1$ iken Meusnier teoremi. Solda: teğet doğrudan geçen ve $\mathbf{N}$'den $0^\circ$, $35^\circ$ ve $60^\circ$ açı yapan düzlemlerin kesitleri ve oskülatör çemberleri (kesikli çizgi); çemberler $\mathbf{p} + \mathbf{N}$ merkezli $1$ yarıçaplı küre üzerindedir. Sağda: $\mathbf{T}$ boyunca bakış; çemberler kürenin bir büyük çemberinin kirişleridir.
:::

## Normal kesitler

$\theta = 0$ olan eğri, $\mathbf{N}$'yi içeren düzlemin kestiği eğridir. Her birim $\mathbf{T} \in T_{\mathbf{p}}S$ için, $\mathbf{p}$ noktasından geçen ve $\mathbf{T}$ ile $\mathbf{N}(\mathbf{p})$ tarafından gerilen düzlem, $\mathbf{T}$ doğrultusundaki [normal düzlem]{.idx}dir ve onun $S$ üzerindeki eğrisi [normal kesit]{.idx}tir.

::: proposition prop:gmap-normal-sections (Normal kesitler)
$\mathbf{p}$ yakınında, $\mathbf{T}$ doğrultusundaki normal düzlem $S$ yüzeyini, $\mathbf{p}$ noktasından geçen ve teğeti $\mathbf{T}$ olan regüler bir eğri boyunca keser. Bu eğrinin $\mathbf{p}$ noktasındaki eğriliği $\lvert II_{\mathbf{p}}(\mathbf{T}) \rvert$'dir. $II_{\mathbf{p}}(\mathbf{T}) \ne 0$ iken eğri, $II_{\mathbf{p}}(\mathbf{T}) > 0$ ise $\mathbf{N}$'ye doğru, $II_{\mathbf{p}}(\mathbf{T}) < 0$ ise $\mathbf{N}$'den uzağa doğru bükülür.
:::

::: proof
@prop:gmap-height içindeki koordinatları kullanın: $S$, $\mathbf{p} = \mathbf{0}$ yakınında $h$ fonksiyonunun grafiğidir ve $\mathbf{T} = (\cos\phi, \sin\phi, 0)$ yazılır. Normal düzlem, $(t\cos\phi, t\sin\phi, z)$ noktalarının kümesidir. Grafiğin bir noktası ancak ve ancak $0$ yakınındaki bir $t$ için şu biçimdeyse bu düzlemdedir:
$$ \boldsymbol{\beta}(t) = \big( t\cos\phi, \ t\sin\phi, \ h(t\cos\phi, t\sin\phi) \big) , $$
Ayrıca $\boldsymbol{\beta}$ regüler bir eğridir. $t = 0$ noktasında $\boldsymbol{\beta}'(0) = \mathbf{T}$ birim vektördür ve @eq:gmap-height gereğince $\boldsymbol{\beta}''(0) = (0, 0, II_{\mathbf{p}}(\mathbf{T}))$ olur. Dolayısıyla $\boldsymbol{\beta}''(0) \times \boldsymbol{\beta}'(0)$ vektörünün uzunluğu $\lvert II_{\mathbf{p}}(\mathbf{T}) \rvert$'dir ve bu, $t = 0$ noktasındaki eğriliktir (@thm:scv-any-parameter). İvme, $II_{\mathbf{p}}(\mathbf{T})$'nin işaretine göre $+\mathbf{N}$ ya da $-\mathbf{N}$ yönünü gösterir.
:::

@fig:gmap-normal-sections içindeki resim, $z = (x^2 - y^2)/2$ eyerinin orijindeki normal kesitlerini gösterir. Orada $II(\cos\phi, \sin\phi, 0) = \cos^2\phi - \sin^2\phi = \cos 2\phi$ olur. Bu yüzden kesitler $\lvert\phi\rvert < 45^\circ$ için yukarı doğru bükülür, $45^\circ$'de ikinci mertebeye kadar düzdür ve bunun ötesinde aşağı doğru bükülür.

::: figure fig:gmap-normal-sections {fig=g3-gmap-normal-sections width=1.0}
Solda: $z = (x^2 - y^2)/2$ eyerinin orijindeki normal kesitleri; doğrultular $x$ ekseninden $0^\circ$, $30^\circ$, $45^\circ$, $60^\circ$ ve $90^\circ$ açı yapıyor. Sağda: her kesit kendi düzleminde çizilmiştir; $z = \cos(2\phi)\,t^2/2$ parabolünün tepe noktasındaki eğriliği $\lvert\cos 2\phi\rvert$'dir.
:::

Yani normal kesitlerin eğriliklerini işaretleriyle birlikte bildiğimizde, $\mathbf{p}$ noktasındaki ikinci temel formu da biliriz. Bir sonraki kısım, bu eğriliklerin hangi doğrultularda en büyük ve en küçük olduğunu sorar.

::: check chk:gmap-normal-curvature
1. Dışa doğru normali olan $x^2 + y^2 = r^2$ silindirinde, $t \mapsto (r\cos t, r\sin t, ct)$ helisinin normal eğriliğini bulun.
2. Birim küre üzerindeki bir eğrinin bir noktadaki eğriliği $\kappa = 2$'dir. Oskülatör düzlemi kürenin normaliyle hangi açıyı yapar?
:::
