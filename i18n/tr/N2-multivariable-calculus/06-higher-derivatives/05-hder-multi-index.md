---
title: Yüksek mertebeden Taylor formülü
source: content/N2-multivariable-calculus/06-higher-derivatives/05-hder-multi-index.md
source_hash: "316067ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkiden büyük mertebelerde $i_1, \dots, i_m$ indisleri üzerindeki toplamlar uzar. @prop:hder-order-free gereğince, $C^m$ sınıfından bir fonksiyon için indislerin sırası önemli değildir; yalnızca her indisin kaç kez geçtiği önemlidir. Çoklu indisler bu sayıları kaydeder.

::: definition def:multi-index (Çoklu indisler)
Uzunluğu $n$ olan bir **çoklu indis** (multi-index), $\alpha_i \ge 0$ tam sayılarından oluşan $\alpha = (\alpha_1, \dots, \alpha_n)$ listesidir. Mertebesi $|\alpha| = \alpha_1 + \dots + \alpha_n$, faktöriyeli $\alpha! = \alpha_1! \cdots \alpha_n!$ ile verilir. $\mathbf{h} \in \mathbb{R}^n$ için $\mathbf{h}^\alpha = h_1^{\alpha_1} \cdots h_n^{\alpha_n}$ yazarız. $C^{|\alpha|}$ sınıfından bir $f$ fonksiyonu için şunu yazarız:
$$ \partial^\alpha f = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n} f , $$
Bu, her $i$ için $x_i$'ye göre $\alpha_i$ kez türev alınarak, herhangi bir sırayla elde edilen kısmi türevdir.
:::

::: lean def:multi-index
:::

Örneğin iki değişkenli durumda $\alpha = (1, 2)$ çoklu indisinin mertebesi $3$, faktöriyeli $1! \, 2! = 2$'dir. $\mathbf{h} = (h, k)$ için $\mathbf{h}^\alpha = h k^2$ ve $\partial^\alpha f = f_{xyy}$ olur. $(0, 0)$ çoklu indisi $\partial^{(0,0)} f = f$ verir. @fig:hder-multi-index-grid içindeki resim, iki değişkenli durumda mertebesi en çok 3 olan çoklu indisleri gösterir.

::: figure fig:hder-multi-index-grid {fig=n2-multi-index-grid width=0.55}
İki değişkenli durumda mertebesi en çok 3 olan $\alpha = (\alpha_1, \alpha_2)$ çoklu indisleri, bir ızgaranın noktaları olarak. Her nokta kendi tek terimlisi $x^{\alpha_1} y^{\alpha_2}$'yi taşır. Mertebesi $m$ olan noktalar $\alpha_1 + \alpha_2 = m$ doğrusu üzerindedir ve bunlardan $m + 1$ tane vardır.
:::

$n$ değişkenli durumda mertebesi $m$ olan çoklu indislerin sayısı, $m$'yi $\ge 0$ olan $n$ tam sayının sıralı toplamı olarak yazma yollarının sayısıdır, yani $\binom{m + n - 1}{n - 1}$'dir. İki değişkenli durumda bu sayı, resimde olduğu gibi $m + 1$'dir. Çok terimli teorem bu gösterimle şöyle yazılır:
$$ (h_1 + \dots + h_n)^m = \sum_{|\alpha| = m} \frac{m!}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-multinomial}
$m!/\alpha!$ katsayısı, her $i$ indisinin $\alpha_i$ kez geçtiği $(i_1, \dots, i_m)$ indis listelerini sayar. $m$ yerin $m!$ sıralaması vardır ve $i$'yi tutan yerlerin $\alpha_i!$ sıralaması aynı listeyi verir.

::: lemma lem:hder-derivatives-along-segment (Bir doğru parçası boyunca türevler) {lean="none: the statement uses multi-indices and the partial derivatives for them, which this library has not defined yet"}
$f$, $U \subseteq \mathbb{R}^n$ açık kümesinde $C^m$ sınıfından olsun ve $\mathbf{a} + t\mathbf{h} \in U$ olan $t$ değerlerinin açık bir aralığında $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ olsun. O zaman
$$ \frac{\varphi^{(m)}(t)}{m!} = \sum_{|\alpha| = m} \frac{\partial^\alpha f(\mathbf{a} + t\mathbf{h})}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-phi-m}
:::

::: proof
$j \le m$ üzerinden tümevarımla şunu gösteririz:
$$ \varphi^{(j)}(t) = \sum_{i_1, \dots, i_j = 1}^{n} h_{i_1} \cdots h_{i_j} \, \partial_{i_j} \cdots \partial_{i_1} f(\mathbf{a} + t\mathbf{h}) . $$
$j = 0$ için bu, $\varphi$'nin tanımıdır. $j < m$ için doğruysa, her terim bir sabitle $C^1$ sınıfından bir $g$ için $g(\mathbf{a} + t\mathbf{h})$ fonksiyonunun çarpımıdır. @eq:chain-along-curve gereğince türevi $\sum_{i} h_{i} \, \partial_{i} g(\mathbf{a} + t\mathbf{h})$ olur ve bu, $j + 1$ için formülü verir. $j = m$ için $(i_1, \dots, i_m)$ listelerini, indislerini sayan $\alpha$ çoklu indisine göre gruplayın. @prop:hder-order-free gereğince bir gruptaki bütün listeler aynı $\partial^\alpha f$ türevini ve aynı $\mathbf{h}^\alpha$ çarpımını verir. Yukarıdaki sayıma göre bir grupta $m!/\alpha!$ liste vardır. $m!$'e bölün.
:::

