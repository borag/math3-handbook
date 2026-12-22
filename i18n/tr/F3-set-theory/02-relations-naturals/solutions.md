---
title: Çözümler
source: content/F3-set-theory/02-relations-naturals/solutions.md
source_hash: "9dc7cb41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:zrel-pairs
1. $(1, 1) = \{\{1\}\} = \{\{\{\emptyset\}\}\}$ ve $(0, \{1\}) = \{\{0\}, \{0, \{1\}\}\} = \{\{\emptyset\}, \{\emptyset, \{\{\emptyset\}\}\}\}$.
2. $a = b$ ise iki küme de $\{\{a\}\}$ olur. Tersine, $\{\{b\}, \{a, b\}\} = \{\{a\}, \{a, b\}\}$ olsun. O zaman $\{b\}$, $\{a\}$ ya da $\{a, b\}$ kümesine eşittir. Birinci durumda $b = a$ olur. İkinci durumda $a \in \{b\}$ olur, yani $a = b$ olur.
3. Hayır. $p = (a, b)$ ikilisi için $\bigcap p = \{a\}$ kümesi boş değildir. Burada $\bigcap \{\{0\}, \{1\}\} = \{0\} \cap \{1\} = \emptyset$ olur.
:::

::: answer chk:zrel-relations
1. $\{0, 1\} \times \{1\} = \{(0, 1), (1, 1)\} = \{\{\{0\}, \{0, 1\}\}, \{\{1\}\}\}$.
2. $R = \{\{\{0\}, \{0, 1\}\}, \{\{1\}\}\}$ olduğundan $\bigcup R = \{\{0\}, \{0, 1\}, \{1\}\}$ ve $\bigcup \bigcup R = \{0, 1\}$ olur. Ayrıca $\operatorname{dom} R = \{0, 1\}$ ve $R^{-1} = \{(1, 0), (1, 1)\}$ olur.
3. $\operatorname{dom} R \times \operatorname{ran} R$ içinde. @prop:zrel-product-set gereğince bu bir kümedir, çünkü $\operatorname{dom} R$ ve $\operatorname{ran} R$, ayırma ile $\bigcup \bigcup R$ içinden ayrılır.
:::

::: answer chk:zrel-functions
1. Birinci küme bir fonksiyon değildir, çünkü $0$ için $1$ ve $0$ olmak üzere iki değer vardır. İkinci küme, $\{0, 1\}$ kümesinden $1$'i içeren herhangi bir kümeye giden bir fonksiyondur. Değeri $1$ olan sabit fonksiyondur.
2. $3^2 = 9$ fonksiyon vardır. Bunlardan ikisi $\{(0, 0), (1, 0)\}$ ve $\{(0, 2), (1, 1)\}$ fonksiyonlarıdır.
3. Çarpım, $\{0, 1\}$ üzerinde $f(0) = 0$ ve $f(1) \in \{0, 1\}$ olan $f$ fonksiyonlarının kümesidir. Bu küme $\{\{(0, 0), (1, 0)\}, \{(0, 0), (1, 1)\}\}$ kümesidir.
:::

::: answer chk:zrel-von-neumann
1. $3 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$. Üç eleman birbirinden farklıdır, çünkü sırasıyla $0$, $1$ ve $2$ elemanı vardır.
2. Küme geçişkendir. $\{\emptyset\}$ elemanının $\emptyset$ elemanı vardır ve $\{\{\emptyset\}\}$ elemanının $\{\emptyset\}$ elemanı vardır, ikisi de kümenin içindedir. Ama bir doğal sayı değildir. Elemanı $\{\{\emptyset\}\} = \{1\}$, $0$ değildir ve $0$'ı içermez. @chk:zrel-recursion içindeki birinci soru gereğince $\{1\}$ bir doğal sayı değildir. Oysa bir doğal sayının her elemanı bir doğal sayıdır (@exr:zrel-transitive-subsets).
3. $\bigcup S(n) = \bigcup (n \cup \{n\}) = \bigcup n \cup n$. $n$ geçişken olduğundan $\bigcup n \subseteq n$ olur, yani $\bigcup S(n) = n$.
:::

