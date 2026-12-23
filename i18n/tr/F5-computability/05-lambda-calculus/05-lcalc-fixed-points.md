---
title: "Sabit noktalar ve özyineleme"
source: content/F5-computability/05-lambda-calculus/05-lcalc-fixed-points.md
source_hash: "50c6303a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Özyinelemeli bir tanım, tanımladığı fonksiyonun adını sağ tarafta kullanır, oysa bir λ-teriminde ad yoktur. Çıkış yolu, tanımı bir denklem olarak okumaktır: faktöriyel, $f$'yi $\lambda n.\, \text{eğer } n = 0 \text{ ise } 1 \text{, değilse } n \cdot f(n - 1)$ terimine gönderen dönüşümün bir sabit noktasıdır.

::: theorem thm:lcalc-fixed-point (Sabit nokta teoremi)
Her $F$ terimi için $F X =_\beta X$ olan bir $X$ terimi vardır. Böyle bir $X$, $\mathsf{Y} F$'dir; burada
$$ \mathsf{Y} = \lambda f.\, (\lambda x.\, f (x x))(\lambda x.\, f (x x)). $$ {#eq:lcalc-y}
:::

::: proof
$W = \lambda x.\, F (x x)$ olsun. O zaman $\mathsf{Y} F \to_\beta W W \to_\beta F (W W)$ ve $F (\mathsf{Y} F) \to_\beta F (W W)$ olur. Yani $\mathsf{Y} F$ ile $F (\mathsf{Y} F)$ terimlerinin ortak indirgenmişi $F (W W)$'dir ve $F (\mathsf{Y} F) =_\beta \mathsf{Y} F$ olur.
:::

::: lean thm:lcalc-fixed-point
:::

Her $F$ için $Z F =_\beta F (Z F)$ olan kapalı bir $Z$ terimine **sabit nokta kombinatörü** (fixed point combinator) denir. $\mathsf{Y}$, Curry'nin kombinatörüdür.

::: proposition prop:lcalc-y-combinator (İki sabit nokta kombinatörü)
1. $\mathsf{Y}$ bir sabit nokta kombinatörüdür, ama bir $g$ değişkeni için $\mathsf{Y} g$, $g (\mathsf{Y} g)$'ye indirgenmez.
2. $A = \lambda x f.\, f (x x f)$ olmak üzere Turing'in $\Theta = A A$ terimi bir sabit nokta kombinatörüdür ve $2$ adımda $\Theta F \twoheadrightarrow_\beta F (\Theta F)$ olur.
:::

::: proof
1. $V = \lambda x.\, f (x x)$ olsun; böylece $\mathsf{Y} = \lambda f.\, V V$ olur. Ayrıca $W = V[g/f]$ olsun. Bir indirgemenin uzunluğu üzerinden tümevarımla, $\mathsf{Y} g$'nin her indirgenmişi bir $k \ge 0$ için $(\lambda f.\, f^k (V V))\, g$ ya da $g^k (W W)$ biçimindedir. Bunların hiçbiri $g (\mathsf{Y} g)$ değildir.
2. $\Theta F = A A F \to_\beta (\lambda f.\, f (A A f)) F \to_\beta F (A A F) = F (\Theta F)$.
:::

::: lean prop:lcalc-y-combinator
:::

@fig:lcalc-y her ikisini de çizer.

::: figure fig:lcalc-y {fig=f5-lcalc-y width=1.0}
Solda: $\mathsf{Y} g$ ile $g (\mathsf{Y} g)$ birbirine indirgenmez, ama ikisi de $W = \lambda x.\, g (x x)$ olmak üzere $g (W W)$'ye ulaşır: biri $2$ adımda, öbürü $1$ adımda. Sağda: Turing'in $\Theta g$ terimi $g (\Theta g)$'ye $2$ adımda ulaşır, yani açılım bir indirgemedir.
:::

## Özyineleme

Özyinelemeli bir tanım artık bir sabit noktadır. Faktöriyel için şunları tanımlayalım:
$$ \mathsf{F} = \lambda f n.\, \mathsf{if}\, (\mathsf{iszero}\, n)\, c_1\, (\mathsf{mult}\, n\, (f\, (\mathsf{pred}\, n))), \qquad \mathsf{fact} = \mathsf{Y}\, \mathsf{F}. $$ {#eq:lcalc-fact}
O zaman $\mathsf{fact} =_\beta \mathsf{F}\, \mathsf{fact}$ olur, dolayısıyla $\mathsf{fact}\, c_0 =_\beta c_1$ ve $n \ge 1$ için şu geçerlidir:
$$ \mathsf{fact}\, c_n =_\beta \mathsf{if}\, (\mathsf{iszero}\, c_n)\, c_1\, (\mathsf{mult}\, c_n\, (\mathsf{fact}\, (\mathsf{pred}\, c_n))) =_\beta \mathsf{mult}\, c_n\, (\mathsf{fact}\, c_{n - 1}). $$
$n$ üzerinden tümevarımla $\mathsf{fact}\, c_n =_\beta c_{n!}$ elde edilir ve @thm:lcalc-unique-normal-form gereğince $\mathsf{fact}\, c_n \twoheadrightarrow_\beta c_{n!}$ olur. @fig:lcalc-factorial adımları sayar.

Ackermann-Péter fonksiyonunun (@def:prec-ackermann) sabit nokta kombinatörü olmadan kurulmuş bir terimi bile vardır: $\mathsf{ack} = \lambda m.\, m\, (\lambda f n.\, n f (f c_1))\, \mathsf{succ}$ terimi yinelemeyi yineler (@exr:lcalc-ackermann).

::: figure fig:lcalc-factorial {fig=f5-lcalc-factorial width=1.0}
$n \le 6$ için $\mathsf{fact}\, c_n$ teriminden $c_{n!}$ terimine normal sıradaki adımlar, logaritmik ölçekte; $12$'den $666\,652$'ye kadar. Kesikli çizgi $n!$'dir: adımlar biraz daha hızlı artar, çünkü $c_{n!}$, $f$'nin $n!$ uygulamasını yazar.
:::

Burada normal sıra gerekir: uygulamalı sıra, $\mathsf{Y}$'nin $\lambda f$'sinin altında indirger ve onun $V V$ terimini sonsuza kadar açar. Argümanları önce değerlendiren diller, özyinelemeli çağrıyı bir $\lambda$ içine sarar.

::: check chk:lcalc-fixed-points
1. $\Theta$ kullanarak $X =_\beta X\, a$ olan bir $X$ terimi bulun.
2. $\mathsf{I} = \lambda x.\, x$ olmak üzere $\mathsf{Y}\, \mathsf{I}$ neden normal biçimi olmayan bir terimdir?
:::
