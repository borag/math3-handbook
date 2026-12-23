---
title: "Ricci eğriliği ve ayrışım"
source: content/G8-riemannian-geometry/04-curvature/04-rcur-ricci.md
source_hash: "19d6a86b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:rcur-ricci (Ricci eğriliği ve skaler eğrilik)
$\operatorname{Ric}(Y, Z) = \operatorname{tr} \big( X \mapsto R(X, Y) Z \big)$ çift doğrusal formuna **Ricci eğriliği** (Ricci curvature), onun izine **skaler eğrilik** (scalar curvature) denir. $T_pM$'nin ortonormal bir tabanında
$$ \operatorname{Ric}(Y, Z) = \sum_i \langle R(e_i, Y) Z, e_i \rangle , \qquad \operatorname{scal} = \sum_j \operatorname{Ric}(e_j, e_j) . $$ {#eq:rcur-ricci}
Bir $\lambda$ sabiti için $\operatorname{Ric} = \lambda g$ olan bir metriğe **Einstein metriği** (Einstein metric) denir.
:::

@prop:rcur-symmetries önermesinin 3\. maddesi gereğince $\operatorname{Ric}$ formu simetriktir. $e_1 = v$ bir birim vektör ise
$$ \operatorname{Ric}(v, v) = \sum_{i \ge 2} K(e_i, v) , \qquad \operatorname{scal} = \sum_{i \ne j} K(e_i, e_j) . $$ {#eq:rcur-averages}
Demek ki $\operatorname{Ric}(v, v)$, $K$'nin $v$'yi içeren düzlemler üzerindeki ortalamasının $n - 1$ katıdır ve skaler eğrilik bütün çiftler üzerinden bir toplamdır. $n = 2$ için bunlar $\operatorname{Ric} = K g$ ve $\operatorname{scal} = 2K$'dir. $k$ sabit eğriliği için $\operatorname{Ric} = (n-1) k \, g$ ve $\operatorname{scal} = n(n-1) k$ elde ederiz.

::: example ex:rcur-einstein-product (Düzlemleri farklı olan bir Einstein metriği)
$S^2 \times S^2$'de iki çarpandan bir $e_1, e_2, f_1, f_2$ ortonormal tabanı alın. Yalnızca $e_1, e_2$'nin ve $f_1, f_2$'nin düzlemlerinin eğriliği $1$'dir, öbür dördününki $0$'dır. Dolayısıyla $\operatorname{Ric}(e_i, e_i) = \operatorname{Ric}(f_i, f_i) = 1$'dir. $R$ çarpanların tensörlerinin toplamı olduğundan karışık terimler de sıfırdır. Demek ki $\operatorname{Ric} = g$'dir. Metrik bir Einstein metriğidir, ama kesit eğriliği $0$'dan $1$'e kadar bütün değerleri alır. $n = 3$ için bu olamaz (@exr:rcur-einstein-three).
:::

## İkinci Bianchi özdeşliği

$\nabla R$ ve $\nabla \operatorname{Ric}$ türevleri @prop:lcc-induced içindeki çarpım kuralıyla tanımlanır. Dolayısıyla $(\nabla_X R)(Y, Z)W$, $\nabla_X (R(Y, Z) W)$ eksi $\nabla_X$'in $Y$'ye, $Z$'ye ve $W$'ye uygulandığı üç terimdir. $\operatorname{Ric}$'in diverjansı, $(\operatorname{div} \operatorname{Ric})(Z) = \sum_i (\nabla_{e_i} \operatorname{Ric})(e_i, Z)$ $1$-formudur.

::: theorem thm:rcur-bianchi (İkinci Bianchi özdeşliği)
Bir noktadaki bütün $X, Y, Z, W$ vektörleri için
$$ (\nabla_X R)(Y, Z) W + (\nabla_Y R)(Z, X) W + (\nabla_Z R)(X, Y) W = 0 . $$ {#eq:rcur-bianchi}
Bunun sonucu olarak $\operatorname{div} \operatorname{Ric} = \frac{1}{2} \, d \operatorname{scal}$'dir.
:::

::: proof
$p$'de normal koordinatlar alın (@prop:rgeo-normal-coordinates). Bu koordinatlarda $p$'de $g_{ij} = \delta_{ij}$ ve $\nabla_i \partial_j = 0$'dır. Doğrusallık gereğince $X, Y, Z, W$, $\partial_i, \partial_j, \partial_k, \partial_l$ olsun. $p$'de $\nabla R$'deki üç ek terim sıfırdır, dolayısıyla
$$ (\nabla_i R)(\partial_j, \partial_k) \partial_l = \nabla_i \nabla_j \nabla_k \partial_l - \nabla_i \nabla_k \nabla_j \partial_l \quad \text{şu noktada: } p . $$
Devirli iki terimi ekleyin ve altı çarpımı son indislerine göre toplayın. $\nabla_k$ ile biten ikisi $\nabla_i \nabla_j \nabla_k \partial_l - \nabla_j \nabla_i \nabla_k \partial_l = R(\partial_i, \partial_j)(\nabla_k \partial_l)$'dir. $R$ bir tensör olduğundan ve $p$'de $\nabla_k \partial_l = 0$ olduğundan bu, $p$'de $0$'dır. Öbür iki çift de aynı nedenle sıfırdır.

İkinci iddia için, $\nabla_{\partial_m} R$'nin $p$'deki bileşenlerini $R_{ijkl;m}$ ile gösterin. @eq:rcur-ricci gereğince $\operatorname{Ric}_{jk} = \sum_i R_{ijki}$'dir. $R_{jkli;i} + R_{kili;j} + R_{ijli;k} = 0$ eşitliğinde $l = k$ koyun ve $i$ ile $k$ üzerinden toplayın. $\nabla g = 0$ olduğundan kovaryant türev izlerle değişmelidir. Simetriler gereğince $\sum_k R_{jkki} = \operatorname{Ric}_{ji}$, $\sum_{i,k} R_{kiki} = -\operatorname{scal}$ ve $\sum_i R_{ijki} = \operatorname{Ric}_{jk}$'dir. Dolayısıyla $\sum_i \operatorname{Ric}_{ij;i} - \partial_j \operatorname{scal} + \sum_k \operatorname{Ric}_{jk;k} = 0$'dır. İki toplam eşittir ve her biri $\operatorname{div} \operatorname{Ric}$'in $j$-inci bileşenidir.
:::

$n \ge 3$ için, yalnızca bir fonksiyon istediğinizde bile $\lambda$ çarpanı sabittir. Bu, **eğrilik üzerine Schur teoremi**dir (Schur's theorem on curvature).

::: theorem thm:rcur-schur (Schur teoremi)
$M$ bağlantılı ve $n \ge 3$ olsun.

1. Bir $\lambda \colon M \to \mathbb{R}$ fonksiyonu için $\operatorname{Ric} = \lambda g$ ise $\lambda$ sabittir ve $g$ bir Einstein metriğidir.
2. Her $p$ noktasında bütün düzlemlerin kesit eğriliği aynı $k(p)$ sayısı ise $k$ sabittir.
:::

::: proof
1 için iz alın: $\operatorname{scal} = n\lambda$. $\nabla g = 0$ olduğundan $(\operatorname{div}(\lambda g))(Z) = \sum_i (e_i \lambda) \langle e_i, Z \rangle = d\lambda(Z)$'dir. Dolayısıyla @thm:rcur-bianchi, $d\lambda = \frac{n}{2} \, d\lambda$ olduğunu söyler. $n \ne 2$ için bu $d\lambda = 0$ verir ve bağlantılı bir manifold üzerinde $\lambda$ sabittir.

2 için @cor:rcur-constant, $\operatorname{Ric} = (n-1) k \, g$ verir. 1 gereğince $(n-1)k$ fonksiyonu sabittir.
:::

İki koşul da gereklidir. $n = 2$ için 2\. maddenin varsayımı boştur. Yarıçapları farklı iki ayrık küre üzerinde $k$ sabit değildir.

## Eğrilik operatörü

1 ve 3 simetrileri gereğince şu eşitlikleri sağlayan tek bir $\hat{R} \colon \Lambda^2 T_pM \to \Lambda^2 T_pM$ doğrusal dönüşümü vardır:
$$ \langle \hat{R}(x \wedge y), z \wedge w \rangle = R(x, y, w, z) , \qquad \langle x \wedge y, z \wedge w \rangle = \langle x, z \rangle \langle y, w \rangle - \langle x, w \rangle \langle y, z \rangle . $$ {#eq:rcur-operator}
Bu dönüşüme **eğrilik operatörü** (curvature operator) denir. Simetriktir, dolayısıyla özvektörlerinden oluşan bir ortonormal taban vardır. Ortonormal $x, y$ için $K(x, y) = \langle \hat{R}(x \wedge y), x \wedge y \rangle$'dir. Demek ki $p$'deki kesit eğrilikleri $\hat{R}$'nin en küçük ve en büyük özdeğerleri arasındadır. Sabit eğrilik için $\hat{R} = k \cdot 1$'dir. $S^2 \times S^2$'de özdeğerler $1, 1, 0, 0, 0, 0$'dır. $n \ge 4$ için $\Lambda^2 T_pM$'nin bazı birim elemanları bir $x \wedge y$ çarpımı değildir, dolayısıyla kesit eğrilikleri iki uç özdeğere ulaşmayabilir.

## Tensörün üç kısmı

$\operatorname{Ric}$, $R$'nin ne kadarını bilir? $V$ üzerindeki $h, k$ simetrik çift doğrusal formları için şöyle olsun:
$$ (h \odot k)(x, y, z, w) = h(x, w) k(y, z) + h(y, z) k(x, w) - h(x, z) k(y, w) - h(y, w) k(x, z) . $$ {#eq:rcur-odot}
Bu form $\mathcal{R}(V)$'dedir. Eğriliğin sabit ve $c$ olması $R = \frac{c}{2} \, g \odot g$ demektir.

::: proposition prop:rcur-decomposition (Skaler kısım, Ricci kısmı ve Weyl kısmı)
$n \ge 3$ olsun. Şu eşitliği sağlayan tek bir $P$ simetrik formu ve Ricci formu $0$ olan tek bir $W \in \mathcal{R}(T_pM)$ vardır:
$$ R = P \odot g + W , \qquad P = \frac{1}{n-2} \Big( \operatorname{Ric} - \frac{\operatorname{scal}}{2(n-1)} \, g \Big) . $$ {#eq:rcur-decomposition}
Bu türden $W$ formları, boyutu $\frac{1}{12} n(n+1)(n+2)(n-3)$ olan bir uzay oluşturur. Bu boyut $n = 3$ için $0$, $n = 4$ için $10$'dur.
:::

::: proof
$\operatorname{Ric}(T)$, $T \in \mathcal{R}(T_pM)$'nin Ricci formu olsun. Simetrik $h$ için $h \odot g$'de $x = w = e_i$ koyun ve toplayın. Bu şunu verir:
$$ \operatorname{Ric}(h \odot g) = (\operatorname{tr} h) \, g + n h - h - h = (\operatorname{tr} h) \, g + (n-2) h . $$ {#eq:rcur-ricci-odot}
Bu $0$ ise izi olan $(2n - 2) \operatorname{tr} h$ de $0$'dır, dolayısıyla $n \ge 3$ için $\operatorname{tr} h = 0$ ve $h = 0$'dır. Demek ki $h \mapsto \operatorname{Ric}(h \odot g)$, simetrik formlardan kendilerine birebir bir doğrusal dönüşümdür ve birebir örtendir. Dolayısıyla tek bir $P$ için $\operatorname{Ric}(P \odot g) = \operatorname{Ric}$'tir ve o zaman $W = R - P \odot g$'dir. Verilen $P$ için $\operatorname{tr} P = \frac{\operatorname{scal}}{2(n-1)}$'dir ve @eq:rcur-ricci-odot bunu doğrular.

Demek ki $\mathcal{R}(T_pM)$'den simetrik formlara $\operatorname{Ric}$ dönüşümü örtendir. Çekirdeğinin boyutu $\frac{1}{12} n^2(n^2 - 1) - \frac{1}{2} n(n+1) = \frac{1}{12} n(n+1)(n^2 - n - 6)$'dır ve $n^2 - n - 6 = (n+2)(n-3)$'tür.
:::

$W$ kısmına **Weyl eğrilik tensörü** (Weyl curvature tensor) denir. $P$'yi bir kez daha, $g$'nin bir katına ve izi $0$ olan bir forma ayırabiliriz. $\operatorname{Ric}_0 = \operatorname{Ric} - \frac{\operatorname{scal}}{n} \, g$ ile
$$ R = \frac{\operatorname{scal}}{2n(n-1)} \, g \odot g + \frac{1}{n-2} \operatorname{Ric}_0 \odot \, g + W . $$ {#eq:rcur-three-parts}
Bir metrik ancak ve ancak ikinci kısım $0$ ve $\operatorname{scal}$ sabit ise bir Einstein metriğidir. $n = 3$ için $W = 0$'dır, dolayısıyla $\operatorname{Ric}$, $R$'yi belirler. $n \ge 4$ için belirlemez: $S^2 \times S^2$ için de yarıçapı uygun olan bir küre için de $\operatorname{Ric} = g$'dir. Kısım 4.7, $g \mapsto e^{2u} g$ değişiminin $W$'yi yalnızca $e^{2u}$ ile çarptığını gösterir.

::: check chk:rcur-ricci
1. $S^2 \times \mathbb{R}$'nin $\operatorname{Ric}$'ini ve $\operatorname{scal}$'ini hesaplayın. Metriği bir Einstein metriği midir?
2. $\operatorname{Ric} = g$ olan bir $S^4(r)$ küresinin yarıçapı nedir?
3. @thm:rcur-schur ispatı $n \ne 2$ olmasını nerede kullanır?
:::
