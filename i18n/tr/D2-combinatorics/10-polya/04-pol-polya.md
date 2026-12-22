---
title: Pólya teoremi
source: content/D2-combinatorics/10-polya/04-pol-polya.md
source_hash: "4ca95ebf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p_j = k$ yazılan devir indeksi, bütün boyamaları $G$ farkıyla sayar. @fig:pol-opening içindeki sıra daha fazlasını sorar: her renkten belirli sayıda yüzü olan sınıfların sayısı. Pólya teoremi bütün bu sayıları aynı anda, tek bir polinomun katsayıları olarak bulur. Fikir, her renge bir değişken vermek ve $p_j$ yerine değişkenlerin kuvvet toplamlarını koymaktır.

## Ağırlıklar ve envanter

$G$, $X$ üzerinde bir permütasyon grubu olsun ve renkler $1, \dots, k$ olsun. $i$ rengine $y_i$ değişkenini verin ve $f : X \to [k]$ boyamasına şu ağırlığı verin:
$$ w(f) = \prod_{x \in X} y_{f(x)} = y_1^{a_1} y_2^{a_2} \cdots y_k^{a_k} , $$
burada $a_i$, $i$ renginde olan noktaların sayısıdır. $g \cdot f = f \circ g^{-1}$ boyaması aynı renkleri başka noktalarda taşır, bu yüzden ağırlığı aynıdır. Bir $O$ yörüngesindeki bütün boyamaların ağırlığı aynıdır ve bu ağırlık $w(O)$ ile gösterilir.

::: definition def:pol-pattern-inventory (Örüntü envanteri)
$G$'nin $k$ renkle **örüntü envanteri** (pattern inventory), $X \to [k]$ boyamalarının $G$ altındaki $O$ yörüngeleri üzerinden alınan $\sum_O w(O)$ polinomudur.
:::

::: lean def:pol-pattern-inventory
:::

Örüntü envanterinde $y_1^{a_1} \cdots y_k^{a_k}$ teriminin katsayısı, boyamalarında her $i$ için $i$ renginde $a_i$ nokta bulunan yörüngelerin sayısıdır. $y_1 = \dots = y_k = 1$ için envanter, bütün yörüngelerin sayısıdır. Siyah ve beyaz renkleri $b$ ve $w$ değişkenleriyle gösterirsek, küpün yüzlerinin envanteri şudur:
$$ b^6 + b^5 w + 2 b^4 w^2 + 2 b^3 w^3 + 2 b^2 w^4 + b w^5 + w^6 , $$
bu, @fig:pol-opening içindeki resimden okunur.

## Teorem

Burnside lemmasının ispatı ağırlıklarla da işler.

::: lemma lem:pol-weighted-burnside (Ağırlıklı Burnside lemması)
$G$ sonlu bir $Y$ kümesi üzerinde etki etsin ve $w$, $Y$ üzerinde, rasyonel sayıları içeren bir halkada değer alan ve her $g$ ile $y$ için $w(g \cdot y) = w(y)$ koşulunu sağlayan bir fonksiyon olsun. $w$'nin bir $O$ yörüngesindeki değerini $w(O)$ ile gösterin. O zaman
$$ \sum_{O} w(O) = \frac{1}{\lvert G \rvert} \sum_{g \in G} \; \sum_{y \,:\, g \cdot y = y} w(y) . $$
:::

::: proof
$g \cdot y = y$ olan $(g, y)$ ikilileri üzerinden $w(y)$'leri toplayın. $g$'ye göre toplanırsa bu, $\sum_g \sum_{g \cdot y = y} w(y)$ olur. $y$'ye göre toplanırsa $\sum_y \lvert G_y \rvert \, w(y)$ olur. @thm:pol-burnside ispatındaki gibi, bir $O$ yörüngesinin noktaları $(\lvert G \rvert / \lvert O \rvert) \, w(O)$'ye eşit $\lvert O \rvert$ terim verir ve bunların toplamı $\lvert G \rvert \, w(O)$ eder.
:::

::: lean lem:pol-weighted-burnside
:::

$w \equiv 1$ için lemma @thm:pol-burnside ile aynıdır.

