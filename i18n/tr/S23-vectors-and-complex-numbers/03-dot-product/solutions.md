---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/03-dot-product/solutions.md
source_hash: "3cd6e578"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dot-work
1. $8 - 18 = -10$ ve $2 - 15 = -13$.
2. Birincisi bir sayıdır: iki sayının çarpımıdır. İkincisinin anlamı yoktur: $\mathbf{v} \cdot \mathbf{w}$ bir sayıdır ve bir sayı $\mathbf{u}$ vektörüne eklenemez.
3. $(6, 8) \cdot (3, 0) = 18$ J.
:::

::: answer chk:dot-rules
1. $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 4 + 6 + 25 = 35$ ve $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = 4 - 25 = -21$.
2. $2\,\mathbf{u} \cdot \mathbf{w} - \mathbf{v} \cdot \mathbf{w}$.
3. $w_1 + w_2 = 5$ olmalıdır, örneğin $\mathbf{w} = (5, 0)$ ya da $(2, 3)$.
:::

::: answer chk:dot-angle
1. $\cos\theta = -1/\sqrt{2}$, bu yüzden $\theta = 135^\circ$.
2. $3k - 12 = 0$, bu yüzden $k = 4$.
3. $5 - 6 = -1 < 0$, bu yüzden açı geniş açıdır.
4. $(5, 2)$.
:::

::: answer chk:dot-projection
1. $\mathbf{u} \cdot \mathbf{v} = 6$ ve $\mathbf{v} \cdot \mathbf{v} = 2$, bu yüzden izdüşüm $3(1, 1) = (3, 3)$ olur.
2. $(5, 0)$ ve $(0, -3)$.
3. $\mathbf{v}$'ye ters yönde: @eq:dot-projection eşitliğinde $\mathbf{v}$'nin önündeki sayı negatiftir.
:::

## Alıştırmalar

::: solution exr:dot-compute
(a) $8 - 3 = 5$. (b) $-5 + 5 = 0$. (c) $0 - 14 = -14$. (d) $9 + 16 = 25 = \lVert (3, 4) \rVert^2$.
:::

::: solution exr:dot-number-or-vector
(a) Bir sayı: $3 - 2 = 1$.

(b) Bir vektör: $1 \cdot (2, 2) = (2, 2)$.

(c) Anlamsız: $\mathbf{v} \cdot \mathbf{w}$ bir sayıdır ve $\mathbf{u}$ bir sayıyla iç çarpıma sokulamaz.

(d) Anlamsız: $\mathbf{u} \cdot \mathbf{v}$ sayısı $\mathbf{w}$ vektörüne eklenemez.

(e) Bir sayı: $(4, 1) \cdot (2, 2) = 10$.

(f) Bir vektör: $\sqrt{5}\,(3, -1)$.

(g) İç çarpım, $3$ ve $-2$ çarpımlarını toplayıp tek bir $1$ sayısı verir; çarpımların bir listesi değildir.
:::

::: solution exr:dot-angles
(a) $\cos\theta = 1/\sqrt{2}$, bu yüzden $\theta = 45^\circ$.

(b) İç çarpım $-1 + 3 = 2$ ve iki uzunluk da 2'dir, bu yüzden $\cos\theta = \tfrac{1}{2}$ ve $\theta = 60^\circ$.

(c) $(-4, 2) = -2(2, -1)$, bu yüzden vektörler zıt yönleri gösterir ve $\theta = 180^\circ$. Kontrol edin: $\cos\theta = -10/(\sqrt{5}\sqrt{20}) = -1$.
:::

::: solution exr:dot-perpendicular-k
(a) $2k - 12 = 0$, bu yüzden $k = 6$.

(b) $k^2 - 16 = 0$, bu yüzden $k = 4$ ya da $k = -4$.
:::

::: solution exr:dot-projection-basic
$(1, 0)$ üzerine: $(5, 0)$. $(0, 1)$ üzerine: $(0, 1)$. $(1, 1)$ üzerine: $\tfrac{6}{2}(1, 1) = (3, 3)$.
:::

::: solution exr:dot-expand-rules
(a) $9 - 4 = 5$.

(b) $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 9 - 2 + 4 = 11$, bu yüzden $\lVert \mathbf{u} + \mathbf{v} \rVert = \sqrt{11}$.

(c) Sol çarpan için (a) kuralıyla birlikte (b) kuralı iki parantezi de açar: $2\mathbf{u} \cdot \mathbf{u} + 2\mathbf{u} \cdot 3\mathbf{v} - \mathbf{v} \cdot \mathbf{u} - \mathbf{v} \cdot 3\mathbf{v}$. (c) kuralı sayıları dışarı çıkarır ve (a) kuralı $\mathbf{v} \cdot \mathbf{u} = \mathbf{u} \cdot \mathbf{v}$ verir. Böylece değer $18 - 6 + 1 - 12 = 1$ olur.
:::

