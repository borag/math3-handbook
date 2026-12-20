---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/05-space/solutions.md
source_hash: "3c7f97f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:three-axes
1. Kutunun $x$ ekseni, $y$ ekseni ve $z$ ekseni boyunca ayrıtları 2, 5 ve 1'dir. $(0, 5, 0)$ köşesi $y$ ekseni üzerindedir.
2. $\sqrt{4 + 9 + 36} = 7$. Fark $(2, 4, 4)$'tür, bu yüzden uzaklık $\sqrt{4 + 16 + 16} = 6$'dır.
3. Evet. Alışılmış adlarla söylersek, yeni eksenler sırasıyla eski $z$ ekseni, $x$ ekseni ve $y$ eksenidir. Bu, eski sıranın döngüsel olarak kaydırılmış hâlidir, bu yüzden el kuralı aynı sonucu verir.
:::

::: answer chk:dot-product-in-space
1. $2 - 4 + 3 = 1$. Bu sayı 0 değildir, bu yüzden vektörler dik değildir.
2. $3 + k - 2 = 0$, yani $k = -1$.
3. $\cos\theta = 1 / (\sqrt{2}\sqrt{2}) = \tfrac{1}{2}$, yani $\theta = 60^\circ$.
:::

::: answer chk:lines-in-space
1. Doğrultu $(3, 1, -1) - (1, 0, 2) = (2, 1, -3)$'tür, bu yüzden $\mathbf{r} = (1, 0, 2) + t(2, 1, -3)$. Evet: $t = 3$ için $(7, 3, -7)$ bulunur.
2. Paralel ve farklı. Doğrultular paraleldir, çünkü $(-2, -4, -6) = -2(1, 2, 3)$. $(1, 0, 0)$ noktası birinci doğru üzerinde değildir, çünkü $x = 1$ için $t = 1$ gerekir ve o zaman $y = 2$ olur.
3. Örneğin $(1, 0, 1)$ noktasından $(1, 1, 1)$ noktasına giden ayrıt ile $(0, 0, 0)$ noktasından $(0, 0, 1)$ noktasına giden ayrıt. Birincide $x = 1$, ikincide $x = 0$ olduğu için kesişmezler. Doğrultuları $\mathbf{e}_2$ ve $\mathbf{e}_3$ paralel değildir.
:::

::: answer chk:planes
1. $2(x - 1) + 0(y - 2) - (z - 3) = 0$, yani $2x - z = -1$.
2. $(8, 0, 0)$, $(0, 4, 0)$ ve $(0, 0, 2)$ noktalarında.
3. $|0 - 9| / \sqrt{4 + 1 + 4} = 9/3 = 3$.
4. Hayır. Doğru üzerinde her $t$ için $x - 2y + z = (1 + t) - 2t + t = 1$ olur ve $1 \ne 5$'tir. $(1, -2, 1) \cdot (1, 1, 1) = 0$ olduğundan doğru düzleme paraleldir.
:::

## Alıştırmalar

::: solution exr:space-plot-points
Köşeler $(0, 0, 0)$, $(3, 0, 0)$, $(0, 1, 0)$, $(0, 0, 2)$, $(3, 1, 0)$, $(3, 0, 2)$, $(0, 1, 2)$ ve $(3, 1, 2)$'dir. Her koordinat ya 0'dır ya da $P$'nin koordinatıdır. Bir eksen üzerindeki köşeler $O$, $(3, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 2)$'dir.
:::

::: solution exr:space-lengths
(a) $\sqrt{4 + 9 + 36} = 7$ ve $\sqrt{1 + 16 + 64} = 9$.

(b) $\overrightarrow{AB} = (2, -3, 6)$, yani $AB = 7$.

(c) $\tfrac{1}{7}(2, 3, 6) = (\tfrac{2}{7}, \tfrac{3}{7}, \tfrac{6}{7})$.
:::

