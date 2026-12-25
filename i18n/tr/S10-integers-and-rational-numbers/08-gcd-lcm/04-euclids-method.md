---
title: Öklid'in yöntemi
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/04-euclids-method.md
source_hash: "3fdb7613"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

$\operatorname{EBOB}(1071, 462)$ değerini bulun. Bu sayıları asal çarpanlarına ayırmak kolay değildir. Öklid, hiç çarpanlara ayırma gerektirmeyen bir yöntem buldu. Bu yöntem, çıkarma işlemiyle ilgili tek bir özelliğe dayanır.

::: proposition prop:gcl-subtract (Bir ortak bölen farkı böler)
$a$, $b$'den büyük olsun. $a$ ve $b$'nin her ortak böleni $a - b$'yi de böler. $a - b$ ve $b$'nin her ortak böleni $a$'yı da böler. Dolayısıyla $\operatorname{EBOB}(a, b) = \operatorname{EBOB}(a - b, b)$.
:::

::: proof
$d$, $a$ ve $b$'yi bölsün. Böylece $a = d \times m$ ve $b = d \times n$ olur. O zaman $a - b = d \times (m - n)$, yani $d$, $a - b$'yi böler. Şimdi $d$, $a - b$ ve $b$'yi bölsün. O zaman $a = (a - b) + b$, $d$'nin katı olan iki sayının toplamıdır, bu yüzden $d$, $a$'yı böler. Demek ki $a, b$ ve $a - b, b$ ikililerinin ortak bölenleri aynıdır, dolayısıyla en büyük ortak bölenleri de aynıdır.
:::

Böylece büyük sayının yerine tekrar tekrar farkı koyabiliriz. Sayılar küçülür ama en büyük ortak bölen değişmez. İki sayı eşit olduğunda EBOB bu sayıdır. 18 ve 12 için: $\operatorname{EBOB}(18, 12) = \operatorname{EBOB}(6, 12) = \operatorname{EBOB}(6, 6) = 6$.

@fig:gcl-squares, aynı adımları 18'e 12'lik bir dikdörtgen üzerinde gösterir. Kenarı 12 olan en büyük kareyi kesip çıkarın. Geriye 6'ya 12'lik bir şerit kalır. Şeritten kenarı 6 olan kareler kesip çıkarın. Son karenin kenarı $\operatorname{EBOB}(18, 12) = 6$ olur ve bu büyüklükteki kareler bütün dikdörtgeni kaplar.

::: figure fig:gcl-squares {fig=s10-gcl-squares width=0.6}
18'e 12'lik bir dikdörtgen üzerinde Öklid'in yöntemi: kenarı 12 olan bir kare, sonra kenarı 6 olan iki kare kesip çıkarılır. Son karenin kenarı $\operatorname{EBOB}(18, 12) = 6$ olur.
:::

## Kalanlar yöntemi hızlandırır

Bir sayı diğerinden çok büyük olduğunda aynı sayıyı birçok kez çıkarırsınız. Kalanlı bölme bütün bu çıkarmaları tek adımda yapar. $a = q \times b + r$ ise $a$'dan $b$'yi art arda $q$ kez çıkarmak geriye $r$ bırakır. Böylece $\operatorname{EBOB}(a, b) = \operatorname{EBOB}(b, r)$. Kalan 0 olana kadar tekrarlayın. 0 olmayan son kalan EBOB'dur.

::: example ex:gcl-euclid (Öklid'in yöntemi)
1. $\operatorname{EBOB}(84, 126)$: $126 = 1 \times 84 + 42$ ve $84 = 2 \times 42 + 0$. Böylece $\operatorname{EBOB}(84, 126) = 42$.
2. $\operatorname{EBOB}(1071, 462)$: $1071 = 2 \times 462 + 147$, sonra $462 = 3 \times 147 + 21$, sonra $147 = 7 \times 21 + 0$. Böylece $\operatorname{EBOB}(1071, 462) = 21$.
3. $\operatorname{EBOB}(35, 12)$: $35 = 2 \times 12 + 11$, $12 = 1 \times 11 + 1$, $11 = 11 \times 1 + 0$. Böylece EBOB 1'dir ve 35 ile 12 aralarında asaldır.
:::

::: example ex:gcl-euclid-non (Örnek olmayan bir durum)
Leo, $\operatorname{EBOB}(a, b)$ değerinin her zaman $a - b$ olduğunu düşünüyor. 18 ve 12 için bu, tesadüfen işe yarar: $18 - 12 = 6$. Ama 20 ve 8 için $20 - 8 = 12$ olur ve 12, 8'i bölmez. Fark, yöntemin bir adımıdır, cevap değil: $\operatorname{EBOB}(20, 8) = \operatorname{EBOB}(12, 8) = \operatorname{EBOB}(4, 8) = \operatorname{EBOB}(4, 4) = 4$.
:::

## Kalanlarla bir yöntem

::: example ex:gcl-method-euclid (Kalanlarla en sade hâl)
$\tfrac{391}{493}$ kesrini en sade hâline getirin.

Adım 1. Büyük sayıyı küçük sayıya bölün: $493 = 1 \times 391 + 102$.

Adım 2. 391'i kalan olan 102'ye bölün: $391 = 3 \times 102 + 85$.

Adım 3. Devam edin: $102 = 1 \times 85 + 17$ ve $85 = 5 \times 17 + 0$.

Adım 4. 0 olmayan son kalan 17'dir. Böylece $\operatorname{EBOB}(391, 493) = 17$.

Adım 5. Bölün: $391 \div 17 = 23$ ve $493 \div 17 = 29$. Böylece $\tfrac{391}{493} = \tfrac{23}{29}$.
:::

::: pitfall pit:gcl-last-remainder (Cevap 0 değildir)
Yöntem, kalan 0 olduğunda durur. Ama EBOB, bir önceki adımın kalanıdır, yani 0 olmayan son kalandır. Yukarıdaki örnekte EBOB 17'dir, 0 değildir.
:::

::: check chk:gcl-euclids-method
1. Çıkarma kullanarak $\operatorname{EBOB}(45, 27)$ değerini bulun.
2. Kalanları kullanarak $\operatorname{EBOB}(252, 198)$ değerini bulun.
3. Öklid'in yöntemini kullanarak 221 ve 323'ün aralarında asal olup olmadığına karar verin.
4. $a$ yerine $a - b$ koyduğunuzda EBOB neden değişmez?
:::