::: solution exr:dot-triangle-angles
$A$'da: $(4, 0) \cdot (1, 3) = 4$, bu yüzden $\cos A = 4/(4\sqrt{10})$ ve $A \approx 71.6^\circ$. $B$'de: $(-4, 0) \cdot (-3, 3) = 12$, bu yüzden $\cos B = 12/(4 \cdot 3\sqrt{2}) = 1/\sqrt{2}$ ve $B = 45^\circ$. $C$'de: $(-1, -3) \cdot (3, -3) = 6$, bu yüzden $\cos C = 6/(\sqrt{10} \cdot 3\sqrt{2}) = 1/\sqrt{5}$ ve $C \approx 63.4^\circ$. Toplam $71.6^\circ + 45^\circ + 63.4^\circ = 180^\circ$ olur.
:::

::: solution exr:dot-rhombus
Köşegenler $\mathbf{u} + \mathbf{v}$ ve $\mathbf{u} - \mathbf{v}$'dir. @eq:dot-square-difference gereğince $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2 = 0$. $\mathbf{u}$ ve $\mathbf{v}$ paralel olmadığı için iki köşegen de $\mathbf{0}$ değildir. Bu yüzden @cor:dot-perpendicular gereğince diktirler.
:::

::: solution exr:dot-sled-work
$60 \cdot 40 \cos 25^\circ \approx 2175$ J. Bileşenlerle, $\mathbf{F} \approx (54.38, 25.36)$ ve $\mathbf{d} = (40, 0)$, bu yüzden $\mathbf{F} \cdot \mathbf{d} \approx 54.38 \cdot 40 \approx 2175$ J.
:::

::: solution exr:dot-unit-perpendicular
$(3, 4)$ vektörünün $90^\circ$ döndürülmüş hâlleri $(-4, 3)$ ve $(4, -3)$'tür, ikisinin de uzunluğu 5'tir. Birim vektörler $(-0.8, 0.6)$ ve $(0.8, -0.6)$'dır. $(3, 4)$'e dik her $(x, y)$ vektöründe $3x + 4y = 0$ olur, bu yüzden vektör $(-4, 3)$'ün bir katıdır ve tek birim vektörler bu ikisidir.
:::

::: solution exr:dot-split
$\mathbf{u} \cdot \mathbf{v} = 1 + 14 = 15$ ve $\mathbf{v} \cdot \mathbf{v} = 5$, bu yüzden $\mathbf{p} = 3(1, 2) = (3, 6)$ ve $\mathbf{q} = (1, 7) - (3, 6) = (-2, 1)$. Kontrol edin: $\mathbf{p} = 3\mathbf{v}$, $\mathbf{v}$'ye paraleldir ve $\mathbf{q} \cdot \mathbf{v} = -2 + 2 = 0$.
:::

::: solution exr:dot-same-product
(a) Örneğin $\mathbf{v} = (4, 0)$ ve $\mathbf{w} = (1, 3)$.

(b) Koşul $x + y = 4$'tür. $O$'dan çıkan okların uçları $x + y = 4$ doğrusu üzerindedir; bu doğru $\mathbf{u}$'ya diktir ve $(2, 2)$ noktasından geçer.
:::

::: hint exr:dot-median-length
$\mathbf{u} = \overrightarrow{AB}$ ve $\mathbf{v} = \overrightarrow{AC}$ olsun. O zaman $\overrightarrow{AM} = \tfrac{1}{2}(\mathbf{u} + \mathbf{v})$ ve $\overrightarrow{BC} = \mathbf{v} - \mathbf{u}$ olur.
:::

::: solution exr:dot-median-length
İpucuyla, $4AM^2 = \lVert \mathbf{u} + \mathbf{v} \rVert^2$ ve $a^2 = \lVert \mathbf{u} - \mathbf{v} \rVert^2$. @ex:dot-diagonals örneğinden $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2 - \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2c^2 + 2b^2 - a^2$. 4'e bölün. $a = 6$, $b = 5$, $c = 7$ için: $AM^2 = (50 + 98 - 36)/4 = 28$, bu yüzden $AM = 2\sqrt{7} \approx 5.29$.
:::

::: hint exr:dot-sum-of-squares
$\mathbf{u} \cdot \mathbf{v} = a + b$, $\lVert \mathbf{u} \rVert = \sqrt{a^2 + b^2}$ ve $\lVert \mathbf{v} \rVert = \sqrt{2}$. Eşitsizliğin iki tarafının karesini alın.
:::