::: solution exr:space-dot
$\mathbf{u} \cdot \mathbf{v} = 2 + 2 - 4 = 0$, $\mathbf{u} \cdot \mathbf{w} = 2 - 4 + 2 = 0$ ve $\mathbf{v} \cdot \mathbf{w} = 4 - 2 - 2 = 0$. Her vektörün uzunluğu $\sqrt{1 + 4 + 4} = 3$'tür.
:::

::: solution exr:space-line-eq
$\overrightarrow{AB} = (2, 3, 2)$, yani $\mathbf{r} = (2, 0, -1) + t(2, 3, 2)$, yani $x = 2 + 2t$, $y = 3t$ ve $z = -1 + 2t$. $t = 3$ değeri $(8, 9, 5)$ noktasını verir, bu yüzden bu nokta doğru üzerindedir. Doğru $z = 0$ düzlemini $t = \tfrac{1}{2}$ için, $(3, \tfrac{3}{2}, 0)$ noktasında keser.
:::

::: solution exr:space-plane-read
Bir normal vektör $(3, -1, 2)$'dir. $(2, 2, 1)$ için: $6 - 2 + 2 = 6$. Düzlem eksenleri $(2, 0, 0)$, $(0, -6, 0)$ ve $(0, 0, 3)$ noktalarında keser.
:::

::: solution exr:space-right-handed
(a) Sağ el sistemi. $y$, $z$, $x$ sırası, $x$, $y$, $z$ sırasının döngüsel olarak kaydırılmış hâlidir ve el kuralı da onunla birlikte kayar. Bunu elinizle deneyebilirsiniz: parmaklarınızı eski $y$ ekseninden eski $z$ eksenine doğru kıvırın, başparmak eski $x$ ekseninin yönünü gösterir.

(b) Sol el sistemi. Bu, @fig:space-axes (b) içindeki sistemdir.

(c) Sol el sistemi. $\mathbf{e}_1$'den $\mathbf{e}_2$'ye dönüş aynıdır ama sağ elin başparmağı yukarı gösterir ve yeni $z$ ekseni aşağı gösterir.
:::

::: solution exr:space-face-diagonals
$\overrightarrow{VA} = (0, -1, -1)$ ve $\overrightarrow{VB} = (-1, 0, -1)$. İç çarpımları 1'dir ve her birinin uzunluğu $\sqrt{2}$'dir. Yani $\cos\theta = \tfrac{1}{2}$ ve $\theta = 60^\circ$. Vektörler olmadan: $VA$, $VB$ ve $AB$ yüz köşegenleridir ve uzunlukları $\sqrt{2}$'dir. Bu yüzden $AVB$ üçgeni eşkenardır ve her açısı $60^\circ$'dir.
:::

::: solution exr:space-lines-classify
(a) Kesişirler. $1 + t = 2 + s$ ve $2 = 3 - s$ denklemlerinden $s = 1$ ve $t = 2$ bulunur. Sonra üçüncü denklem $t = 2s$ de sağlanır. Nokta $(3, 2, 2)$'dir.

(b) Paralel ve farklı. $(-4, 2, -2) = -2(2, -1, 1)$ ve $(0, 1, 0)$ noktası birinci doğru üzerinde değildir: $x = 0$ için $t = -\tfrac{1}{2}$ gerekir ve o zaman $y = \tfrac{1}{2}$ olur.

(c) Aykırı. $(1, 2, 0)$ ve $(0, 1, 1)$ doğrultuları paralel değildir. $t = 1$, $2t = s$ ve $1 = s$ denklemleri $s = 2$ ve $s = 1$ verir, bu imkânsızdır. Yani doğrular kesişmez.
:::

::: solution exr:space-distance-plane-compute
@thm:space-distance-plane gereğince uzaklık $|2 - 2 + 6 - 1| / 3 = 5/3$'tür. En yakın nokta $F = P - \tfrac{5}{9}(2, -1, 2) = (-\tfrac{1}{9}, \tfrac{23}{9}, \tfrac{17}{9})$'dur. Kontrol: $-\tfrac{2}{9} - \tfrac{23}{9} + \tfrac{34}{9} = 1$.
:::

