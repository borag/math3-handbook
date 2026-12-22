---
title: Çözümler
source: content/T1-elementary-number-theory/09-diophantine/solutions.md
source_hash: "59b03da4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dio-methods
1. 3'e bölün: $3x + 5y = 7$ olur. Bir çözüm $(-1, 2)$'dir, bu yüzden bütün çözümler $t \in \mathbb{Z}$ için $(x, y) = (-1 + 5t, 2 - 3t)$'dir.
2. $(x - y)(x + y) = 24$ yazın. İki çarpan aynı paritede olmalıdır, yani ikisi de çift olmalıdır. $(2, 12)$ ve $(4, 6)$ ikilileri $(x, y) = (7, 5)$ ve $(5, 1)$ çözümlerini verir.
3. 3 modülünde denklem $x^2 \equiv 2$ olur, ama 3 modülünde kareler 0 ve 1'dir.
:::

::: answer chk:dio-pythagoras
1. $2mn = 20$ ve $m^2 - n^2 = 21$ denklemleri $(m, n) = (5, 2)$ verir ve $m^2 + n^2 = 29$ olur.
2. $(3, 4, 5)$, $(5, 12, 13)$, $(15, 8, 17)$, $(7, 24, 25)$, $(21, 20, 29)$, $(35, 12, 37)$ ve $(9, 40, 41)$.
3. $(-1, 0)$ ve $(x, y)$ noktalarından geçen doğrunun eğimi $t = y/(x + 1) = (12/13)/(18/13) = 2/3$'tür.
:::

::: answer chk:dio-descent
1. Çarpın: $\sqrt 2 (p - q) = 2q - p$ ifadesi $\sqrt 2 p + p = 2q + \sqrt 2 q$ ile aynıdır, yani $p(\sqrt 2 + 1) = q(2 + \sqrt 2) = q\sqrt 2(\sqrt 2 + 1)$. Bu, $p = q\sqrt 2$ olduğu için doğrudur.
2. $(24/5)^2 + (35/12)^2 = (82\,944 + 30\,625)/3600 = 113\,569/3600 = (337/60)^2$ ve alan $\frac12 \cdot \frac{24}{5} \cdot \frac{35}{12} = 7$'dir.
3. Her $n \geq 3$ sayısı ya 4'e ya da tek sayı olan bir $p$ asalına bölünür. İlk durumda @prop:dio-flt4 önermesi uygulanır. İkinci durumda $n$ için bir çözüm, $p$ için $(x^{n/p}, y^{n/p}, z^{n/p})$ çözümünü verir.
:::

::: answer chk:dio-conics
1. $x = 1 + s$, $y = 1 + ts$ koyun. O zaman $(1 + s)^2 + (1 + ts)^2 = 2$ denklemi $s\bigl((1 + t^2)s + 2 + 2t\bigr) = 0$ verir, yani $s = -(2 + 2t)/(1 + t^2)$. $t = 0$ için $(-1, 1)$, $t = 2$ için $(-1/5, -7/5)$ bulunur.
2. Hayır. Burada $-ab = -1$ sayısının 7 modülünde bir kare olması gerekir, ama $7 \equiv 3 \pmod 4$ olduğu için kare değildir.
3. İşaretleri aynıysa $ax^2 + by^2 + cz^2$ aynı işaretli terimlerin toplamıdır ve yalnızca $x = y = z = 0$ iken sıfır olur.
:::

::: answer chk:dio-cubic
1. $(1 + \sqrt{-2})^3 = (1 - 6) + (3 - 2)\sqrt{-2} = -5 + \sqrt{-2}$. Böylece $y = -5$ ve $x = N(1 + \sqrt{-2}) = 3$: gerçekten $25 = 27 - 2$.
2. $x$ çiftse $x^3 + 7 \equiv 3 \pmod 4$ olur, ama kareler 4 modülünde 0 ya da 1'dir.
3. Her tek sayı, tek sayı olan asalların çarpımıdır. Hepsi $\equiv 1 \pmod 4$ olsaydı çarpım da $\equiv 1 \pmod 4$ olurdu.
:::

