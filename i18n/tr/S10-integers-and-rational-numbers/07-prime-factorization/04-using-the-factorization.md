---
title: Asal çarpanlara ayırmayı kullanmak
source: content/S10-integers-and-rational-numbers/07-prime-factorization/04-using-the-factorization.md
source_hash: "8a5fe34b"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir öğretmen 72 sandalyeyi eşit sıralar hâlinde dizmek istiyor. Kaç farklı sıra sayısı mümkündür? Olası her sıra sayısı 72'nin bir bölenidir. 1'den 72'ye kadar her sayıyı deneyebiliriz. [[factorization-into-primes|Asal çarpanlara ayırma]] daha hızlı bir yol verir. $72 = 2^3 \times 3^2$ olduğundan, 72'nin her böleni bu asal sayıların bazılarının çarpımıdır.

::: proposition prop:prm-divisors (Asal çarpanlar yardımıyla bölenleri bulma)
$n$, 1'den büyük bir doğal sayı olsun. Bir $d$ doğal sayısının $n$'yi bölmesi için gerekli ve yeterli koşul, $d$'nin her asal çarpanının $n$'nin asal çarpanları arasında olması ve her asal çarpanın $d$'de en fazla $n$'deki kadar bulunmasıdır.
:::

::: proof
$d$'nin $n$'yi böldüğünü varsayalım, yani $n = d \times e$ olsun. $d$'nin asal çarpanlarının çarpımının yanına $e$'nin asal çarpanlarının çarpımını yazalım. Bunlar birlikte, asal sayıların $n$'ye eşit bir çarpımını verir. @thm:prm-fundamental gereğince bu, $n$'nin asal çarpanlarına ayrılmış hâlidir. Böylece $d$'nin her asal çarpanı, $n$'nin asal çarpanlarına ayrılmış hâlinde en az $d$'deki kadar bulunur. Öte yandan, $d$'nin asal çarpanlarının $n$'nin asal çarpanlarının bir parçası olduğunu varsayalım. $n$'nin geriye kalan asal çarpanlarının çarpımı $e$ olsun. O zaman $d \times e = n$ olur, yani $d$, $n$'yi böler.
:::

Demek ki $72 = 2^3 \times 3^2$ sayısının bir böleni $2^i \times 3^j$ biçimindedir; burada $i$, 0, 1, 2 veya 3, $j$ ise 0, 1 veya 2'dir. $2^0$ ve $3^0$ burada 1 anlamına gelir: o asal sayı kullanılmaz. @fig:prm-divisors bütün bölenleri bir tabloda gösterir. Toplam $4 \times 3 = 12$ bölen vardır, yani öğretmenin 12 seçeneği vardır.

::: figure fig:prm-divisors {fig=s10-prm-divisors width=0.4}
$72 = 2^3 \times 3^2$ sayısının bölenleri. Her satır 2'nin bir kuvvetini, her sütun 3'ün bir kuvvetini kullanır ve her hücre bunların çarpımıdır.
:::

::: proposition prop:prm-count (Bölenlerin sayısı)
$n = p^a \times q^b$ ve $p$ ile $q$ iki farklı asal sayıysa, $n$'nin $(a + 1) \times (b + 1)$ böleni vardır. Aynı kural daha fazla asal sayı için de geçerlidir: her üsse 1 ekleyin ve çarpın.
:::

::: proof
@prop:prm-divisors gereğince bir bölen, $p$ asal sayısını 0'dan $a$'ya kadar bir sayıda kullanır. Bu da $a + 1$ seçenek demektir. Aynı şekilde $q$ için $b + 1$ seçeneği vardır. Her seçim ikilisi bir bölen verir ve @thm:prm-fundamental gereğince farklı ikililer farklı bölenler verir. Böylece $(a + 1) \times (b + 1)$ bölen vardır.
:::

## Tam kareler

