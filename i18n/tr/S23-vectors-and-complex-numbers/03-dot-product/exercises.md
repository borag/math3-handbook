---
title: Alıştırmalar
source: content/S23-vectors-and-complex-numbers/03-dot-product/exercises.md
source_hash: "25d37810"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dot-compute {level=1}
İç çarpımları hesaplayın.

(a) $(2, 3) \cdot (4, -1)$ (b) $(-1, 5) \cdot (5, 1)$ (c) $(0, 7) \cdot (3, -2)$ (d) $(3, 4) \cdot (3, 4)$
:::

::: exercise exr:dot-number-or-vector {level=1}
$\mathbf{u} = (1, 2)$, $\mathbf{v} = (3, -1)$ ve $\mathbf{w} = (2, 2)$ olsun. Her ifade için bunun bir sayı mı, bir vektör mü, yoksa anlamsız mı olduğunu söyleyin. Anlamı olanları hesaplayın.

(a) $\mathbf{u} \cdot \mathbf{v}$ (b) $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$ (c) $\mathbf{u} \cdot (\mathbf{v} \cdot \mathbf{w})$ (d) $\mathbf{u} \cdot \mathbf{v} + \mathbf{w}$ (e) $(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w}$ (f) $\lVert \mathbf{u} \rVert\,\mathbf{v}$

(g) Ali $\mathbf{u} \cdot \mathbf{v} = (3, -2)$ yazıyor. Hatayı Ali'ye tek bir cümleyle açıklayın.
:::

::: exercise exr:dot-angles {level=1}
Vektörler arasındaki açıyı bulun.

(a) $(1, 0)$ ve $(1, 1)$ (b) $(1, \sqrt{3})$ ve $(-1, \sqrt{3})$ (c) $(2, -1)$ ve $(-4, 2)$
:::

::: exercise exr:dot-perpendicular-k {level=1}
(a) $(k, 3)$ ve $(2, -4)$ vektörlerinin dik olması için $k$ değerini bulun.

(b) $(k, 2)$ ve $(k, -8)$ vektörlerinin dik olması için bütün $k$ değerlerini bulun.
:::

::: exercise exr:dot-projection-basic {level=1}
$\mathbf{u} = (5, 1)$ olsun. $\mathbf{v} = (1, 0)$, $\mathbf{v} = (0, 1)$ ve $\mathbf{v} = (1, 1)$ için $\operatorname{proj}_{\mathbf{v}} \mathbf{u}$ vektörünü bulun. Üç izdüşümü çizin.
:::

::: exercise exr:dot-expand-rules {level=2}
$\lVert \mathbf{u} \rVert = 3$, $\lVert \mathbf{v} \rVert = 2$ ve $\mathbf{u} \cdot \mathbf{v} = -1$ olsun. Şunları hesaplayın:

(a) $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v})$; (b) $\lVert \mathbf{u} + \mathbf{v} \rVert$; (c) $(2\mathbf{u} - \mathbf{v}) \cdot (\mathbf{u} + 3\mathbf{v})$.

\(c) maddesinin her adımı için @prop:dot-rules önermesindeki kuralı belirtin.
:::

::: exercise exr:dot-triangle-angles {level=2}
Köşeleri $A = (0, 0)$, $B = (4, 0)$ ve $C = (1, 3)$ olan üçgenin üç açısını, derecenin onda birine yuvarlayarak bulun. Toplamlarının $180^\circ$ olduğunu kontrol edin.
:::

::: exercise exr:dot-rhombus {level=2}
Bir eşkenar dörtgenin dört kenarının uzunluğu eşittir. Bir köşeden çıkan kenarları $\mathbf{u}$ ve $\mathbf{v}$ olsun ve $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ olsun. Köşegenlerinin dik olduğunu ispatlayın.
:::

::: exercise exr:dot-sled-work {level=2}
Bir kızak, düz bir kar üzerinde 40 m boyunca, yerle $25^\circ$ açı yapan bir iple 60 N'luk kuvvetle çekiliyor. Yapılan işi önce $\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert \cos\theta$ ile, sonra bileşenlerle bulun. İki cevap aynı olmalıdır.
:::

::: exercise exr:dot-unit-perpendicular {level=2}
$(3, 4)$ vektörüne dik olan iki birim vektörü bulun.
:::

::: exercise exr:dot-split {level=2}
$\mathbf{u} = (1, 7)$ vektörünü $\mathbf{p} + \mathbf{q}$ olarak yazın. Burada $\mathbf{p}$, $\mathbf{v} = (1, 2)$ vektörüne paralel, $\mathbf{q}$ ise $\mathbf{v}$ vektörüne dik olsun. İki koşulu da kontrol edin.
:::

