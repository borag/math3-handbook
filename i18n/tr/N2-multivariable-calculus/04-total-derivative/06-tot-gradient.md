---
title: Gradyan ve teğet düzlem
source: content/N2-multivariable-calculus/04-total-derivative/06-tot-gradient.md
source_hash: "6b09fb89"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Değerleri $\mathbb{R}$ içinde olan bir $f \colon U \to \mathbb{R}$ fonksiyonu için Jacobi matrisi, $n$ sayıdan oluşan bir satırdır. Bu satırı $\mathbb{R}^n$ içinde bir vektör olarak okumak çoğu zaman daha iyidir. Çünkü o zaman türev bir iç çarpıma dönüşür ve A1'deki iç çarpımın geometrisi uygulanır.

## Gradyan

::: definition def:gradient (Gradyan)
$f \colon U \to \mathbb{R}$ fonksiyonunun $\mathbf{a} \in U$ noktasında bütün kısmi türevleri olsun. $f$'nin $\mathbf{a}$ noktasındaki **gradyan**ı (gradient) şu vektördür:
$$ \nabla f(\mathbf{a}) = \big( \partial_1 f(\mathbf{a}), \dots, \partial_n f(\mathbf{a}) \big) \in \mathbb{R}^n . $$ {#eq:tot-gradient}
:::

::: lean def:gradient
:::

$\nabla$ simgesi “nabla” ya da “del” diye okunur. $f$, $\mathbf{a}$ noktasında türevlenebilir olduğunda @thm:jacobian-represents-derivative gereğince $Df(\mathbf{a})\mathbf{h} = \nabla f(\mathbf{a}) \cdot \mathbf{h}$ olur ve @eq:tot-remainder şu biçime gelir:
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \lVert \mathbf{h} \rVert \, \varepsilon(\mathbf{h}) , \qquad \varepsilon(\mathbf{h}) \to 0 . $$

::: proposition prop:directional-from-gradient (Gradyandan yönlü türevler)
$f \colon U \to \mathbb{R}$, $\mathbf{a}$ noktasında türevlenebilir olsun. O zaman her $\mathbf{u} \in \mathbb{R}^n$ için şu eşitlik geçerlidir:
$$ D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = \sum_{i=1}^n \partial_i f(\mathbf{a}) \, u_i . $$ {#eq:tot-directional-gradient}
:::

::: proof
@prop:tot-directional-linear ve @thm:jacobian-represents-derivative gereğince $D_{\mathbf{u}} f(\mathbf{a}) = Df(\mathbf{a})\mathbf{u} = J_f(\mathbf{a})\mathbf{u}$ olur. $J_f(\mathbf{a})$ satırının $\mathbf{u}$ sütunuyla çarpımı, sağdaki toplamdır.
:::

::: lean prop:directional-from-gradient
:::

@ex:tot-directional-example örneğindeki $f(x, y) = xy^2$ için gradyan $(y^2, 2xy)$'dir ve $(1, 2)$ noktasında $(4, 4)$ olur. Fonksiyon bir polinomdur, bu yüzden @thm:c1-implies-differentiable gereğince türevlenebilirdir. O zaman @eq:tot-directional-gradient eşitliğinden $D_{\mathbf{u}} f(1, 2) = 4 \cdot \tfrac{3}{5} + 4 \cdot \tfrac{4}{5} = \tfrac{28}{5}$ bulunur. Bu, tanımdan bulduğumuz sayıdır. Önerme, $f$'nin türevlenebilir olmasını gerektirir. @ex:tot-all-directions örneğindeki $g$ fonksiyonu için orijindeki gradyan $(0, 0)$'dır, oysa $D_{(1, 1)} g(0, 0) = 1$'dir.

## En dik artışın yönü

::: theorem thm:gradient-steepest (Gradyan yokuş yukarıyı gösterir)
$f \colon U \to \mathbb{R}$, $\mathbf{a}$ noktasında türevlenebilir olsun ve $\nabla f(\mathbf{a}) \ne \mathbf{0}$ olsun. $\mathbf{w} = \nabla f(\mathbf{a}) / \lVert \nabla f(\mathbf{a}) \rVert$ alalım. Her $\mathbf{u}$ birim vektörü için şu eşitsizlik geçerlidir:
$$ -\lVert \nabla f(\mathbf{a}) \rVert \le D_{\mathbf{u}} f(\mathbf{a}) \le \lVert \nabla f(\mathbf{a}) \rVert . $$
Üst sınır yalnızca $\mathbf{u} = \mathbf{w}$ için, alt sınır yalnızca $\mathbf{u} = -\mathbf{w}$ için eşitlikle sağlanır. Ayrıca $D_{\mathbf{u}} f(\mathbf{a}) = 0$ eşitliği ancak ve ancak $\mathbf{u}$, $\nabla f(\mathbf{a})$ vektörüne ortogonal ise sağlanır.
:::

::: proof
@prop:directional-from-gradient gereğince $D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = \lVert \nabla f(\mathbf{a}) \rVert \, (\mathbf{w} \cdot \mathbf{u})$ olur. $\mathbf{u}$ ve $\mathbf{w}$ birim vektörler olduğunda şu eşitlikler vardır:
$$ \lVert \mathbf{u} - \mathbf{w} \rVert^2 = 2 - 2\,\mathbf{u} \cdot \mathbf{w} , \qquad \lVert \mathbf{u} + \mathbf{w} \rVert^2 = 2 + 2\,\mathbf{u} \cdot \mathbf{w} . $$
İki sol taraf da en az 0'dır, bu yüzden $-1 \le \mathbf{u} \cdot \mathbf{w} \le 1$ olur. Sağdaki eşitlik yalnızca $\mathbf{u} - \mathbf{w} = \mathbf{0}$ iken, soldaki eşitlik yalnızca $\mathbf{u} + \mathbf{w} = \mathbf{0}$ iken sağlanır. Son ifade, $\lVert \nabla f(\mathbf{a}) \rVert \ne 0$ olduğu için doğrudur.
:::

::: lean thm:gradient-steepest
:::

Demek ki gradyan, $f$'nin en hızlı arttığı yönü gösterir ve uzunluğu bu en büyük değişim hızıdır. Fonksiyon ters yönde en hızlı azalır ve gradyana dik yönde birinci mertebeden değişmez. Bir tepede hızlı tırmanmak isteyen yürüyücü gradyanı izler. Yüksekliğini korumak isteyen yürüyücü ona dik yürür. @fig:tot-steepest-ascent içindeki resim, birçok yön için $D_{\mathbf{u}} f(\mathbf{a})$ hızlarını gösteriyor.

::: figure fig:tot-steepest-ascent {fig=n2-steepest-ascent width=0.6}
$\mathbf{a} = (1, 0.5)$ noktasında $f(x, y) = x^2 + 2y^2$ fonksiyonu, $\nabla f(\mathbf{a}) = (2, 2)$ ve $\mathbf{a}$'dan geçen düzey eğrisi. $D_{\mathbf{u}} f(\mathbf{a}) > 0$ olan 15 birim vektör $\mathbf{u}$ için, $\mathbf{a}$'dan $\mathbf{u}$ yönünde uzunluğu $D_{\mathbf{u}} f(\mathbf{a})$ olan bir ok çıkar. En uzun ok gradyandır. Okların uçları, çapı $\mathbf{a}$'dan $\mathbf{a} + \nabla f(\mathbf{a})$'ya giden kesikli çember üzerindedir, çünkü $\nabla f(\mathbf{a}) \cdot \mathbf{u}$, gradyanın $\mathbf{u}$ üzerindeki izdüşümünün uzunluğudur.
:::

## Gradyanlar ve düzey kümeleri

İki değişkenli bir fonksiyonun $\{f = c\}$ düzey kümesi, yükseklik haritasındaki gibi bir eğridir. $\boldsymbol{\gamma}$, düzey kümesi içinde $\boldsymbol{\gamma}(0) = \mathbf{a}$ olan bir eğri olsun. O zaman her $t$ için $f(\boldsymbol{\gamma}(t)) = c$ olur, yani $f$'nin $\boldsymbol{\gamma}$ boyunca değişim hızı sıfırdır. Bölüm 5'teki zincir kuralı bunu şuna çevirir:
$$ \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 , $$
ve @exr:tot-gradient-level alıştırması bunu şimdi ispatlar. Demek ki gradyan düzey kümesine ortogonaldir: düzey kümesindeki her eğrinin teğet vektörüne ortogonaldir. @fig:tot-gradient-field içindeki resim bunu bütün bir düzey eğrileri ailesi için gösteriyor.

::: figure fig:tot-gradient-field {fig=n2-gradient-field width=0.75}
$c = 0.25, 0.5, 1, 1.5, 2$ için $x^2 + 2y^2 = c$ düzey eğrileri ve bir ızgaranın noktalarında 0.12 ile ölçeklenerek çizilmiş $\nabla f = (2x, 4y)$ gradyanı. Her ok düzey eğrilerini dik açıyla keser ve daha büyük değerlere doğru gösterir. Düzey eğrilerinin birbirine yakın olduğu yerlerde oklar uzundur.
:::

## Teğet düzlem

N1'de $f$ grafiğinin $a$ noktasındaki teğet doğrusu, $x \mapsto f(a) + f'(a)(x - a)$ doğrusal yaklaşımının grafiğidir. İki değişkenli bir fonksiyonun grafiği $\mathbb{R}^3$ içinde bir yüzeydir ve doğrusal yaklaşımının grafiği bir düzlemdir.

::: definition def:tangent-plane (Teğet düzlem)
$U \subseteq \mathbb{R}^2$ olmak üzere $f \colon U \to \mathbb{R}$, $(a, b)$ noktasında türevlenebilir olsun. $z = f(x, y)$ grafiğinin $(a, b, f(a, b))$ noktasındaki **teğet düzlem**i (tangent plane) şu düzlemdir:
$$ z = f(a, b) + f_x(a, b)(x - a) + f_y(a, b)(y - b) . $$ {#eq:tot-tangent-plane}
:::

::: lean def:tangent-plane
:::

Düzlem, grafiğin $(a, b, f(a, b))$ noktasını içerir ve normal vektörü $(f_x(a, b), \, f_y(a, b), \, -1)$'dir. @fig:tot-partial-slices içindeki iki kesit eğrisinin teğet doğrularını da içerir, çünkü $x$ ve $y$ yönlerindeki eğimleri $f_x$ ve $f_y$'dir. Daha genel olarak, her $\mathbf{u}$ yönündeki eğimi, @prop:directional-from-gradient gereğince $D_{\mathbf{u}} f(a, b)$'dir. @def:total-derivative gereğince grafikten düzleme olan düşey uzaklık, $\lVert (x - a, y - b) \rVert$ uzaklığına göre küçüktür. @thm:total-derivative-unique gereğince bu noktadan geçen başka hiçbir düzlemin bu özelliği yoktur. @fig:tot-tangent-plane içindeki resim bir teğet düzlem gösteriyor.

$U \subseteq \mathbb{R}^n$ olmak üzere $f \colon U \to \mathbb{R}$ için, $\mathbf{x} \mapsto f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot (\mathbf{x} - \mathbf{a})$ fonksiyonunun grafiği, @def:hyperplane anlamında $\mathbb{R}^{n+1}$ içinde bir hiperdüzlemdir. Bu, $f$ grafiğinin teğet hiperdüzlemidir.

::: example ex:tot-tangent-plane-sphere (Bir kürenin teğet düzlemi)
$x^2 + y^2 < 9$ açık diski üzerinde $f(x, y) = \sqrt{9 - x^2 - y^2}$ olsun. Grafiği, orijin merkezli 3 yarıçaplı kürenin üst yarısıdır. $(1, 2)$ noktasında $f = 2$, $f_x = -x/f = -1/2$ ve $f_y = -y/f = -1$ bulunur. Teğet düzlem şudur:
$$ z = 2 - \tfrac{1}{2}(x - 1) - (y - 2) , \qquad \text{ya da} \qquad x + 2y + 2z = 9 . $$
Normal vektörü $(1, 2, 2)$, yarıçap boyunca $(1, 2, 2)$ noktasına doğru gösterir. Demek ki kürenin teğet düzlemi, temel geometride olduğu gibi yarıçapa diktir.
:::

::: check chk:tot-gradient
$f(x, y) = x^2 + 2y^2$ olsun. $(1, 0.5)$ noktasında en dik artış yönünü ve en büyük değişim hızını bulun. Sonra $f$ grafiğinin $(1, 0.5)$ noktasının üstündeki noktadaki teğet düzlemini bulun.
:::
