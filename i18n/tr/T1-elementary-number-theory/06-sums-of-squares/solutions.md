---
title: Çözümler
source: content/T1-elementary-number-theory/06-sums-of-squares/solutions.md
source_hash: "2c51a0b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sqs-two-primes
1. $29 = 5^2 + 2^2$, $37 = 6^2 + 1^2$ ve $41 = 5^2 + 4^2$.
2. $x = 1$ ve $y = 4$ uygundur, çünkü $4 \cdot 1 = 4$ olur. O zaman $1^2 + 4^2 = 17$ olur.
3. Thue lemması yine geçerlidir, ama hiçbir $a$ için $a^2 \equiv -1 \pmod p$ olmaz, bu yüzden $p \mid x^2 + y^2$ olmasını hiçbir şey zorunlu kılmaz.
:::

::: answer chk:sqs-two-all
1. $13 = 3^2 + 2^2$ ve $17 = 4^2 + 1^2$ ile özdeşlik $(12 - 2)^2 + (3 + 8)^2 = 10^2 + 11^2$ ve $(12 + 2)^2 + (3 - 8)^2 = 14^2 + 5^2$ verir.
2. $90 = 2 \cdot 3^2 \cdot 5 = 9^2 + 3^2$ iki karenin toplamıdır. $91 = 7 \cdot 13$ ve $92 = 2^2 \cdot 23$ değildir, çünkü 7 ve 23 birinci kuvvette görünür.
3. $50 = 2 \cdot 5^2$, bu yüzden $r_2(50) = 4 \cdot 3 = 12$ olur. İkililer $(7, 1)$ ve $(5, 5)$'tir; işaretler ve sıra ile birincisi 8, ikincisi 4 gösterim verir.
:::

::: answer chk:sqs-gaussian
1. $N(3 + 4i) = 25$ ve $3 + 4i = (2 + i)^2$ olur; burada $2 + i$'nin normu 5 asalıdır.
2. $2 = -i (1 + i)^2$ ve $13 = (3 + 2i)(3 - 2i)$ Gauss asalı değildir. 3 ve 7 Gauss asalıdır, çünkü ikisi de $\equiv 3 \pmod 4$'tür.
3. $(7 + 5i)/(2 + i) = (19 + 3i)/5 = 3.8 + 0.6i$, bu yüzden $\kappa = 4 + i$ ve $\rho = 7 + 5i - (4 + i)(2 + i) = -i$ olur; kalanın normu $1 \leq 5/2$'dir.
:::

::: answer chk:sqs-four
1. $15 = 3^2 + 2^2 + 1^2 + 1^2$, $23 = 3^2 + 3^2 + 2^2 + 1^2$ ve $30 = 5^2 + 2^2 + 1^2 + 0^2$.
2. $x = 1$, $y = 3$ için $1 + 9 + 1 = 11$ olur.
3. $r_4(3) = 8(1 + 3) = 32$. Dörtlüler, 0'ın dört yerden birinde olduğu $(\pm 1, \pm 1, \pm 1, 0)$ dörtlüleridir ve $4 \cdot 8 = 32$.
:::

## Alıştırmalar

::: solution exr:sqs-write
$97 = 9^2 + 4^2$, $221 = 14^2 + 5^2 = 11^2 + 10^2$ ve $1000 = 30^2 + 10^2 = 26^2 + 18^2$. Dört kare için $31 = 5^2 + 2^2 + 1^2 + 1^2$ ve $60 = 7^2 + 3^2 + 1^2 + 1^2$.
:::

::: solution exr:sqs-criterion
$98 = 2 \cdot 7^2 = 7^2 + 7^2$ iki karenin toplamıdır. $99 = 3^2 \cdot 11$ değildir, çünkü $11 \equiv 3$ bir kez görünür. $125 = 5^3 = 11^2 + 2^2 = 10^2 + 5^2$ iki karenin toplamıdır. $147 = 3 \cdot 7^2$ ve $1001 = 7 \cdot 11 \cdot 13$ değildir.
:::

::: solution exr:sqs-factor
$2 = -i (1 + i)^2$, $5 = (2 + i)(2 - i)$, $13 = (3 + 2i)(3 - 2i)$ ve $65 = (2 + i)(2 - i)(3 + 2i)(3 - 2i)$. Normu 65 olan bir eleman, normu 5 olan bir çarpan ile normu 13 olan bir çarpan alır. Tersinir elemanlar ve eşlenik alma farkıyla bunlar $(2 + i)(3 + 2i) = 4 + 7i$ ve $(2 + i)(3 - 2i) = 8 - i$ olur. Böylece $65 = 7^2 + 4^2 = 8^2 + 1^2$ olur ve başka bir yol yoktur.
:::

::: solution exr:sqs-r2-325
$325 = 5^2 \cdot 13$, bu yüzden $r_2(325) = 4 \cdot 3 \cdot 2 = 24$ olur. Gösterimler $18^2 + 1^2$, $17^2 + 6^2$ ve $15^2 + 10^2$'dir. Her birinde $x > y > 0$ olduğundan her biri 8 işaretli ve sıralı ikili verir ve $3 \cdot 8 = 24$.
:::

