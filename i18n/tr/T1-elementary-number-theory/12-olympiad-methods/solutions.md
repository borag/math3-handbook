---
title: Cevaplar ve çözümler
source: content/T1-elementary-number-theory/12-olympiad-methods/solutions.md
source_hash: "59377dd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:oly-orders
1. 3'ün 7 modülündeki kuvvetleri $3, 2, 6, 4, 5, 1$ olur, bu yüzden mertebe 6'dır ve ancak ve ancak $6 \mid n$ ise $7 \mid 3^n - 1$ olur.
2. $2^7 - 1 = 127$ asaldır ve $127 = 18 \cdot 7 + 1$. Genel olarak, $p \mid 2^7 - 1$ olan bir $p$ asalı için 2'nin mertebesi 7'dir, bu yüzden $7 \mid p - 1$.
3. $p \mid 3^{16} + 1$ ise $3^{16} \equiv -1$ ve $3^{32} \equiv 1$ olur, yani 3'ün mertebesi 32'dir ve $32 \mid p - 1$. Gerçekten de $3^{16} + 1 = 2 \cdot 21\,523\,361$ ve $21\,523\,361 \equiv 1 \pmod{32}$.
:::

::: answer chk:oly-lte
1. $v_7(8^{49} - 1) = v_7(7) + v_7(49) = 3$ ve $v_5(6^{100} - 1) = v_5(5) + v_5(100) = 3$.
2. $v_2(5^{12} - 1) = 2 + 1 + 2 - 1 = 4$ ve $244\,140\,624 = 16 \cdot 15\,258\,789$; ikinci çarpan tek sayıdır.
3. $6^3 - 3^3 = 189 = 3^3 \cdot 7$, yani $v_3 = 3$, ama formül $v_3(3) + v_3(3) = 2$ verirdi. İspatta $a^{n-1-i} b^i \equiv b^{n-1}$ terimlerinin tersinir olması için $p \nmid b$ gerekir.
:::

