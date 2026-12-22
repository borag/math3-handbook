---
title: Çözümler
source: content/T1-elementary-number-theory/01-integers-mod-n/solutions.md
source_hash: "0d16fe61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:zn-residues
1. Evet. 7 modülündeki kalanlar $1, 3, 5, 0, 2, 4, 6$'dır, yani her sınıftan birer tane.
2. Sıfır bölenler 3, 5, 6, 9, 10 ve 12'dir, yani 15 ile ortak çarpanı olan sınıflar. $6b \equiv 0$ denkliğinden $5 \mid 2b$ bulunur, dolayısıyla $5 \mid b$ olur ve $b = 5$ ya da $b = 10$ çıkar.
3. $5r + 2$ için evet, @prop:zn-shift-scale gereğince, çünkü $\gcd(5, 12) = 1$. $4r + 2$ için hayır: bu kümenin değerleri 12 modülünde yalnızca 2, 6 ve 10'dur.
:::

::: answer chk:zn-units
1. 18 modülündeki tersinir elemanlar 1, 5, 7, 11, 13 ve 17'dir. Çiftler $5 \cdot 11 = 55 \equiv 1$ ve $7 \cdot 13 = 91 \equiv 1$'dir. 1 ve 17 tersinir elemanları kendi kendilerinin tersidir.
2. 13'ten çıkan kiriş 17'de biter ve $13 \cdot 17 = 221 = 11 \cdot 20 + 1$.
3. 24 modülünde her tersinir eleman için $a^2 \equiv 1$ olur; 11 için $121 = 5 \cdot 24 + 1$. Böylece $11^{1001} = (11^2)^{500} \cdot 11 \equiv 11 \pmod{24}$.
:::

::: answer chk:zn-linear
1. $d = \gcd(15, 35) = 5$ sayısı 25'i böler, bu yüzden beş çözüm vardır. 5'e bölün: $3x \equiv 5 \pmod 7$ olur ve $3^{-1} \equiv 5$ olduğundan $x \equiv 25 \equiv 4 \pmod 7$ bulunur. Çözümler 4, 11, 18, 25 ve 32'dir.
2. Ancak ve ancak $\gcd(8, 12) = 4$ sayısı $b$'yi bölüyorsa, yani 12 modülünde $b \equiv 0$, 4 ya da 8 ise.
3. Taraf tarafa toplayınca $2x \equiv 4$ olur, dolayısıyla $x \equiv 2$ ve sonra $y \equiv 1$ bulunur.
:::

::: answer chk:zn-crt
1. $\rho(7) = (1, 2)$. $(2, 3)$ için $x \equiv 2 \pmod 3$ ve $x \equiv 3 \pmod 5$ gerekir, yani $x = 8$ olur; @fig:zn-crt-units içindeki resimde 2 satırı ile 3 sütunundaki gibi.
2. $105 = 3 \cdot 5 \cdot 7$ olduğundan ve her asal modülünde iki kök bulunduğundan $2^3 = 8$ kök vardır.
3. $g = \gcd(9, 12) = 3$ sayısı $5 - 2$'yi böler. $x = 2 + 9t$ alın; o zaman $9t \equiv 3 \pmod{12}$, dolayısıyla $3t \equiv 1 \pmod 4$ ve $t \equiv 3$ olur. Böylece $x \equiv 29 \pmod{36}$ olur.
:::

::: answer chk:zn-lagrange
1. 7 modülünde $x(x + 1) \equiv 0$ denkliğinin iki kökü vardır: 0 ve 6. 6 modülünde $x(x + 1)$ her zaman çifttir ve $x \equiv 0$ ya da $2 \pmod 3$ olduğunda 3'ün katıdır. Böylece dört kök vardır: 0, 2, 3 ve 5.
2. Wilson teoremine göre $16! \equiv -1 \equiv 16 \pmod{17}$. $16 \equiv -1$ olduğundan $15! \equiv (-1)/(-1) = 1$ olur.
3. $x^3 - x = (x - 1) x (x + 1)$ üç ardışık tam sayının çarpımıdır, dolayısıyla 2'nin ve 3'ün katıdır. Lagrange teoremi asal bir modül ister ve 6 asal değildir.
:::

