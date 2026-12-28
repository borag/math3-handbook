---
title: "İkinciden başlayarak her terim, komşularının aritmetik ortalamasıdır"
source: content/S20-sequences-and-series/02-arithmetic-sequences/04-ari-middle.md
source_hash: "4a8919dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir aritmetik dizinin $11, 15, 19$ gibi ardışık üç terimini alın. Ortadaki terim, diğer ikisinin tam ortasındadır: $15 = \frac{11 + 19}{2}$. Bu, her aritmetik dizide doğrudur ve bize ikinci bir ölçüt verir.

## Ortadaki terim

::: proposition prop:ari-mean (Ortadaki terim)
$a, b, c$ sayıları, ancak ve ancak şu eşitlik sağlanıyorsa bu sırayla bir aritmetik dizinin ardışık üç terimidir:
$$ b = \frac{a + c}{2}. $$
:::

::: proof
$a, b, c$ sayıları, ancak ve ancak iki adım eşit olduğunda, yani $b - a = c - b$ olduğunda bir aritmetik dizinin ardışık terimleridir. Her iki tarafa $a + b$ ekleyin: bu, $2b = a + c$ demektir, yani $b = \frac{a + c}{2}$ demektir.
:::

Demek ki ortadaki terim, iki komşusunun [[mean|ortalamasıdır]]. İki sayının ortalamasına aritmetik ortalama da denir ve bu ad, dizinin adına uyar. Sayı doğrusunda $b$, @fig:ari-mean (a) içindeki gibi $a$ ile $c$'nin orta noktasıdır.

::: figure fig:ari-mean {fig=s20-ari-mean width=1}
(a) Bir sayı doğrusunda ardışık üç terim $a, b, c$: $b$ orta noktadır ve her iki yanında $d$ kadar bir adım vardır. (b) $2, 3.5, 5, 6.5, 8, 9.5$ terimlerinin iki uçtan başlayarak ikişerli eşleştirilmesi. Her çift üst üste konunca aynı 11.5 yüksekliğini verir.
:::

@prop:ari-mean ile bütün bir dizi için bir ölçüt elde ederiz: bir dizi, ancak ve ancak ikinci terimden başlayarak her terim iki komşusunun ortalaması ise aritmetiktir. Gerçekten de $a_n = \frac{a_{n-1} + a_{n+1}}{2}$ eşitliği $a_n - a_{n-1} = a_{n+1} - a_n$ demektir, yani bütün farklar eşittir.

::: example ex:ari-three-numbers (Üç sayı)
Üç sayı bir aritmetik dizi oluşturuyor. Toplamları 27, çarpımları 585. Bu sayıları bulun.

Ortadaki sayıya $a$, ortak farka $d$ deyin. O zaman sayılar $a - d, a, a + d$ olur. Bu seçim toplamı kolaylaştırır: $(a - d) + a + (a + d) = 3a = 27$, yani $a = 9$. Çarpım $(9 - d) \cdot 9 \cdot (9 + d) = 9(81 - d^2) = 585$ olur. Buradan $81 - d^2 = 65$, $d^2 = 16$ ve $d = 4$ ya da $d = -4$ bulunur. İkisi de $5, 9, 13$ sayılarını verir, yalnızca sıraları farklıdır.
:::

## İki uçtan eşleştirilen terimler

@fig:ari-mean (b) içinde ilk terim ile son terimin toplamı 11.5'tir. İkinci terim ile beşinci terimin ve üçüncü terim ile dördüncü terimin toplamı da 11.5'tir. Her uçtan bir yer içeri gitmek, bir yanda $d$ ekler, öbür yanda $d$ çıkarır, bu yüzden toplam aynı kalır.

::: proposition prop:ari-pairs (Toplamları eşit olan terim çiftleri)
Bir aritmetik dizide $m + n = k + l$ ise $a_m + a_n = a_k + a_l$ olur. Özel olarak, $1 \le j < n$ için $a_{n-j} + a_{n+j} = 2a_n$ olur.
:::

::: proof
@prop:ari-nth gereğince şu eşitlik geçerlidir:
$$ a_m + a_n = 2a_1 + (m - 1)d + (n - 1)d = 2a_1 + (m + n - 2)d. $$
Sağ taraf yalnızca $m + n$ değerine bağlıdır. Bu yüzden $k + l = m + n$ olduğunda $a_k + a_l = 2a_1 + (k + l - 2)d$ aynı sayıdır. İkinci iddia için $n - j$ ve $n + j$ indislerinin toplamının $n + n$ olduğuna dikkat edin.
:::

$a_1, a_2, \dots, a_N$ listesinde $a_1 + a_N$, $a_2 + a_{N-1}$, $a_3 + a_{N-2}$ gibi bütün çiftlerin toplamı aynıdır, çünkü indislerinin toplamı $N + 1$ eder. Bölüm 3 bu özelliği, bütün bir listeyi hızlıca toplamak için kullanır.

## Aradaki sayılar

Bazen iki ucu biliriz ve aralarında eşit adımlar isteriz. $a$ ile $b$ arasına $k$ sayı koyduğumuzu ve bu $k + 2$ sayının bir aritmetik dizi oluşturduğunu varsayın. O zaman $a$'dan $b$'ye $k + 1$ adım vardır, bu yüzden @prop:ari-two-terms gereğince ortak fark şudur:
$$ d = \frac{b - a}{k + 1}. $$
Örneğin 3 ile 18 arasına 4 sayı koymak için $d = \frac{18 - 3}{5} = 3$ alırız. Sayılar $6, 9, 12, 15$ olur. $k = 1$ için $d = \frac{b - a}{2}$ bulunur ve aradaki tek sayı $a + \frac{b - a}{2} = \frac{a + b}{2}$ olur. Bu, @prop:ari-mean içindeki ortalamadır.

::: example ex:ari-stairs (Eşit adımlar)
Bir evin katları arasındaki yükseklik 315 cm. Bir usta, hepsi aynı yükseklikte 18 basamaklı bir merdiven yapmak istiyor. Her basamak kaç cm yüksekliktedir ve 10. basamağın üst yüzü alt kattan kaç cm yukarıdadır?

Basamakların üst yüzlerinin yükseklikleri, 0'dan (alt kat) 315'e (üst kat) giden ve aralarında 18 adım bulunan bir aritmetik dizi oluşturur. Yani her basamak $\frac{315}{18} = 17.5$ cm yüksekliktedir (@fig:ari-stairs). $n$. basamağın üst yüzü zeminden $17.5n$ cm yukarıdadır ve 10. basamağın üst yüzü zeminden 175 cm yukarıdadır.
:::

::: figure fig:ari-stairs {fig=s20-ari-stairs width=0.55}
Bir kattan 315 cm daha yüksekteki öbür kata çıkan, 18 eşit basamaklı bir merdiven. Her basamak 17.5 cm yüksekliktedir ve basamakların üst yüzlerinin yükseklikleri bir aritmetik dizi oluşturur.
:::

::: check chk:ari-middle
1. $7, x, 21$ sayılarının bir aritmetik dizinin parçası olması için $x$'i bulun.
2. $\frac13, \frac12, \frac23$ sayıları bir aritmetik dizinin ardışık terimleri midir?
3. Bir aritmetik dizide $a_3 + a_{15} = 50$. $a_9$ ve $a_7 + a_{11}$ değerlerini bulun.
4. $-2$ ile 10 arasına 3 sayı koyarak bir aritmetik dizi oluşturun.
:::
