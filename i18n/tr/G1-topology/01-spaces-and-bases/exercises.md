---
title: Alıştırmalar
source: content/G1-topology/01-spaces-and-bases/exercises.md
source_hash: "65da3043"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tsp-five-families {level=1}
Bu ailelerden hangileri topolojidir?

1. $\mathbb{R}$ üzerinde: $\varnothing$, $\mathbb{R}$ ve $(a, \infty)$ ışınları.
2. $\mathbb{R}$ üzerinde: $\varnothing$, $\mathbb{R}$ ve $[a, \infty)$ ışınları.
3. $\mathbb{N}$ üzerinde: $\varnothing$ ve $0$'ı içeren kümeler.
4. $\mathbb{N}$ üzerinde: $\mathbb{N}$ ve sonlu kümeler.
5. $\mathbb{Z}$ üzerinde: her $n \in U$ için $-n \in U$ olan $U$ kümeleri.
:::

::: exercise exr:tsp-two-points {level=1}
$\{a, b\}$ kümesi üzerindeki topolojileri listeleyin. Bunlardan hangileri metriklenebilirdir?
:::

::: exercise exr:tsp-cofinite-closure {level=1}
$\mathbb{Z}$'ye sonlu tümleyenler topolojisini verin. Çift sayılar kümesinin, $\{0, 1, 2\}$ kümesinin ve $\mathbb{Z} \setminus \{0\}$ kümesinin kapanışını, içini ve sınırını bulun.
:::

::: exercise exr:tsp-order-nat {level=1}
1. $\mathbb{N}$ üzerindeki sıralama topolojisinin ayrık olduğunu gösterin.
2. Her $n \in \mathbb{N}$ için $n < \omega$ olmak üzere $[0, \omega] = \mathbb{N} \cup \{\omega\}$ kümesine sıralama topolojisini verin. Her $\{n\}$ kümesinin açık olduğunu, $\{\omega\}$ kümesinin açık olmadığını ve $n \to \omega$ olduğunu gösterin.
:::

::: exercise exr:tsp-closure-union {level=2}
$X$ bir topolojik uzay olsun.

1. @prop:tsp-closure-limit-points ile $\overline{A \cup B} = \overline{A} \cup \overline{B}$ olduğunu ispatlayın.
2. Sonsuz bir aile için birleşimin kapanışının, kapanışların birleşimini içerdiğini gösterin ve $\mathbb{R}$ içinde bu ikisinin farklı olduğu bir örnek bulun.
3. $\overline{A \cap B} \subseteq \overline{A} \cap \overline{B}$ olduğunu gösterin ve iki kümenin farklı olduğu bir örnek bulun.
:::

::: exercise exr:tsp-cofinite-sequences {level=2}
$\mathbb{N}$'ye sonlu tümleyenler topolojisini verin.

1. Hiçbir değerin sonsuz kez yer almadığı bir dizinin her noktaya yakınsadığını gösterin.
2. $0, 1, 0, 2, 0, 3, \dots$ dizisinin limitlerini bulun.
:::

::: exercise exr:tsp-product-order {level=2}
$\mathcal{B}$, $X$ üzerinde bir taban ve $\mathcal{C}$, $Y$ üzerinde bir taban olsun.

1. $B \in \mathcal{B}$ ve $C \in \mathcal{C}$ olmak üzere $B \times C$ kümelerinin $X \times Y$ üzerinde bir taban oluşturduğunu gösterin.
2. $\mathcal{B}$ ve $\mathcal{C}$ olarak açık aralıkları alın ve bu tabanın $\mathbb{R}^2$'nin standart topolojisini ürettiğini gösterin.
:::

::: exercise exr:tsp-sorgenfrey {level=2}
1. $[a, b)$'nin $\mathbb{R}_{\ell}$ içinde kapalı olduğunu, dolayısıyla $\mathbb{R}_{\ell}$'nin ayrık ve boş olmayan iki açık kümenin, $(-\infty, 0)$ ile $[0, \infty)$'un birleşimi olduğunu gösterin.
2. $\mathbb{R}_{\ell}$ içinde $1/n \to 0$ olduğunu ve $-1/n$ dizisinin $\mathbb{R}_{\ell}$ içinde yakınsamadığını gösterin.
:::

::: exercise exr:tsp-minimal-basis {level=2}
$X$, en küçük açık kümeleri $U_x$ olan sonlu bir uzay olsun. $X$'in her tabanının her $U_x$ kümesini içerdiğini, dolayısıyla $U_x$ kümelerinin en küçük tabanı oluşturduğunu gösterin.
:::

