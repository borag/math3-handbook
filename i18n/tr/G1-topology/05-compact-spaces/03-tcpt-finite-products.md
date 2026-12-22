---
title: Sonlu çarpımlar
source: content/G1-topology/05-compact-spaces/03-tcpt-finite-products.md
source_hash: "4d9b0889"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3, iki kompakt metrik uzayın çarpımının kompakt olduğunu dizilerle ispatlamıştı (@prop:cpt-product-two). Topolojik bir uzayda örtüleri kullanırız ve araç tüp lemmasıdır. $X \times Y$ çarpımında, $\{ x \} \times Y$ dilimi etrafındaki bir tüp, $W$ kümesi $X$'te açık ve $x \in W$ olmak üzere $W \times Y$ biçiminde bir kümedir.

::: theorem thm:tcpt-tube (Tüp lemması)
$X$ bir topolojik uzay, $Y$ kompakt ve $x \in X$ olsun. O zaman $X \times Y$ uzayında $\{ x \} \times Y$ dilimini içeren her açık $N$ kümesi, bu dilim etrafında bir $W \times Y$ tüpü içerir.
:::

::: lean thm:tcpt-tube
:::

İspatın fikri @fig:tcpt-tube içindeki resimde görülüyor: dilimi $N$ içinde kalan sonlu sayıda temel açık kümeyle örtün ve $W$ kümesini bunların birinci çarpanlarının kesişimi olarak alın. Ayrıntıları @exr:tcpt-tube-proof alıştırması istiyor.

::: figure fig:tcpt-tube {fig=g1-tcpt-tube width=0.85}
Solda: $X \times Y$ uzayında $\{ x \} \times Y$ dilimi etrafında açık bir $N$ kümesi ve $N$ içinde kalıp dilimi örten, sonlu sayıda $U_i \times V_i$ kutusu. $U_i$ kümelerinin kesişimi olan $W$, $W \times Y$ tüpünü verir. Sağda: $\mathbb{R} \times \mathbb{R}$ uzayındaki $\{ (x, y) : |x y| < 1 \}$ açık kümesi $\{ 0 \} \times \mathbb{R}$ dilimini içerir ama bu dilim etrafında hiçbir tüp içermez.
:::

Resmin sağ kısmı, lemmanın $Y$'nin kompakt olmasını gerektirdiğini gösterir. Her $(-\varepsilon, \varepsilon) \times \mathbb{R}$ tüpü, $|x y| = 1$ olan $(\varepsilon/2, 2/\varepsilon)$ noktasını içerir.

::: theorem thm:tcpt-finite-product (Sonlu çarpımlar)
Sonlu sayıda kompakt uzayın çarpımı kompakttır.
:::

::: proof
Tümevarımla, iki uzay $X$ ve $Y$ için göstermek yeterlidir. $\mathcal{U}$, $X \times Y$ uzayının bir açık örtüsü olsun. Her $x \in X$ için $\{ x \} \times Y$ dilimi $Y$'ye homeomorftur, bu yüzden kompakttır ve $\mathcal{U}$'nun sonlu sayıda kümesi onu örter. $N_x$ bunların birleşimi olsun. @thm:tcpt-tube gereğince $N_x$, bir $W_x \times Y$ tüpü içerir. $W_x$ açık kümeleri $X$'i örter, bu yüzden bunların sonlu tanesi, $W_{x_1}, \dots, W_{x_m}$, $X$'i örter. O zaman $W_{x_j} \times Y$ tüpleri $X \times Y$ uzayını örter. Her tüpü $\mathcal{U}$'nun sonlu sayıda kümesi örter, bu yüzden $\mathcal{U}$'nun sonlu sayıda kümesi $X \times Y$ uzayını örter.
:::

::: lean thm:tcpt-finite-product
:::

Bu teoremle Heine-Borel teoremini yeniden elde ederiz. $[a_1, b_1] \times \dots \times [a_n, b_n]$ kutusu, kompakt aralıkların çarpımı olarak kompakttır. $\mathbb{R}^n$ uzayının kapalı ve sınırlı bir alt kümesi böyle bir kutunun içinde yer alır, bu yüzden @thm:tcpt-closed-subset gereğince kompakttır. Tersine, $\mathbb{R}^n$ uzayının kompakt bir alt kümesi @thm:tcpt-compact-closed gereğince kapalıdır ve sınırlıdır, çünkü $0$ merkezli $k$ yarıçaplı açık yuvarlar onu örter.

Teoremin bir karşıtı da vardır. $X \times Y$ kompaktsa ve boş değilse, $X$ ve $Y$ izdüşümlerin görüntüleri olarak kompakttır (@thm:tcpt-image). Bölüm 9, kompakt uzayların her çarpımının, kaç çarpan olursa olsun, kompakt olduğunu ispatlar. Tüp lemması bunu vermez, çünkü her seferinde bir çarpan ekler.

::: check chk:tcpt-products
1. $S^1 \times S^1$ simidinin ve $S^1 \times [0, 1]$ silindirinin kompakt olduğunu gösterin.
2. $[0, 1] \times \mathbb{R}$ kompakt mıdır? Düzlemin $\{ (x, y) : x^2 + y^4 \le 1 \}$ kümesi kompakt mıdır?
3. $X$ kompakt olsun. $X \times Y \to Y$ izdüşümünün kapalı bir dönüşüm olduğunu gösterin. (Kapalı bir kümenin tümleyeninde tüp lemmasını kullanın.)
:::
