---
title: "Merdivenler ve üçgensel sayılar"
source: content/S20-sequences-and-series/03-gauss-sum/02-gau-triangular.md
source_hash: "28bc0494"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S8'de satırlarında 1, 2, 3, ... nokta bulunan nokta merdivenleri yapmıştınız. Bu merdivenlerdeki nokta sayıları, [[triangle-number|üçgensel sayılar]] olan 1, 3, 6, 10, 15 ve devamıdır. $n$ satırlı üçgensel sayıyı $T_n$ ile yazarız, yani $T_n = 1 + 2 + \dots + n$. @prop:gau-first-n gereğince şu eşitlik geçerlidir:
$$ T_n = \frac{n(n + 1)}{2}. $$
Bu kısımda aynı formülü resimlerle görüyoruz ve üçgensel sayılar hakkında daha fazla bilgi buluyoruz.

## İki merdiven bir dikdörtgen yapar

@fig:gau-staircase (a), ilk sütunda 1, son sütunda 6 kare bulunan, $T_6$ kareden oluşan bir merdiven kuruyor. Merdivenin yarım dönüşle çevrilmiş bir kopyası onun üstüne oturur. İkisi birlikte 6 sütunlu ve 7 satırlı bir dikdörtgeni doldurur, yani $2T_6 = 6 \cdot 7 = 42$ ve $T_6 = 21$ olur. Bu, @fig:gau-rows içindeki iki satırın resmidir: dikdörtgenin her sütununda bir $k$ sayısı ve eşi $7 - k$ bulunur.

::: figure fig:gau-staircase {fig=s20-gau-staircase width=1}
(a) $T_6 = 21$ kareden oluşan koyu merdiven ve onun çevrilmiş açık renkli kopyası, $6 \cdot 7 = 42$ karelik bir dikdörtgeni doldurur. (b) Koyu $T_6$ ve açık $T_5$ merdivenleri, $6 \cdot 6 = 36$ karelik bir kareyi doldurur.
:::

## Ardışık iki üçgensel sayı bir tam kare yapar

@fig:gau-staircase (b) içinde kopya bir basamak aşağıdadır. $T_5$ merdiveni, $T_6$ merdiveninin üstüne oturur ve ikisi $6 \times 6$ boyutlarında bir kareyi doldurur. Demek ki ardışık iki üçgensel sayının toplamı bir [[square-number|tam karedir]].

::: proposition prop:gau-neighbours (Ardışık iki üçgensel sayı)
Her $n \ge 1$ doğal sayısı için $T_{n - 1} + T_n = n^2$. Burada $T_0 = 0$.
:::

::: proof
$T_n$ formülüne göre şu eşitlik geçerlidir:
$$ T_{n - 1} + T_n = \frac{(n - 1)n}{2} + \frac{n(n + 1)}{2} = \frac{n\left((n - 1) + (n + 1)\right)}{2} = \frac{n \cdot 2n}{2} = n^2. $$
$n = 1$ için formül $T_0 = \frac{0 \cdot 1}{2} = 0$ verir, bu yüzden önerme $0 + 1 = 1$ olur ve doğrudur.
:::

Örneğin $T_9 + T_{10} = 45 + 55 = 100 = 10^2$. Ardışık iki üçgensel sayının farkı daha da basittir: $T_n - T_{n - 1} = n$, çünkü $T_n$, $T_{n - 1}$'den bir satır fazladır ve bu satırda $n$ kare vardır.

## Sekiz merdiven ve bir kare

İşte daha tuhaf bir bilgi. Bir üçgensel sayıyı 8 ile çarpın ve 1 ekleyin. $T_1, T_2, T_3, T_4 = 1, 3, 6, 10$ sayılarından 9, 25, 49, 81 elde ederiz. Bunlar 3, 5, 7 ve 9'un karesidir.

::: proposition prop:gau-eight (Bir üçgensel sayının sekiz katı)
Her $n \ge 1$ doğal sayısı için $8T_n + 1 = (2n + 1)^2$.
:::

::: proof
$8T_n + 1 = 8 \cdot \frac{n(n + 1)}{2} + 1 = 4n^2 + 4n + 1 = (2n + 1)^2$, S15'teki [[square-of-sum|toplamın karesi]] özdeşliği gereğince.
:::

@fig:gau-pinwheel aynı bilgiyi gösteriyor. $n \times (n + 1)$ karelik dört dikdörtgen ortadaki küçük bir karenin çevresine dizilir ve kenarı $2n + 1$ olan bir kareyi doldurur. Her dikdörtgen, @fig:gau-staircase (a) içindeki gibi iki merdivenden oluşur. Böylece büyük karede 8 merdiven ve bir kare daha vardır.

::: figure fig:gau-pinwheel {fig=s20-gau-pinwheel width=0.6}
Her biri $T_3 = 6$ kareden oluşan sekiz merdiven, dört çift hâlinde ortadaki bir karenin çevresine dizilir. Birlikte $7 \cdot 7 = 49 = 8 \cdot 6 + 1$ karelik bir kareyi doldurur.
:::

Bu bilgi bir ölçüt verir. $m \ge 1$ doğal sayısı, ancak ve ancak $8m + 1$ bir doğal sayının karesi ise üçgensel sayıdır. $8m + 1 = k^2$ ise $k$ tek sayıdır ve $m = T_n$ olur, burada $n = \frac{k - 1}{2}$.

::: example ex:gau-test (Üçgensel sayı mı?)
210 bir üçgensel sayı mı? $8 \cdot 210 + 1 = 1681 = 41^2$. Evet: $\frac{41 - 1}{2} = 20$ olduğundan $210 = T_{20}$. Kontrol edin: $\frac{20 \cdot 21}{2} = 210$.

500 bir üçgensel sayı mı? $8 \cdot 500 + 1 = 4001$. Ama $63^2 = 3969$ ve $64^2 = 4096$, bu yüzden 4001 ardışık iki tam karenin arasındadır ve tam kare değildir. Demek ki 500 bir üçgensel sayı değildir. $T_{31} = 496$ ile $T_{32} = 528$ arasında yer alır.
:::

::: check chk:gau-triangular
1. $T_{12}$ ve $T_{13}$ değerlerini bulun ve $T_{12} + T_{13} = 13^2$ olduğunu kontrol edin.
2. @fig:gau-staircase (a) ile $T_n$'nin neden $n(n + 1)$'in yarısı olduğunu açıklayın.
3. 300 bir üçgensel sayı mı? 400 mü?
4. $8 \cdot 36 + 1 = 289$ hangi üçgensel sayıyla bağlantılıdır?
:::
