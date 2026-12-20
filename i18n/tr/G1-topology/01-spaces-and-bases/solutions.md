---
title: Çözümler
source: content/G1-topology/01-spaces-and-bases/solutions.md
source_hash: "b0bc05ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tsp-axioms
1. Hayır. $\{a\} \cup \{b\} = \{a, b\}$ birleşimi ailede yoktur.
2. Hayır. Tümleyeni olan tek sayılar kümesi sonsuzdur.
3. $d$, $\{0, 1\}$ üzerinde bir metrik ve $r = d(0, 1)$ olsun. O zaman $B(0, r) = \{0\}$ kümesi $d$ için açıktır. Sierpiński uzayında $0$'ı içeren tek açık küme $\{0, 1\}$'dir.
:::

::: answer chk:tsp-closed
1. Kapalı kümeler $\varnothing$, $\{0\}$ ve $\{0, 1\}$'dir. $\{1\}$ için kapanış $\{0, 1\}$, iç $\{1\}$ ve sınır $\{0\}$'dır. $\{0\}$ için kapanış $\{0\}$, iç $\varnothing$ ve sınır $\{0\}$'dır.
2. Tümleyen kuralına göre $X \setminus \operatorname{int} A = \overline{X \setminus A}$ olur. Böylece $\partial A = \overline{A} \cap (X \setminus \operatorname{int} A) = \overline{A} \cap \overline{X \setminus A}$ olur ve bu, iki kapalı kümenin kesişimidir.
3. $A = \mathbb{Q}$ alın. O zaman $\operatorname{int} A = \varnothing$ olur, dolayısıyla $\overline{\operatorname{int} A} = \varnothing$ ve $\overline{A} = \mathbb{R}$ olur.
:::

::: answer chk:tsp-neighbourhoods
1. $[0, 1]$ kümesi $1/2$'nin bir komşuluğudur, çünkü $(0, 1) \subseteq [0, 1]$ olur. $1$'in komşuluğu değildir, çünkü $1$'i içeren her açık aralıkta $1$'den büyük noktalar vardır. $\mathbb{Q}$ kümesi $0$'ın komşuluğu değildir, çünkü $0$'ı içeren her açık aralıkta irrasyonel noktalar vardır.
2. $0$'ın tek komşuluğu $\{0, 1\}$'dir, dolayısıyla dizi $0$'a yakınsar. $\{1\}$ kümesi, $1$'in, $0$'a eşit her terimi dışarıda bırakan bir komşuluğudur; bu yüzden $1$ bir limit değildir.
3. $\{x\}$ kümesi $x$'in bir komşuluğu olduğundan, bir dizi $x$'e ancak ve ancak yeterince büyük bütün $n$ için $x_n = x$ ise yakınsar.
:::

::: answer chk:tsp-bases
1. Evet. $U$ açıksa ve $x \in U$ ise $U$ içinde bir $(x - r, x + r)$ vardır ve $r < 1/2$ alabiliriz. @thm:tsp-basis-criterion içindeki madde 2'yi kullanın.
2. Hayır: $[0, 1] \cap [1, 2] = \{1\}$ kümesi, $a < b$ olan hiçbir $[a, b]$ aralığını içermez, bu yüzden özellik 2 bozulur. $a \le b$ olursa aile $[a, a] = \{a\}$ kümelerini de içerir. Bu aile bir tabandır ve ayrık topolojiyi üretir.
3. $(-\infty, a) \cup [b, \infty)$ tümleyeni, $n \ge 1$ için $[a - n, a)$ ve $[b, b + n)$ kümelerinin birleşimidir.
:::

::: answer chk:tsp-subbases
1. $(a, \infty)$ ışınlarının sonlu bir kesişimi yine böyle bir ışın ya da $\mathbb{R}$ olur. $(a_i, \infty)$ ışınlarının birleşimi, $a = \inf a_i$ olmak üzere $(a, \infty)$ ışını ya da $\mathbb{R}$ olur. Böylece açık kümeler $\varnothing$, $\mathbb{R}$ ve $(a, \infty)$ ışınlarıdır. Kapalı ışınlar için $[a, \infty) \cap (-\infty, a] = \{a\}$ olur, dolayısıyla her nokta açıktır ve topoloji ayrıktır.
2. Evet. Tümleyeni, $0$ ile ardıl ordinallerin kümesidir. Bunların her biri yalıtılmış bir noktadır, bu yüzden tümleyen açık kümelerin birleşimidir.
3. $(1/2, 1)$ noktasına yakınsar. Hiçbir $(1/2, t)$ noktası $(1/2, 1)$'in üstünde değildir, bu yüzden $(1/2, 1)$'i içeren her açık küme, $(1/2, 1)$'den $q_1 > 1/2$ olan bir $q$'ya kadar olan noktaları içerir. $1/2 + 1/n < q_1$ olduğunda $(1/2 + 1/n, 0)$ noktası bunların arasında yer alır.
:::

