---
title: Alıştırmalar
source: content/G17-geometric-group-theory/07-amenability/exercises.md
source_hash: "95cc6958"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:amen-cube {level=1}
$F$, $0 \leq p, q, r < n$ koşulunu sağlayan $(p, q, r) \in \mathbb{Z}^3$ noktalarının küpü olsun. Alışılmış altı üreteç için $|\partial F| / |F|$ oranını hesaplayın.
:::

::: exercise exr:amen-product {level=1}
$F_2 \times \mathbb{Z}$ grubunun, amenabl olan bir $\mathbb{Z}$ normal alt grubu bulunmasına rağmen, amenabl olmadığını gösterin.
:::

::: exercise exr:amen-tree-balls {level=1}
$F_2$ içindeki $F = B(r)$ yuvarı için $|\partial F| / |F|$ oranını hesaplayın ve $r \to \infty$ için limiti bulun.
:::

::: exercise exr:amen-squares {level=1}
$\mathbb{Z}$ üzerindeki her değişmez sonlu toplamsal ölçünün, karelerin $Q = \{ 0, 1, 4, 9, \dots \}$ kümesine $0$ ölçüsünü verdiğini gösterin.
:::

::: exercise exr:amen-two-normal {level=2}
$M$ ve $N$, $G$'nin amenabl normal alt grupları olsun. $MN$'nin amenabl olduğunu gösterin.
:::

::: exercise exr:amen-return-integers {level=2}
$\mathbb{Z}$ içinde $S = \{ 1, -1 \}$ olsun. $2n$ adımdan sonra yeniden $0$'da olma olasılığı olan $p_{2n}(1)$ için $\sqrt{\pi n} \, p_{2n}(1) \to 1$ olduğunu gösterin. $\|A\|$ nedir?
:::

::: exercise exr:amen-sl2 {level=2}
$SL(2, \mathbb{Z})$ grubunun amenabl olmadığını önce @ex:hypg-sanov yardımıyla gösterin. Sonra serbest grup kullanmayan bir ispat verin. Değişmez bir ölçüyü $(1, 0)$ vektörünün yörüngesine taşıyın ve düzlemin $|x| > |y|$ ve $|x| < |y|$ ile verilen iki kümesini kullanın.
:::

::: exercise exr:amen-finite-normal {level=2}
$N$, $G$'nin sonlu bir normal alt grubu olsun. $G$'nin ancak ve ancak $G/N$ amenabl ise amenabl olduğunu gösterin. $G$'nin sonlu üreteçli olduğunu varsaymayın.
:::

::: exercise exr:amen-solvable-sets {level=3}
$BS(1, 2)$'nin elemanlarını, $k \in \mathbb{Z}$ ve $d \in \mathbb{Z}[\frac12]$ olmak üzere, $u \mapsto 2^ku + d$ dönüşümleri olarak yazın. Üreteçler $a \colon u \mapsto u + 1$ ve $t \colon u \mapsto 2u$ ile bunların tersleridir. $|\partial F_n| / |F_n| \leq \frac4n$ koşulunu sağlayan sonlu $F_n$ kümeleri bulun ve oranı kesin olarak hesaplayın.
:::

::: exercise exr:amen-compact {level=3}
Amenabl bir $G$ grubu, boş olmayan kompakt bir $X$ metrik uzayı üzerinde homeomorfizmalarla etki ediyor. $X$ üzerinde öyle bir $\nu$ Borel olasılık ölçüsü bulunduğunu gösterin ki bütün $g \in G$ ve bütün $E$ Borel kümeleri için $\nu(gE) = \nu(E)$ olsun. $F_2$'nin kendi sonsuz indirgenmiş kelimelerinin uzayı üzerindeki etkisinin (soldan çarpın ve indirgeyin) hiçbir olasılık ölçüsünü korumadığını gösterin.
:::

::: exercise exr:amen-four-pieces {level=3}
Bir paradoksal ayrışımın en az dört parçası olduğunu gösterin. Tam olarak dört parçalı bir paradoksal ayrışımı olan bir grubun, rankı $2$ olan bir serbest grup içerdiğini gösterin.
:::

::: exercise exr:amen-chou {level=4 source=chou1980}
$G$, her elemanının mertebesi sonlu olan, sonlu üreteçli bir elemanter amenabl grup olsun. $G$'nin sonlu olduğunu gösterin. Buradan, Grigorchuk grubu $\mathfrak{G}$'nin amenabl olduğu ama elemanter amenabl olmadığı sonucunu çıkarın.
:::

::: exercise exr:amen-ball-norms {level=2 compute=true}
@prop:amen-finite-bounds içindeki $\lambda_R$ sayılarını $R \leq 10$ için, $x^{\pm 1}, y^{\pm 1}$ üreteçleriyle Heisenberg grubu için ve $F_2$ için hesaplayın. $F_2$ için $|x|$'in fonksiyonlarının yeterli olduğunu, dolayısıyla $R + 1$ satırlı bir matrisin $\lambda_R$'yi verdiğini gösterin. Sayılar $\|A\|$'ya ne kadar hızlı yaklaşır?
:::

::: exercise exr:amen-lean-gap {level=2 lean=true}
$F_2$ için @eq:amen-cheeger içindeki ilk eşitsizlik $\frac18 \leq 1 - \frac{\sqrt3}{2}$ olduğunu söyler. Bunu Lean'de ispatlayın.
:::

## Konuşalım

1. Düzlem kafesinin büyük bir karesinin neden yoksul, ağacın neden zengin olduğunu madenî paralarla açıklayın.
2. Bir arkadaşınız, üstel büyümeli bir grubun amenabl olamayacağını, çünkü yuvarlarının sınırlarının büyük olduğunu söylüyor. Buradaki yanlış nedir?