::: exercise exr:tsp-interior-axioms {level=3}
$i$, $X$'in alt kümeleri üzerinde $i(X) = X$, $i(A) \subseteq A$, $i(i(A)) = i(A)$ ve $i(A \cap B) = i(A) \cap i(B)$ özelliklerini sağlayan bir dönüşüm olsun. $X$ üzerinde iç dönüşümü $i$ olan tek bir topoloji bulunduğunu gösterin.
:::

::: exercise exr:tsp-seven {level=3}
Bir topolojik uzayda $i$ iç, $c$ kapanış olsun.

1. $icic = ic$ ve $cici = ci$ olduğunu gösterin.
2. $i$ ve $c$ ile bir $A$ kümesinden en çok yedi küme elde edildiğini gösterin: $A$, $iA$, $cA$, $icA$, $ciA$, $iciA$ ve $cicA$.
3. @thm:tsp-fourteen içindeki $A$ kümesi için bu yedi kümeyi bulun ve farklı olduklarını gösterin.
:::

::: exercise exr:tsp-fourteen-distinct {level=3}
@thm:tsp-fourteen içindeki $A$ kümesinin kapanış ve tümleyen işlemleriyle tam 14 küme verdiğini gösterin.
:::

::: exercise exr:tsp-kuratowski-paper {level=4 source=kuratowski1922a}
Kuratowski'nin 1922 tarihli makalesi, Öklid uzayının nokta kümeleri için @def:tsp-kuratowski içindeki dört özelliği aksiyom olarak alır.

1. Bu dört özellikten $c$'nin içermeleri koruduğunu ve $c(A) \setminus c(B) \subseteq c(A \setminus B)$ olduğunu gösterin.
2. Makalenin on dört küme hakkındaki kısmını okuyun ve oradaki ispatı @thm:tsp-fourteen ispatıyla karşılaştırın.
:::

::: exercise exr:tsp-hausdorff-axioms {level=4 source=hausdorff1914}
Hausdorff, bir $X$ kümesinin her $x$ noktasına, komşuluklar adını verdiği bir $U_x$ kümeler ailesi atadı ve üç aksiyom koydu. (A) Her $U_x$, $x$'i içerir ve $x$'in en az bir $U_x$'i vardır. (B) $x$'in iki komşuluğu, $x$'in bir üçüncü komşuluğunu içerir. (C) $y \in U_x$ ise $U_y \subseteq U_x$ olan bir $U_y$ vardır.

1. Bütün noktaların komşuluklarının $X$ üzerinde bir taban oluşturduğunu gösterin.
2. Bunların ürettiği topolojide bir $N$ kümesinin, ancak ve ancak bir $U_x$ içeriyorsa @def:tsp-neighbourhood anlamında $x$'in bir komşuluğu olduğunu gösterin.
3. Hausdorff'un dördüncü aksiyomu (D), iki noktanın ayrık komşuluklara sahip olmasını ister. Bu bölümden, bu aksiyomu sağlamayan bir uzay bulun.
:::

::: exercise exr:tsp-count-compute {level=2 compute=true}
@alg:tsp-count ve @alg:tsp-orbit algoritmalarının programını kullanın.

1. $n \le 6$ nokta üzerindeki topolojileri sayın ve @fig:tsp-count ile karşılaştırın.
2. $U_x$ kümelerinin hepsinin farklı olduğu topolojileri sayın. Bunların $n$ nokta üzerindeki kısmi sıralamalara karşılık geldiğini gösterin.
3. Her $n \le 6$ için bir kümenin kapanış ve tümleyen altındaki en büyük yörüngesini bulun.
4. Yedi nokta üzerinde, 14 kümelik bir yörüngeye sahip bir küme içeren bir uzay bulun.
:::

::: exercise exr:tsp-lean {level=2 lean=true}
Mathlib'de `IsOpen s`, `s` kümesinin açık olduğunu söyler, `nhds x`, `x` noktasının komşuluklarının ailesidir ve `closure s` kapanıştır. Bir kümenin, ancak ve ancak her noktasının bir komşuluğu ise açık olduğunu ve $\overline{A \cup B} = \overline{A} \cup \overline{B}$ olduğunu Lean'de ispatlayın.
:::

::: lean exr:tsp-lean
:::