::: answer chk:dio-flt
1. $x^6 + y^6 = z^6$ ise $(x^2)^3 + (y^2)^3 = (z^2)^3$ olur.
2. $1 + \zeta + \zeta^2 = 0$ ve $\zeta^3 = 1$ olduğu için $x^3 + y^3 = (x + y)(x + \zeta y)(x + \zeta^2 y)$.
3. 4'ün katları: $n = 4, 8, 12, 16, 20$.
:::

## Alıştırmalar

::: solution exr:dio-factor
$(x - y)(x + y) = 45$, burada $x - y < x + y$ ve ikisi de tek sayıdır. $(1, 45)$, $(3, 15)$, $(5, 9)$ ikilileri $(23, 22)$, $(9, 6)$ ve $(7, 2)$ çözümlerini verir.

İkinci denklem $(x - 3)(y - 2) = 6$'dır. İki çarpan da negatifse $y - 2 \leq -3$ gerekir, yani $y < 0$ olur. Pozitif $(1, 6)$, $(2, 3)$, $(3, 2)$, $(6, 1)$ ikilileri $(4, 8)$, $(5, 5)$, $(6, 4)$ ve $(9, 3)$ çözümlerini verir.
:::

::: solution exr:dio-leg
$144 = (c - b)(c + b)$ yazın; iki çarpan da çifttir ve $c - b < 12$'dir. $c - b = 2, 4, 6, 8$ değerleri $(12, 35, 37)$, $(12, 16, 20)$, $(12, 9, 15)$ ve $(12, 5, 13)$ verir.

15 için $225 = (c - b)(c + b)$ ve $c - b \in \{1, 3, 5, 9\}$ değerleri $(15, 112, 113)$, $(15, 36, 39)$, $(15, 20, 25)$ ve $(15, 8, 17)$ verir. Yalnızca birincisi ve sonuncusu ilkeldir.
:::

::: solution exr:dio-4n3
Kareler 4 modülünde 0 ve 1'dir, bu yüzden $x^2 + y^2$, 4 modülünde $\{0, 1, 2\}$ kümesindeki bir değere denktir. Kareler 8 modülünde 0, 1 ve 4'tür ve bunlardan hiçbir üçünün toplamı 8 modülünde 7'ye denk değildir.
:::

::: solution exr:dio-cubes-mod-9
9 modülünde her küp $0$, $1$ ya da $-1$'dir: $x = 3k \pm 1$ ise $x^3 = 27k^3 \pm 27k^2 + 9k \pm 1$. Böyle üç değerin toplamı $-3$ ile $3$ arasındadır ve bunların hiçbiri $\equiv \pm 4 \pmod 9$ değildir.
:::

::: solution exr:dio-hyp-leg
@thm:dio-pythagorean gereğince $c - b = (m - n)^2 = 1$, yani $m = n + 1$. Üçlüler $n \geq 1$ için $(2n + 1, 2n^2 + 2n, 2n^2 + 2n + 1)$'dir, örneğin $(3, 4, 5)$, $(5, 12, 13)$ ve $(7, 24, 25)$.

$c - a = 2$ ise $b^2 = (c - a)(c + a) = 4(a + 1)$. Böylece $t \geq 2$ için $b = 2t$, $a = t^2 - 1$ ve $c = t^2 + 1$ olur. $t$ tek sayıysa üçü de çifttir. $t$ çiftse $a$ ve $c$ tek sayıdır ve $\gcd(a, c)$ sayısı 2'yi böler, bu yüzden üçlü ilkeldir. Örneğin $t = 4$ için $(15, 8, 17)$ bulunur.
:::

