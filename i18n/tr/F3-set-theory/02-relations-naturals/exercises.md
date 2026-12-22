---
title: Alıştırmalar
source: content/F3-set-theory/02-relations-naturals/exercises.md
source_hash: "d95da339"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:zrel-pairs-small {level=1}
$0 = \emptyset$, $1 = \{0\}$ ve $2 = \{0, 1\}$ olsun. Her ikiliyi süslü parantezler ve $0$, $1$, $2$ adlarıyla bir küme olarak yazın ve eleman sayısını söyleyin.

1. $(0, 0)$, $(0, 1)$ ve $(1, 0)$.
2. $(1, 2)$ ve $(2, 1)$.
3. $(\{0\}, 0)$. Bu ikili, madde 1 ya da madde 2'deki ikililerden birine eşit mi?
:::

::: exercise exr:zrel-three-four {level=1}
$3$ ve $4$ doğal sayılarını yalnızca $\emptyset$ ve süslü parantezlerle yazın. Sonra $\bigcup 4$, $3 \cap 4$ ve $4 \setminus 3$ kümelerini hesaplayın ve $3 \in 4$, $3 \subseteq 4$ ve $4 \subseteq 3$ ifadelerinin doğru olup olmadığını söyleyin.
:::

::: exercise exr:zrel-which-transitive {level=1}
Bu kümelerden hangileri geçişkendir (@def:zrel-transitive)? Geçişken olmayan her küme için, bir elemanın elemanı olup kümenin elemanı olmayan bir eleman verin.

1. $\{\{\emptyset\}\}$.
2. $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$.
3. $\{\emptyset, \{\{\emptyset\}\}\}$.
4. $\{0, 2\}$, von Neumann doğal sayılarıyla.
5. $\mathcal{P}(2)$.
:::

::: exercise exr:zrel-small-relation {level=1}
$A = \{0, 1, 2\}$ ve $R = \{(0, 1), (1, 2), (2, 2)\}$ olsun. $\operatorname{dom} R$, $\operatorname{ran} R$, $R^{-1}$, $R \circ R$, $R[\{0, 1\}]$ ve $R \restriction \{0\}$ kümelerini hesaplayın. $R$, $A$'dan $A$'ya bir fonksiyon mu? $R^{-1}$ öyle mi?
:::

::: exercise exr:zrel-pair-coordinates {level=2}
@thm:zrel-pair için koordinatlarla ikinci bir ispat verin. $p = (a, b)$ ikilisi için şu olguları gösterin.

1. $\bigcap p = \{a\}$, yani $a$, $\bigcap p$ kümesinin tek elemanıdır.
2. $\bigcup p$ kümesinin tek bir elemanı varsa $b = a$ olur. $\bigcup p$ kümesinin iki elemanı varsa $b$, $\bigcup p$ kümesinin $\bigcap p$ içinde olmayan elemanıdır.

Sonra $(a, b) = (c, d)$ olduğunda madde 1 ve 2'nin neden $a = c$ ve $b = d$ verdiğini açıklayın.
:::

::: exercise exr:zrel-other-pair {level=2}
$\langle a, b \rangle = \{a, \{a, b\}\}$ olsun. Temel aksiyomunu kullanarak $\langle a, b \rangle = \langle c, d \rangle$ eşitliğinin $a = c$ ve $b = d$ sonucunu verdiğini gösterin. (İpucu: $a \ne c$ ise $a = \{c, d\}$ ve $c = \{a, b\}$ olur. @thm:zfc-no-self-member sonucunu kullanın.)
:::

::: exercise exr:zrel-union-pair {level=2}
$p = (a, b)$ olsun.

1. $\bigcup p$, $\bigcup \bigcup p$ ve $\bigcap \bigcap p$ kümelerini hesaplayın.
2. $a = \bigcup \bigcap p$ olduğunu gösterin. $a \ne b$ iken geçerli olan, aynı biçimde $\bigcup$, $\bigcap$ ve $\setminus$ ile yazılmış bir $b$ formülü bulun.
3. $R$ bir bağıntı olsun. $\operatorname{dom} R \cup \operatorname{ran} R = \bigcup \bigcup R$ olduğunu gösterin.
:::

