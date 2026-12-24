---
title: Küçük kısmi bölümler
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/08-dcfr-small.md
source_hash: "d31d04be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük bir kısmi bölüm, alışılmadık ölçüde yakın bir kesir demektir. Bazı amaçlar için bunun tersini isteriz. Zaremba, çift katlı integralleri hesaplamak için $\bigl(\frac kq, \{\frac{ka}{q}\}\bigr)$, $0 \leq k < q$, noktaları üzerindeki toplamları inceledi [@zaremba1972]. $a/q$'nun kısmi bölümleri küçükse bu noktalar karede düzgün biçimde yayılır. Bu yüzden, verilen bir $q$ için iyi bir $a$ payına ihtiyacı vardı.

$q \geq 2$ için $z(q)$ şu özellikteki en küçük $b$ sayısı olsun: en sade biçimde yazılmış, $a_n \geq 2$ ve bütün $a_i \leq b$ olan bir $\frac aq = [0; a_1, \dots, a_n]$ kesri vardır. $q = 7$ için $\frac27 = [0; 3, 2]$, $\frac37 = [0; 2, 3]$ ve $\frac57 = [0; 1, 2, 2]$ olur, dolayısıyla $z(7) = 2$'dir. $q = 6$ için yalnızca $\frac16$ ve $\frac56 = [0; 1, 5]$ en sade biçimdedir, dolayısıyla $z(6) = 5$'tir. Daha fazla değer @fig:dcfr-zaremba içindedir.

::: figure fig:dcfr-zaremba {fig=t8-dcfr-zaremba width=1.0}
$2 \leq q \leq 200$ için $z(q)$ sayısı. $5$ değeri yalnızca $q = 6, 54, 150$ için, $4$ değeri ise sekiz $q$ için ortaya çıkar.
:::

Şekildeki $199$ değer arasında $97$ tane iki ve $91$ tane üç vardır. $q = 400$'e kadar hiçbir değer $5$'ten büyük değildir ve başka hiçbir $q$ için $5$ gerekmez. Her $q$ için $z(q) \leq 5$ olduğunu söyleyen sanıya **Zaremba sanısı** (Zaremba's conjecture) denir. 2026-12-24 itibarıyla çözülmemiştir. En iyi genel sonuç, hemen hemen bütün $q$'lar hakkındadır.

::: theorem thm:dcfr-bourgain-kontorovich (Bourgain ve Kontorovich, ispatsız) {lean="none: the proof uses exponential sums, far from Mathlib"}
Öyle bir mutlak $A$ sabiti vardır ki hemen hemen bütün $q$'lar için $z(q) \leq A$ olur. Bu şu demektir: $q \leq X$ ve $z(q) \leq A$ olan $q$'ların sayısının $X$'e bölümü, $X \to \infty$ iken $1$'e yakınsar.
:::

Bu, [@bourgainkontorovich2014] kaynağında ispatlanmıştır. Bu makale $A = 50$ alır, Huang ise $A = 5$'in yeterli olduğunu göstermiştir [@huang2015]. İstisna kümesinin yoğunluğu $0$'dır, ama teorem verilen bir $q$'nun bu kümenin dışında olduğunu söylemez.

## Böyle iki sayının toplamları

$a_0$'dan sonraki kısmi bölümleri en çok $4$ olan sayılar küçük bir küme oluşturur. @cor:dcfr-bounded gereğince bunların hepsi için $k(\xi) > 0$ olur. Hemen hemen bütün gerçek sayılar için kısmi bölümler sınırsızdır; bu cilt bu olguyu Bölüm 11'de ispatlar. Dolayısıyla kümenin uzunluğu $0$'dır. Ama kümenin iki kopyası doğruyu doldurur.

::: theorem thm:dcfr-hall (Hall, ispatsız) {lean="none: Mathlib has no sums of sets of continued fractions"}
$F$, sonsuz sayıda kısmi bölümü olan ve kısmi bölümlerinin hepsi en çok $4$ olan $[0; a_1, a_2, \dots]$ sayılarının kümesi olsun. $\alpha, \beta \in F$ olmak üzere $\alpha + \beta$ toplamları $[\sqrt2 - 1,\ 4\sqrt2 - 4]$ aralığını doldurur. Dolayısıyla her gerçek sayı, bir tam sayı ile $F$'deki iki sayının toplamıdır.
:::

İspat [@hall1947] kaynağındadır. İkinci cümle birinciden çıkar, çünkü aralığın uzunluğu $3\sqrt2 - 3 = 1.24\ldots > 1$'dir. Uç noktalar, $F$'nin en küçük elemanının iki katı ve en büyük elemanının iki katıdır.

::: remark rem:dcfr-hall-ray (Hall ışını)
Hall teoreminin Lagrange spektrumu için bir sonucu vardır: spektrum her $\lambda \geq 6$ sayısını içerir. $a = \lfloor\lambda - (\sqrt2 - 1)\rfloor \geq 5$ alalım. O zaman $\lambda - a$ teoremdeki aralıkta bulunur, dolayısıyla $F$'deki uygun $\alpha = [0; b_1, b_2, \dots]$ ve $\beta = [0; c_1, c_2, \dots]$ sayıları için $\lambda = a + \alpha + \beta$ olur. $\xi$'nin kısmi bölümleri, $n = 1, 2, 3, \dots$ için art arda dizilen $c_n, \dots, c_1, a, b_1, \dots, b_n$ blokları olsun. $a$'nın bulunduğu yerlerde @prop:dcfr-constant içindeki toplamlar $\lambda$'ya yakınsar. Diğer bütün yerlerde bu toplamlar $4 + 1 + 1 = 6$'dan küçüktür. Dolayısıyla $1/k(\xi) = \lambda$ olur. Spektrumun bu parçasına Hall ışını denir ve bu ışın $6$'nın altında başlar [@cusickflahive1989, Bölüm 4].
:::

Bu sonuç ispatsız verilen bir teoreme dayanır ve onu yalnızca @fig:dcfr-spectrum içinde kullanırız.

::: check chk:dcfr-small
1. $z(8)$ ve $z(10)$ değerlerini hesaplayın.
2. $n \geq 3$ olmak üzere $F_n$ Fibonacci sayıları için $z(F_n) \leq 2$ olduğunu gösterin.
3. $F$'nin en küçük ve en büyük elemanını hesaplayın.
:::