::: solution exr:dio-sum-cube
$(a + bi)^3 = (a^3 - 3ab^2) + (3a^2 b - b^3)i$ ve normları almak, $x = a^3 - 3ab^2$, $y = 3a^2 b - b^3$ için $x^2 + y^2 = (a^2 + b^2)^3$ verir. $b = 1$ ve $a \geq 2$ çift alın. O zaman $x = a(a^2 - 3) > 0$ ve $y = 3a^2 - 1 > 0$ olur. $x$ ve $y$'yi bölen bir asal $a$'yı bölmez, çünkü $y \equiv -1 \pmod a$. Bu yüzden $3(a^2 - 3) - (3a^2 - 1) = -8$'i böler, ama $y$ tek sayıdır. Yani $\gcd(x, y) = 1$. $a = 2$ ve $a = 4$ için $2^2 + 11^2 = 5^3$ ve $52^2 + 47^2 = 17^3$ bulunur.
:::

::: solution exr:dio-ellipse-points
$y = t(x + 1)$ doğrusu elipsi $(x + 1)\bigl((x - 1) + 3t^2(x + 1)\bigr) = 0$ denkleminin sağlandığı yerde keser. Bu yüzden rasyonel noktalar $(-1, 0)$ ve şu noktalardır:
$$
\left( \frac{1 - 3t^2}{1 + 3t^2}, \frac{2t}{1 + 3t^2} \right), \qquad t \in \mathbb{Q} .
$$
$x = -1$ düşey doğrusu teğettir ve yeni bir nokta vermez. $t = 1$ için nokta $(-1/2, 1/2)$'dir ve $1/4 + 3/4 = 1$.
:::

::: solution exr:dio-congruent
$3^2 + 4^2 = 5^2$ ve alan 6'dır. $(3/2)^2 + (20/3)^2 = 1681/36 = (41/6)^2$ ve alan 5'tir. Üçüncü üçgen @chk:dio-descent içinde ele alındı.

Kenarları rasyonel ve alanı $n$ olan bir dik üçgenin kenarlarını bir $k$ rasyonel sayısıyla ölçeklersek alanı $nk^2$ olan bir üçgen elde ederiz. $1/k$ ile ölçeklemek geri götürür. Bu yüzden $n$ ve $nk^2$ ya ikisi de kongrüenttir ya da ikisi de değildir. 1, 4 ve 9 kare sayılardır, bu yüzden @thm:dio-right-triangle gereğince kongrüent değildirler.
:::

::: solution exr:dio-legendre-apply
$x^2 + y^2 - 13z^2$ için koşullar 1 modülünde kendiliğinden sağlanır ve $-1 \equiv 5^2 \pmod{13}$. Bu yüzden bir çözüm vardır: $(2, 3, 1)$.

$x^2 + y^2 - 7z^2$ için $-1$, 7 modülünde kare değildir, bu yüzden sıfırdan farklı çözüm yoktur (@chk:dio-conics).

$x^2 + 2y^2 - 11z^2$ için $11$'in 2 modülünde kare olması gerekir, bu da doğrudur; ayrıca $-2 \equiv 9 = 3^2 \pmod{11}$. Bir çözüm $(3, 1, 1)$'dir.
:::

::: solution exr:dio-rational-slope
$y = t(x + 1)$ doğrusu $(x + 1)\bigl((x - 1) - 2t^2(x + 1)\bigr) = 0$ verir. Bu yüzden rasyonel noktalar $(-1, 0)$ ve şu noktalardır:
$$
x = \frac{1 + 2t^2}{1 - 2t^2}, \qquad y = \frac{2t}{1 - 2t^2},
$$
burada her rasyonel $t$ için $1 - 2t^2 \neq 0$'dır. $t = p/q$ ile bunlar $x = (q^2 + 2p^2)/(q^2 - 2p^2)$ ve $y = 2pq/(q^2 - 2p^2)$ olur ve $q^2 - 2p^2 = \pm 1$ iken tam sayıdır. $t = 2/3$ için $q^2 - 2p^2 = 1$ ve nokta $(17, 12)$'dir. $t = 5/7$ için $q^2 - 2p^2 = -1$ ve nokta $(-99, -70)$'dir.
:::

