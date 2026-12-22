---
title: "Zayıf ve zayıf-yıldız topolojileri ve Banach-Alaoglu teoremi"
source: content/N7-functional-analysis/07-weak-topologies/index.md
source_hash: "8da58054"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\ell^2$ içinde $e_1, e_2, \ldots$ birim vektörlerinin normu $1$'dir ve $n \ne m$ için $\lVert e_n - e_m \rVert = \sqrt2$'dir. Demek ki $(e_n)$'nin hiçbir alt dizisi yakınsamaz. Ama her sabit $y \in \ell^2$ için $\langle e_n, y \rangle = y_n$ sayıları $0$'a yakınsar. @fig:wtop-opening içindeki resim onları $y = (1, \frac12, \frac13, \ldots)$ için gösteriyor. $e_n$'nin sabit bir fonksiyonelle yapılan her ölçümü $0$'a yakınsar ve yalnızca norm büyük kalır. Bu bölüm bu gözlemi bir topolojiye dönüştürür.

::: figure fig:wtop-opening {fig=n7-wtop-opening width=0.95}
Solda: $e_1$, $e_4$ ve $e_{16}$'nın ilk koordinatları; her biri, daha ileri bir yerde $1$ yüksekliğinde tek bir çubuktur. Sağda: $n = 1, \dots, 20$ için, $y_k = 1/k$ ile $\langle e_n, y \rangle$ eşleşmeleri. Her $n$ için $\lVert e_n \rVert = 1$ iken bunlar $0$'a yakınsar.
:::

$\mathbb{R}^m$'nin sınırlı bir dizisinin yakınsak bir alt dizisi vardır. Sonsuz boyutlu bir normlu uzayda, kapalı birim yuvar kompakt olmadığından, bu bozulur. Bir $X$ normlu uzayının zayıf topolojisinin norm topolojisinden daha az açık kümesi vardır, dolayısıyla daha çok kompakt kümesi ve daha çok yakınsak dizisi vardır. Zayıf-yıldız topolojisi aynısını $X^*$ duali üzerinde yapar. Banach-Alaoglu teoremi, $X^*$'ın kapalı birim yuvarının bu topolojiye göre kompakt olduğunu ispatlar. Bu kompaktlık, dışbükey fonksiyonellerin minimumlarını, dönüşümlerin değişmez ölçülerini ve Krein-Milman teoreminin uç noktalarını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Bölüm 2 ve 3'ün dual uzaylarıyla bir dizinin zayıf yakınsayıp yakınsamadığına karar vermek ve zayıf yakınsak bir dizinin neden normda yakınsamak zorunda olmadığını görmek;
- zayıf topolojinin komşuluklarını betimlemek ve kapalı dışbükey kümelerin zayıf kapalı olduğunu göstermek;
- $C(K)$'nin dualindeki ölçülerin zayıf-yıldız limitlerini bulmak;
- Banach-Alaoglu teoremini Tychonoff teoremiyle ispatlamak ve ayrılabilir bir uzayın dualinde zayıf-yıldız yakınsak alt diziler çıkarmak;
- refleksif uzayları kapalı birim yuvarın zayıf kompaktlığıyla nitelendirmek ve doğrudan yöntemle minimumlar bulmak;
- uç noktaları bulmak, Krein-Milman teoremini ispatlamak ve onu bir uzayın bir dual uzaya izometrik olmadığını göstermek için kullanmak.

## Ön koşullar

G1'den başlangıç ve çarpım topolojileri (@def:tmap-initial, @def:spq-product), ağlar (@def:fil-net, @thm:fil-closure-nets) ve Tychonoff teoremi (@thm:tych-tychonoff) gerekir. N3'ten sonsuz boyutlu bir uzayın kapalı birim yuvarının kompakt olmadığı (@cor:nsp-compact-ball) ve Stone-Weierstrass teoremi (@thm:sw-stone-weierstrass) gerekir. N6'dan $C(K)$'nin işaretli Radon ölçüleriyle duali (@thm:rmk-dual) gerekir. Bölüm 4'ten ayırma teoremleri ve ikinci dual (@thm:hahn-separation-strict, @cor:hahn-closed-convex, @def:hahn-bidual), Bölüm 6'dan refleksif uzaylar (@def:refl-reflexive) gerekir.

Skalerler gerçektir. Bu bölümde $K$ harfi, telin operatörü değil, kompakt bir uzaydır. Bir $X$ normlu uzayının kapalı birim yuvarı için $\overline{B}_X = \{ x \in X : \lVert x \rVert \le 1 \}$ yazarız.
