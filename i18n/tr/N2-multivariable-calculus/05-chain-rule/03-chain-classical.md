---
title: Zincir kuralının klasik biçimi
source: content/N2-multivariable-calculus/05-chain-rule/03-chain-classical.md
source_hash: "184ca6f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fizik ve mühendislik kitapları zincir kuralını dönüşümlerin adları yerine niceliklerin adlarıyla yazar. $z = f(x, y)$ olsun; burada $x = x(s, t)$ ve $y = y(s, t)$ iki başka değişkene bağlıdır. O zaman $z$ de $s$ ve $t$'ye bağlıdır ve @eq:chain-entries şöyle okunur:
$$ \frac{\partial z}{\partial s} = \frac{\partial z}{\partial x} \frac{\partial x}{\partial s} + \frac{\partial z}{\partial y} \frac{\partial y}{\partial s}, \qquad \frac{\partial z}{\partial t} = \frac{\partial z}{\partial x} \frac{\partial x}{\partial t} + \frac{\partial z}{\partial y} \frac{\partial y}{\partial t} . $$ {#eq:chain-classical}
Burada $\partial z / \partial x$, $\frac{\partial f}{\partial x}$ türevinin $(x(s, t), y(s, t))$ noktasındaki değeri, $\partial z / \partial s$ ise $(s, t) \mapsto f(x(s, t), y(s, t))$ fonksiyonunun kısmi türevi anlamına gelir. @fig:chain-tree içindeki ağaç, @eq:chain-classical eşitliğini akılda tutmak için bir kural verir: $\partial z / \partial s$ türevini bulmak için $z$'den $s$'ye inen her yolu izleyin, yol boyunca türevleri çarpın ve bu çarpımları bütün yollar üzerinden toplayın.

::: figure fig:chain-tree {fig=n2-chain-tree width=0.55}
$x = x(s, t)$ ve $y = y(s, t)$ olmak üzere $z = f(x, y)$ için değişkenlerin ağacı. Her ayrıt, üstteki değişkenin alttaki değişkene göre kısmi türevini taşır. $z$'den $s$'ye giden, renkli çizilmiş iki yol, @eq:chain-classical içindeki $\partial z / \partial s$ türevinin iki terimini verir.
:::

::: example ex:chain-classical-example (Sayılarla ağaç)
$x = s + t$ ve $y = st$ olmak üzere $z = x^2 y$ olsun ve $x = 3$, $y = 2$ olan $(s, t) = (1, 2)$ noktasını alalım. O zaman $\partial z / \partial x = 2xy = 12$, $\partial z / \partial y = x^2 = 9$, $\partial x / \partial s = 1$ ve $\partial y / \partial s = t = 2$ bulunur. İki yol şunu verir:
$$ \frac{\partial z}{\partial s} = 12 \cdot 1 + 9 \cdot 2 = 30 . $$
Kontrol için, $z = (s + t)^2 st$ olduğundan $\partial z / \partial s = 2(s + t) st + (s + t)^2 t = 12 + 18 = 30$ bulunur.
:::

Klasik gösterim kısadır ama yanıltabilir. $x = x(t)$ olmak üzere $w = f(x, t)$ olsun; böylece $w$, $t$'ye iki yoldan bağlıdır: doğrudan ve $x$ üzerinden. Ağaçta $w$'den $t$'ye giden iki yol vardır ve şu eşitlik geçerlidir:
$$ \frac{dw}{dt} = \frac{\partial f}{\partial x} \frac{dx}{dt} + \frac{\partial f}{\partial t} . $$
$dw/dt$ ve $\partial f / \partial t$ simgeleri farklı şeyler anlatır. $f(x, t) = xt$ ve $x = t$ için $t \mapsto w$ fonksiyonu $t^2$'dir ve $dw/dt = 2t$ olur. Buna karşılık $\partial f / \partial t = x = t$ olur. Bir formül belirsiz kaldığında, @eq:chain-entries içindeki gibi dönüşümleri değişkenleriyle birlikte yazın.

## Eğriler boyunca türevler

Zincir kuralının en yaygın kullanımı @eq:chain-along-curve eşitliğidir: $f$ fonksiyonunun bir $\boldsymbol{\gamma}$ eğrisi boyunca değişim hızı, gradyan ile hız vektörünün iç çarpımıdır.

::: example ex:chain-ellipse-circle (Birim çember üzerinde bir fonksiyon)
$f(x, y) = x^2 + 2y^2$ ve $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$ olsun. O zaman $\varphi(t) = f(\boldsymbol{\gamma}(t)) = \cos^2 t + 2 \sin^2 t = 1 + \sin^2 t$ olur ve $\varphi'(t) = 2 \sin t \cos t$ bulunur. $t = \pi/4$ için bu değer 1'dir. Zincir kuralıyla: nokta $\boldsymbol{\gamma}(\pi/4) = (\tfrac{\sqrt 2}{2}, \tfrac{\sqrt 2}{2})$, oradaki gradyan $\nabla f = (2x, 4y) = (\sqrt 2, 2\sqrt 2)$ ve hız vektörü $\boldsymbol{\gamma}'(\pi/4) = (-\tfrac{\sqrt 2}{2}, \tfrac{\sqrt 2}{2})$ olur. İç çarpımları $-1 + 2 = 1$ eder. Bölümün başındaki @fig:chain-curve içindeki resim iki bakışı da gösteriyor.
:::

Eğri $f$ fonksiyonunun bir düzey kümesi içinde kalırsa $f \circ \boldsymbol{\gamma}$ sabittir ve türevi 0'dır. Bu, Bölüm 4'teki, gradyanın düzey kümelerine ortogonal olduğu iddiasını ispatlar.

::: proposition prop:chain-gradient-level-set (Gradyan düzey kümelerine ortogonaldir)
$f \colon U \to \mathbb{R}$ türevlenebilir olsun ve $\boldsymbol{\gamma} \colon I \to U$, her $t \in I$ için $f(\boldsymbol{\gamma}(t)) = c$ koşulunu sağlayan türevlenebilir bir eğri olsun. O zaman her $t \in I$ için $\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = 0$ olur.
:::

::: proof
$t \mapsto f(\boldsymbol{\gamma}(t))$ fonksiyonu sabittir, bu yüzden türevi 0'dır. @eq:chain-along-curve gereğince bu türev $\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$ ifadesine eşittir.
:::

::: lean prop:chain-gradient-level-set
:::

@fig:chain-curve (a) içindeki resimde $f$ fonksiyonunun gradyanları elipslere enine yönelir ve bir elips boyunca giden bir eğrinin hız vektörü onlara ortogonal olurdu. Bölüm 8, $\nabla f \ne \mathbf{0}$ olan bir noktanın yakınında düzlemdeki bir düzey kümesinin bir eğri olduğunu gösterir; dolayısıyla böyle eğriler vardır.

## Kapalı türev alma

Okuldaki analiz, $x^2 + y^2 = 1$ çemberinin eğimini denklemin türevini alarak bulur: $2x + 2y y' = 0$, dolayısıyla $y' = -x/y$. Zincir kuralı bu kuralı açıklar. $F \colon U \to \mathbb{R}$, açık bir $U \subseteq \mathbb{R}^2$ kümesi üzerinde türevlenebilir olsun ve $y = \phi(x)$, bir aralık üzerinde $F(x, \phi(x)) = 0$ koşulunu sağlayan türevlenebilir bir fonksiyon olsun. $\boldsymbol{\gamma}(x) = (x, \phi(x))$ eğrisinin hız vektörü $(1, \phi'(x))$'tir. $\partial F / \partial y \ne 0$ olan her noktada, kısmi türevler $(x, \phi(x))$ noktasında alınmak üzere, $F(\boldsymbol{\gamma}(x)) = 0$ denkleminin türevi şunu verir:
$$ \frac{\partial F}{\partial x} + \frac{\partial F}{\partial y} \, \phi'(x) = 0, \qquad \text{dolayısıyla} \qquad \phi'(x) = -\frac{\partial F / \partial x}{\partial F / \partial y} $$ {#eq:chain-implicit}
$F = x^2 + y^2 - 1$ için bu ifade $-2x/(2y) = -x/y$ olur. Kural, $\phi$ fonksiyonunun var olduğunu ve türevlenebilir olduğunu varsayar. Bölüm 8'deki kapalı fonksiyon teoremi bunu, $\partial F / \partial y \ne 0$ olan her noktanın yakınında ispatlar.

::: check chk:chain-classical
1. $x = s^2$ ve $y = s + t$ olmak üzere $z = xy$ olsun. $\partial z / \partial s$ türevini ağaçla bulun ve $(s, t) = (1, 1)$ noktasında kontrol edin.
2. $x^3 + y^3 = 9$ eğrisinin $(1, 2)$ noktasındaki eğimini @eq:chain-implicit ile bulun.
:::