::: answer chk:zrel-recursion
1. $A = \{n \in \omega : n = 0 \text{ veya } 0 \in n\}$ olsun. O zaman $0 \in A$ olur. $n \in A$ olsun. $n = 0$ ise $0 \in \{n\} \subseteq S(n)$ olur. $0 \in n$ ise $0 \in n \subseteq S(n)$ olur. Yani $S(n) \in A$ ve @thm:zrel-omega-induction gereğince $A = \omega$ olur.
2. Değerler $f(0) = 0$, $f(1) = 2$ ve $f(2) = 4$ olur. Yani $f_0 = \{(0, 0)\}$, $f_1 = \{(0, 0), (1, 2)\}$ ve $f_2 = \{(0, 0), (1, 2), (2, 4)\}$.
3. $s$'nin birebir olduğunun ispatında. $m \in n$ ve $n \in m$ önermelerinden $m \in m$ sonucuna varır: $m$ geçişken olduğundan $n \in m$ için $n \subseteq m$ olur, böylece $m \in n \subseteq m$ olur.
:::

::: answer chk:zrel-arithmetic
1. Önce $0 + 2 = 0 + S(1) = S(0 + 1) = S(S(0 + 0)) = S(S(0)) = 2$. Sonra
$$ 2 \cdot 2 = 2 \cdot S(1) = 2 \cdot 1 + 2 = 2 \cdot S(0) + 2 = (2 \cdot 0 + 2) + 2 = (0 + 2) + 2 = 2 + 2 = 4 , $$
burada $2 + 2 = 4$ eşitliği @ex:zrel-two-plus-two örneğinden gelir.
2. $2 < 4$ olduğundan $2 \in 4$ olur. $4 < 2$ yanlış olduğundan $4 \notin 2$ olur.
3. Temel aksiyomu, $y \cap X = \emptyset$ olan bir $y \in X$ elemanı verir. Burada $2 \cap X = \emptyset$, $3 \cap X = \{2\}$ ve $5 \cap X = \{2, 3\}$ olur. Yani $y = 2$ olur, bu da $X$'in en küçük elemanıdır.
:::

::: answer chk:zrel-number-sets
1. $0$ tam sayısı $[(0, 0)] = \{(a, a) : a \in \omega\}$ sınıfıdır. Elemanlarından üçü $(0, 0)$, $(1, 1)$ ve $(2, 2)$ ikilileridir.
2. $\mathcal{P}(\mathbb{Q})$ için kuvvet kümesi aksiyomu, içindeki kesimler için ayırma aksiyomu.
3. $C = \{q \in \mathbb{Q} : q < 1\}$ olsun. O zaman $0 \in C$ ve $1 \notin C$ olur, yani $C \ne \emptyset$ ve $C \ne \mathbb{Q}$ olur. $q < 1$ ve $r < q$ ise $r < 1$ olur. $q \in C$ ise $q < \frac{q + 1}{2} < 1$ olur, yani $C$'nin en büyük elemanı yoktur.
:::

::: answer chk:zrel-lean
1. `example (A B a b : ZFSet) : ZFSet.pair a b ∈ ZFSet.prod A B ↔ a ∈ A ∧ b ∈ B := ZFSet.pair_mem_prod`.
2. Ayırma. `ZFSet.sep`, fonksiyonları $\mathcal{P}(A \times B)$ içinden ayırır.
3. `Ordinal.toZFSet 2`, `{∅, {∅}}` kümesidir, yani $2 = \{0, 1\}$ kümesidir.
:::

## Alıştırmalar

