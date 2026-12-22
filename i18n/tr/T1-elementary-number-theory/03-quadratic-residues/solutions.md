---
title: Çözümler
source: content/T1-elementary-number-theory/03-quadratic-residues/solutions.md
source_hash: "5aec61c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qres-squares
1. 11 modülünde: 1, 3, 4, 5, 9. 19 modülünde: 1, 4, 5, 6, 7, 9, 11, 16, 17.
2. Kalanlar 3'ün çift kuvvetleridir, bu yüzden 9 ve 13 kalan, 3 ve 10 ise kalan olmayandır.
3. $10 = 2 \cdot 5$ bir kalanla bir kalan olmayanın çarpımıdır, bu yüzden kalan olmayandır. $25 = 5^2$ bir kalandır.
:::

::: answer chk:qres-euler
1. 7 modülünde $2^3 = 8 \equiv 1$, $3^3 = 27 \equiv -1$ ve $6^3 = 216 \equiv -1$. Böylece $\left(\frac{6}{7}\right) = -1 = 1 \cdot (-1)$.
2. $\left(\frac{10}{13}\right) = (-1)(-1) = 1$. Gerçekten de $6^2 = 36 \equiv 10$.
3. $\left(\frac{50}{13}\right) = \left(\frac{2}{13}\right)\left(\frac{5}{13}\right)^2 = -1$. $\left(\frac{-36}{17}\right) = \left(\frac{-1}{17}\right) = (-1)^8 = 1$.
:::

::: answer chk:qres-minus-one-two
1. $-1$; 37 ve 73 modülünde bir karedir; bunlar $\equiv 1 \pmod 4$ olan asallardır. 2 ise 73 ve 79 modülünde bir karedir; bunlar $\equiv \pm 1 \pmod 8$ olan asallardır.
2. Değerler 3, 6, 9, 1, 4'tür. Bunlardan ikisi, 6 ve 9, $11/2$'yi aşar, bu yüzden $\mu = 2$ ve $\left(\frac{3}{11}\right) = 1$ olur. Gerçekten de $5^2 = 25 \equiv 3$.
3. $8! = 40\,320 \equiv 13 \pmod{17}$ ve $13^2 = 169 \equiv -1$.
:::

::: answer chk:qres-roots
1. $23 \equiv 3 \pmod 4$, bu yüzden $x = 3^{6} = 729 \equiv 16$. Gerçekten de $16^2 = 256 \equiv 3$. Öbür kök 7'dir.
2. $16 = 2^4 \cdot 1$, bu yüzden $s = 4$ ve $q = 1$. En çok $s - 1 = 3$ tur gerekir.
3. $z$ bir kalansa $c = z^q$ için $c^{2^{s-1}} = z^{(p-1)/2} \equiv 1$ olur, bu yüzden $c$'nin mertebesi $2^s$'den küçüktür. Kuvvetleri, mertebesi $2^{s-1}$ olan bir $t$ hatasını götüremez.
:::

::: answer chk:qres-mod-n
1. $D = 9 - 4 = 5 \equiv 4^2$, bu yüzden iki çözüm vardır: $2x + 3 \equiv \pm 4$ denkliğinden $x \equiv 6$ ve $x \equiv 2$ bulunur.
2. $\equiv 1 \pmod 8$ olan 17 ve 25. 21 kare değildir.
3. $120 = 8 \cdot 3 \cdot 5$, bu yüzden $4 \cdot 2 \cdot 2 = 16$ tane vardır.
:::

::: answer chk:qres-sums
1. $x = 0, \dots, 6$ için terimler $1, 1, -1, -1, -1, -1, 1$ ve toplamları $-1$'dir.
2. $11 \equiv 3 \pmod 4$, bu yüzden $11 + 1 = 12$ çözüm vardır.
3. 2, 3 ve 4 kalan olduğu için $n_{23} = 5$ ve $5 < \sqrt{23} + 1 \approx 5.8$. $n_{41} = 3$, $\sqrt{41} + 1 \approx 7.4$'ün çok altındadır.
:::

## Alıştırmalar

