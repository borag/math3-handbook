---
title: Mertebeler bir araç olarak
source: content/T1-elementary-number-theory/12-olympiad-methods/01-oly-orders.md
source_hash: "c90bf1c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok problem, hangi asalların $a^n - 1$ ya da $a^n + 1$ sayısını böldüğünü sorar. Mertebe buna cevap verir. $p \nmid a$ ise $a$'nın $p$ modülündeki mertebesinin, $a^d \equiv 1 \pmod p$ olacak şekildeki en küçük $d \geq 1$ olduğunu hatırlayın (@def:ord-order). @prop:ord-divides gereğince ancak ve ancak $d \mid n$ ise $p \mid a^n - 1$ olur. Fermat'nın küçük teoremi gereğince de $d \mid p - 1$ olur.

::: proposition prop:oly-order-divides (Ortak üsler)
$p$ bir asal, $a$ bir tam sayı olsun.

1. $p \mid a^m - 1$ ve $p \mid a^n - 1$ ise $p \mid a^{\gcd(m, n)} - 1$ olur.
2. $p \mid a^n - 1$ ise ve $n$'nin hiçbir asal çarpanı $p$'den küçük değilse $p \mid a - 1$ olur.
:::

::: proof
Burada $p \nmid a$ olur. $d$, $a$'nın $p$ modülündeki mertebesi olsun. 1. maddede $d$, $m$'yi ve $n$'yi böler, bu yüzden $\gcd(m, n)$'yi de böler ve $a^{\gcd(m, n)} \equiv 1$ olur. 2. maddede $d$, $n$'yi ve $p - 1$'i böler. O zaman $d$'nin her asal çarpanı $p$'den küçüktür ve $n$'yi böler, böyle bir asal ise yoktur. Dolayısıyla $d = 1$ olur.
:::

::: lean prop:oly-order-divides
:::

$p$'nin $n$'nin en küçük asal çarpanı olduğu 2. madde, problemlerde en çok kullanılan biçimdir. İşte ilk örnek.

::: proposition prop:oly-n-divides-2n ($2^n - 1$ sayısını bölen $n > 1$ yoktur)
$n \geq 1$ ve $n \mid 2^n - 1$ ise $n = 1$ olur.
:::

::: proof
$n > 1$ olsun ve $p$, $n$'nin en küçük asal çarpanı olsun. O zaman $p \mid 2^n - 1$ olur, dolayısıyla $p$ tek sayıdır. @prop:oly-order-divides önermesinin 2. maddesi $p \mid 2 - 1 = 1$ verir ve bu yanlıştır.
:::

::: lean prop:oly-n-divides-2n
:::

Aynı ispat, $n > 1$ sayısı $a^n - 1$ sayısını bölüyorsa $n$'nin en küçük asal çarpanının $a - 1$ sayısını böldüğünü gösterir.

## $a^n + 1$ sayısının asal çarpanları

$p$ tek sayı olan bir asal ve $p \mid a^n + 1$ ise $p \mid a^{2n} - 1$ olur ama $p \nmid a^n - 1$ olur. Bu yüzden $d$ mertebesi $2n$'yi böler ve $n$'yi bölmez. Bu da $d$'nin, $2n$'yi bölen en büyük 2 kuvvetini içerdiği anlamına gelir. Örneğin $p \mid 2^{2^k} + 1$ olan bir $p$ asalının mertebesi $2^{k+1}$'dir, dolayısıyla $p \equiv 1 \pmod{2^{k+1}}$ olur. Böylece $F_5 = 2^{32} + 1$ sayısının asal çarpanları $\equiv 1 \pmod{64}$ olur ve bunların en küçüğü $641 = 64 \cdot 10 + 1$'dir.

1990 olimpiyatının 3. problemi, $n^2 \mid 2^n + 1$ olan bütün $n > 1$ sayılarını ister [@imo1990]. İlk adımı mertebeler verir. Burada $2^n + 1$ tek sayı olduğu için $n$ tek sayıdır. $p$, $n$'nin en küçük asal çarpanı olsun. 2'nin $p$ modülündeki mertebesi $d$, $2n$'yi ve $p - 1$'i böler. $\gcd(2n, p - 1)$ sayısının her asal çarpanı $p$'den küçüktür ve $2n$'yi böler, dolayısıyla 2'dir. $p - 1$ çift, $n$ ise tek sayı olduğundan $\gcd(2n, p - 1) = 2$ olur. O zaman $d \mid 2$ olur, yani $p \mid 2^2 - 1 = 3$ ve $p = 3$ bulunur. Sonraki kısım 3'ün kuvvetini bulur ve @exr:oly-imo1990 ispatı bitirir: tek cevap $n = 3$'tür.

@fig:oly-orders içindeki resim, 2'nin 200'den küçük asallar modülündeki mertebelerini gösteriyor. Mertebeler $p - 1$'i böler, bu yüzden her nokta bir $d = (p - 1)/j$ doğrusu üzerindedir.

::: figure fig:oly-orders {fig=t1-oly-orders width=0.8}
2'nin, tek sayı olan her $p < 200$ asalı modülündeki mertebesi. 45 asalın 22'sinde mertebe $p - 1$'dir, yani 2 bir ilkel köktür ve nokta sürekli doğru üzerindedir. Öbür noktalar $(p - 1)/2$ ve $(p - 1)/3$ kesikli doğruları üzerinde ya da daha aşağıdadır. 7, 31, 73 ve 127 asallarının 3, 5, 9 ve 7 mertebeleri küçüktür, çünkü bu asallar sırasıyla $2^3 - 1$, $2^5 - 1$, $2^9 - 1$ ve $2^7 - 1$ sayılarını böler.
:::

::: check chk:oly-orders
1. 3'ün 7 modülündeki mertebesini bulun ve bunu kullanarak $7 \mid 3^n - 1$ olan bütün $n$ sayılarını bulun.
2. $2^7 - 1$ sayısının her $p$ asal çarpanı için $p \equiv 1 \pmod 7$ olduğunu gösterin.
3. $3^{16} + 1$ sayısının tek sayı olan her asal çarpanının $\equiv 1 \pmod{32}$ olduğunu gösterin.
:::
