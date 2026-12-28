---
title: "Toplamdan terim sayısına geri dönmek"
source: content/S20-sequences-and-series/03-gauss-sum/05-gau-backwards.md
source_hash: "62bf8cca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar terim sayısını biliyorduk ve toplamı bulduk. Soru çoğu zaman ters yönde gelir. $1 + 2 + 3 + \dots$ toplamının 1000'i geçmesi için kaç terim gerekir? 66 el sıkışma olduysa kaç kişi el sıkıştı? Bir aritmetik serinin toplamı $n$ cinsinden ikinci dereceden bir ifadedir, bu yüzden bu sorular $n$ için [[quadratic-equation|ikinci dereceden bir denkleme]] götürür.

## Terim sayısını bulmak

::: example ex:gau-reach (1000'i geçmek)
$1 + 2 + 3 + \dots$ toplamının en az 1000 olması için kaç terim toplamamız gerekir?

$\frac{n(n + 1)}{2} \ge 1000$ olmalıdır, yani $n^2 + n - 2000 \ge 0$. $n^2 + n - 2000 = 0$ denkleminin pozitif kökü şudur:
$$ n = \frac{-1 + \sqrt{1 + 8000}}{2} = \frac{-1 + \sqrt{8001}}{2} \approx 44.2, $$
bu kökü [[quadratic-formula]] verir. Toplamlar $n$ ile birlikte büyür, bu yüzden kökten sonraki ilk doğal sayı cevaptır: $n = 45$. Kontrol edin: $T_{44} = 990$ çok küçüktür, $T_{45} = 1035$ yeterince büyüktür.
:::

::: example ex:gau-exact (Değeri bilinen bir toplam)
$3 + 7 + 11 + \dots$ toplamının 820 olması için kaç terim gerekir?

Burada $a_1 = 3$ ve $d = 4$ olduğundan @thm:gau-sum gereğince şu eşitlik geçerlidir:
$$ S_n = \frac{n\left(6 + 4(n - 1)\right)}{2} = n(2n + 1). $$
$2n^2 + n - 820 = 0$ denklemini çözeriz. Diskriminant $1 + 8 \cdot 820 = 6561 = 81^2$ olur, yani $n = \frac{-1 \pm 81}{4}$, bu da 20 ya da $-20.5$ eder. Terim sayısı en az 1 olan bir doğal sayıdır, bu yüzden $n = 20$. Kontrol edin: $a_{20} = 3 + 19 \cdot 4 = 79$ ve $\frac{20(3 + 79)}{2} = 820$.
:::

::: pitfall pit:gau-roots (Her kök bir cevap değildir)
Denklemin bir kökü, ancak $n \ge 1$ olan bir doğal sayıysa ve terimler anlamlıysa soruyu cevaplar. $1 + 2 + \dots + n = 100$ ise $n^2 + n - 200 = 0$ olur. Diskriminantı 801 bir kare değildir, bu yüzden hiçbir doğal sayı $n$ için toplam 100 olmaz. Toplamlar $T_{13} = 91$ değerinden $T_{14} = 105$ değerine atlar.
:::

::: example ex:gau-logs (Bir kütük yığını)
Kenji 200 kütüğü bir yığın hâlinde üst üste dizer. @fig:gau-logs içindeki gibi, en alt sırada 20 kütük vardır ve her sıra altındaki sıradan bir kütük azdır. Kaç sıra vardır?

Sıralar $a_1 = 20$ ve $d = -1$ olan bir aritmetik dizi oluşturur, bu yüzden şu eşitlik geçerlidir:
$$ S_n = \frac{n\left(40 - (n - 1)\right)}{2} = \frac{n(41 - n)}{2}. $$
$S_n = 200$ eşitliğinden $n^2 - 41n + 400 = 0$ bulunur, yani $(n - 16)(n - 25) = 0$. İki kök de doğal sayıdır. Ama 25 sıralı bir yığının en üst sırasında $20 - 24 = -4$ kütük gerekir, bu mümkün değildir. Demek ki yığında 16 sıra vardır ve en üst sırada $20 - 15 = 5$ kütük bulunur.
:::

::: figure fig:gau-logs {fig=s20-gau-logs width=0.7}
Aynı türden daha küçük bir yığın: en alt sırada 8 kütük ve yukarıdaki her sırada bir kütük az. 4 sırasında $8 + 7 + 6 + 5 = \frac{4(8 + 5)}{2} = 26$ kütük vardır.
:::

## El sıkışmalar

Bir odadaki her kişi, diğer her kişiyle bir kez el sıkışır. Kaç el sıkışma olur? @fig:gau-handshakes (a) 6 kişiyi bir çember üzerindeki noktalar olarak, her el sıkışmayı da iki nokta arasındaki bir doğru parçası olarak gösteriyor.

::: figure fig:gau-handshakes {fig=s20-gau-handshakes width=0.9}
(a) Altı kişi ve aralarındaki 15 el sıkışma, $5 + 4 + 3 + 2 + 1 = 15$. (b) Bir altıgenin 6 kenarı ve 9 köşegeni. Köşegenler, (a) içindeki el sıkışmalardan 6 kenar çıkarılınca kalanlardır.
:::

::: proposition prop:gau-handshakes (El sıkışmaları)
$n$ kişinin her biri diğer her kişiyle bir kez el sıkışırsa $\frac{n(n - 1)}{2}$ el sıkışma olur.
:::

::: proof
Kişileri bir sıraya dizin. Birinci kişi, kendinden sonra gelen $n - 1$ kişiyle el sıkışır. İkinci kişi, kendinden sonra gelen $n - 2$ kişiyle el sıkışır ve böyle devam eder. Son kişiden sonra kimse yoktur. Bu sayım, her el sıkışmayı sırada önce gelen kişiyle bir kez sayar. Sayı $(n - 1) + (n - 2) + \dots + 1 + 0 = T_{n - 1} = \frac{(n - 1)n}{2}$ olur.
:::

İkinci bir ispat da vardır. $n$ kişinin her biri $n - 1$ el sıkar, bu da $n(n - 1)$ eder. Ama bu sayım her el sıkışmayı, iki kişisinin her biri için bir kez olmak üzere iki kez sayar.

66 el sıkışma olduysa $n(n - 1) = 132$ olur. $n^2 - n - 132 = 0$ denklemi $(n - 12)(n + 11) = 0$ biçiminde çarpanlarına ayrılır, yani 12 kişi vardı.

## Bir çokgenin köşegenleri

Bir [[polygon|çokgenin]] bir [[diagonal|köşegeni]], komşu olmayan iki köşeyi birleştirir. @fig:gau-handshakes (b) içinde bir altıgenin 6 köşesi arasındaki doğru parçaları, (a) içindeki 15 el sıkışmadır. Bunların altısı kenardır, bu yüzden altıgenin $15 - 6 = 9$ köşegeni vardır. Aynı biçimde, $n$ köşeli bir çokgenin köşegen sayısı şudur:
$$ \frac{n(n - 1)}{2} - n = \frac{n(n - 3)}{2} $$
Hangi çokgenin 35 köşegeni vardır? $n(n - 3) = 70$ eşitliğinden $n^2 - 3n - 70 = 0$ bulunur, yani $(n - 10)(n + 7) = 0$ ve $n = 10$.

::: check chk:gau-backwards
1. $1 + 2 + 3 + \dots$ toplamının en az 500 olması için kaç terim toplamamız gerekir?
2. $5 + 7 + 9 + \dots$ toplamının 192 olması için kaç terim gerekir?
3. Bir partide 45 el sıkışma oldu. Partide kaç kişi vardı?
4. 30 köşegeni olan bir çokgen var mıdır?
:::
