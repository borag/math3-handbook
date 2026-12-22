---
title: Hız olarak teğet vektörler
source: content/G4-manifolds/02-tangent-spaces/02-tgt-velocities.md
source_hash: "d521627b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir manifold üzerinde teğet vektörleri tanımlamadan önce, cevabı zaten bildiğimiz bir duruma bakıyoruz. $S^2$ küresi $\mathbb{R}^3$ içinde durur ve N2 onun teğet uzayını eğrilerin hızları üzerinden tanımlamıştı. Bu kısım o uzayı hesaplar, sonra bir teğet vektörün $\mathbb{R}^3$ olmadan söylenebilecek ne yaptığını sorar.

## Küre üzerindeki eğrilerin hızları

N2, bir $\mathbf{v} \in \mathbb{R}^3$ vektörü, $S^2$ içinde $\boldsymbol{\gamma}(0) = \mathbf{p}$ olan bir $\boldsymbol{\gamma}$ eğrisinin $\boldsymbol{\gamma}'(0)$ hızı olduğunda, onu $\mathbf{p}$ noktasında $S^2$'ye teğet sayar. Bu vektörler seviye kümesinin [[tangent-space-level-set|teğet uzayı]] $T_{\mathbf{p}}S^2$'yi oluşturur (@def:tangent-space-level-set).

::: example ex:tgt-sphere-velocities (Kürenin teğet düzlemi)
$\mathbf{p} \in S^2$ olsun. O zaman $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp = \{ \mathbf{v} \in \mathbb{R}^3 : \mathbf{p} \cdot \mathbf{v} = 0 \}$.

Önce, her hız $\mathbf{p}$'ye diktir. $\boldsymbol{\gamma}$, $S^2$ içinde bir eğri ise her $t$ için $\boldsymbol{\gamma}(t) \cdot \boldsymbol{\gamma}(t) = 1$ olur. $0$ noktasındaki türev $2\boldsymbol{\gamma}(0) \cdot \boldsymbol{\gamma}'(0) = 0$ verir, yani $\mathbf{p} \cdot \boldsymbol{\gamma}'(0) = 0$.

