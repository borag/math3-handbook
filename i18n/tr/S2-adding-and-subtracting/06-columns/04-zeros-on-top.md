---
title: Üstte sıfır olduğunda
source: content/S2-adding-and-subtracting/06-columns/04-zeros-on-top.md
source_hash: "7c5f1371"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın kitabı 403 sayfa. Bunun 168 sayfasını okudu. Daha kaç sayfa okuması gerekiyor? $403 - 168$ işlemini yapalım.

Önce birliklere bakın. 3 birlik var ve 8 çıkarmanız gerekiyor. Bu yüzden bir onluk bozmanız gerekir. Ama 403'te 0 onluk var. Bozulacak onluk yok.

O hâlde bir basamak daha sola gidin. 403'ü @fig:col-zero-blocks (a) içindeki gibi bloklarla kurun. Bir yüzlüğü (b) içindeki gibi on onluğa bozun. Şimdi 3 yüzlük, 10 onluk ve 3 birlik var. Artık bozulacak bir onluk var. Onu (c) içindeki gibi on birliğe bozun. Şimdi 3 yüzlük, 9 onluk ve 13 birlik var. Bu hâlâ 403'tür.

::: figure fig:col-zero-blocks {fig=s2-col-zero-blocks width=0.9}
168'i çıkarmadan önce 403. (a) 4 plaka, hiç çubuk yok ve 3 küçük küp. (b) Bir plaka artık on çubuktur (beyaz). (c) Bir çubuk artık on küçük küptür (beyaz): 3 plaka, 9 çubuk ve 13 küçük küp.
:::

Şimdi her basamakta yetecek kadar var. Birlikler: $13 - 8 = 5$. Onluklar: $9 - 6 = 3$. Yüzlükler: $3 - 1 = 2$. Böylece $403 - 168 = 235$ olur ve Canan'ın okuyacak 235 sayfası vardır.

@fig:col-zero-written (a) aynı adımları alt alta gösteriyor. 4'ün üstü çizilip 3 yazılır. 0'ın üstü çizilip 9 yazılır, çünkü 10 onluk olmuş ve sonra birliklere bir onluk vermiştir. 3'ün üstü çizilip 13 yazılır.

::: figure fig:col-zero-written {fig=s2-col-zero-written width=0.6}
Alt alta $403 - 168$. (a) Doğru: 3 yüzlük, 9 onluk ve 13 birlik, cevap 235. (b) Kim'in çalışması: 0'ın üstüne 10 yazdı ve 245 cevabı yanlış.
:::

::: proposition prop:col-zero-on-top (Üstte sıfır olduğunda)
Bir onluk bozmanız gerekiyorsa ama üstteki sayının onlar basamağındaki rakam 0 ise önce bir yüzlük bozun. 0 onluk, 10 onluk olur. Sonra bunlardan birini bozun: yüzler basamağındaki rakam bir azalır, 0 olan rakam 9 olur ve birliklere 10 eklenir.
:::

::: proof (Neden işe yarar)
Bir yüzlük on onluktur ve bir onluk on birliktir (@prop:break-a-hundred). Bu yüzden iki değişim üstteki sayıyı değiştirmez. Bir yüzlük 9 onluk ve 10 birlik oldu ve $90 + 10 = 100$.
:::

::: example ex:col-five-hundred (Beş yüzden çıkarma)
$500 - 237$ kaçtır? Birlikler: 0, 7'den küçük. Onluklar da 0, bu yüzden önce bir yüzlük bozun. 500, 4 yüzlük, 9 onluk ve 10 birlik olur. Birlikler: $10 - 7 = 3$. Onluklar: $9 - 3 = 6$. Yüzlükler: $4 - 2 = 2$. Böylece $500 - 237 = 263$ olur. Kontrol edin: $263 + 237 = 500$.
:::

::: example ex:col-from-thousand (Binden çıkarma)
$1000 - 365$ kaçtır? Bini, bir yüzlüğü ve bir onluğu sırayla bozabilirsiniz. Ama daha hızlı bir yol var. 1000, 999'dan bir fazladır. $999 - 365$ işleminde ise hiçbir bozma gerekmez: $9 - 5 = 4$, $9 - 6 = 3$ ve $9 - 3 = 6$, yani sonuç 634'tür. Sonra o biri geri ekleyin: $1000 - 365 = 635$. Kontrol edin: $635 + 365 = 1000$.
:::

::: pitfall pit:col-ten-not-nine (On onluk, sonra dokuz)
Kim, @fig:col-zero-written (b) içindeki gibi $403 - 168$ işlemini yapıyor. Bir yüzlük bozuyor ve 0'ın üstüne 10 yazıyor. Sonra bir onluk bozuyor ve 3'ün üstüne 13 yazıyor. Ama 10'u 9 yapmıyor. Bu yüzden onluklarda $10 - 6 = 4$ çıkarıyor ve 245 buluyor. Kontrol hatayı gösterir: $245 + 168 = 413$, 403 değil. Bir onluk birliklere gidince 10 onluk, 9 onluk olur.
:::

::: check chk:col-zero-on-top
1. $605 - 248$ işlemini yapın.
2. $700 - 456$ işlemini yapın.
3. $1000 - 528$ işlemini hızlı yolla yapın.
:::