::: solution exr:zrel-pairs-small
1. $(0, 0) = \{\{0\}\} = \{1\}$, tek bir elemanı vardır. $(0, 1) = \{\{0\}, \{0, 1\}\} = \{1, 2\}$, iki elemanı vardır. $(1, 0) = \{\{1\}, \{1, 0\}\} = \{\{1\}, 2\}$, iki elemanı vardır.
2. $(1, 2) = \{\{1\}, \{1, 2\}\}$ ve $(2, 1) = \{\{2\}, \{1, 2\}\}$. Her birinin iki elemanı vardır.
3. $\{0\} = 1$ olduğundan $(\{0\}, 0)$ ikilisi $(1, 0) = \{\{1\}, 2\}$ olur.
:::

::: solution exr:zrel-three-four
$3 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ ve $4 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}, \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}\}$.

$\bigcup 4 = 0 \cup 1 \cup 2 \cup 3 = 3$, $3 \cap 4 = 3$ ve $4 \setminus 3 = \{3\}$. Ayrıca $3 \in 4$ ve $3 \subseteq 4$. Ama $4 \not\subseteq 3$, çünkü $3 \in 4$ ve $3 \notin 3$.
:::

::: solution exr:zrel-which-transitive
1. Geçişken değil: $\emptyset \in \{\emptyset\}$ ve $\{\emptyset\}$ bir elemandır, ama $\emptyset$ bir eleman değildir.
2. Geçişken, @chk:zrel-von-neumann içindeki gibi.
3. Geçişken değil: $\{\emptyset\} \in \{\{\emptyset\}\}$, ama $\{\emptyset\}$ bir eleman değildir.
4. Geçişken değil: $1 \in 2$, ama $1 \notin \{0, 2\}$.
5. $\mathcal{P}(2) = \{0, 1, \{1\}, 2\}$. Elemanlarının elemanları $0$ ve $1$'dir ve ikisi de $\mathcal{P}(2)$ içindedir. Yani geçişkendir. @exr:zrel-transitive-union bunu genel olarak verir.
:::

::: solution exr:zrel-small-relation
$\operatorname{dom} R = \{0, 1, 2\}$, $\operatorname{ran} R = \{1, 2\}$ ve $R^{-1} = \{(1, 0), (2, 1), (2, 2)\}$.

$R \circ R$ için $R$'nin iki adımını izleyin: $0 \to 1 \to 2$, $1 \to 2 \to 2$ ve $2 \to 2 \to 2$. Yani $R \circ R = \{(0, 2), (1, 2), (2, 2)\}$. Ayrıca $R[\{0, 1\}] = \{1, 2\}$ ve $R \restriction \{0\} = \{(0, 1)\}$.

$R$, $A$ kümesinden $A$ kümesine bir fonksiyondur, çünkü $0$, $1$, $2$ elemanlarının her biri tek bir ikilinin ilk koordinatıdır. $R^{-1}$ fonksiyon değildir: $0$ tanım kümesinde değildir ve $2$ için $1$ ve $2$ olmak üzere iki değer vardır.
:::

::: solution exr:zrel-pair-coordinates
1. $a = b$ ise $p = \{\{a\}\}$ ve $\bigcap p = \{a\}$ olur. $a \ne b$ ise $\bigcap p = \{a\} \cap \{a, b\} = \{a\}$ olur.
2. $\bigcup p = \{a\} \cup \{a, b\} = \{a, b\}$. Bu küme ancak ve ancak $a = b$ ise tek elemanlıdır. İki elemanı varsa $\bigcup p \setminus \bigcap p = \{a, b\} \setminus \{a\} = \{b\}$ olur.

Şimdi $p = (a, b) = (c, d)$ olsun. Madde 1 gereğince $\{a\} = \bigcap p = \{c\}$, yani $a = c$ olur. $\bigcup p$ kümesinin tek bir elemanı varsa madde 2 gereğince $b = a$ ve $d = c$ olur, yani $b = d$ olur. İki elemanı varsa $b$ ve $d$ ikisi de $\bigcup p \setminus \bigcap p$ kümesinin tek elemanıdır, yani $b = d$ olur.
:::

