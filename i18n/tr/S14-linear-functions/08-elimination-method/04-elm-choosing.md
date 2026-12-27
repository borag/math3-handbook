---
title: Yöntem seçmek ve hikâyeler
source: content/S14-linear-functions/08-elimination-method/04-elm-choosing.md
source_hash: "0e2ab866"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık iki birinci dereceden denklemden oluşan bir sistem için üç yöntemimiz var: grafik, yerine koyma ve yok etme. Grafik anlamı gösterir ama yalnızca bir tahmin verebilir. Bir denklem bilinmeyenlerden birini zaten veriyorsa, örneğin $y = 3x - 4$ gibi, yerine koyma kısadır. Bilinmeyenlerden birinin katsayıları eşitse ya da ters işaretliyse, ya da küçük bir çarpmadan sonra öyle oluyorsa, yok etme kısadır. Cebirsel yöntemlerin hepsi aynı cevabı verir, çünkü her adım çözümleri korur.

## Katsayıları yer değiştiren bir sistem

Bazı sistemlerde yok etmenin iyi kullandığı bir örüntü vardır. $2x + 3y = 7$, $3x + 2y = 8$ sisteminde 2 ve 3 katsayıları yer değiştirir. Denklemleri toplayın: $5x + 5y = 15$, yani $x + y = 3$. Birinci denklemi ikinciden çıkarın: $x - y = 1$. O zaman $x = 2$ ve $y = 1$ bulunur.

::: proposition prop:elm-swap (Yer değiştiren katsayılar)
$a$, $b$, $c$ ve $d$, $a + b \neq 0$ ve $a - b \neq 0$ olan sayılar olsun. $s = \frac{c + d}{a + b}$ ve $t = \frac{c - d}{a - b}$ yazın. $ax + by = c$, $bx + ay = d$ sisteminin tam olarak bir çözümü vardır:
$$x = \frac{s + t}{2}, \qquad y = \frac{s - t}{2}.$$
:::

::: proof
$(x, y)$ bir çözüm olsun. Denklemleri toplayın: $(a + b)x + (a + b)y = c + d$, yani $x + y = s$. İkinci denklemi birinciden çıkarın: $(a - b)x - (a - b)y = c - d$, yani $x - y = t$. Bu iki denklemi toplayın ve çıkarın: $2x = s + t$ ve $2y = s - t$. Demek ki bir çözüm ancak önermedeki ikili olabilir.

Şimdi bu ikiliyi kontrol edelim. Bu ikilide $x + y = s$ ve $x - y = t$ olur. O zaman
$$ax + by = \frac{(a + b)(x + y) + (a - b)(x - y)}{2} = \frac{(c + d) + (c - d)}{2} = c.$$
Aynı biçimde, $bx + ay = \frac{(a + b)s - (a - b)t}{2} = \frac{(c + d) - (c - d)}{2} = d$. Demek ki ikili bir çözümdür.
:::

## Hikâyeler

::: example ex:elm-shop (Defterler ve kalemler)
Canan üç defter ve iki kalem için 26 lira öder. Bao iki defter ve beş kalem için 32 lira öder. Bir defterin ve bir kalemin fiyatını bulun.

Adım 1. Bir defter $n$ lira, bir kalem $p$ lira tutsun. O zaman $3n + 2p = 26$ ve $2n + 5p = 32$. Hiçbir katsayı 1 olmadığı için yok etmeyi kullanırız. Birinci denklemi 2 ile, ikinci denklemi 3 ile çarpın: $6n + 4p = 52$ ve $6n + 15p = 96$.

Adım 2. Birinci denklemi ikinciden çıkarın: $11p = 44$.

Adım 3. Demek ki $p = 4$.

Adım 4. O zaman $3n + 8 = 26$, yani $n = 6$.

Kontrol: $18 + 8 = 26$ ve $12 + 20 = 32$. Bir defter 6 lira, bir kalem 4 lira tutar.
:::

Nehirdeki bir tekne akıntı yönünde, akıntıya karşı olduğundan daha hızlı gider, çünkü su onu taşır. @fig:elm-boat iki hızı gösteriyor.

::: figure fig:elm-boat {fig=s14-elm-boat width=0.7}
Durgun suda hızı $b$ km/sa olan bir tekne ve akıntı hızı $c$ km/sa olan bir nehir. Akıntı yönünde hızı $b + c$, akıntıya karşı hızı $b - c$'dir.
:::

::: example ex:elm-boat (Tekne)
Bir tekne akıntı yönünde 24 km'yi 2 saatte gider ve akıntıya karşı 24 km'yi 3 saatte geri döner. Teknenin durgun sudaki hızını ve akıntının hızını bulun.

Adım 1. Teknenin durgun sudaki hızı $b$ km/sa, akıntının hızı $c$ km/sa olsun. Akıntı yönünde hız $24 \div 2 = 12$ km/sa, akıntıya karşı hız $24 \div 3 = 8$ km/sa'tir. Demek ki $b + c = 12$ ve $b - c = 8$.

Adım 2. Toplayın: $2b = 20$.

Adım 3. Demek ki $b = 10$.

Adım 4. O zaman $10 + c = 12$, yani $c = 2$.

Kontrol: $10 + 2 = 12$ ve $10 - 2 = 8$. Tekne durgun suda 10 km/sa hızla gider, akıntı 2 km/sa hızla akar.
:::

::: example ex:elm-same-fact (Örnek olmayan bir durum: iki kez söylenen tek bilgi)
İki tükenmez kalem ve dört kurşun kalem 10 lira tutar. Bir tükenmez kalem ve iki kurşun kalem 5 lira tutar. Yok etme $0 = 0$ verir: ikinci bilgi, birinci bilginin 2'ye bölünmüş hâlidir. Bu hikâyenin birçok cevabı vardır: örneğin tükenmez kalem 3 lira ve kurşun kalem 1 lira ya da tükenmez kalem 1 lira ve kurşun kalem 2 lira. Bir hikâyenin tam olarak bir cevabı olması için iki farklı bilgiye ihtiyaç vardır.
:::

::: pitfall pit:elm-speed (Yol hız değildir)
@ex:elm-boat örneğinde Tuan $b + c = 24$ ve $b - c = 24$ yazar. Ama 24 bir yoldur, hız değil. $c = 0$ bulur. Bu, nehrin akmadığı anlamına gelir ve hikâyeyle çelişir. Önce her yolu ve süreyi bir hıza çevirin: $24 \div 2 = 12$ ve $24 \div 3 = 8$. Her denklemin iki yanında aynı birim olduğunu kontrol edin.
:::

::: check chk:elm-choosing
1. Bir yöntem seçin ve $y = 2x - 1$, $3x + 2y = 12$ sistemini çözün.
2. @prop:elm-swap önermesini kullanarak $5x + 4y = 22$, $4x + 5y = 23$ sistemini çözün.
3. Bir uçak rüzgârla birlikte 600 km'yi 2 saatte, rüzgâra karşı 600 km'yi 3 saatte uçuyor. Uçağın durgun havadaki hızını ve rüzgârın hızını bulun.
4. İki elma ve üç armut 19 lira tutar. Üç elma ve iki armut 21 lira tutar. Her meyvenin fiyatını bulun.
:::
