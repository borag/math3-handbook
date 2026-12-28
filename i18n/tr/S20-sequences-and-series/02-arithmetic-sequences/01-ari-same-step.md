---
title: "Aynı adımlı diziler"
source: content/S20-sequences-and-series/02-arithmetic-sequences/01-ari-same-step.md
source_hash: "545dff46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu dört diziye ve ardışık terimleri arasındaki farklara bakın.

| dizi | farklar |
|---|---|
| $3, 7, 11, 15, 19, \dots$ | $4, 4, 4, 4, \dots$ |
| $50, 45, 40, 35, \dots$ | $-5, -5, -5, \dots$ |
| $6, 6, 6, 6, \dots$ | $0, 0, 0, \dots$ |
| $1, 4, 9, 16, \dots$ | $3, 5, 7, \dots$ |

İlk üç dizide her terim, kendinden önceki terim artı sabit bir sayıdır: artı 4, artı $-5$, artı 0. Son satırdaki karelerde bu özellik yoktur. @fig:ari-hops içindeki resimde görüldüğü gibi, farkları büyür.

::: figure fig:ari-hops {fig=s20-ari-hops width=0.95}
Sayı doğrusu üzerinde sıçramalar olarak iki dizi. (a) $3, 7, 11, 15, 19$ dizisi her seferinde 4'lük aynı sıçramayla ilerler. (b) $1, 4, 9, 16$ karelerinin sıçramaları 3, 5 ve 7'dir.
:::

## Tanım

::: definition def:ari-sequence (Aritmetik dizi)
Bir $a_1, a_2, a_3, \dots$ dizisi için, her $n \ge 1$ değerinde şu eşitliği sağlayan bir $d$ sayısı varsa bu diziye **aritmetik dizi** denir:
$$ a_{n+1} = a_n + d \quad \text{koşul: } n \ge 1. $$
$d$ sayısı dizinin **ortak fark**ıdır.
:::

S8'de “$d$ ekleyin” kuralına [[step-rule|adım kuralı]] demiştiniz. Aritmetik dizi, adım kuralı “$d$ ekleyin” olan bir dizidir ve $d$ her adımda aynıdır. Dizi iki sayıyla belirlenir: nereden başladığımızı söyleyen ilk terim $a_1$ ve nasıl ilerlediğimizi söyleyen ortak fark $d$. Ortak fark herhangi bir $n$ için $d = a_{n+1} - a_n$ olduğundan pozitif, negatif ya da 0 olabilir.

Bölüm 1'in diliyle, bir dizi ancak ve ancak farklar dizisi sabitse aritmetiktir. Bu bir ölçüt verir: farkları hesaplayın ve hepsinin aynı sayı olduğunu kontrol edin. Birkaç terime bakmak yalnızca bir dizinin aritmetik olmadığını gösterebilir. Aritmetik olduğunu göstermek için bütün terimlerin kuralını bilmemiz gerekir.

::: example ex:ari-tests (Dört dizi)
Bu dizilerden hangileri aritmetiktir?

(a) $2, 5, 8, 11, 14, \dots$ ve $a_n = 3n - 1$. (b) $\frac12, \frac56, \frac76, \frac32, \dots$ ve $a_n = \frac{2n + 1}{6}$. (c) $1, 2, 4, 8, \dots$ ve $a_n = 2^{n-1}$. (d) $10, 7.5, 5, 2.5, \dots$ ve $a_n = 12.5 - 2.5n$.

(a) Her $n$ için $a_{n+1} - a_n = 3(n + 1) - 1 - (3n - 1) = 3$. Dizi aritmetiktir ve $d = 3$.

(b) $a_{n+1} - a_n = \frac{2n + 3}{6} - \frac{2n + 1}{6} = \frac26 = \frac13$. Dizi aritmetiktir ve $d = \frac13$.

(c) Farklar $1, 2, 4, \dots$ olduğundan $a_2 - a_1 = 1$ ve $a_3 - a_2 = 2$. İki fark eşit değildir, bu yüzden dizi aritmetik değildir. Bu, Bölüm 4'ün konusu olan bir geometrik dizidir.

(d) $a_{n+1} - a_n = -2.5$. Dizi aritmetiktir ve $d = -2.5$.
:::

(a), (b) ve (d) maddelerinde birkaç farkı karşılaştırmadık. $a_{n+1} - a_n$ farkını $n$ harfiyle hesapladık, bu yüzden sonuç her $n$ için geçerlidir.

