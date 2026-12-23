---
title: Parametrize eğriler
source: content/N2-multivariable-calculus/03-curves/01-cur-parametrized.md
source_hash: "c5467c37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: definition def:parametrized-curve (Parametrize eğri)
$\mathbb{R}^n$ içinde bir **parametrize eğri** (parametrized curve), $\mathbb{R}$'nin bir $I$ aralığı üzerinde tanımlı sürekli bir $\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$ dönüşümüdür. Koordinatları, $\boldsymbol{\gamma}(t) = (\gamma_1(t), \dots, \gamma_n(t))$ olacak şekilde $\gamma_1, \dots, \gamma_n \colon I \to \mathbb{R}$ fonksiyonlarıdır. $\boldsymbol{\gamma}(I)$ kümesine eğrinin [iz]{.idx}i denir.
:::

::: lean def:parametrized-curve
:::

$I = [0, 1]$ olduğunda parametrize eğri, @def:path-connected anlamında bir yoldur. Kısaca eğri deriz. $t$ değişkeni parametredir; birçok örnekte zamandır.

Bir eğri, izinden fazlasıdır. $0 \le t \le 2\pi$ için $(\cos t, \sin t)$ ve $(\cos 2t, \sin 2t)$ eğrilerinin izi aynıdır, birim çember. Ama ikincisi çemberi iki kez ve iki kat hızlı dolaşır. $(\cos t, -\sin t)$ eğrisi ise ters yönde dolaşır.

## Hız vektörü

@prop:coordinatewise-convergence gereğince $\mathbb{R}^n$ içindeki noktaların limiti koordinat koordinat alınır. Bu yüzden bir eğrinin türevi, her koordinatta N1'deki türevdir (@def:derivative).

::: definition def:cur-velocity (Hız vektörü)
$\boldsymbol{\gamma}$ eğrisinin her $\gamma_i$ koordinatı $t \in I$ noktasında türevlenebilirse, eğri bu noktada türevlenebilirdir. O zaman $\boldsymbol{\gamma}$ eğrisinin $t$ noktasındaki **hız vektörü** (velocity) şu vektördür:
$$ \boldsymbol{\gamma}'(t) = \lim_{h \to 0} \frac{\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t)}{h} = \big( \gamma_1'(t), \dots, \gamma_n'(t) \big) , $$
bu vektörün $\lVert \boldsymbol{\gamma}'(t) \rVert$ normu da eğrinin $t$ noktasındaki hızıdır. Her koordinat $C^k$ sınıfındaysa eğri $C^k$ sınıfındadır (@def:class-ck).
:::

::: lean def:cur-velocity
:::

$(\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t))/h$ oranı, bir kirişin vektörünün kirişin uçları arasındaki süreye bölünmesidir. Bu yüzden hız vektörü eğri boyunca, hareket yönünü gösterir ve uzunluğu noktanın ne hızla ilerlediğidir. N1'deki kurallar koordinat koordinat geçerlidir: $(\boldsymbol{\gamma} + \boldsymbol{\delta})' = \boldsymbol{\gamma}' + \boldsymbol{\delta}'$, $(c\boldsymbol{\gamma})' = c\boldsymbol{\gamma}'$ ve türevlenebilir bir $\varphi$ gerçek fonksiyonu için $(\boldsymbol{\gamma} \circ \varphi)'(u) = \varphi'(u) \, \boldsymbol{\gamma}'(\varphi(u))$ zincir kuralı. Çarpım kuralı iç çarpım ve vektörel çarpım için de geçerlidir:
$$ (\boldsymbol{\gamma} \cdot \boldsymbol{\delta})' = \boldsymbol{\gamma}' \cdot \boldsymbol{\delta} + \boldsymbol{\gamma} \cdot \boldsymbol{\delta}' , \qquad (\boldsymbol{\gamma} \times \boldsymbol{\delta})' = \boldsymbol{\gamma}' \times \boldsymbol{\delta} + \boldsymbol{\gamma} \times \boldsymbol{\delta}' . $$ {#eq:cur-product-rules}
İki çarpımın her koordinatı, koordinatların çarpımlarının bir toplamıdır ve N1'deki çarpım kuralı (@thm:derivative-rules) her terime uygulanır.

İlk bir kullanım: $\lVert \boldsymbol{\gamma}(t) \rVert$ sabitse $\boldsymbol{\gamma} \cdot \boldsymbol{\gamma}$ da sabittir, dolayısıyla $2\boldsymbol{\gamma} \cdot \boldsymbol{\gamma}' = 0$ olur. Yani orijin merkezli bir küre üzerinde hareket eden bir noktanın hız vektörü, yer vektörüne ortogonaldir.

::: example ex:cur-examples (Doğrular, çemberler ve helisler)
1. $\boldsymbol{\gamma}(t) = \mathbf{a} + t\mathbf{v}$ doğrusunun hız vektörü sabittir ve $\mathbf{v}$'ye eşittir.
2. $\boldsymbol{\gamma}(t) = (r\cos t, r\sin t)$ çemberinin hız vektörü $(-r\sin t, r\cos t)$, hızı da sabit $r$'dir. Her küre üzerinde olduğu gibi hız vektörü yer vektörüne ortogonaldir.
3. $\boldsymbol{\gamma}(t) = (r\cos t, r\sin t, ct)$ helisi $z$ ekseni etrafında dolanır ve her turda $2\pi c$ kadar yükselir. Hız vektörü $(-r\sin t, r\cos t, c)$, hızı $\sqrt{r^2 + c^2}$'dir.
4. Türevlenebilir bir $f \colon I \to \mathbb{R}$ fonksiyonunun grafiği, $\boldsymbol{\gamma}(t) = (t, f(t))$ eğrisinin izidir ve hız vektörü $(1, f'(t))$'dir.
:::

::: definition def:regular-curve (Regüler eğri)
$C^1$ sınıfında bir $\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$ eğrisi, her $t \in I$ için $\boldsymbol{\gamma}'(t) \ne \mathbf{0}$ ise eğriye **regüler** (regular) denir. O zaman $\boldsymbol{\gamma}$ eğrisinin $t$ anındaki teğet doğrusu $\{\boldsymbol{\gamma}(t) + u\boldsymbol{\gamma}'(t) : u \in \mathbb{R}\}$ doğrusudur ve $\mathbf{T}(t) = \boldsymbol{\gamma}'(t) / \lVert \boldsymbol{\gamma}'(t) \rVert$ vektörü [birim teğet]{.idx} vektördür.
:::

::: lean def:regular-curve
:::

Bir fonksiyonun grafiği için teğet doğrusu N1'deki teğet doğrusudur (@def:tangent-line), çünkü doğrultusu olan $(1, f'(t))$ vektörünün eğimi $f'(t)$'dir. Grafikler, doğrular, çemberler ve helisler regüler eğrilerdir. Hız vektörü bir anda $\mathbf{0}$ olan bir eğri orada durup dönebilir.

