---
title: -1 ve 2 ne zaman kare olur?
source: content/T1-elementary-number-theory/03-quadratic-residues/03-qres-minus-one-two.md
source_hash: "ab76d75d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:qres-multiplicative gereğince herhangi bir $a$'nın sembolü, $-1$'in ve asalların sembollerinin bir çarpımıdır. Bu kısım bunların ilk ikisini, $\left(\frac{-1}{p}\right)$ ve $\left(\frac{2}{p}\right)$ sembollerini, bütün $p$'ler için birden bulur.

## -1 kalanı

Euler ölçütü $\left(\frac{-1}{p}\right) \equiv (-1)^{(p-1)/2}$ verir ve iki taraf da $\pm 1$ olduğundan bunlar eşittir. $(p - 1)/2$ üssü ancak ve ancak $p \equiv 1 \pmod 4$ ise çifttir. Yani $-1$; 5, 13, 17, 29 modülünde bir karedir, 3, 7, 11, 19 modülünde ise değildir.

Wilson teoremi $-1$'in bir karekökünü bile verir. $(p - 1)! \equiv -1$ içinde (@thm:zn-wilson) her $k$'yi $p - k \equiv -k$ ile eşleştirin:
$$
-1 \equiv (p - 1)! = \prod_{k=1}^{(p-1)/2} k (p - k) \equiv (-1)^{(p-1)/2} \Bigl( \bigl(\tfrac{p-1}{2}\bigr)! \Bigr)^2 \pmod p.
$$
$p \equiv 1 \pmod 4$ için işaret $+1$'dir, bu yüzden $x = \bigl(\frac{p-1}{2}\bigr)!$ sayısı $x^2 \equiv -1$ koşulunu sağlar. $p = 13$ için $6! = 720 \equiv 5$ ve $5^2 = 25 \equiv -1$ olur. Büyük $p$ için bu kök $p/2$ çarpmaya mal olur; @sec:qres-roots kısmında daha hızlı bir kök bulunur.

$-1$ kalanı, asallar hakkındaki ilk yeni sonucu verir.

::: proposition prop:qres-primes-4k1 (4k + 1 biçimindeki asallar)
Sonsuz sayıda $p \equiv 1 \pmod 4$ asalı vardır.
:::

::: proof
$p_1, \dots, p_r$, $\equiv 1 \pmod 4$ olan asalların herhangi bir sonlu listesi ve $N = (2 p_1 \cdots p_r)^2 + 1$ olsun. $N > 1$ tek sayıdır, dolayısıyla tek sayı olan bir $q$ asal çarpanı vardır. $(2 p_1 \cdots p_r)^2 \equiv -1 \pmod q$ olduğundan $-1$, $q$ modülünde bir kalandır, bu yüzden $q \equiv 1 \pmod 4$ olur. $q$, $p_i$'lerden biri olsaydı $N - (2 p_1 \cdots p_r)^2 = 1$ sayısını bölerdi. Demek ki $q$, $\equiv 1 \pmod 4$ olan yeni bir asaldır ve hiçbir sonlu liste bu asalların hepsini içermez.
:::

::: lean prop:qres-primes-4k1
:::

$\equiv 3 \pmod 4$ olan asallar için daha basit bir argüman, $4 p_1 \cdots p_r - 1$ sayısıyla işler: bu sayı $\equiv 3 \pmod 4$ olduğundan asal çarpanlarından biri $\equiv 3 \pmod 4$ olur. $1 \pmod 4$ için bu argüman bozulur, çünkü $\equiv 3 \pmod 4$ olan asalların bir çarpımı $\equiv 1$ olabilir; bu yüzden $-1$ kalanına ihtiyaç vardır.

## Gauss lemması

