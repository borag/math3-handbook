---
title: Çözümler
source: content/A1-linear-algebra/01-vectors/solutions.md
source_hash: "9a173021"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:arrows-and-lists
1. $(5 - 2, 3 - (-1)) = (3, 4)$.
2. $(1 + 4, 1 - 2) = (5, -1)$ noktasında.
3. Hayır. Birincisi $\mathbb{R}^2$ içinde, ikincisi $\mathbb{R}^3$ içindedir ve eleman sayıları farklı olan vektörler hiçbir zaman eşit değildir.
:::

::: answer chk:sums-and-multiples
1. $(3, -3, 6) - (0, 2, 2) = (3, -5, 4)$.
2. $2\mathbf{x} = (5, 0) - (1, 4) = (4, -4)$, bu yüzden $\mathbf{x} = (2, -2)$.
3. $(-3, -\tfrac32) = -\tfrac32 (2, 1)$, yani $c = -\tfrac32$ olan skaler kat.
:::

::: answer chk:linear-combinations
1. $a(2, 1) + b(1, 3) = (5, 5)$ eşitliğinden $2a + b = 5$ ve $a + 3b = 5$ bulunur, bu yüzden $a = 2$ ve $b = 1$: $(5, 5) = 2(2, 1) + (1, 3)$.
2. Hayır. $a(1, 0, 1) + b(0, 1, 1) = (a, b, a + b)$ ve $a = 1$, $b = 1$ için $(1, 1, 2) \neq (1, 1, 1)$ olur.
3. $(-3, 3) = -3(1, -1)$, bu yüzden germe $(1, -1)$ vektörünün germesidir: $y = -x$ doğrusu.
:::

::: answer chk:dot-product
1. $3 + 0 + 8 = 11$. Uzunluklar $\sqrt{1 + 4 + 4} = 3$ ve $\sqrt{9 + 0 + 16} = 5$'tir.
2. $\tfrac13 (1, -2, 2) = (\tfrac13, -\tfrac23, \tfrac23)$.
3. $\cos\theta = -1 / (1 \cdot \sqrt2)$, bu yüzden $\theta = 135^\circ$, yani $3\pi/4$.
4. $3h - 12 = 0$, bu yüzden $h = 4$.
:::

::: answer chk:lines-and-planes
1. Yön $(3, 1, 0) - (1, 0, 2) = (2, 1, -2)$'dir, bu yüzden $\mathbf{x} = (1, 0, 2) + t(2, 1, -2)$.
2. Evet, $1 - 2 + 1 = 0$. Bir normal vektör $(1, -2, 1)$'dir.
3. $|0 - 9| / \lVert (1, 2, 2) \rVert = 9 / 3 = 3$.
:::

::: answer chk:cross-product
1. $(0 \cdot 1 - 0 \cdot 0,\; 0 \cdot 0 - 1 \cdot 1,\; 1 \cdot 0 - 0 \cdot 0) = (0, -1, 0)$. Parmaklar $x$ ekseni boyunca, $z$ eksenine doğru kıvrılır: başparmak negatif $y$ ekseni yönünü gösterir.
2. $(1, 2, 0) \times (3, 1, 0) = (0, 0, -5)$. Paralelkenarın alanı 5'tir, bu yüzden üçgenin alanı $\tfrac52$'dir.
3. Evet. $(0, 1, 1) \times (1, 0, -1) = (-1, 1, -1)$ ve $(1, 1, 0) \cdot (-1, 1, -1) = 0$. Gerçekten de $(1, 1, 0) = (0, 1, 1) + (1, 0, -1)$.
:::

::: answer chk:r-n
1. $\sqrt{1 + 1 + 1 + 1 + 4} = \sqrt8 = 2\sqrt2$.
2. Evet: $2 + 0 - 2 + 0 = 0$.
3. 18 elma ya da 2 peynir 9.00 eder. Ekmek ve süt 9.00 etmez, çünkü $9 / 2.00$ ve $9 / 1.25$ tam sayı değildir. En az ürün: $(0, 0, 2, 0)$.
:::

## Alıştırmalar

::: solution exr:vector-arithmetic
$\mathbf{u} + \mathbf{v} = (4, 2, 1)$ ve $2\mathbf{u} - 3\mathbf{v} = (2, 4, -2) - (9, 0, 6) = (-7, 4, -8)$. Sonra $\mathbf{u} \cdot \mathbf{v} = 3 + 0 - 2 = 1$, $\lVert \mathbf{u} \rVert = \sqrt{1 + 4 + 1} = \sqrt6$ ve $\lVert \mathbf{v} \rVert = \sqrt{9 + 0 + 4} = \sqrt{13}$.
:::