::: pitfall pit:ari-few-terms (Birkaç eşit fark hiçbir şeyi ispatlamaz)
$a_n = n + (n - 1)(n - 2)(n - 3)(n - 4)$ dizisi $1, 2, 3, 4$ ile başlar ve farkları $1, 1, 1$'dir. Ama $a_5 = 5 + 4 \cdot 3 \cdot 2 \cdot 1 = 29$. Bölüm 1, sonlu bir başlangıcın birçok biçimde sürebileceğini göstermişti. “Dizi aritmetiktir” sözü, bütün terimleri hakkında bir iddiadır. Bir terim tablosu bunu ispatlayamaz, ama $a_{n+1} - a_n$ için bir formül ispatlayabilir.
:::

## Aynı adımlı örüntüler

S8'deki büyüyen örüntülerin çoğu aritmetik dizidir. @fig:ari-houses kibritlerden yapılmış ev sıralarını gösteriyor.

::: figure fig:ari-houses {fig=s20-ari-houses width=1}
Kibritlerden yapılmış 1, 2, 3 ve 4 evlik sıralar. Komşu evler bir duvarı paylaşır, bu yüzden her yeni ev 5 kibrit ekler: bir taban, bir tavan, bir duvar ve çatı için iki kibrit.
:::

::: example ex:ari-houses (Kibritten evler)
$n$ evlik bir sıra için kaç kibrit gerekir?

İlk ev için 6 kibrit gerekir: kare için 4, çatı için 2. Her yeni ev kendinden önceki evle bir duvarı paylaşır, bu yüzden $6 - 1 = 5$ kibrit ekler. $6, 11, 16, 21, \dots$ sayıları $a_1 = 6$ ve $d = 5$ olan bir aritmetik dizidir. Sonraki kısımda bu dizinin $n$. teriminin $5n + 1$ olduğunu ispatlayacağız. 40 evlik bir sıra için 201 kibrit gerekir.
:::

Yeni aritmetik diziler, eskilerinin toplanması ve bir sayıyla çarpılmasından elde edilir.

::: proposition prop:ari-combine (Toplamlar ve katlar)
$a_1, a_2, \dots$ ortak farkı $d$ olan bir aritmetik dizi, $b_1, b_2, \dots$ ortak farkı $e$ olan bir aritmetik dizi olsun. $c$ de bir sayı olsun. O zaman $a_n + b_n$ dizisi aritmetiktir ve ortak farkı $d + e$'dir. $c \, a_n$ dizisi de aritmetiktir ve ortak farkı $cd$'dir.
:::

::: proof
Her $n \ge 1$ için
$$ (a_{n+1} + b_{n+1}) - (a_n + b_n) = (a_{n+1} - a_n) + (b_{n+1} - b_n) = d + e, $$
ve $c \, a_{n+1} - c \, a_n = c(a_{n+1} - a_n) = cd$. İki fark da her $n$ için aynıdır.
:::

Örneğin $1, 2, 3, \dots$ sayma sayıları $d = 1$ ile aritmetiktir. 2 ile çarpılınca çift sayıları $2, 4, 6, \dots$ verirler. $1, 3, 5, \dots$ tek sayıları da çift sayılarla $-1, -1, -1, \dots$ sabit dizisinin toplamıdır. 5'e bölündüğünde kalanı 2 olan sayılar $2, 7, 12, 17, \dots$ olup $d = 5$'tir.

::: check chk:ari-same-step
1. Bunlardan hangileri aritmetiktir? Varsa $d$'yi yazın. (a) $9, 13, 17, 21, \dots$ ve $a_n = 4n + 5$; (b) $1, -1, 1, -1, \dots$ ve $a_n = (-1)^{n+1}$; (c) $0.2, 0.5, 0.8, 1.1, \dots$ ve $a_n = 0.3n - 0.1$.
2. $a_1 = 4$ ve $d = -3$ olan aritmetik dizinin ilk beş terimini yazın.
3. Bir dizi $5, 10, 15$ ile başlıyor. Sonraki terimi mutlaka 20 olmalı mı? Açıklayın.
4. @prop:ari-combine önermesini kullanın: $a_n$ aritmetik ve $d = 3$ ise $5 - 2a_n$ dizisinin ortak farkı kaçtır?
:::
