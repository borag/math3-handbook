---
title: Birlikler yeterli olduğunda
source: content/S2-adding-and-subtracting/05-break-a-ten/01-enough-ones.md
source_hash: "59013ef6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in 58 çıkartması var. Kim'e 23 çıkartma veriyor. Eren'in kaç çıkartması kalır? $58 - 23$ işlemini onluk taban bloklarıyla bulalım.

58'i 5 çubuk ve 8 küçük küple kurun. Sonra 23'ü çıkarın: bu 2 çubuk ve 3 küçük küptür. @fig:break-enough (a) içinde çıkardığınız blokların üzerinde çarpı vardır.

::: figure fig:break-enough {fig=s2-break-enough width=0.95}
$58 - 23$. (a) 58, 5 çubuk ve 8 küçük küp olarak. 2 çubuk ve 3 küçük küp çıkarılır. (b) Aynı çıkarma, alt alta.
:::

Kalanı sayın. 3 çubuk ve 5 küçük küp var. Bu 35'tir. Demek ki $58 - 23 = 35$ ve Eren'in 35 çıkartması kalır.

Blokları her seferinde çizmeniz gerekmez. Birlikleri birliklerden çıkarın: $8 - 3 = 5$. Sonra onlukları onluklardan çıkarın: $5 - 2 = 3$. Cevapta 3 onluk ve 5 birlik vardır. @fig:break-enough (b) içinde iki sayıyı alt alta yazarız: birlikler birliklerin, onluklar onlukların altına gelir. Çizgi bir eşittir işareti gibidir. Cevap onun altına yazılır. Bu yazma biçimini Bölüm 6 daha ayrıntılı anlatır.

::: proposition prop:brk-place-by-place (Basamak basamak çıkarın)
Üstteki sayının her rakamı, altındaki rakamdan küçük değilse birlikleri birliklerden, onlukları onluklardan çıkarın. Sayı üç basamaklıysa yüzlükleri de yüzlüklerden çıkarın. Cevapları birleştirerek farkı bulun.
:::

::: proof (Neden işe yarar)
58, 5 onluk ve 8 birliktir. 23 ise 2 onluk ve 3 birliktir. 23'ü çıkarmak için 2 onluk ve 3 birlik çıkarırsınız. Geriye $5 - 2 = 3$ onluk ve $8 - 3 = 5$ birlik kalır. Her basamak kendi küçük çıkarmasını verir ve bu çıkarmaları ilk kitaptan biliyorsunuz.
:::

::: example ex:brk-three-places (Üç basamak)
$476 - 253$ kaçtır? Birlikler: $6 - 2 = 4$. Onluklar: $7 - 5 = 2$. Yüzlükler: $4 - 2 = 2$. Demek ki $476 - 253 = 223$. Bir toplamayla kontrol edin: $223 + 253 = 476$.
:::

Burada birliklerle de onluklarla da başlayabilirsiniz. İkisi de aynı cevabı verir. Ama birliklerle başlamak iyi bir alışkanlıktır. Sonraki kısımda nedenini göreceksiniz: birlikler, onluk bozmanız gerekip gerekmediğini söyler.

::: pitfall pit:brk-line-up (Birlikler birliklerin altına)
$47 - 5$ kaçtır? 5'i 4'ün altına yazarsanız 5 onluk çıkarmış olursunuz. Bu 50'dir ve 50, 47'den büyüktür. 5, 5 birliktir, bu yüzden 7'nin altına gelir. O zaman $7 - 5 = 2$ olur ve 4 onluk kalır: $47 - 5 = 42$.
:::

::: check chk:brk-enough-ones
1. $67 - 34$ işlemini bulun.
2. $89 - 50$ işlemini bulun.
3. $765 - 432$ işlemini bulun.
:::