::: solution exr:qres-list
11 modülünde: 1, 3, 4, 5, 9. 19 modülünde: 1, 4, 5, 6, 7, 9, 11, 16, 17. 23 modülünde: 1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18. Listelerde sırasıyla 5, 9 ve 11 eleman vardır. $-1$ sırasıyla $10$, $18$ ve $22$'dir ve hiçbiri kendi listesinde yoktur, çünkü üç asalın üçü de $\equiv 3 \pmod 4$'tür.
:::

::: solution exr:qres-euler-compute
$3^8 \equiv -1 \pmod{17}$, $5^9 \equiv 1 \pmod{19}$, $6^{11} \equiv 1 \pmod{23}$ ve $(-2)^6 = 64 \equiv -1 \pmod{13}$. Böylece semboller $-1$, $1$, $1$ ve $-1$'dir.
:::

::: solution exr:qres-solve-11
$x = 5^3 = 125 \equiv 4$ ve $4^2 = 16 \equiv 5$. Kökler 4 ve 7'dir. $7^5 \equiv -1 \pmod{11}$ olduğu için 7 bir kalan olmayandır.
:::

::: solution exr:qres-gauss-count
$a = 3$ için $3, 6, 9, 12, 2, 5$ değerlerinden ikisi $6.5$'in üstündedir, bu yüzden $\mu = 2$ ve $\left(\frac{3}{13}\right) = 1$. $a = 7$ için $7, 1, 8, 2, 9, 3$ değerlerinden üçü $6.5$'in üstündedir, bu yüzden $\mu = 3$ ve $\left(\frac{7}{13}\right) = -1$.
:::

::: solution exr:qres-three-table
Asallar 11, 13, 23, 37 ve 47'dir; hepsi $\equiv \pm 1 \pmod{12}$'dir. 5, 7, 17, 19, 29, 31, 41 ve 43 asalları $\equiv \pm 5 \pmod{12}$'dir ve $-1$ verir.
:::

::: solution exr:qres-8k7
$P = p_1 \cdots p_r$ tek sayıdır, bu yüzden $P^2 \equiv 1$ ve $N \equiv 7 \pmod 8$. $q \mid N$ ise $q$ tek sayıdır ve $P^2 \equiv 2 \pmod q$ olur, bu yüzden @thm:qres-supplements gereğince $q \equiv \pm 1 \pmod 8$ olur. Bütün $q$'lar $\equiv 1 \pmod 8$ olsaydı $N \equiv 1$ olurdu, bu yanlıştır. $N$'yi bölen bir $q \equiv 7$ asalı hiçbir $p_i$'ye eşit değildir, çünkü o zaman $q \mid 2$ olurdu. $p_1 = 7$ ile başlayın ve tekrarlayın.
:::

::: solution exr:qres-product
$g$ bir ilkel kök olsun. Kalanlar $0 \leq j < (p - 1)/2$ için $g^{2j}$'dir ve çarpımları $g^{m}$'dir, burada $m = (p - 1)(p - 3)/4$. $g^{(p-1)/2} \equiv -1$ olduğu için bu çarpım $(-1)^{(p-3)/2} = (-1)^{(p+1)/2}$ olur. Wilson teoremi gereğince kalan olmayanların çarpımı $-1/(-1)^{(p+1)/2} = (-1)^{(p-1)/2}$'dir. $p = 7$ için: $1 \cdot 2 \cdot 4 \equiv 1$ ve $3 \cdot 5 \cdot 6 \equiv -1$. $p = 13$ için: $1 \cdot 3 \cdot 4 \cdot 9 \cdot 10 \cdot 12 \equiv -1$ ve $2 \cdot 5 \cdot 6 \cdot 7 \cdot 8 \cdot 11 \equiv 1$.
:::

::: solution exr:qres-lift-7
7 modülünde: $x \equiv \pm 3$. $x = 3 + 7t$ yazın: $9 + 42t \equiv 2 \pmod{49}$ denkliğinden $1 + 6t \equiv 0 \pmod 7$ çıkar, bu yüzden $t = 1$ ve $x = 10$. $x = 10 + 49u$ yazın: $100 + 980u \equiv 2 \pmod{343}$ denkliğinden $2 + 20u \equiv 0 \pmod 7$ çıkar, bu yüzden $u = 2$ ve $x = 108$. Kökler 49 modülünde $\pm 10$, 343 modülünde $108$ ve $235$'tir.
:::