::: solution exr:zrel-other-pair
$\{a, \{a, b\}\} = \{c, \{c, d\}\}$ olsun.

Önce $a = c$ olduğunu gösterelim. $a \ne c$ ise $a \in \{c, \{c, d\}\}$ olduğundan $a = \{c, d\}$ olur ve $c \in \{a, \{a, b\}\}$ olduğundan $c = \{a, b\}$ olur. O zaman $c \in a$ ve $a \in c$ olur. @thm:zfc-no-self-member gereğince bu döngü yasaktır.

Yani $a = c$ ve $\{a, \{a, b\}\} = \{a, \{a, d\}\}$ olur. Sol tarafın $\{a, b\}$ elemanı $a$ ya da $\{a, d\}$ kümesine eşittir. $\{a, b\} = a$ ise $a \in a$ olur ve bu yasaktır. Yani $\{a, b\} = \{a, d\}$ olur. $b = a$ ise $\{a\} = \{a, d\}$ ve $d = a = b$ olur. $b \ne a$ ise $b \in \{a, d\}$ olduğundan $b = d$ olur.
:::

::: solution exr:zrel-union-pair
1. $\bigcup p = \{a, b\}$ ve $\bigcup \bigcup p = a \cup b$. @exr:zrel-pair-coordinates gereğince $\bigcap p = \{a\}$ olur, yani $\bigcap \bigcap p = a$ olur.
2. $\bigcup \bigcap p = \bigcup \{a\} = a$. $a \ne b$ ise $\bigcup p \setminus \bigcap p = \{b\}$ olur, yani $b = \bigcup (\bigcup p \setminus \bigcap p)$ olur.
3. $(x, y) \in R$ olsun. O zaman $\{x, y\} \in (x, y) \in R$ olur, yani $\{x, y\} \in \bigcup R$ ve $x, y \in \bigcup \bigcup R$ olur. Tersine, $z \in w \in p \in R$ olsun. O zaman bir $x$ ve $y$ için $p = (x, y)$ olur ve $w$, $\{x\}$ ya da $\{x, y\}$ kümesidir. Yani $z = x \in \operatorname{dom} R$ ya da $z = y \in \operatorname{ran} R$ olur.
:::

::: solution exr:zrel-transitive-union
$x$ kümesi, $z \in y \in x$ iken $z \in x$ oluyorsa geçişkendir. Bu, $\bigcup x$ kümesinin her elemanının $x$ içinde olduğunu söyler, yani $\bigcup x \subseteq x$ koşuludur. Aynı zamanda her $y \in x$ için $y$'nin $x$'in bir alt kümesi olduğunu söyler, yani $x \subseteq \mathcal{P}(x)$ koşuludur.

$x$ geçişken olsun. $S(x) = x \cup \{x\}$ kümesinin bir $y$ elemanı $x$ içindedir ya da $x$'e eşittir. Birinci durumda $y \subseteq x \subseteq S(x)$ olur, ikinci durumda $y = x \subseteq S(x)$ olur. Yani $S(x)$ geçişkendir. Sonra $y \in \mathcal{P}(x)$ ve $z \in y$ olsun. O zaman $z \in x$ olur, $x$ geçişken olduğundan $z \subseteq x$ olur ve $z \in \mathcal{P}(x)$ olur. Yani $\mathcal{P}(x)$ geçişkendir.

$T = \{n \in \omega : n \text{ geçişkendir}\}$ kümesi $0 = \emptyset$ elemanını içerir ve $n$'yi içeriyorsa $S(n)$'yi de içerir. Yani @thm:zrel-omega-induction gereğince $T = \omega$ olur.
:::

