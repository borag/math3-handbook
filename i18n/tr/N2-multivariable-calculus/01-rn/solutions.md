---
title: Çözümler
source: content/N2-multivariable-calculus/01-rn/solutions.md
source_hash: "db0ada45"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rn-points
1. Vektör $(3 - 1, 1 - 0, 0 - 2, 1 + 1) = (2, 1, -2, 2)$ olur ve orta nokta $\tfrac12\big((1, 0, 2, -1) + (3, 1, 0, 1)\big) = (2, \tfrac12, 1, 0)$ olur.
2. $(4, -1, 2) = 4\mathbf{e}_1 - \mathbf{e}_2 + 2\mathbf{e}_3$.
3. Bileşenler $f_1(x, y) = x^2 - y^2$ ve $f_2(x, y) = 2xy$ olur ve $\mathbf{f}(1, 2) = (1 - 4, 4) = (-3, 4)$ bulunur.
:::

::: answer chk:rn-norm
1. $\lVert (1, -2, 2, 4) \rVert = \sqrt{1 + 4 + 4 + 16} = 5$. İki noktanın farkı $(-2, 2, 1)$ olur, bu yüzden aralarındaki uzaklık $\sqrt{4 + 4 + 1} = 3$ olur.
2. $\mathbf{x} \cdot \mathbf{y} = 4 + 10 + 18 = 32$ olur, oysa $\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert = \sqrt{14} \sqrt{77} = \sqrt{1078} \approx 32.83$ olur. Eşitlik ancak ve ancak $\mathbf{y}$, $\mathbf{y} = c\mathbf{x}$ biçiminde bir kat ise sağlanır.
3. $x^2 + y^2 = (x - 2)^2 + y^2$ koşulu $0 = -4x + 4$ olur, bu yüzden noktalar $x = 1$ doğrusunu oluşturur.
:::

::: answer chk:rn-other-norms
1. $\lVert \mathbf{x} \rVert_\infty = 2$, $\lVert \mathbf{x} \rVert = \sqrt{4 + 1 + 0 + 4} = 3$ ve $\lVert \mathbf{x} \rVert_1 = 5$. $n = 4$ ile zincir $2 \le 3 \le 5 \le 2 \cdot 3 \le 4 \cdot 2$ biçiminde okunur.
2. Hayır. $(0, 1) \ne \mathbf{0}$ olduğu hâlde $\nu(0, 1) = 0$ olur, bu yüzden kural 1 bozulur. Kural 2 ve 3 sağlanır.
3. $|x| + |y| = \max(|x|, |y|)$ eşitliği ancak ve ancak $|x|$ ile $|y|$'den küçük olanı 0 ise, yani iki eksen üzerinde geçerlidir.
:::

::: answer chk:rn-linear-maps
1. $\lVert A\mathbf{x} \rVert^2 = 9x^2 + 25y^2 \le 25(x^2 + y^2)$ olur ve eşitlik $\mathbf{e}_2$'de sağlanır, bu yüzden $\lVert A \rVert = 5$. Bir dönme her uzunluğu korur, bu yüzden normu 1'dir.
2. En büyük eleman 2'dir ve Frobenius normu $\sqrt{1 + 4 + 4 + 1} = \sqrt{10} \approx 3.16$ olur, bu yüzden $2 \le \lVert A \rVert \le 3.16$ bulunur. Gerçek değer olan 3 bunların arasında kalır.
3. @prop:linear-maps-continuous gereğince $\lVert T\mathbf{x} - T\mathbf{y} \rVert \le 2 \cdot 0.01 = 0.02$ olur.
:::