::: solution exr:qres-quadratic-congruence
$D = 9 - 32 = -23 \equiv 3 \equiv 4^2 \pmod{13}$. Bu durumda $4x + 3 \equiv \pm 4$, dolayısıyla $x \equiv 1/4 \equiv 10$ ya da $x \equiv -7/4 \equiv 8$. $x^2 \equiv 49 \pmod{120}$ için: $49 \equiv 1 \pmod 8$ olduğundan 4 kök vardır, 49 hem 3 hem 5 modülünde bir kalandır, bu yüzden toplam $4 \cdot 2 \cdot 2 = 16$ kök vardır.
:::

::: solution exr:qres-three-by-gauss
$1 \leq k \leq (p - 1)/2$ için $3k < 3p/2$ olur. $3k > p$ ise $3k - p$ kalanı $p/2$'nin altındadır. Böylece $\mu$, $p/2 < 3k < p$ olan $k$'leri sayar, yani $p/6 < k < p/3$ olanları, ve bunların sayısı $\lfloor p/3 \rfloor - \lfloor p/6 \rfloor$'dır. $p = 12m + r$ ile $\mu \equiv \lfloor r/3 \rfloor - \lfloor r/6 \rfloor \pmod 2$ olur. Bu, $r = 1, 5, 7, 11$ için 0, 1, 1, 2'dir.
:::

::: solution exr:qres-minus-three
1. $x$'in mertebesi 3 ise $x^3 - 1 = (x - 1)(x^2 + x + 1) \equiv 0$ ve $x \not\equiv 1$ olur, bu yüzden $(2x + 1)^2 \equiv -3$. $y^2 \equiv -3$ ise $x = (y - 1)/2$ alın; o zaman $x^2 + x + 1 \equiv 0$ ve $p \neq 3$ olduğu için $x \not\equiv 1$.
2. Mertebesi 3 olan bir tersinir eleman ancak ve ancak $3 \mid p - 1$ ise, yani $p \equiv 1 \pmod 6$ ise vardır (@prop:ord-count-of-order-d).
3. $p_i \equiv 1 \pmod 6$ olsun. $N$ tek sayıdır ve 3'e bölünmez; $N$'yi bölen her $q$ asalı için $\left(\frac{-3}{q}\right) = 1$ olur, bu yüzden $q \equiv 1 \pmod 6$. Hiçbir $p_i$, $N$'yi bölmez.
:::

::: solution exr:qres-consecutive
$1 \leq a \leq p - 2$ için $\frac14\bigl(1 + \left(\frac{a}{p}\right)\bigr)\bigl(1 + \left(\frac{a+1}{p}\right)\bigr)$ çarpımı, ikisi de kalan ise 1, aksi hâlde 0'dır. Açın ve toplayın. $\sum_{a=1}^{p-2} \left(\frac{a}{p}\right) = -\left(\frac{-1}{p}\right)$ ve $\sum_{a=1}^{p-2} \left(\frac{a+1}{p}\right) = -1$. $4a(a + 1) = (2a + 1)^2 - 1$ olduğu için @prop:qres-quadratic-sum, $\sum_{a=0}^{p-1} \left(\frac{a(a+1)}{p}\right) = -1$ verir ve $a = 0$ ile $a = p - 1$ terimleri 0'dır. Sayı $\bigl(p - 2 - \left(\frac{-1}{p}\right) - 1 - 1\bigr)/4$'tür.
:::