::: solution exr:zrel-no-self-member-nat
$A = \{n \in \omega : n \notin n\}$ olsun. O zaman $0 \in A$ olur, çünkü $0 = \emptyset$ kümesinin elemanı yoktur. $n \in A$ olsun ve $S(n) \in S(n) = n \cup \{n\}$ olduğunu varsayalım. O zaman $S(n) = n$ ya da $S(n) \in n$ olur. $S(n) = n$ ise $n \in S(n) = n$ olur. $S(n) \in n$ ise $n$ geçişken olduğundan $S(n) \subseteq n$ olur ve $n \in S(n)$ olduğundan $n \in n$ olur. İki durum da $n \in A$ ile çelişir. Yani $S(n) \in A$ ve $A = \omega$ olur.

Her doğal sayının geçişken olduğunun ispatı, @exr:zrel-transitive-union içindeki adımla yapılan bir tümevarımdır. Temel aksiyomunu kullanmaz.
:::

::: solution exr:zrel-codes
1. $0$'dan $4$'e kadar olan sayıların kodları $0$, $1$, $3$, $11$ ve $2059$'dur. $5$'in kodu $2059 + 2^{2059}$'dur. $2059 \log_{10} 2 \approx 619.8$ olduğundan $620$ ondalık basamağı vardır.
2. $a \ne b$ ise $(a, b)$ ikilisinin kodu $2^{2^{c(a)}} + 2^{2^{c(a)} + 2^{c(b)}}$ ve $(a, a)$ ikilisinin kodu $2^{2^{c(a)}}$'dır. Yani kodlar şöyledir: $(0, 0)$: $2^1 = 2$; $(0, 1)$: $2^1 + 2^3 = 10$; $(1, 0)$: $2^2 + 2^3 = 12$; $(1, 1)$: $2^2 = 4$; $(0, 2)$: $2^1 + 2^9 = 514$.
3. $c(2) = 3$ ve $c(3) = 11$. Yani $\{2\}$ kümesinin kodu $2^3 = 8$ ve $\{2, 3\}$ kümesinin kodu $2^3 + 2^{11} = 2056$ olur. İkilinin kodu $2^8 + 2^{2056}$ olur. $2056 \log_{10} 2 \approx 618.9$ olduğundan $619$ ondalık basamağı vardır.
:::