::: solution exr:angles-given
1. İç çarpım 1'dir ve iki uzunluk da $\sqrt2$'dir, bu yüzden $\cos\theta = \tfrac12$ ve $\theta = 60^\circ$.
2. İç çarpım $-2 + 2 = 0$'dır, bu yüzden $\theta = 90^\circ$.
3. $(-4, 2) = -2(2, -1)$. İç çarpım $-10$'dur ve uzunluklar $\sqrt5$ ile $2\sqrt5$'tir, bu yüzden $\cos\theta = -1$ ve $\theta = 180^\circ$: oklar zıt yönleri gösterir.
:::

::: solution exr:unit-vectors
1. $\lVert (3, 4, 12) \rVert = \sqrt{9 + 16 + 144} = 13$, bu yüzden birim vektör $(\tfrac{3}{13}, \tfrac{4}{13}, \tfrac{12}{13})$'tür.
2. $\lVert (1, -2, 2) \rVert = 3$. Zıt yöndeki birim vektör $-\tfrac13 (1, -2, 2)$'dir ve bunun iki katı $(-\tfrac23, \tfrac43, -\tfrac43)$'tür.
:::

::: solution exr:combination-2d
$a(1, 2) + b(3, -1) = (5, 3)$ eşitliğinden $a + 3b = 5$ ve $2a - b = 3$ bulunur. Birincisinden $a = 5 - 3b$; sonra $10 - 7b = 3$, bu yüzden $b = 1$ ve $a = 2$: $(5, 3) = 2(1, 2) + (3, -1)$. Aynı biçimde $a + 3b = 0$ ve $2a - b = 7$ için $b = -1$ ve $a = 3$ çıkar: $(0, 7) = 3(1, 2) - (3, -1)$. İkinci yol, $(3, -1)$ boyunca geriye gider.
:::

::: solution exr:line-plane-equations
1. Yön $(4, 0, 1) - (2, -1, 3) = (2, 1, -2)$'dir, bu yüzden $\mathbf{x} = (2, -1, 3) + t(2, 1, -2)$.
2. $c = (3, -1, 4) \cdot (1, 0, 2) = 11$, bu yüzden düzlem $3x - y + 4z = 11$'dir.
:::

::: solution exr:cross-compute
$(1, 2, 3) \times (4, 5, 6) = (12 - 15,\; 12 - 6,\; 5 - 8) = (-3, 6, -3)$. Sonra $(-3, 6, -3) \cdot (1, 2, 3) = -3 + 12 - 9 = 0$ ve $(-3, 6, -3) \cdot (4, 5, 6) = -12 + 30 - 18 = 0$. Alan $\lVert (-3, 6, -3) \rVert = \sqrt{54} = 3\sqrt6$'dır.
:::

::: solution exr:plane-through-points
$P = (1, 0, 0)$ ile, diğer noktalara giden oklar $(-1, 1, 0)$ ve $(0, 1, 1)$'dir. Bir normal vektör $(-1, 1, 0) \times (0, 1, 1) = (1, 1, -1)$'dir ve $c = (1, 1, -1) \cdot P = 1$. Düzlem $x + y - z = 1$'dir. Kontrol: $(0, 1, 0)$ için 1, $(1, 1, 1)$ için 1 çıkar. $(2, 3, 4)$ noktası için $2 + 3 - 4 = 1$ çıkar, bu yüzden nokta düzlemin üzerindedir.
:::

::: solution exr:distances
1. @prop:point-plane-distance ile, $\mathbf{n} = (1, 1, -1)$, $c = 1$ ve $\mathbf{q} = (2, 1, 3)$ için: $\mathbf{n} \cdot \mathbf{q} - c = 2 + 1 - 3 - 1 = -1$, bu yüzden uzaklık $1 / \sqrt3$'tür.
2. $(3, 0, 0)$ noktası birinci düzlemin üzerindedir. İkinci düzleme uzaklığı $|3 - 12| / \lVert (1, 2, 2) \rVert = 9 / 3 = 3$'tür. Birinci düzlemin her noktasının uzaklığı budur, çünkü iki düzlem arasında $\mathbf{n}$ boyunca uzanan ok her nokta için aynıdır.
:::

