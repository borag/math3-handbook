---
title: Vektörel çarpım
source: content/A1-linear-algebra/01-vectors/06-cross-product.md
source_hash: "3f6a817b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:plane-three-points içinde hem $\mathbf{a} = (-3, 2, 0)$ hem de $\mathbf{b} = (-3, 0, 1)$ vektörüne ortogonal bir vektöre ihtiyaç duyduk ve iki denklemi çözerek $(2, 3, 6)$ vektörünü bulduk. $\mathbb{R}^3$ içinde böyle bir vektörü hemen veren bir formül vardır. Genel $\mathbf{a}$ ve $\mathbf{b}$ için $\mathbf{a} \cdot \mathbf{x} = 0$ ve $\mathbf{b} \cdot \mathbf{x} = 0$ denklemlerini yok etme ile çözerseniz, çözümlerden biri sonraki tanımdaki vektör olur. Her eleman, $\mathbf{a}$ ve $\mathbf{b}$ vektörlerinin diğer iki yerdeki elemanlarını kullanır.

::: definition def:cross-product (Vektörel çarpım)
$\mathbf{u} = (u_1, u_2, u_3)$ ve $\mathbf{v} = (v_1, v_2, v_3)$, $\mathbb{R}^3$ içinde vektörler olsun. Bunların **vektörel çarpım**ı (cross product) şu vektördür:
$$ \mathbf{u} \times \mathbf{v} = (u_2 v_3 - u_3 v_2,\; u_3 v_1 - u_1 v_3,\; u_1 v_2 - u_2 v_1) . $$
:::

::: lean def:cross-product
:::

Formülü akılda tutmanın bir yolu var. 1. eleman 2. ve 3. yerleri, 2. eleman 3. ve 1. yerleri, 3. eleman 1. ve 2. yerleri kullanır. Bu, $1 \to 2 \to 3 \to 1$ döngüsel sırasıdır. Girişteki vektörler için
$$ (-3, 2, 0) \times (-3, 0, 1) = (2 \cdot 1 - 0 \cdot 0,\; 0 \cdot (-3) - (-3) \cdot 1,\; (-3) \cdot 0 - 2 \cdot (-3)) = (2, 3, 6) , $$
yani @ex:plane-three-points içindeki normal vektör bulunur. Standart birim vektörler için $\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3$, $\mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1$ ve $\mathbf{e}_3 \times \mathbf{e}_1 = \mathbf{e}_2$ olur.

::: example ex:cross-area (Bir vektörel çarpım ve bir alan)
$\mathbf{u} = (2, 0, 0)$ ve $\mathbf{v} = (1, \tfrac32, 0)$ için $\mathbf{u} \times \mathbf{v} = (0 - 0,\; 0 - 0,\; 3 - 0) = (0, 0, 3)$ olur. İki vektör de $xy$-düzleminde durur ve vektörel çarpımları bu düzlemin üzerinde dik durur. $\mathbf{u}$ ve $\mathbf{v}$ üzerine kurulan paralelkenarın tabanı 2, yüksekliği $\tfrac32$'dir. Bu yüzden alanı 3'tür ve bu, $\mathbf{u} \times \mathbf{v}$ vektörünün uzunluğudur. @fig:cross-area resmi gösteriyor.
:::

::: figure fig:cross-area {fig=a1-cross-area width=0.5}
$\mathbf{u} = (2, 0, 0)$ ve $\mathbf{v} = (1, \tfrac32, 0)$ vektörlerinin vektörel çarpımı $\mathbf{u} \times \mathbf{v} = (0, 0, 3)$, $\mathbf{u}$ ve $\mathbf{v}$ üzerine kurulan paralelkenara dik durur. Uzunluğu olan 3, paralelkenarın alanıdır.
:::