::: solution exr:space-line-plane-parallel
$\ell$ üzerinde her $t$ için $x + y + z = (1 + t) + 2 + (3 - t) = 6$ olur. Yani $\ell$'nin her noktası $x + y + z = 6$ düzlemi üzerindedir ve $\ell$'nin hiçbir noktası $x + y + z = 0$ düzlemi üzerinde değildir. Üçüncü düzlem için $(1 + t) + 4 + 3(3 - t) = 14 - 2t = 8$ denklemi $t = 3$ verir ve nokta $(4, 2, 0)$'dır.
:::

::: solution exr:space-direction-cosines
(a) $\lVert \mathbf{v} \rVert = 3$, yani $\cos\alpha = \tfrac{1}{3}$, $\cos\beta = \tfrac{2}{3}$ ve $\cos\gamma = \tfrac{2}{3}$. Açılar yaklaşık $70.5^\circ$, $48.2^\circ$ ve $48.2^\circ$'dir.

(b) $\mathbf{v} = (x, y, z)$ için $\cos\alpha = \mathbf{v} \cdot \mathbf{e}_1 / \lVert \mathbf{v} \rVert = x / \lVert \mathbf{v} \rVert$ olur, $y$ ve $z$ için de aynı biçimde. Bu yüzden karelerin toplamı $(x^2 + y^2 + z^2) / \lVert \mathbf{v} \rVert^2 = 1$'dir.
:::

::: solution exr:space-sphere
$(x - 1)^2 + (y + 2)^2 + (z - 2)^2 = 9$. Orijin için $1 + 4 + 4 = 9$. $z$ ekseni üzerinde $x = y = 0$ olur, bu yüzden $(z - 2)^2 = 4$ ve $z = 0$ ya da $z = 4$'tür. Noktalar $(0, 0, 0)$ ve $(0, 0, 4)$'tür.
:::

::: solution exr:space-shadow
(a) $\mathbf{e}_3 \cdot \mathbf{e}_3 = 1$ olduğundan $\operatorname{proj}_{\mathbf{e}_3} \mathbf{v} = (\mathbf{v} \cdot \mathbf{e}_3)\mathbf{e}_3 = (0, 0, z)$. Yani $\mathbf{v} - \operatorname{proj}_{\mathbf{e}_3} \mathbf{v} = (x, y, 0) = \mathbf{s}$ ve $\mathbf{s} \cdot \mathbf{e}_3 = 0$.

(b) $\mathbf{n} = (1, 1, 1)$ ile: $\operatorname{proj}_{\mathbf{n}} \mathbf{v} = \tfrac{6}{3}(1, 1, 1) = (2, 2, 2)$, yani gölge $(-1, 0, 1)$'dir. $-1 + 0 + 1 = 0$ olduğundan gölge düzlemin içindedir.
:::

::: solution exr:space-reflect-plane
$P$ noktasından normal $(2, -1, -2)$ boyunca geçen doğru $\mathbf{r} = (1, 1, 3) + t(2, -1, -2)$'dir. Doğru düzlemi $2(1 + 2t) - (1 - t) - 2(3 - 2t) = -5 + 9t = 4$ olduğunda, yani $t = 1$ için, $(3, 0, 1)$ orta noktasında keser. Ayna görüntüsü $t = 2$ değerindedir: $P' = (5, -1, -1)$.
:::

::: hint exr:space-cube-diagonals-angle
Birim küpü kullanın. Merkezinden geçen iki uzun köşegen $(1, 1, 1)$ ve $(-1, 1, 1)$ boyunca gider.
:::

::: solution exr:space-cube-diagonals-angle
Dört uzun köşegen $(1, 1, 1)$, $(-1, 1, 1)$, $(1, -1, 1)$ ve $(1, 1, -1)$ boyunca gider. Her birinin uzunluğu $\sqrt{3}$'tür. Farklı iki köşegenin iç çarpımı $1 + 1 - 1 = 1$ ya da $-1$'dir, çünkü bileşenlerinden yalnızca birinin ya da ikisinin işareti farklıdır. Bu yüzden doğrular arasındaki açı için $\cos\theta = \tfrac{1}{3}$ ve $\theta \approx 70.5^\circ$'dir. İç çarpım $-1$ olduğunda vektörler arasındaki açı $180^\circ - 70.5^\circ$'dir ve doğrular arasındaki açı yine $70.5^\circ$'dir.
:::