::: answer chk:zn-hensel
1. $f(2) = 5$, yani $c = 1$ ve $f'(2) = 4 \equiv -1$. Böylece $t \equiv 1$ olur ve kök 7'dir: $7^2 + 1 = 50$.
2. 4 modülünde kökler $\pm 1$'dir, 9 modülünde de $\pm 1$. Dört ikili 36 modülünde 1, 17, 19 ve 35'i verir.
3. Türev $2x$, $x = 0$ noktasında 0'dır, bu yüzden kök basit değildir. Gerçekten de $x^2 \equiv 0 \pmod{p^2}$ denkliğinin $0, p, \dots, (p - 1)p$ biçiminde $p$ kökü vardır.
:::

::: answer chk:zn-computing
1. $1000 = (1111101000)_2$ sayısının 10 basamağı vardır ve bunların 6'sı 1'dir; yani 9 kare alma ve 5 çarpma yapılır.
2. Kalanlar $26, 11, 4, 3, 1, 0$ ve katsayılar $0, 1, -2, 5, -7, 26$'dır. Böylece $11^{-1} \equiv -7 \equiv 19 \pmod{26}$; kontrol: $11 \cdot 19 = 209 = 8 \cdot 26 + 1$.
3. $x = 1$, $M = 4$ ile başlayın. O zaman $v \equiv (2 - 1) \cdot 4^{-1} \equiv 4 \pmod 5$, yani $x = 17$, $M = 20$ olur. Sonra $v \equiv (3 - 17) \cdot 20^{-1} \equiv 4 \cdot 5 \equiv 2 \pmod 9$, yani 180 modülünde $x = 17 + 40 = 57$ bulunur.
:::

## Alıştırmalar

::: solution exr:zn-inverses
$7^{-1} \equiv 9 \pmod{31}$, çünkü $63 = 2 \cdot 31 + 1$. @chk:zn-computing içindeki gibi $11^{-1} \equiv 19 \pmod{26}$. $9^{-1} \equiv 9 \pmod{40}$, çünkü $81 = 2 \cdot 40 + 1$. 12'nin ise 30 modülünde tersi yoktur, çünkü $\gcd(12, 30) = 6$.
:::

::: solution exr:zn-solve-linear
1. $5^{-1} \equiv 7 \pmod{17}$, dolayısıyla $x \equiv 21 \equiv 4$. $12x \equiv 18 \pmod{30}$ için $d = 6$ ve $2x \equiv 3 \pmod 5$ olur, yani $x \equiv 4 \pmod 5$: çözümler 4, 9, 14, 19, 24 ve 29'dur (@pit:zn-divide-modulus). $14x \equiv 9 \pmod{21}$ için $d = 7$ sayısı 9'u bölmez, bu yüzden çözüm yoktur.
2. $d = \gcd(a, n)$ olsun. O zaman ancak ve ancak $\frac{n}{d} \mid \frac{a}{d}(b - c)$ ise $n \mid a(b - c)$ olur. $\gcd(a/d, n/d) = 1$ olduğundan bu da ancak ve ancak $\frac{n}{d} \mid b - c$ ise doğrudur (@lem:div-coprime-divides).
:::

::: solution exr:zn-small-tables
Yalnızca 0 içeren 0'ın satırını ve sütununu atlayın. 5 modülünde 1, 2, 3, 4'ün satırları şöyledir: $1, 2, 3, 4$; $2, 4, 1, 3$; $3, 1, 4, 2$; $4, 3, 2, 1$. Dört sınıfın hepsi tersinir elemandır; $2 \cdot 3 = 1$'dir, 1 ve 4 ise kendi kendilerinin tersidir. 6 modülünde 1'den 5'e kadar sayıların satırları şöyledir: $1, 2, 3, 4, 5$; $2, 4, 0, 2, 4$; $3, 0, 3, 0, 3$; $4, 2, 0, 4, 2$; $5, 4, 3, 2, 1$. Tersinir elemanlar 1 ve 5'tir, her biri kendi kendisinin tersidir; 2, 3 ve 4 sıfır bölenlerdir.
:::