Vektörel çarpım yalnızca $\mathbb{R}^3$ içindeki iki vektörün çarpımıdır. Değeri bir sayı değil, bir vektördür. $(1, 2, 3)$ ve $(2, 4, 6)$ için sonuç $(12 - 12, 6 - 6, 4 - 4) = \mathbf{0}$ olur: aynı doğru üzerindeki iki vektör bir paralelkenar germez ve alan 0'dır.

::: proposition prop:cross-rules (Vektörel çarpımın kuralları)
$\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$, $\mathbb{R}^3$ içinde vektörler ve $c$ bir gerçek sayı olsun. O zaman:

1. $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$ ve özellikle $\mathbf{u} \times \mathbf{u} = \mathbf{0}$;
2. $(\mathbf{u} + \mathbf{v}) \times \mathbf{w} = \mathbf{u} \times \mathbf{w} + \mathbf{v} \times \mathbf{w}$;
3. $(c\mathbf{u}) \times \mathbf{v} = c(\mathbf{u} \times \mathbf{v})$.
:::

::: proof
1\. kural için tanımda $\mathbf{u}$ ve $\mathbf{v}$ yerlerini değiştirin: 1. eleman $v_2 u_3 - v_3 u_2 = -(u_2 v_3 - u_3 v_2)$ olur ve diğer iki elemanın işareti de aynı biçimde değişir. $\mathbf{v} = \mathbf{u}$ alınca $\mathbf{u} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{u})$ elde edilir, yani $\mathbf{u} \times \mathbf{u} = \mathbf{0}$ olur. 2. ve 3. kurallar geçerlidir, çünkü $\mathbf{u} \times \mathbf{v}$ vektörünün her elemanı $\pm u_i v_j$ çarpımlarının toplamıdır ve böyle bir ifade $\mathbf{u}$'ya göre doğrusaldır: örneğin $(u_2 + v_2) w_3 - (u_3 + v_3) w_2 = (u_2 w_3 - u_3 w_2) + (v_2 w_3 - v_3 w_2)$.
:::

::: lean prop:cross-rules
:::

## Ortogonallik ve alan

Sonraki önerme formülün var olma nedenidir. Vektörel çarpımın @ex:cross-area içinde gösterileni yaptığını söyler: iki çarpana da ortogonaldir ve uzunluğu bir alandır.

::: proposition prop:cross-orthogonal (Vektörel çarpım ortogonaldir ve alanı ölçer)
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbb{R}^3$ içinde vektörler olsun. O zaman:

1. $(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{u} = 0$ ve $(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{v} = 0$;
2. $\lVert \mathbf{u} \times \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2$.

$\mathbf{u}$ ve $\mathbf{v}$, $\mathbf{0}$'dan farklıysa ve $\theta$ aralarındaki açıysa, $\lVert \mathbf{u} \times \mathbf{v} \rVert = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \sin\theta$ olur. Bu, $\mathbf{u}$ ve $\mathbf{v}$ üzerine kurulan paralelkenarın alanıdır.
:::

::: proof
1\. madde için açın:
$$ (\mathbf{u} \times \mathbf{v}) \cdot \mathbf{u} = (u_2 v_3 - u_3 v_2) u_1 + (u_3 v_1 - u_1 v_3) u_2 + (u_1 v_2 - u_2 v_1) u_3 . $$
Altı çarpım ikişer ikişer birbirini götürür: $u_1 u_2 v_3$ ile $-u_1 u_2 v_3$ gibi. $\mathbf{v}$ ile çarpım aynı sayımla ya da @prop:cross-rules içindeki 1. kuralla 0'dır, çünkü $(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{v} = -(\mathbf{v} \times \mathbf{u}) \cdot \mathbf{v}$.

2\. madde için sol taraf, üç $i < j$ yer çiftinin $(u_i v_j - u_j v_i)^2$ karelerinin toplamıdır. Sağ tarafta çarpımları açın:
$$ \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2 = \sum_{i, j} u_i^2 v_j^2 - \sum_{i, j} u_i v_i u_j v_j . $$
$i = j$ olan terimler birbirini götürür. Her $i < j$ çifti $u_i^2 v_j^2 + u_j^2 v_i^2 - 2 u_i v_i u_j v_j = (u_i v_j - u_j v_i)^2$ terimini korur, böylece iki taraf eşit olur.

Alan için @def:angle, $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$ eşitliğini verir ve 2. madde $\lVert \mathbf{u} \times \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 (1 - \cos^2\theta) = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 \sin^2\theta$ olur. $0 \leq \theta \leq \pi$ olduğundan $\sin\theta \geq 0$'dır ve karekök alabiliriz. Paralelkenarın tabanı $\lVert \mathbf{u} \rVert$, yüksekliği $\lVert \mathbf{v} \rVert \sin\theta$ olduğundan bu değer alanıdır.
:::

2\. madde [Lagrange özdeşliği]{.idx}dir. @thm:cauchy-schwarz ile birlikte bu özdeşlik, $(1, 2, 3)$ ve $(2, 4, 6)$ örneğindeki gibi, $\mathbf{u} \times \mathbf{v} = \mathbf{0}$ olmasının ancak ve ancak vektörlerden biri ötekinin katı olduğunda gerçekleştiğini gösterir.

::: lean prop:cross-orthogonal
:::

İki vektörün ikisine de ortogonal olan iki birim yön vardır ve formül bunlardan birini seçer. Seçim, @rem:right-hand içinde belirtilen [sağ el kuralı]{.idx}na uyar.

::: remark rem:right-hand (Sağ el kuralı)
Sağ elinizin parmaklarını $\mathbf{u}$ boyunca uzatın ve $\mathbf{v}$ yönüne doğru kıvırın. $\mathbf{u} \times \mathbf{v} \neq \mathbf{0}$ ise başparmağınız $\mathbf{u} \times \mathbf{v}$ boyunca uzanır. Eksenler bu bölümdeki gibi çizildiğinde bu, $\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3$ için doğrudur. $\mathbf{u}$ ve $\mathbf{v}$ hiçbir zaman aynı doğru üzerine gelmeden hareket ettiğinde de doğru kalır. Bu ifadenin kesin biçimi determinantlar gerektirir ve Bölüm 7 onu verir.
:::

## Karma çarpım

$\mathbb{R}^3$ içindeki $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ üç vektörü, yüzleri paralelkenar olan bir kutunun ayrıtlarıdır. $\mathbf{u}$ ve $\mathbf{v}$ üzerine kurulan paralelkenarı taban olarak alın. Alanı $\lVert \mathbf{u} \times \mathbf{v} \rVert$'dir ve kutunun yüksekliği, $\mathbf{w}$'nin $\mathbf{u} \times \mathbf{v}$ normali üzerindeki gölgesinin uzunluğudur. @sec:dot-length-angle gereğince bu gölgenin uzunluğu $|\mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})| / \lVert \mathbf{u} \times \mathbf{v} \rVert$'dir. Böylece hacim, yani taban çarpı yükseklik, $|\mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})|$ sayısıdır.

::: proposition prop:triple-product (Karma çarpım)
$\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$, $\mathbb{R}^3$ içinde vektörler olsun. O zaman
$$ \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = u_1 v_2 w_3 + u_2 v_3 w_1 + u_3 v_1 w_2 - u_1 v_3 w_2 - u_2 v_1 w_3 - u_3 v_2 w_1 , $$
ve $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = \mathbf{v} \cdot (\mathbf{w} \times \mathbf{u}) = \mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})$ olur.
:::

::: proof
Tanıma göre
$$ \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = u_1 (v_2 w_3 - v_3 w_2) + u_2 (v_3 w_1 - v_1 w_3) + u_3 (v_1 w_2 - v_2 w_1) , $$
olur ve bu, altı terimli formüldür. Vektörleri $\mathbf{u} \to \mathbf{v} \to \mathbf{w} \to \mathbf{u}$ döngüsel sırasıyla yeniden adlandırın: artı işaretli üç terim birbirine, eksi işaretli üç terim de birbirine dönüşür. Böylece formül ve onunla birlikte sayı değişmez.
:::

