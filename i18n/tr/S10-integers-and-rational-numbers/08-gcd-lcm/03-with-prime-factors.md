---
title: Asal çarpanlarla
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/03-with-prime-factors.md
source_hash: "2634d06b"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bölen ve kat listeleri küçük sayılar için işe yarar. $\operatorname{EBOB}(360, 84)$ için listeler uzundur. [[factorization-into-primes|Asal çarpanlara ayırma]] daha hızlı bir yol sunar. $360 = 2^3 \times 3^2 \times 5$ ve $84 = 2^2 \times 3 \times 7$ yazın. Bölüm 7'ye göre, bir ortak bölen yalnızca her iki sayıda da bulunan asal çarpanları kullanabilir. Her asal çarpanın tekrar sayısı da iki sayının her birindeki tekrar sayısını aşamaz. Bu yüzden en büyük ortak bölen, ortak asal çarpanların her birini olabildiğince çok kez alır: $2^2 \times 3 = 12$.

@fig:gcl-primes asal çarpanları iki çembere yerleştirir. Ortak asal çarpanlar kesişimdedir. Çarpımları en büyük ortak bölendir. Resimdeki bütün sayıların çarpımı en küçük ortak kattır: $2^3 \times 3^2 \times 5 \times 7 = 2520$.

::: figure fig:gcl-primes {fig=s10-gcl-primes width=0.55}
$360 = 2^3 \times 3^2 \times 5$ ve $84 = 2^2 \times 3 \times 7$ sayılarının asal çarpanları. Kesişimde ortak asal çarpanlar olan 2, 2 ve 3 bulunur. Bunların çarpımı $\operatorname{EBOB}(360, 84) = 12$ olur. Resimdeki bütün asal çarpanların çarpımı $\operatorname{EKOK}(360, 84) = 2520$ olur.
:::

::: proposition prop:gcl-exponents (Üslerden EBOB ve EKOK)
$a$ ve $b$'yi asal çarpanlarına ayırın. Bu durumda:

1. $\operatorname{EBOB}(a, b)$, iki sayıda da bulunan asal çarpanların çarpımıdır; her asal çarpan, iki üssünden küçük olanıyla alınır;
2. $\operatorname{EKOK}(a, b)$, sayılardan en az birinde bulunan asal çarpanların çarpımıdır; her asal çarpan, iki üssünden büyük olanıyla alınır.

Bir asal çarpan, sayılardan birinde yoksa oradaki üssü 0'dır.
:::

::: proof
Bölüm 7'ye göre, $d$'nin $a$'yı bölmesi için gerekli ve yeterli koşul, her asal çarpanın $d$'de en fazla $a$'daki kadar bulunmasıdır. Böylece $d$'nin hem $a$'yı hem $b$'yi bölmesi için gerekli ve yeterli koşul, $d$'nin her üssünün $a$ ve $b$'deki üslerden küçük olanı aşmamasıdır. Böyle $d$ sayılarının en büyüğü, her asal çarpan için tam olarak küçük olan üssü kullanır. Aynı şekilde, $a$ ve $b$'nin ikisinin de $m$'yi bölmesi için gerekli ve yeterli koşul, $m$'nin her üssünün iki üsten büyük olanına eşit ya da ondan büyük olmasıdır. Böyle $m$ sayılarının en küçüğü tam olarak büyük olan üssü kullanır.
:::

::: proposition prop:gcl-product (EBOB ile EKOK'un çarpımı)
Bütün $a$ ve $b$ sayıları için, $\operatorname{EBOB}(a, b) \times \operatorname{EKOK}(a, b) = a \times b$.
:::

::: proof
Bir asal sayıya bakalım. Bu asalın $a$'daki üssü $i$, $b$'deki üssü $j$ olsun. Bu asalın $\operatorname{EBOB}(a, b)$ içindeki üssü $i$ ile $j$'den küçük olanı, $\operatorname{EKOK}(a, b)$ içindeki üssü ise büyük olanıdır. Küçük üs ile büyük üssün toplamı $i + j$'dir. Böylece bu asalın üssü eşitliğin iki tarafında da $i + j$ olur. Bu her asal için doğrudur, dolayısıyla iki taraf eşittir.
:::

::: example ex:gcl-exponents (Üsleri kullanma)
1. $12 = 2^2 \times 3$ ve $18 = 2 \times 3^2$. O hâlde $\operatorname{EBOB}(12, 18) = 2 \times 3 = 6$ ve $\operatorname{EKOK}(12, 18) = 2^2 \times 3^2 = 36$. Kontrol: $6 \times 36 = 216 = 12 \times 18$.
2. $\operatorname{EBOB}(360, 84) = 12$ ve $\operatorname{EKOK}(360, 84) = 2520$. Kontrol: $12 \times 2520 = 30\,240 = 360 \times 84$.
3. $45 = 3^2 \times 5$ ve $28 = 2^2 \times 7$ sayılarının ortak asal çarpanı yoktur, bu yüzden $\operatorname{EBOB}(45, 28) = 1$ ve $\operatorname{EKOK}(45, 28) = 45 \times 28 = 1260$.
:::

::: example ex:gcl-exponents-non (Örnek olmayan bir durum)
Eren, $\operatorname{EBOB}(12, 18)$ değerini büyük üslerle buluyor: $2^2 \times 3^2 = 36$. Ama 36, 12'yi bölmez, bu yüzden ortak bölen olamaz. Büyük üsler en küçük ortak katı verir. En büyük ortak bölen küçük üsleri kullanır.
:::

## Asal çarpanlarla bir yöntem

::: example ex:gcl-method-primes (120 ile 252'nin EBOB'u ve EKOK'u)
$\operatorname{EBOB}(120, 252)$ ve $\operatorname{EKOK}(120, 252)$ değerlerini bulun.

Adım 1. Sayıları asal çarpanlarına ayırın: $120 = 2^3 \times 3 \times 5$ ve $252 = 2^2 \times 3^2 \times 7$.

Adım 2. Üslerin tablosunu yapın. 2 için: 3 ve 2. 3 için: 1 ve 2. 5 için: 1 ve 0. 7 için: 0 ve 1.

Adım 3. EBOB için küçük üsleri alın: $2^2 \times 3 = 12$.

Adım 4. EKOK için büyük üsleri alın: $2^3 \times 3^2 \times 5 \times 7 = 2520$.

Adım 5. @prop:gcl-product ile kontrol edin: $12 \times 2520 = 30\,240$ ve $120 \times 252 = 30\,240$.
:::

::: pitfall pit:gcl-missing-prime (EKOK'ta bir asal çarpanı atlamayın)
Yalnızca sayılardan birinde bulunan bir asal çarpan, EBOB'da yer almaz ama EKOK'ta yer alır. Yukarıdaki örnekte 5 ve 7'nin her biri yalnızca bir sayıda vardır. Bunlar EKOK'ta bulunmalıdır, yoksa EKOK iki sayının da katı olmaz.
:::

::: check chk:gcl-with-prime-factors
1. $\operatorname{EBOB}(2^3 \times 3^2, 2 \times 3^3 \times 5)$ değerini ve aynı iki sayının EKOK'unu bulun.
2. Asal çarpanları kullanarak $\operatorname{EBOB}(90, 84)$ ve $\operatorname{EKOK}(90, 84)$ değerlerini bulun.
3. $\operatorname{EBOB}(a, b) = 4$ ve $a \times b = 960$. $\operatorname{EKOK}(a, b)$ değerini bulun.
4. EBOB neden büyük üssü değil de küçük üssü kullanır?
:::
