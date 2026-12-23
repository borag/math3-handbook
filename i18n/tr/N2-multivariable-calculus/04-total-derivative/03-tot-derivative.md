---
title: Tam türev
source: content/N2-multivariable-calculus/04-total-derivative/03-tot-derivative.md
source_hash: "bef4e80d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de $f$ fonksiyonunun $a$ noktasındaki türevi şu koşulu sağlayan $f'(a)$ sayısıdır:
$$ f(a + h) = f(a) + f'(a) h + h \, \varepsilon(h) , \qquad \varepsilon(h) \to 0 \quad (h \to 0) , $$
bunu @prop:linear-approximation söyler. $h \mapsto f'(a)h$ dönüşümü doğrusaldır ve $h \, \varepsilon(h)$ hatası $h$'ye göre küçüktür. $\mathbb{R}^n$ içinde bu biçimi koruruz. $\mathbf{h}$ artımı bir vektör olur, $f'(a)$ sayısı bir doğrusal dönüşüm olur ve mutlak değerin yerini norm alır.

## Tanım

::: definition def:total-derivative (Tam türev)
$\mathbf{f} \colon U \to \mathbb{R}^m$ ve $\mathbf{a} \in U$ olsun. Bir $T \colon \mathbb{R}^n \to \mathbb{R}^m$ doğrusal dönüşümü için şu eşitlik sağlanıyorsa $\mathbf{f}$, $\mathbf{a}$ noktasında türevlenebilirdir:
$$ \lim_{\mathbf{h} \to \mathbf{0}} \frac{\lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h} \rVert}{\lVert \mathbf{h} \rVert} = 0 . $$ {#eq:tot-derivative}
O zaman $T$, $\mathbf{f}$ dönüşümünün $\mathbf{a}$ noktasındaki **tam türev**i (total derivative) olur ve $D\mathbf{f}(\mathbf{a}) = T$ yazarız. $\mathbf{f}$, $U$ kümesinin her noktasında türevlenebilirse $U$ üzerinde türevlenebilirdir denir.
:::

::: lean def:total-derivative
:::

Bu limit, @def:top-function-limit anlamında $\mathbf{h}$ değişkenli bir fonksiyonun limitidir. Limit, $\mathbf{a} + \mathbf{h} \in U$ olan $\mathbf{h} \ne \mathbf{0}$ vektörleri üzerinden alınır. Bu $\mathbf{h}$ vektörleri, $\mathbf{0}$ etrafında merkezi çıkarılmış küçük bir yuvarı doldurur. N1'deki gibi @eq:tot-derivative şunu söyler:
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h}) , \qquad \boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0} \quad (\mathbf{h} \to \mathbf{0}) , $$ {#eq:tot-remainder}
burada $\mathbf{h} \ne \mathbf{0}$ için $\boldsymbol{\varepsilon}(\mathbf{h})$ hatanın $\lVert \mathbf{h} \rVert$ normuna oranıdır ve $\boldsymbol{\varepsilon}(\mathbf{0}) = \mathbf{0}$ alınır. Koşul, bütün küçük $\mathbf{h}$ vektörleri için birlikte aranır. Her $\varepsilon > 0$ için bütün yönlerde işe yarayan tek bir $\delta > 0$ bulunmalıdır; @fig:tot-linear-approximation-rn içindeki resim bunu gösteriyor. @sec:tot-not-enough kısmındaki yönlü türevlerin vermediği budur.

::: figure fig:tot-linear-approximation-rn {fig=n2-linear-approximation-rn width=0.8}
$f(x, y) = e^x \cos y$ fonksiyonunun $\mathbf{a} = (0, 0)$ noktasındaki $|f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) - Df(\mathbf{a})\mathbf{h}| / \lVert \mathbf{h} \rVert$ bağıl hatası. Burada $Df(\mathbf{a})\mathbf{h} = h_1$ olur. İnce çizgiler hatayı $\mathbf{h} = r(\cos\theta, \sin\theta)$ biçimindeki 12 yön boyunca $r$'nin fonksiyonu olarak gösterir. Kalın çizgi bütün yönler üzerindeki en büyük değerdir. Hepsi $r \to 0$ iken $r$ hızıyla 0'a yakınsar.
:::

