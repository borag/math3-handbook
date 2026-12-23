---
title: "Çözümler"
source: content/T5-local-fields/12-hasse-minkowski/solutions.md
source_hash: "f7b53aa8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lhmk-opening
1. $m = 1$ ile $s = -\frac{22}{12} = -\frac{11}6$'yı ve $\left(-\frac13, -\frac43\right)$ noktasını elde ederiz. İşaretler farkıyla bu, $(1, 4, 3)$ çözümüdür.
2. $\infty$, $2$, $3$, $5$ ve $11$ yerlerini. Sonraki kısmın çarpım formülü gereğince bunlardan biri serbesttir. Küçük bir çözüm $(1, 1, 1)$'dir.
3. $(x, y, z, w)$, $\mathbb{Z}_2$'de bir ilkel sıfır olsun. $w$ tek sayıysa $15w^2 \equiv 7 \pmod 8$'dir ve üç karenin toplamı $8$ modülünde hiçbir zaman $7$ değildir. $w$ çift sayıysa $4$, $x^2 + y^2 + z^2$'yi böler, dolayısıyla $x$, $y$ ve $z$ çift sayıdır. Bu bir çelişkidir.
:::

::: answer chk:lhmk-product-formula
1. $\infty$'da işaret $1$'dir. $2$'de $10 = 2 \cdot 5$ ve $21 \equiv 5 \pmod 8$'dir, dolayısıyla üs $2$ modülünde $e(5)e(21) + o(21) = 0 + 1$'dir ve işaret $-1$'dir. $3$'te $\left(\frac{10}3\right) = 1$, $5$'te $\left(\frac{21}5\right) = 1$ ve $7$'de $\left(\frac{10}7\right) = \left(\frac37\right) = -1$'dir. Çarpım $1$'dir.
2. $5 \equiv 1 \pmod 4$ olduğundan $2$'deki işaret $1$'dir. Demek ki $5$ ve $103$'teki işaretler eşittir: $\left(\frac5{103}\right) = \left(\frac{103}5\right) = \left(\frac35\right) = -1$.
3. Koniğin ya iki yerde de bir noktası vardır ya da ikisinde de yoktur.
:::

::: answer chk:lhmk-given-symbols
1. Örneğin $x = 6$. $3$'te işaret $\left(\frac53\right) = -1$, $2$'de $(-1)^{o(5)} = -1$ ve $5$'te $\left(\frac65\right) = 1$'dir.
2. $3$ ve $\infty$ için $x = -3$ alın. $3$'teki işaret $\left(\frac{-1}3\right) = -1$'dir, $2$'deki ise $-3 \equiv 1 \pmod 4$ olduğundan $1$'dir. $5$ ve $7$ için hiç yoktur: $-1$, $\mathbb{Q}_5$'te bir karedir, dolayısıyla bütün $x$'ler için $(-1, x)_5 = 1$'dir.
3. $t$ sayısı $T$'deki asalların çarpımıdır, bu yüzden $T$ sonlu olmalıdır. $(a_i, x)_\ell = \left(\frac{a_i}\ell\right)$ formülü tek sayı olan $\ell$ içindir. Durum 1'de bu bir kayıp değildir, çünkü $2 \in S$'dir.
:::

::: answer chk:lhmk-theorem
1. Rank $4$ için bu, @thm:lhmk-given-symbols teoreminin ispatındadır. Rank $4$'ten rank $5$'e adım yalnızca zayıf yaklaşımı kullanır. Ama tümevarım rank $4$ ile başlar, dolayısıyla Dirichlet teoremi orada da gerekir.
2. Örneğin $10 = 3^2 + 1^2 = 3 \cdot 1^2 + 7 \cdot 1^2$.
3. Rank $4$ için $g$ formu, $S$'nin dışındaki yerlerde rankı $2$ olan bir birim formdur. Ancak diskriminantının eksi işaretlisi $p$ modülünde bir kareyse bir sıfırı vardır. Öteki bütün yerlerde $c$ değeri özenle seçilmelidir ve bu yerlerden sonsuz sayıda vardır.
:::