::: answer chk:oly-vieta
1. $27^2 + 240^2 = 58\,329 = 9 \cdot 6481$ ve $27 \cdot 240 + 1 = 6481$, yani $k = 9$. Atlamalar $(240, 27) \to (3, 27) \to (0, 3)$ verir.
2. $(5, 433, 6466)$ ve $(29, 433, 37\,666)$, çünkü $3 \cdot 5 \cdot 433 - 29 = 6466$ ve $3 \cdot 29 \cdot 433 - 5 = 37\,666$.
3. Bir atlama $z$ yerine $z' = 3xy - z$ koyar ve $\gcd(x, z') = \gcd(x, z)$, $\gcd(y, z') = \gcd(y, z)$ olur. Bu yüzden ikişer ikişer alınan üç en büyük ortak bölen ağaç boyunca değişmez. Bunlar $(1, 1, 1)$ üçlüsünde 1'dir ve @thm:oly-markov-tree gereğince her üçlü ağaçtadır.
:::

::: answer chk:oly-zsigmondy
1. $2^{10} - 1 = 3 \cdot 11 \cdot 31$; burada 3, $2^2 - 1$'i ve 31, $2^5 - 1$'i böler. Yalnızca 11 ilkeldir. $3^4 - 1 = 2^4 \cdot 5$ ve 5 ilkeldir.
2. $a$ tek sayı ise $2 \mid a - 1$. $a$ çift ise $a^n - 1$ tek sayıdır.
3. $5^2 - 3^2 = 16$ ve $2 \mid 5 - 3$. Burada $a + b = 8$, 2'nin bir kuvvetidir.
:::

::: answer chk:oly-moduli
1. 7 modülünde sol taraf $\{0, \pm 1, \pm 2\}$ içindedir, asla 3 olmaz.
2. 8 modülünde kareler 0, 1, 4'tür ve bunlardan üçünün toplamı 8 modülünde 7 etmez.
3. $y = 0$ ise $x = 1$. $y \geq 1$ ise $2^x \equiv 1 \pmod 3$, yani $x = 2t$ ve $(2^t - 1)(2^t + 1) = 3^y$. Farkı 2 olan iki 3 kuvveti 1 ve 3'tür, yani $t = 1$. Cevap $(1, 0)$ ve $(2, 1)$'dir.
:::

## Alıştırmalar

::: solution exr:oly-valuations
$v_3(10^{27} - 1) = v_3(9) + v_3(27) = 5$. $2^{42} - 1 = 8^{14} - 1$ olduğundan $v_7 = v_7(7) + v_7(14) = 2$. Son olarak $v_2(5^{1024} - 1) = v_2(4) + v_2(6) + v_2(1024) - 1 = 2 + 1 + 10 - 1 = 12$.
:::

::: solution exr:oly-power-residues
13 modülünde küpler $0, \pm 1, \pm 5$'tir ve 5 modülünde dördüncü kuvvetler 0 ve 1'dir. Bu yüzden $x^4 + y^4 \in \{0, 1, 2\} \pmod 5$ olur, asla 3 olmaz.
:::

::: solution exr:oly-order-13
3'ün 13 modülündeki mertebesi 3'tür, yani tek sayıdır. $3^n \equiv -1$ ise $3^{2n} \equiv 1$ olur, yani $3 \mid 2n$, $3 \mid n$ ve $3^n \equiv 1 \neq -1$. 2'nin mertebesi 12'dir ve $2^6 = 64 \equiv -1$, bu yüzden ancak ve ancak $n \equiv 6 \pmod{12}$ ise $13 \mid 2^n + 1$ olur.
:::

::: solution exr:oly-markov-descend
$(13, 34, 1325) \to (1, 13, 34) \to (1, 5, 13) \to (1, 2, 5) \to (1, 1, 2) \to (1, 1, 1)$, çünkü $3 \cdot 13 \cdot 34 - 1325 = 1$, $3 \cdot 1 \cdot 13 - 34 = 5$ ve bu böyle sürer.
:::

::: solution exr:oly-2n-3n
Tek sayı olan $n$ için $v_2(3^n - 1) = 1$ olur, bu yüzden yalnızca $n = 1$ koşulu sağlar. Çift $n$ için $v_2(3^n - 1) = 1 + 2 + v_2(n) - 1 = 2 + v_2(n)$. $2 + v_2(n) \geq n$ gerekir; bu $n = 2$ ve $n = 4$ için doğrudur, $n \geq 6$ için sağlanmaz, çünkü $v_2(n) \leq \log_2 n$. Cevap $n = 1, 2, 4$'tür.
:::

::: solution exr:oly-n2n1
$p \mid n^2 + n + 1$ olsun. O zaman $p \mid n^3 - 1$. $p \mid n - 1$ ise $n^2 + n + 1 \equiv 3$, yani $p = 3$. Aksi hâlde $n$'nin $p$ modülündeki mertebesi 3'tür ve $3 \mid p - 1$. $p_1, \dots, p_k \equiv 1 \pmod 3$ asalları verilsin ve $n = 3 p_1 \cdots p_k$ olsun. O zaman $n^2 + n + 1 \equiv 1 \pmod 3$ sayısı 3 ile ve her $p_i$ ile aralarında asaldır, bu yüzden asal çarpanları $\equiv 1 \pmod 3$ olan yeni asallardır.
:::

::: solution exr:oly-n-divides-2n-plus-2
$2^6 + 2 = 66 = 6 \cdot 11$. 66 için $2^{66} + 2$ sayısı, 2 modülünde $0$'dır, 3 modülünde $1 + 2 \equiv 0$'dır ve 11 modülünde $2^{66} = 2^{60} \cdot 2^6 \equiv 64 \equiv -2$'dir. Şimdi $n \mid 2^n + 2$ olan bir $n > 1$ tek sayısı alalım; bu durumda $2^{n-1} \equiv -1 \pmod n$. $s = v_2(n - 1) \geq 1$ olsun. $p \mid n$ olan bir $p$ asalı için 2'nin $p$ modülündeki $d$ mertebesi $2(n - 1)$'i böler ama $n - 1$'i bölmez, yani $v_2(d) = s + 1$. $d \mid p - 1$ olduğundan $p \equiv 1 \pmod{2^{s+1}}$. O zaman böyle asalların çarpımı olan $n$, $\equiv 1 \pmod{2^{s+1}}$ olur; bu da $v_2(n - 1) = s$ ile çelişir.
:::

::: solution exr:oly-2n-plus-1
$n = 1$ için $k = 1$ bulunur. $n \geq 2$ olsun. $2n \neq 6$ ise $2^{2n} - 1$'in bir ilkel asal böleni $p$ vardır. Bu asal $2^n - 1$'i bölmez, yani $p \mid 2^n + 1$ ve $p \equiv 1 \pmod{2n}$, dolayısıyla $p \neq 3$. Bu imkânsızdır. $n = 3$ için $2^3 + 1 = 9 = 3^2$. Cevap $(1, 1)$ ve $(3, 2)$'dir.
:::

::: solution exr:oly-fifth-powers
Üsler 2 ve 5'tir, bu yüzden $10 = 2 \cdot 5$ olan $p = 11$'i deneyin. 11 modülünde beşinci kuvvetler $0, \pm 1$'dir, yani $x^5 - 4 \in \{6, 7, 8\}$. 11 modülünde kareler $0, 1, 3, 4, 5, 9$'dur ve 6, 7, 8'in hiçbiri bunların arasında değildir.
:::

::: solution exr:oly-vieta-fib
Sabit bir $y$ için $x$, $t^2 - 3yt + y^2 + 1 = 0$ denkleminin bir köküdür. Öbür kök $x' = 3y - x = (y^2 + 1)/x$ pozitif bir tam sayıdır. $x > y \geq 2$ ise $x' < y$ olur, çünkü $x' = (y^2 + 1)/x \leq (y^2 + 1)/(y + 1) < y$. Bu yüzden her çözüm $y = 1$ olan bir çözüme iner ve o zaman $x \in \{1, 2\}$. $(1, 1)$'den yukarı doğru atlamalar $(2, 1), (5, 2), (13, 5), (34, 13), \dots$ verir; bunlar $(F_{2j+1}, F_{2j-1})$ ikilileridir. Kökler tam sayı olduğu için diskriminant $9y^2 - 4(y^2 + 1) = 5y^2 - 4$ bir kare olur.
:::

::: solution exr:oly-vieta-k4
İkililer $(2, 0)$, $(8, 2)$, $(30, 8)$, $(112, 30)$, $(418, 112)$, $(1560, 418)$'dir. Bir atlama, $x > y > 0$ olan $(x, y)$'yi $(y, 4y - x)$'e gönderir ve @prop:oly-imo1988 önermesinin ispatı $4y - x < y$ olduğunu gösterir, bu yüzden her ikili, bir bileşeni 0 olan bir ikiliye iner; bu ikili $(2, 0)$ olmalıdır. $(x, y)$'den sonraki ikili $(4x - y, x)$'tir.
:::

::: solution exr:oly-markov-primes
@chk:oly-vieta cevabı gereğince ikişer ikişer alınan en büyük ortak bölenler 1'dir. $p$, $z$'nin tek sayı olan bir asal çarpanı olsun. O zaman $x^2 + y^2 \equiv 0 \pmod p$ ve $p \nmid x$, yani $(y x^{-1})^2 \equiv -1 \pmod p$. Böylece $-1$, $p$ modülünde bir karedir ve $p \equiv 1 \pmod 4$.
:::

::: solution exr:oly-lte-two
$n = 2^s m$ olsun; $s \geq 1$ ve $m$ tek sayı. O zaman
$$
a^n - b^n = (a^m - b^m)(a^m + b^m)(a^{2m} + b^{2m}) \cdots (a^{2^{s-1} m} + b^{2^{s-1} m}) .
$$
Üssün tek sayı olduğu durumdan $v_2(a^m - b^m) = v_2(a - b)$. $a^m + b^m = (a + b)(a^{m-1} - \dots + b^{m-1})$ ve ikinci çarpanda her biri tek sayı olan $m$ terim bulunduğundan $v_2(a^m + b^m) = v_2(a + b)$. Son $s - 1$ çarpanın her biri tek sayı olan iki karenin toplamıdır, yani $2 \pmod 4$ olur ve 1 ekler. Toplam $v_2(a - b) + v_2(a + b) + s - 1$ olur.
:::

::: solution exr:oly-imo1990
@sec:oly-orders kısmı gereğince $n$ tek sayıdır ve en küçük asal çarpanı 3'tür. @thm:oly-lte gereğince $v_3(2^n + 1) = 1 + v_3(n)$ ve bu en az $2 v_3(n)$ olmalıdır, yani $v_3(n) = 1$. $n = 3m$ yazalım, $3 \nmid m$; $m > 1$ ve en küçük asal çarpanı $q \geq 5$ olsun. 2'nin $q$ modülündeki mertebesi $2n$'yi ve $q - 1$'i böler. $\gcd(2n, q - 1)$'in asal çarpanları 2 ve 3'tür, her biri birinci kuvvetten, bu yüzden mertebe 6'yı böler ve $q \mid 2^6 - 1 = 63$. Yani $q = 7$, ama @ex:oly-imo1964 örneği gereğince $2^n \not\equiv -1 \pmod 7$. Dolayısıyla $n = 3$ ve $9 \mid 2^3 + 1$.
:::

::: solution exr:oly-imo2007
$M = 4ab - 1$ olsun. $4ab \equiv 1$ olduğundan $4b(4a^2 - 1) = 4a \cdot 4ab - 4b \equiv 4(a - b) \pmod M$. $\gcd(M, 4b) = 1$ olduğundan $M \mid (4a^2 - 1)^2$ bize $M \mid 16(a - b)^2$ verir, yani $M \mid (a - b)^2$. $(a - b)^2 = k(4ab - 1)$ ve $k \geq 1$ olsun; $a > b$ ve $a + b$ en küçük olan böyle bir ikili seçelim. O zaman $a$, $t^2 - (2b + 4kb)t + b^2 + k = 0$ denkleminin bir köküdür. Öbür kök $a' = (b^2 + k)/a$ pozitif bir tam sayıdır. $k < (a - b)^2 \leq a^2 - b^2$ olduğundan $a' < a$ bulunur. Ayrıca $k > 0$ olduğundan $a' \neq b$. Böylece $\{a', b\}$ daha küçük bir ikilidir; bu bir çelişkidir. Dolayısıyla $k = 0$ ve $a = b$.
:::