::: solution exr:zrel-recursion-proof
1. $k = 0$ için tanım kümesi $S(0) = \{0\}$ olur ve tek yaklaşım $f_0 = \{(0, a)\}$ olur. Şimdi $f_k$, tanım kümesi $S(k)$ olan tek yaklaşım olsun ve $h = f_k \cup \{(S(k), g(f_k(k)))\}$ olsun. $S(k) \notin S(k)$ olduğundan $h$, tanım kümesi $S(S(k))$ olan bir fonksiyondur. $h$, $f_k$ ile uyuştuğu $j \in k$ noktalarında ve tanımı gereği $j = k$ noktasında kuralı sağlar. Yani $h$ bir yaklaşımdır. Tanım kümesi $S(S(k))$ olan başka bir $h'$ yaklaşımı varsa $h' \restriction S(k)$, tanım kümesi $S(k)$ olan bir yaklaşımdır. Yani $h' \restriction S(k) = f_k$ olur ve $h'(S(k)) = g(h'(k)) = g(f_k(k))$ olur. Yani $h' = h$ olur.
2. $h$ ve $h'$ yaklaşımlarının tanım kümeleri $j \le k$ için $S(j)$ ve $S(k)$ olsun. O zaman @prop:zrel-order-membership gereğince $S(j) \subseteq S(k)$ olur. $h' \restriction S(j)$ kısıtlaması tanım kümesi $S(j)$ olan bir yaklaşımdır, yani madde 1 gereğince $h$'ye eşittir. Yani $h \subseteq h'$ olur.
3. Her yaklaşım $\omega \times X$ kümesinin bir alt kümesidir, bu yüzden ayırma $H = \{h \in \mathcal{P}(\omega \times X) : h \text{ bir yaklaşımdır}\}$ kümesini verir. $f = \bigcup H$ olsun. $(n, y)$ ve $(n, y')$ elemanları $f$ içindeyse bunlar iki yaklaşımdan gelir ve bu yaklaşımlar madde 2 gereğince $n$ noktasında uyuşur. Yani $f$ bir fonksiyondur. $n$, $f_n$'nin tanım kümesinde olduğundan $f$'nin tanım kümesi $\omega$'dır. Kurallar sağlanır: $f(0) = f_0(0) = a$ ve $f(S(n)) = f_{S(n)}(S(n)) = g(f_{S(n)}(n)) = g(f(n))$. $f'$ de iki kuralı sağlıyorsa $\{n \in \omega : f(n) = f'(n)\}$ kümesi tümevarımsaldır, yani $f' = f$ olur.
:::

::: solution exr:zrel-subset-member
$m \subsetneq n$ olsun. Sıralama tam olduğundan $m < n$, $m = n$ ya da $n < m$ olur. $m = n$ durumu dışarıda kalır. $n < m$ ise @prop:zrel-order-membership gereğince $n \in m$ olur, yani $n \in m \subseteq n$ ve $n \in n$ olur. Bu, @thm:zfc-no-self-member ile çelişir. Yani $m < n$ olur ve @prop:zrel-order-membership gereğince $m \in n$ olur.
:::

::: solution exr:zrel-transitive-subsets
1. $m \in n \in \omega$ olsun. $\omega$ geçişken olduğundan (@prop:zrel-nat-transitive) $m \in \omega$ olur.
2. $X \ne \omega$ olsun. O zaman $\omega \setminus X$ boş değildir ve @prop:zrel-omega-well-ordered gereğince en küçük bir $n$ elemanı vardır. $m \in n$ ise $m < n$ olur, yani $n$'nin seçiminden dolayı $m \in X$ olur. Yani $n \subseteq X$ olur. Şimdi $m \in X$ olsun. O zaman $n \notin X$ olduğundan $m \ne n$ olur. $n < m$ ise $X$ geçişken olduğundan $n \in m \subseteq X$ olur ve $n \in X$ yanlıştır. Yani $m < n$ ve $m \in n$ olur. Yani $X \subseteq n$ ve $X = n$ olur.
3. Her $n$ doğal sayısı geçişkendir ve $\omega$ geçişken olduğundan $n \subseteq \omega$ olur. Ayrıca $n \in \omega$ ve $n \notin n$ olduğundan $n \ne \omega$ olur. Tersine, madde 2, $x \subseteq \omega$, $x \ne \omega$ olan geçişken bir $x$ kümesinin $\omega$ içinde olduğunu gösterir.
:::

::: solution exr:zrel-finite-sequences
1. $n \in \omega$ olmak üzere $f \colon n \to \omega$ olsun. O zaman $n \subseteq \omega$ olur, yani $f \subseteq n \times \omega \subseteq \omega \times \omega$ olur. “$f$, bir $n \in \omega$ kümesinden $\omega$ kümesine bir fonksiyondur” ifadesi $\omega$ parametreli bir formüldür. Yani ayırma $\omega^{<\omega} = \{f \in \mathcal{P}(\omega \times \omega) : \exists n \in \omega \; f, n \text{ kümesinden } \omega \text{ kümesine bir fonksiyondur}\}$ kümesini verir.
2. Her $n \in \omega$ için @prop:zrel-functions-set gereğince tek bir $y = \omega^n$ kümesi vardır. Değiştirme $\{\omega^n : n \in \omega\}$ kümesini verir ve birleşim $\omega^{<\omega} = \bigcup \{\omega^n : n \in \omega\}$ kümesini verir.
3. Tanım kümesi $n$, $2$ kümesinin bir alt kümesidir, yani $n$ sayısı $0$, $1$ ya da $2$ olur ve değerler $2$ içindedir. Yedi dizi vardır: $\emptyset$; $\{(0, 0)\}$ ve $\{(0, 1)\}$; ve $i, j \in 2$ için dört seçimin her biri için $\{(0, i), (1, j)\}$.
:::

::: solution exr:zrel-kuratowski-order
1. $\mathcal{M}$'nin hiçbir elemanı $x$'i hem içerip hem içermiyor olamaz, yani $x < x$ yanlıştır. Farklı $x$ ve $y$ elemanları (b) ile karşılaştırılabilir. Geçişkenlik için $x < y$ olsun, bunu $y \in Y$ ve $x \notin Y$ olan bir $Y$ elemanı sağlasın; $y < z$ olsun, bunu da $z \in Z$ ve $y \notin Z$ olan bir $Z$ elemanı sağlasın. (a) gereğince $Y \subseteq Z$ ya da $Z \subseteq Y$ olur. Birinci durum imkânsızdır, çünkü $y \in Y \setminus Z$. Yani $Z \subseteq Y$ olur. O zaman $x \notin Z$ ve $z \in Z$ olur, yani $x < z$ olur.
2. $F_x = \{y \in M : x \le y\}$ olsun. $x \le x'$ ise $F_{x'} \subseteq F_x$ olur, yani herhangi iki son dilim karşılaştırılabilirdir, bu da (a)'dır. $x < y$ ise $F_y$, $y$'yi içerir ve $x$'i içermez, bu da (b)'yi verir ve yeni sıralamada $x < y$ olduğunu gösterir. Tersine, $F_z$, $y$'yi içersin ve $x$'i içermesin. O zaman $z \le y$ olur ve $z \le x$ yanlıştır, sıralama tam olduğundan $x < z$ olur. Yani $x < z \le y$ olur.
3. $\{\{a, b\}, \{a\}\} = \{\{a\}, \{a, b\}\} = (a, b)$. $a < b$ iken başlangıç dilimleri $\{y : y \le a\} = \{a\}$ ve $\{y : y \le b\} = \{a, b\}$ olur.
:::