::: hint exr:space-plane-normal
$\overrightarrow{AB} = (1, 1, 0)$ ve $\overrightarrow{AC} = (0, 2, 2)$. $\mathbf{n} = (a, b, c)$ yazın ve $a = 1$ seçin.
:::

::: solution exr:space-plane-normal
Denklemler $a + b = 0$ ve $2b + 2c = 0$'dır. $a = 1$ ile $b = -1$ ve $c = 1$ bulunur, yani $\mathbf{n} = (1, -1, 1)$. Sonra $c = \mathbf{n} \cdot \mathbf{a} = 1 + 1 = 2$ ve düzlem $x - y + z = 2$'dir. Kontrol: $A$ için $1 - 0 + 1 = 2$, $B$ için $2 - 1 + 1 = 2$, $C$ için $1 - 2 + 3 = 2$.
:::

::: hint exr:space-line-foot
@prop:line-foot önermesindeki gibi, $F = \mathbf{a} + t_0\mathbf{d}$ ve $t_0 = \overrightarrow{AP} \cdot \mathbf{d} / (\mathbf{d} \cdot \mathbf{d})$'dir. İkinci kısım için @pit:space-many-perpendicular uyarısını kullanın.
:::

::: solution exr:space-line-foot
$\overrightarrow{AP} = (4, 0, 1)$ ve $\mathbf{d} = (1, 1, 2)$, yani $t_0 = 6/6 = 1$ ve $F = (2, 2, 2)$. Kontrol: $\overrightarrow{FP} = (3, -1, -1)$ ve $\overrightarrow{FP} \cdot \mathbf{d} = 3 - 1 - 2 = 0$. Uzaklık $\lVert \overrightarrow{FP} \rVert = \sqrt{11}$'dir. @thm:distance-point-line teoremindeki formül, düzlemdeki bir doğrunun tek normal doğrultusunu kullanır. Uzayda bir doğrunun birçok dik doğrultusu vardır, bu yüzden tek bir normal vektör yoktur. $F$ dikme ayağı yalnızca $\mathbf{d}$ doğrultusunu ve iç çarpımı kullanır ve bu uzayda da işe yarar.
:::

::: hint exr:space-two-planes-angle
Normaller $(1, 1, 0)$ ve $(0, 1, 1)$'dir. Kesişim doğrusunun bir doğrultusu iki düzlemin de içindedir.
:::

::: solution exr:space-two-planes-angle
$\cos\theta = 1 / (\sqrt{2}\sqrt{2}) = \tfrac{1}{2}$, yani $\theta = 60^\circ$. Doğru birinci düzlemin içinde olduğundan, @prop:space-plane-equation gereğince $\mathbf{d}$ doğrultusu birinci normale diktir. Aynı biçimde $\mathbf{d}$ ikinci normale de diktir. $d_1 + d_2 = 0$ ve $d_2 + d_3 = 0$ denklemlerini $d_1 = 1$ ile çözün: $\mathbf{d} = (1, -1, 1)$. Kontrol: $(3, 0, 5)$ noktası iki düzlemin üzerindedir, her $t$ için $(3, 0, 5) + t(1, -1, 1)$ noktası da öyledir.
:::

::: hint exr:space-skew-distance
$\overrightarrow{PQ} = (1 - s, t - s, -s)$ yazın ve bunun $(1, 1, 1)$ ile ve $(0, 1, 0)$ ile iç çarpımlarını 0'a eşitleyin. En kısa uzaklık için herhangi bir $\overrightarrow{P'Q'}$ vektörünü $\overrightarrow{P'P} + \overrightarrow{PQ} + \overrightarrow{QQ'}$ olarak yazın ve Pisagor bağıntısını kullanın.
:::
