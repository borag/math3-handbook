---
title: Çarpan ağaçları
source: content/S10-integers-and-rational-numbers/07-prime-factorization/02-factor-trees.md
source_hash: "327df643"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

84'ü iki çarpana ayırın: $84 = 4 \times 21$. Çarpanların ikisi de asal değildir, bu yüzden onları yeniden ayırın: $4 = 2 \times 2$ ve $21 = 3 \times 7$. Şimdi her çarpan asaldır ve $84 = 2 \times 2 \times 3 \times 7$. Bu ayırmaların resmi, tepesinde 84 ve dallarının uçlarında asal sayılar bulunan, baş aşağı bir ağaca benzer.

::: definition def:prm-factor-tree (Çarpan ağacı) {lean="none: a school diagram; the Lean layer uses the list of prime factors, Nat.primeFactorsList"}
1'den büyük bir doğal sayının **çarpan ağacı**, sayıyı her ikisi de 1'den büyük iki çarpana ayıran bir şemadır. Asal olmayan her çarpan, her dalın ucu bir asal sayı olana kadar aynı şekilde ayrılır.
:::

::: definition def:prm-factorization (Asal çarpanlara ayırma) {lean="none: the school form of Nat.primeFactorsList, with the primes in order and repeated primes as powers"}
1'den büyük bir doğal sayı için **asal çarpanlara ayırma**, sayının asal sayıların çarpımı olarak yazılmasıdır. Asal sayıları en küçükten başlayarak sırayla yazarız ve tekrarlanan bir asal sayıyı [[power-of-number>|kuvvet]] olarak yazarız: $2 \times 2 \times 2 = 2^3$.
:::

$2^3$ ifadesini “2 üssü 3” ya da “2'nin küpü” diye okuyun. Bu, $2 \times 2 \times 2 = 8$ demektir. Aynı şekilde $3^2 = 3 \times 3 = 9$ ifadesi “3'ün karesi”dir. Bölüm 10 kuvvetleri daha ayrıntılı ele alır. @fig:prm-opening içindeki iki ağaç da kuvvetler kullanıldığında şunu verir:
$$360 = 2 \times 2 \times 2 \times 3 \times 3 \times 5 = 2^3 \times 3^2 \times 5.$$
Asal bir sayı daha fazla ayrılmaz: $97 = 97$.

::: proposition prop:prm-tree-ends (Her çarpan ağacı sona erer)
1'den büyük her doğal sayı asal sayıların çarpımıdır. Sayının her çarpan ağacı sona erer ve dallarının uçları asal sayılardır.
:::

::: proof
Bir $m$ sayısını, $a$ ve $b$ 1'den büyük olmak üzere $a \times b$ biçiminde ayırdığımızda iki çarpan da $m$'den küçüktür. Örneğin $b$ en az 2 olduğundan $a$ en fazla $m$'nin yarısıdır. Böylece bir dalda aşağı doğru atılan her adımda sayılar küçülür. 1'den büyük doğal sayılar sonsuza kadar küçülemez. Bu yüzden her dal sona erer. Bir dal yalnızca daha fazla ayrılamayan bir sayıda durur ve bu sayı asaldır. Her ayırma çarpımı koruduğu için bütün uçların çarpımı en tepedeki sayıdır.
:::

## Asal çarpan algoritması: en küçük asal sayıya bölme

Ağaç tek yol değildir. Sayıyı, onu bölen en küçük asal sayıya 1'e ulaşana kadar art arda da bölebilirsiniz. @fig:prm-ladder bunu 360 için gösterir. Sol taraftaki asal sayılar, sayının asal çarpanlarını küçükten büyüğe verir.

::: figure fig:prm-ladder {fig=s10-prm-ladder width=0.35}
En küçük asal sayıya art arda bölün: $360 \div 2 = 180$, $180 \div 2 = 90$, $90 \div 2 = 45$, $45 \div 3 = 15$, $15 \div 3 = 5$ ve $5 \div 5 = 1$. Böylece $360 = 2^3 \times 3^2 \times 5$.
:::

::: example ex:prm-factorization (Asal çarpanlara ayırmalar)
1. $60 = 2 \times 30 = 2 \times 2 \times 15 = 2^2 \times 3 \times 5$.
2. $84 = 2^2 \times 3 \times 7$.
3. $500 = 5 \times 100 = 5 \times 4 \times 25 = 2^2 \times 5^3$.
4. $64 = 2^6$.
5. $97 = 97$, çünkü 97 asaldır.
:::

::: example ex:prm-factorization-non (Örnek olmayan bir durum)
Mia, $360 = 4 \times 9 \times 10$ yazıyor. Bu, değeri 360 olan bir çarpımdır. Ama 4, 9 ve 10 asal sayı değildir, bu yüzden bu, 360'ın asal çarpanlarına ayrılmış hâli değildir. Yalnızca asal sayılar kalana kadar her çarpan ayrılmalıdır: $4 = 2^2$, $9 = 3^2$ ve $10 = 2 \times 5$.
:::

## Her sayı için bir yöntem

::: example ex:prm-method-factor (756'yı asal çarpanlarına ayırma)
756'yı asal çarpanlarına ayırın.

Adım 1. Bölebildiğiniz sürece 2'ye bölün: $756 \div 2 = 378$, $378 \div 2 = 189$. Elde edilen 189 tek sayıdır.

Adım 2. Bölebildiğiniz sürece 3'e bölün: $189 \div 3 = 63$, $63 \div 3 = 21$, $21 \div 3 = 7$.

Adım 3. Elde edilen 7 asal sayıdır. Durun.

Adım 4. Asal sayıları bir araya getirin: iki tane 2, üç tane 3 ve bir tane 7. Böylece $756 = 2^2 \times 3^3 \times 7$.

Adım 5. Asal çarpanları çarparak kontrol edin: $4 \times 27 = 108$ ve $108 \times 7 = 756$.
:::

::: pitfall pit:prm-stop-early (Bileşik sayıda durmayın)
Ucu 9, 15 ya da 51'de biten bir çarpan ağacı tamamlanmamıştır. Bütün dalların uçlarına tek tek bakın ve her birinin asal olup olmadığını sorun. Sonra asal sayıları çarparak çarpımlarının en tepedeki sayı olup olmadığını kontrol edin.
:::

::: check chk:prm-factor-trees
1. 72'nin bir çarpan ağacını çizin ve 72'yi asal çarpanlarının çarpımı olarak kuvvetlerle yazın.
2. 210'u ve 243'ü asal çarpanlarına ayırın.
3. Asal çarpanlarına ayrılmış hâli $2^3 \times 5^2$ olan sayıyı bulun.
4. Eren'in 90 için çizdiği ağaç 2, 5 ve 9 ile bitiyor. Yanlış olan nedir? Düzeltin.
:::
