---
title: Alıştırmalar
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/exercises.md
source_hash: "e5d19920"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

::: exercise exr:gcl-lists {level=1}
Ortak bölenleri listeleyin ve en büyük ortak böleni bulun.

1. 16 ve 24.
2. 20 ve 45.
3. 14 ve 15.
:::

::: exercise exr:gcl-coprime {level=1}
Hangi ikililer aralarında asaldır?

1. 9 ve 16.
2. 12 ve 27.
3. 17 ve 51.
4. 25 ve 36.
:::

::: exercise exr:gcl-simplify {level=1}
Her kesri en sade hâline getirin.

1. $\tfrac{18}{24}$.
2. $\tfrac{35}{49}$.
3. $\tfrac{48}{72}$.
:::

::: exercise exr:gcl-multiples {level=1}
En küçük ortak katı bulun.

1. 3 ve 5.
2. 6 ve 9.
3. 10 ve 15.
4. 8 ve 16.
:::

::: exercise exr:gcl-add {level=1}
En küçük ortak paydayı kullanın.

1. $\tfrac{1}{6} + \tfrac{3}{8}$.
2. $\tfrac{5}{6} - \tfrac{3}{10}$.
:::

::: exercise exr:gcl-primes {level=1}
$a = 2^3 \times 3 \times 5^2$ ve $b = 2^2 \times 3^3 \times 5$ olsun. $\operatorname{EBOB}(a, b)$ ve $\operatorname{EKOK}(a, b)$ değerlerini asal çarpanların çarpımı biçiminde ve sayı olarak bulun.
:::

::: exercise exr:gcl-subtract {level=1}
@prop:gcl-subtract içindeki gibi çıkarma işlemini kullanarak $\operatorname{EBOB}(56, 21)$ değerini bulun.
:::

::: exercise exr:gcl-tiles {level=2}
Bir zemin 360 cm'ye 504 cm boyutlarındadır. Zemin, kesme yapılmadan aynı büyüklükte kare karolarla kaplanıyor. Mümkün olan en büyük karonun kenar uzunluğunu ve bu karoların sayısını bulun.
:::

::: exercise exr:gcl-bags {level=2}
Ayşe'nin 48 kurşun kalemi ve 60 silgisi var. Her torbanın içindekiler aynı olacak şekilde hepsini torbalara koyuyor. En fazla kaç torba yapabilir? Her torbada ne var?
:::

::: exercise exr:gcl-gears {level=2}
İki dişli birbirine değiyor. Birinde 12, diğerinde 18 diş var. Her dişlinin bir dişinde bir işaret var ve iki işaret şu anda birbirine değiyor. İşaretler yeniden birbirine değmeden önce her dişlinin kaç tur dönmesi gerekir?
:::

::: exercise exr:gcl-lights {level=2}
Üç ışık sırasıyla 6, 8 ve 10 saniyede bir yanıp sönüyor. Şu anda birlikte yanıp sönüyorlar. Kaç saniye sonra yeniden birlikte yanıp sönerler?
:::

::: exercise exr:gcl-product {level=2}
$a$ ve $b$ sayılarının en büyük ortak böleni 6, en küçük ortak katı 180'dir. Sayılardan biri 36'dır. Diğer sayıyı bulun ve cevabınızı kontrol edin.
:::

::: exercise exr:gcl-euclid {level=2}
Kalanlarla Öklid yöntemini kullanın.

1. $\operatorname{EBOB}(1001, 165)$.
2. $\operatorname{EBOB}(299, 247)$.
:::

::: exercise exr:gcl-hard-fraction {level=2}
$\tfrac{323}{391}$ kesrini en sade hâline getirin. En büyük ortak böleni bulmak için Öklid yöntemini kullanın.
:::

::: exercise exr:gcl-true-false {level=2}
Doğru mu, yanlış mı? Bir gerekçe ya da örnek verin.

1. $\operatorname{EBOB}(a, b)$, $a$ ve $b$ sayılarından küçük olandan asla büyük değildir.
2. $\operatorname{EKOK}(a, b)$ her zaman $a \times b$'dir.
3. $a$ ile $b$'nin ikisi de çiftse bu sayılar aralarında asal değildir.
4. İki asal sayı her zaman aralarında asaldır.
:::

::: exercise exr:gcl-consecutive {level=2}
@prop:gcl-subtract kullanarak 20 ve 21 gibi ardışık iki doğal sayının her zaman aralarında asal olduğunu gösterin. $\operatorname{EKOK}(20, 21)$ kaçtır?
:::

::: exercise exr:gcl-errors {level=2}
Her satırda bir hata var. Hatayı bulun ve düzeltin.

1. $\operatorname{EBOB}(12, 18) = 2^2 \times 3^2 = 36$.
2. $\operatorname{EKOK}(4, 10) = 40$.
3. Öklid yöntemi $30 = 2 \times 12 + 6$ ve $12 = 2 \times 6 + 0$ verdiğine göre $\operatorname{EBOB}(30, 12) = 0$.
:::

::: exercise exr:gcl-golden {level=3}
1. Öklid yöntemini kullanarak 13'e 8 boyutlarındaki bir dikdörtgeni @fig:gcl-squares içindeki gibi karelere ayırın. Karelerin kenarlarını listeleyin.
2. Son karenin kenarının neden $\operatorname{EBOB}(13, 8)$ olduğunu açıklayın.
3. 21'e 13 boyutlarındaki bir dikdörtgeni aynı şekilde karelere ayırın. Karelerin kenarları hakkında ne fark ediyorsunuz?
:::

::: exercise exr:gcl-three {level=3}
Üç sayı için $\operatorname{EBOB}(a, b, c)$, üçünü de bölen en büyük sayıdır; $\operatorname{EKOK}(a, b, c)$ ise üçünün de böldüğü 0'dan büyük en küçük sayıdır. $\operatorname{EBOB}(a, b, c) \times \operatorname{EKOK}(a, b, c) = a \times b \times c$ eşitliği doğru mudur? Bunu 2, 4 ve 6 sayılarıyla deneyin ve üsleri kullanarak açıklayın.
:::

::: exercise exr:gcl-big-lcm {level=3}
$\operatorname{EKOK}(391, 493)$ değerini katları listelemeden ve önce asal çarpanlara ayırmadan bulun.
:::

## Konuşalım

- Her hikâyede bir ortak bölene mi yoksa ortak kata mı ihtiyacınız olduğuna karar verin: zemine döşenen karolar, aynı anda kalkan otobüsler, içindekileri aynı olan torbalar, dişliler. Karar vermenize hangi soru yardımcı olur?
- $\operatorname{EBOB}(a, b)$ değerini bulmanın hangi yolunu en çok seviyorsunuz: listeler, asal çarpanlar ya da Öklid yöntemi? Büyük sayılar için hangisi en hızlıdır?
- Bir arkadaşınıza @fig:gcl-squares içindeki dikdörtgeni kullanarak $\operatorname{EBOB}(a, b) = \operatorname{EBOB}(a - b, b)$ eşitliğinin neden doğru olduğunu öğretin.
- Küçük proje: yakınınızda düzenli aralıklarla gelen iki otobüs ya da tren veya düzenli aralıklarla yanıp sönen iki ışık bulun. Ne zaman birlikte geldiklerini ya da yanıp söndüklerini bulun ve bir saatle kontrol edin.
