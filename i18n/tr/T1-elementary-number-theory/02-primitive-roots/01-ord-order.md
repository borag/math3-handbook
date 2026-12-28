---
title: Tersinir bir elemanın mertebesi
source: content/T1-elementary-number-theory/02-primitive-roots/01-ord-order.md
source_hash: "e9b9fea2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Euler teoremi, her tersinir elemanı 1'e götüren bir üs verir. Tek tek tersinir elemanlar için çoğu zaman daha küçük bir üs de aynı işi görür. 11 modülünde $\varphi(11) = 10$ olduğu hâlde $3^5 \equiv 1$ olur. 12 modülünde ise her $a$ tersinir elemanı için $a^2 \equiv 1$ olur.

::: definition def:ord-order (n modülünde mertebe)
$n \geq 2$ ve $\gcd(a, n) = 1$ olsun. $a^k \equiv 1 \pmod n$ koşulunu sağlayan en küçük $k \geq 1$ tam sayısına $a$'nın $n$ modülündeki **çarpımsal mertebe**si (multiplicative order) denir. Bunu $\operatorname{ord}_n(a)$ ile yazarız ve çoğu zaman kısaca $a$'nın mertebesi deriz.
:::

::: lean def:ord-order
:::

Mertebe vardır, çünkü @prop:euler-theorem gereğince $a^{\varphi(n)} \equiv 1$ olur, yani $k \geq 1$ olan bir üs işe yarar. Yalnızca tersinir elemanların mertebesi vardır: $k \geq 1$ için $a^k \equiv 1$ ise $a \cdot a^{k-1} \equiv 1$ olur, dolayısıyla $a$ tersinir elemandır. 11 modülündeki mertebeler şunlardır:

$$
\begin{array}{c|cccccccccc} a & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 \\ \hline \operatorname{ord}_{11}(a) & 1 & 10 & 5 & 5 & 5 & 10 & 10 & 10 & 5 & 2 \end{array}
$$

Buradaki her mertebe 10'u böler. Bu bir rastlantı değildir ve sıradaki sonuç nedenini söyler.

::: proposition prop:ord-divides (1 veren üsler)
$\gcd(a, n) = 1$ ve $d = \operatorname{ord}_n(a)$ olsun. O zaman ancak ve ancak $d \mid m$ ise $a^m \equiv 1 \pmod n$ olur. Daha genel olarak, ancak ve ancak $i \equiv j \pmod d$ ise $a^i \equiv a^j$ olur. Özel olarak $d$, $\varphi(n)$'yi böler.
:::

::: proof
$m$'yi $d$'ye bölün: $0 \leq r < d$ olmak üzere $m = qd + r$. O zaman $a^m = (a^d)^q a^r \equiv a^r$ olur. $a^m \equiv 1$ ise $a^r \equiv 1$ olur ve $d$, 1 veren en küçük pozitif üs olduğundan $r = 0$ çıkar. Yani $d \mid m$. Tersine, $m = qd$ ise $a^m = (a^d)^q \equiv 1$ olur. İkinci iddia için $i \geq j$ alın ve $a^i \equiv a^j$ denkliğini $a^j$'nin tersiyle çarpın: bu denklik ancak ve ancak $a^{i-j} \equiv 1$ ise, yani $d \mid i - j$ ise sağlanır. Euler teoremi ve birinci iddia $d \mid \varphi(n)$ sonucunu verir.
:::

::: lean prop:ord-divides
:::

Demek ki $1, a, a^2, \dots, a^{d-1}$ kuvvetleri $d$ farklı tersinir elemandır ve bunlardan sonra liste $d$ periyoduyla tekrar eder. Tersinir elemanların saatinde $a$'nın kuvvetleri, @fig:ord-opening içindeki resimde olduğu gibi, $d$ uzunluğunda kapalı bir devir oluşturur. Önerme büyük kuvvetleri de kolaylaştırır. 11 modülünde $5 \mid 1000$ olduğundan $3^{1000} \equiv 1$ olur.