::: example ex:cur-cycloid (Sikloit)
Yarıçapı 1 olan bir tekerlek, kaymadan $x$ ekseni boyunca yuvarlanıyor. Tekerleğin kenarındaki bir nokta orijinden başlıyor. Tekerlek $t$ açısı kadar döndüğünde merkezi $(t, 1)$ noktasındadır ve nokta şuradadır:
$$ \boldsymbol{\gamma}(t) = (t - \sin t, \ 1 - \cos t) . $$ {#eq:cur-cycloid}
Bu eğri [sikloit]{.idx}tir ve @fig:cur-cycloid içindeki resimde çizilmiştir. Hız vektörü $(1 - \cos t, \sin t)$'dir ve hızı şudur:
$$ \lVert \boldsymbol{\gamma}'(t) \rVert = \sqrt{2 - 2\cos t} = 2 \left| \sin \tfrac{t}{2} \right| , $$
burada $1 - \cos t = 2\sin^2(t/2)$ eşitliğini kullandık. Nokta yere değdiğinde, yani $t = 0, 2\pi, 4\pi, \dots$ için hız 0'dır. Orada izin bir sivri ucu, yani keskin bir noktası vardır ve sikloit regüler değildir. Hız en büyük değeri olan 2'ye en üst noktada ulaşır. Orada nokta, merkezin iki katı hızla ileri gider.
:::

::: figure fig:cur-cycloid {fig=n2-cycloid width=0.9}
$0 \le t \le 4\pi$ için @eq:cur-cycloid sikloidi: $x$ ekseni üzerinde sivri uçları olan iki kemer. Tekerlek $t = 2.2$ için çizilmiştir: merkezi $(2.2, 1)$, kenarındaki nokta $\boldsymbol{\gamma}(2.2)$ ve o noktadaki hız vektörü gösterilmiştir.
:::

::: pitfall pit:cur-smooth-corner (Pürüzsüz bir eğri köşeli olabilir)
$\boldsymbol{\gamma}(t) = (t^2, t^3)$ eğrisinin her koordinatı bir polinomdur, bu yüzden her $k$ için $C^k$ sınıfındadır. İzi, orijinde sivri ucu olan $y^2 = x^3$ kümesidir. Bunda bir çelişki yoktur: $(2t, 3t^2)$ hız vektörü $t = 0$ için $\mathbf{0}$'dır, dolayısıyla eğri regüler değildir. Regüler bir eğrinin her noktada bir teğet doğrusu vardır ve @exr:cur-regular-graph alıştırması, her anın yakınında izin, koordinatlardan birinin bir $C^1$ fonksiyonunun grafiği olduğunu gösterir.
:::

::: check chk:cur-parametrized
1. $\boldsymbol{\gamma}(t) = (e^t \cos t, e^t \sin t)$ eğrisinin hız vektörünü ve hızını bulun. Eğri regüler mi?
2. $(\cos t, \sin t, t)$ helisinin $t = \pi/2$ anındaki teğet doğrusunu bulun.
:::