::: answer chk:tsp-link-n2
1. Evet. $a > 0$ olan $(a, b)$ için $B((a, b), a)$ yuvarının her $(x, y)$ noktasında $|x - a| < a$ olur, dolayısıyla $x > 0$ olur. $(1, 5)$ çevresinde yarıçapı $1$ olan yuvarı alın.
2. Evet. Açık bir $U$ kümesi içindeki $B(x, r)$ yuvarı, $B(x, \min(r, 1/2))$ yuvarını içerir, bu yüzden @thm:tsp-basis-criterion içindeki madde 2 uygulanır.
:::

## Alıştırmalar

::: solution exr:tsp-five-families
1. Evet. $(a_i, \infty)$ ışınlarının birleşimi $(\inf a_i, \infty)$ ya da $\mathbb{R}$ olur ve iki ışının kesişimi küçük olandır.
2. Hayır. $[1/n, \infty)$ ışınlarının birleşimi $(0, \infty)$ olur ve bu, ailede yoktur.
3. Evet. Boş olmayan üyelerin birleşimleri ve iki üyenin kesişimleri $0$'ı içerir.
4. Hayır. $n \ge 1$ için $\{n\}$ kümelerinin birleşimi $\mathbb{N} \setminus \{0\}$ olur ve bu ne sonludur ne de $\mathbb{N}$'dir.
5. Evet. Bir ailenin her kümesi $n \mapsto -n$ altında kapalıysa birleşimleri ve kesişimleri de kapalıdır.
:::

::: solution exr:tsp-two-points
Dört tane vardır: $\{\varnothing, X\}$, $\{\varnothing, \{a\}, X\}$, $\{\varnothing, \{b\}, X\}$ ve ayrık topoloji. $r = d(a, b)$ olan bir $d$ metriği için $B(a, r) = \{a\}$ ve $B(b, r) = \{b\}$ yuvarları açıktır. Dolayısıyla her metrik ayrık topolojiyi verir ve yalnızca ayrık topoloji metriklenebilirdir.
:::

::: solution exr:tsp-cofinite-closure
Kapalı kümeler $\mathbb{Z}$ ve sonlu kümelerdir, boş olmayan her açık küme ise tümleyeni sonlu olan sonsuz bir kümedir. Çift sayılar sonsuzdur, bu yüzden kapanışları $\mathbb{Z}$'dir. İçleri $\varnothing$'dir, çünkü tek sayılar sonsuzdur, sınırları da $\mathbb{Z}$'dir. $\{0, 1, 2\}$ kümesi kapalıdır, içi $\varnothing$ ve sınırı $\{0, 1, 2\}$'dir. $\mathbb{Z} \setminus \{0\}$ kümesi açık ve sonsuzdur, bu yüzden kapanışı $\mathbb{Z}$ ve sınırı $\{0\}$'dır.
:::

::: solution exr:tsp-order-nat
1. $\{0\} = (\leftarrow, 1)$ ve $n \ge 1$ için $\{n\} = (n - 1, n + 1)$.
2. Aynı kümeler her $\{n\}$'nin açık olduğunu gösterir. $\omega$'nın üstünde hiçbir nokta yoktur, bu yüzden $\omega$'yı içeren taban kümeleri $[0, \omega]$ ve $(a, \to) = (a, \omega]$ ışınlarıdır. Bunların her biri $n > a$ olan bütün $n$'leri içerir. Dolayısıyla $\{\omega\}$ açık değildir ve $n \to \omega$ olur.
:::

::: solution exr:tsp-closure-union
1. @prop:tsp-closure-limit-points gereğince, ancak ve ancak $A$ ile kesişmeyen bir $U \ni x$ açık kümesi ve $B$ ile kesişmeyen bir $V \ni x$ açık kümesi varsa $x \notin \overline{A} \cup \overline{B}$ olur. O zaman $U \cap V$, $x$'i içeren ve $A \cup B$ ile kesişmeyen bir açık kümedir. Tersine, $x$'i içeren ve $A \cup B$ ile kesişmeyen bir açık küme, $A$ ile de $B$ ile de kesişmez.
2. Her $A_i$ birleşimin içindedir, dolayısıyla $\overline{A_i}$ birleşimin kapanışının içindedir. $\mathbb{R}$'de $\{1/n\}$ kümeleri kapalıdır ve birleşimlerinin kapanışı $0$'ı içerir.
3. $A \cap B$, kapalı olan $\overline{A}$ ve $\overline{B}$ kümelerinin içindedir. $A = \mathbb{Q}$ ve $B = \mathbb{R} \setminus \mathbb{Q}$ için sol taraf $\varnothing$, sağ taraf $\mathbb{R}$'dir.
:::