::: solution exr:zrel-dedekind-chains
1. @thm:zrel-omega-peano gereğince $s$ birebirdir ve $0 \notin s[\omega]$ olur. $0$'ı içeren bir zincir, $0 \in K$ ve $s[K] \subseteq K$ olan bir $K \subseteq \omega$ kümesidir, bu da $\omega$'nın tümevarımsal bir alt kümesidir. @def:zrel-omega gereğince her tümevarımsal küme $\omega$'yı içerir, yani $K = \omega$ olur. Yani $\{0\}$ kümesinin zinciri $\omega$'dır. $\omega$ tanımı bütün tümevarımsal kümelerin kesişimini alır, Dedekind ise verilen tek bir küme içindeki zincirlerin kesişimini alır.
2. $\varphi \colon S \to S$ birebir olsun ve $e \in S \setminus \varphi[S]$ olsun. $N$, $S$ içinde $\{e\}$ kümesinin zinciri olsun. Zincirlerin kesişimi bir zincirdir, yani $\varphi[N] \subseteq N$ olur ve $\varphi$'nin $N$ üzerindeki kısıtlaması birebirdir ve $e \notin \varphi[N]$ olur. $e \in K$ olan bir $K \subseteq N$ zinciri $S$ içinde de bir zincirdir, yani $N \subseteq K$ olur. Yani $N$, $N$ içinde de $\{e\}$ kümesinin zinciridir ve $N$ bir Dedekind sistemidir. Tersine, $\varphi$ ve $e$ ile $N \subseteq S$ bir Dedekind sistemi olsun. $\psi$, $N$ üzerinde $\varphi$ olsun ve $S \setminus N$ üzerinde birim fonksiyon olsun. O zaman $\psi$ birebirdir ve $e \notin \psi[S]$ olur. Yani $S$ Dedekind sonsuzdur.
3. ZF içinde bütün kümelerin kümesi yoktur (@thm:zfc-no-universal-set) ve “bir düşünce nesnesi olabilir” ifadesi $\in$ ve $=$ ile yazılmış bir formül değildir. Argümanın yerini sonsuzluk aksiyomu alır. Bu aksiyom tümevarımsal bir kümenin var olduğunu söyler.
:::
