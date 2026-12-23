---
title: Dışbükey kümeler
source: content/G2-classical-geometry/05-affine-geometry/06-afg-convexity.md
source_hash: "532990d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $\mathcal{A}$, $\mathbb{R}^n$ gibi, $\mathbb{R}$ üzerinde $n$ boyutlu bir afin uzaydır. $P$ ile $Q$ arasındaki doğru parçası, $0 \le t \le 1$ için $(1 - t) P + t Q$ noktalarının kümesidir.

Bir $C$ nokta kümesi, herhangi iki noktası arasındaki doğru parçasını içeriyorsa [dışbükey]{.idx sub="küme"} bir kümedir. Bütün $\lambda_i \ge 0$ olan bir $\sum_i \lambda_i P_i$ afin bileşimine [dışbükey bileşim]{.idx} denir. Diskler, yarı düzlemler ve afin alt uzaylar dışbükeydir ve dışbükey kümelerin kesişimi dışbükeydir.

::: proposition prop:afg-convex-combinations (Dışbükey kümeler ve bileşimler)
Dışbükey bir küme, noktalarının her dışbükey bileşimini içerir.
:::

::: proof
Nokta sayısı $k$ üzerinden tümevarım yapalım. $X = \sum_{i=1}^{k} \lambda_i P_i$ olsun; $\lambda_i \ge 0$ ve $\lambda_k < 1$ olsun, $s = 1 - \lambda_k$ diyelim. O zaman $Y = \sum_{i < k} (\lambda_i / s) P_i$, $k - 1$ noktanın bir dışbükey bileşimidir, bu yüzden $Y \in C$ olur ve $X = sY + (1 - s) P_k$ noktası $Y$ ile $P_k$ arasındaki doğru parçası üzerindedir. $\lambda_k = 1$ ise $X = P_k$ olur.
:::

::: lean prop:afg-convex-combinations
:::

::: definition def:afg-convex-hull (Dışbükey örtü)
Bir $X$ nokta kümesinin **dışbükey örtü**sü (convex hull) $\operatorname{conv} X$, $X$'i içeren bütün dışbükey kümelerin kesişimidir.
:::

::: lean def:afg-convex-hull
:::

@prop:afg-convex-combinations gereğince $\operatorname{conv} X$, $X$'in noktalarının dışbükey bileşimlerinin kümesidir. Bir $f$ afin dönüşümü dışbükey bileşimleri korur, bu yüzden $f(\operatorname{conv} X) = \operatorname{conv} f(X)$ olur.

::: theorem thm:afg-caratheodory (Carathéodory teoremi)
$\operatorname{conv} X$ kümesinin her noktası, $X$'in en çok $n + 1$ noktasının bir dışbükey bileşimidir.
:::

::: lean thm:afg-caratheodory
:::

İspat @exr:afg-caratheodory alıştırmasındadır. Constantin Carathéodory teoremi 1907'de ispatladı [@caratheodory1907].

## Radon teoremi

::: theorem thm:afg-radon (Radon teoremi)
$\mathcal{A}$ içindeki $n + 2$ noktalık her liste, dışbükey örtüleri kesişen iki parçaya ayrılabilir.
:::

::: proof
$n$ boyutlu bir uzayda $n + 1$ tane $X_i - X_1$, $i \ge 2$, vektörü bağımlıdır. Bu yüzden toplamı $0$ olan ve hepsi birden sıfır olmayan $c_i$ ağırlıkları için $\sum_i c_i X_i = 0$ olur. $I$, $c_i > 0$ olan $i$'lerin kümesi, $J$ ise geri kalan indislerin kümesi olsun. İkisi de boş değildir ve
$$ s = \sum_{i \in I} c_i = - \sum_{j \in J} c_j > 0 . $$
$J$'nin terimlerini öbür yana geçirin ve $s$'ye bölün:
$$ \sum_{i \in I} \frac{c_i}{s} X_i = \sum_{j \in J} \frac{-c_j}{s} X_j . $$
İki taraf da dışbükey bileşimdir, bu yüzden adlandırdıkları nokta iki dışbükey örtüde de bulunur.
:::