::: solution exr:oly-pq
Cevap $(2, 2)$, $(2, 3)$ ve $(3, 2)$'dir. $p = 2$ ve $q$ tek sayı ise $2^q \equiv 2 \pmod q$, yani $q \mid 4 + 2 = 6$ ve $q = 3$. $p = q$ tek sayı ise $p^2 \mid 2^{p+1}$ imkânsızdır. $p \neq q$ tek sayılar olsun. $q$ modülünde $2^p + 2 \equiv 0$, yani $2^{p-1} \equiv -1$. @exr:oly-n-divides-2n-plus-2 alıştırmasındaki gibi, 2'nin $q$ modülündeki mertebesi $v_2(q - 1) > v_2(p - 1)$ olduğunu gösterir. Aynı biçimde $v_2(p - 1) > v_2(q - 1)$ bulunur; bu bir çelişkidir.
:::

::: solution exr:oly-zsigmondy-source
$2^d - 1 = 2^d (1 - 2^{-d})$ yazın. $\sum_{d \mid n} \mu(n/d)\, d = \varphi(n)$ olduğundan
$$
\Phi_n(2) = 2^{\varphi(n)} \prod_{d \mid n} (1 - 2^{-d})^{\mu(n/d)} .
$$
$\mu(n/d) = -1$ olan çarpanlar 1'den büyüktür. Öbürleri birlikte en az $\prod_{d \geq 1} (1 - 2^{-d}) > 0.28$ eder. Bu yüzden $\Phi_n(2) > 0.28 \cdot 2^{\varphi(n)}$. $2^n - 1$'in ilkel asal böleni yoksa @prop:oly-zsigmondy-weak gereğince $\Phi_n(2) \mid P$ olur, yani $2^{\varphi(n)} < 3.6 P$. $\varphi(n) \geq P - 1$ ile bu $P \leq 5$ verir, sonra $\varphi(n) \leq 4$, yani $n \in \{3, 4, 5, 6, 8, 10, 12\}$. $\Phi_n(2)$ değerleri $7, 5, 31, 3, 17, 11, 13$'tür ve yalnızca $\Phi_6(2) = 3$, $P$'yi böler. Zsigmondy'nin makalesi bütün $b$ değerlerini ele alır [@zsigmondy1892].
:::

