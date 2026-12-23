---
title: "Engel teoremi"
source: content/A9-lie-algebras/03-nilpotent-solvable/04-nsol-engel.md
source_hash: "d213cf7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V \ne 0$ üzerindeki nilpotent bir $x$ operatörü tek başına, sıfırdan farklı bir vektörü sıfırlar. $m$ en küçük olmak üzere $x^m = 0$ ise $x^{m-1} u \ne 0$ olan bir $u$ seçin; o zaman $v = x^{m-1} u$ için $xv = 0$ olur. İki nilpotent operatör ortak bir vektörü sıfırlamak zorunda değildir: $\mathfrak{gl}_2$'deki $E_{12}$ ve $E_{21}$'den birincisi yalnızca $e_1$'i, ikincisi yalnızca $e_2$'yi sıfırlar. Ama bunların $E_{11} - E_{22}$ parantezi nilpotent değildir, dolayısıyla nilpotent operatörlerden oluşan bir Lie cebirinin içinde bulunmazlar. Bulunduklarında, her cisim üzerinde ortak bir vektör vardır.

::: theorem thm:nsol-engel-common (Nilpotent operatörlerin sıfırladığı ortak bir vektör)
$V \ne 0$, bir $k$ cismi üzerinde sonlu boyutlu bir vektör uzayı, $L$ de $\mathfrak{gl}(V)$'nin, bütün elemanları nilpotent operatörler olan bir alt cebiri olsun. O zaman $V$'de öyle bir $v \ne 0$ vektörü vardır ki her $x \in L$ için $xv = 0$ olur.
:::

::: lean thm:nsol-engel-common
:::

İspat $\dim L$ üzerinden tümevarımla ilerler. Ana adımı, $L$'de koboyutu $1$ olan bir ideali, maksimal bir alt cebir olarak bulur (@fig:nsol-engel-induction).

::: proof
$\dim L \le 1$ ise $L = 0$'dır ya da $x$ nilpotent olmak üzere $L = k x$'tir ve yukarıdaki gözlem $v$'yi verir. $\dim L \ge 2$ olsun ve teorem bütün daha küçük boyutlar ve bütün $V$ uzayları için geçerli olsun.

Adım 1. Boyutu en büyük olan bir $K \ne L$ alt cebiri seçin; $K = 0$ bir adaydır, dolayısıyla $K$ vardır. $a \in K$ için $\operatorname{ad} a$ dönüşümü $K$'yi $K$'nin içine gönderir, dolayısıyla $L/K$ bölüm uzayı üzerinde $\overline{\operatorname{ad} a}(y + K) = [a, y] + K$ ile etki eder. @lem:nsol-ad-of-nilpotent gereğince $\operatorname{ad} a$, $L$ üzerinde nilpotenttir, dolayısıyla $\overline{\operatorname{ad} a}$, $L/K$ üzerinde nilpotenttir. $\overline{\operatorname{ad} a}$ dönüşümleri $\mathfrak{gl}(L/K)$'nin bir alt cebirini oluşturur; bu alt cebir $K$'nin bir homomorfizma altındaki görüntüsüdür ve boyutu en çok $\dim K < \dim L$'dir. $L/K \ne 0$ olduğundan tümevarım, $y \notin K$ olan ve her $a \in K$ için $[a, y] \in K$ koşulunu sağlayan bir $y \in L$ verir.

Adım 2. $K + k y$ uzayı bir alt cebirdir, çünkü $[a + sy, b + ty] = [a, b] + t[a, y] - s[b, y] \in K$'dir. $K$'den büyüktür, dolayısıyla $K$'nin seçimi gereğince $L$'dir. Böylece $L = K + k y$ olur ve $[y, K] \subseteq K$ olduğundan $K$, $L$'nin koboyutu $1$ olan bir idealidir.

Adım 3. $K$ için tümevarım gereğince $W = \{w \in V : aw = 0 \text{ şu elemanların her biri için: } a \in K\}$ uzayı $0$ değildir. $w \in W$ ve $a \in K$ için

$$
a(yw) = y(aw) + [a, y]w = 0 + 0 = 0,
$$