::: solution exr:tsp-cofinite-sequences
1. $x$'in bir $N$ komşuluğu, tümleyeni sonlu bir $F$ olan bir açık küme içerir. $F$'deki her değer yalnızca sonlu sayıda kez görünür, bu yüzden yeterince büyük bütün $n$ için $x_n \notin F$ olur ve o zaman $x_n \in N$ olur.
2. Tek limit $0$'dır. $N$, $0$'ın bir komşuluğu olsun; $N$, tümleyeni $F$ sonlu olan ve $F$'nin $0$'ı içermediği bir açık alt küme içerir. $1, 2, 3, \dots$ terimleri birer kez görünür, bu yüzden belli bir noktadan sonra her terim ya $0$'dır ya da $F$'nin dışındadır. $x \ne 0$ için $x$'i içeren $\mathbb{N} \setminus \{0\}$ açık kümesi sonsuz sayıda terimi dışarıda bırakır.
:::

::: solution exr:tsp-product-order
1. $X$ ve $Y$ kümeleri taban kümelerinin birleşimleridir, bu yüzden çarpımlar $X \times Y$'yi örter. $(x, y) \in (B_1 \times C_1) \cap (B_2 \times C_2)$ ise $B_1 \cap B_2$ içinde $x$'i içeren bir $B_3$ ve $C_1 \cap C_2$ içinde $y$'yi içeren bir $C_3$ seçin. O zaman $(x, y) \in B_3 \times C_3 \subseteq (B_1 \times C_1) \cap (B_2 \times C_2)$ olur.
2. Çarpımlar $(a, b) \times (c, d)$ açık kutularıdır. Bir noktanın çevresindeki her daire o noktanın çevresinde bir kutu içerir ve her kutu bir daire içerir. @prop:tsp-finer-bases gereğince iki taban aynı topolojiyi verir.
:::

::: solution exr:tsp-sorgenfrey
1. $[a, b)$'nin tümleyeni @chk:tsp-bases gereğince açıktır. Dolayısıyla $[0, \infty)$ açık kümesinin tümleyeni olan $(-\infty, 0)$ açıktır ve iki küme ayrıktır ve $\mathbb{R}$'yi örter.
2. $0$'ın bir komşuluğu bir $[0, \varepsilon)$ aralığı içerir ve $n > 1/\varepsilon$ için $1/n$ bunun içindedir. $\mathbb{R}_{\ell}$ topolojisi standart topolojiden daha incedir, bu yüzden $\mathbb{R}_{\ell}$'deki bir limit $\mathbb{R}$'de de bir limittir ve yalnızca $0$ olabilir. Ama $[0, 1)$, $0$'ı içeren ve hiçbir $-1/n$ terimini içermeyen bir açık kümedir.
:::

::: solution exr:tsp-minimal-basis
$\mathcal{B}$ bir taban olsun. $U_x$ açık olduğundan ve $x$'i içerdiğinden, $x \in B \subseteq U_x$ olan bir $B \in \mathcal{B}$ vardır. Açık $B$ kümesi $x$'i içerir, bu yüzden $U_x \subseteq B$ olur ve $B = U_x$ çıkar. $x$'i içeren her açık $U$, $U_x$'i içerdiğinden, $U_x$ kümeleri @thm:tsp-basis-criterion gereğince bir taban oluşturur.
:::

::: solution exr:tsp-interior-axioms
Açık kümeler, $i(U) = U$ olan $U$ kümeleri olmalıdır, dolayısıyla en çok bir topoloji vardır. Bu kümeler bir topoloji oluşturur. Önce $i(X) = X$ ve $i(\varnothing) \subseteq \varnothing$ olur. $A \cap B$ kuralı, bunlardan ikisinin kesişimini verir. Kural ayrıca $A \subseteq B$ iken $i(A) = i(A \cap B) = i(A) \cap i(B) \subseteq i(B)$ olduğunu gösterir. Her $j$ için $i(U_j) = U_j$ ve $U = \bigcup_j U_j$ ise $U_j = i(U_j) \subseteq i(U)$ olur, dolayısıyla $U \subseteq i(U) \subseteq U$ olur.

Bu topolojide $A$'nın içi $i(A)$'dır. $i(i(A)) = i(A)$ olduğundan $i(A)$ kümesi açıktır ve $A$'nın içindedir. $U = i(U)$ kümesi $A$'nın içindeyse $U = i(U) \subseteq i(A)$ olur. Yani $i(A)$, $A$'nın içindeki en büyük açık kümedir.
:::

