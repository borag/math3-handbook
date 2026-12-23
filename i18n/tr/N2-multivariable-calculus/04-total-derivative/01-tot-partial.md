---
title: Kısmi ve yönlü türevler
source: content/N2-multivariable-calculus/04-total-derivative/01-tot-partial.md
source_hash: "4eb3166c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $U$, $\mathbb{R}^n$ uzayının bir açık alt kümesidir. $U$'nun her $\mathbf{a}$ noktası için $U$ içinde kalan bir $B(\mathbf{a}, r)$ yuvarı vardır. Bu yüzden her $\mathbf{u}$ vektörü ve yeterince küçük her $|t|$ için $\mathbf{a} + t\mathbf{u}$ noktası $U$ içinde yer alır. Açık kümeler üzerinde çalışmamızın nedeni budur: $U$'nun her noktasından her yönde biraz ilerleyebiliriz ve $U$ içinde kalırız.

## Kısmi türevler

İki değişkenli bir $f$ fonksiyonu alın ve ikinci değişkenin $b$ değerini sabitleyin. O zaman $x \mapsto f(x, b)$ tek değişkenli bir fonksiyondur ve N1 anlamında bir türevi vardır. Bu türev, $x$ hareket ederken ve $y$ değeri $b$'de kalırken $f$'nin değişim hızıdır.

