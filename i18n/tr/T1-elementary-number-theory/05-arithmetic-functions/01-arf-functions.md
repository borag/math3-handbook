---
title: Aritmetik fonksiyonlar
source: content/T1-elementary-number-theory/05-arithmetic-functions/01-arf-functions.md
source_hash: "9e2c91a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$'nin kaç böleni vardır, bunların toplamı nedir, $n$'ye kadar kaç sayı $n$ ile aralarında asaldır? Her soru, $n$'nin bir fonksiyonunu verir.

::: definition def:arf-arithmetic-function (Aritmetik fonksiyon)
**Aritmetik fonksiyon** (arithmetic function), pozitif tam sayılardan karmaşık sayılara giden bir $f$ fonksiyonudur.
:::

::: lean def:arf-arithmetic-function
:::

Fonksiyonlarımızın çoğu tam sayı değeri alır. Bu bölümde bir toplamın ya da çarpımın altındaki $d \mid n$ ifadesi, $d$'nin $n$'nin pozitif bölenleri üzerinde gezdiği anlamına gelir. $p$ ise her zaman bir asal sayıyı gösterir.

## Bölen fonksiyonları

İlk örnekler $n$'nin bölenlerini sayar ve toplar. **Bölen fonksiyonu** (divisor function) $\tau(n)$, $n$'nin pozitif bölenlerinin sayısıdır. **Bölenler toplamı fonksiyonu** (sum-of-divisors function) $\sigma(n)$ ise bunların toplamıdır:
$$
\tau(n) = \sum_{d \mid n} 1, \qquad \sigma(n) = \sum_{d \mid n} d, \qquad \sigma_k(n) = \sum_{d \mid n} d^k .
$$
Üçüncü fonksiyon $k$. kuvvetleri toplar, dolayısıyla $\tau = \sigma_0$ ve $\sigma = \sigma_1$ olur. Örneğin 12'nin bölenleri $1, 2, 3, 4, 6, 12$'dir. Böylece $\tau(12) = 6$, $\sigma(12) = 28$ ve $\sigma_2(12) = 1 + 4 + 9 + 16 + 36 + 144 = 210$ olur. Bazı kitaplar $\tau(n)$ yerine $d(n)$ yazar.

@prop:pc-divisors gereğince, $n = p_1^{a_1} \cdots p_r^{a_r}$ sayısının bölenleri, $0 \leq b_i \leq a_i$ olmak üzere $p_1^{b_1} \cdots p_r^{b_r}$ çarpımlarıdır. Dolayısıyla $\tau(n) = (a_1 + 1) \cdots (a_r + 1)$ olur; F1'de @exr:pc-divisor-count alıştırmasında bunu ispatlamanız istenmişti. @sec:arf-multiplicative bu formülü ve $\sigma$ formülünü, aynı anda birçok fonksiyon için işleyen bir yolla ispatlar.

## Asal çarpanları saymak

İki fonksiyon $n$'nin asal çarpanlarını sayar. $\omega(n)$, $n$'yi bölen farklı asalların sayısı olsun. $\Omega(n)$ ise asal çarpanların katlılıklarıyla birlikte sayılmış sayısı olsun. $n = p_1^{a_1} \cdots p_r^{a_r}$ için
$$
\omega(n) = r, \qquad \Omega(n) = a_1 + \dots + a_r .
$$
Yani $12 = 2 \cdot 2 \cdot 3$ olduğundan $\omega(12) = 2$ ve $\Omega(12) = 3$'tür. Her zaman $\omega(n) \leq \Omega(n)$ olur. Eşitlik, ancak ve ancak 1'den büyük hiçbir kare $n$'yi bölmüyorsa sağlanır. Böyle bir $n$ sayısına karesiz denir. $1, 2, 3, 5, 6, 7, 10, 11$ sayıları karesizdir, $4, 8, 9, 12$ ise değildir.

## Möbius, Liouville ve von Mangoldt fonksiyonları

Sonraki üç fonksiyon ilk bakışta tuhaf görünür. Ne işe yaradıkları @sec:arf-mobius kısmında ve Bölüm 10'da anlaşılır.

::: definition def:arf-mobius (Möbius fonksiyonu)
Bir $n$ pozitif tam sayısı için şunu tanımlayın:
$$
\mu(n) = \begin{cases} 1 & \text{eğer } n = 1, \\ (-1)^r & \text{eğer } n = p_1 p_2 \cdots p_r \text{ ise, şu farklı asallarla: } p_i, \\ 0 & \text{eğer } p^2 \mid n \text{ ise, bir asal için: } p. \end{cases}
$$
:::

::: lean def:arf-mobius
:::