::: exercise exr:zrel-transitive-union {level=2}
Bir $x$ kümesi üzerindeki şu üç koşulun denk olduğunu gösterin: $x$ geçişkendir; $\bigcup x \subseteq x$; $x \subseteq \mathcal{P}(x)$. Sonra $x$ geçişkense $S(x)$ ve $\mathcal{P}(x)$ kümelerinin de geçişken olduğunu gösterin. Bunu kullanarak her doğal sayının geçişken olduğuna dair tümevarımla bir ispat verin.
:::

::: exercise exr:zrel-no-self-member-nat {level=2}
Bu alıştırmada temel aksiyomunu kullanmayın. Her $n \in \omega$ için $n \notin n$ olduğunu $n$ üzerinde tümevarımla ispatlayın. (İpucu: $S(n) \in S(n)$ ise $S(n) \in n$ ya da $S(n) = n$ olur. $n$'nin geçişken olduğunu kullanın; @prop:zrel-nat-transitive ispatı bunu temel aksiyomu olmadan gösterir.)
:::

::: exercise exr:zrel-codes {level=2 compute=true}
@sec:zfc-hereditarily-finite içindeki Ackermann kodlarını ve @alg:zrel-nat ile @alg:zrel-pair algoritmalarını kullanın.

1. $0$'dan $4$'e kadar olan doğal sayıların kodlarını ve $5$'in kodundaki ondalık basamak sayısını hesaplayın.
2. $(0, 0)$, $(0, 1)$, $(1, 0)$, $(1, 1)$ ve $(0, 2)$ ikililerinin kodlarını hesaplayın.
3. $(2, 3)$ ikilisinin kodunun $2^8 + 2^{2056}$ olduğunu gösterin ve ondalık basamak sayısını bulun.
:::

::: exercise exr:zrel-recursion-proof {level=3}
@thm:zrel-recursion için ikinci ispatı @sec:zrel-recursion içindeki üç adımla yazın. Tanım kümesi bir $k \in \omega$ için $S(k)$ olan, $h(0) = a$ koşulunu sağlayan ve her $j \in k$ için $h(S(j)) = g(h(j))$ olan bir $h$ fonksiyonuna yaklaşım deyin.

1. Her $k$ için tanım kümesi $S(k)$ olan tek bir yaklaşım bulunduğunu $k$ üzerinde tümevarımla ispatlayın.
2. İki yaklaşımın tanım kümelerinin kesişiminde aynı değerleri aldığını ispatlayın.
3. $H$ yaklaşımların kümesi olsun. $H$'nin bir küme olduğunu, $f = \bigcup H$ kümesinin $\omega$'dan $X$'e bir fonksiyon olduğunu, iki kuralı sağladığını ve bu özelliklere sahip tek fonksiyon olduğunu gösterin.
:::

::: exercise exr:zrel-subset-member {level=3}
$m, n \in \omega$ için $m \subsetneq n$ ise $m \in n$ olduğunu ispatlayın. (İpucu: $\omega$ üzerindeki sıralama tamdır (@prop:nq-nat-order). @prop:zrel-order-membership sonucunu kullanın.)
:::

::: exercise exr:zrel-transitive-subsets {level=3}
1. Bir doğal sayının her elemanının bir doğal sayı olduğunu gösterin.
2. $X \subseteq \omega$ geçişken bir küme olsun. $X = \omega$ ya da $X \in \omega$ olduğunu ispatlayın. (İpucu: $X \ne \omega$ ise $n$, $\omega \setminus X$ kümesinin en küçük elemanı olsun ve $X = n$ olduğunu gösterin.)
3. Bir $x$ kümesinin ancak ve ancak $x \subseteq \omega$, $x \ne \omega$ ve $x$ geçişken ise bir doğal sayı olduğunu çıkarın.
:::

::: exercise exr:zrel-finite-sequences {level=3}
Doğal sayıların sonlu dizisi, bir $n \in \omega$ için $f \colon n \to \omega$ fonksiyonudur. $\omega^{<\omega}$, doğal sayıların sonlu dizilerinin sınıfı olsun.

1. $\omega^{<\omega}$ sınıfının, $\mathcal{P}(\omega \times \omega)$ kümesinden ayırma ile elde edilen bir küme olduğunu gösterin.
2. $\omega^n$ kümelerinden yola çıkarak değiştirme ve birleşimle ikinci bir ispat verin.
3. $f \subseteq 2 \times 2$ olan sonlu dizileri ikililerin kümeleri olarak yazın. Kaç tane vardır?
:::

::: exercise exr:zrel-kuratowski-order {level=4 source=kuratowski1921}
Kuratowski'nin 1921 tarihli makalesi [@kuratowski1921], bir $M$ kümesi üzerindeki bir sıralamayı, $M$'nin alt kümelerinden oluşan bir $\mathcal{M}$ ailesiyle tarif eder. Koşulları arasında şunlar vardır: (a) $\mathcal{M}$'nin herhangi iki elemanı $\subseteq$ ile karşılaştırılabilir; (b) birbirinden farklı $x, y \in M$ için $\mathcal{M}$'nin bir elemanı ikisinden birini içerir, diğerini içermez. Sonra $\mathcal{M}$'nin bir elemanı $y$'yi içerip $x$'i içermiyorsa $x < y$ der.

1. $\mathcal{M}$, (a) ve (b) koşullarını sağlasın. $<$ bağıntısının $M$ üzerinde kesin bir tam sıralama olduğunu gösterin: yansımasızdır, geçişkendir ve birbirinden farklı herhangi iki eleman karşılaştırılabilir.
2. $<$, sonlu bir $M$ kümesi üzerinde kesin bir tam sıralama olsun ve $\mathcal{M}$, $x \in M$ için $\{y \in M : x \le y\}$ son dilimlerinin ailesi olsun. $\mathcal{M}$'nin (a) ve (b) koşullarını sağladığını ve $<$ sıralamasını geri verdiğini gösterin.
3. Makalenin ilerleyen yerinde Kuratowski, $a$'nın önce geldiği sıralı ikiliyi $\{\{a, b\}, \{a\}\}$ ailesi olarak alır. Bunun Kuratowski ikilisi $(a, b)$ olduğunu ve $a < b$ olan sıralamanın $\{y : y \le x\}$ başlangıç dilimlerinin ailesi olduğunu gösterin.
:::

::: exercise exr:zrel-dedekind-chains {level=4 source=dedekind1888}
Dedekind [@dedekind1888], bir $\varphi \colon S \to S$ dönüşümüyle çalışır. $\varphi[K] \subseteq K$ ise $K \subseteq S$ parçasına zincir denir. Bir $A$ parçasının $A_0$ zinciri, $A$'yı içeren bütün zincirlerin kesişimidir. Şu koşul sağlanıyorsa bir $N$ kümesine *Dedekind sistemi* deriz: birebir bir $\varphi \colon N \to N$ dönüşümü ve bir $e \in N \setminus \varphi[N]$ elemanı vardır ve $N$, $\{e\}$ kümesinin zinciridir. Dedekind'in terimi *einfach unendlich*'tir.

1. $\omega$ kümesinin, $s$ dönüşümü ve $e = 0$ ile bir Dedekind sistemi olduğunu gösterin. $\{0\}$ kümesinin zincirini @def:zrel-omega ile karşılaştırın.
2. $\varphi[S] \ne S$ olan birebir bir $\varphi \colon S \to S$ dönüşümü varsa $S$'ye Dedekind sonsuz deyin. Şunu gösterin: $S$ ancak ve ancak bir Dedekind sistemi olan bir alt kümesi varsa Dedekind sonsuzdur.
3. Sonsuz bir kümenin var olduğunu göstermek için Dedekind, düşüncesinin nesnesi olabilecek her şeyin bütününü kullanır. ZF bu argümanı neden kullanamaz? Onun yerini hangi aksiyom alır?
:::