::: solution exr:tsp-seven
1. @thm:tsp-fourteen ispatı, açık $U$ için $cicU = cU$ verir. $U = iB$ alınca bu $cici = ci$ olur. Kapalı bir $F$ kümesi için $iF \subseteq F$ olduğundan $ciF \subseteq F$ ve $iciF \subseteq iF$ olur. Ayrıca $iF \subseteq ciF$ olduğundan $iF \subseteq iciF$ olur. Böylece $iciF = iF$ olur ve $F = cB$ ile bu $icic = ic$ olur.
2. $ii = i$ ve $cc = c$ olduğundan, $i$ ve $c$'den oluşan bir kelime, harfleri sırayla değişen bir kelimeye kısalır. Madde 1 gereğince, harfleri sırayla değişen dört ya da daha fazla harfli bir kelime daha da kısalır. Harfleri sırayla değişen en çok üç harfli kelimeler listedeki yedi kelimedir.
3. Kümeler $A$, $iA = (0, 1) \cup (1, 2)$, $cA = [0, 2] \cup \{3\} \cup [4, 5]$, $icA = (0, 2) \cup (4, 5)$, $ciA = [0, 2]$, $iciA = (0, 2)$ ve $cicA = [0, 2] \cup [4, 5]$'tir. Her kümenin $0$, $1$, $3$, $9/2$ ve $4 + \sqrt{2}/2$ noktalarından hangilerini içerdiğine bakın. Yedi örüntü 00110, 00000, 11111, 01011, 11000, 01000 ve 11011'dir ve hepsi farklıdır.
:::

::: solution exr:tsp-fourteen-distinct
$A$'nın kapanış ve tümleyen altındaki yörüngesi $i = kck$ altında kapalıdır. Dolayısıyla @exr:tsp-seven alıştırmasındaki yedi kümeyi ve bunların tümleyenlerini içerir. Yedi küme birbirinden farklıdır ve her biri $1/2$'yi içerir. Tümleyenleri birbirinden farklıdır ve $1/2$'yi içermez, dolayısıyla bunlar 14 farklı kümedir. @thm:tsp-fourteen gereğince daha fazlası yoktur.
:::

::: hint exr:tsp-kuratowski-paper
Madde 1 için: $A \subseteq B$ ise $c(B) = c(A \cup B) = c(A) \cup c(B)$ olur. Sonra $A \subseteq (A \setminus B) \cup B$ olduğundan $c(A) \subseteq c(A \setminus B) \cup c(B)$ çıkar.
:::

::: hint exr:tsp-hausdorff-axioms
Madde 1 için $x \in U_y \cap U_z$ olsun. (C) aksiyomu $x$'in $U_y$ içinde ve $U_z$ içinde birer komşuluğunu verir, (B) ise ikisinin de içinde kalan üçüncü bir komşuluk verir. Madde 2 için her $U_x$ bir taban kümesidir, dolayısıyla açıktır. Tersine, $x$'i içeren açık bir küme $x \in U_y$ olan bir taban kümesi içerir ve (C) bir $U_x \subseteq U_y$ verir. Madde 3 için iki nokta üzerindeki aşikâr topolojiyi deneyin.
:::

::: solution exr:tsp-count-compute
1. Program 1, 1, 4, 29, 355, 6942 ve 209 527 yazdırır.
2. $y \in U_x$ kuralı bir ön sıralama tanımlar: yansıyandır ve $U_x$ kümelerinin ikinci kuralı gereğince geçişkendir. Bu bağıntı, ancak ve ancak $U_x$ kümeleri birbirinden farklıysa ters simetriktir. $n = 0, \dots, 6$ için sayılar 1, 1, 3, 19, 219, 4231 ve 130 023'tür.
3. $1 \le n \le 6$ için en büyük yörüngede $2n$ küme vardır.
4. Bir cevapta $U_0 = \{0, \dots, 6\}$, $U_1 = \{1, 2\}$, $U_2 = \{2\}$, $U_3 = \{3, 4\}$, $U_4 = \{4\}$, $U_5 = U_6 = \{5, 6\}$ ve $A = \{2, 3, 5\}$ kümesi vardır.
:::

::: solution exr:tsp-lean
Mathlib'de iki olgu da vardır:

```lean
example {X : Type*} [TopologicalSpace X] (s : Set X) :
    IsOpen s ↔ ∀ x ∈ s, s ∈ nhds x :=
  isOpen_iff_mem_nhds

example {X : Type*} [TopologicalSpace X] (s t : Set X) :
    closure (s ∪ t) = closure s ∪ closure t :=
  closure_union
```
:::