::: solution exr:qres-five-mod-eight
$\bigl(a^{(p-1)/4}\bigr)^2 = a^{(p-1)/2} \equiv 1$, bu yüzden $a^{(p-1)/4} \equiv \pm 1$. $+1$ ise: $x^2 = a^{(p+3)/4} = a \cdot a^{(p-1)/4} \equiv a$. $-1$ ise: $x^2 = 4a^2 (4a)^{(p-5)/4} = a (4a)^{(p-1)/4} = a \cdot 2^{(p-1)/2} a^{(p-1)/4} \equiv a (-1)(-1)$. $a = 10$, $p = 13$ için: $10^3 \equiv -1$, bu yüzden $x = 20 \cdot 40 \equiv 7$ ve $7^2 = 49 \equiv 10$.
:::

::: solution exr:qres-mod-n-count
@prop:qres-mod-n-count gereğince $d = 1$ için sayı $N_2 \cdot 2^r$'dir, burada $r$, $n$'nin tek sayı olan asal çarpanlarının sayısıdır. Bu sayı ancak ve ancak $N_2 = 1$ ve $r = 1$ ($n = p^k$ ya da $2p^k$) ya da $N_2 = 2$ ve $r = 0$ ($n = 4$) ise 2'dir. Bunlar, ilkel kökü olan ve 2'den büyük modüllerdir: mertebesi çift olan bir devirli grupta $x^2 = 1$ koşulunu sağlayan tam olarak iki eleman vardır.
:::

::: solution exr:qres-gauss-two
1. $x^2 \equiv 2$ ise $(p - x)^2$ de öyledir ve $x$, $p - x$ sayılarından biri tek sayıdır. O zaman $x \geq 3$ ve $0 < x^2 - 2 < p^2$.
2. $x$ tek sayıdır, bu yüzden $pm = x^2 - 2 \equiv 7 \pmod 8$. $p \equiv 3$ ile bu $m \equiv 5$, $p \equiv 5$ ile $m \equiv 3$ verir. $\pm 1 \pmod 8$ olan asalların çarpımı $\equiv \pm 1$'dir, bu yüzden $m$'nin $\equiv \pm 3$ olan bir $q$ asal çarpanı vardır ve $q \leq m < p$.
3. $q \mid x^2 - 2$, bu yüzden 2, $q$ modülünde bir kalandır; oysa $q$, dışlanan türden daha küçük bir asaldır.
:::

::: solution exr:qres-burgess
1. Böyle bir sayı, $n_p$'nin altındaki asalların çarpımıdır; bu asallar kalandır, bu yüzden @prop:qres-multiplicative gereğince sayı da kalandır.
2. 1 de sayılırsa 15 343 tane vardır. Bu, 183 395 kalanın yaklaşık $\%8.4$'üdür; yani kalanların çoğunun 41'in üstünde bir asal çarpanı vardır.
3. $(x^{1/u}, x]$ aralığında asal çarpanı olmayan, $n \leq x < p$ olan her $n$ bir kalandır, bu yüzden $x$'e kadar olan kalan olmayanların sayısı en çok yaklaşık $x \ln u$'dur. Toplam en az $x - 2x \ln u$'dur. $x = p^{1/2} (\ln p)^2$ alın: büyük $p$ için $(1 - 2\ln u) x > \sqrt p \ln p$ olur ve bu eşitsizlikle çelişir. Böylece $n_p \leq x^{1/u}$ olur ve $\sqrt e$'ye yakın bir $u$, $1/(2\sqrt e)$'nin üstündeki her üssü verir.
:::

::: solution exr:qres-least-nonresidue-compute
En büyük değer $p = 366\,791$ için $n_p = 43$'tür. Rekorlar, $p$ için $n_p$ olarak yazılırsa, 3 için 2, 7 için 3, 23 için 5, 71 için 7, 311 için 11 ve 479 için 13'tür. Devamında 1559 için 17, 5711 için 19, 10 559 için 23, 18 191 için 29, 31 391 için 31 ve 366 791 için 43 gelir. Tek sayı olan 78 497 asaldan 39 276 tanesinde $n_p = 2$'dir; bu yaklaşık 0.5003 oranıdır. $n_p$'nin ortalaması yaklaşık 3.65'tir. $p = 366\,791$ için $\sqrt p + 1 \approx 606.6$ ve $2 (\ln p)^2 \approx 328$'dir; ikisi de 43'ün çok üstündedir.
:::