Lemma ile N1'deki teorem, @sec:hder-taylor kısmındaki gibi bütün mertebelere taşınır.

::: theorem thm:taylor-higher-order-rn (Mertebesi $k$ olan Taylor formülü) {lean="none: the statement uses multi-indices and the partial derivatives for them, which this library has not defined yet"}
$U \subseteq \mathbb{R}^n$ açık, $k \ge 1$ ve $[\mathbf{a}, \mathbf{a} + \mathbf{h}] \subseteq U$ olsun.

1. $f$, $U$ üzerinde $C^{k+1}$ sınıfındaysa $[\mathbf{a}, \mathbf{a} + \mathbf{h}]$ doğru parçası üzerinde öyle bir $\mathbf{c}$ noktası vardır ki
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + \sum_{|\alpha| = k + 1} \frac{\partial^\alpha f(\mathbf{c})}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-taylor-k-lagrange}
2. $f$, $U$ üzerinde $C^k$ sınıfındaysa $\mathbf{h} \to \mathbf{0}$ iken
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + o(\lVert \mathbf{h} \rVert^k) . $$ {#eq:hder-taylor-k-peano}
:::

::: proof
1. $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ fonksiyonu, $[0, 1]$'i içeren açık bir aralıkta $k + 1$ kez türevlenebilirdir. @thm:taylor-lagrange gereğince öyle bir $\tau \in (0, 1)$ vardır ki
$$ \varphi(1) = \sum_{m=0}^{k} \frac{\varphi^{(m)}(0)}{m!} + \frac{\varphi^{(k+1)}(\tau)}{(k+1)!} . $$
Her terimi @eq:hder-phi-m ile değiştirin ve $\mathbf{c} = \mathbf{a} + \tau\mathbf{h}$ alın.
2. $B(\mathbf{a}, r) \subseteq U$ olan bir yuvar ve $\lVert \mathbf{h} \rVert < r$ alın. $k$ yerine $k - 1$ alınarak 1. madde (bu, $k = 1$ için @prop:chain-mvt-scalar ortalama değer teoremidir), doğru parçası üzerinde şu eşitliği sağlayan bir $\mathbf{c}$ noktası verir:
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + \sum_{|\alpha| = k} \frac{\partial^\alpha f(\mathbf{c}) - \partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha . $$
Her koordinat $|h_i| \le \lVert \mathbf{h} \rVert$ sağlar, bu yüzden $|\alpha| = k$ için $|\mathbf{h}^\alpha| \le \lVert \mathbf{h} \rVert^k$ olur. $\alpha! \ge 1$ olduğundan son toplam, en çok $\lVert \mathbf{h} \rVert^k$ ile $\sum_{|\alpha| = k} |\partial^\alpha f(\mathbf{c}) - \partial^\alpha f(\mathbf{a})|$ toplamının çarpımı kadardır. Sonlu sayıda terimin bu toplamı, $k$. mertebeden türevlerin $\mathbf{a}$'daki sürekliliği gereğince $\mathbf{h} \to \mathbf{0}$ iken 0'a yakınsar.
:::

$k = 2$ için $|\alpha| = 2$ üzerindeki toplam $\tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$'dir ve teorem, 1. maddede bir mertebe fazla pürüzsüzlük isteyerek @thm:taylor-second-order-rn teoremini geri verir. İki değişkenli durumda $m$. mertebeden terimler şunlardır:
$$ \sum_{j=0}^{m} \frac{1}{j! \, (m - j)!} \, \frac{\partial^m f}{\partial x^j \, \partial y^{m-j}}(\mathbf{a}) \, h^j k^{m-j} = \frac{1}{m!} \sum_{j=0}^{m} \binom{m}{j} \frac{\partial^m f}{\partial x^j \, \partial y^{m-j}}(\mathbf{a}) \, h^j k^{m-j} , $$
Burada N1'deki binom katsayıları kullanılır.

::: example ex:hder-taylor-three (Üçüncü mertebeden bir Taylor polinomu)
$f(x, y) = e^x \cos y$ fonksiyonunu orijinde alın. 3. mertebeden türevler $f_{xxx} = e^x \cos y$, $f_{xxy} = -e^x \sin y$, $f_{xyy} = -e^x \cos y$ ve $f_{yyy} = e^x \sin y$'dir. Bunların orijindeki değerleri $1, 0, -1, 0$'dır. $(3, 0)$ ve $(1, 2)$ çoklu indislerinin faktöriyelleri $6$ ve $2$'dir. Böylece 3. mertebeden terimler $x^3/6 - xy^2/2$ olur ve polinom şudur:
$$ T_3(x, y) = 1 + x + \tfrac12 (x^2 - y^2) + \tfrac16 (x^3 - 3xy^2) . $$
$(0.1, 0.2)$ noktasında bu polinom $1.0831667$ verir, $f$'nin değeri ise $1.0831411$'dir. Hata, $T_2$ için $0.0019$ iken $0.000026$'ya düşmüştür.
:::

::: check chk:hder-multi-index
1. Üç değişkenli durumda mertebesi 2 olan çoklu indisleri faktöriyelleriyle birlikte listeleyin. Kaç tane vardır?
2. İki değişkenli bir fonksiyonun 4. mertebeden Taylor polinomunda $h^2 k^2$'nin katsayısı nedir?
:::