::: lean prop:triple-product
:::

$\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$ sayısına $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ vektörlerinin **karma çarpım**ı (triple product) denir. Altı terimli formül, satırları $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ olan 3'e 3 dizilimin [[determinant>|determinant]]ıdır. Bölüm 7 her boyuttaki determinantı tanımlar ve bunu o çerçevede yeniden ispatlar.

::: example ex:triple-product (Bir hacim)
$\mathbf{u} = (2, 0, 0)$, $\mathbf{v} = (1, 3, 0)$ ve $\mathbf{w} = (1, 1, 2)$ alın; bu, @fig:triple-product içindeki kutudur. O zaman $\mathbf{v} \times \mathbf{w} = (3 \cdot 2 - 0 \cdot 1,\; 0 \cdot 1 - 1 \cdot 2,\; 1 \cdot 1 - 3 \cdot 1) = (6, -2, -2)$ ve $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = 12$ olur. Taban çarpı yükseklikle kontrol edin: $\mathbf{u} \times \mathbf{v} = (0, 0, 6)$, yani tabanın alanı 6'dır ve $\mathbf{w}$'nin $xy$-düzleminden yüksekliği 2'dir. Hacim $6 \cdot 2 = 12$ olur.
:::

::: figure fig:triple-product {fig=a1-triple-product width=0.45}
$\mathbf{u} = (2, 0, 0)$, $\mathbf{v} = (1, 3, 0)$ ve $\mathbf{w} = (1, 1, 2)$ üzerine kurulan kutu. Renkli tabanın alanı 6'dır ve kesikli doğru parçası, $\mathbf{w}$'nin tabandan yüksekliği olan 2'dir. $6 \cdot 2 = 12$ hacmi, $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$ karma çarpımıdır. Noktalı ayrıtlar kutunun arkasında gizlidir.
:::

Karma çarpım ancak ve ancak kutu yassı olduğunda, yani üç vektör orijinden geçen aynı düzlemde durduğunda 0'dır. Bu, @sec:linear-combinations kısmındaki soru için bir test verir: $\mathbb{R}^3$ içindeki üç vektörün karma çarpımı 0 değilse, bu vektörler bütün $\mathbb{R}^3$'ü gerer. $\mathbf{w}_1 = (1, 0, 1)$, $\mathbf{w}_2 = (0, 1, 1)$ ve $\mathbf{w}_3 = (1, 1, 2)$ için karma çarpım $1 \cdot (2 - 1) + 0 + 1 \cdot (0 - 1) = 0$ olur ve @ex:three-vectors bunların yalnızca bir düzlemi gerdiğini bulmuştu. Bölüm 7 bu testi herhangi bir sayıda vektör için ispatlar.

::: pitfall
Vektörel çarpım birleşmeli değildir. $(\mathbf{e}_1 \times \mathbf{e}_1) \times \mathbf{e}_2 = \mathbf{0} \times \mathbf{e}_2 = \mathbf{0}$ ama $\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = \mathbf{e}_1 \times \mathbf{e}_3 = -\mathbf{e}_2$ olur. Parantezleri her zaman yazın.
:::

::: pitfall
Sıra önemlidir: $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$. Vektörel çarpımdaki bir işaret hatası, bir normal vektörü sağ el kuralına aykırı olarak zıt yöne çevirir ama vektör aynı doğru üzerinde kalır.
:::

::: check chk:cross-product
1. $(1, 0, 0) \times (0, 0, 1)$ vektörünü hesaplayın ve sağ el kuralıyla kontrol edin.
2. Köşeleri $(0, 0, 0)$, $(1, 2, 0)$ ve $(3, 1, 0)$ olan üçgenin alanını bulun.
3. $(1, 1, 0)$, $(0, 1, 1)$ ve $(1, 0, -1)$ vektörleri orijinden geçen aynı düzlemde durur mu?
:::