olur, çünkü $[a, y] \in K$'dir. Demek ki $y$, $W$'yi $W$'nin içine götürür. $y$ operatörü $W$ üzerinde nilpotenttir, dolayısıyla yukarıdaki gözlem gereğince $W$'deki bir $v \ne 0$ vektörünü sıfırlar. O zaman $v$'yi $K$ de $y$ de sıfırlar, dolayısıyla $K + k y = L$ de sıfırlar.
:::

::: figure fig:nsol-engel-induction {fig=a9-nsol-engel-induction width=0.9}
İspatın üç adımı. Solda: $L$'nin içinde, maksimal bir $K$ alt cebiri ve $K$'nin dışında, $[K, y] \subseteq K$ olan bir $y$ elemanı. Sağda: $V$'nin içinde, $K$'nin sıfırladığı ve $y$'nin kendi içine götürdüğü $W$ uzayı ve $W$'nin $y$ tarafından sıfırlanan $v$ vektörü.
:::

::: example ex:nsol-engel-n3 (İspatın $\mathfrak{n}_3$ üzerinde çalıştırılması)
$V = k^3$ üzerinde etki eden $L = \mathfrak{n}_3$'ü alın. $E_{23}$ ve $E_{13}$'ün gerdiği $K$, $2$ boyutlu bir alt cebirdir, dolayısıyla maksimaldir. Bir idealdir, çünkü $[E_{12}, E_{23}] = E_{13}$ ve $[E_{12}, E_{13}] = 0$'dır. Bir $w = (w_1, w_2, w_3)$ vektörü için $E_{23} w = w_3 e_2$ ve $E_{13} w = w_3 e_1$'dir. Demek ki $W$, $e_1$ ve $e_2$'nin gerdiği $w_3 = 0$ düzlemidir. $y = E_{12}$ elemanı, $e_1 \mapsto 0$ ve $e_2 \mapsto e_1$ ile, $W$'yi $W$'nin içine götürür. $W$'deki çekirdeği $k e_1$'dir. Demek ki $v = e_1$'i bütün $\mathfrak{n}_3$ sıfırlar.
:::

::: corollary cor:nsol-strict-triangular (Nilpotent operatörlerin aşağı indirdiği bir bayrak) {lean="none: the flag form of Engel's theorem; Mathlib states nilpotency, not a flag of subspaces"}
$V$'nin boyutu $n \ge 1$ olsun ve $L \subseteq \mathfrak{gl}(V)$, @thm:nsol-engel-common teoremindeki gibi olsun. O zaman, öyle bir $0 = V_0 \subset V_1 \subset \dots \subset V_n = V$ bayrağı (A2, @def:inv-flag) vardır ki her $x \in L$ ve her $i \ge 1$ için $x V_i \subseteq V_{i-1}$ olur. $V_i = \operatorname{span}(v_1, \dots, v_i)$ olan bir $v_1, \dots, v_n$ tabanında $L$'nin her elemanının matrisi kesin üst üçgendir. Özel olarak $L$ nilpotent bir Lie cebiridir.
:::

::: proof
$n$ üzerinden tümevarım yaparız. Teorem, $L$'nin sıfırladığı bir $v_1 \ne 0$ verir ve $V_1 = k v_1$ alırız. $n = 1$ ise ispat biter. Değilse her $x \in L$, $V/V_1$ üzerinde bir $\bar{x}$ indükler ve $\bar{x}$ nilpotenttir. $\bar{x}$ dönüşümleri $\mathfrak{gl}(V/V_1)$'in bir alt cebirini, yani $L$'nin bir homomorfizma altındaki görüntüsünü oluşturur. Tümevarımla $V/V_1$'in, $\bar{x} \bar{V}_i \subseteq \bar{V}_{i-1}$ olan bir $\bar{V}_1 \subset \dots \subset \bar{V}_{n-1}$ bayrağı vardır. $V_{i+1}$, $\bar{V}_i$'nin $V$'deki ters görüntüsü olsun. O zaman $\dim V_{i+1} = i + 1$ ve $x V_{i+1} \subseteq V_i$ olur. $V_{i-1}$'in dışında bir $v_i \in V_i$ seçin. $v_1, \dots, v_n$ tabanında $L$'nin her elemanı $\mathfrak{n}_n$'nin içindedir ve o zaman tümevarımla her $i$ için $L^i \subseteq \mathfrak{n}_n^i$ olur. Demek ki @ex:nsol-nilpotent-examples gereğince $L$ nilpotenttir.
:::