::: solution exr:dio-three-z
$(x, y, z)$, $(0, 0, 0)$'dan farklı bir çözüm olsun. O zaman $z \neq 0$'dır, çünkü $x^2 + y^2 = 0$ ise $x = y = 0$ olur. 3 modülünde $x^2 + y^2 \equiv 0$ olur. Kareler 3 modülünde 0 ve 1'dir, yani $3 \mid x$ ve $3 \mid y$. O zaman $9 \mid 3z^2$, yani $3 \mid z$ ve $(x/3, y/3, z/3)$, daha küçük bir $|z| > 0$ ile bir çözümdür. $h = |z|$ ile @prop:dio-descent gereğince böyle bir çözüm yoktur.
:::

::: solution exr:dio-cube-plus-one
Denklemi $x^3 = y^2 + 1$ diye yazın. $y$ tek sayıysa $x$ çifttir ve $8 \mid x^3$, ama $y^2 + 1 \equiv 2 \pmod 4$. Demek ki $y$ çifttir. $\mathbb{Z}[i]$ içinde $(y + i)(y - i) = x^3$. Bir ortak bölen $2i = -i(1 + i)^2$'yi böler. $1 + i$, $y + i$'yi bölseydi 2, tek sayı olan $y^2 + 1$ normunu bölerdi. Bu yüzden çarpanlar aralarında asaldır ve $y + i$ tersinir bir elemanla bir küpün çarpımıdır. $\pm 1$, $\pm i$ tersinir elemanları küptür, yani $y + i = (a + bi)^3$. $i$'nin katsayısı $b(3a^2 - b^2) = 1$ verir. $b = 1$ ise $3a^2 = 2$ olur, imkânsız. $b = -1$ ise $a = 0$ olur, yani $y = a^3 - 3ab^2 = 0$ ve $x = 1$.
:::