::: theorem thm:pol-polya (Pólya teoremi) {lean="none: rests on the weighted Burnside lemma and the count of fixed colourings by cycles"}
$G$, $X$ üzerinde bir permütasyon grubu olsun. $G$'nin $k$ renkle örüntü envanteri, $Z(G)$ devir indeksinde her $p_j$ yerine şu kuvvet toplamının konmasıyla elde edilir:
$$ p_j = y_1^j + y_2^j + \dots + y_k^j . $$ {#eq:pol-power-sum}
:::

::: proof
@lem:pol-weighted-burnside lemmasını $w(f)$ ağırlığıyla boyamalara uygulayın. Devirleri $C_1, \dots, C_c$ olan bir $g \in G$ alın. @lem:pol-fixed-colourings gereğince $g$'nin sabit bıraktığı boyamalar her $C_t$ devrine tek bir $i_t$ rengi verenlerdir. Böyle bir boyamanın ağırlığı $y_{i_1}^{\lvert C_1 \rvert} \cdots y_{i_c}^{\lvert C_c \rvert}$ olur. $i_1, \dots, i_c$ renkleri serbest olduğu için bu ağırlıkların toplamı çarpanlarına ayrılır:
$$ \sum_{g \cdot f = f} w(f) = \prod_{t=1}^{c} \bigl( y_1^{\lvert C_t \rvert} + \dots + y_k^{\lvert C_t \rvert} \bigr) = p_1^{m_1(g)} p_2^{m_2(g)} \cdots p_n^{m_n(g)} . $$
$g$ üzerinden alınan toplamı $\lvert G \rvert$'ye bölün.
:::

Teorem **Pólya sayma teoremi** (Pólya enumeration theorem) olarak da bilinir. Grubu gerektiren bir yörünge sayımını, tek bir polinomda yapılan bir yerine koymayla değiştirir. Grup yalnızca devir indeksi aracılığıyla işe girer, bu yüzden devir indeksleri aynı olan iki grubun envanterleri de aynıdır. `examples/D2/polya` içindeki `Inventory`, iki renk için $p_j = 1 + y^j$ yerine koymasını yapar ve $y^j$'nin katsayısı, ikinci renkten $j$ noktası olan sınıfları sayar.

## İki örnek

Bir karenin köşeleri için @eq:pol-square içinde $p_j = b^j + w^j$ yazın. Birim permütasyonun terimi $(b + w)^4$'tür ve içindeki $b^2 w^2$'nin katsayısı 6'dır. $2 p_4$ teriminde böyle bir tek terimli yoktur. $3 p_2^2 = 3 (b^2 + w^2)^2$ terimi $3 \cdot 2$ verir, $2 p_1^2 p_2$ terimi de $2 \cdot 2$ verir. Böylece envanterdeki katsayı $(6 + 6 + 4)/8 = 2$ olur. Aynı yolla bütün envanter şudur:
$$ b^4 + b^3 w + 2 b^2 w^2 + b w^3 + w^4 , $$
ve @fig:pol-inventory içindeki resim 6 sınıfı terimleriyle birlikte gösterir.

::: figure fig:pol-inventory {fig=d2-pol-inventory width=0.95}
Bir karenin köşelerinin iki renkle, dönme ve yansıma farkıyla 6 boyaması, örüntü envanterinin terimlerinin altında. İki siyah köşeli iki boyama renklidir: birinde siyah köşeler komşu, ötekinde karşılıklıdır, bu yüzden $b^2 w^2$'nin katsayısı 2'dir.
:::

$r$, $s$ ve $t$ olmak üzere üç renkle boyanmış bir küpün yüzlerinde, her renkten iki yüzü olan kaç sınıf vardır? @eq:pol-cube içinde $p_j = r^j + s^j + t^j$ yazın ve $r^2 s^2 t^2$'nin katsayısını terim terim bulun.

1. $p_1^6$ içinde bu katsayı $6!/(2! \, 2! \, 2!) = 90$ multinom katsayısıdır.
2. $p_1^2 p_4$ içinde 0'dır, çünkü $p_4$ 4 yüzü tek renge boyar.
3. $p_1^2 p_2^2$ içinde iki 2-devir farklı renkler almalı, iki sabit yüz de üçüncü rengi almalıdır. $3 \cdot 2 = 6$ yol vardır.
4. $p_3^2$ içinde 0'dır.
5. $p_2^3$ içinde üç 2-devir üç rengi $3! = 6$ yolla alır.

Böylece sayı $(90 + 3 \cdot 6 + 6 \cdot 6)/24 = 144/24 = 6$ olur. Bütün katsayıların toplamı, @sec:pol-cycle-index kısmında bulunan 57 sayısıdır.

::: check chk:pol-polya
1. $C_3$'ün 3 yer üzerindeki, $b$ ve $w$ olmak üzere iki renkli örüntü envanterini bulun ve her terim için bir kolye yazın.
2. Küpün yüzlerinin envanterine göre, 3 siyah yüzü olan kaç sınıf vardır? Bunları anlatın.
3. İki renkle boyanmış bir küpün köşelerinin envanterinde $b^4 w^4$'ün katsayısını bulun.
:::