Bu $\mu$ fonksiyonuna **Möbius fonksiyonu** (Möbius function) denir. Karesiz olmayan sayılarda değeri 0'dır. Karesiz bir $n$ için değeri $(-1)^{\omega(n)}$'dir. Yani $\mu(2) = \mu(3) = -1$, $\mu(6) = 1$, $\mu(4) = 0$ ve $\mu(30) = -1$ olur. @sec:arf-mobius içindeki @fig:arf-mobius, 100'e kadar olan değerlerini gösterir.

$\lambda(n) = (-1)^{\Omega(n)}$ fonksiyonuna **Liouville fonksiyonu** (Liouville function) denir. Karesiz sayılarda $\mu$ ile aynıdır ama hiçbir zaman 0 olmaz: $\lambda(4) = 1$ ve $\lambda(12) = -1$. Şu fonksiyona da **von Mangoldt fonksiyonu** (von Mangoldt function) denir:
$$
\Lambda(n) = \begin{cases} \log p & \text{eğer } n = p^k \text{ ise; burada asal: } p \text{, üs: } k \geq 1, \\ 0 & \text{diğer durumlarda.} \end{cases}
$$
Burada $\log$ doğal logaritmadır. Yani $\Lambda(8) = \log 2$, $\Lambda(9) = \log 3$ ve $\Lambda(12) = 0$ olur. $n \leq x$ üzerinden $\Lambda(n)$ toplamı, $x$'e kadar olan asalları ölçer. Bölüm 10 bunu Chebyshev'in sınırlarını ispatlamak için kullanır.

Tablo, bu kısımdaki fonksiyonları $n \leq 12$ için listeler.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\tau(n)$ | 1 | 2 | 2 | 3 | 2 | 4 | 2 | 4 | 3 | 4 | 2 | 6 |
| $\sigma(n)$ | 1 | 3 | 4 | 7 | 6 | 12 | 8 | 15 | 13 | 18 | 12 | 28 |
| $\varphi(n)$ | 1 | 1 | 2 | 2 | 4 | 2 | 6 | 4 | 6 | 4 | 10 | 4 |
| $\omega(n)$ | 0 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 2 | 1 | 2 |
| $\Omega(n)$ | 0 | 1 | 1 | 2 | 1 | 2 | 1 | 3 | 2 | 2 | 1 | 3 |
| $\mu(n)$ | 1 | $-1$ | $-1$ | 0 | $-1$ | 1 | $-1$ | 0 | 0 | 1 | $-1$ | 0 |
| $\lambda(n)$ | 1 | $-1$ | $-1$ | 1 | $-1$ | 1 | $-1$ | $-1$ | 1 | 1 | $-1$ | $-1$ |
| $\Lambda(n)$ | 0 | $\log 2$ | $\log 3$ | $\log 2$ | $\log 5$ | 0 | $\log 7$ | $\log 2$ | $\log 3$ | 0 | $\log 11$ | 0 |

Basit olan ama @sec:arf-convolution içinde işe yarayan üç fonksiyon daha vardır. $\mathbf{1}(n) = 1$ sabit fonksiyonunu $\mathbf{1}$ ile, $\mathrm{id}(n) = n$ özdeşlik fonksiyonunu $\mathrm{id}$ ile, $\varepsilon(1) = 1$ ve $n > 1$ için $\varepsilon(n) = 0$ olan fonksiyonu $\varepsilon$ ile gösterin.

::: example ex:arf-360 (360'ta bütün fonksiyonlar)
$n = 360 = 2^3 \cdot 3^2 \cdot 5$ olsun. Bölenler $a \leq 3$, $b \leq 2$, $c \leq 1$ olmak üzere $2^a 3^b 5^c$ sayılarıdır, dolayısıyla $\tau(360) = 4 \cdot 3 \cdot 2 = 24$ olur. $(1 + 2 + 4 + 8)(1 + 3 + 9)(1 + 5)$ çarpımını açmak her böleni bir kez verir, dolayısıyla $\sigma(360) = 15 \cdot 13 \cdot 6 = 1170$ olur. Ayrıca $\varphi(360) = 360 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 96$, $\omega(360) = 3$, $\Omega(360) = 6$ bulunur. $4 \mid 360$ olduğundan $\mu(360) = 0$, ayrıca $\lambda(360) = 1$ olur. 360 bir asal kuvveti olmadığından $\Lambda(360) = 0$'dır.
:::

Bu fonksiyonların $N$'ye kadar tablosunu çıkarmak için, bir sonraki kısımdaki @alg:arf-sieve her $n$'yi çarpanlarına ayırmaktan kaçınır.

::: check chk:arf-functions
1. $\tau$, $\sigma$, $\mu$ ve $\lambda$ fonksiyonlarını 30, 32 ve 45'te hesaplayın.
2. $n$ karesiz olduğunda $\mu(n) = \lambda(n)$ olduğunu ve $\mu(n)^2 = 1$ eşitliğinin ancak ve ancak $n$ karesiz ise sağlandığını gösterin.
3. Hangi $n$ için $\Lambda(n) = \log n$ olur?
:::