@fig:ord-orders-table içindeki resim, 20'ye kadar bütün modüller için mertebeleri gösterir. Bazı satırlarda $\varphi(n)$'ye eşit bir mertebe görünür, 8, 12, 15, 16 ve 20 satırlarında ise görünmez. Bu örüntüyü @sec:ord-which-n kısmı açıklar.

::: figure fig:ord-orders-table {fig=t1-ord-orders-table width=0.95}
$n = 2, \dots, 20$ için $n$ modülündeki mertebeler. $n$ satırı ile $a$ sütununun kesiştiği hücre $\operatorname{ord}_n(a)$ değerini taşır. $a$ tersinir eleman değilse hücrede bir nokta vardır. Mavi hücrelerin mertebesi $\varphi(n)$'dir. 8, 12, 15, 16 ve 20 satırlarında (turuncu) mavi hücre yoktur.
:::

$a$'nın bir kuvvetini aldığımızda mertebe nasıl değişir? $d$ mertebeli bir tersinir elemanın kuvvetinin mertebesi $d$'yi böler. Kesin değer bir en büyük ortak bölene bağlıdır.

::: proposition prop:ord-order-of-power (Bir kuvvetin mertebesi)
$\gcd(a, n) = 1$, $d = \operatorname{ord}_n(a)$ ve $k \geq 1$ olsun. O zaman
$$
\operatorname{ord}_n(a^k) = \frac{d}{\gcd(k, d)}.
$$
Özel olarak, $a^k$'nin mertebesi ancak ve ancak $\gcd(k, d) = 1$ ise $d$'dir.
:::

::: proof
$g = \gcd(k, d)$ olsun. @prop:ord-divides gereğince ancak ve ancak $d \mid km$ ise $(a^k)^m \equiv 1$ olur. $g$'ye bölün: bu ancak ve ancak $d/g$, $(k/g) m$'yi bölüyorsa sağlanır. $\gcd(d/g, k/g) = 1$ olduğundan, Öklid lemması gereğince bu ancak ve ancak $d/g \mid m$ ise sağlanır. Demek ki bu koşulu sağlayan en küçük $m \geq 1$, $d/g$'dir.
:::

::: lean prop:ord-order-of-power
:::

11 modülünde 2'nin mertebesi 10'dur. Dolayısıyla $4 = 2^2$ için mertebe $10/2 = 5$, $10 \equiv 2^5$ için mertebe $10/5 = 2$ ve $8 = 2^3$ için mertebe 10'dur. Tablo da bunu gösterir. $a, a^2, \dots, a^d$ kuvvetlerinden tam $\varphi(d)$ tanesinin mertebesi $d$'dir, yani olabilecek en büyük değerdir: $d$ ile aralarında asal olan her $k \leq d$ için bir tane.

Çin kalan teoremi altında mertebelerle ilgili iki olgu işimize yarayacak. $\gcd(m, n) = 1$ olsun. O zaman ancak ve ancak $a^e \equiv 1$ denkliği hem $m$ hem $n$ modülünde sağlanıyorsa $a^e \equiv 1 \pmod{mn}$ olur. Böylece @prop:ord-divides gereğince şu eşitlik elde edilir:
$$
\operatorname{ord}_{mn}(a) = \operatorname{lcm}\bigl(\operatorname{ord}_m(a), \operatorname{ord}_n(a)\bigr).
$$
Örneğin 2'nin mertebesi 7 modülünde 3, 11 modülünde 10 olduğundan $\operatorname{ord}_{77}(2) = \operatorname{lcm}(3, 10) = 30$ olur.

::: check chk:ord-order
1. $\operatorname{ord}_{13}(3)$ ve $\operatorname{ord}_{13}(2)$ değerlerini bulun.
2. 2'nin 7 modülündeki mertebesi 3'tür. Hangi $m$ değerleri için $2^m \equiv 1 \pmod 7$ olur? $2^{100} \bmod 7$ değerini bulun.
3. $\operatorname{ord}_n(a) = 12$ ise $a^8$'in mertebesi kaçtır? $a^5$'in mertebesi kaçtır?
:::
