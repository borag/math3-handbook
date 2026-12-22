---
title: $n$ modülünde karesel denklikler
source: content/T1-elementary-number-theory/03-quadratic-residues/05-qres-mod-n.md
source_hash: "aa8f4058"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, herhangi bir $n$ modülünde $a x^2 + b x + c \equiv 0$ denkliğini çözer. Çin kalan teoremi, @prop:zn-root-count önermesinde olduğu gibi problemi asal kuvvetlerine, tam kareye tamamlama ise $x^2 \equiv d$ denkliğine indirger.

## Tam kareye tamamlama

$p$ tek sayı olan bir asal ve $p \nmid a$ olsun. Denkliği $4a$ tersinir elemanıyla çarpın:
$$
4a(a x^2 + b x + c) = (2 a x + b)^2 - (b^2 - 4ac).
$$
Böylece, $D = b^2 - 4ac$ diskriminantı olmak üzere, $a x^2 + b x + c \equiv 0 \pmod p$ ancak ve ancak $y = 2ax + b$ sayısı $y^2 \equiv D$ koşulunu sağlıyorsa gerçekleşir. $2a$ bir tersinir eleman olduğundan her $y$ tek bir $x$ verir. Dolayısıyla çözüm sayısı $1 + \left(\frac{D}{p}\right)$'dir; bu, gerçek katsayılı ikinci dereceden denklemlerde çözüm sayısının $D$'nin işaretine bağlı olmasına benzer.

Örneğin $x^2 + x + 1 \equiv 0 \pmod 7$ denkliğinde $D = -3 \equiv 4 = 2^2$ olur. O zaman $2x + 1 \equiv \pm 2$ olur, yani $x \equiv 4$ ya da $x \equiv 2$. Gerçekten de $4^2 + 4 + 1 = 21$ ve $2^2 + 2 + 1 = 7$. $3x^2 + 5x + 1 \equiv 0 \pmod 7$ denkliğinde $D = 13 \equiv -1$ olur. Bu, 7 modülünde bir kalan olmayandır, bu yüzden denkliğin çözümü yoktur.

Formül 2'ye böldüğü için $p$'nin tek sayı olmasını ister. 2 modülünde $x = 0$ ve $x = 1$ değerlerini deneyin.

## Tek sayı olan asalların kuvvetleri

$p$ tek sayı olan bir asal ve $p \nmid d$ olsun. $x^2 \equiv d \pmod p$ denkliğinin bir kökü, Hensel lemması (@thm:zn-hensel) ile $p^k$ modülüne yükselir, çünkü $2x$ türevi $p$ modülünde $\equiv 0$ değildir. Dolayısıyla $\left(\frac{d}{p}\right) = 1$ ise $x^2 \equiv d \pmod{p^k}$ denkliğinin tam olarak iki çözümü vardır, $\left(\frac{d}{p}\right) = -1$ ise hiç çözümü yoktur.

Örneğin $x^2 \equiv -1 \pmod{25}$ denkliğine bakalım. 5 modülünde $x \equiv 2$ olur. $x = 2 + 5t$ alın: $x^2 = 4 + 20t + 25t^2 \equiv -1 \pmod{25}$ denkliği $5 + 20t \equiv 0$ demektir, yani $1 + 4t \equiv 0 \pmod 5$ ve $t \equiv 1$ bulunur. Böylece $x = 7$ olur ve $49 \equiv -1 \pmod{25}$ sağlanır. Öbür kök $-7 \equiv 18$'dir.

## 2'nin kuvvetleri

2'nin kuvvetleri modülünde Hensel lemması uygulanamaz, çünkü $2x$ türevi çifttir. Cevap, $d$'nin 8 modülündeki sınıfına bağlıdır.

