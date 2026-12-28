---
title: Mertebeye göre sayma
source: content/T1-elementary-number-theory/02-primitive-roots/02-ord-counting.md
source_hash: "8f3d7bc3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $p$ asalı modülünde her mertebeden kaç tersinir eleman vardır? Cevap, Gauss'un bir sayma özdeşliğinden ve Lagrange'ın bir polinomun kökleri için verdiği sınırdan gelir.

::: theorem thm:ord-sum-phi (Bölenler üzerinde phi toplamı)
Her $n \geq 1$ için
$$
\sum_{d \mid n} \varphi(d) = n,
$$
olur. Burada toplam, $n$'nin pozitif $d$ bölenleri üzerinden alınır.
:::

::: proof
$\frac{1}{n}, \frac{2}{n}, \dots, \frac{n}{n}$ biçimindeki $n$ kesrin her birini en sade biçimde $\frac{j}{d}$ olarak yazın. Paydası $d$, $n$'yi böler ve $1 \leq j \leq d$ ile $\gcd(j, d) = 1$ olur. Tersine, bu türden her $(d, j)$ ikilisi tek bir kesirden gelir: $k = jn/d$ olmak üzere $\frac{k}{n}$ kesrinden. Demek ki $n$'nin her $d$ böleni için $d$ ile aralarında asal olan $\varphi(d)$ tane $j$ sayısını saydığımızda $n$ kesri yeniden saymış oluruz.
:::

::: lean thm:ord-sum-phi
:::

@fig:ord-sum-phi içindeki resim ispatı $n = 12$ için gösterir: $1 + 1 + 2 + 2 + 2 + 4 = 12$.

::: figure fig:ord-sum-phi {fig=t1-ord-sum-phi width=0.95}
En sade biçimde yazılmış ve $d$ paydasına göre sıralanmış on iki $\frac{k}{12}$ kesri. $d$ sütunu, $\gcd(j, d) = 1$ olan $\varphi(d)$ tane $\frac{j}{d}$ kesrini içerir ve altı sütun $1 + 1 + 2 + 2 + 2 + 4 = 12$ kesri içerir.
:::

Şimdi bir asal modülünde belli bir mertebeden tersinir elemanları sayalım.

::: proposition prop:ord-count-of-order-d (p modülünde her mertebeden tersinir elemanlar)
$p$ bir asal ve $d$, $p - 1$'in bir böleni olsun. O zaman $p$ modülünde tam $\varphi(d)$ tane tersinir elemanın mertebesi $d$'dir.
:::

::: proof
$N(d)$, mertebesi $d$ olan tersinir elemanların sayısı olsun. @prop:ord-divides gereğince her tersinir elemanın mertebesi $p - 1$'i böler, bu yüzden
$$
\sum_{d \mid p - 1} N(d) = p - 1.
$$
Her $d$ için $N(d) \leq \varphi(d)$ olduğunu gösterelim. $N(d) = 0$ ise bu açıktır. Değilse $a$'nın mertebesi $d$ olsun. $1, a, \dots, a^{d-1}$ biçimindeki $d$ tersinir eleman birbirinden farklıdır ve her biri $x^d - 1$'in bir köküdür, çünkü $(a^i)^d = (a^d)^i \equiv 1$. @thm:zn-lagrange gereğince $x^d - 1$'in $p$ modülünde en çok $d$ kökü vardır, yani bunlar onun bütün kökleridir. Mertebesi $d$ olan bir tersinir eleman bir köktür, dolayısıyla $0 \leq k < d$ olmak üzere $a^k$ biçiminde bir kuvvettir. @prop:ord-order-of-power gereğince $a^k$'nin mertebesi ancak ve ancak $\gcd(k, d) = 1$ ise $d$'dir. Demek ki bu durumda $N(d) = \varphi(d)$.

Şimdi her $d$ için $N(d) \leq \varphi(d)$ ve @thm:ord-sum-phi gereğince $p - 1$'in bölenleri üzerindeki iki toplam da $p - 1$'e eşittir. Bu yüzden her $d$ için $N(d) = \varphi(d)$ olur.
:::

13 modülünde 12'nin bölenleri 1, 2, 3, 4, 6 ve 12'dir. @fig:ord-orders-table içindeki resimde 13 satırında mertebesi 1 olan bir tersinir eleman ve mertebesi 2 olan bir tersinir eleman (12) vardır. Mertebesi 3 olan iki tersinir eleman (3 ve 9), mertebesi 4 olan iki tersinir eleman (5 ve 8), mertebesi 6 olan iki tersinir eleman (4 ve 10) ve mertebesi 12 olan dört tersinir eleman (2, 6, 7 ve 11) vardır. Bu sayılar $\varphi(1), \varphi(2), \varphi(3), \varphi(4), \varphi(6)$ ve $\varphi(12)$'dir.

::: pitfall pit:ord-composite-count (Sayma için asal gerekir)
İspat, yalnızca bir asal modülünde geçerli olan Lagrange sınırını kullandı. 8 modülünde sınır bozulur: $x^2 \equiv 1$ denkliğinin 1, 3, 5, 7 olmak üzere dört kökü vardır. Bu yüzden $\varphi(2) = 1$ değil, üç tersinir elemanın mertebesi 2'dir ve hiçbir tersinir elemanın mertebesi $4 = \varphi(8)$ değildir. Bileşik bir $n$ modülünde, mertebesi $d$ olan tersinir elemanların sayısı $n$'nin çarpanlarına ayrılışına bağlıdır; bu sayıyı @sec:ord-which-n kısmında buluyoruz.
:::

::: check chk:ord-counting
1. @thm:ord-sum-phi teoremini $n = 20$ için kontrol edin.
2. 31 modülünde kaç tersinir elemanın mertebesi 5'tir? 6'dır? 7'dir?
3. 15 modülünde mertebesi 2 olan tersinir elemanları listeleyin ve sayılarını $\varphi(2)$ ile karşılaştırın.
:::