2 kalanı için Euler ölçütü $2^{(p-1)/2} \bmod p$ değerini ister ve ortada bir formül görünmez. Gauss bir sembolü hesaplamanın başka bir yolunu, saymayı buldu. Bu yola **Gauss lemması** (Gauss's lemma) denir.

::: theorem thm:qres-gauss-lemma (Gauss lemması)
$p$ tek sayı olan bir asal, $p \nmid a$ ve $h = (p - 1)/2$ olsun. $a, 2a, \dots, ha$ katlarını $p$ modülünde $0, \dots, p - 1$ aralığına indirgeyin ve $\mu$, bunlardan $p/2$'den büyük olanların sayısı olsun. Bu durumda
$$
\left(\frac{a}{p}\right) = (-1)^{\mu}.
$$
:::

::: proof
$k = 1, \dots, h$ için $r_k$, $ka$'nın kalanı olsun. $r_k < p/2$ ise $s_k = r_k$, değilse $s_k = p - r_k$ olsun. Bu durumda $1 \leq s_k \leq h$ ve $ka \equiv \pm s_k$ olur; $-$ işareti tam olarak $\mu$ kez çıkar. $s_k$'ler birbirinden farklıdır: $s_j = s_k$ ise $ja \equiv \pm ka$, dolayısıyla $j \equiv \pm k$ olur ve $2 \leq j + k \leq p - 1$ olduğundan $j = k$ çıkar. Demek ki $s_1, \dots, s_h$, $1, \dots, h$ sayılarının bir sıralamasıdır. $h$ tane $ka \equiv \pm s_k$ denkliğini çarpın:
$$
a^h \cdot h! \equiv (-1)^{\mu} \cdot h! \pmod p.
$$
$h!$ tersinir elemanını sadeleştirince $a^h \equiv (-1)^{\mu}$ elde edilir; sonra Euler ölçütünü uygulayın.
:::

::: lean thm:qres-gauss-lemma
:::

İspat, Fermat teoremindeki fikrin aynısıdır; orada $a, 2a, \dots, (p - 1)a$ katları, tersinir elemanların başka bir sıradaki listesidir. Burada katların yalnızca yarısı kullanılır ve işaretler korunur. @fig:qres-gauss-lemma içindeki resim $p = 13$ ve $a = 5$ durumunu gösterir: altı kalandan üçü $13/2$'nin üstündedir, bu yüzden $\left(\frac{5}{13}\right) = -1$ olur.

::: figure fig:qres-gauss-lemma {fig=t1-qres-gauss-lemma width=0.95}
$p = 13$ ve $a = 5$ için Gauss lemması. $1 \cdot 5, \dots, 6 \cdot 5$ sayılarının 13 modülündeki kalanları 5, 10, 2, 7, 12, 4'tür. Bunlardan üçü (turuncu) $p/2$'nin üstündedir, bu yüzden $\mu = 3$ ve $\left(\frac{5}{13}\right) = -1$ olur.
:::

## 2 kalanı

$a = 2$ için $2, 4, \dots, 2h = p - 1$ katlarının hepsi $p$'den küçüktür, bu yüzden indirgemeye gerek yoktur ve $\mu$, $p/2$ ile $p$ arasındaki çift sayıların sayısıdır.

::: theorem thm:qres-supplements (Tamamlayıcı yasalar)
$p$ tek sayı olan bir asal olsun. Bu durumda
$$
\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2}, \qquad \left(\frac{2}{p}\right) = (-1)^{(p^2-1)/8}.
$$
Yani $-1$ ancak ve ancak $p \equiv 1 \pmod 4$ ise kalandır, $2$ ise ancak ve ancak $p \equiv \pm 1 \pmod 8$ ise kalandır.
:::

::: proof
İlk formül yukarıda ispatlandı. İkincisi için: $2k > p/2$ olması ancak ve ancak $k > p/4$ ise gerçekleşir, bu yüzden $\mu = h - \lfloor p/4 \rfloor$ olur. $r \in \{1, 3, 5, 7\}$ olmak üzere $p = 8m + r$ yazın:

1. $r = 1$: $\mu = 4m - 2m = 2m$, çift sayı;
2. $r = 3$: $\mu = (4m + 1) - 2m$, tek sayı;
3. $r = 5$: $\mu = (4m + 2) - (2m + 1)$, tek sayı;
4. $r = 7$: $\mu = (4m + 3) - (2m + 1)$, çift sayı.