::: solution exr:dot-sum-of-squares
@rem:dot-bound gereğince $|a + b| \le \sqrt{a^2 + b^2}\,\sqrt{2}$. İki taraf da negatif olmadığı için karelerini alabiliriz: $(a + b)^2 \le 2(a^2 + b^2)$. Eşitlik, $\cos\theta = \pm 1$ ya da $\mathbf{u} = \mathbf{0}$ olduğunda, yani $(a, b)$ vektörü $(1, 1)$'in bir katı olduğunda sağlanır: ancak ve ancak $a = b$ ise. Doğrudan: $2(a^2 + b^2) - (a + b)^2 = (a - b)^2 \ge 0$.
:::

::: hint exr:dot-bisector
$\mathbf{w} \cdot \mathbf{u}$ ve $\mathbf{w} \cdot \mathbf{v}$ değerlerini, sonra @eq:dot-angle ile iki kosinüsü hesaplayın. $\mathbf{u}$ ve $\mathbf{v}$'nin uzunluklarına böldükten sonra iki kosinüsün payı aynıdır.
:::

::: solution exr:dot-bisector
$a = \lVert \mathbf{u} \rVert$ ve $b = \lVert \mathbf{v} \rVert$ yazın. O zaman $\mathbf{w} \cdot \mathbf{u} = b a^2 + a\,\mathbf{u} \cdot \mathbf{v} = a(ab + \mathbf{u} \cdot \mathbf{v})$ ve aynı biçimde $\mathbf{w} \cdot \mathbf{v} = b(ab + \mathbf{u} \cdot \mathbf{v})$ olur. $\mathbf{u}$ ve $\mathbf{v}$ paralel olmadığı için $\mathbf{w}$ vektörü $\mathbf{0}$ değildir. Bu yüzden $\mathbf{w}$ ile $\mathbf{u}$ arasındaki açının kosinüsü $\frac{a(ab + \mathbf{u} \cdot \mathbf{v})}{\lVert \mathbf{w} \rVert\, a} = \frac{ab + \mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{w} \rVert}$ olur. $\mathbf{w}$ ile $\mathbf{v}$ arasındaki açının kosinüsü de aynı sayıdır. $0^\circ$ ile $180^\circ$ arasında eşit kosinüsler eşit açılar verir.
:::

::: hint exr:dot-square-midpoints
$A = (0, 0)$, $B = (2, 0)$, $C = (2, 2)$ ve $D = (0, 2)$ alın. Her boyuttaki kare bu karenin ölçeklenmişidir ve ölçekleme açıları değiştirmez.
:::

::: solution exr:dot-square-midpoints
İpucuyla, $M = (2, 1)$ ve $N = (1, 2)$. O zaman $\overrightarrow{AM} = (2, 1)$ ve $\overrightarrow{BN} = (-1, 2)$ olur ve $\overrightarrow{AM} \cdot \overrightarrow{BN} = -2 + 2 = 0$. @cor:dot-perpendicular gereğince doğru parçaları diktir. Kenarı $s$ olan bir karede vektörler bunların $\tfrac{s}{2}$ katıdır ve iç çarpım yine 0'dır.
:::

::: hint exr:dot-triangle-inequality
$\lVert \mathbf{u} + \mathbf{v} \rVert^2 \le (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2$ olduğunu gösterin ve karekök alın.
:::

::: solution exr:dot-triangle-inequality
@eq:dot-square-sum ve @rem:dot-bound gereğince şunu buluruz:
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 \le \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2. $$
İki taraf da uzunluktur, bu yüzden negatif değildir ve karekök alabiliriz. @pit:sum-of-lengths uyarısı uzunlukların toplanmadığını söylüyordu. Bu eşitsizlik, bir toplamın uzunluğunun uzunlukların toplamından hiçbir zaman büyük olmadığını söyler.
:::

::: hint exr:dot-altitudes
$A$ ve $B$'den inen yüksekliklerin kesiştiği nokta $H$ olsun, yani $(\mathbf{h} - \mathbf{a}) \cdot (\mathbf{b} - \mathbf{c}) = 0$ ve $(\mathbf{h} - \mathbf{b}) \cdot (\mathbf{c} - \mathbf{a}) = 0$. Açın ve $(\mathbf{h} - \mathbf{a}) \cdot (\mathbf{b} - \mathbf{c}) + (\mathbf{h} - \mathbf{b}) \cdot (\mathbf{c} - \mathbf{a}) + (\mathbf{h} - \mathbf{c}) \cdot (\mathbf{a} - \mathbf{b})$ toplamının bütün vektörler için 0 olduğunu kontrol edin. İki yüksekliğin neden her durumda kesiştiğini açıklayın.
:::