::: solution exr:zn-residue-systems
1. Evet: $8k \equiv k \pmod 7$, yani kalanlar $0, 1, \dots, 6$'dır.
2. Hayır: kalanlar $1, 4, 2, 2, 4, 1, 0$'dır ve 3, 5 ile 6 eksik kalır.
3. Evet: aralarındaki farklar mutlak değerce en çok 6 olan yedi sayıdır, dolayısıyla hiçbir ikisi denk değildir.
:::

::: solution exr:zn-crt-noncoprime
1. $\gcd(12, 18) = 6$ sayısı $11 - 5$'i böler. $x = 5 + 12t$ alın; o zaman $12t \equiv 6 \pmod{18}$, yani $2t \equiv 1 \pmod 3$ ve $t \equiv 2$ olur. Böylece $x \equiv 29 \pmod{36}$.
2. $\gcd(10, 15) = 5$ sayısı $8 - 3$'ü böler. $x = 3 + 10t$ alın; o zaman $10t \equiv 5 \pmod{15}$, yani $t \equiv 2 \pmod 3$ olur. Böylece $x \equiv 23 \pmod{30}$.
3. $\gcd(6, 4) = 2$ sayısı $2 - 1$'i bölmez: $x$ hem tek hem çift olmak zorunda kalırdı. Çözüm yoktur.
:::

::: solution exr:zn-square-roots-of-one
1. Kökler $p^k \mid (x - 1)(x + 1)$ koşulunu sağlar. İki çarpanın farkı 2'dir, bu yüzden tek sayı olan $p$ asalı bunlardan en çok birini böler ve $p^k$ o çarpanı böler. Böylece $x \equiv 1$ ya da $x \equiv -1$ olur, bunlar iki farklı sınıftır.
2. 2 modülünde kök 1'dir, 4 modülünde kökler 1 ve 3'tür. $k \geq 3$ olsun. Bir $x$ kökü tek sayıdır, dolayısıyla $x - 1$ ve $x + 1$ çifttir ve bunlardan biri $2$ ile bir tek sayının çarpımıdır. Böylece $2^k$ çarpımı ancak ve ancak $2^{k-1}$ diğer çarpanı bölüyorsa, yani $x \equiv \pm 1 \pmod{2^{k-1}}$ ise böler. Bu, $2^k$ modülünde $1$, $-1$, $1 + 2^{k-1}$ ve $-1 + 2^{k-1}$ olmak üzere dört sınıf verir.
3. @prop:zn-root-count gereğince $N(n) = 2^r c$ olur; burada $r$, $n$'yi bölen ve tek sayı olan asalların sayısıdır. $c$ çarpanı, $n$'deki 2'nin üssü 0, 1, 2 ya da en az 3 olduğunda sırasıyla 1, 1, 2 ya da 4'tür. Örneğin @fig:zn-root-counts içindeki resimde olduğu gibi $N(60) = 2^2 \cdot 2 = 8$.
:::

::: solution exr:zn-wilson-13
Wilson teoremine göre $10! \equiv -1 \equiv 10 \pmod{11}$. 13 modülünde @fig:zn-wilson-pairs içindeki resimdeki ikililerin çarpımı 1'dir, bu yüzden $12! \equiv 1 \cdot 12 \equiv 12 \equiv -1$ olur. Sonra $11! \cdot 12 \equiv -1$ ve $12 \equiv -1$ olduğundan $11! \equiv 1 \pmod{13}$ bulunur.
:::