::: answer chk:rn-hyperplanes
1. Bir normal vektör $(2, 0, -1, 1)$ olur ve $(2, 0, 0, 0)$ bu hiperdüzlemin bir noktasıdır, çünkü $2 \cdot 2 = 4$.
2. Normal denklem $x + y + z = 1$ olur ve normal vektör $(1, 1, 1)$ olur. İki yönle birlikte düzlem, $(1, 0, 0) + s(-1, 1, 0) + t(-1, 0, 1)$ noktalarının kümesidir.
3. Burada $\mathbf{a} = (1, 2, 2)$ ve $\lVert \mathbf{a} \rVert = 3$ olur, ayrıca $\mathbf{a} \cdot \mathbf{q} - 6 = -1$ olur. Uzaklık $\tfrac13$ olur ve dikmenin ayak noktası $(1, 1, 1) + \tfrac19(1, 2, 2) = (\tfrac{10}{9}, \tfrac{11}{9}, \tfrac{11}{9})$ olur.
:::

## Alıştırmalar

::: solution exr:rn-norms-practice
1. $\lVert \mathbf{x} \rVert = \sqrt{1 + 4 + 0 + 4} = 3$, $\lVert \mathbf{x} \rVert_1 = 5$ ve $\lVert \mathbf{x} \rVert_\infty = 2$. $\lVert \mathbf{y} \rVert = \sqrt{9 + 0 + 1 + 1} = \sqrt{11}$, $\lVert \mathbf{y} \rVert_1 = 5$ ve $\lVert \mathbf{y} \rVert_\infty = 3$.
2. $\mathbf{x} - \mathbf{y} = (-2, -2, 1, 1)$ olur, bu yüzden $d(\mathbf{x}, \mathbf{y}) = \sqrt{10}$ olur. 1-normundaki uzaklık 6, maksimum normundaki uzaklık 2 olur.
3. $\mathbf{x} \cdot \mathbf{y} = 3 + 0 + 0 + 2 = 5$. $\theta$ açısı için $\cos\theta = 5/(3\sqrt{11}) \approx 0.5025$ olur, bu yüzden $\theta \approx 1.044$, yani yaklaşık $59.8$ derecedir.
:::

::: solution exr:rn-cauchy-schwarz-practice
1. $\mathbf{x} \cdot \mathbf{y} = 2 + 3 - 2 = 3$ ve $\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert = 3\sqrt{11} \approx 9.95$ olur, bu yüzden $|3| \le 9.95$.
2. $\mathbf{a} = (1, 2, 2)$ ile fonksiyon $\mathbf{a} \cdot \mathbf{x}$ olur ve Cauchy-Schwarz eşitsizliği küre üzerinde $\mathbf{a} \cdot \mathbf{x} \le \lVert \mathbf{a} \rVert \, \lVert \mathbf{x} \rVert = 3$ verir. Eşitlik $\mathbf{x} = \mathbf{a}/3 = (\tfrac13, \tfrac23, \tfrac23)$ için sağlanır ve değer $\tfrac13 + \tfrac43 + \tfrac43 = 3$ olur. Demek ki en büyük değer 3'tür.
3. @eq:rn-cauchy-schwarz eşitsizliğini $(a, b, c)$ ve $(1, 1, 1)$ vektörlerine uygulayın: $|a + b + c| \le \sqrt{a^2 + b^2 + c^2} \, \sqrt 3$. İki tarafın karesini alın.
:::

::: solution exr:rn-lines-planes
1. Yön $(2, 0, 4) - (1, 2, 3) = (1, -2, 1)$ olur, bu yüzden doğru $(1 + t, 2 - 2t, 3 + t)$ noktalarının kümesidir. İlk düzlemde her $t$ için $(1 + t) + (2 - 2t) + (3 + t) = 6$ olur ve bu hiçbir zaman 3 değildir. Demek ki doğru düzlemi kesmez: yönü $(1, 1, 1)$ normal vektörüne ortogonaldir ve doğru, paralel $x + y + z = 6$ düzleminin içindedir. İkinci düzlemde $2(1 + t) + (2 - 2t) + (3 + t) = 7 + t$ olur ve bu $t = -4$ için 3'tür. Böylece doğru ikinci düzlemi $(-3, 10, -1)$ noktasında keser.
2. Düzlemdeki iki yön $(0, 1, 1) - (1, 1, 0) = (-1, 0, 1)$ ve $(1, 0, 1) - (1, 1, 0) = (0, -1, 1)$ olur. Bunların vektörel çarpımı $(1, 1, 1)$ olur ve $(1, 1, 0)$ noktası $1 + 1 + 0 = 2$ verir. Demek ki düzlem $x + y + z = 2$ olur ve üç nokta da bunu sağlar.
3. Burada $\mathbf{a} = (1, -1, 2, -3, 1)$ ve $\lVert \mathbf{a} \rVert^2 = 16$ olur. Uzaklık $|0 - 8|/4 = 2$ olur ve dikmenin ayak noktası $\mathbf{0} + \tfrac{8}{16}\mathbf{a} = (\tfrac12, -\tfrac12, 1, -\tfrac32, \tfrac12)$ olur.
:::

