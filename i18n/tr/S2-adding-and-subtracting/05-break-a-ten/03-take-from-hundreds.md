---
title: Bir yüzlüğü bozun
source: content/S2-adding-and-subtracting/05-break-a-ten/03-take-from-hundreds.md
source_hash: "1e779b03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul kütüphanesinde 325 kitap var. Öğretmenler sınıflara 172 kitap götürüyor. Kütüphanede kaç kitap kalır? $325 - 172$ işlemini yapalım.

325'i, @fig:break-hundred-steps (a) içindeki gibi 3 plaka, 2 çubuk ve 5 küçük küple kurun. Önce birliklere bakın. 5 birlik var ve 2 tanesini alıyorsunuz. Bu yeter: $5 - 2 = 3$. Şimdi onluklara bakın. 2 onluk var ve 7 onluk almanız gerekiyor. Bu yetmez.

::: figure fig:break-hundred-steps {fig=s2-break-hundred-steps width=1}
Bloklarla $325 - 172$. (a) 325, 3 plaka, 2 çubuk ve 5 küçük küp olarak. (b) Bir plaka artık on çubuktur (beyaz): 2 plaka, 12 çubuk ve 5 küçük küp. Sonra 1 plaka, 7 çubuk ve 2 küçük küp alınır.
:::

O hâlde bir yüzlüğü bozun. @fig:break-hundred-steps (b) içindeki gibi bir plakayı on çubukla değiştirin. Şimdi 2 plaka, 12 çubuk ve 5 küçük küp var. Bu hâlâ 325'tir, çünkü bir plaka on çubuktur. Artık onluklar yeter: $12 - 7 = 5$. Sonra yüzlükler: $2 - 1 = 1$. Geriye 1 plaka, 5 çubuk ve 3 küçük küp kalır. Yani $325 - 172 = 153$ olur ve kütüphanede 153 kitap kalır.

@fig:break-hundred-written aynı adımları alt alta gösteriyor. Birliklerde bozmaya gerek yoktur. 3 yüzlüğün üstü çizilip 2, 2 onluğun üstü çizilip 12 yazılır.

::: figure fig:break-hundred-written {fig=s2-break-hundred-written width=0.4}
Alt alta $325 - 172$. 3'ün üstü çizilip 2, 2 onluğun üstü çizilip 12 yazılır.
:::

::: proposition prop:brk-break-next-place (Bir sonraki basamağı bozun)
Üstteki sayının bir basamağında yetecek kadar yoksa, onun solundaki basamaktan bir birim bozun. Bir onluk on birlik olur, bir yüzlük de on onluk olur. Üstteki sayı aynı kalır ve artık o basamakta yetecek kadar vardır.
:::

::: proof (Neden işe yarar)
Bir yüzlük on onluktur, tıpkı bir onluğun on birlik olması gibi (@prop:break-a-hundred). Demek ki bu değişim bir basamaktan bir birim alır ve aynı miktarı sağındaki basamağa koyar. Sayı değişmez. Değişimden sonra o basamakta en az 10 vardır ve siz en çok 9 alırsınız.
:::

::: example ex:brk-two-breaks (İki bozma)
$432 - 175$ kaçtır? Birlikler: 2, 5'ten küçüktür, bu yüzden bir onluk bozun. 432, 4 yüzlük, 2 onluk ve 12 birliktir. Şimdi $12 - 5 = 7$. Onluklar: geriye 2 onluk kaldı ve 7 onluk gerekiyor. Bir yüzlük bozun: şimdi 3 yüzlük ve 12 onluk var. $12 - 7 = 5$. Yüzlükler: $3 - 1 = 2$. Yani $432 - 175 = 257$. Kontrol edin: $257 + 175 = 432$.
:::

Sağdan sola gidin: önce birlikler, sonra onluklar, sonra yüzlükler. Her basamakta ayrı bir bozma gerekebilir. Bazen ortada bir sıfır olur, örneğin $403 - 168$ işleminde. O zaman bozacak onluk yoktur ve önce bir yüzlük bozarsınız. Bölüm 6 bunun nasıl yapılacağını gösterir.

::: pitfall pit:brk-forget-cross (Çizin ve bir eksiğini yazın)
Kim, $64 - 28$ işlemini yapıyor. Bir onluk bozuyor ve $14 - 8 = 6$ birlik buluyor. Ama 64'te artık yalnızca 5 onluk kaldığını unutuyor ve $6 - 2 = 4$ onluk yazıyor. Cevabı 46 oluyor ve bu yanlış. Bir onluk bozduğunuzda onlar basamağındaki rakamın üstünü çizin ve üstüne bir eksiğini yazın. O zaman $5 - 2 = 3$ olur ve $64 - 28 = 36$ bulunur.
:::

::: check chk:brk-take-from-hundreds
1. $437 - 265$ işlemini yapın.
2. $524 - 316$ işlemini yapın.
3. $341 - 158$ işlemini yapın. Kaç kez bozmanız gerekir?
:::