::: solution exr:zn-half-factorial
$(p - 1)! = \prod_{k=1}^{h} k (p - k)$ içinde her $p - k \equiv -k$ olur. Böylece $-1 \equiv (p - 1)! \equiv (-1)^h (h!)^2$ ve $(h!)^2 \equiv (-1)^{h+1} = (-1)^{(p+1)/2}$ bulunur. $p \equiv 1 \pmod 4$ için $(p + 1)/2$ tek sayıdır, dolayısıyla $x = h!$ için $x^2 \equiv -1$ olur. $p = 13$ için $6! = 720 \equiv 5$ ve gerçekten de $25 = 26 - 1$.
:::

::: solution exr:zn-many-roots
1. Kökler 0, 1, 3 ve 4'tür: $3^2 = 9 \equiv 3$ ve $4^2 = 16 \equiv 4$. 6 modülünde $x(x - 1) \equiv 0$ denkliği iki çarpan da sıfırdan farklıyken sağlanabilir, çünkü 6'nın sıfır bölenleri vardır.
2. $2x^2 + 2x = 2x(x + 1)$ polinomu her $x$ için 4'ün katıdır, çünkü $x(x + 1)$ çifttir. Bu polinomun 4 modülündeki derecesi 2'dir. Lagrange teoremi asal bir modül ister ve 4 asal değildir.
:::

::: solution exr:zn-idempotents
10 modülünde: 0, 1, 5, 6. 12 modülünde: 0, 1, 4, 9. 30 modülünde: 0, 1, 6, 10, 15, 16, 21, 25. Bir $p^k$ asal kuvveti modülünde $p^k \mid e(e - 1)$ olur ve $p$ aralarında asal $e$ ile $e - 1$ çarpanlarından en çok birini böler, bu yüzden $e \equiv 0$ ya da $1$ olur. Bunlar, $r$ asal kuvvetin her biri modülünde $x^2 - x$'in iki köküdür; dolayısıyla @prop:zn-root-count gereğince $n$ modülünde $2^r$ kök vardır.
:::

::: solution exr:zn-power-chain
1. $23 = (10111)_2$: 4 kare alma ve 3 çarpma, toplam 7 çarpım. $1000 = (1111101000)_2$: 9 kare alma ve 5 çarpma.
2. $x^2$, $x^3 = x^2 x$, $x^5 = x^3 x^2$, $x^{10}$, $x^{20}$ ve $x^{23} = x^{20} x^3$.
3. $\varphi(100) = 40$ ve $2002 = 40 \cdot 50 + 2$, dolayısıyla $3^{2002} \equiv 3^2 = 9$ olur. $2002 = (11111010010)_2$ ile ardışık kare alma 10 kare alma ve 6 çarpma yapar ve yine 9'u verir.
:::

::: solution exr:zn-hensel-singular
3 modülünde Fermat teoremi gereğince $x^3 \equiv x$ olur, bu yüzden tek kök 1'dir. 9 modülünde 1, 4, 7'nin küpleri $1, 64, 343$'tür ve hepsi $\equiv 1$'dir; diğer sınıflar 3 modülünde 1'e indirgenmez. Böylece kökler 1, 4 ve 7'dir. 27 modülünde $f(1) = 0$ sayısı 27'nin katıdır, ama $f(4) = 63$ ve $f(7) = 342$ değildir. Böylece kökler 1'in yükseltmeleri olan 1, 10 ve 19'dur. $3x^2$ türevi 3 modülünde $\equiv 0$ olduğundan 1 kökü basit değildir ve $a + 3^j t$ sınıflarının hepsi kök olur ya da hiçbiri olmaz.
:::

