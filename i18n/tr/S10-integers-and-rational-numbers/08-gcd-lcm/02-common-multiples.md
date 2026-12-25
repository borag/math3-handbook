---
title: Ortak katlar
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/02-common-multiples.md
source_hash: "0d6e52a4"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bölümün başındaki otobüslere geri dönün. A otobüsü her 4 dakikada bir, B otobüsü de her 6 dakikada bir kalkar. A otobüsünün kalkış zamanları 4'ün katları, B otobüsünün kalkış zamanları ise 6'nın katlarıdır. @fig:gcl-buses ikisini de dakikaları gösteren bir doğru üzerinde gösterir. İki listede de bulunan zamanlar 12, 24, 36 ve böyle devam eder. Bunlar 4 ve 6'nın ortak katlarıdır ve en küçüğü 12'dir.

::: figure fig:gcl-buses {fig=s10-gcl-buses width=0.85}
Doğrunun üstünde 4'lük, altında 6'lık sıçramalar. 4 ve 6'nın ortak katları olan 12, 24 ve 36'da buluşurlar.
:::

::: definition def:gcl-lcm (En küçük ortak kat) {lean="none: the school definition as the smallest common multiple; Mathlib defines Nat.lcm a b as a * b / Nat.gcd a b and proves Nat.lcm_dvd"}
İki sayının ortak katı, iki sayıya da bölünen bir sayıdır. $a$ ve $b$ sayılarının 0'dan büyük ortak katlarının en küçüğüne bu sayıların **en küçük ortak kat**ı denir. Bunu kısaca $\operatorname{EKOK}(a, b)$ diye yazarız.
:::

Böylece $\operatorname{EKOK}(4, 6) = 12$ olur. $a \times b$ çarpımı her zaman bir ortak kattır, bu yüzden en küçük ortak kat hiçbir zaman $a \times b$'den büyük değildir. Ama daha küçük olabilir: $4 \times 6 = 24$ ve $\operatorname{EKOK}(4, 6) = 12$.

@fig:gcl-buses içindeki 12, 24 ve 36 ortak katlarının hepsi 12'nin katıdır. Bu bir rastlantı değildir.

::: proposition prop:gcl-multiples-of-lcm (Her ortak kat, EKOK'un katıdır)
$L = \operatorname{EKOK}(a, b)$ olsun. $a$ ile $b$ sayılarının her ortak katı $L$'nin katıdır.
:::

::: proof
$m$, $a$ ve $b$'nin bir ortak katı olsun. $m$'yi $L$'ye kalanlı olarak bölelim: $m = q \times L + r$; burada $r$ kalanı $L$'den küçüktür. Hem $m$ hem de $q \times L$, $a$'nın katıdır; bu yüzden farkları $r$ de $a$'nın katıdır. Aynı şekilde $r$, $b$'nin de katıdır. $r$, 0'dan büyük olsaydı $L$'den küçük bir ortak kat olurdu. Bu mümkün değildir. Öyleyse $r = 0$ ve $m = q \times L$, $L$'nin katıdır.
:::

::: example ex:gcl-lcm (En küçük ortak katlar)
1. $\operatorname{EKOK}(4, 6) = 12$.
2. $\operatorname{EKOK}(12, 18) = 36$: 18'in katları 18, 36, 54, ... şeklinde sıralanır; 36, bunlar arasında 12'ye bölünen ilk sayıdır.
3. $\operatorname{EKOK}(5, 7) = 35$. Aralarında asal sayılar için en küçük ortak kat, sayıların çarpımıdır.
4. $\operatorname{EKOK}(6, 18) = 18$, çünkü 6, 18'i böler.
5. $\operatorname{EKOK}(8, 12) = 24$.
:::

::: example ex:gcl-lcm-non (Örnek olmayan bir durum)
Mia, 12 ve 18'in en küçük ortak katının $12 \times 18 = 216$ olduğunu söylüyor. 216'nın bir ortak kat olduğu doğrudur. Ama 36 daha küçük bir ortak kattır, bu yüzden 216 en küçük ortak kat değildir. Çarpım, yalnızca iki sayı aralarında asal olduğunda en küçük ortak kattır.
:::

## Ortak paydalar

$\tfrac{1}{4} + \tfrac{1}{6}$ toplamını bulmak için iki kesri de aynı paydayla yazın. 4 ve 6'nın herhangi bir ortak katı kullanılabilir ama en küçüğü olan 12, sayıları küçük tutar: $\tfrac{1}{4} + \tfrac{1}{6} = \tfrac{3}{12} + \tfrac{2}{12} = \tfrac{5}{12}$.

::: example ex:gcl-method-denominator (En küçük ortak paydayla toplama)
$\tfrac{5}{12} + \tfrac{7}{18}$ toplamını bulun.

Adım 1. $\operatorname{EKOK}(12, 18)$ değerini bulun. 18'in katları 18, 36, ... şeklindedir ve 12, 36'yı böler. Böylece ortak payda 36 olur.

Adım 2. Her kesri 36 paydasıyla yazın: $\tfrac{5}{12} = \tfrac{15}{36}$ olur, çünkü $36 \div 12 = 3$. Ayrıca $\tfrac{7}{18} = \tfrac{14}{36}$ olur, çünkü $36 \div 18 = 2$.

Adım 3. Payları toplayın: $\tfrac{15}{36} + \tfrac{14}{36} = \tfrac{29}{36}$.

Adım 4. En sade hâli kontrol edin: 29 asaldır ve 36'yı bölmez, bu yüzden $\tfrac{29}{36}$ en sade hâldedir.
:::

::: pitfall pit:gcl-mix-up (Bölen mi, kat mı?)
En büyük ortak bölen, küçük olan sayıdan hiçbir zaman büyük değildir. En küçük ortak kat, büyük olan sayıdan hiçbir zaman küçük değildir. 12 ve 18 için $\operatorname{EBOB} = 6$ ve $\operatorname{EKOK} = 36$ olur. Cevabınız bu kurallara uymuyorsa iki kavramı birbirine karıştırmışsınız demektir. İki kenara da tam uyan karolar için bir bölen gerekir. Aynı anda denk gelen zamanlar için bir kat gerekir.
:::

::: check chk:gcl-common-multiples
1. 6 ve 8'in ilk üç ortak katını sıralayın ve $\operatorname{EKOK}(6, 8)$ değerini bulun.
2. $\operatorname{EKOK}(9, 12)$ ve $\operatorname{EKOK}(7, 9)$ değerlerini bulun.
3. $\tfrac{3}{8} + \tfrac{5}{12}$ toplamını en küçük ortak paydayla bulun.
4. Bir ışık her 10 saniyede bir, diğeri her 15 saniyede bir yanıp sönüyor. Şu anda birlikte yanıp sönüyorlar. Bundan sonra ne zaman birlikte yanıp sönerler?
:::
