---
title: Üç kare ve Waring problemi
source: content/T1-elementary-number-theory/06-sums-of-squares/06-sqs-three-waring.md
source_hash: "e21087cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki kare ile dört kare arasında en zor durum yer alır. Burada engelin ispatı kolay, karşıtınınki ise zordur.

::: proposition prop:sqs-three-squares-obstruction (Üç karenin toplamı olmayan sayılar)
$a, b \geq 0$ tam sayılar olmak üzere $n = 4^a (8b + 7)$ ise $n$, üç karenin toplamı değildir.
:::

::: proof
$a$ üzerinde tümevarım kullanırız. Bir kare, 8 modülünde $0$, $1$ ya da $4$'tür. Bu yüzden üç karenin toplamı 8 modülünde $0, 1, 2, 3, 4, 5, 6$ değerlerinden biridir, hiçbir zaman 7 olmaz. Bu, $a = 0$ durumunu çözer. $a \geq 1$ olsun ve $n = x^2 + y^2 + z^2$ olduğunu varsayalım. O zaman $4 \mid n$ olur. Bir kare, 4 modülünde $0$ ya da $1$'dir. Bu yüzden üç karenin hepsi 4 modülünde $0$'dır ve $x, y, z$ çifttir. O zaman $n/4 = (x/2)^2 + (y/2)^2 + (z/2)^2$ olur ve $n/4 = 4^{a-1}(8b + 7)$ olduğundan bu, tümevarım hipoteziyle çelişir.
:::

::: lean prop:sqs-three-squares-obstruction
:::

Karşıtına **üç kare teoremi** (three-square theorem) denir. Legendre bunu 1798'de eksik bir ispatla ifade etti [@legendre1798]. Gauss ise 1801'de kuadratik formlar teorisiyle tam bir ispat verdi [@gauss1801]. Biz teoremi ispatsız veriyoruz.

::: proposition prop:sqs-three-squares (Legendre ve Gauss)
Bir pozitif tam sayı, ancak ve ancak $4^a (8b + 7)$ biçiminde değilse üç karenin toplamıdır.
:::

@fig:sqs-four-squares içindeki resim, $n \leq 100$ olan her $n$ sayısının kaç kareye ihtiyaç duyduğunu gösterir.

::: figure fig:sqs-four-squares {fig=t1-sqs-four-squares width=0.95}
$1 \leq n \leq 100$ için toplamı $n$ olan en az kare sayısı. On sayı bir kareye, 33 sayı iki kareye, 42 sayı üç kareye ve 15 sayı dört kareye ihtiyaç duyar. Dört kareye ihtiyaç duyan 15 sayı (turuncu) tam da $n = 4^a(8b + 7)$ biçimindeki sayılardır: $7, 15, 23, 28, 31, \dots, 95$.
:::

## Waring problemi

1770'te Edward Waring, her pozitif tam sayının 4 karenin, 9 küpün ve 19 dördüncü kuvvetin toplamı olduğunu ve bunun böyle sürdüğünü ispatsız olarak ileri sürdü [@hardy2008]. $k \geq 2$ için $g(k)$, her pozitif tam sayının $s$ tane negatif olmayan $k$. kuvvetin toplamı olması için gereken en küçük $s$ olsun. $g(k)$'nin her $k$ için sonlu olup olmadığı sorusuna **Waring problemi** (Waring's problem) denir. Hilbert bu soruyu 1909'da cevapladı: $g(k)$ her $k$ için sonludur [@hilbert1909]. İspatı bir $s$'nin var olduğunu gösterir ama zayıf bir sınır verir.

7 sayısı $g(2) \geq 4$ olduğunu gösterir, bu yüzden Lagrange teoremi $g(2) = 4$ verir. Waring'in öbür tahminleri de doğrudur: $g(3) = 9$ ve $g(4) = 19$. Küpler için değer 1912'ye gelindiğinde belirlenmişti, dördüncü kuvvetler için değer ise ancak 1986'da belirlendi [@hardy2008]. 23 sayısı $g(3) \geq 9$ olduğunu gösterir: 23'ün altındaki küpler yalnızca 1 ve 8'dir ve $23 = 2 \cdot 8 + 7 \cdot 1$ bunlardan en az dokuz tanesini kullanır. @fig:sqs-waring içindeki resim, $n < 250$ için bu sayıyı gösterir.

::: figure fig:sqs-waring {fig=t1-sqs-waring width=0.95}
$1 \leq n \leq 249$ için toplamı $n$ olan en az pozitif küp sayısı. Yalnızca 23 ve $239 = 2 \cdot 64 + 4 \cdot 27 + 3 \cdot 1$ dokuz küpe ihtiyaç duyar (turuncu).
:::

Aslında dokuz küp gerektiren sayılar yalnızca 23 ve 239'dur [@hardy2008]. Yani $g(3) = 9$ iki küçük istisnadan gelir, büyük sayılar ise daha az küp ister. Bütün büyük $n$ için yeten en küçük $s$ sayısına $G(k)$ denir. Lagrange teoremi ve @prop:sqs-three-squares-obstruction, $4^a \cdot 7$ sayıları istenildiği kadar büyük olabildiği için $G(2) = 4$ verir. Küpler için yalnızca $4 \leq G(3) \leq 7$ olduğu bilinir.