::: answer chk:lhmk-consequences
1. Bütün $c \geq 1$ için. Formun rankı $5$'tir ve form belirsiz işaretlidir. Bu, Meyer teoremidir.
2. Hayır. İkisinin de diskriminantı $6$'dır. Birinci formun yalnızca $(1, 6)_v = 1$ işaretleri vardır. İkincisi için $(2, 3)_3 = \left(\frac23\right) = -1$'dir.
3. Hayır. $d = 1$ her asalda bir kare olduğundan bir sıfır, bütün $p$'ler için $\varepsilon_p = (-1, -1)_p$ gerektirir. O zaman $\varepsilon_2 = -1$ ve öteki asallar için $\varepsilon_p = 1$'dir. Pozitif tanımlı bir form için $\varepsilon_\infty = 1$'dir. Demek ki bütün işaretlerin çarpımı $-1$'dir ve bu olanaksızdır.
:::

::: answer chk:lhmk-three-squares
1. $96 = 4^2 \cdot 6$ ve $1000 = 4 \cdot 250$ üç karenin toplamıdır. $112 = 4^2 \cdot 7$ ve $2023 = 8 \cdot 252 + 7$ değildir.
2. Yakın nokta $y = (1, 0)$'dır. $t = 5$ ve $x = (7, 1)$ ile $a = 1 - 2 = -1$, $b = 2 \cdot 2 \cdot 5 - 2 \cdot 7 = 6$ ve $t' = -5 + 6 = 1$ elde ederiz. Yeni nokta $-(7, 1) + 6(1, 0) = (-1, -1)$'dir.
3. $x^2 + y^2$ için $\frac12$ sınırıyla, $x^2 + 2y^2$ için $\frac34$ sınırıyla geçerlidir. $x^2 + 3y^2$ için bozulur: $\left(\frac12, \frac12\right)$'de en küçük değer $\frac14 + \frac34 = 1$'dir. $x^2 + xy + y^2 = \left(x + \frac y2\right)^2 + \frac34y^2$ için önce ikinci koordinatı, sonra birincisini seçiyoruz. Bu en çok $\frac14 + \frac3{16} < 1$ verir, dolayısıyla koşul geçerlidir.
:::

::: answer chk:lhmk-failure
1. $2$'nin bir kare olması, $y$'nin, çift sayı olduğunda da, $17$ modülünde bir kare olduğunu göstermek için kullanılır. $2$'nin bir dördüncü kuvvet olmaması sondaki çelişkiyi verir.
2. $7$ modülünde $17 \equiv 3$'tür ve $(1, 2, 0)$ bir çözümdür, çünkü $2 \cdot 4 = 8 \equiv 1$'dir. $11$ modülünde $17 \equiv 6$'dır ve $(1, 5, 1)$ bir çözümdür: $2 \cdot 25 = 50 \equiv 6$ ve $1 - 6 = -5 \equiv 6$.
3. Evet. $x = 1$ alın. $y^2 = -8$ gerekir ve $-8 \equiv 9 = 3^2 \pmod{17}$'dir. Demek ki $-8$, $\mathbb{Z}_{17}$'de bir karedir.
:::

::: answer chk:lhmk-integral
1. İki diskriminant da $-20$'dir: $0 - 4 \cdot 5$ ve $4 - 4 \cdot 6$. $\mathbb{Q}$ üzerinde denk değildirler. İkincisinin köşegen biçimi $\langle 2, 10 \rangle$'dur, çünkü $2x^2 + 2xy + 3y^2 = 2\left(x + \frac y2\right)^2 + \frac52y^2$ ve $\frac52 = 10 \cdot \frac14$'tür. $(2, 10)_5 = \left(\frac25\right)$ işareti $-1$'dir ve $(1, 5)_5 = 1$'dir.
2. $\left(1, \frac12\right)$ vektöründeki değer $1 + \frac12 + \frac64 = 3$'tür.
3. $\mathbb{Z}_2$'de çözülebilir. Form, $\mathbb{Z}_2$ üzerinde $2x^2 + xy + 3y^2$'ye denktir ve bu form $(1, 0)$'da $2$ değerini alır. $\mathbb{Z}$'de çözülemez: $(2x + y)^2 + 23y^2 = 8$'in hiçbir çözümü yoktur.
:::

