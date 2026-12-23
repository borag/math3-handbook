---
title: Diğer normlar
source: content/N2-multivariable-calculus/01-rn/03-rn-other-norms.md
source_hash: "0fc24145"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sokakları ızgara biçiminde olan bir şehirde, bir taksi $(0, 0)$ köşesinden $(3, 4)$ köşesine, sokaklar boyunca hangi yolu izlerse izlesin, $3 + 4 = 7$ blok yol gider. Satranç tahtasındaki bir şah, 3 kare yana ve 4 kare yukarı gitmek için $\max(3, 4) = 4$ hamle yapar, çünkü çapraz bir hamle iki koordinatı aynı anda değiştirir. Bu iki sayı da $(3, 4)$ noktasının orijine ne kadar uzak olduğunu ölçer ve hiçbiri Öklid uzaklığı olan 5 değildir. Üç ölçünün hepsi, bir vektörün büyüklüğünü yararlı kılan özellikleri paylaşır.

::: definition def:rn-norm (Norm)
$\mathbb{R}^n$ üzerinde bir **norm**, $\nu \colon \mathbb{R}^n \to \mathbb{R}$ biçiminde bir fonksiyondur ve $\mathbb{R}^n$ içindeki her $\mathbf{x}$ ve $\mathbf{y}$ ile her $c$ gerçek sayısı için şunları sağlar:

1. $\nu(\mathbf{x}) \ge 0$ ve $\nu(\mathbf{x}) = 0$ yalnızca $\mathbf{x} = \mathbf{0}$ iken olur;
2. $\nu(c\mathbf{x}) = |c| \, \nu(\mathbf{x})$;
3. $\nu(\mathbf{x} + \mathbf{y}) \le \nu(\mathbf{x}) + \nu(\mathbf{y})$.
:::

::: lean def:rn-norm
:::

Öklid normu, @prop:length-rules ve üçgen eşitsizliği gereğince bir normdur. Bir norm, aynı ispatla, @prop:rn-distance-rules içindeki üç özelliği taşıyan bir $\nu(\mathbf{x} - \mathbf{y})$ uzaklığı verir. $\lVert \mathbf{x} \rVert$ simgesini Öklid normu için saklarız. Diğer normları alt indisle ya da $\nu$ gibi bir harfle yazarız.

::: definition def:max-norm (Maksimum normu ve 1-normu)
$\mathbb{R}^n$ içindeki bir $\mathbf{x}$ vektörünün **maksimum normu** (max norm) ve **1-normu** (1-norm) şöyledir:
$$ \lVert \mathbf{x} \rVert_\infty = \max\big( |x_1|, |x_2|, \dots, |x_n| \big) , \qquad \lVert \mathbf{x} \rVert_1 = |x_1| + |x_2| + \dots + |x_n| . $$
:::

::: lean def:max-norm
:::

$\mathbf{x} = (3, -4)$ için $\lVert \mathbf{x} \rVert_\infty = 4$, $\lVert \mathbf{x} \rVert = 5$ ve $\lVert \mathbf{x} \rVert_1 = 7$ buluruz. 1-normu taksinin uzaklığı, maksimum normu ise şahın uzaklığıdır. Adlar, $p \ge 1$ için $\lVert \mathbf{x} \rVert_p = (|x_1|^p + \dots + |x_n|^p)^{1/p}$ norm ailesinden gelir. Bu aile $p = 2$ için Öklid normunu içerir ve $p \to \infty$ iken maksimum normuna yakınsar.

::: proposition prop:rn-max-one-norms (Maksimum normu ve 1-normu birer normdur)
$\lVert \cdot \rVert_\infty$ ve $\lVert \cdot \rVert_1$ fonksiyonları $\mathbb{R}^n$ üzerinde birer normdur.
:::