::: solution exr:rn-unit-spheres
1. İlk küme köşeleri $(\pm 2, 0)$ ve $(0, \pm 2)$ olan karedir, ikincisi orijin merkezli 2 yarıçaplı çemberdir, üçüncüsü köşeleri $(\pm 2, \pm 2)$ olan karedir. Her biri bir sonrakinin içinde kalır ve üçü de $(\pm 2, 0)$ ve $(0, \pm 2)$ noktalarından geçer.
2. Koşul $|x - 1| \le \tfrac12$ ve $|y - 1| \le \tfrac12$ olur: $[\tfrac12, \tfrac32] \times [\tfrac12, \tfrac32]$ karesi.
3. $\max(|x|, |y|)^2 = x^2 + y^2$ eşitliği ancak ve ancak $|x|$ ile $|y|$'den küçük olanı 0 ise geçerlidir: iki eksenin noktaları.
:::

::: solution exr:rn-operator-practice
1. Dönüşüm $\mathbf{e}_1$'i $(0, -3)$'e, $\mathbf{e}_2$'yi $(2, 0)$'a gönderir. Sınırlar $3 \le \lVert A \rVert \le \sqrt{13}$ olur. $\lVert A\mathbf{x} \rVert^2 = 4y^2 + 9x^2 \le 9(x^2 + y^2)$ olduğundan ve eşitlik $\mathbf{e}_1$'de sağlandığından norm 3'tür.
2. Sınırlar $1 \le \lVert A \rVert \le 2$ olur. Burada $A\mathbf{x} = (x + y, x + y)$ olur, bu yüzden Cauchy-Schwarz eşitsizliğiyle $\lVert A\mathbf{x} \rVert = \sqrt 2 \, |x + y| \le \sqrt 2 \cdot \sqrt 2 \, \lVert \mathbf{x} \rVert$ olur. Eşitlik $(1, 1)/\sqrt 2$'de sağlanır, bu yüzden $\lVert A \rVert = 2$ olur, yani norm üst sınıra eşittir.
3. Dönüşüm $\mathbf{x} \mapsto (1, 2, 2) \cdot \mathbf{x}$ olur ve sınırlar $2 \le \lVert A \rVert \le 3$ olur. Cauchy-Schwarz eşitsizliğiyle $|(1, 2, 2) \cdot \mathbf{x}| \le 3 \lVert \mathbf{x} \rVert$ olur ve eşitlik $\mathbf{x} = (1, 2, 2)/3$'te sağlanır. Demek ki $\lVert A \rVert = 3$.
:::