::: solution exr:dio-berggren
1. Yerine koyun: $B(a, -b, c) = (a - 2b + 2c, 2a - b + 2c, 2a - 2b + 3c) = A(a, b, c)$ ve $C$ için de aynı biçimde. $B(a', b', c')$'yi açmak $(a, b, c)$ verir.
2. Açmak $a'^2 + b'^2 - c'^2 = a^2 + b^2 - c^2 = 0$ verir. $c < a + b$ olduğu için $c' = 3c - 2(a + b) < c$. $(a + b)^2 = c^2 + 2ab \leq 2c^2$ olduğu için $a + b \leq \sqrt 2 c < \frac32 c$, yani $c' > 0$.
3. $a' \equiv a \pmod 2$, bu yüzden $a'$ tek sayıdır. Dönüşümlerin tam sayı terslerinin olması nedeniyle $\gcd(a', b', c') = \gcd(a, b, c) = 1$. $b' = 0$ ise $|a'| = c' = 1$ olur ve $B(\pm 1, 0, 1)$ ya $(3, 4, 5)$ ya da $(1, 0, 1)$'dir, ikisi de dışarıda bırakılmıştır. $a' < 0$ ve $b' < 0$ ise $|a'| + |b'| = 4c - 3(a + b)$. $a'^2 + b'^2 = c'^2$ olduğu için bu en az $c' = 3c - 2(a + b)$'dir, bu da $c \geq a + b$ verir, bir çelişkidir.
4. 3\. madde gereğince, $a'$ ve $b'$ sayılarının işaretlerine göre $(a, b, c)$ üçlüsü $B(a', b', c')$, $A(a', -b', c')$ ya da $C(-a', b', c')$ olur. Ebeveynin bileşenleri pozitiftir, ilk bileşeni tek sayıdır ve hipotenüsü daha küçüktür. Tekrarlarsak ebeveyni olmayan bir üçlüye ulaşırız ve bu yalnızca $(3, 4, 5)$ olabilir. Yani her üçlü ağaçtadır. Ebeveyn ve dönüşüm, $a'$ ve $b'$ sayılarının işaretleriyle belirlenir, bu yüzden $(3, 4, 5)$'ten yol tektir ve her üçlü bir kez görünür.
:::

::: solution exr:dio-sqrt-minus-two
Bölme @sec:dio-cubic kısmında yapıldı: $N(\rho) \leq \frac34 N(\beta) < N(\beta)$. Böylece Öklid algoritması sona erer ve sıfırdan farklı son kalan $\delta$, $\delta = \mu\alpha + \nu\beta$ olan bir en büyük ortak bölendir. Bir $\pi$ asalı $\alpha\beta$'yı bölüp $\alpha$'yı bölmüyorsa, tersinir bir eleman farkıyla $1 = \mu\alpha + \nu\pi$ olur ve $\pi$, $\beta = \mu\alpha\beta + \nu\pi\beta$'yı böler. Tek türlü çarpanlara ayırma, $\mathbb{Z}$'de olduğu gibi norm üzerinden tümevarımla çıkar. Son olarak $\alpha\beta = \gamma^3$ ve $\alpha$, $\beta$ aralarında asal ise, $\gamma$'nın her asalı $\alpha$ ve $\beta$'dan yalnızca birini böler, bu yüzden $\alpha$ içindeki her asalın üssü 3'ün katıdır. Dolayısıyla bir $\kappa$ için $\alpha = \pm \kappa^3$ ve $\pm 1 = (\pm 1)^3$.
:::

::: solution exr:dio-catalan
Mihăilescu, $x, y, a, b \geq 2$ tam sayılarında $x^a - y^b = 1$ denkleminin tek çözümünün $3^2 - 2^3 = 1$ olduğunu ispatladı. $b = 2$ ise denklem $x^a = y^2 + 1$ olur ve Lebesgue bunu @exr:dio-cube-plus-one alıştırmasındaki gibi $\mathbb{Z}[i]$ içinde çözdü. $a = 2$ ise denklem $x^2 = y^b + 1$ olur, $(x - 1)(x + 1) = y^b$ diye çarpanlarına ayrılır ve 1965'te çözüldü. Tek sayı olan $p$ ve $q$ asal üsleri için Mihăilescu, $p$. dereceden birim köklerin siklotomik cisminde çalıştı. Bu cismin sınıf grubu üzerine Stickelberger teoremini kullandı ve önce $p^{q - 1} \equiv 1 \pmod{q^2}$ ve $q^{p - 1} \equiv 1 \pmod{p^2}$ olduğunu ispatladı [@mihailescu2004].
:::

::: solution exr:dio-wiles
Wiles, $\mathbb{Q}$ üzerindeki her yarı kararlı eliptik eğrinin modüler olduğunu ispatladı [@wiles1995]. $p \geq 5$ asal olmak üzere $a^p + b^p = c^p$ ise, Frey'in $y^2 = x(x - a^p)(x + b^p)$ eğrisi, işaretler ve sıra uygun seçildiğinde yarı kararlıdır. Ribet bu eğrinin modüler olamayacağını ispatladı, bu yüzden böyle bir çözüm yoktur. Wiles'ın ispatı, Galois temsillerinin deformasyon halkasını bir Hecke halkasıyla karşılaştırır. Bu karşılaştırmanın bir adımında bir boşluk vardı. Taylor ve Wiles'ın makalesi Hecke halkalarının gereken cebirsel özelliğe sahip olduğunu ispatlar ve bu boşluğu kapatır [@taylorwiles1995].
:::

::: solution exr:dio-mordell-table
$|x| \leq 10^4$ için $k$'nin 100 değerinden 42'sinde liste boştur. En çok nokta $k = 17$'ye aittir: on altı nokta, $x = -2, -1, 2, 4, 8, 43, 52, 5234$ ve $y$'nin iki işareti ile. En büyük $x$, $k = 24$ için $8158$'dir: $8158^3 + 24 = 736\,844^2$. Arama, boş listelerin gerçekten boş olduğunu gösteremez.
:::