::: proof
İkisi de $|x_i| \ge 0$ sayılarının toplamı ya da maksimumudur ve ikisi de yalnızca her $x_i$ sıfır iken sıfırdır. $|c x_i| = |c| \, |x_i|$ olduğundan ikisi de 2. kuralı sağlar. 3. kural için N1'deki üçgen eşitsizliği her $i$ için $|x_i + y_i| \le |x_i| + |y_i|$ verir. $i$ üzerinden toplamak $\lVert \mathbf{x} + \mathbf{y} \rVert_1 \le \lVert \mathbf{x} \rVert_1 + \lVert \mathbf{y} \rVert_1$ verir. Maksimum normu için her $i$ için $|x_i| + |y_i| \le \lVert \mathbf{x} \rVert_\infty + \lVert \mathbf{y} \rVert_\infty$ olduğundan, en büyük $|x_i + y_i|$ en çok $\lVert \mathbf{x} \rVert_\infty + \lVert \mathbf{y} \rVert_\infty$ olur.
:::

::: lean prop:rn-max-one-norms
:::

Bir $\nu$ normunun [birim yuvar]{.idx}ı $\{\mathbf{x} : \nu(\mathbf{x}) \le 1\}$ kümesidir. @fig:rn-unit-balls içindeki resim düzlemdeki üç birim yuvarı gösterir: 1-normu için köşesi üzerinde duran bir kare, Öklid normu için bir disk ve maksimum normu için bir kare. $\mathbb{R}^3$ içinde bunlar bir sekizyüzlü, içi dolu bir küre ve bir küptür. Her birim yuvar orijine göre simetriktir ve iki noktasıyla birlikte aralarındaki doğru parçasını da içerir. @exr:rn-minkowski alıştırması bu özelliklerin normların birim yuvarlarını karakterize ettiğini gösterir.

## Normları karşılaştırmak

Üç norm farklı değerler alır ama birbirinden hiçbir zaman çok uzak olmaz.