::: answer chk:lhmk-computing
1. Birinci formun hiçbir sıfırı yoktur. $p = 2$'de $d = 1$'dir ve $\varepsilon_2$, $(-1, -1)_2$ değildir. $p = 3$'te de hiçbir sıfır yoktur, çünkü $x^2 + y^2$, $3$'teki değerlemesi tek sayı olan hiçbir sayıyı temsil etmez. İkinci formun $p = 2$'de hiçbir sıfırı yoktur. $28$ sayısı $7$ ile bir karenin çarpımıdır, dolayısıyla bu @ex:lhmk-one-bad-place örneğidir.
2. $t = 3$ alın. O zaman $9 - 2 = 7 \cdot 1 \cdot 1^2$'dir, dolayısıyla $b_1 = m = 1$ ve $(x_1, y_1, z_1) = (0, 1, 1)$'dir. $(x, y, z) = (1, 1, 3)$ elde ederiz ve $2 + 7 = 9$'dur.
3. @thm:lqfm-isotropy gereğince rankı en az $5$ olan her formun her $\mathbb{Q}_p$'de bir sıfırı vardır.
:::

## Alıştırmalar

::: solution exr:lhmk-two-conics
1. $(2, 1, 1)$ çözümü için $12 + 7 = 19$'dur.
2. Hiçbir çözüm yoktur. $(x, y, z)$'nin, ortak çarpanı olmayan tam sayılarda bir çözüm olduğunu varsayın. $3$ modülünde $2x^2 + 2y^2 \equiv 0$ elde ederiz, dolayısıyla $-1$, $3$ modülünde bir kare olmadığından $x \equiv y \equiv 0$'dır. O zaman $9$, $21z^2$'yi böler ve $3 \mid z$'dir, bu ise bir çelişkidir. (İkinci kötü asal $11$'dir.)
:::

::: solution exr:lhmk-bad-places
Form $\langle 1, 1, -21 \rangle$'dir ve @eq:lqfm-ternary gereğince $v$'deki işareti $(21, 21)_v = (21, -1)_v$'dir. $v = \infty$ için $1$'dir. $v = 3$ için $\left(\frac{-1}3\right) = -1$ ve $v = 7$ için $\left(\frac{-1}7\right) = -1$'dir. $21 \equiv 1 \pmod 4$ olduğundan $2$'de $1$'dir. Demek ki kötü yerler $3$ ve $7$'dir.
:::

::: solution exr:lhmk-small-squares
$11 = 9 + 1 + 1$, $14 = 9 + 4 + 1$ ve $19 = 9 + 9 + 1$'dir. Ayrıca $7 = 4 + 1 + 1 + 1$'dir. $100$'den $120$'ye kadar olan $4^a(8b + 7)$ sayıları $103$, $111$, $119$ ve $112 = 16 \cdot 7$'dir.
:::

::: solution exr:lhmk-only-real
$x^2 + y^2 + z^2 + 2w^2$ alın. Tek sayı olan $p$ için $\langle 1, 1, 1 \rangle$ formunun zaten bir sıfırı vardır. $p = 2$ için $2$ diskriminantı bir kare değildir, dolayısıyla @thm:lqfm-isotropy gereğince bir sıfır vardır. Form pozitif tanımlıdır. Rank $3$ için bu olanaksızdır, çünkü kötü yerlerin sayısı çift sayıdır (@cor:lhmk-one-place).
:::

::: solution exr:lhmk-three-five
1. $(3, 5)_3 = \left(\frac53\right)$, $(3, 5)_5 = \left(\frac35\right)$ ve, $2$ modülünde $e(5) = 0$ olduğundan, $(3, 5)_2 = 1$'dir. $(3, 7)_3 = \left(\frac73\right)$, $(3, 7)_7 = \left(\frac37\right)$ ve, $e(3)$ ve $e(7)$ tek sayı olduğundan, $(3, 7)_2 = -1$'dir. Öteki bütün işaretler $1$'dir.
2. $\left(\frac53\right) = \left(\frac23\right) = -1$'dir. Çarpım $1$'dir, dolayısıyla $\left(\frac35\right) = -1$'dir. $\left(\frac73\right) = \left(\frac13\right) = 1$'dir. $2$ ve $7$'deki işaretlerin çarpımı $1$ olmalıdır, dolayısıyla $\left(\frac37\right) = -1$'dir.
:::

::: solution exr:lhmk-primes-two-squares
1. @cor:lhmk-represents gereğince bütün $v$'ler için $(p, -2)_v = (1, 2)_v = 1$ gerekir (@lem:lqfm-binary-values). $p = 2$ için bu geçerlidir, çünkü $2 = 0 + 2 \cdot 1$'dir. Tek sayı olan $p$ için kontrol edilecek yerler yalnızca $2$ ve $p$'dir ve bunlardan biri serbesttir. Demek ki koşul $\left(\frac{-2}p\right) = 1$, yani $p \equiv 1$ ya da $p \equiv 3 \pmod 8$'dir.
2. $x \in \mathbb{Q}^2$ için $Q(x - y) \leq \frac14 + 2 \cdot \frac14 = \frac34 < 1$ olan bir $y$ tam sayı noktası vardır. Demek ki @lem:lhmk-davenport-cassels, $x$ ve $y$ tam sayılarını verir.
:::

::: solution exr:lhmk-given-bad
@eq:lqfm-ternary gereğince $\langle a, b, -1 \rangle$ formu tam olarak $(a, b)_v = -1$ olan yerlerde kötüdür.

1. $a = 2$, $b = 15$. $3$ ve $5$'teki işaretler $\left(\frac23\right) = \left(\frac25\right) = -1$'dir. $2$'de işaret $(-1)^{o(15)} = 1$'dir.
2. $a = -1$, $b = -3$. $\infty$'daki işaret $-1$'dir, $3$'te ise $\left(\frac{-1}3\right) = -1$'dir. $-3 \equiv 1 \pmod 4$ olduğundan $2$'de $1$'dir.
3. $a = -7$, $b = -15$. $\infty$'da işaret $-1$'dir. $3$ ve $5$'te $\left(\frac{-7}3\right) = \left(\frac23\right) = -1$ ve $\left(\frac{-7}5\right) = \left(\frac35\right) = -1$'dir. $7$'de $\left(\frac{-15}7\right) = \left(\frac{-1}7\right) = -1$'dir. $-1$ işaretlerinin sayısı çift sayıdır, dolayısıyla $2$'deki işaret $1$'dir.
:::

::: solution exr:lhmk-all-points
1. $z^2$'ye bölün ve $P = \left(\frac13, \frac43\right)$ alın. $P$'den geçen, eğimi $m$ olan bir doğrunun noktaları $\left(\frac13 + s, \frac43 + ms\right)$'dir. $P$ eğrinin üzerinde olduğundan $s$ için denklem şudur:
$$ s \Bigl( (5 + 7m^2)s + \tfrac{10 + 56m}3 \Bigr) = 0 . $$
Demek ki ikinci nokta için $s = -\frac{10 + 56m}{3(5 + 7m^2)}$ ve
$$ X = \frac{7m^2 - 56m - 5}{3(5 + 7m^2)} , \qquad Y = \frac{20 - 10m - 28m^2}{3(5 + 7m^2)} . $$
$m = \frac uw$ ile bu, alıştırmanın üçlüsünün, üçüncü koordinatına bölünmüş hâlidir. Üçüncü koordinat hiçbir zaman $0$ değildir. $w = 0$ için üçlü $7u^2(1, -4, 3)$'tür ve bu, $P$'den geçen düşey doğru üzerindeki ikinci noktadır. $P$ noktasının kendisi, $m = -\frac{10}{56} = -\frac5{28}$ olan teğet doğruya aittir. Demek ki eğrinin her rasyonel noktası doğrulardan birinin üzerindedir. $0$'dan farklı bir çözüm için $z \neq 0$'dır, çünkü $5x^2 + 7y^2 = 0$'ın yalnızca $0$ sıfırı vardır. Demek ki bu çözüm bir üçlünün katıdır.
2. $(1, -1)$ için $(7 + 56 - 5, 20 + 10 - 28, 36) = (58, 2, 36) = 2 \cdot (29, 1, 18)$ elde ederiz. Gerçekten $5 \cdot 841 + 7 = 4212 = 13 \cdot 324$'tür.
:::

::: solution exr:lhmk-scaled-sum
1. $(1, 1)$ ve $(1, -1)$ vektörleri $x^2 + y^2$ için ortogonaldir ve ikisindeki değer de $2$'dir. Demek ki form bu tabanda $\langle 2, 2 \rangle$'dir. İkinci çift için $(3, 3)_3 = (3, -1)_3 = -1$'dir, ama $(1, 1)_3 = 1$'dir.
2. Ancak ve ancak $a$, iki rasyonel sayının karelerinin toplamıysa. Formlar denkse $x^2 + y^2$, $a$'yı temsil eder. $a = r^2 + s^2$ ise $(r, s)$ ve $(-s, r)$ ortogonaldir ve ikisindeki değer de $a$'dır.
:::

::: solution exr:lhmk-four-rational
$a > 0$ rasyonel ve $Q = \langle 1, 1, 1, 1 \rangle$ olsun. @cor:lhmk-represents gereğince her yere tek tek bakıyoruz. $\infty$'da $a$'nın gerçek bir karekökü vardır. Tek sayı olan bir asal için $\langle 1, 1, 1 \rangle$ formu izotroptur, dolayısıyla bütün sayıları temsil eder. $p = 2$ için $\langle 1, 1, 1, 1, -a \rangle$ formunun rankı $5$'tir ve @thm:lqfm-isotropy gereğince bir sıfırı vardır, dolayısıyla @cor:lqfm-represents gereğince $Q$, $a$'yı temsil eder. Son akıl yürütme her asal için işler, dolayısıyla yalnızca $\infty$ kendine ait bir akıl yürütme gerektirir.
:::

::: solution exr:lhmk-repair
1. $x = (x_1, x_2)$ olsun ve $\delta_i \leq \frac12$, $x_i$'nin en yakın tam sayıya uzaklığı olsun. $Q(x - y)$'nin en küçük değeri $\delta_1^2 + 3\delta_2^2 \leq \frac14 + \frac34 = 1$'dir. Bu, yalnızca $\delta_1 = \delta_2 = \frac12$ ise $1$'dir. Demek ki koşul ancak ve ancak $2x_1$ ve $2x_2$ tek sayı olan tam sayılarsa bozulur.
2. $b$'nin işaretini değiştirebiliriz. Demek ki $a + b \equiv 0 \pmod 4$ varsayabiliriz. O zaman $a - 3b = (a + b) - 4b \equiv 0 \pmod 4$'tür. Şunu hesaplıyoruz:
$$ \Bigl( \frac{a - 3b}4 \Bigr)^2 + 3\Bigl( \frac{a + b}4 \Bigr)^2 = \frac{4a^2 + 12b^2}{16} = \frac{a^2 + 3b^2}4 = n . $$
Burada $-6ab$ ve $6ab$ karışık terimleri birbirini götürür.
3. $Q$, $\mathbb{Q}$ üzerinde $n$'yi temsil etsin. @lem:lhmk-davenport-cassels lemmasının ispatını, $t$ paydası en küçük olan bir $\frac1tx$ çözümüyle izliyoruz. Yakın bir nokta varsa $t = 1$'dir ya da $t$ en küçük değildi. Hiç yoksa, tek sayı olan $a$ ve $b$ ile $\frac1tx = \left(\frac a2, \frac b2\right)$'dir ve 2. madde bir tam sayı çözüm verir. Bir $p$ asalı, bütün $v$'ler için $(p, -3)_v = 1$ ise $\mathbb{Q}$ üzerinde bu biçimdedir. $p = 3$ için bu geçerlidir. $p = 2$ için $3$'teki işaret $\left(\frac23\right) = -1$'dir. $p > 3$ için $2$'deki işaret $1$'dir, çünkü $-3 \equiv 1 \pmod 4$'tür ve $p$ tek sayıdır. $3$'te $\left(\frac p3\right)$'tür. Demek ki asallar $3$ ve bütün $p \equiv 1 \pmod 3$ asallarıdır.
:::

::: solution exr:lhmk-two-z-squared
$n = x^2 + y^2 + 2z^2$ ise
$$ 2n = (x + y)^2 + (x - y)^2 + (2z)^2 . $$
Demek ki $2n$ üç karenin toplamıdır. Şimdi $2n = u^2 + v^2 + w^2$ olsun. Toplam çift sayıdır, dolayısıyla $u$, $v$, $w$ arasında tek sayı olanların sayısı $0$ ya da $2$'dir. Demek ki $w$'nin çift sayı olduğunu ve $u$ ile $v$'nin paritelerinin aynı olduğunu varsayabiliriz. $x = \frac{u + v}2$, $y = \frac{u - v}2$ ve $z = \frac w2$ ile $x^2 + y^2 + 2z^2 = n$ elde ederiz.

Demek ki $n$, ancak ve ancak $2n$ üç karenin toplamıysa bu biçimdedir. @thm:lhmk-three-squares gereğince bu, ancak ve ancak $2n = 4^c(8b + 7)$ ise bozulur. $2n$ çift sayı olduğundan $c \geq 1$'dir. $c = a + 1$ ile bu, $n = 2 \cdot 4^a(8b + 7) = 4^a(16b + 14)$'tür.
:::

::: solution exr:lhmk-definite-two-primes
1. Pozitif tanımlı bir formun $\infty$'da hiçbir sıfırı yoktur. Demek ki iki kötü asalla üç kötü yer olurdu. Bu, @cor:lhmk-one-place ile çelişir.
2. Zayıf yaklaşım gereğince, $\mathbb{Q}_p$'de ve $\mathbb{Q}_q$'da bir kare olan ve bir $r$ asalı daha için $\mathbb{Q}_r$'de bir kare olmayan bir $d > 0$ sayısı vardır. $\ell = p$ ve $\ell = q$ için $\varepsilon_\ell = -(-1, -1)_\ell$, $\varepsilon_\infty = 1$ ve öteki bütün $\ell \neq r$ asalları için $\varepsilon_\ell = (-1, -1)_\ell$ işaretlerini seçiyoruz. $\varepsilon_r$ işareti, çarpım $1$ olacak biçimde seçilir. @thm:lhmk-existence gereğince rankı $4$, diskriminantı $d$, imzası $(4, 0)$ ve işaretleri bunlar olan bir form vardır. @thm:lqfm-isotropy gereğince $p$ ve $q$'da hiçbir sıfırı yoktur. $r$'de bir sıfırı vardır, çünkü $d$ orada bir kare değildir. Öteki bütün asallarda, işareti nedeniyle bir sıfırı vardır.
3. Hayır. $d = 1$ için formun $\ell$'de ancak ve ancak $\varepsilon_\ell = (-1, -1)_\ell$ ise bir sıfırı vardır. $(-1, -1)_v\varepsilon_v$ işaretlerinin bütün $v$'ler üzerinden çarpımı $1$'dir. $\infty$'da bu işaret $-1$'dir. Demek ki kötü asalların sayısı tek sayıdır.
:::

::: solution exr:lhmk-three-factors
1. $p$, $q$ ve $pq$ sayılarının üçü de kare olmayan sayılardır, dolayısıyla $f$'nin hiçbir rasyonel sıfırı yoktur. $\sqrt p$ gerçek sıfırı vardır. $\ell = 2$ için $p \equiv 1 \pmod 8$ sayısı $\mathbb{Q}_2$'de bir karedir. $\ell = p$ için $q$ sayısı $p$ modülünde, dolayısıyla $\mathbb{Q}_p$'de bir karedir. Tek sayı olan $\ell = q$ için, $p \equiv 1 \pmod 4$ olduğundan karşılıklılık gereğince $\left(\frac pq\right) = \left(\frac qp\right) = 1$'dir. Demek ki $p$, $\mathbb{Q}_q$'da bir karedir. Öteki bütün $\ell$'ler için $\left(\frac p\ell\right)$, $\left(\frac q\ell\right)$ ve $\left(\frac{pq}\ell\right)$ sembollerinin çarpımı $1$'dir. Demek ki bunlardan en az biri $1$'dir. En küçük örnek $p = 17$ ve $q = 2$'dir, çünkü $6^2 = 36 \equiv 2 \pmod{17}$'dir. $17$'den küçük asallar $8$ modülünde $1$ değildir.
2. Hayır. Teorem, tek bir $x^2 - py^2$ kuadratik formundan söz ederdi. Üç çarpanın her birinin, sonsuz sayıda asalda sıfırı yoktur. Farklı asallar için sıfırı olan çarpan farklıdır.
:::

::: solution exr:lhmk-other-primes
1. @thm:lhmk-lind-reichardt teoreminin ispatını gözden geçiriyoruz. $\mathbb{R}$, $p = q$ ve $p \equiv \pm 1 \pmod 8$ için $2$ sayısı bir $c^2$ karesidir ve $(c, c, 0)$ bir çözümdür. $p = 2$ için $q \equiv 1 \pmod{16}$ sayısı $\mathbb{Z}_2$'de bir dördüncü kuvvettir: $u \equiv 1 \pmod 8$ karekökü yine bir karedir. $p \equiv 5 \pmod 8$ ve $p \equiv 3 \pmod 8$ için ispat, $17$ hakkında yalnızca $p$'nin onu bölmediğini kullanır.
2. $17$ için olan ispat aynen geçer. Tek sayı olan bir $p \mid y$ asalı için $\left(\frac qp\right) = 1$'dir ve o zaman $q \equiv 1 \pmod 4$ olduğundan $\left(\frac pq\right) = 1$'dir. $q \equiv 1 \pmod 8$ olduğundan $2$ sayısı $q$ modülünde bir karedir. Demek ki $y$, $q$ modülünde bir karedir ve $2$, $q$ modülünde bir dördüncü kuvvet olurdu. $q = 97$ için $2$ sayısı ancak ve ancak $2^{24} \equiv 1$ ise bir dördüncü kuvvettir. Ama $2^{12} = 4096 = 42 \cdot 97 + 22$ ve $22^2 = 484 = 5 \cdot 97 - 1$'dir. Demek ki $2^{24} \equiv -1$'dir.
3. $(5, 16, 1)$ çözümü için $2 \cdot 256 = 512 = 625 - 113$'tür.
:::

::: solution exr:lhmk-rank-four-again
1. Bir alt uzaydaki bir sıfır, $Q$'nun bir sıfırıdır. Şimdi $Q$ izotrop olsun. @eq:lqfm-split gereğince $Q \cong \langle 1, -1 \rangle \perp \langle e, f \rangle$'dir. Diskriminant $-ef$'dir ve bir karedir. Demek ki $f$, $-e$'nin sınıfındadır ve $\langle e, f \rangle$ de izotroptur. Demek ki $K^4$, üzerinde $Q$'nun $0$ olduğu bir düzlem içerir: bu düzlemi, iki kısmın her birindeki bir sıfır gerer. Bu düzlemin ve boyutu $3$ olan bir alt uzayın, $0$'dan farklı ortak bir vektörü vardır.
2. $K$ üzerindeki bir sıfır, $L$ üzerinde bir sıfırdır. Öteki yön için, $u$ ve $w$'nin en az biri $0$'dan farklı olmak üzere $Q(u + \sqrt d\,w) = 0$ olsun. Bu şunu söyler:
$$ Q(u) + d\,Q(w) = 0 , \qquad B(u, w) = 0 . $$
$Q$'nun $K$ üzerinde hiçbir sıfırı olmadığını varsayın. O zaman $u \neq 0$ ve $w \neq 0$'dır. $e = Q(w) \neq 0$ ile $Q(u) = -de \neq 0$'dır. Vektörler ortogonaldir, dolayısıyla formu $\langle e, -de \rangle$ olan bir düzlemin tabanıdır. Dolayısıyla $Q \cong \langle e, -de \rangle \perp \langle f, g \rangle$'dir ve diskriminant $-de^2fg$'dir. Bu, $d$'nin sınıfındadır, dolayısıyla $-fg$ bir karedir. O zaman $\langle f, g \rangle$'nin $K$ üzerinde bir sıfırı vardır, bu ise bir çelişkidir.
3. $Q$, $\mathbb{Q}$ üzerinde rankı $4$ olan ve her yerde bir sıfırı olan bir form, $d$ de diskriminantı olsun. $d$ bir kareyse, boyutu $3$ olan, dejenere olmayan bir alt uzaya $Q'$ kısıtlanışının, $\mathbb{Q}_v$ üzerinde 1. madde gereğince, her yerde bir sıfırı vardır. Demek ki rasyonel bir sıfırı vardır. $d$ bir kare değilse $L = \mathbb{Q}(\sqrt d)$ olsun. Her $L_w$ tamlaması bir $\mathbb{Q}_v$ cismini içerir, dolayısıyla $Q$'nun $L_w$ üzerinde bir sıfırı vardır. $L_w$ üzerinde diskriminant bir karedir ve 1. madde gereğince $Q'$'nün $L_w$ üzerinde bir sıfırı vardır. $L$ üzerinde rank $3$ için olan teorem gereğince $Q'$ formunun $L$ üzerinde bir sıfırı vardır. Demek ki $Q$, $L$ üzerinde izotroptur ve 2. madde gereğince $\mathbb{Q}$ üzerinde izotroptur.
:::

::: solution exr:lhmk-compute-share
Üç elemanının işareti aynı olan bir formun hiçbir gerçek sıfırı yoktur. Bunlar bütün formların dörtte biridir. Ötekiler için bütün işaretleri değiştirebilir ve değişkenlerin yerini değiştirebiliriz, dolayısıyla $1 \leq a, b, c \leq N$ olan $\langle a, b, -c \rangle$'leri saymak yeterlidir. `TestShare` testi şu sayıları bulur.

| $N$ | bir sıfırı olan | $N^3$ içinden | bütün formlardaki pay |
| --- | --- | --- | --- |
| $10$ | $502$ | $1000$ | $37.7\%$ |
| $25$ | $5361$ | $15625$ | $25.7\%$ |
| $50$ | $33514$ | $125000$ | $20.1\%$ |

Son sütun, oranın $\frac34$'üdür. $p$, tek sayı olan ve elemanlardan tam olarak birini, üssü tek sayı olacak biçimde bölen bir asal olsun. O zaman öteki iki eleman, $a$ ve $b$, $\left(\frac{-ab}p\right) = 1$ koşulunu sağlamalıdır ve bu, çiftlerin yaklaşık yarısı için doğrudur. Büyük sayıların ortalama olarak daha çok asal çarpanı vardır, dolayısıyla böyle daha çok koşul vardır.
:::

::: solution exr:lhmk-lean
```lean
import Mathlib

theorem no_zero_aux (n : ℕ) : ∀ x y z : ℤ, z.natAbs = n → x ^ 2 + y ^ 2 = 3 * z ^ 2 → z = 0 := by
  induction n using Nat.strong_induction_on with
  | _ n ih =>
    intro x y z hn h
    by_contra hz
    have key : ∀ a b : ZMod 3, a ^ 2 + b ^ 2 = 0 → a = 0 ∧ b = 0 := by decide
    have h' : (x : ZMod 3) ^ 2 + (y : ZMod 3) ^ 2 = 0 := by
      have h1 := congrArg (Int.cast : ℤ → ZMod 3) h
      push_cast at h1
      rw [h1, show (3 : ZMod 3) = 0 from by decide, zero_mul]
    obtain ⟨hx, hy⟩ := key _ _ h'
    obtain ⟨a, rfl⟩ := (ZMod.intCast_zmod_eq_zero_iff_dvd x 3).1 hx
    obtain ⟨b, rfl⟩ := (ZMod.intCast_zmod_eq_zero_iff_dvd y 3).1 hy
    push_cast at h
    have h4 : z ^ 2 = 3 * (a ^ 2 + b ^ 2) := by linarith
    obtain ⟨c, rfl⟩ := Int.prime_three.dvd_of_dvd_pow ⟨_, h4⟩
    have h6 : a ^ 2 + b ^ 2 = 3 * c ^ 2 := by linarith
    have hc : c ≠ 0 := by rintro rfl; exact hz (by norm_num)
    have hlt : c.natAbs < n := by
      have := Int.natAbs_pos.2 hc
      rw [Int.natAbs_mul] at hn
      norm_num at hn
      omega
    exact hc (ih _ hlt a b c rfl h6)

theorem no_zero (x y z : ℤ) (h : x ^ 2 + y ^ 2 = 3 * z ^ 2) : x = 0 ∧ y = 0 ∧ z = 0 := by
  obtain rfl := no_zero_aux _ x y z rfl h
  refine ⟨?_, ?_, rfl⟩ <;> nlinarith [sq_nonneg x, sq_nonneg y]
```
Rasyonel bir çözüm ortak bir paydayla çarpılabilir. Bu, tam sayılarda bir çözüm verir ve bu çözüm ancak ilki $0$ ise $0$'dır.
:::
