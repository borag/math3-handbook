---
title: Çözümler
source: content/G3-curves-and-surfaces/01-space-curves/solutions.md
source_hash: "e247601a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:scv-any-parameter
1. $\boldsymbol{\gamma}' = (-2\sin t, 2\cos t, 1)$, $\boldsymbol{\gamma}'' = (-2\cos t, -2\sin t, 0)$ ve $\boldsymbol{\gamma}''' = (2\sin t, -2\cos t, 0)$. Böylece $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (2\sin t, -2\cos t, 4)$ olur, $\lVert \cdot \rVert^2 = 20$ ve determinant $4$'tür. O hâlde $\kappa = \sqrt{20}/5^{3/2} = 2/5$ ve $\tau = 4/20 = 1/5$. $r = 2$ ve $c = 1$ için @ex:cur-helix-frenet örneği $r/(r^2 + c^2) = 2/5$ ve $c/(r^2 + c^2) = 1/5$ verir.
2. $\boldsymbol{\delta}(t) = \boldsymbol{\gamma}(2t)$ için $\boldsymbol{\delta}' = 2\boldsymbol{\gamma}'$ ve $\boldsymbol{\delta}'' = 4\boldsymbol{\gamma}''$ olur, bu yüzden $\boldsymbol{\delta}' \times \boldsymbol{\delta}'' = 8\,\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$. Binormal aynı kalır ve $8$ çarpanı, $\kappa$ içindeki $\lVert \boldsymbol{\delta}' \rVert^3 = 8\lVert \boldsymbol{\gamma}' \rVert^3$ ile sadeleşir.
3. $t = \pi/4$ için: $\boldsymbol{\gamma}' = (-\tfrac{\sqrt2}{2}, \tfrac{\sqrt2}{2}, -2)$, $\boldsymbol{\gamma}'' = (-\tfrac{\sqrt2}{2}, -\tfrac{\sqrt2}{2}, 0)$, $\boldsymbol{\gamma}''' = (\tfrac{\sqrt2}{2}, -\tfrac{\sqrt2}{2}, 8)$. Vektörel çarpım $(-\sqrt{2}, \sqrt{2}, 1)$'dir, normunun karesi $5$'tir ve $\boldsymbol{\gamma}'''$ ile iç çarpımı $-1 - 1 + 8 = 6$'dır. Böylece $\tau = 6/5$.
:::

::: answer chk:scv-canonical
1. $t = 0$ için nokta $(1, 0, 0)$'dır, $\boldsymbol{\gamma}' = (0, 1, 1)$ ve $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, -1, 1)$. Normal düzlem $y + z = 0$, oskülatör düzlem $z = y$'dir.
2. @eq:scv-canonical gereğince $\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$ vektörünün $\mathbf{B}$ koordinatı $\kappa\tau s^3/6 + O(s^4)$'tür. Küçük $s > 0$ için bu negatiftir, bu yüzden nokta $-\mathbf{B}$'nin gösterdiği tarafta yer alır.
3. Teğet doğruya uzaklık, $\mathbf{T}$'ye ortogonal olan kısmın, yani $(\kappa s^2/2 + O(s^3))\mathbf{N} + O(s^3)\mathbf{B}$ vektörünün uzunluğudur. Bu uzunluk $\kappa s^2/2 + O(s^3)$'tür.
:::

::: answer chk:scv-rigid-motions
1. İlk dönüşümün matrisinin satırları $(0, 1, 0)$, $(1, 0, 0)$, $(0, 0, 1)$'dir ve determinantı $-1$'dir, bu yüzden yön değiştiren bir rijit harekettir. İkincisi, $z$ ekseni etrafında $\pi$ kadar bir dönmedir (determinantı $1$) ve ardından bir öteleme gelir, bu yüzden yön koruyan bir rijit harekettir.
2. Hayır. $M(\mathbf{x}) = \lVert \mathbf{x} \rVert\,\mathbf{e}_1$ dönüşümü normları korur, ama $M(\mathbf{e}_1) = M(\mathbf{e}_2)$ iken $\lVert \mathbf{e}_1 - \mathbf{e}_2 \rVert = \sqrt{2}$'dir.
3. Eğri, burulmuş kübiğin $(x, y, z) \mapsto (-x, y, z)$ yansımasıyla elde edilen görüntüsüdür ve bu yansıma yön değiştirir. @prop:scv-invariance gereğince burulması $t = 0$'da $-3$'tür, yani @ex:scv-twisted-cubic içindeki değerin negatifidir.
:::

::: answer chk:scv-linear-ode
1. $y_0 = 1$, $y_1 = 1 + s^2$, $y_2 = 1 + s^2 + s^4/2$, $y_3 = 1 + s^2 + s^4/2 + s^6/6$. Bunlar $e^{s^2}$'nin kısmi toplamlarıdır ve $(e^{s^2})' = 2se^{s^2}$'dir.
2. $\mathbf{0}$ fonksiyonu bir çözümdür ve @thm:scv-linear-ode gereğince tek çözümdür.
3. $Z = X - Y$, $Z(s_1) = \mathbf{0}$ koşuluyla $Z' = A(s)Z$ denklemini sağlar. $s_0 = s_1$ alarak madde 2'yi uygulayın.
:::

::: answer chk:scv-fundamental
1. @cor:scv-helix-unique gereğince $\kappa = 2$ ve $\tau = 0$ olan eğriler, birim hızla dolaşılan $1/2$ yarıçaplı çemberlerdir. $\kappa = 1$ ve $\tau = -1$ olan eğriler, yön koruyan bir rijit hareket farkıyla, $r = 1/2$ ve $c = -1/2$ olan, sola dönen helislerdir.
2. Bu, $F(F')^{\mathsf T} = FF^{\mathsf T}K^{\mathsf T} = -PK$ sonucunu verir. Onsuz sistem $P' = KP + PK^{\mathsf T}$ olur ve $I$ bunu yalnızca $K + K^{\mathsf T} = 0$ ise sağlar.
3. Burulma $0$'da sıçrar, bu yüzden teorem $\mathbb{R}$ üzerinde uygulanamaz. Teoremi $(-\infty, 0]$ ve $[0, \infty)$ üzerinde, $0$'da aynı nokta ve aynı çatıyla uygulayın. $s \le 0$ için eğri bir birim çemberin üzerinde dolanır. $s \ge 0$ için eğri, $r = c = 1/2$ olan bir helis boyunca çemberin düzleminden ayrılır ve birleşim noktasında çembere teğettir. Eğri $0$'da $C^2$ sınıfındadır ama $C^3$ sınıfında değildir.
:::

::: answer chk:scv-special
1. O zaman $\rho' = 0$. $\tau \ne 0$ olan yerlerde @eq:scv-spherical, $\rho\tau = 0$ verir ve bu yanlıştır. Demek ki her yerde $\tau = 0$'dır, eğri bir düzlemde yer alır ve o düzlemde bir çemberdir. Yarıçapı $1/\kappa$, en çok $r$'dir.
2. Hayır. @ex:scv-twisted-cubic gereğince $\tau/\kappa$, $t = 0$'da $3/2$, $t = 1$'de $3 \cdot 14^{3/2}/(38\sqrt{19}) \approx 0.95$'tir, yani sabit değildir (@thm:scv-lancret).
3. Bütün eğrilik merkezleri çemberin merkezidir, bu yüzden evolüt tek bir noktadır. Bu, koşulu olan $\kappa' \ne 0$'ın sağlanmadığı @prop:scv-evolute-centres ile uyumludur.
:::

::: answer chk:scv-numeric
1. Hesaplanan ve normalleştirilen $\mathbf{B}$, $\mathbf{T}$ ve $\mathbf{N}$'ye ortogonal olmak zorunda değildir. $\mathbf{T} \times \mathbf{N}$ vektörü ikisine de ortogonal bir birim vektördür ve çatıyı pozitif yönlü yapar.
2. Burada $\omega = 1$ ve $L = 10^6 \cdot 0.01 = 10^4$'tür, bu yüzden sürüklenme yaklaşık $10^4 \cdot 10^{-10}/72 \approx 1.4 \times 10^{-8}$'dir.
:::

## Çözümler

::: solution exr:scv-three-curves
1. $\boldsymbol{\gamma}' = 3(1 - t^2, 2t, 1 + t^2)$ vektörünün uzunluğu $3\sqrt{2}(1 + t^2)$'dir ve $\kappa = \tau = 1/(3(1 + t^2)^2)$.
2. $\boldsymbol{\gamma}' = (e^t, -e^{-t}, \sqrt{2})$ vektörünün uzunluğu $e^t + e^{-t} = 2\cosh t$'dir ve $\kappa = \sqrt{2}/(4\cosh^2 t)$, $\tau = -\kappa$.
3. $\boldsymbol{\gamma}' = (\sinh t, \cosh t, 1)$ vektörünün uzunluğu $\sqrt{2}\cosh t$'dir ve $\kappa = \tau = 1/(2\cosh^2 t)$.

Her durumda $\tau/\kappa = \pm 1$ sabittir, bu yüzden üçü de $\theta = \pi/4$ ya da $3\pi/4$ olan genel helistir. Eksenler $(0, 0, 1)$, $(1, -1, 0)/\sqrt{2}$ ve $(0, 1, 0)$'dır: örneğin üçüncü durumda $\mathbf{T} \cdot (0, 1, 0) = 1/\sqrt{2}$.
:::

::: solution exr:scv-twisted-cubic-planes
$t = 1$ için nokta $(1, 1, 1)$'dir, $\boldsymbol{\gamma}' = (1, 2, 3)$ ve $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6, -6, 2)$. Böylece $\mathbf{T} \parallel (1, 2, 3)$, $\mathbf{B} \parallel (3, -3, 1)$ ve $\mathbf{N} \parallel \mathbf{B} \times \mathbf{T} \parallel (-11, -8, 9)$. Oskülatör düzlem $3x - 3y + z = 1$, normal düzlem $x + 2y + 3z = 6$, rektifiyan düzlem $11x + 8y - 9z = 10$'dur.
:::

::: solution exr:scv-rigid-matrix
1. Sütunları $\mathbf{T}$, $\mathbf{N}$, $\mathbf{B}$ olan $Q$ matrisi, $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ vektörlerini bunlara götürür. Böylece $M(x, y, z) = (z + 1, \, x + 2, \, y + 3)$. $Q$ matrisi koordinatları döngüsel olarak permüte eder ve $\det Q = 1$'dir.
2. $Q = F_2^{\mathsf T}F_1$ olsun. Bu, ortogonal matrislerin çarpımıdır, bu yüzden ortogonaldir ve iki çatı da pozitif yönlü olduğu için $\det Q = \det F_2 \det F_1 = 1$'dir. $F_1\mathbf{T}_1$ vektörünün elemanları $\mathbf{T}_1 \cdot \mathbf{T}_1$, $\mathbf{N}_1 \cdot \mathbf{T}_1$, $\mathbf{B}_1 \cdot \mathbf{T}_1$'dir, yani bu vektör $\mathbf{e}_1$'dir ve $Q\mathbf{T}_1 = F_2^{\mathsf T}\mathbf{e}_1 = \mathbf{T}_2$. Aynı biçimde $Q\mathbf{N}_1 = \mathbf{N}_2$ ve $Q\mathbf{B}_1 = \mathbf{B}_2$ olur ve $M(\mathbf{p}_1) = \mathbf{p}_2$'dir. @prop:scv-rigid-form gereğince her rijit hareket $\mathbf{x} \mapsto Q'\mathbf{x} + \mathbf{b}$ biçimindedir. Bir tabanın görüntüleri $Q'$'yü belirler, sonra $\mathbf{p}_1$'in görüntüsü $\mathbf{b}$'yi belirler, bu yüzden $M$ tektir.
:::

::: solution exr:scv-evolute-parabola
$\boldsymbol{\gamma}(t) = (t, t^2/2)$ için $\boldsymbol{\gamma}' = (1, t)$ ve $\boldsymbol{\gamma}'' = (0, 1)$'dir, bu yüzden $\kappa = (1 + t^2)^{-3/2}$ ve $\mathbf{N} = (-t, 1)/\sqrt{1 + t^2}$. O zaman
$$ \mathbf{e} = (t, t^2/2) + (1 + t^2)(-t, 1) = (-t^3, \, 1 + 3t^2/2) . $$
$x = -t^3$ olduğundan $t^2 = \lvert x \rvert^{2/3}$ ve $y = 1 + \tfrac32\lvert x \rvert^{2/3}$. $\mathbf{e}' = (-3t^2, 3t)$ olduğundan evolüt yalnızca $t = 0$'da regüler değildir; orada $(0, 1)$ noktasında bir sivri noktası vardır. Bu, $\kappa' = 0$ olan tepe noktasının eğrilik merkezidir.
:::

::: solution exr:scv-planar-det
1. @thm:scv-any-parameter gereğince burulma her yerde $0$'dır ve çatı her yerde tanımlıdır. $t$ parametresindeki Frenet denklemlerine göre $\mathbf{B}' = -\tau v\mathbf{N} = \mathbf{0}$, yani $\mathbf{B}$ sabit bir $\mathbf{B}_0$ vektörüdür. O zaman $(\boldsymbol{\gamma} \cdot \mathbf{B}_0)' = \boldsymbol{\gamma}' \cdot \mathbf{B}_0 = 0$ olur ve $\boldsymbol{\gamma}$, $\mathbf{B}_0$'a ortogonal bir düzlemde yer alır.
2. $e^{-1/t^2}$ fonksiyonunun bütün türevleri $t \to 0$ iken $0$'a yakınsar, bu yüzden $\boldsymbol{\gamma}$, $C^\infty$ sınıfındadır ve $k \ge 2$ için $\boldsymbol{\gamma}^{(k)}(0) = \mathbf{0}$'dır. İlk koordinatı $t$ olduğundan regülerdir. $t > 0$ için üç türev $z = 0$ düzleminde, $t < 0$ için $y = 0$ düzleminde yer alır, bu yüzden orada determinant $0$'dır. $t = 0$'da ikinci türev $\mathbf{0}$'dır. $(1, e^{-1}, 0)$, $(2, e^{-1/4}, 0)$ ve $\mathbf{0}$ noktaları $z = 0$ düzlemini gerer, çünkü $e^{-1/4} \ne 2e^{-1}$, ve $(-1, 0, e^{-1})$ bu düzlemde değildir. Madde 1'in varsayımı, $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = \mathbf{0}$ olan $t = 0$'da sağlanmaz.
:::

::: solution exr:scv-cone-helix
Burada $\boldsymbol{\gamma}' = (\cos t - t\sin t, \, \sin t + t\cos t, \, 1)$ ve $\lVert \boldsymbol{\gamma}' \rVert^2 = 2 + t^2$'dir. @thm:scv-any-parameter içindeki formüller şunu verir:
$$ \kappa = \frac{\sqrt{t^4 + 5t^2 + 8}}{(t^2 + 2)^{3/2}} , \qquad \tau = \frac{t^2 + 6}{t^4 + 5t^2 + 8} . $$
$t = 0$'da $\tau/\kappa = 3/4$, $t = 1$'de $\tfrac12 \cdot 3^{3/2}/\sqrt{14} \approx 0.69$'dur. @thm:scv-lancret gereğince eğri bir genel helis değildir.
:::

::: solution exr:scv-log-spiral
$\mathbf{T} = (\cos\theta, \sin\theta)$ yazın. O zaman $\mathbf{T}' = \theta'(-\sin\theta, \cos\theta)$, bu yüzden sola dönen bir eğri için $\kappa = \theta'$. $\theta(1) = 0$ ile bu, $\theta = \ln s$ verir. İntegral alınca şu bulunur:
$$ \boldsymbol{\beta}(s) = \frac{s}{2}\big(\cos\ln s + \sin\ln s, \, \sin\ln s - \cos\ln s\big) = \frac{s}{\sqrt2}\big(\cos(\ln s - \tfrac{\pi}{4}), \, \sin(\ln s - \tfrac{\pi}{4})\big) , $$
türev $(\cos\ln s, \sin\ln s)$'dir ve $\boldsymbol{\beta}(1) = \tfrac12(1, -1)$'dir. Kutupsal koordinatlarda $r = s/\sqrt{2}$ ve $\varphi = \ln s - \pi/4$, yani $r = (e^{\pi/4}/\sqrt{2})\,e^{\varphi}$. $\tau = 0$ ile @thm:scv-fundamental gereğince, düzlemde böyle bir eğri yalnızca budur.
:::

::: solution exr:scv-sphere-curvature
$\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$ olsun. @thm:scv-spherical ispatındaki gibi $\mathbf{T} \cdot \mathbf{y} = 0$ ve $\mathbf{N} \cdot \mathbf{y} = -\rho$. Böylece $r^2 = \rho^2 + (\mathbf{B} \cdot \mathbf{y})^2 \ge \rho^2$ ve $\kappa \ge 1/r$. Her yerde $\kappa = 1/r$ ise $\mathbf{B} \cdot \mathbf{y} = 0$ ve $\mathbf{c} = \boldsymbol{\beta} + r\mathbf{N}$. Türev alınca $\mathbf{0} = \mathbf{T} + r(-\kappa\mathbf{T} + \tau\mathbf{B}) = r\tau\mathbf{B}$, yani $\tau = 0$. Eğri, $\mathbf{c}$'den geçen bir düzlemde $r$ yarıçaplı bir çemberdir, yani bir büyük çemberdir. Bir büyük çemberde $\kappa = 1/r$'dir.
:::

::: solution exr:scv-exp-skew
Serinin devriği, $K^{\mathsf T} = -K$ matrisinin serisidir, bu yüzden $\exp(K)^{\mathsf T} = \exp(-K)$. $K$ ve $-K$ değişmeli olduğundan $\exp(K)\exp(-K) = \exp(0) = I$ (@exr:dyn-exp-sum). Demek ki $\exp(K)$ ortogonaldir. $t \mapsto \det\exp(tK)$ fonksiyonu $[0, 1]$ üzerinde süreklidir, $\pm 1$ değerlerini alır ve $t = 0$'da $1$'dir, bu yüzden $t = 1$'de de $1$'dir. Serinin terim terim türevi alınabilir, bu da $F' = K\exp((s - s_0)K)F_0 = KF$ verir.

Sabit $\kappa$ ve $\tau$ için $\omega = \sqrt{\kappa^2 + \tau^2}$ olsun. O zaman $K^3 = -\omega^2 K$ olur ve seri şu toplama yakınsar:
$$ \exp(uK) = I + \frac{\sin\omega u}{\omega}K + \frac{1 - \cos\omega u}{\omega^2}K^2 . $$
$K^2$'nin ilk satırı $(-\kappa^2, 0, \kappa\tau)$'dur. Böylece helisin teğeti şudur:
$$ \mathbf{T}(s) = \mathbf{T}_0 + \frac{\kappa\sin\omega u}{\omega}\mathbf{N}_0 + \frac{1 - \cos\omega u}{\omega^2}(-\kappa^2\mathbf{T}_0 + \kappa\tau\mathbf{B}_0) , \qquad u = s - s_0 , $$
ve $K$'nin çekirdeği olan $\tau\mathbf{T} + \kappa\mathbf{B}$ vektörü sabittir: bu, eksenin doğrultusudur.
:::

::: solution exr:scv-cylinder
$(\boldsymbol{\beta} \cdot \mathbf{u})' = \cos\theta$ olduğundan $\boldsymbol{\beta} \cdot \mathbf{u} = s\cos\theta + c_0$. O zaman $\boldsymbol{\beta}_\perp' = \mathbf{T} - \cos\theta\,\mathbf{u}$ olur, uzunluğu $\sqrt{1 - \cos^2\theta} = \sin\theta$'dır ve $\mathbf{N} \cdot \mathbf{u} = 0$ olduğundan $\boldsymbol{\beta}_\perp'' = \kappa\mathbf{N}$'dir. Bu iki vektör ortogonaldir, bu yüzden $\boldsymbol{\beta}_\perp$'nin eğriliği $\kappa\sin\theta/\sin^3\theta = \kappa/\sin^2\theta$'dır. Şimdi $\boldsymbol{\beta} = \boldsymbol{\beta}_\perp + (s\cos\theta + c_0)\mathbf{u}$, $\boldsymbol{\beta}_\perp$ düzlem eğrisinden geçen ve doğrultusu $\mathbf{u}$ olan silindirin üzerindedir. $\kappa$ sabitse $\boldsymbol{\beta}_\perp$ sabit eğrilikli olur, yani bir çemberdir ve $\boldsymbol{\beta}$ dairesel bir helistir.
:::

::: solution exr:scv-osculating-sphere
$\mathbf{y} = \boldsymbol{\beta} - \mathbf{c}$ olsun. O zaman $f' = 2\mathbf{T} \cdot \mathbf{y}$, $f'' = 2(\kappa\mathbf{N} \cdot \mathbf{y} + 1)$ ve $f''' = 2(\kappa'\mathbf{N} \cdot \mathbf{y} - \kappa^2\mathbf{T} \cdot \mathbf{y} + \kappa\tau\mathbf{B} \cdot \mathbf{y})$. $s_0$'da üçü de ancak ve ancak $\mathbf{T} \cdot \mathbf{y} = 0$, $\mathbf{N} \cdot \mathbf{y} = -\rho$ ve $\mathbf{B} \cdot \mathbf{y} = \kappa'\rho/(\kappa\tau)$ olduğunda $0$'dır. $\kappa' = -\rho'\kappa^2$ ile son değer $-\rho'\sigma$ olur. Böylece $\mathbf{y} = -\rho\mathbf{N} - \rho'\sigma\mathbf{B}$ olur ve istenen budur.
:::

::: solution exr:scv-bertrand
1. $\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$ bir eş olsun. Metindeki gibi $a$ sabittir ve $\bar{\boldsymbol{\beta}}' = (1 - a\kappa)\mathbf{T} + a\tau\mathbf{B}$. Böylece $\bar{\mathbf{T}}$, $\mathbf{T}$ ve $\mathbf{B}$'nin düzleminde yer alır ve $\bar{\mathbf{T}}'$, $\bar{\mathbf{N}} = \pm\mathbf{N}$'ye paraleldir. O zaman $(\mathbf{T} \cdot \bar{\mathbf{T}})' = \kappa\mathbf{N} \cdot \bar{\mathbf{T}} + \mathbf{T} \cdot \bar{\mathbf{T}}' = 0$. Böylece sabit bir $\varphi$ ile $\bar{\mathbf{T}} = \cos\varphi\,\mathbf{T} + \sin\varphi\,\mathbf{B}$ olur ve $(1 - a\kappa)\sin\varphi = a\tau\cos\varphi$. $\sin\varphi = 0$ ise $a\tau = 0$ olur ve bu yanlıştır. Demek ki $b = a\cot\varphi$ ile $a\kappa + b\tau = 1$. Tersine, $a\kappa + b\tau = 1$ ve $\bar{\boldsymbol{\beta}} = \boldsymbol{\beta} + a\mathbf{N}$ olsun. O zaman $\bar{\boldsymbol{\beta}}' = \tau(b\mathbf{T} + a\mathbf{B})$, yani $\bar{\mathbf{T}} = \pm(b\mathbf{T} + a\mathbf{B})/\sqrt{a^2 + b^2}$ ve $\bar{\mathbf{T}}'$, $(b\kappa - a\tau)\mathbf{N}$'nin bir katıdır. $b\kappa \ne a\tau$ olan yerlerde $\bar\kappa > 0$ ve $\bar{\mathbf{N}} = \pm\mathbf{N}$'dir.
2. Bir helis için $\kappa$ ve $\tau$ sabittir. Her $a \ne 0$ için $b = (1 - a\kappa)/\tau$ olur ve $a = \kappa/(\kappa^2 + \tau^2) = r$ değilse $b\kappa \ne a\tau$'dur. $a = r$ için $\boldsymbol{\beta} + r\mathbf{N}$ eğrisi helisin eksenidir, yani bir doğrudur. $a \ne 0$ olan diğer her değer bir eş verir: eş eksenli bir helis.
:::

::: solution exr:scv-unique-direct
İki eğri için Frenet denklemlerine göre şu bulunur:
$$ f' = \kappa\mathbf{N}_1 \cdot \mathbf{T}_2 + \kappa\mathbf{T}_1 \cdot \mathbf{N}_2 + (-\kappa\mathbf{T}_1 + \tau\mathbf{B}_1) \cdot \mathbf{N}_2 + \mathbf{N}_1 \cdot (-\kappa\mathbf{T}_2 + \tau\mathbf{B}_2) - \tau\mathbf{N}_1 \cdot \mathbf{B}_2 - \tau\mathbf{B}_1 \cdot \mathbf{N}_2 , $$
ve terimler ikişer ikişer sadeleşir. Böylece $f = f(s_0) = 3$. Birim vektörlerin üç iç çarpımının her biri en çok $1$'dir, yani her biri $1$'dir ve $\mathbf{T}_1 = \mathbf{T}_2$, $\mathbf{N}_1 = \mathbf{N}_2$, $\mathbf{B}_1 = \mathbf{B}_2$. O zaman $\boldsymbol{\beta}_1' = \boldsymbol{\beta}_2'$ ve eğriler $s_0$'da çakışır, bu yüzden eşittirler.
:::

::: solution exr:scv-rebuild-compute
$t = 0$'da nokta $(1, 0, 0)$'dır ve çatı $\mathbf{T} = (0, 1, 1)/\sqrt2$, $\mathbf{N} = (1, 0, 0)$, $\mathbf{B} = (0, 1, -1)/\sqrt2$'dir. $s = 5$ ucu $t = \operatorname{arsinh}(5/\sqrt2)$'dir, yani $(3.674235, 3.535534, 1.975437)$ noktasıdır. `TestRebuildCatenaryHelix` testi uçta şu hataları verir.

| $n$ | $h$ | hata |
| --- | --- | --- |
| $25$ | $0.2$ | $4.84 \times 10^{-6}$ |
| $50$ | $0.1$ | $3.16 \times 10^{-7}$ |
| $100$ | $0.05$ | $2.02 \times 10^{-8}$ |

Oranlar $15.3$ ve $15.7$'dir, yani $2^4$'e yakındır; bu yüzden yöntemin mertebesi $4$'tür.
:::

::: solution exr:scv-lean
İlk iki iddia, @prop:cross-orthogonal önermesindeki ortogonalliktir; Mathlib bunu `dot_self_cross` ve `dot_cross_self` olarak ifade eder. Üçüncü iddia `cross_dot_cross` teoremini, yani $(\mathbf{a} \times \mathbf{b}) \cdot (\mathbf{c} \times \mathbf{d}) = (\mathbf{a} \cdot \mathbf{c})(\mathbf{b} \cdot \mathbf{d}) - (\mathbf{a} \cdot \mathbf{d})(\mathbf{b} \cdot \mathbf{c})$ özdeşliğini kullanır:

```lean
open Matrix

example (T N : Fin 3 → ℝ) (hT : T ⬝ᵥ T = 1) (hN : N ⬝ᵥ N = 1) (hTN : T ⬝ᵥ N = 0) :
    (T ⨯₃ N) ⬝ᵥ T = 0 ∧ (T ⨯₃ N) ⬝ᵥ N = 0 ∧ (T ⨯₃ N) ⬝ᵥ (T ⨯₃ N) = 1 := by
  refine ⟨?_, ?_, ?_⟩
  · rw [dotProduct_comm]
    exact dot_self_cross T N
  · rw [dotProduct_comm]
    exact dot_cross_self T N
  · rw [cross_dot_cross, hT, hN, dotProduct_comm N T, hTN]
    ring
```

$\mathbf{a} = \mathbf{c} = \mathbf{T}$ ve $\mathbf{b} = \mathbf{d} = \mathbf{N}$ ile bu, @prop:cross-orthogonal önermesinin 2. maddesidir: $\lVert \mathbf{T} \times \mathbf{N} \rVert^2 = 1 \cdot 1 - 0^2 = 1$.
:::

::: solution exr:scv-frenet-paper
Frenet teğetin kosinüsleri için $a, b, c$, asal normalin kosinüsleri için $\lambda, \mu, \nu$, oskülatör düzlemin ekseninin, yani bizim binormalimizin, kosinüsleri için $\alpha, \beta, \gamma$ yazar. Onun $\omega$ ve $u$ açıları, komşu teğetler arasındaki ve komşu oskülatör düzlemler arasındaki açılardır. $d\lambda = \alpha u - a\omega$ bulur ve aynısını $\mu, b, \beta$ ve $\nu, c, \gamma$ için de bulur. $\omega = ds/\rho$ ve $u = ds/r$ ile, burada $\rho$ ve $r$ birinci ve ikinci eğriliğin yarıçaplarıdır, bu $\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$ olur. Ayrıca $d\lambda^2 + d\mu^2 + d\nu^2 = \omega^2 + u^2$ olduğunu ekler, ki bunu Lancret başka bir yolla bulmuştu. Bizim gösterimimizde bu $\lVert \mathbf{N}' \rVert^2 = \kappa^2 + \tau^2$ demektir. Makale ayrıca @exr:scv-osculating-sphere alıştırmasındaki gibi oskülatör kürenin merkezini ve yarıçapını da bulur.
:::

::: solution exr:scv-serret-paper
Serret, temas ve burulma açıları için $d\varepsilon$ ve $d\eta$, eğrilik ve burulma yarıçapları için $\rho = ds/d\varepsilon$, $r = ds/d\eta$ yazar. $d\cos\alpha = \cos\xi\,ds/\rho$, $d\cos\lambda = \cos\xi\,ds/r$ ve $d\cos\xi = -(\cos\alpha\,d\varepsilon + \cos\lambda\,d\eta)$ bulur; diğer iki eksen için de aynı formüller geçerlidir. Böylece $\mathbf{T}' = \mathbf{N}/\rho$, $\mathbf{B}' = \mathbf{N}/r$ ve $\mathbf{N}' = -\mathbf{T}/\rho - \mathbf{B}/r$ olur. Bunlar $\tau = -1/r$ ile Frenet denklemleridir: onun burulmasının işareti bizimkinin tersidir. Ayrıca her sabit doğru için $d\cos\lambda/d\cos\alpha = \rho/r$ olduğunu, yani birinci eğriliğin ikinciye oranı olduğunu ispatlar. Sonuçlardan bir kısmının, yaklaşık iki yıl önce Liouville'e yazdığı bir mektupta yer aldığını söyler. Liouville bunu Monge'un *Application de l'Analyse à la Géométrie* adlı kitabının beşinci baskısına yazdığı notlarda yayımladı.
:::

::: solution exr:scv-bertrand-paper
Doğuranları sonsuz sayıda eğrinin asal normalleri olan yüzeyler, doğrultman düzlemli helikoitlerdir. Böyle bir yüzey, bir eksenle dik açıyla kesişen ve sabit hızla dönerken sabit hızla yükselen bir doğrunun süpürdüğü yüzeydir. Bunların eğrileri, @exr:scv-bertrand alıştırmasının 2. maddesindeki gibi, o eksenli ve o adımlı helislerdir. Bertrand, bir eğrinin ancak ve ancak iki eğriliği olan $1/\rho$ ile $1/R$ arasında sabit katsayılı doğrusal bir bağıntı varsa bir eşi olduğunu ve $a$'nın eşler arasındaki sabit uzaklık olduğunu bulur. Bu, $a\kappa + b\tau = 1$'dir. Sabiti $0$ olduğunda bağıntı $\rho = a$ olur: sabit eğrilikli eğrilerin eşi vardır ve eş, onların eğrilik merkezlerinin eğrisidir. Bu durumu Bouquet'ye atfeder. Ayrıca bir eğrinin asal normallerinin hiçbir zaman ikinci dereceden bir yüzey oluşturmadığını da gösterir.
:::