::: solution exr:span-a-plane
$(0, 1, 1) \times (2, h, 1) = (1 - h, 2, -2)$ ve karma çarpım $(1, 2, 0) \cdot (1 - h, 2, -2) = 5 - h$'dir. Bu, ancak ve ancak $h = 5$ olduğunda 0'dır. O zaman $a(1, 2, 0) + b(0, 1, 1) = (2, 5, 1)$ eşitliğinde birinci elemandan $a = 2$, üçüncü elemandan $b = 1$ bulunur ve ikinci eleman de tutar: $4 + 1 = 5$. Yani $(2, 5, 1) = 2(1, 2, 0) + (0, 1, 1)$. $h \neq 5$ için karma çarpım 0 değildir ve üç vektör, hacmi $|5 - h|$ olan bir kutunun ayrıtlarıdır.
:::

::: solution exr:point-line-distance
En yakın nokta, @sec:dot-length-angle kısmındaki gibi, $\mathbf{q} = (4, 1)$ vektörünün $\mathbf{d} = (1, 2)$ üzerindeki gölgesidir: $t = (\mathbf{q} \cdot \mathbf{d}) / (\mathbf{d} \cdot \mathbf{d}) = 6 / 5$, bu yüzden nokta $(\tfrac65, \tfrac{12}{5})$'tir. $\mathbf{q} - t\mathbf{d} = (\tfrac{14}{5}, -\tfrac75)$ farkı $\mathbf{d}$'ye ortogonaldir ve uzunluğu $\tfrac75 \sqrt{4 + 1} = 7 / \sqrt5$'tir. Uzaklık budur. Doğrunun başka herhangi bir $s\mathbf{d}$ noktası, @prop:point-plane-distance ispatındaki gibi @prop:pythagoras gereğince daha uzaktır.
:::

::: solution exr:triangle-equality-case
@eq:expand-square gereğince $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2$ ve $(\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2 = \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2$. İki uzunluk da $\geq 0$'dır, bu yüzden ancak ve ancak kareleri eşit olduğunda, yani $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ olduğunda eşittirler.

$c \geq 0$ için $\mathbf{v} = c\mathbf{u}$ olsun. O zaman @prop:length-rules gereğince $\mathbf{u} \cdot \mathbf{v} = c\lVert \mathbf{u} \rVert^2$ ve $\lVert \mathbf{v} \rVert = c\lVert \mathbf{u} \rVert$, bu yüzden iki taraf aynıdır. $\mathbf{u} = c\mathbf{v}$ durumu, adlar değiştirilerek aynı biçimde görülür.

Tersine, $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ olsun. $\mathbf{u} = \mathbf{0}$ ise $\mathbf{u} = 0\mathbf{v}$. $\mathbf{u} \neq \mathbf{0}$ olsun. @thm:cauchy-schwarz içinde eşitlik sağlanır, bu yüzden vektörlerden biri ötekinin katıdır ve $\mathbf{u} \neq \mathbf{0}$ olduğundan $\mathbf{v} = t\mathbf{u}$ yazabiliriz. O zaman $t\lVert \mathbf{u} \rVert^2 = \mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert = |t| \, \lVert \mathbf{u} \rVert^2$, bu yüzden $t = |t| \geq 0$.

Denetleyen kişi iki yönü, $\mathbf{u} = \mathbf{0}$ durumunu ve karelerin eşitliğinden uzunlukların eşitliğine geçişi arar. Bu geçiş için iki tarafın da $\geq 0$ olması gerekir.
:::

::: solution exr:rhombus-diagonals
@prop:dot-product-rules gereğince $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} - \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{u} - \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2$. Yani köşegenler ancak ve ancak $\lVert \mathbf{u} \rVert^2 = \lVert \mathbf{v} \rVert^2$ olduğunda ortogonaldir. Uzunluklar $\geq 0$'dır, bu yüzden bu, ancak ve ancak $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ olduğunda geçerlidir.
:::

::: hint exr:cs-discriminant
$f(t) = \lVert \mathbf{v} \rVert^2 t^2 + 2(\mathbf{u} \cdot \mathbf{v}) t + \lVert \mathbf{u} \rVert^2$. $a > 0$ olan ve hiçbir zaman negatif olmayan bir $at^2 + bt + c$ ikinci dereceden polinomunda $b^2 - 4ac \leq 0$ olur: $t = -b / (2a)$ noktasındaki değeri $c - b^2 / (4a)$'dır. Eşitlik durumu için, $b^2 = 4ac$ olması $f$'nin bir $t_0$ köküne sahip olması demektir ve $f(t_0) = 0$ olması $\mathbf{u} + t_0 \mathbf{v} = \mathbf{0}$ demektir. $\mathbf{v} = \mathbf{0}$ durumunu unutmayın. Lean önermesi math3-lean içindeki `Exercises` kütüphanesindedir.
:::