::: exercise exr:dot-same-product {level=2}
$\mathbf{u} = (1, 1)$ olsun.

(a) $\mathbf{u} \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{w} = 4$ olacak biçimde birbirinden farklı iki vektör, $\mathbf{v}$ ve $\mathbf{w}$, bulun.

(b) $\mathbf{u} \cdot \mathbf{x} = 4$ koşulunu sağlayan bütün $\mathbf{x} = (x, y)$ vektörlerini anlatın: $O$ noktasından çıkan okları nerede biter?
:::

::: exercise exr:dot-median-length {level=3}
$ABC$ üçgeninde $M$, $BC$ doğru parçasının orta noktası olsun ve $a = BC$, $b = CA$, $c = AB$ olsun. @ex:dot-diagonals örneğini kullanarak şunu ispatlayın:
$$ AM^2 = \frac{2b^2 + 2c^2 - a^2}{4}. $$
$a = 6$, $b = 5$ ve $c = 7$ iken $AM$ kenarortayının uzunluğunu bulun.
:::

::: exercise exr:dot-sum-of-squares {level=3}
@rem:dot-bound açıklamasındaki eşitsizliği $\mathbf{u} = (a, b)$ ve $\mathbf{v} = (1, 1)$ vektörlerine uygulayın ve her $a$ ile $b$ sayısı için $(a + b)^2 \le 2(a^2 + b^2)$ olduğunu ispatlayın. Eşitlik ne zaman sağlanır?
:::

::: exercise exr:dot-bisector {level=3}
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbf{0}$ olmayan ve birbirine paralel olmayan vektörler olsun ve $\mathbf{w} = \lVert \mathbf{v} \rVert\,\mathbf{u} + \lVert \mathbf{u} \rVert\,\mathbf{v}$ olsun. $\mathbf{w}$ ile $\mathbf{u}$ arasındaki açının, $\mathbf{w}$ ile $\mathbf{v}$ arasındaki açıya eşit olduğunu ispatlayın. Yani $\mathbf{w}$, $\mathbf{u}$ ile $\mathbf{v}$ arasındaki açının açıortayı boyunca uzanır.
:::

::: exercise exr:dot-square-midpoints {level=3}
$ABCD$ bir kare, $M$ noktası $BC$ kenarının orta noktası ve $N$ noktası $CD$ kenarının orta noktası olsun. $AM$ ve $BN$ doğru parçalarının dik olduğunu ispatlayın.
:::

::: exercise exr:dot-triangle-inequality {level=3}
@eq:dot-square-sum eşitliğini ve @rem:dot-bound açıklamasını kullanarak her $\mathbf{u}$ ve $\mathbf{v}$ vektörü için $\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ olduğunu ispatlayın. Bölüm 1'deki @pit:sum-of-lengths uyarısıyla karşılaştırın.
:::

::: exercise exr:dot-altitudes {level=4 source=coxeter1967}
Bir üçgenin yükseklikleri, bir köşeden geçen ve karşı kenara dik olan üç doğrudur. İç çarpımı kullanarak her üçgenin üç yüksekliğinin tek bir noktadan geçtiğini ispatlayın.
:::

## Konuşalım

1. Bazı kitaplar iç çarpımı $\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$ ile tanımlar, sonra formülü bileşenlerle ispatlar. Bu bölüm ters yoldan gitti. Her yolun neyi ispatlaması gerektiğini ve on bileşenli vektörler için hangi tanımın işe yaradığını tartışın.
2. Bir vektörün kendisiyle iç çarpımının neden hiçbir zaman negatif olamayacağını, iki farklı vektörün çarpımının ise neden negatif olabileceğini bir arkadaşınıza açıklayın.
3. Bir arkadaşınız şöyle diyor: “$\mathbf{u} \cdot \mathbf{v} = 0$ ise sayılarda olduğu gibi $\mathbf{u} = \mathbf{0}$ ya da $\mathbf{v} = \mathbf{0}$ olur.” Bir karşı örnek bulun ve doğru ifade üzerinde anlaşın.
4. Proje: bir oyuncak arabaya bir ip bağlayın ve aynı mesafe boyunca, zemine göre farklı açılarla bir dinamometreyle çekin. Dinamometrenin gösterdiği değeri ve açıyı kaydedin, farklı açılar için $\lVert \mathbf{F} \rVert \cos\theta$ çarpımlarını karşılaştırın.