İkinci olarak, $\mathbf{v} \perp \mathbf{p}$ olan her $\mathbf{v}$ bir hızdır. $\mathbf{v} = \mathbf{0}$ için sabit eğriyi alın. $\mathbf{v} \ne \mathbf{0}$ için büyük çember
$$ \boldsymbol{\gamma}(t) = \cos(t \lVert \mathbf{v} \rVert) \, \mathbf{p} + \sin(t \lVert \mathbf{v} \rVert) \, \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert} $$ {#eq:tgt-great-circle}
$S^2$ içinde yer alır, çünkü $\mathbf{p}$ ve $\mathbf{v}/\lVert \mathbf{v} \rVert$ ortonormaldir. Bu eğri için $\boldsymbol{\gamma}(0) = \mathbf{p}$ ve $\boldsymbol{\gamma}'(0) = \lVert \mathbf{v} \rVert \, \mathbf{v}/\lVert \mathbf{v} \rVert = \mathbf{v}$ olur.
:::

Demek ki $S^2$'nin $\mathbf{p}$ noktasındaki teğet uzayı $\mathbf{0}$'dan geçen bir düzlemdir ve onun ötelenmişi $\mathbf{p} + \mathbf{p}^\perp$ küreye $\mathbf{p}$ noktasında değer. @fig:tgt-velocities içindeki resim, bir noktadan geçen üç eğriyi ve hızlarını gösterir. Birçok eğrinin hızı aynıdır: bir büyük çember, bir küçük çember ve dolambaçlı bir eğri $\mathbf{p}$'den aynı $\mathbf{v}$ ile ayrılabilir. Teğet vektör, eğrinin yalnızca birinci mertebeden davranışını tutar.

::: figure fig:tgt-velocities {fig=g4-tgt-velocities width=0.9}
$S^2$'nin bir $\mathbf{p}$ noktasından geçen üç eğri: bir büyük çember, bir enlem çemberi ve dolanıp giden üçüncü bir eğri. Bunların $\mathbf{p}$ noktasındaki hızları, $\mathbf{p}$'de çizilen $\mathbf{p}^\perp$ düzlemi içinde yer alır. Büyük çember ile üçüncü eğri $\mathbf{p}$'den aynı hızla ayrılır.
:::

Aynı ispat $S^n \subseteq \mathbb{R}^{n+1}$ için de işler. Bu, N2'deki @prop:tangent-space-kernel önermesinin bir durumudur: $S^n$, $g(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$ fonksiyonunun $g = 1$ seviye kümesidir ve $\ker Dg(\mathbf{p}) = \ker (2\mathbf{p}^{\mathsf T}) = \mathbf{p}^\perp$ olur.

## Bir hızın bir fonksiyona yaptığı

Bir hız fonksiyonların türevini alabilir. $f$, $\mathbb{R}^3$'ün $S^2$'yi içeren bir açık kümesinde pürüzsüz olsun ve $\boldsymbol{\gamma}$, $S^2$ içinde $\boldsymbol{\gamma}(0) = \mathbf{p}$ ve $\boldsymbol{\gamma}'(0) = \mathbf{v}$ olan bir eğri olsun. Zincir kuralına göre şu eşitlik vardır:
$$ \frac{d}{dt} f\big( \boldsymbol{\gamma}(t) \big) \Big|_{t = 0} = \nabla f(\mathbf{p}) \cdot \mathbf{v} = D_{\mathbf{v}} f(\mathbf{p}) , $$ {#eq:tgt-velocity-derivative}
ve bu, $f$'nin $\mathbf{p}$ noktasında $\mathbf{v}$ boyunca [[directional-derivative|yönlü türevi]]dir (@def:directional-derivative). Sayı yalnızca $\mathbf{v}$'ye bağlıdır, eğriye bağlı değildir. Ayrıca yalnızca $f$'nin küre üzerindeki değerlerine bağlıdır: $S^2$ üzerinde aynı olan iki fonksiyonun, $S^2$ içindeki her eğri boyunca türevleri aynıdır.

::: example ex:tgt-height-velocity (Bir eğri boyunca yükseklik fonksiyonu)
$f(x, y, z) = z$ fonksiyonunu ve ekvator üzerindeki $\mathbf{p} = (1, 0, 0)$ noktasını alın. $\mathbf{v} = (0, a, b) \in \mathbf{p}^\perp$ için @eq:tgt-velocity-derivative, $D_{\mathbf{v}} f(\mathbf{p}) = b$ verir. $g(x, y, z) = z + x^2 + y^2 + z^2 - 1$ fonksiyonu $S^2$ üzerinde $f$ ile aynıdır ve onun için de $\nabla g(\mathbf{p}) \cdot \mathbf{v} = (2, 0, 1) \cdot (0, a, b) = b$ olur. Ama teğet olmayan $\mathbf{w} = (1, 0, 0)$ boyunca $f$ ve $g$'nin türevleri $0$ ve $2$'dir.
:::

Böylece $\mathbf{p}$ noktasındaki bir $\mathbf{v}$ teğet vektörü, $S^2$ üzerindeki pürüzsüz fonksiyonlar üzerinde $f \mapsto D_{\mathbf{v}} f(\mathbf{p})$ dönüşümünü verir. Bu dönüşümün iki özelliği vardır. $f$'ye göre doğrusaldır. Çarpım kuralına uyar:
$$ D_{\mathbf{v}}(fg)(\mathbf{p}) = f(\mathbf{p}) \, D_{\mathbf{v}} g(\mathbf{p}) + g(\mathbf{p}) \, D_{\mathbf{v}} f(\mathbf{p}) . $$ {#eq:tgt-product-rule}
Üstelik farklı vektörler farklı dönüşümler verir: $S^2$'ye kısıtlanmış $x^i$ koordinat fonksiyonunun $\mathbf{v}$ boyunca türevi $v^i$'dir, yani dönüşüm $\mathbf{v}$'nin her koordinatını geri verir.

## Projektif düzlemle ilgili sorun

Şimdi aynısını $\mathbb{R}P^2$ üzerinde deneyin. Noktaları $\mathbb{R}^3$ içinde $\mathbf{0}$'dan geçen doğrulardır ve $\mathbb{R}P^2$ hiçbir $\mathbb{R}^N$'nin alt kümesi olarak verilmemiştir. Bir $\gamma \colon (-\delta, \delta) \to \mathbb{R}P^2$ eğrisinin bir vektör olarak $\gamma'(0)$ türevi yoktur, çünkü noktalarını birbirinden çıkaracağımız bir vektör uzayı yoktur. Bir harita seçip $\varphi \circ \gamma$ eğrisinin $\mathbb{R}^2$ içindeki hızını kullanabiliriz. Ama o zaman cevap haritaya bağlı olur ve haritadan haritaya nasıl değiştiğini açıklamamız gerekir.

Üç çıkış yolu vardır ve üçü de kitaplarda geçer.

1. *Haritalarda hızlar.* Bir teğet vektör, $p$'den geçen ve bir haritada, dolayısıyla bütün haritalarda hızları aynı olan eğrilerin bir sınıfıdır. Bu, resme en yakın olandır.
2. *Haritalarda vektörler.* Bir teğet vektör, $p$ noktasındaki her $\varphi$ haritası için $\mathbf{v}_\psi = D(\psi \circ \varphi^{-1})(\varphi(p)) \, \mathbf{v}_\varphi$ olacak şekilde bir $\mathbf{v}_\varphi \in \mathbb{R}^n$ vektörü veren bir kuraldır. Bu, fizik kitaplarının tanımıdır.
3. *Türetmeler.* Bir teğet vektör, pürüzsüz fonksiyonlar üzerinde $p$ noktasında @eq:tgt-product-rule çarpım kuralına uyan bir doğrusal dönüşümdür. Yalnızca $C^\infty(M)$ kullanır; harita ve eğri gerekmez.

Hiçbir seçim gerektirmediği için, Chevalley'nin yaptığı gibi [@chevalley1946] üçüncü yolu izliyoruz. @sec:tgt-derivations kısmında türetmeleri tanımlıyor ve bunların $n$ boyutlu bir vektör uzayı oluşturduğunu ispatlıyoruz. Ardından @sec:tgt-differential kısmında öteki iki yolun aynı uzayı verdiğini gösteriyoruz. Bir eğrinin her hızı bir türetmedir ve her türetmenin her haritada, ikinci yolun kuralıyla değişen bir vektörü vardır. $S^2$ için $\mathbf{p}^\perp$ düzlemini geri buluruz.

::: check chk:tgt-velocities
1. $x^2 + y^2 = 1$ çemberinin $(0, 1)$ noktasındaki teğet uzayını ve orada hızı $(3, 0)$ olan bir eğriyi bulun.
2. $f(x, y, z) = xy$, $\mathbf{p} = (0, 0, 1)$ ve $\mathbf{v} = (1, 2, 0)$ için $D_{\mathbf{v}} f(\mathbf{p})$ değerini hesaplayın. $f(x, y, z) = xyz$ için cevap aynı mı?
3. $\mathbf{p} \in S^2$ olsun ve $\mathbf{v} \in \mathbf{p}^\perp$ bir birim vektör olsun. @eq:tgt-great-circle ifadesinin $t = 0$ noktasındaki ikinci türevi nedir?
:::