::: solution exr:rn-reverse-triangle
1. Kural 3 gereğince $\nu(\mathbf{x}) = \nu\big((\mathbf{x} - \mathbf{y}) + \mathbf{y}\big) \le \nu(\mathbf{x} - \mathbf{y}) + \nu(\mathbf{y})$ olur, bu yüzden $\nu(\mathbf{x}) - \nu(\mathbf{y}) \le \nu(\mathbf{x} - \mathbf{y})$ olur. $\mathbf{x}$ ile $\mathbf{y}$'yi değiştirmek $\nu(\mathbf{y}) - \nu(\mathbf{x}) \le \nu(\mathbf{y} - \mathbf{x})$ verir ve kural 2'de $c = -1$ alınca $\nu(\mathbf{y} - \mathbf{x}) = \nu(\mathbf{x} - \mathbf{y})$ olur. İki eşitsizlik birlikte istenen sonucu verir.
2. Madde 1 gereğince $0 \le |\nu(\mathbf{x}_k) - \nu(\mathbf{a})| \le \nu(\mathbf{x}_k - \mathbf{a})$ olur ve sıkıştırma teoremi $\nu(\mathbf{x}_k) \to \nu(\mathbf{a})$ verir.
3. $\lVert \mathbf{x} \rVert \ge \lVert \mathbf{y} \rVert$ olsun. Eşitlik $\lVert \mathbf{x} \rVert = \lVert \mathbf{x} - \mathbf{y} \rVert + \lVert \mathbf{y} \rVert$ demektir. Bu, $\mathbf{u} = \mathbf{x} - \mathbf{y}$ ve $\mathbf{v} = \mathbf{y}$ için üçgen eşitsizliğinde eşitliktir. Üçgen eşitsizliğinin ispatındaki gibi karesini alırsak bu, $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ demektir. Cauchy-Schwarz eşitsizliğindeki eşitlik durumu gereğince $\mathbf{u}$ ve $\mathbf{v}$'den biri ötekinin katıdır ve iç çarpım negatif olmadığı için çarpan $\ge 0$ olur. $\mathbf{x}$ ve $\mathbf{y}$ cinsinden: eşitlik ancak ve ancak iki vektörden biri ötekinin negatif olmayan bir katı ise, yani ikisi de orijinden çıkan aynı ışın üzerindeyse geçerlidir.
:::

::: solution exr:rn-diagonal-norm
1. $|d_j|$, $|d_i|$ değerlerinin en büyüğü olsun. O zaman $\lVert D\mathbf{x} \rVert^2 = \sum_i d_i^2 x_i^2 \le d_j^2 \sum_i x_i^2$ olur, bu yüzden $\lVert D \rVert \le |d_j|$ olur. Ayrıca $\lVert \mathbf{e}_j \rVert = 1$ iken $\lVert D\mathbf{e}_j \rVert = |d_j|$ olur, bu yüzden $\lVert D \rVert = |d_j|$ olur.
2. Ortogonal bir $Q$ için $\lVert Q\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T} Q^{\mathsf T} Q \mathbf{x} = \mathbf{x}^{\mathsf T}\mathbf{x} = \lVert \mathbf{x} \rVert^2$ olur. Yani her birim vektör için $\lVert Q\mathbf{x} \rVert = 1$ olur ve $\lVert Q \rVert = 1$ olur. Aynı şekilde her $\mathbf{x}$ için $\lVert QA\mathbf{x} \rVert = \lVert A\mathbf{x} \rVert$ olur, bu yüzden norm tanımındaki iki küme eşittir ve $\lVert QA \rVert = \lVert A \rVert$ olur.
3. Madde 1 ve 2 gereğince $\lVert QD \rVert = \lVert D \rVert = \max_i |d_i|$.
:::