::: solution exr:sqs-gcd
İlk bölme $5 + 12i = (3 + i)(3 + 4i) - 3i$ verir. İkincisi $3 + 4i = (-1 + i)(-3i) + i$ verir, sonra $-3i = -3 \cdot i$ ve kalan 0 olur. Yani en büyük ortak bölen tersinir bir eleman olan $i$'dir ve iki sayı aralarında asaldır. Bu, çarpanlara ayırmalarla uyuşur: $3 + 2i$ ve $2 + i$'nin normları farklıdır (13 ve 5), bu yüzden ilişkili elemanlar değildir ve iki sayının ortak bir Gauss asalı yoktur.
:::

::: solution exr:sqs-rational
$n = (a/c)^2 + (b/c)^2$ yazın; burada $a, b$ tam sayı ve $c \geq 1$. O zaman $n c^2 = a^2 + b^2$ olur. @thm:sqs-two-squares gereğince, $q \equiv 3 \pmod 4$ olan her asal $a^2 + b^2$'nin asal çarpanlara ayrılışında çift üsle yer alır. $c^2$'ninkinde de çift üsle yer alır, bu yüzden $n$'ninkinde de çift üsle yer alır. Aynı teorem gereğince $n$, iki tam sayı karesinin toplamıdır.
:::

::: solution exr:sqs-hypotenuse
$p = x^2 + y^2$ yazın. O zaman $p^2 = (x^2 - y^2)^2 + (2xy)^2$ olur ve iki terim de sıfırdan farklıdır, çünkü $p$ tek sayı olan bir asaldır, bu yüzden $x \neq \pm y$ ve $xy \neq 0$ olur. $13 = 3^2 + 2^2$ için üçgen $5, 12, 13$'tür. $29 = 5^2 + 2^2$ için $21, 20, 29$'dur. 7 için bir üçgen, $a, b > 0$ olmak üzere $49 = a^2 + b^2$ verirdi. @lem:sqs-divides-both gereğince $7 \mid a$ ve $7 \mid b$ olur, bu yüzden bunlardan biri 0 olur. Yani böyle bir üçgen yoktur.
:::

::: solution exr:sqs-uniqueness
$p = 2$ için iddia açıktır, o hâlde $p$ tek sayı olsun. Birinci ispat: $a + bi$ ve $c + di$'nin normu $p$ asalıdır, bu yüzden ikisi de Gauss asalıdır. $(a + bi)(a - bi) = (c + di)(c - di)$ eşitliğinden ve tek türlü çarpanlara ayırmadan, $c + di$, $a + bi$ ya da $a - bi$'nin tersinir bir elemanla çarpımıdır. $\pm 1$ ve $\pm i$ ile çarpmak yalnızca işaretleri değiştirir ve iki kısmın yerini değiştirir, bu yüzden $\{c^2, d^2\} = \{a^2, b^2\}$ olur.

İkinci ispat: $p$ modülünde $b^2 \equiv -a^2$ ve $d^2 \equiv -c^2$ olur, bu yüzden $(ac + bd)(ac - bd) = a^2 c^2 - b^2 d^2 \equiv a^2 c^2 - a^2 c^2 = 0$ olur. @prop:sqs-brahmagupta özdeşliğinden $p^2 = (ac + bd)^2 + (ad - bc)^2 = (ac - bd)^2 + (ad + bc)^2$ elde edilir. $p \mid ac + bd$ olduğunu varsayalım. $|ac + bd| \leq p$ olduğundan ya $ac + bd = \pm p$ ve $ad = bc$ olur ya da $ac + bd = 0$ olur. $(a, b)$ ve $(c, d)$ vektörleri aynı uzunluktadır, bu yüzden birinci durumda $(c, d) = \pm (a, b)$, ikincide $(c, d) = \pm (-b, a)$ olur. $p \mid ac - bd$ durumu, $d$ yerine $-d$ konarak aynı biçimde çözülür. Böylece $p$'nin $(\pm a, \pm b)$ ve $(\pm b, \pm a)$ olmak üzere 8 gösterimi vardır ve başka gösterimi yoktur. $a \neq \pm b$ ve $ab \neq 0$ olduğundan bunlar birbirinden farklıdır.
:::

::: solution exr:sqs-x2-2y2
$p = x^2 + 2y^2$ tek sayı ise $x$ tek sayıdır ve $x^2 \equiv 1 \pmod 8$ olur, oysa $2y^2$, 8 modülünde $0$ ya da $2$'dir. Yani $p \equiv 1$ ya da $3 \pmod 8$ olur. Tersine, bu $p$'ler için tamamlayıcı yasalar $\left(\frac{-2}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{2}{p}\right) = 1$ verir. $a^2 \equiv -2$ olacak biçimde bir $a$ seçin ve Thue lemmasını uygulayın: $0 < |x|, |y| < \sqrt p$ olmak üzere $ax \equiv y$ olur. O zaman $y^2 + 2x^2 \equiv (a^2 + 2) x^2 \equiv 0 \pmod p$ ve $0 < y^2 + 2x^2 < 3p$ olur. Bu toplam $p$'ye eşitse işimiz biter. $2p$'ye eşitse $y$ çifttir, $y = 2y'$ ve $p = x^2 + 2y'^2$ olur.
:::