::: example ex:tot-derivative-examples (Tanımdan türevler)
1. Bir $L \colon \mathbb{R}^n \to \mathbb{R}^m$ doğrusal dönüşümü için $L(\mathbf{a} + \mathbf{h}) - L\mathbf{a} - L\mathbf{h} = \mathbf{0}$ olur. Yani $L$ her noktada türevlenebilirdir ve $DL(\mathbf{a}) = L$ olur. $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ dönüşümünde her $\mathbf{a}$ için $D\mathbf{f}(\mathbf{a}) = A$ olur. Sabit bir dönüşümün türevi 0'dır.
2. $f(x, y) = xy$ ve $\mathbf{a} = (a, b)$ olsun. O zaman $f(a + h, b + k) - ab = bh + ak + hk$ olur. $T(h, k) = bh + ak$ alırız. $|hk| \le (h^2 + k^2)/2$ olduğundan hata şunu sağlar:
$$ \frac{|hk|}{\lVert (h, k) \rVert} \le \frac{\lVert (h, k) \rVert}{2} \to 0 . $$
Yani $f$, $(a, b)$ noktasında türevlenebilirdir ve $Df(a, b)(h, k) = bh + ak$ olur.
3. $\mathbb{R}^n$ üzerinde $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 = \mathbf{x} \cdot \mathbf{x}$ olsun. O zaman $f(\mathbf{a} + \mathbf{h}) = \lVert \mathbf{a} \rVert^2 + 2\,\mathbf{a} \cdot \mathbf{h} + \lVert \mathbf{h} \rVert^2$ olur ve $\lVert \mathbf{h} \rVert^2$ hatasının $\lVert \mathbf{h} \rVert$ normuna oranı 0'a yakınsar. Yani $Df(\mathbf{a})\mathbf{h} = 2\,\mathbf{a} \cdot \mathbf{h}$ olur.
:::

## Teklik ve ilk sonuçlar

::: theorem thm:total-derivative-unique (Tam türev tektir)
$\mathbf{f} \colon U \to \mathbb{R}^m$ ve $\mathbf{a} \in U$ olsun. $T$ ve $S$ doğrusal dönüşümlerinin ikisi de @eq:tot-derivative koşulunu sağlıyorsa $T = S$ olur.
:::

::: proof
$\mathbf{u}$ bir birim vektör olsun. Küçük $t > 0$ için $\mathbf{a} + t\mathbf{u}$ noktası $U$ içindedir ve $\lVert t\mathbf{u} \rVert = t$ olur. $\mathbf{h} = t\mathbf{u}$ alalım. Üçgen eşitsizliğinden şu çıkar:
$$ \lVert (T - S)(t\mathbf{u}) \rVert \le \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - S\mathbf{h} \rVert + \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h} \rVert . $$
$T - S$ doğrusal olduğundan sol taraf $t \, \lVert (T - S)\mathbf{u} \rVert$ olur. $t = \lVert \mathbf{h} \rVert$ sayısına böler ve $t \to 0$ alırız. Sağdaki iki terim de @eq:tot-derivative gereğince 0'a yakınsar, bu yüzden $(T - S)\mathbf{u} = \mathbf{0}$ olur. Sıfırdan farklı her vektör bir birim vektörün katıdır, bu yüzden $T - S$ sıfır dönüşümüdür.
:::

::: lean thm:total-derivative-unique
:::

İspat, $U$ kümesinin açık olmasını kullanır: $\mathbf{a}$ noktasından her $\mathbf{u}$ yönünde biraz ilerleyebiliriz. Sıradaki sonuç tam türevi yönlü türevlerle bağlar.

::: proposition prop:tot-directional-linear (Türev, yönlü türevleri verir)
$\mathbf{f}$, $\mathbf{a}$ noktasında türevlenebilir olsun. O zaman her $\mathbf{u} \in \mathbb{R}^n$ için $D_{\mathbf{u}} \mathbf{f}(\mathbf{a})$ yönlü türevi vardır ve şu eşitlik geçerlidir:
$$ D_{\mathbf{u}} \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{u} . $$ {#eq:tot-directional-linear}
Özel olarak $\partial_i \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{e}_i$ olur ve $\mathbf{u} \mapsto D_{\mathbf{u}} \mathbf{f}(\mathbf{a})$ dönüşümü doğrusaldır.
:::

::: proof
$\mathbf{u} = \mathbf{0}$ için iki taraf da $\mathbf{0}$'dır. $\mathbf{u} \ne \mathbf{0}$ olsun ve küçük bir $t \ne 0$ ile $\mathbf{h} = t\mathbf{u}$ alalım. Doğrusallık gereğince $D\mathbf{f}(\mathbf{a})(t\mathbf{u}) = t \, D\mathbf{f}(\mathbf{a})\mathbf{u}$ olur, dolayısıyla şu eşitlik vardır:
$$ \Big\lVert \frac{\mathbf{f}(\mathbf{a} + t\mathbf{u}) - \mathbf{f}(\mathbf{a})}{t} - D\mathbf{f}(\mathbf{a})\mathbf{u} \Big\rVert = \lVert \mathbf{u} \rVert \, \frac{\lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - D\mathbf{f}(\mathbf{a})\mathbf{h} \rVert}{\lVert \mathbf{h} \rVert} . $$
$t \to 0$ iken $\mathbf{h} \to \mathbf{0}$ olur ve sağ taraf @eq:tot-derivative gereğince 0'a yakınsar.
:::

::: lean prop:tot-directional-linear
:::

Artık @sec:tot-not-enough kısmındaki örnekler sonuçlanmış olur. @ex:tot-bad-function örneğindeki $f$ fonksiyonu orijinde türevlenebilir değildir, çünkü yönlü türevlerinin çoğu orada yoktur. @ex:tot-all-directions örneğindeki $g$ fonksiyonu da orijinde türevlenebilir değildir, çünkü $\mathbf{u} \mapsto D_{\mathbf{u}} g(0, 0)$ doğrusal değildir. Sıradaki sonuç ikisi için de üçüncü bir neden verir.

::: proposition prop:differentiable-continuous-rn (Türevlenebilir dönüşümler süreklidir)
$\mathbf{f}$, $\mathbf{a}$ noktasında türevlenebilirse $\mathbf{f}$, $\mathbf{a}$ noktasında süreklidir.
:::

::: proof
@eq:tot-remainder eşitliğinden ve @def:operator-norm tanımındaki operatör normundan şu çıkar:
$$ \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) \rVert \le \lVert D\mathbf{f}(\mathbf{a})\mathbf{h} \rVert + \lVert \mathbf{h} \rVert \, \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert \le \big( \lVert D\mathbf{f}(\mathbf{a}) \rVert + \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert \big) \lVert \mathbf{h} \rVert , $$
ve sağ taraf $\mathbf{h} \to \mathbf{0}$ iken 0'a yakınsar.
:::

