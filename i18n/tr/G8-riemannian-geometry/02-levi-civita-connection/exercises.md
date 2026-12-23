---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/02-levi-civita-connection/exercises.md
source_hash: "716b0852"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lcc-half-space {level=1}
$z > 0$ üzerinde $g = (dx^2 + dy^2 + dz^2)/z^2$'nin Christoffel sembollerini @eq:lcc-christoffel ile hesaplayın.
:::

::: exercise exr:lcc-meridian {level=1}
Birim küre üzerinde bir vektörü kuzey kutbundan bir meridyen boyunca ekvatora indirin. Sonra onu ekvator boyunca $\alpha$ açısı kadar ve başka bir meridyen boyunca yukarı, kutba taşıyın. Hangi açıyla dönmüştür?
:::

::: exercise exr:lcc-radial-divergence {level=1}
$f = r$, $f = \sin r$ ve $f = \sinh r$ ile $dr^2 + f(r)^2 d\theta^2$ metrikleri için $\operatorname{div}(r \, \partial_r)$'yi hesaplayın. Sonuçların $r = 0.8$'deki değerlerini bulun.
:::

::: exercise exr:lcc-three-operators {level=1}
$D$, $T\mathbb{R}^2$ üzerindeki aşikâr koneksiyon olsun. $D_X Y + \langle X, Y \rangle \partial_x$, $D_X Y + X$ ve $D_X Y + |X| Y$ operatörlerinden hangileri koneksiyondur?
:::

::: exercise exr:lcc-prove-metric {level=2}
@prop:lcc-metric önermesini ispatlayın.
:::

::: exercise exr:lcc-stereographic-frame {level=2}
Stereografik koordinatlarda yuvarlak metrik $4(dx^2 + dy^2)/(1 + x^2 + y^2)^2$'dir.

1. $\theta^1 = 2 \, dx/(1 + x^2 + y^2)$ ve $\theta^2 = 2 \, dy/(1 + x^2 + y^2)$ olan çatı için $\omega^2_1$'i bulun ve $d\omega^2_1$'i hesaplayın.
2. Kürenin her ortonormal çatısı için $d\omega^2_1 = -\theta^1 \wedge \theta^2$ olduğunu gösterin. $S^2$'nin, kürenin tamamı üzerinde bir ortonormal çatısı olmadığı sonucunu çıkarın.
:::

::: exercise exr:lcc-critical-hessian {level=2}
$p$, $f$'nin bir kritik noktası olsun.

1. $p$'deki $\operatorname{Hess} f$'nin, $M$ üzerindeki bütün Riemann metrikleri için aynı çift doğrusal form olduğunu gösterin.
2. $\mathbb{R}$ üzerinde bir fonksiyon ve bu fonksiyonun, kritik olmayan bir noktadaki Hesse formlarının işaretleri farklı olan iki metrik verin.
:::

::: exercise exr:lcc-product {level=2}
$M \times N$ üzerinde çarpım metriği olsun. Levi-Civita koneksiyonunu, $M$'den ya da $N$'den yükseltilen alanlar için ifade edin. $X$, $M$'den ve $Y$, $N$'den yükseltilmişse $R(X, Y) = 0$ olduğunu gösterin.
:::

::: exercise exr:lcc-conformal {level=2}
1. @eq:lcc-conformal eşitliğini ispatlayın.
2. $M$ bağlantılı ise $g$ ile $e^{2u} g$'nin koneksiyonu hangi $u$ fonksiyonları için aynıdır?
:::

::: exercise exr:lcc-same-curves {level=3}
$\nabla$ ve $\nabla'$, $TM$ üzerinde burulmaları aynı olan koneksiyonlar olsun. Bir $c$ eğrisinin $\nabla$ için $D_t c' = 0$'ı ancak ve ancak $\nabla'$ için de sağlıyorsa sağladığını varsayın. $\nabla = \nabla'$ olduğunu ispatlayın.
:::

::: exercise exr:lcc-parallel-sections {level=3}
$\nabla$, bağlantılı bir $M$ üzerinde, rankı $r$ olan bir $E$ demeti üzerinde bir koneksiyon ve $\mathcal{P}$, $M$ üzerindeki paralel kesitlerin uzayı olsun.

1. $\dim \mathcal{P} \le r$ olduğunu ispatlayın.
2. $M$ basit bağlantılı olsun. Ancak ve ancak $\nabla$ düz ise $\dim \mathcal{P} = r$ olduğunu ispatlayın.
3. $r = 1$ ve $\mathcal{P} = 0$ olan bir düz demet verin.
:::

::: exercise exr:lcc-line-bundle {level=3}
$L$, basit bağlantılı bir $M$ üzerinde, metriği olan bir karmaşık doğru demeti olsun.

1. $L$'nin bir düz metrik koneksiyonu varsa aşikâr olduğunu ispatlayın.
2. $\nabla$, $L$ üzerinde, eğriliği $M$ üzerindeki bir $\alpha$ $1$-formu için $d\alpha$ olan bir metrik koneksiyon olsun. $L$'nin aşikâr olduğunu ispatlayın.
:::

::: exercise exr:lcc-small-square {level=3}
$X = \partial_1$ ve $Y = \partial_2$ koordinat alanları olsun. $p$'den $X$ boyunca $s$ süresince, $Y$ boyunca $t$ süresince gidin ve karenin öteki iki kenarı boyunca geri dönün. Karenin çevresinde taşımanın, üçüncü mertebeden terimler farkıyla $1 - st \, R(X, Y)$ olduğunu ispatlayın. Öteki yön için nedir?

