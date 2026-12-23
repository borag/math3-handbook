---
title: "Kapalı kümeler"
source: content/G7-algebraic-varieties/01-affine-varieties/02-avar-topology.md
source_hash: "045af898"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^2$ ve $\mathbb{C}^2$ üzerinde bir uzaklık vardır. $\mathbb{F}_p$'nin cebirsel kapanışı üzerinde işe yarar bir uzaklık yoktur, ama yine de eğriler ve onların denklemleri vardır. Denklemleri kullanan ve başka hiçbir şey kullanmayan bir topoloji her cisim üzerinde işler.

## Afin uzay ve topolojisi

::: definition def:avar-affine-space (Afin uzay)
$n \geq 0$ için, $a_i \in k$ olan $a = (a_1, \dots, a_n)$ noktalarının $\mathbb{A}^n = k^n$ kümesine $k$ üzerinde **$n$ boyutlu afin uzay** (affine $n$-space) denir. $f \in k[x_1, \dots, x_n]$ polinomları onun fonksiyonlarıdır; $f$'nin $a$ noktasındaki değeri $f(a)$'dır. $\mathbb{A}^1$'e afin doğru, $\mathbb{A}^2$'ye afin düzlem deriz.
:::

::: lean def:avar-affine-space
:::

A4, @def:noeth-variety tanımından, bir $S$ polinomlar kümesinin $V(S)$ sıfır kümesini ve bir $X$ noktalar kümesinin $I(X)$ idealini hatırlayın. Bir afin varyete, bir $V(S)$ kümesidir ve boş olabilir ya da birkaç parçası olabilir. Bu bölümde “varyete”, “afin varyete” demektir.

::: definition def:avar-topology (Bir varyetenin Zariski topolojisi)
$\mathbb{A}^n$'nin Zariski topolojisi, kapalı kümeleri $\mathbb{A}^n$ içindeki afin varyeteler olan topolojidir. Bir $X \subseteq \mathbb{A}^n$ varyetesinin, bir alt uzay olarak topolojisine **varyetenin Zariski topolojisi** (Zariski topology of a variety) denir. $X$'in kapalı bir alt kümesine $X$'in kapalı bir alt varyetesi ya da bir alt varyetesi denir.
:::

::: lean def:avar-topology
:::

Bu bir topolojidir. $\emptyset = V(1)$ ve $\mathbb{A}^n = V(0)$ kümeleri kapalıdır. İki kapalı kümenin birleşimi kapalıdır, çünkü $V(J) \cup V(J') = V(JJ')$'dür (A4, @prop:noeth-variety-operations). Herhangi bir ailenin kesişimi kapalıdır: bir nokta, ancak ve ancak bütün $J_i$'lerdeki bütün polinomların bir sıfırı ise her $V(J_i)$'dedir. $X$'in kendisi kapalı olduğundan, onun kapalı alt kümeleri $X$'in içinde bulunan varyetelerdir.