::: definition def:partial-derivative (Kısmi türev)
$f \colon U \to \mathbb{R}$ olsun, $\mathbf{a} \in U$ olsun ve $1 \le i \le n$ olsun. $f$'nin $\mathbf{a}$ noktasında $x_i$'ye göre **kısmi türev**i (partial derivative), limit varsa, şudur:
$$ \partial_i f(\mathbf{a}) = \lim_{t \to 0} \frac{f(\mathbf{a} + t\mathbf{e}_i) - f(\mathbf{a})}{t} , $$ {#eq:tot-partial}
Bunu $\frac{\partial f}{\partial x_i}(\mathbf{a})$ diye de yazarız. $(x, y)$ değişkenlerinin bir fonksiyonu için $\partial_1 f$ ve $\partial_2 f$ yerine $f_x$ ve $f_y$ yazarız.
:::

::: lean def:partial-derivative
:::

$\varphi(t) = f(\mathbf{a} + t\mathbf{e}_i)$ olsun. Tek değişkenli bu fonksiyon $i$. koordinatı hareket ettirir, öbürlerini sabit tutar. @eq:tot-partial eşitliği $\partial_i f(\mathbf{a}) = \varphi'(0)$ olduğunu söyler. Bu yüzden N1'in bütün kuralları geçerlidir. $\partial f / \partial x$ değerini hesaplamak için $y$ ve diğer değişkenleri sabit sayarsınız ve $x$'e göre türev alırsınız.

::: example ex:tot-partial-examples (Kısmi türev hesaplamak)
$f(x, y) = x^2 y + \sin(xy)$ olsun. $y$ sabit tutulduğunda $x$'e göre türev şudur:
$$ f_x(x, y) = 2xy + y\cos(xy) , \qquad \text{ve aynı biçimde} \qquad f_y(x, y) = x^2 + x\cos(xy) . $$
$(1, \pi)$ noktasında $f_x = 2\pi - \pi = \pi$ ve $f_y = 1 - 1 = 0$ buluruz.

$g(x, y, z) = x e^{yz}$ olsun. O zaman $\partial_1 g = e^{yz}$, $\partial_2 g = xz\,e^{yz}$ ve $\partial_3 g = xy\,e^{yz}$ olur.
:::

$\mathbb{R}^3$ içindeki $y = b$ düzlemi, $z = f(x, y)$ grafiğini $z = f(x, b)$ eğrisinde keser. $f_x(a, b)$ sayısı bu eğrinin $x = a$ noktasındaki eğimidir. Aynı biçimde $x = a$ düzlemi grafiği, $y = b$ noktasında eğimi $f_y(a, b)$ olan bir eğride keser; @fig:tot-partial-slices içindeki resim bunu gösteriyor.

::: figure fig:tot-partial-slices {fig=n2-partial-slices width=0.8}
$f(x, y) = 1.8 - x^2/2 - 0.4\,y^2$ fonksiyonunun $[-1, 1]^2$ karesi üzerindeki grafiği, $y = 0.5$ ve $x = 0.6$ düzlemleriyle kesilmiş. Kesilen iki eğri, $(0.6, 0.5)$ noktasının üstündeki noktada buluşur. Orada teğet doğrularının eğimleri $f_x(0.6, 0.5) = -0.6$ ve $f_y(0.6, 0.5) = -0.4$'tür.
:::

## Yönlü türevler

Koordinat eksenlerinin özel bir yeri yoktur. $\mathbf{a}$ noktasından herhangi bir $\mathbf{u}$ vektörü boyunca ilerleyebilir ve $f$'nin değişim hızını ölçebiliriz.

::: definition def:directional-derivative (Yönlü türev)
$f \colon U \to \mathbb{R}$ olsun, $\mathbf{a} \in U$ olsun ve $\mathbf{u} \in \mathbb{R}^n$ olsun. $f$'nin $\mathbf{a}$ noktasında $\mathbf{u}$ boyunca **yönlü türev**i (directional derivative), limit varsa, şudur:
$$ D_{\mathbf{u}} f(\mathbf{a}) = \lim_{t \to 0} \frac{f(\mathbf{a} + t\mathbf{u}) - f(\mathbf{a})}{t} , $$ {#eq:tot-directional}
:::

::: lean def:directional-derivative
:::

Kısmi türevler, standart taban vektörleri boyunca alınan yönlü türevlerdir: $\partial_i f(\mathbf{a}) = D_{\mathbf{e}_i} f(\mathbf{a})$. $\mathbf{u}$ bir birim vektör olduğunda $D_{\mathbf{u}} f(\mathbf{a})$, $\mathbf{u}$ yönünde birim uzaklık başına $f$'nin değişim hızıdır. İki değişkenli bir fonksiyonun grafiğinde bu, @fig:tot-directional içindeki gibi, $\mathbf{a}$ noktasından $\mathbf{u}$ yönünde geçen düşey düzlemin grafikten kestiği eğrinin eğimidir.

::: figure fig:tot-directional {fig=n2-directional width=0.8}
@fig:tot-partial-slices içindeki $f$ fonksiyonunun grafiği, $\mathbf{a} = (-0.5, -0.4)$ noktasından birim vektör $\mathbf{u} = (0.8, 0.6)$ yönünde geçen düşey düzlemle kesilmiş. Kesilen eğri $t \mapsto f(\mathbf{a} + t\mathbf{u})$ eğrisidir ve $t = 0$ için teğet doğrusunun eğimi $D_{\mathbf{u}} f(\mathbf{a}) = 0.592$'dir.
:::

Daha uzun bir vektör daha hızlı bir hareket verir. $c \ne 0$ sayısı için $s = ct$ koyarsak şunu buluruz:
$$ \frac{f(\mathbf{a} + t c\mathbf{u}) - f(\mathbf{a})}{t} = c \, \frac{f(\mathbf{a} + s\mathbf{u}) - f(\mathbf{a})}{s} . $$
Sağ taraf varsa $D_{c\mathbf{u}} f(\mathbf{a}) = c \, D_{\mathbf{u}} f(\mathbf{a})$ olur ve $D_{\mathbf{0}} f(\mathbf{a}) = 0$ olur. Birim uzaklık başına bir hız için önce $\mathbf{u}$ vektörünü normuna bölün.

::: example ex:tot-directional-example (Tanımdan bir yönlü türev)
$f(x, y) = xy^2$ olsun, $\mathbf{a} = (1, 2)$ olsun ve $\mathbf{u} = (3/5, 4/5)$ birim vektörü olsun. O zaman şunlar bulunur:
$$ \varphi(t) = f(\mathbf{a} + t\mathbf{u}) = \big(1 + \tfrac{3}{5}t\big)\big(2 + \tfrac{4}{5}t\big)^2 , \qquad \varphi'(0) = \tfrac{3}{5} \cdot 4 + 1 \cdot 2 \cdot 2 \cdot \tfrac{4}{5} = \tfrac{28}{5} . $$
Yani $D_{\mathbf{u}} f(\mathbf{a}) = 28/5$ bulunur. @sec:tot-gradient kısmı aynı sayıyı $f_x$ ve $f_y$ değerlerinden almanın daha hızlı bir yolunu verir.
:::

## Değerleri $\mathbb{R}^m$ içinde olan dönüşümler

$\mathbf{f} \colon U \to \mathbb{R}^m$ dönüşümünün $m$ koordinat fonksiyonu vardır: $\mathbf{f} = (f_1, \dots, f_m)$. Kısmi ve yönlü türevleri aynı @eq:tot-partial ve @eq:tot-directional limitleriyle tanımlanır, ama bu kez limitler $\mathbb{R}^m$ içinde alınır. @prop:top-sequential-criterion ve @prop:coordinatewise-convergence gereğince, $\mathbb{R}^m$ içindeki bir limit ancak ve ancak koordinatların limitleri varsa vardır. Böylece şu eşitlik elde edilir:
$$ \partial_i \mathbf{f}(\mathbf{a}) = \big(\partial_i f_1(\mathbf{a}), \dots, \partial_i f_m(\mathbf{a})\big) , $$
ve sol taraf ancak ve ancak sağ taraftaki her bileşen varsa vardır. $n = 1$ için bu, bir eğrinin Bölüm 3'teki hız vektörüdür.

::: check chk:tot-partial
$f(x, y) = e^x \cos y$ olsun. $f_x$ ve $f_y$ değerlerini hesaplayın ve $\mathbf{u} = (\cos\theta, \sin\theta)$ birim vektörü için $D_{\mathbf{u}} f(0, 0)$ değerini tanımdan hesaplayın.
:::
