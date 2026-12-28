---
title: Dışbükey örtüler ve Carathéodory teoremi
source: content/C4-optimization/01-convex-sets/02-cvxs-hulls.md
source_hash: "7850620c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $S \subseteq \mathbb{R}^n$ kümesi bir dışbükey kümenin içinde yer alır, örneğin $\mathbb{R}^n$ içinde. @prop:cvxs-operations gereğince, $S$'yi içeren bütün dışbükey kümelerin kesişimi yine dışbükeydir ve bunların en küçüğüdür.

::: definition def:cvxs-convex-hull (Dışbükey örtü)
$S \subseteq \mathbb{R}^n$ kümesinin **dışbükey örtü**sü (convex hull) $\operatorname{conv} S$, $S$'yi içeren bütün dışbükey kümelerin kesişimidir.
:::

::: lean def:cvxs-convex-hull
:::

::: proposition prop:cvxs-hull-combinations (Örtü, dışbükey bileşimlerin kümesidir)
Her $S \subseteq \mathbb{R}^n$ için $\operatorname{conv} S$, $S$'nin sonlu sayıda noktasının bütün dışbükey bileşimlerinin kümesidir.
:::

::: proof
$T$, $S$'nin sonlu sayıda noktasının dışbükey bileşimlerinin kümesi olsun. $S$'yi içeren her dışbükey küme, @lem:cvxs-combinations gereğince $T$'yi içerir, yani $T \subseteq \operatorname{conv} S$. Tersine, $T$ kümesi $S$'yi içerir ve $T$ dışbükeydir: $x = \sum_i \lambda_i x_i$ ve $y = \sum_j \mu_j y_j$ noktaları $T$'de olsun ve $0 \le t \le 1$ alalım. O zaman
$$ (1 - t) x + t y = \sum_i (1 - t) \lambda_i x_i + \sum_j t \mu_j y_j , $$
ve $(1 - t) \lambda_i$ ile $t \mu_j$ ağırlıkları negatif değildir, toplamları $(1 - t) + t = 1$'dir. Demek ki $T$, kesişimdeki kümelerden biridir ve $\operatorname{conv} S \subseteq T$ olur.
:::

::: lean prop:cvxs-hull-combinations
:::

Düzlemde, hepsi aynı doğru üzerinde olmayan sonlu sayıda noktanın örtüsü bir dışbükey çokgendir ve her köşesi bu noktalardan biridir. @fig:cvxs-hull-caratheodory içindeki resim, on iki noktayı ve örtülerini gösterir.

::: figure fig:cvxs-hull-caratheodory {fig=c4-cvxs-hull-caratheodory width=0.8}
Düzlemde on iki nokta ve dışbükey örtüleri: köşeleri $(-1, 2)$, $(0, 0)$, $(3, \frac12)$, $(4, 2)$, $(3, 4)$ ve $(1, \frac72)$ olan bir altıgen. Örtünün $p = (2, 2)$ noktası, noktalardan üçünün $\frac14 (0, 0) + \frac{5}{12} (4, 2) + \frac13 (1, \frac72)$ dışbükey bileşimidir; @thm:cvxs-caratheodory düzlemde bunu vaat eder.
:::

A. Andrew'un yöntemi, düzlemdeki $m$ noktanın örtüsünü $O(m \log m)$ işlemde bulur [@andrew1979]. Noktaları koordinatlarına göre sıralar, sonra üzerlerinden iki kez geçer: sınırın alt kısmı için soldan sağa, üst kısmı için geri dönerek. Her geçişte, her adımda sola dönen bir nokta zinciri tutar. `convex` paketinin `Hull2D` fonksiyonu bunu çalıştırır ve `TestHull2D` testi onu yedi nokta üzerinde denetler. Bu noktalardan biri örtünün içinde, biri bir kenar üzerindedir.

## Carathéodory teoremi

On iki noktanın örtüsündeki bir nokta, bu on ikisinin dışbükey bileşimidir. @fig:cvxs-hull-caratheodory içindeki resim ise üçünün yeterli olduğunu düşündürür. $\mathbb{R}^n$ içinde bu sayı $n + 1$'dir.

::: theorem thm:cvxs-caratheodory (Carathéodory teoremi)
$S \subseteq \mathbb{R}^n$ olsun. $\operatorname{conv} S$ kümesinin her noktası, $S$'nin en çok $n + 1$ noktasının dışbükey bileşimidir.
:::