::: solution exr:sqs-sqrt-minus-5
Norm, $\mathbb{Z}[i]$'de olduğu gibi çarpımsaldır. Normlar $N(2) = 4$, $N(3) = 9$ ve $N(1 \pm \sqrt{-5}) = 6$'dır. $\pm 1$ ve $\pm$ sayının kendisi olmayan bir bölenin normu 2 ya da 3 olurdu. Ama $a^2 + 5b^2 = 2$ ya da $3$'ün çözümü yoktur, çünkü $b = 0$ zorunludur ve 2, 3 kare değildir. 2 sayısı $\pm (1 \pm \sqrt{-5})$ değildir, bu yüzden 6'nın iki çarpanlara ayrılışı farklıdır. Kalanlı bölme bozulur: $\alpha = 1 + \sqrt{-5}$ ve $\beta = 2$ için en yakın dört aday $\kappa = 0, 1, \sqrt{-5}, 1 + \sqrt{-5}$'in hepsi normu 6 olan, yani $N(2) = 4$'ten büyük bir kalan verir. Kenarları 1 ve $\sqrt 5$ olan dikdörtgen, yuvarlama adımı için fazla uzundur.
:::

::: solution exr:sqs-descent
Daha fazlasını ispatlarız: her $k \geq 1$ için $x^2 + y^2 + z^2 = 2^k xyz$ denkleminin bir çözümünde $x, y, z$'nin hepsi çifttir. Sağ taraf çifttir, bu yüzden $x, y, z$ arasında çift sayıda tek sayı vardır. İkisi tek sayı ise sol taraf 4 modülünde $2$'dir, oysa üçüncü sayı çift olduğundan sağ taraf $2^{k+1} \geq 4$'e bölünür. Demek ki üçü de çifttir ve $(x/2, y/2, z/2)$, $2^k$ yerine $2^{k+1}$ yazılmış denklemi sağlar. Tümevarımla, her $m$ için $2^m$, $x, y, z$'yi böler, bu yüzden $x = y = z = 0$ olur.
:::

::: solution exr:sqs-zagier
$s' = \iota(s) = (x', y', z')$ yazın. Birinci durumda $x' = x + 2z > 2z = 2y'$, bu yüzden $s'$ üçüncü durumdadır. Üçüncü durumda $x' = x - 2y < x - 2y + z = y' - z'$, bu yüzden $s'$ birinci durumdadır. İkinci durumda $x' = 2y - x < 2y = 2y'$ ve $y' - z' = 2y - x - z < x'$, bu yüzden $s'$ ikinci durumdadır. Şimdi formülleri iki kez uygulayın. Birinci durumdan $\iota(s') = (x' - 2y', x' - y' + z', y') = (x, y, z)$. Üçüncüden $\iota(s') = (x' + 2z', z', y' - x' - z') = (x, y, z)$. İkinciden $\iota(s') = (2y - (2y - x), y, (2y - x) - y + (x - y + z)) = (x, y, z)$.

$p = 29$ için $S = \{(1, 1, 7), (1, 7, 1), (3, 1, 5), (3, 5, 1), (5, 1, 1)\}$. Yer değiştirme $(5, 1, 1)$ noktasını sabit tutar ve $29 = 5^2 + 2^2$ olur.
:::

::: solution exr:sqs-liouville
$(a + b)^4 + (a - b)^4 = 2a^4 + 12 a^2 b^2 + 2b^4$ olduğundan sağ taraf $6 \sum a_i^4 + 12 \sum_{i < j} a_i^2 a_j^2$ olur, çünkü her $a_i$ üç ikilide bulunur. Bu, $6 (\sum a_i^2)^2$'dir. Yani $m$ dört karenin toplamı ise $6m^2$, 12 dördüncü kuvvetin toplamıdır. Şimdi $0 \leq r \leq 5$ olmak üzere $n = 6N + r$ yazın ve @thm:sqs-four-squares gereğince $N = m_1^2 + m_2^2 + m_3^2 + m_4^2$. Her $m_i$ yine dört karenin toplamıdır, bu yüzden $6N = \sum 6 m_i^2$, 48 dördüncü kuvvetin toplamıdır ve $r$, $r$ tane $1^4$'ün toplamıdır. Toplamda en çok 53 dördüncü kuvvet gerekir.
:::

::: solution exr:sqs-count
İki yöntem de $10^6$'ya kadar $216\,341$ tane iki kare toplamı bulur. Ölçüt, bir kalburdan her $n$'nin en küçük asal çarpanını, sonra $\equiv 3 \pmod 4$ olan asalların üslerini ister. `squares` paketinin `TestCount` testi birinci sayımı yapar. $10^6 / \sqrt{\log 10^6} \approx 269\,040$ olduğundan oran yaklaşık $0.80$'dir. Yani iki kare toplamları $x$'ten biraz daha hızlı seyrekleşir, yaklaşık $1/\sqrt{\log x}$ çarpanı kadar.
:::