@fig:nsol-flag içindeki resim $n = 3$ için bayrağı gösterir.

::: figure fig:nsol-flag {fig=a9-nsol-flag width=0.85}
$\dim V = 3$ için @cor:nsol-strict-triangular sonucundaki $0 = V_0 \subset V_1 \subset V_2 \subset V_3 = V$ bayrağı, iç içe dört kutu olarak çizilmiştir. $L$'nin her elemanı her $V_i$ basamağını, onun altındaki $V_{i-1}$ basamağının içine götürür; bunu üç ok gösterir.
:::

Sıradaki sonuç **Engel teoremi**dir (Engel's theorem).

::: theorem thm:nsol-engel (Engel teoremi)
$L$, bir $k$ cismi üzerinde sonlu boyutlu bir Lie cebiri olsun. O zaman $L$, ancak ve ancak $L$'nin her elemanı ad-nilpotent ise nilpotenttir.
:::

::: proof
$L^n = 0$ ise @sec:nsol-nilpotent kısmındaki gibi bütün $x$ ve $y$ için $(\operatorname{ad} x)^n y \in L^n = 0$ olur. Karşıtı için $\dim L$ üzerinden tümevarım kullanırız. $L = 0$ ise ispatlanacak bir şey yoktur. $L \ne 0$ olsun ve her $\operatorname{ad} x$ nilpotent olsun. $\operatorname{ad} x$ dönüşümleri $\mathfrak{gl}(L)$'nin bir $\operatorname{ad} L$ alt cebirini, yani Bölüm 1'deki $\operatorname{ad}$ homomorfizmasının görüntüsünü oluşturur ve bu alt cebirin elemanları nilpotenttir. $V = L$ ile @thm:nsol-engel-common gereğince $L$'de öyle bir $z \ne 0$ vardır ki her $x$ için $[x, z] = 0$ olur. Demek ki $Z(L) \ne 0$'dır ve $L/Z(L)$'nin boyutu daha küçüktür. $x \in L$ için $L/Z(L)$ üzerindeki $\operatorname{ad}(x + Z(L))$ dönüşümünü $\operatorname{ad} x$ indükler, dolayısıyla bu dönüşüm nilpotenttir. Tümevarımla $L/Z(L)$ nilpotenttir ve @prop:nsol-center önermesinin 2. maddesi gereğince $L$ de nilpotenttir.
:::

::: lean thm:nsol-engel
:::

::: pitfall
Matrislerden oluşan nilpotent bir Lie cebiri nilpotent matrislerden oluşmak zorunda değildir: köşegen matrisler değişmeli, dolayısıyla nilpotent bir Lie cebiri oluşturur ve $I$ nilpotent değildir. Engel teoreminin istediği, her $\operatorname{ad} x$'in nilpotent olmasıdır. Teorem ayrıca bunu bir tabandan değil, her elemandan ister. @sec:nsol-limits kısmı, $\mathfrak{sl}_2$'nin nilpotent matrislerden oluşan bir tabanı olduğunu gösterir, $\mathfrak{sl}_2$ ise nilpotent değildir.
:::

::: check chk:nsol-engel
1. @ex:nsol-engel-n3 örneğinde $E_{12}$ ve $E_{23}$'ün gerdiği uzay $\mathfrak{n}_3$'ün bir alt cebiri midir?
2. $L \subseteq \mathfrak{gl}_2$, nilpotent matrislerden oluşan bir Lie cebiri olsun. $\dim L \le 1$ olduğunu gösterin.
3. $\mathfrak{n}_3$ Heisenberg cebiri nilpotenttir. $x \in \mathfrak{n}_3$ olan her $\operatorname{ad} x$, $(\operatorname{ad} x)^2 = 0$ olmak üzere nilpotent midir?
:::