::: solution exr:oly-markov-source
$\sqrt 2$'ye yakın $p/q$ için $p^2 - 2q^2$ sıfırdan farklı bir tam sayıdır, bu yüzden
$$
\left| \sqrt 2 - \frac pq \right| = \frac{|p^2 - 2q^2|}{q^2 (\sqrt 2 + p/q)} \geq \frac{1}{q^2 (\sqrt 2 + p/q)} .
$$
$q$ büyük ve kesir yakın olduğunda $\sqrt 2 + p/q$, $\sqrt 8 + \epsilon$'dan küçüktür. Sabitler $\sqrt{9 - 4/m^2}$'dir; bunlar $m$ ile büyür ve 3'e yaklaşır.
:::

::: solution exr:oly-booker-source
$x^3 + y^3 = (x + y)(x^2 - xy + y^2) = 33 - z^3$, bu yüzden $d = x + y$, $33 - z^3$'ü böler. $x^2 - xy + y^2 = d^2 - 3xy$ olduğundan $xy = (d^2 - (33 - z^3)/d)/3$ bulunur. Sonra $x$ ve $y$, $t^2 - dt + xy = 0$ denkleminin kökleridir. Arama her $z$ değerini ve her $d$ bölenini dener ve diskriminantın kare olup olmadığına bakar.
:::

::: solution exr:oly-compute-primitive
$n \leq 60$ olan 34 değer için yalnızca bir tane vardır: $n = 2, 3, 4, 5, 7, 8, 9, 10, 12$'den $22$'ye kadar ve $24, 26, 27, 30, 31, 32, 33, 34, 38, 40, 42, 46, 49, 54, 56$. $n = 6$ için hiç yoktur. Tek sayı olan $n$ için $2 \equiv (2^{(n+1)/2})^2$ $p$ modülünde bir karedir, bu yüzden $n$ mertebesi $(p - 1)/2$'yi böler ve $p \equiv 1 \pmod{2n}$. Örneğin $2^{49} - 1$ sayısının yalnızca bir ilkel asal böleni vardır: $4\,432\,676\,798\,593 = 1 + 98 \cdot 45\,231\,395\,904$.
:::