::: proof
$x \in \operatorname{conv} S$ olsun. @prop:cvxs-hull-combinations gereğince $x = \sum_{i=1}^k \lambda_i x_i$ yazılır; burada $x_i \in S$, $\lambda_i \ge 0$ ve $\sum_i \lambda_i = 1$'dir. En küçük $k$ ile böyle bir bileşim seçin. O zaman bütün $\lambda_i > 0$'dır, çünkü ağırlığı 0 olan bir nokta atılabilir. $k \ge n + 2$ olduğunu varsayalım. $\mathbb{R}^n$ içindeki $x_2 - x_1, \dots, x_k - x_1$ vektörleri $k - 1 \ge n + 1$ tanedir, dolayısıyla doğrusal bağımlıdır. Bu yüzden hepsi birden 0 olmayan $\mu_2, \dots, \mu_k$ vardır ve $\sum_{i \ge 2} \mu_i (x_i - x_1) = 0$ olur. $\mu_1 = -\sum_{i \ge 2} \mu_i$ alın. O zaman
$$ \sum_{i=1}^k \mu_i x_i = 0 \qquad \text{ve} \qquad \sum_{i=1}^k \mu_i = 0 , $$
ve $\mu_i$'lerin hepsi birden 0 değildir. $\mu_i$'lerin toplamı 0 olduğundan en az biri pozitiftir. Şunu tanımlayın:
$$ t = \min \Big\{ \frac{\lambda_i}{\mu_i} : \mu_i > 0 \Big\} > 0 , $$
ve minimum $i = j$ için alınsın. O zaman her $i$ için $\lambda_i - t \mu_i \ge 0$'dır: $\mu_i \le 0$ olanlar için $t > 0$ olduğundan, $\mu_i > 0$ olanlar için de $t$'nin seçiminden. Ayrıca $\lambda_j - t \mu_j = 0$, $\sum_i (\lambda_i - t \mu_i) = 1$ ve $\sum_i (\lambda_i - t \mu_i) x_i = x - t \cdot 0 = x$'tir. Demek ki $x$, $i \ne j$ olan $k - 1$ tane $x_i$ noktasının dışbükey bileşimidir. Bu, $k$'nin seçimiyle çelişir. Dolayısıyla $k \le n + 1$'dir.
:::

::: lean thm:cvxs-caratheodory
:::