::: lean prop:differentiable-continuous-rn
:::

## Kurallar

Bir toplamın türevi, türevlerin toplamıdır. $\mathbf{f}$ ve $\mathbf{g}$, $\mathbf{a}$ noktasında türevlenebilir ve $c$ bir sayı ise $\mathbf{f} + \mathbf{g}$ ve $c\mathbf{f}$ de $\mathbf{a}$ noktasında türevlenebilirdir ve türevleri şunlardır:
$$ D(\mathbf{f} + \mathbf{g})(\mathbf{a}) = D\mathbf{f}(\mathbf{a}) + D\mathbf{g}(\mathbf{a}) , \qquad D(c\mathbf{f})(\mathbf{a}) = c \, D\mathbf{f}(\mathbf{a}) . $$
İlk kuralı görmek için @eq:tot-remainder içindeki iki hatayı toplayın ve üçgen eşitsizliğini kullanın. Çarpım kuralı @exr:tot-product-rule alıştırmasındadır, zincir kuralı ise Bölüm 5'in konusudur. Sıradaki sonuç, her seferinde bir koordinatla çalışmamızı sağlar.

::: proposition prop:tot-coordinates (Koordinatlarla türevlenebilirlik)
$\mathbf{f} = (f_1, \dots, f_m)$ dönüşümü, ancak ve ancak her $f_i$ fonksiyonu $\mathbf{a}$ noktasında türevlenebilir ise $\mathbf{a}$ noktasında türevlenebilirdir. O zaman $D\mathbf{f}(\mathbf{a})\mathbf{h} = \big(Df_1(\mathbf{a})\mathbf{h}, \dots, Df_m(\mathbf{a})\mathbf{h}\big)$ olur.
:::

::: proof
Bir $T \colon \mathbb{R}^n \to \mathbb{R}^m$ doğrusal dönüşümünün $T_1, \dots, T_m$ koordinatları doğrusaldır. Doğrusal $T_i \colon \mathbb{R}^n \to \mathbb{R}$ dönüşümlerinin her listesi de böyle bir $T$ verir. Bir $\mathbf{y} \in \mathbb{R}^m$ vektörü için $|y_i| \le \lVert \mathbf{y} \rVert \le |y_1| + \dots + |y_m|$ olur. Bunu, koordinatları $y_i = f_i(\mathbf{a} + \mathbf{h}) - f_i(\mathbf{a}) - T_i\mathbf{h}$ olan $\mathbf{y} = \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h}$ vektörüne uygularız. Böylece @eq:tot-derivative içindeki oran, ancak ve ancak her koordinat için aynı oran 0'a yakınsıyorsa 0'a yakınsar.
:::

::: lean prop:tot-coordinates
:::

::: remark rem:tot-names (Başka adlar)
Tam türev, $\mathbf{f}$ dönüşümünün $\mathbf{a}$ noktasındaki Fréchet türevi ya da diferansiyeli olarak da adlandırılır. Bazı kitaplar bunun için $d\mathbf{f}_{\mathbf{a}}$ ya da $\mathbf{f}'(\mathbf{a})$ yazar. Mathlib'de @eq:tot-derivative ifadesi `HasFDerivAt f T a` olarak yazılır ve $D\mathbf{f}(\mathbf{a})$ ifadesi `fderiv ℝ f a` olur.
:::

::: check chk:tot-derivative
$f(x, y) = x^2 + y^2$ fonksiyonunun $(1, 2)$ noktasında türevlenebilir olduğunu @def:total-derivative tanımından gösterin ve $Df(1, 2)(h, k)$ ifadesini bulun. Sonra @prop:differentiable-continuous-rn önermesini kullanarak @ex:tot-all-directions örneğindeki $g$ fonksiyonunun orijinde türevlenebilir olmadığını bir kez daha gösterin.
:::
