---
title: Birlikler yetmediğinde
source: content/S2-adding-and-subtracting/05-break-a-ten/02-not-enough-ones.md
source_hash: "75339426"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi $52 - 17$ işlemini, Canan'ın çubuklarıyla yaptığı gibi bulun. 52'yi 5 çubuk ve 2 küçük küple kurun, @fig:break-ten-steps (a) içindeki gibi. 1 çubuğu ve 7 küçük küpü çıkarmanız gerekir. Bir çubuğu çıkarmak kolaydır. Ama yalnızca 2 küçük küp var ve 7 küp gerekiyor.

::: figure fig:break-ten-steps {fig=s2-break-ten-steps width=1}
Bloklarla $52 - 17$. (a) 52, 5 çubuk ve 2 küçük küp olarak. (b) Bir çubuk artık on küçük küptür (beyaz): 4 çubuk ve 12 küçük küp. (c) 1 çubuğu ve 7 küçük küpü çıkarın.
:::

O hâlde bir çubuğu on küçük küple değiştirin. @fig:break-ten-steps (b) içinde on yeni küp beyazdır. Şimdi 4 çubuk ve 12 küçük küp var. Bu hâlâ 52'dir, çünkü bir çubuk on küçük küptür (@prop:break-a-hundred). Buna bir onluğu bozmak denir.

Artık yeterince birlik var. @fig:break-ten-steps (c) içindeki gibi 7 küçük küpü ve 1 çubuğu çıkarın. Geriye 3 çubuk ve 5 küçük küp kalır. Yani $52 - 17 = 35$.

Çıkarabilmek için üstteki sayının bir onluğunu on birliğe ayırmaya **onluk bozmak** denir. Birçok yetişkin bunu eskiden “komşudan onluk almak” diye öğrenmiştir. Ama dikkat edin: alınan bir şey sonradan geri verilmez. Onluk bozmak, bir onluğu parçalamak demektir. Onluk sayının içinde on birlik olarak kalır, bu yüzden sayı değişmez.

::: proposition prop:brk-break-ten-to-subtract (Çıkarmak için bir onluk bozun)
Üstteki sayının birlik sayısı, çıkardığınız sayının birlik sayısından azsa, üstteki sayının bir onluğunu on birliğe bozun. Üstteki sayı aynı kalır. Bir onluğu eksilir, on birliği artar ve artık yeterince birliği vardır.
:::

::: proof (Neden işe yarar)
Bir onluk on birliktir, bu yüzden değişim üstteki sayıyı değiştirmez (@prop:break-a-hundred). Değişimden sonra da her zaman yeterince birlik vardır. Üstteki sayının artık en az 10 birliği vardır. Çıkardığınız sayının en çok 9 birliği vardır, çünkü bir rakam hiçbir zaman 9'dan büyük olmaz.
:::

## Bozmayı yazın

Blokları her seferinde çizmeniz gerekmez. @fig:break-written (a), bozmadan sonra 52'yi bir basamak tablosunda gösteriyor: 4 onluk ve 12 birlik. @fig:break-written (b) içinde aynı bozmayı alt alta yazıyoruz. 5 onluğun üstünü çizin ve yanına yukarıya 4 yazın. 2 birliğin üstünü çizin ve yukarıya 12 yazın. Sonra çıkarın: birlikler $12 - 7 = 5$, onluklar $4 - 1 = 3$.

::: figure fig:break-written {fig=s2-break-written width=0.9}
Bozmadan sonra 52. (a) Bir basamak tablosunda: 4 onluk ve 12 birlik. (b) Alt alta: 5'in üstü çizilip 4, 2'nin üstü çizilip 12 yazılır ve cevap 35'tir.
:::

Üstteki küçük sayılar, bozmadan sonraki üst sayıyı gösterir. Her zaman önce birliklere bakın. Birlikler yetiyorsa bozmanız gerekmez. Birlikler yetmiyorsa bir onluk bozun.

::: example ex:brk-ninety-one (Doksan bir eksi kırk altı)
$91 - 46$ kaçtır? 1 birlik var ve 6 birlik gerekiyor. O hâlde bir onluk bozun: 91, 8 onluk ve 11 birliktir. Birlikler: $11 - 6 = 5$. Onluklar: $8 - 4 = 4$. Yani $91 - 46 = 45$. Kontrol edin: $45 + 46 = 91$.
:::

::: example ex:brk-seventy (Birler basamağında sıfır)
$70 - 28$ kaçtır? 0 birlik var ve 8 gerekiyor. Bir onluk bozun: 70, 6 onluk ve 10 birliktir. Birlikler: $10 - 8 = 2$. Onluklar: $6 - 2 = 4$. Yani $70 - 28 = 42$.
:::

::: pitfall pit:brk-smaller-from-larger (Küçük rakamı büyük rakamdan çıkarmayın)
Eren, @fig:break-pitfall (a) içindeki gibi $52 - 17 = 45$ yazıyor. Birler sütununda 2 ve 7'yi görüyor. 7'yi 2'den çıkaramıyor, bu yüzden 2'yi 7'den çıkarıyor ve 5 yazıyor. Ama 52'nin 2 birliği var ve onlardan 7 birlik çıkarmanız gerekir, 7'den 2 birlik değil. Eren'in cevabını @fig:break-pitfall (b) içindeki gibi bir toplamayla kontrol edin: $45 + 17 = 62$, 52 değil. Demek ki 45 yanlıştır. Her zaman alttaki rakamı üstteki rakamdan çıkarın. Üstteki rakam çok küçükse bir onluk bozun.
:::

::: figure fig:break-pitfall {fig=s2-break-pitfall width=0.8}
(a) Eren'in yanlış cevabı: birliklerde 2'yi 7'den çıkardı. (b) Kontrol: $45 + 17 = 62$ ve 62, 52 değildir.
:::

::: check chk:brk-not-enough
1. $43 - 18$ işlemini bulun.
2. $80 - 34$ işlemini bulun.
3. $65 - 32$ için onluk bozmanız gerekir mi? $65 - 38$ için? İki cevabı da bulun.
:::