Demek ki $\left(\frac{2}{p}\right) = 1$ olması ancak ve ancak $p \equiv \pm 1 \pmod 8$ ise gerçekleşir. $(p^2 - 1)/8$ üssünün tek ya da çift oluşu da aynıdır: $p = 8m \pm 1$ için üs $8m^2 \pm 2m$'dir ve çift sayıdır; $p = 8m \pm 3$ için $8m^2 \pm 6m + 1$'dir ve tek sayıdır.
:::

::: lean thm:qres-supplements
:::

İki yasa çarpılınca, $\left(\frac{-2}{p}\right) = 1$ olmasının ancak ve ancak $p \equiv 1$ ya da $3 \pmod 8$ ise gerçekleştiği elde edilir. @fig:qres-two içindeki resim üç sembolü bir arada gösterir. Örneğin 2; 7, 17, 23 ve 31 modülünde bir karedir: $3^2 \equiv 2 \pmod 7$ ve $6^2 = 36 \equiv 2 \pmod{17}$.

::: figure fig:qres-two {fig=t1-qres-two width=0.95}
$-1$'in, $2$'nin ve $-2$'nin $p$ modülündeki sembolleri yalnızca $p \bmod 8$'e bağlıdır. Her sınıfın altında, o sınıftaki 60'tan küçük asallar yazılıdır.
:::

@prop:qres-primes-4k1 önermesindeki yöntem şimdi başka aritmetik diziler de verir. $P$, aynı sınıftaki asalların bir sonlu listesinin çarpımı olsun.

- $p \equiv 3 \pmod 8$ asalları: $P$ tek sayı olmak üzere $N = P^2 + 2$ olsun. Bu durumda $N \equiv 3 \pmod 8$ olur. $N$'yi bölen her $q$ asalı için $\left(\frac{-2}{q}\right) = 1$ olur, yani $q \equiv 1$ ya da $3 \pmod 8$ olur. Bunların hepsi $\equiv 1$ olamaz, çünkü o zaman $N \equiv 1$ olurdu. Demek ki $N$'yi $q \equiv 3 \pmod 8$ olan bir $q$ asalı böler ve $q$ listede yoktur.
- $p \equiv 5 \pmod 8$ asalları: $N = P^2 + 4 \equiv 5 \pmod 8$ olsun. $N$'yi bölen her $q$ asalı için $\left(\frac{-1}{q}\right) = \left(\frac{-4}{q}\right) = 1$ olur, yani $q \equiv 1$ ya da $5 \pmod 8$ olur ve önceki gibi bu asallardan biri $q \equiv 5 \pmod 8$ koşulunu sağlar.
- $p \equiv 1 \pmod 8$ asalları: $N = (2P)^4 + 1$ olsun. $N$'yi bölen bir $q$ asalı için $x = 2P$, $x^4 \equiv -1$ ve $x^8 \equiv 1$ koşullarını sağlar, bu yüzden $\operatorname{ord}_q(x) = 8$ olur ve @prop:ord-divides gereğince $8 \mid q - 1$ olur.

Son sınıf olan $7 \pmod 8$, @exr:qres-8k7 alıştırmasında ele alınır. Dirichlet, $\gcd(a, n) = 1$ koşulunu sağlayan her $a, a + n, a + 2n, \dots$ aritmetik dizisinde sonsuz sayıda asal olduğunu ispatladı, ama onun ispatı analiz gerektirir. Bölüm 10 bu konuda daha fazlasını anlatır.

::: check chk:qres-minus-one-two
1. 37, 43, 73, 79 asallarından hangileri için $-1$ bir karedir? Hangileri için 2 bir karedir?
2. $\left(\frac{3}{11}\right)$ değerini Gauss lemmasıyla hesaplayın: $3, 6, 9, 12, 15$ sayılarını 11 modülünde indirgeyin ve sayın.
3. $8!$'den yararlanarak 17 modülünde $-1$'in bir karekökünü bulun.
:::