::: hint exr:zn-wolstenholme
$k$ ile $p - k$'yi eşleştirin: $\frac{1}{k} + \frac{1}{p-k} = \frac{p}{k(p - k)}$. Böylece toplam, $p$ ile $S = \sum_{k=1}^{(p-1)/2} \frac{1}{k(p - k)}$ sayısının çarpımıdır ve $p$'nin $S$'nin payını böldüğünü göstermek yeter. $p$ modülünde $k(p - k) \equiv -k^2$ olur, dolayısıyla $S \equiv -\frac{1}{2} \sum_{k=1}^{p-1} k^{-2}$ olur. $k$ tersinir elemanların hepsini dolaştıkça $k^{-1}$ de hepsini dolaşır ve $p \geq 5$ iken $\sum_{k=1}^{p-1} k^2 = (p - 1)p(2p - 1)/6 \equiv 0$ olur.
:::

::: solution exr:zn-product-of-units
Her tersinir elemanı tersiyle eşleyin. Tersi kendisi olmayan bir tersinir eleman, çarpımı 1 olan bir çiftte yer alır. Tersi kendisi olan bir tersinir eleman $x^2 \equiv 1$ denkliğinin bir köküdür ve her kök tersinir elemandır. Yani bütün tersinir elemanların çarpımı köklerin çarpımıdır. 15 modülünde kökler 1, 4, 11 ve 14'tür ve çarpımları $616 \equiv 1$'dir. 18 modülünde kökler 1 ve 17'dir ve çarpımları $17 \equiv -1$'dir.
:::

::: hint exr:zn-gauss-product
$n \geq 3$ için $x^2 \equiv 1$ denkliğinin bir $x$ kökü hiçbir zaman $-x$'e denk değildir, dolayısıyla kökler $x \cdot (-x) = -x^2 \equiv -1$ çarpımlı $\{x, -x\}$ çiftlerine ayrılır. Böylece çarpım $(-1)^{N(n)/2}$ olur. @exr:zn-square-roots-of-one gereğince ancak ve ancak $n = 4$, $p^k$ ya da $2p^k$ ise $N(n) = 2$ olur; diğer durumlarda $N(n)$, 4'ün katıdır.
:::

::: hint exr:zn-wilson-history
@prop:zn-fermat-factor önermesinde $x$ yerine $-x$ yazın. Tek sayı olan $p$ için $p - 1$ çift sayıdır, bu yüzden $(x + 1) \cdots (x + p - 1) \equiv x^{p-1} - 1$ katsayı katsayı doğrudur. Solda $x^{p-1-j}$'nin katsayısı $e_j$'dir, dolayısıyla $1 \leq j \leq p - 2$ için $e_j \equiv 0$ olur. Lagrange aynı denklikleri başka bir yolla buldu: $P(x) = (x + 1) \cdots (x + p - 1)$ için $(x + 1) P(x + 1)$ ile $(x + p) P(x)$'in katsayılarını karşılaştırdı [@weil1984]. Sonra $x = 1$ koyun: $P(1) = p!$ sayısı $p$'nin katıdır, dolayısıyla $1 + e_1 + \dots + e_{p-1} \equiv 0$ ve $(p - 1)! = e_{p-1} \equiv -1$ olur.
:::

::: solution exr:zn-roots-compute
$200$'ü aşmayan her $p^k$ asal kuvveti ve her $a$ için, $x^2 \equiv a$ koşulunu sağlayan $x$'leri $x$ üzerinde bir döngüyle sayın. $n = p_1^{k_1} \cdots p_r^{k_r}$ için $a$'ya ait sayı, $a \bmod p_i^{k_i}$ için bulunan sayıların çarpımıdır; bu, $n$ modülünde bütün $x$'ler üzerinde doğrudan bir döngüyle uyuşur. $x^2 \equiv 1$ denkliğinin en çok kökü, 16 kök, $n = 120 = 8 \cdot 3 \cdot 5$ ve $n = 168 = 8 \cdot 3 \cdot 7$ için vardır. Bir $x^2 \equiv a$ denkliğinin kök sayısı en çok 20'dir ve bu $n = 200$, $a = 25$ için olur: $x^2 \equiv 1 \pmod 8$ denkliğinin dört kökü ile $x^2 \equiv 0 \pmod{25}$ denkliğinin $0, 5, 10, 15, 20$ olmak üzere beş kökünün çarpımı.
:::