::: hint exr:parallelogram-norms
1. İki kareyi @eq:expand-square ile açın ve çıkarın.
2. $\mathbf{u} = (1, 0)$ ve $\mathbf{v} = (0, 1)$ deneyin. $N_1$ için özdeşliğin sol tarafı $4 + 4 = 8$, sağ tarafı $2 + 2 = 4$'tür. Aynısını $N_\infty$ için yapın.
3. $N(\mathbf{0}) = 0$ bulmak için $\mathbf{u} = \mathbf{v} = \mathbf{0}$ koyun. $N(-\mathbf{v}) = N(\mathbf{v})$ bulmak için $\mathbf{u} = \mathbf{0}$, $N(2\mathbf{u}) = 2N(\mathbf{u})$ bulmak için $\mathbf{u} = \mathbf{v}$ koyun. Son kural için, özdeşliği $\mathbf{u} + \mathbf{v}$, $\mathbf{w}$ ikilisi için ve $\mathbf{u} - \mathbf{v}$, $\mathbf{w}$ ikilisi için yazın ve çıkarın. Daha fazla adımla ve $N$'nin sürekli olduğu koşuluyla, $\langle \cdot, \cdot \rangle$ işleminin @prop:dot-product-rules içindeki bütün kurallara sahip olduğu gösterilebilir. Bölüm 10 bu konuya geri döner.
:::

::: hint exr:lagrange-cs
Lagrange özdeşliği $\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2 = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 \geq 0$ verir. Eşitlik ancak ve ancak $\mathbf{u} \times \mathbf{v} = \mathbf{0}$ olduğunda sağlanır. Bitirmek için, $\mathbf{u} \neq \mathbf{0}$ iken $\mathbf{u} \times \mathbf{v} = \mathbf{0}$ olmasının $\mathbf{v}$'yi $\mathbf{u}$'nun katı yaptığını gösterin. $u_1 \neq 0$ ise, $\mathbf{u} \times \mathbf{v}$ vektörünün 3. ve 2. elemanları $v_2 = (v_1 / u_1) u_2$ ve $v_3 = (v_1 / u_1) u_3$ verir.
:::

::: hint exr:double-cross
1. İki tarafın 1. elemanını karşılaştırın. Solda bu eleman $u_2 (v_1 w_2 - v_2 w_1) - u_3 (v_3 w_1 - v_1 w_3)$'tür. Sağ tarafı görmek için $u_1 v_1 w_1$ ekleyip çıkarın. 2. ve 3. elemanlar aynı biçimde ya da yerlerin döngüsel olarak yeniden adlandırılmasıyla gelir.
2. Üç terimin her birini 1. madde ile yazın. Altı terim ikişer ikişer sadeleşir.
3. $\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = (\mathbf{e}_1 \cdot \mathbf{e}_2)\mathbf{e}_1 - (\mathbf{e}_1 \cdot \mathbf{e}_1)\mathbf{e}_2 = -\mathbf{e}_2$.
:::

::: hint exr:cube-diagonals
İki ana köşegenin yönleri, elemanları $\pm 1$ olan $\mathbf{c}$ ve $\mathbf{c}'$'dür. Bunlar $k$ yerde farklıysa $\mathbf{c} \cdot \mathbf{c}' = n - 2k$ ve $\cos\theta = 1 - 2k/n$ olur, burada $1 \leq k \leq n - 1$. Bir dik açı için $n = 2k$ gerekir. Sıfırdan farklı en küçük açı $k = 1$ ile elde edilir ve $\arccos(1 - 2/n)$ değeri 0'a gider. Bir ayrıtla yapılan açı, @sec:r-n kısmındaki $\arccos(1/\sqrt{n})$'dir ve $90^\circ$'ye gider. [@hefferon2020, Bölüm Bir, Kısım II], bir köşegen ile bir eksen arasındaki açıyı sorar.
:::

::: hint exr:heron
Üçgenin alanı paralelkenarın alanının yarısıdır, bu yüzden $4A^2 = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 = a^2 b^2 - (\mathbf{u} \cdot \mathbf{v})^2$. $2\mathbf{u} \cdot \mathbf{v} = a^2 + b^2 - c^2$ bulmak için $c^2 = \lVert \mathbf{u} - \mathbf{v} \rVert^2$ ifadesini açın. O zaman $16A^2 = (2ab)^2 - (a^2 + b^2 - c^2)^2$ olur ve $x^2 - y^2 = (x - y)(x + y)$ özdeşliğini iki kez kullanmak formülü verir. Heron'un kendi ispatı [@heath1921] içindedir.
:::