İpucu: birinci kenar boyunca ve $Y$ yönündeki bütün doğrular boyunca paralel olan bir çatı alın.
:::

::: exercise exr:lcc-lie-group {level=3}
$G$, iki yanlı değişmez bir metriği olan bir Lie grubu olsun. Bir $c$ sabiti için $\nabla^c$, sol değişmez alanlar için $\nabla^c_X Y = c[X, Y]$ olan koneksiyon olsun.

1. $\nabla^c$'nin metrik olduğunu gösterin ve burulmasını hesaplayın.
2. Eğriliği hesaplayın. $\nabla^c$ hangi $c$'ler için her $G$'de düzdür?
3. Bu $c$'lerin her biri için $G$ üzerinde bir paralel çatı bulun.
:::

::: exercise exr:lcc-ambrose-singer {level=4 source=kobayashinomizu1963}
Ambrose ve Singer teoremi [@kobayashinomizu1963, Bölüm 2, Kısım 8]. $M$ basit bağlantılı ve $\mathfrak{h}_p$, $p$'den çıkan $c$ eğrileri için bütün $P_c^{-1} R(u, v) P_c$ dönüşümlerinin gerdiği uzay olsun. $p$'deki pürüzsüz bir kapalı $c$ eğrisi için, üst kenarda $c$, öteki üç kenarda $p$ olan pürüzsüz bir $F \colon [0, 1]^2 \to M$ dönüşümü kullanabilirsiniz.

1. $E$ bir karmaşık doğru demeti olsun. $P_c$'nin ya da tersinin $\exp \int F^* \Omega$ olduğunu gösterin.
2. $p$'den $q$'ya giden her $c$ eğrisi için $P_c \mathfrak{h}_p P_c^{-1} = \mathfrak{h}_q$ olduğunu ve $\mathfrak{h}_p$'nin $[A, B] = AB - BA$ altında kapalı olduğunu gösterin.
3. $H$, $E_p$'nin doğrusal dönüşümlerinden oluşan, Lie cebiri $\mathfrak{h}_p$ olan bağlantılı Lie grubu olsun. $p$'deki her pürüzsüz kapalı $c$ eğrisi için $P_c \in H$ olduğunu ispatlayın.
4. Kaynak, $H$'nin her elemanının bir $P_c$ olduğunu ispatlar. Bu adımı ispatsız kullanın ve rankı $2$ olan yönlendirilmiş gerçek bir demet üzerindeki bir metrik koneksiyon için $\operatorname{Hol}_p$'yi bulun.
:::

::: exercise exr:lcc-weyl {level=4 source=weyl1918}
Weyl'in koneksiyonları [@weyl1918]. $\varphi$, $(M, g)$ üzerinde bir $1$-form olsun.

1. Burulmasız olan ve $\nabla^\varphi_X g = -2\varphi(X) \, g$'yi sağlayan tek bir $\nabla^\varphi$ koneksiyonu olduğunu gösterin. $\nabla^\varphi_X Y - \nabla_X Y$'yi hesaplayın.
2. $\nabla^\varphi$ için taşımanın açıları koruduğunu gösterin. Bir uzunluk, bir $c$ eğrisi boyunca hangi çarpanla değişir? Tersine, $\nabla'$, her eğri boyunca taşıması $g$'yi bir çarpanla çarpan burulmasız bir koneksiyon olsun. Tek bir $\varphi$ için $\nabla' = \nabla^\varphi$ olduğunu gösterin.
3. Aynı koneksiyona ve $e^{2u} g$ metriğine hangi $1$-form aittir? $d\varphi$'nin değişmediğini gösterin.
4. Ancak ve ancak $\nabla^\varphi$, her noktanın yakınında, bir $e^{2u} g$ metriğinin Levi-Civita koneksiyonu ise $d\varphi = 0$ olduğunu ispatlayın.
:::

::: exercise exr:lcc-ellipsoid {level=2 compute=true}
@fig:lcc-transport içindeki elipsoit üzerinde $p = 0.6, 0.8, \dots, 2.4$ için $(p + 0.4 \cos t, \, 0.5 + 0.4 \sin t)$ kapalı eğrilerini alın. Pakette `Ellipsoid`, `Circle`, `Transport`, `Angle` ve `EllipsoidCurvature` vardır.

1. Bir vektörün her eğrinin çevresinde döndüğü açıyı hesaplayın ve onu $K$'nin disk üzerindeki integraliyle karşılaştırın.
2. Açı, on eğriden hangisi için en büyüktür? Bu yeri açıklayın.
:::

::: exercise exr:lcc-lean {level=2 lean=true}
Burulmasız iki metrik koneksiyonun $A$ farkı $S(X, Y, Z) = \langle A(X, Y), Z \rangle$ üç doğrusal formunu verir. Bu form $X, Y$'ye göre simetrik, $Y, Z$'ye göre çarpık simetriktir. Böyle bir formun $0$ olduğunu Lean'de ispatlayın.

```lean
example {V : Type*} [AddCommGroup V] [Module ℝ V] (S : V →ₗ[ℝ] V →ₗ[ℝ] V →ₗ[ℝ] ℝ)
    (h₁ : ∀ x y z, S x y z = S y x z) (h₂ : ∀ x y z, S x y z = -S x z y) : S = 0 := by
  sorry
```
:::