Bu, **Carathéodory teoremi** (Carathéodory's theorem) olarak bilinir [@caratheodory1907]. $n + 1$ sınırı keskindir: $0, e_1, \dots, e_n$ noktalarının ağırlık merkezi bunların hepsini gerektirir, çünkü bunlardan herhangi $n$ tanesinin örtüsü, ağırlık merkezini içermeyen bir hiperdüzlemde yer alır. İspat aynı zamanda bir algoritmadır. Her adım $\mu$ için bir doğrusal denklem sistemi çözer ve bir noktayı atar.

Teoremin hemen bir ilk kullanımı var. Kapalı bir kümenin örtüsünün kapalı olması gerekmez. $S$, $\mathbb{R}^2$ içinde $(0, 0)$ noktası ile $y = 1$ doğrusunun birleşimi olsun. O zaman $\operatorname{conv} S$, $0 < y \le 1$ şeridine $(0, 0)$ noktasının eklenmesiyle oluşur ve kapalı değildir: $(1, \frac1k)$ noktaları içindedir, limitleri $(1, 0)$ ise içinde değildir. Kompakt bir küme için bu olamaz.

::: proposition prop:cvxs-hull-compact (Kompakt bir kümenin örtüsü kompakttır)
$K \subseteq \mathbb{R}^n$ kompakt ise $\operatorname{conv} K$ kompakttır.
:::

::: proof
@thm:heine-borel gereğince $\operatorname{conv} K$ kümesinin sınırlı ve kapalı olduğunu göstermek yeterlidir. Her $x \in K$ için $\lVert x \rVert \le R$ ise $\lVert \sum_i \lambda_i x_i \rVert \le \sum_i \lambda_i R = R$ olur, yani örtü sınırlıdır. $z_k \in \operatorname{conv} K$ noktaları $z$'ye yakınsasın. @thm:cvxs-caratheodory gereğince $z_k = \sum_{i=1}^{n+1} \lambda_{k,i} x_{k,i}$ yazılır; burada $(\lambda_{k,1}, \dots, \lambda_{k,n+1}) \in \Delta_{n+1}$ ve $x_{k,i} \in K$'dir. $n + 1$'den az nokta gerektiğinde ağırlığı 0 olan noktalar ekleriz. $(\lambda_{k,1}, \dots, \lambda_{k,n+1}, x_{k,1}, \dots, x_{k,n+1})$ noktalarının dizisi sınırlıdır, bu yüzden @thm:bolzano-weierstrass-rn gereğince bir alt dizi yakınsar. Limitin ağırlıkları kapalı $\Delta_{n+1}$ kümesinde, noktaları kapalı $K$ kümesindedir. Alt dizi boyunca $z_k$, limit noktaların limit ağırlıklarla dışbükey bileşimine yakınsar. Dolayısıyla $z$ bu bileşimdir ve $\operatorname{conv} K$ içindedir.
:::

::: lean prop:cvxs-hull-compact
:::

Özel olarak, sonlu sayıda noktanın örtüsü kompakttır, yani kapalı ve sınırlıdır.

## Afin örtü ve bağıl iç

$\mathbb{R}^2$ içindeki bir doğru parçasının iç noktası yoktur: doğru parçasının bir noktası etrafındaki her disk onun dışına taşar. Yine de doğru parçasının içerideki noktaları ve uç noktaları vardır, aynısı $\mathbb{R}^3$ içindeki bir üçgen için de geçerlidir. Bunlardan söz etmek için içi, kümeyi içeren en küçük düzlemin içinde ölçeriz. $\sum_i \lambda_i = 1$ olan ve $\lambda_i$'lerin işaretleri üzerinde koşul bulunmayan bir $\sum_i \lambda_i x_i$ toplamı bir afin bileşimdir.

::: definition def:cvxs-affine-hull (Afin örtü)
$S \subseteq \mathbb{R}^n$ kümesinin **afin örtü**sü (affine hull) $\operatorname{aff} S$, $S$'nin sonlu sayıda noktasının bütün afin bileşimlerinin kümesidir.
:::

::: lean def:cvxs-affine-hull
:::

İki farklı noktanın afin örtüsü bu noktalardan geçen doğrudur, aynı doğru üzerinde olmayan üç noktanın afin örtüsü de bunlardan geçen düzlemdir. $x_0 \in S$ ise $\operatorname{aff} S = x_0 + V$ olur; burada $V$, $x \in S$ için $x - x_0$ vektörlerinin gerdiği alt uzaydır. Gerçekten, $\sum_i \lambda_i = 1$ iken $\sum_i \lambda_i x_i = x_0 + \sum_i \lambda_i (x_i - x_0)$'dır. Demek ki afin örtü bir alt uzayın ötelemesidir ve kapalıdır. Bir $C$ dışbükey kümesinin boyutu, bu $V$ alt uzayının boyutudur.

::: definition def:cvxs-relative-interior (Bağıl iç)
Bir $C \subseteq \mathbb{R}^n$ dışbükey kümesinin **bağıl iç**i (relative interior) şu kümedir:
$$ \operatorname{ri} C = \{ x \in C : B(x, r) \cap \operatorname{aff} C \subseteq C \text{, şu sayılardan biri için: } r > 0 \} . $$
:::

::: lean def:cvxs-relative-interior
:::

$\mathbb{R}^2$ içinde $(0, 0)$ noktasından $(1, 0)$ noktasına giden doğru parçası için iç boştur, afin örtü $x$ eksenidir ve bağıl iç, iki uç noktası çıkarılmış doğru parçasıdır. $\operatorname{aff} C = \mathbb{R}^n$ ise bağıl iç, iç ile aynıdır.

Boş olmayan her $C$ dışbükey kümesinin bağıl içinde bir nokta vardır. $d$ onun boyutu olsun ve $C$'den $x_i - x_0$ vektörleri $V$'yi gerecek biçimde $d + 1$ tane $x_0, \dots, x_d$ noktası seçin. $\lambda_i > 0$ ve $\sum_{i \ge 1} \lambda_i < 1$ olmak üzere $x_0 + \sum_{i \ge 1} \lambda_i (x_i - x_0)$ noktaları, $\operatorname{aff} C$ içinde $C$'de yer alan açık bir alt küme oluşturur. Bütün $\lambda_i = 1/(d + 1)$ olan ağırlık merkezi $(x_0 + \dots + x_d)/(d + 1)$ bu alt kümededir, yani $\operatorname{ri} C$ içinde bir noktadır. Doğru parçası ilkesi (@lem:cvxs-segment), iç yerine bağıl iç ile de geçerlidir; ispatı $\operatorname{aff} C$ içinde aynıdır.

::: check chk:cvxs-hulls
1. $(0, 0)$, $(2, 0)$, $(0, 2)$ ve $(1, 1)$ noktalarının dışbükey örtüsünü bulun ve $(\frac12, \frac12)$ noktasını bunlardan üçünün dışbükey bileşimi olarak yazın.
2. $\mathbb{R}^3$ içinde köşeleri $e_1$, $e_2$ ve $e_3$ olan üçgenin afin örtüsü ve bağıl içi nedir?
:::