::: lean thm:afg-radon
:::

Teoremdeki ayrıma [Radon ayrımı]{.idx} denir. @fig:afg-radon içindeki resim, düzlemdeki noktaların üç tür ayrımını gösterir.

::: figure fig:afg-radon {fig=g2-afg-radon}
Düzlemde Radon ayrımları. (a) Bir nokta, öbür üç noktanın üçgeninin içindedir. (b) Dışbükey bir dörtgenin iki köşegeni birbirini keser. (c) Dışbükey bir beşgende beş noktanın hepsini içeren bir bağımlılık, bir üçgeni kesen bir doğru parçası verir.
:::

## Helly teoremi

Düzlemde üç dışbükey küme ikişer ikişer kesişebilir ve ortak noktaları olmayabilir; @fig:afg-helly içindeki (a) resminde şeritler bunu gösterir.

::: theorem thm:afg-helly (Helly teoremi)
$m \ge n + 1$ olmak üzere $C_1, \dots, C_m$, $\mathcal{A}$ içinde dışbükey kümeler olsun. Bunlardan her $n + 1$ tanesinin ortak bir noktası varsa, $m$ kümenin hepsinin ortak bir noktası vardır.
:::

::: proof
$m$ üzerinden tümevarım yapalım. $m = n + 1$ için iddia, varsayımın kendisidir. $m \ge n + 2$ olsun ve iddianın $m - 1$ küme için doğru olduğunu varsayalım. Her $k$ için, $C_k$ dışındaki $m - 1$ kümenin ortak bir $X_k$ noktası vardır. $m \ge n + 2$ tane $X_1, \dots, X_m$ noktası olduğundan bunlar afin bağımlıdır. @thm:afg-radon ispatındaki yöntem, indisleri $I$ ve $J$ diye iki parçaya ayırır ve hem $\operatorname{conv} \{ X_i : i \in I \}$ hem de $\operatorname{conv} \{ X_j : j \in J \}$ içinde olan bir $X$ noktası verir.

$X$'in her $C_k$ içinde olduğunu gösterelim. $k \notin I$ ise $I$ içindeki her $X_i$, $C_k$ içindedir, çünkü $X_i$, belki $C_i$ hariç, bütün kümelerin içindedir. $C_k$ dışbükey olduğu için $\operatorname{conv} \{ X_i : i \in I \}$ kümesini ve dolayısıyla $X$'i içerir. $k \in I$ ise $k \notin J$ olur ve aynı argüman $J$ ile $X \in C_k$ olduğunu gösterir.
:::

::: lean thm:afg-helly
:::

::: figure fig:afg-helly {fig=g2-afg-helly}
Düzlemde Helly teoremi. (a) Üç şerit ikişer ikişer kesişir ama üçünün de içinde olan bir nokta yoktur. (b) Herhangi üçü kesişen dört disk; dolayısıyla dördü de kesişir.
:::

Eduard Helly teoremi 1923'te yayımladı [@helly1923]; Johann Radon onu 1921'de yukarıdaki argümanla ispatlamıştı [@radon1921].

::: check chk:afg-convexity
1. $\{ (x, y) : xy \ge 1, \ x > 0 \}$ kümesi dışbükey midir? $\{ (x, y) : xy \ge 1 \}$ kümesi dışbükey midir?
2. $(0, 0)$, $(2, 0)$, $(0, 2)$, $(2, 2)$ noktalarının bir Radon ayrımını bulun.
3. Düzlemde dört dışbükey küme veriliyor ve her üçünün ortak bir noktası var. Dördünün de ortak bir noktası olmak zorunda mı? Aynısı uzaydaki dört dışbükey küme için doğru mu?
:::