Bir doğal sayı, bir $m$ doğal sayısı için $m \times m$'ye eşitse ona tam kare denir; örneğin $36 = 6 \times 6$. Asal çarpanlarına ayrılmış hâllerine bakın: $36 = 2^2 \times 3^2$ ve $144 = 2^4 \times 3^2$. Bütün üsler çifttir.

::: proposition prop:prm-square (Tam karenin üsleri çifttir)
1'den büyük bir doğal sayının tam kare olması için gerekli ve yeterli koşul, asal çarpanlarına ayrılmış hâlindeki her üssün çift olmasıdır.
:::

::: proof
$n = m \times m$ ise $n$'nin asal çarpanlarına ayrılmış hâli, $m$'nin asal çarpanlarının çarpımının iki kez yazılmasıdır. Böylece her asal çarpan çift sayıda bulunur. Öte yandan $n$'nin her üssü çiftse, her asal çarpanın yarısını $m$'ye koyun. O zaman $m \times m = n$ olur.
:::

::: example ex:prm-divisors (Bölenler ve tam kareler)
1. $60 = 2^2 \times 3 \times 5$ sayısının $3 \times 2 \times 2 = 12$ böleni vardır.
2. $2^5 = 32$ sayısının 6 böleni vardır: 1, 2, 4, 8, 16 ve 32.
3. $900 = 2^2 \times 3^2 \times 5^2$ bir tam karedir: $900 = 30 \times 30$.
4. $72 = 2^3 \times 3^2$ tam kare değildir, çünkü 2'nin üssü olan 3 tek sayıdır. Ama $2 \times 72 = 144 = 12 \times 12$ bir tam karedir.
5. Bir asal sayının tam olarak 2 böleni vardır. Üssü 1'dir ve $1 + 1 = 2$.
:::

::: example ex:prm-divisors-non (Örnek olmayan bir durum)
Eren, $72 = 2^3 \times 3^2$ sayısının bölen sayısını $3 \times 2 = 6$ buluyor. Üsleri çarpıyor. Ama bir bölenin içindeki 2'nin üssü 0 da olabilir, bu yüzden 3 değil 4 seçenek vardır. Doğru sonuç $(3 + 1) \times (2 + 1) = 12$'dir.
:::

## Bölenleri saymak için bir yöntem

::: example ex:prm-method-count (360'ın bölenleri)
360'ın kaç böleni vardır? Bunlardan hangileri tam karedir?

Adım 1. Asal çarpanlara ayırın: $360 = 2^3 \times 3^2 \times 5$.

Adım 2. Her üsse 1 ekleyin: $3 + 1 = 4$, $2 + 1 = 3$ ve $1 + 1 = 2$.

Adım 3. Çarpın: $4 \times 3 \times 2 = 24$. Demek ki 360'ın 24 böleni vardır.

Adım 4. Tam kare bir bölen için üslerin çift olması gerekir: $2^0$ veya $2^2$, sonra $3^0$ veya $3^2$, sonra $5^0$. Bu, $2 \times 2 \times 1 = 4$ tam kare bölen verir: 1, 4, 9 ve 36.
:::

::: pitfall pit:prm-plus-one (0 üssünü unutmayın)
Her asal çarpan bir bölenin içinde hiç bulunmayabilir de. Çarpmadan önce her üsse 1 eklemenizin nedeni budur. Küçük bir sayıyla kontrol edin: $4 = 2^2$ sayısının 2 değil, 3 böleni vardır: 1, 2 ve 4.
:::

::: check chk:prm-using-the-factorization
1. $2^2 \times 7 = 28$ sayısının bütün bölenlerini listeleyin.
2. $2^4 \times 3^3$ sayısının kaç böleni vardır?
3. $2^6 \times 5^2$ tam kare midir? Öyleyse hangi sayının karesidir?
4. $2 \times 3^2 \times 5$ ile çarpıldığında tam kare veren en küçük doğal sayıyı bulun.
:::