Bir $E \subseteq \mathbb{A}^n$ kümesinin kapanışı açıkça yazılabilir. Kapanış şudur:
$$ \overline{E} = V(I(E)) . $$ {#eq:avar-closure}
Gerçekten de $V(I(E))$ kapalıdır ve $E$'yi içerir. Kapalı bir $V(J)$ kümesi $E$'yi içeriyorsa her $f \in J$, $E$ üzerinde sıfır olur, dolayısıyla $J \subseteq I(E)$ ve $V(I(E)) \subseteq V(J)$'dir.

::: example ex:avar-line-closed (Afin doğru)
$V(J) \subseteq \mathbb{A}^1$ olsun. $k[x]$'in $J$ ideali tek bir $f$ polinomu tarafından üretilir. $f = 0$ ise $V(J) = \mathbb{A}^1$'dir. Aksi hâlde $V(J)$, $f$'nin köklerinin kümesidir ve bu sonlu bir kümedir. Her sonlu $\{a_1, \dots, a_r\}$ kümesi, $f = (x - a_1) \cdots (x - a_r)$ için ortaya çıkar. Demek ki doğrunun kapalı kümeleri sonlu kümeler ve doğrunun kendisidir ve $\mathbb{A}^1$ üzerindeki Zariski topolojisi sonlu tümleyenler topolojisidir.
:::

Düzlemde sonlu kümelerin yanında eğriler de vardır, başka bir şey ise yoktur (@fig:avar-closed-sets).

::: proposition prop:avar-plane-closed (Düzlemin kapalı kümeleri) {lean="none: Mathlib has no finiteness of V(f, g) for coprime f, g in k[x, y], which needs resultants or Bezout for plane curves"}
1. $f, g \in k[x, y]$'nin sabitler dışında ortak çarpanı olmasın. O zaman $V(f, g)$ sonlu bir kümedir.
2. $\mathbb{A}^2$'nin, $\mathbb{A}^2$'den farklı her kapalı kümesi, sonlu bir küme ile, $d \in k[x, y]$, $d \neq 0$ olmak üzere bir $V(d)$ kümesinin birleşimidir.
:::

::: proof
İki maddeyi birlikte ispatlarız. $Z = V(f_1, \dots, f_m)$ olsun; burada $f_i$ polinomlarının en az biri $0$ değildir (A4, @prop:noeth-varieties-stop). $d$, bunların $k[x, y]$ tek türlü çarpanlama bölgesindeki bir en büyük ortak böleni olsun ve $f_i = dg_i$ olsun. Bir noktada bütün $dg_i$'ler ancak ve ancak orada $d$ sıfır ise ya da bütün $g_i$'ler sıfır ise $0$ olur. Demek ki $Z = V(d) \cup V(g_1, \dots, g_m)$'dir ve $g_i$'lerin sabitler dışında ortak çarpanı yoktur. $V(g_1, \dots, g_m)$'nin sonlu olduğunu göstermek yeter.

$K = k(x)$ olmak üzere, bir esas ideal bölgesi olan $K[y]$ içinde çalışın. $g_i$'lerin, $y$'ye göre derecesi en az $1$ olan ortak bir $h \in K[y]$ çarpanı olduğunu varsayalım. $K$'nin bir elemanıyla çarparak $h \in k[x][y]$'nin ilkel olduğunu varsayabiliriz. $g_i \neq 0$ olsun. O zaman, $r, s \in k[x]$ aralarında asal ve $h_i \in k[x][y]$ ilkel olmak üzere $g_i = (r/s)\,hh_i$'dir. $hh_i$ çarpımı Gauss lemması gereğince ilkeldir (A4, @thm:pring-gauss-lemma), dolayısıyla $s\,g_i = r\,hh_i$, $s$'nin $r$'yi böldüğünü gösterir. O hâlde $s$ bir sabittir ve $h$, $k[x, y]$ içinde her $g_i$'yi böler; bu bir çelişkidir. Demek ki $g_i$'ler $K[y]$'nin birim idealini üretir ve $c_i \in K[y]$ olmak üzere $1 = \sum_i c_ig_i$'dir. Katsayıların ortak bir $s(x) \neq 0$ paydasıyla çarpın. O zaman $b_i \in k[x, y]$ olmak üzere $s(x) = \sum_i b_ig_i$'dir. $g_i$'lerin bir $(a, b)$ ortak sıfırında $s(a) = 0$ elde ederiz, dolayısıyla $a$'nın sonlu sayıda değeri vardır. Aynı biçimde, $x$ ile $y$'nin yerleri değiştirildiğinde, $b$'nin sonlu sayıda değeri vardır. Demek ki $V(g_1, \dots, g_m)$ sonludur.
:::

::: figure fig:avar-closed-sets {fig=g7-avar-closed-sets width=0.95}
Gerçek noktalarla çizilen üç küme. Solda: doğrunun kapalı bir kümesi ya sonludur ya da doğrunun tamamıdır. Ortada: düzlemin kapalı bir kümesi; bir parabolün, bir doğrunun ve iki noktanın birleşimi. Sağda: gerçek noktalardan oluşan bir disk kapalı değildir. Zariski topolojisindeki kapanışı bütün düzlemdir.
:::

@fig:avar-closed-sets içindeki diski düşünün ve $f \in \mathbb{C}[x, y]$, $a^2 + b^2 < 1$ olan her gerçek $(a, b)$ noktasında sıfır olsun. $|a| < 1$ olan bir gerçek $a$'yı sabit tutalım; $f(a, y)$ polinomunun sonsuz sayıda kökü vardır, dolayısıyla bu polinom $0$'dır. Demek ki $y$'nin bir polinomu olarak $f$'nin her katsayısının sonsuz sayıda $a$ kökü vardır ve $f = 0$'dır. @eq:avar-closure gereğince diskin kapanışı $\mathbb{A}^2$'dir.

Demek ki kapalı kümeler küçük, açık kümeler büyüktür. Doğruda, sonlu kümelerin tümleyenleri olan herhangi iki küme kesişir, çünkü $k$ sonsuzdur. Bu yüzden, noktalar kapalı olduğu hâlde, $\mathbb{A}^1$ üzerindeki Zariski topolojisi Hausdorff değildir.

## İndirgenemez varyeteler

::: definition def:avar-irreducible (İndirgenemez varyete)
Bir $X$ afin varyetesi indirgenemez bir topolojik uzaysa, yani $X \neq \emptyset$ ise ve $X$, ikisi de $X$'ten farklı olan iki kapalı alt kümenin birleşimi değilse, $X$'e bir **indirgenemez varyete** (irreducible variety) denir.
:::

::: lean def:avar-irreducible
:::

Bu, Zariski topolojisi için A7, @def:prsp-irreducible tanımıdır. Bir doğru indirgenemezdir, $V(xy) = V(x) \cup V(y)$ iki ekseni ise indirgenemez değildir.

::: proposition prop:avar-dense (Açık kümeler yoğundur) {lean="none: the Lean files state the Zariski topology, but Mathlib has no irreducibility of k^n in it as a set of points, nor the density of open sets in an irreducible variety in this form"}
1. Her $n \geq 0$ için $\mathbb{A}^n$ indirgenemezdir.
2. $X$ indirgenemez bir varyete, $U \subseteq X$ ise açık olsun ve boş olmasın. O zaman $U$, $X$'te yoğundur ve $U$ indirgenemezdir. $X$'in boş olmayan herhangi iki açık alt kümesi kesişir.
3. $X$ ve $U$, 2. maddedeki gibi olsun. $U$ üzerinde sıfır olan bir polinom $X$ üzerinde de sıfır olur.
4. Birden çok noktası olan indirgenemez bir varyete Hausdorff değildir.
:::

::: proof
1. Her $a \in k^n$ için $f(a) = 0$ olan bir $f \in k[x_1, \dots, x_n]$ polinomu $0$'dır. $n = 1$ için bu, $k$ sonsuz olduğundan geçerlidir; tümevarım adımı ise yukarıda disk için verilen argümandır. $Z_i \neq \mathbb{A}^n$ kapalı kümeleriyle $\mathbb{A}^n = Z_1 \cup Z_2$ olduğunu varsayalım. $I(Z_i)$ içinde bir $f_i \neq 0$ seçin. O zaman $f_1f_2$ bütün $\mathbb{A}^n$ üzerinde sıfır olur, dolayısıyla $f_1f_2 = 0$'dır. Bu, bir tamlık bölgesinde olanaksızdır.
2. $X = \overline{U} \cup (X \setminus U)$, iki kapalı kümenin birleşimidir ve $X \setminus U \neq X$'tir. Demek ki $\overline{U} = X$'tir. $U'$ boş olmayan başka bir açık kümeyse ve $U \cap U' = \emptyset$ ise $U$, $X$'ten küçük bir kapalı küme olan $X \setminus U'$ içindedir ve $U$ yoğun değildir. Son olarak, $Z_1, Z_2$, $X$'te kapalı olmak üzere $U = (U \cap Z_1) \cup (U \cap Z_2)$ olsun. O zaman $U \subseteq Z_1 \cup Z_2$, dolayısıyla $X = \overline{U} \subseteq Z_1 \cup Z_2$'dir. O hâlde $Z_i$'lerden biri $X$'tir ve $U \cap Z_i = U$'dur.
3. Polinomun $X$'teki sıfırları $U$'yu içeren kapalı bir küme oluşturur, dolayısıyla $\overline{U} = X$'i içerirler.
4. Bir Hausdorff uzayında iki farklı noktanın ayrık açık komşulukları vardır; 2. madde bunu dışlar.
:::

3\. madde bir ispat yöntemidir: bir polinom özdeşliğini boş olmayan bir açık küme üzerinde gösterin; orada ek koşullar yardımcı olur.

::: example ex:avar-cayley-hamilton (Yoğunlukla Cayley-Hamilton)
$k$ üzerindeki $n \times n$ matrisler, koordinatları matrisin elemanları olan $\mathbb{A}^{n^2}$ afin uzayını oluşturur. $\chi_A$, $A$'nın karakteristik polinomu olsun. $\chi_A(A)$ matrisinin elemanları $A$'nın elemanlarının polinomlarıdır ve bunların hepsinin $0$ olduğunu ileri sürüyoruz.

$\lambda_1, \dots, \lambda_n$, katlılıklarıyla birlikte, $A$'nın özdeğerleri olsun. $\prod_{i < j}(\lambda_i - \lambda_j)^2$ çarpımı $\lambda_i$'lerin simetrik bir polinomudur. Demek ki $\chi_A$'nın katsayılarının (A5, @thm:splf-symmetric-fundamental), dolayısıyla $A$'nın elemanlarının bir polinomudur. Bu çarpımın $0$ olmadığı $U$ kümesi, yani $n$ farklı özdeğeri olan matrislerin kümesi, açıktır. Boş değildir, çünkü köşegeninde $n$ farklı eleman olan bir köşegen matris içerir. $A \in U$ için, özdeğerleri $\lambda_i$ olan $v_i$ özvektörlerinden oluşan bir taban vardır ve $\chi_A(A)v_i = \chi_A(\lambda_i)v_i = 0$'dır. Demek ki $\chi_A(A) = 0$, $U$ üzerinde ve @prop:avar-dense önermesinin 3. maddesi gereğince her $A$ matrisi için geçerlidir. Bu, Cayley ve Hamilton'ın teoremidir (A2, @thm:minp-cayley-hamilton).
:::

$\mathbb{A}^n$ içinde kapalı kümelerin azalan bir zinciri durur (A4, @prop:noeth-varieties-stop), dolayısıyla her varyete bir Noether topolojik uzayıdır (A7, @def:prsp-noetherian-space).

::: check chk:avar-topology
1. $\mathbb{C}$ üzerinde, $n = 1, 2, 3, \dots$ olmak üzere $(0, 1/n)$ noktalarının kümesinin $\mathbb{A}^2$'deki kapanışını bulun.
2. $X = V(y - x^2)$ parabolünün bütün kapalı alt kümelerini bulun.
3. $ab \neq 0$ olan $(a, b) \in \mathbb{A}^2$ noktalarının kümesi açık mıdır? Yoğun mudur?
:::