::: proposition prop:qres-mod-2k (2'nin kuvvetleri modülünde tek sayı olan kareler)
$d$ tek sayı ve $k \geq 1$ olsun.

1. $k = 1$ için $x^2 \equiv d \pmod 2$ denkliğinin her zaman tek bir çözümü vardır: $x \equiv 1$.
2. $k = 2$ için, $d \equiv 1 \pmod 4$ ise iki çözümü vardır, değilse çözümü yoktur.
3. $k \geq 3$ için, $d \equiv 1 \pmod 8$ ise dört çözümü vardır, değilse çözümü yoktur.
:::

::: proof
Madde 1 ve madde 2 elle kontrol edilir: 4 modülünde tek sayıların kareleri $1^2 \equiv 3^2 \equiv 1$'dir. Madde 3 için $x$ tek sayı olsun. O zaman $x^2 - 1 = (x - 1)(x + 1)$, ardışık iki çift sayının çarpımıdır ve bunlardan biri 4'e bölünür, bu yüzden $8 \mid x^2 - 1$ olur. Dolayısıyla bir çözümün olması için $d \equiv 1 \pmod 8$ gerekir.

Şimdi $d \equiv 1 \pmod 8$ olsun. Bir çözümün varlığını $k \geq 3$ üzerinden tümevarımla gösteririz. $k = 3$ için $x = 1$ alın. $x$ tek sayı olmak üzere $x^2 = d + 2^k m$ olsun. $m$ çiftse $x$, $2^{k+1}$ modülünde bir çözümdür. $m$ tek sayıysa $y = x + 2^{k-1}$ alın:
$$
y^2 = x^2 + 2^k x + 2^{2k-2} \equiv d + 2^k (m + x) \pmod{2^{k+1}},
$$
çünkü $2k - 2 \geq k + 1$. Burada $m + x$ çifttir, bu yüzden $y^2 \equiv d \pmod{2^{k+1}}$ olur.

Çözümleri saymak için şuna dikkat edin: $d \equiv 1 \pmod 8$ koşulunu sağlayan $d$ tek sayıları, $2^k$ modülündeki $2^{k-1}$ tersinir elemanın $2^{k-3}$ tanesidir ve her biri bir karedir. $y^2 \equiv d$ ise $x^2 \equiv d$ denkliğinin çözümleri, $u^2 \equiv 1$ olan $x = y u$ sayılarıdır. Yani bütün karelerin kök sayısı aynıdır ve bu sayı $2^{k-1}/2^{k-3} = 4$'tür.
:::

$k \geq 3$ için $2^k$ modülünde 1'in dört karekökü $\pm 1$ ve $\pm 1 + 2^{k-1}$'dir. Bu, @prop:ord-two-power ile uyumludur: tersinir elemanlar $\pm 5^j$ biçimindedir ve kareler $5^{2j}$ sayılarıdır. @fig:qres-mod-2k içindeki resim $2^5 = 32$ durumunu gösterir.

::: figure fig:qres-mod-2k {fig=t1-qres-mod-2k width=0.95}
32 modülünde tek sayıların kareleri. On altı okun hepsi 1, 9, 17 ya da 25'te biter. Bunlar $\equiv 1 \pmod 8$ olan sınıflardır ve her biri dört ok alır.
:::

## Herhangi bir modül

Çin kalan teoremi asal kuvvetleri birleştirir.

::: proposition prop:qres-mod-n-count (n modülünde karekökler)
$n = 2^e p_1^{e_1} \cdots p_r^{e_r}$ olsun. Burada $p_1, \dots, p_r$ birbirinden farklı ve tek sayı olan asallardır ve $e_i \geq 1$'dir. $d$, $n$ modülünde bir tersinir eleman olsun. $x^2 \equiv d \pmod n$ denkliğinin çözüm sayısı şudur:
$$
N_2 \cdot \prod_{i=1}^{r} \Bigl( 1 + \left(\frac{d}{p_i}\right) \Bigr),
$$
burada, @prop:qres-mod-2k içindeki gibi, $e \leq 1$ için $N_2 = 1$, $e = 2$ için $N_2 = 2$ ya da $0$, $e \geq 3$ için $N_2 = 4$ ya da $0$'dır.
:::

::: proof
@prop:zn-root-count gereğince $n$ modülündeki çözüm sayısı, $2^e$ modülündeki ve her $p_i^{e_i}$ modülündeki sayıların çarpımıdır. $p_i^{e_i}$ modülünde bu sayı, yukarıda Hensel lemmasıyla gösterildiği gibi, $1 + \left(\frac{d}{p_i}\right)$'dir.
:::

Böylece $x^2 \equiv d \pmod n$ denkliği ancak ve ancak $d$, $n$'nin tek sayı olan her asal böleni modülünde bir kalan ise ve $d$'nin 4 ya da 8 modülündeki sınıfı uygunsa çözülebilir. O zaman kök sayısı 2'nin bir kuvvetidir. $n = 77$ ve $d = 15$ için: $15 \equiv 1 \pmod 7$ ve $15 \equiv 4 \pmod{11}$ kalandır, bu yüzden dört kök vardır. Kökler $x \equiv \pm 1 \pmod 7$ ve $x \equiv \pm 2 \pmod{11}$ koşullarını sağlar ve $x = 13, 20, 57, 64$ olur. Gerçekten de $13^2 = 169 = 2 \cdot 77 + 15$.

İki büyük asalın çarpımı $n = pq$ modülünde, $p$ ve $q$'yu bilen bir program dört kökü Tonelli-Shanks algoritması ve Çin kalan teoremiyle bulur. Çarpanlar bilinmeden hızlı bir yöntem bilinmemektedir. Gerçekten de $y \not\equiv \pm x$ olan iki kök $x$ ve $y$, $\gcd(x - y, n)$ çarpanını verir, çünkü $n \mid (x - y)(x + y)$. $n = 77$ için $\gcd(57 - 13, 77) = 11$. Yani $n$ modülünde karekök hesaplamak, $n$'yi çarpanlarına ayırmak kadar zordur. Rabin'in şifreleme sistemi buna dayanır ve Bölüm 11 bunu kullanır.

::: check chk:qres-mod-n
1. $x^2 + 3x + 1 \equiv 0 \pmod{11}$ denkliğinin kaç çözümü vardır?
2. 17, 21, 25 sayılarından hangileri 32 modülünde karedir?
3. $x^2 \equiv 1 \pmod{120}$ denkliğinin kaç çözümü vardır?
:::