::: solution exr:rn-is-it-a-norm
1. Bir normdur. Yalnızca $x = y = 0$ iken 0 olur, kural 2'yi sağlar ve kural 3 $|x + x'| \le |x| + |x'|$ ile $|y + y'| \le |y| + |y'|$ eşitsizliklerinden çıkar.
2. Bir normdur. $\mathbf{v} = (x, y)$ ve $B = \operatorname{diag}(1, 2)$ ile $\nu(x, y) = \lVert (x, 2y) \rVert = \lVert B\mathbf{v} \rVert$ olur. $B$ tersinir olduğundan $B\mathbf{v} = \mathbf{0}$ yalnızca $\mathbf{v} = \mathbf{0}$ için olur. Kural 2 açıktır ve $\lVert B(\mathbf{v} + \mathbf{w}) \rVert \le \lVert B\mathbf{v} \rVert + \lVert B\mathbf{w} \rVert$ eşitsizliği kural 3'ü verir.
3. Norm değildir: $\nu(1, 1) = 0$ olur, bu yüzden kural 1 bozulur.
4. Norm değildir: $\nu(1, 0) = \nu(0, 1) = 1$ olduğu hâlde $\nu(1, 1) = 4 > 1 + 1$ olur, bu yüzden kural 3 bozulur.
5. Bir normdur. $\nu(x, y) = 0$ ise $x = 0$ ve $x + y = 0$ olur, bu yüzden $y = 0$ olur. Kural 2 açıktır. Kural 3 için $|x + x'| \le |x| + |x'| \le \nu(\mathbf{v}) + \nu(\mathbf{v}')$ ve $|(x + x') + (y + y')| \le |x + y| + |x' + y'| \le \nu(\mathbf{v}) + \nu(\mathbf{v}')$ olur. Yani ikisinden büyüğü en çok $\nu(\mathbf{v}) + \nu(\mathbf{v}')$ olur.
:::

::: solution exr:rn-norm-constants
1. $x^2 + y^2 \le x^2 + 4y^2 \le 4(x^2 + y^2)$ eşitsizliğinden $\lVert \mathbf{x} \rVert \le \nu(\mathbf{x}) \le 2 \lVert \mathbf{x} \rVert$ elde ederiz. $c = 1$ ve $C = 2$ sabitleri en iyisidir, çünkü $\mathbf{e}_1$ solda, $\mathbf{e}_2$ sağda eşitlik verir. $\nu$'nün birim yuvarı, yarı eksenleri 1 ve $\tfrac12$ olan $x^2 + 4y^2 \le 1$ elipsidir. Birim diskin içinde kalır ve ona $(\pm 1, 0)$ noktalarında değer.
2. Her $|x_i| \le \lVert \mathbf{x} \rVert_\infty$ olur ve bu tür $n$ eşitsizliği toplamak sonucu verir. $\mathbf{x} = (1, \dots, 1)$ için iki taraf da $n$ olur, bu yüzden daha küçük bir sabit işe yaramaz.
3. Eşitsizlik, $(|x_1|, \dots, |x_n|)$ ve $(1, \dots, 1)$ için @eq:rn-cauchy-schwarz eşitsizliğidir. Eşitlik ancak ve ancak $(|x_1|, \dots, |x_n|)$ vektörü $(1, \dots, 1)$'in bir katı ise, yani $|x_1| = |x_2| = \dots = |x_n|$ ise sağlanır.
:::

::: solution exr:rn-distance-sets
1. Koşulun karesini alın: $\lVert \mathbf{x} - \mathbf{p} \rVert^2 = \lVert \mathbf{x} - \mathbf{q} \rVert^2$ koşulu $-2\mathbf{p} \cdot \mathbf{x} + \lVert \mathbf{p} \rVert^2 = -2\mathbf{q} \cdot \mathbf{x} + \lVert \mathbf{q} \rVert^2$ olur, yani
$$ 2(\mathbf{q} - \mathbf{p}) \cdot \mathbf{x} = \lVert \mathbf{q} \rVert^2 - \lVert \mathbf{p} \rVert^2 . $$
$\mathbf{q} - \mathbf{p} \ne \mathbf{0}$ olduğu için bu, normal vektörü $\mathbf{q} - \mathbf{p}$ olan bir hiperdüzlemdir. $\tfrac12(\mathbf{p} + \mathbf{q})$ orta noktası bu hiperdüzlemin üzerindedir, çünkü $(\mathbf{q} - \mathbf{p}) \cdot (\mathbf{p} + \mathbf{q}) = \lVert \mathbf{q} \rVert^2 - \lVert \mathbf{p} \rVert^2$.
2. $\mathbf{x}$ birinci hiperdüzlemin üzerinde olsun. @prop:rn-distance-hyperplane gereğince bu noktanın ikinci hiperdüzleme uzaklığı $|\mathbf{a} \cdot \mathbf{x} - b_2| / \lVert \mathbf{a} \rVert = |b_1 - b_2| / \lVert \mathbf{a} \rVert$ olur ve bu sayı her $\mathbf{x}$ için aynıdır. Demek ki iki hiperdüzlem arasındaki en küçük uzaklık $|b_1 - b_2| / \lVert \mathbf{a} \rVert$ olur.
:::

::: solution exr:rn-operator-compute
1. Simetrik $A$ matrisinin özdeğerleri $(5 \pm \sqrt 5)/2$ olur, bu yüzden $\lVert A \rVert = (5 + \sqrt 5)/2 \approx 3.6180339887$ olur. `float64` ile çalışan bir program şunu yazdırır:

| $m$ | tahmin | hata |
| --- | --- | --- |
| 4 | 3.5355339059 | $8.3 \cdot 10^{-2}$ |
| 16 | 3.6160899109 | $1.9 \cdot 10^{-3}$ |
| 64 | 3.6177476645 | $2.9 \cdot 10^{-4}$ |
| 256 | 3.6180312091 | $2.8 \cdot 10^{-6}$ |

2. $A(-\mathbf{u}) = -A\mathbf{u}$ vektörünün normu $A\mathbf{u}$'nunkiyle aynıdır ve $\pi$'den $2\pi$'ye kadar olan açılar, 0'dan $\pi$'ye kadar olan açıların $-\mathbf{u}$ vektörlerini verir.
3. $g(t) = \lVert A\mathbf{u}(t) \rVert^2$ fonksiyonu $\cos^2 t$, $\sin^2 t$ ve $\sin t \cos t$ terimlerinin bir birleşimidir, bu yüzden pürüzsüzdür ve türevi en iyi $t^*$ açısında 0 olur. Burada $t^* = \arctan\big((1 + \sqrt 5)/2\big) \approx 58.3$ derecedir. $t^*$ yakınında, daha küçük terimler farkıyla, $g(t) = g(t^*) - c(t - t^*)^2$ olur; tıpkı bir parabolün tepesi gibi. En yakın ızgara açısı $t^*$'a en çok $\pi/(2m)$ uzaklıktadır, bu yüzden hata en çok yaklaşık $c\pi^2/(4m^2)$ olur. Tablo en az bu hızla azalır; tam adımlar, bir ızgara açısının $t^*$'a ne kadar yakın olduğuna bağlıdır.
:::

::: solution exr:rn-triangle-lean
Mathlib iki eşitsizliği de her normlu grup için ispatlar, bu yüzden `EuclideanSpace ℝ (Fin 3)` içinde de geçerlidirler:

```lean
example (x y : EuclideanSpace ℝ (Fin 3)) : ‖x + y‖ ≤ ‖x‖ + ‖y‖ :=
  norm_add_le x y

example (x y : EuclideanSpace ℝ (Fin 3)) : |‖x‖ - ‖y‖| ≤ ‖x - y‖ :=
  abs_norm_sub_norm_le x y
```

Mathlib'deki ispatlar metni izler. `EuclideanSpace` normu iç çarpımından gelir, üçgen eşitsizliği Cauchy-Schwarz eşitsizliği olan `real_inner_le_norm` sonucundan çıkar ve ters eşitsizlik, @exr:rn-reverse-triangle içindeki gibi üçgen eşitsizliğinden çıkar. $\lVert \mathbf{x} \rVert = \sqrt{x_1^2 + x_2^2 + x_3^2}$ formülü `EuclideanSpace.norm_eq` teoremidir.
:::

::: hint exr:rn-max-row-sum
1. $\lVert \mathbf{x} \rVert_\infty \le 1$ için $|(A\mathbf{x})_i| \le \sum_j |a_{ij}| \, |x_j| \le \sum_j |a_{ij}|$ olur. Eşitlik için toplamı en büyük olan $i$ satırını alın ve $a_{ij} \ge 0$ olan yerlerde $x_j = 1$, $a_{ij} < 0$ olan yerlerde $x_j = -1$ koyun.
2. $\lVert A\mathbf{x} \rVert_1 \le \sum_i \sum_j |a_{ij}| \, |x_j| = \sum_j |x_j| \sum_i |a_{ij}|$ olur ve bu, en büyük sütun toplamının $\lVert \mathbf{x} \rVert_1$ ile çarpımından büyük değildir. Eşitlik için en iyi sütun olan $j$ için $\mathbf{x} = \mathbf{e}_j$ alın.
3. $S$ için ikisi de 2'dir ve $\lVert S \rVert \approx 1.618$ değerinden büyüktür.
:::

::: hint exr:rn-two-by-two
$A^{\mathsf T} A$ matrisinin izi, $A$'nın elemanlarının karelerinin toplamı olan $s$'dir ve determinantı $\Delta^2$'dir. Bu yüzden özdeğerleri $\lambda^2 - s\lambda + \Delta^2 = 0$ denkleminin kökleridir ve @thm:norm-sigma gereğince $\lVert A \rVert^2$ büyük köktür. $S$ için $s = 3$ ve $\Delta = 1$ değerleri $(3 + \sqrt 5)/2$ verir. Madde 3 için eşitlik $s = 2|\Delta|$ demektir ve $s - 2\Delta = (a - d)^2 + (b + c)^2$, $s + 2\Delta = (a + d)^2 + (b - c)^2$ olur.
:::

::: hint exr:rn-norms-compact
@exr:rn-reverse-triangle ve ispattaki üst sınırla $|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le \nu(\mathbf{x} - \mathbf{y}) \le C \lVert \mathbf{x} - \mathbf{y} \rVert$ olur, bu yüzden $\nu$ süreklidir. Birim küre kapalı ve sınırlıdır, bu yüzden $\nu$ bu küre üzerinde bir $c = \nu(\mathbf{a})$ minimumuna ulaşır ve $\mathbf{a} \ne \mathbf{0}$ olduğundan $c > 0$ olur. $\mathbf{x} \ne \mathbf{0}$ için $\nu(\mathbf{x}) = \lVert \mathbf{x} \rVert \, \nu(\mathbf{x} / \lVert \mathbf{x} \rVert) \ge c \lVert \mathbf{x} \rVert$ olur.
:::

::: hint exr:rn-equality-triangle
1. Üçgen eşitsizliğinin ispatındaki gibi karesini alırsak eşitlik $\mathbf{x} \cdot \mathbf{y} = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ demektir. Cauchy-Schwarz eşitsizliğinin eşitlik durumunu kullanın ve çarpanın işaretine bakın.
2. Maksimum normu için $(1, 0)$ ve $(1, 1)$ alın; 1-normu için $(1, 0)$ ve $(0, 1)$ alın.
3. Böyle bir $B$ varsa, madde 1'i $B\mathbf{x}$ ve $B\mathbf{y}$ vektörlerine, maksimum normu için madde 2'deki vektörlerle uygulayın. $B$ tersinir olduğundan $B\mathbf{x}$ ve $B\mathbf{y}$ birbirinin katı değildir.
:::

::: hint exr:rn-minkowski
Bir norm için birim yuvar sınırlıdır ve @thm:norms-equivalent gereğince bir yuvar içerir, kural 2 gereğince simetriktir, kural 2 ve 3 gereğince dışbükeydir ve her $t < 1$ için $\nu(t\mathbf{x}) = t\nu(\mathbf{x}) \le 1$ olması $\nu(\mathbf{x}) \le 1$ verir. Karşıtı için, $K$ bir yuvar içerdiğinden ölçer fonksiyonu sonludur ve $K$ sınırlı olduğundan yalnızca $\mathbf{0}$'da 0 olur. Simetri kural 2'yi verir. Kural 3 için $\mathbf{x}/s$ ve $\mathbf{y}/t$ noktaları $K$'de ise $(\mathbf{x} + \mathbf{y})/(s + t)$ bunlar arasındaki doğru parçasının bir noktasıdır. Son özellik $\{\nu \le 1\} = K$ verir. Minkowski sayılar geometrisinde normlarla dışbükey cisimler arasındaki bu karşılığı kullandı [@minkowski1896].
:::