::: proposition prop:rn-norm-inequalities (Normlar arasındaki eşitsizlikler)
$\mathbb{R}^n$ içindeki her $\mathbf{x}$ için
$$ \lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \lVert \mathbf{x} \rVert_1 \le \sqrt n \, \lVert \mathbf{x} \rVert \le n \lVert \mathbf{x} \rVert_\infty . $$ {#eq:rn-norm-inequalities}
:::

::: proof
$|x_j|$, $|x_i|$ sayılarının en büyüğü olsun. O zaman $\lVert \mathbf{x} \rVert_\infty^2 = x_j^2 \le x_1^2 + \dots + x_n^2 = \lVert \mathbf{x} \rVert^2$ olur, bu birinci eşitsizliktir. Bir toplamın karesini açmak $\lVert \mathbf{x} \rVert_1^2 = \sum_i x_i^2 + \sum_{i \ne k} |x_i| |x_k| \ge \lVert \mathbf{x} \rVert^2$ verir, bu ikinci eşitsizliktir. Üçüncüsü, $x_i$ yerine $|x_i|$ ve her $i$ için $y_i = 1$ alınmış @eq:rn-cauchy-schwarz eşitsizliğidir. Dördüncüsü, her $x_i^2 \le x_j^2$ olduğundan $\lVert \mathbf{x} \rVert^2 \le n x_j^2$ olması nedeniyle geçerlidir.
:::

::: lean prop:rn-norm-inequalities
:::

@eq:rn-norm-inequalities içindeki hiçbir sabit daha küçük yapılamaz. $\mathbf{x} = \mathbf{e}_1$ için ilk iki eşitsizlik eşitliktir. $\mathbf{x} = (1, 1, \dots, 1)$ için son ikisi eşitliktir: $\lVert \mathbf{x} \rVert_1 = n$, $\lVert \mathbf{x} \rVert = \sqrt n$ ve $\lVert \mathbf{x} \rVert_\infty = 1$. Sabitler $n$ ile birlikte büyür, bu yüzden yüksek boyutta normlar büyük bir çarpanla birbirinden ayrılabilir. Ama her sabit $n$ için her norm, diğer her normun en çok sabit bir katıdır.

::: definition def:equivalent-norms (Denk normlar)
$\mathbb{R}^n$ üzerindeki iki $\nu$ ve $\mu$ normu için şu eşitsizliği sağlayan $c > 0$ ve $C > 0$ sayıları varsa bu normlara **denk normlar** (equivalent norms) denir:
$$ c \, \mu(\mathbf{x}) \le \nu(\mathbf{x}) \le C \, \mu(\mathbf{x}) \quad \text{her } \mathbf{x} \text{ için, uzay: } \mathbb{R}^n . $$
:::

::: lean def:equivalent-norms
:::

Yuvarlar açısından, $\nu(\mathbf{x}) \le C \mu(\mathbf{x})$ eşitsizliği, $\mu(\mathbf{x}) \le r/C$ yuvarının $\nu(\mathbf{x}) \le r$ yuvarının içinde kaldığını söyler. Yani denk normların yuvarları, @fig:rn-norm-equivalence içindeki gibi iç içedir: bir normun her yuvarı, öbür normun aynı merkezli bir yuvarını içerir ve bir başkasının içinde kalır. @prop:rn-norm-inequalities gereğince maksimum normu, Öklid normu ve 1-normu birbirine denktir.

::: figure fig:rn-norm-equivalence {fig=n2-norm-equivalence width=0.55}
Öklid birim diski, maksimum normunun iki yuvarı arasında kalır: dışta $\lVert \mathbf{x} \rVert_\infty \le 1$ karesi, içte $\lVert \mathbf{x} \rVert_\infty \le 1/\sqrt 2$ karesi. Bunlar, düzlemdeki $\lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \sqrt 2 \, \lVert \mathbf{x} \rVert_\infty$ eşitsizliklerinin yuvar olarak çizilmiş hâlidir.
:::

::: theorem thm:norms-equivalent ($\mathbb{R}^n$ üzerindeki bütün normlar denktir)
$\mathbb{R}^n$ üzerindeki herhangi iki norm denktir.
:::

::: proof
Bu bağıntı simetrik ve geçişkendir: $c\mu \le \nu \le C\mu$ eşitsizliğinden $\mu \le \nu/c$ ve $\nu/C \le \mu$ elde ederiz ve iki eşitsizlik zinciri birbiriyle çarpılabilir. Bu yüzden bir $\nu$ normunu Öklid normuyla karşılaştırmak yeterlidir. @eq:rn-standard-basis içindeki gibi $\mathbf{x} = \sum x_i \mathbf{e}_i$ olsun. Bir normun 2. ve 3. kuralları ile @eq:rn-cauchy-schwarz gereğince
$$ \nu(\mathbf{x}) \le \sum_{i=1}^{n} |x_i| \, \nu(\mathbf{e}_i) \le \lVert \mathbf{x} \rVert \, \Big( \sum_{i=1}^{n} \nu(\mathbf{e}_i)^2 \Big)^{1/2} = C \lVert \mathbf{x} \rVert . $$
Bu, $C > 0$ olan üst sınırdır.

Alt sınır için çelişki yoluyla ilerleriz. $c \lVert \mathbf{x} \rVert \le \nu(\mathbf{x})$ eşitsizliğini bütün $\mathbf{x}$ vektörleri için birden sağlayan hiçbir $c > 0$ olmadığını varsayalım. O zaman her $k \ge 1$ için $\nu(\mathbf{y}_k) < \lVert \mathbf{y}_k \rVert / k$ olan bir $\mathbf{y}_k$ vektörü vardır. Bu durumda $\mathbf{y}_k \ne \mathbf{0}$ olur ve $\mathbf{x}_k = \mathbf{y}_k / \lVert \mathbf{y}_k \rVert$ için $\lVert \mathbf{x}_k \rVert = 1$ ve $\nu(\mathbf{x}_k) < 1/k$ olur.

@eq:rn-coordinate-bound gereğince $\mathbf{x}_k$ vektörünün her koordinatı $[-1, 1]$ aralığındadır. Bolzano-Weierstrass teoremi (@thm:bolzano-weierstrass) gereğince birinci koordinatların yakınsak bir alt dizisi vardır. Bu alt dizi boyunca ikinci koordinatların yakınsak bir alt dizisi vardır ve böyle devam eder. $n$ adım sonra, bütün koordinatları yakınsayan bir $(\mathbf{x}_{k_j})$ alt dizisi elde ederiz. Limitlerin oluşturduğu nokta $\mathbf{a}$ olsun. Her $|x_{k_j, i} - a_i|$ 0'a yakınsar, bu yüzden $\lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert \le \sqrt n \, \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert_\infty$ de 0'a yakınsar.

@exr:rn-reverse-triangle içindeki ters üçgen eşitsizliği gereğince $\big| \lVert \mathbf{x}_{k_j} \rVert - \lVert \mathbf{a} \rVert \big| \le \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert$ olur, bu yüzden $\lVert \mathbf{a} \rVert = 1$ bulunur. 3. kural ve üst sınır gereğince
$$ \nu(\mathbf{a}) \le \nu(\mathbf{x}_{k_j}) + \nu(\mathbf{a} - \mathbf{x}_{k_j}) < \frac{1}{k_j} + C \lVert \mathbf{a} - \mathbf{x}_{k_j} \rVert . $$
Sağ taraf 0'a yakınsar, bu yüzden $\nu(\mathbf{a}) = 0$ olur ve 1. kural gereğince $\mathbf{a} = \mathbf{0}$ çıkar. Bu, $\lVert \mathbf{a} \rVert = 1$ ile çelişir.
:::

::: lean thm:norms-equivalent
:::

Alt dizilerle yapılan adım, $\mathbb{R}^n$ içindeki Bolzano-Weierstrass teoremidir. Bölüm 2 bu teoremi eksiksiz ispatlar (@thm:bolzano-weierstrass-rn). @exr:rn-norms-compact alıştırması, Bölüm 2'deki uç değer teoremiyle alt sınırın ikinci bir ispatını verir.

Bölüm 2 noktalardan oluşan bir dizinin limitini tanımlar: $\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$ ise $\mathbf{x}_k \to \mathbf{a}$ olur. $\nu$ başka bir norm ise $c \lVert \mathbf{x}_k - \mathbf{a} \rVert \le \nu(\mathbf{x}_k - \mathbf{a}) \le C \lVert \mathbf{x}_k - \mathbf{a} \rVert$ olur, bu yüzden ancak ve ancak $\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$ ise $\nu(\mathbf{x}_k - \mathbf{a}) \to 0$ olur. Bütün normlar aynı yakınsak dizileri aynı limitlerle verir, dolayısıyla aynı sürekli fonksiyonları da verir. Maksimum normuyla $\mathbf{x}_k \to \mathbf{a}$, her koordinatın yakınsaması demektir. Her ispatta onu en kısa yapan normu seçebiliriz.

::: remark rem:rn-infinite-dimension (Fonksiyon uzaylarında normlar)
@thm:norms-equivalent sonlu boyutu gerektirir. $[0, 1]$ üzerindeki sürekli fonksiyonlarda, N1'deki düzgün norm $\lVert f \rVert_{[0, 1]} = \sup |f|$ (@def:uniform-norm) ve $\int_0^1 |f|$ integrali birer normdur. $f_k(x) = x^k$ için düzgün norm 1'dir, integral ise $1/(k + 1)$'dir. Bu yüzden $c \sup |f| \le \int_0^1 |f|$ eşitsizliğini bütün $f$ fonksiyonları için birden sağlayan bir $c > 0$ yoktur ve iki norm denk değildir. $(f_k)$ dizisi integral normuna göre 0'a yakınsar, düzgün norma göre yakınsamaz.
:::

::: check chk:rn-other-norms
1. $(2, -1, 0, 2)$ vektörünün üç normunu hesaplayın ve @eq:rn-norm-inequalities eşitsizliğini bu vektör için kontrol edin.
2. $\nu(x, y) = |x|$ fonksiyonu $\mathbb{R}^2$ üzerinde bir norm mudur? Hangi kural bozulur?
3. $\mathbb{R}^2$ içinde $\lVert \mathbf{x} \rVert_1 = \lVert \mathbf{x} \rVert_\infty$ olan bütün $\mathbf{x}$ vektörlerini bulun.
:::
