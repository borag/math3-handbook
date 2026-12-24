---
title: Basamakları alt alta getirin
source: content/S2-adding-and-subtracting/06-columns/01-line-up-the-places.md
source_hash: "d035d7d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alt alta toplama yapmadan önce sayıları doğru basamaklara yazmalısınız. İki sayı da üç basamaklıysa bu kolaydır. Peki $307 + 46$ işleminde ne olur? İlk sayının üç basamağı var, ikincinin ise yalnızca iki.

Kim, 46'yı @fig:col-line-up (a) içindeki gibi 307'nin sol tarafının altına yazıyor. Onun 4'ü 3 yüzlüğün altında, 6'sı da 0 onluğun altında. Bu yüzden onun işleminde 46, 460 sayılıyor ve 767 buluyor. Bu çok büyük: 307 ile 46 birlikte 400'den azdır.

::: figure fig:col-line-up {fig=s2-col-line-up width=0.6}
Alt alta $307 + 46$. (a) Yanlış: 46 sol tarafın altında, bu yüzden 460 sayılıyor. (b) Doğru: birlikler birliklerin altında ve toplam 353.
:::

@fig:col-line-up (b) içinde 46, 307'nin sağ tarafının altında. 6 birlik 7 birliğin altında, 4 onluk da 0 onluğun altında. Şimdi basamaklar eşleşiyor. Birlikler: $7 + 6 = 13$. 3 yazın ve 1'i elde olarak aktarın. Onluklar: $1 + 0 + 4 = 5$. Yüzlükler: 3, çünkü 46'nın yüzlüğü yok. Demek ki $307 + 46 = 353$.

::: proposition prop:col-line-up (Sağdan hizalayın)
Sayıları, son rakamları alt alta gelecek biçimde yazın. O zaman birlikler birliklerin, onluklar onlukların, yüzlükler yüzlüklerin altında olur.
:::

::: proof (Neden işe yarar)
Her sayının son rakamı birler basamağındaki rakamdır. Ondan önceki rakam onlar basamağının, ondan önceki de yüzler basamağının rakamıdır (@prop:hundreds-tens-ones). Bu yüzden son rakamlar eşleşince bütün basamaklar eşleşir. İlk rakamlar ise yalnızca sayıların rakam sayısı aynıysa eşleşir.
:::

Aynı kural bir fark için de geçerlidir. $528 - 6$ için 6'yı 8'in altına yazın. Birlikler: $8 - 6 = 2$. Onluklar ve yüzlükler olduğu gibi kalır. Demek ki $528 - 6 = 522$.

::: example ex:col-short-number (Üstte kısa bir sayı)
Eren $54 + 382$ işlemini bulmak istiyor. 54'ü üste, 382'yi altına yazabilir ve 4'ü 2'nin üstüne getirebilir. Ya da 382'yi üste yazabilir. Bir toplamda sıra önemli değildir (@sec:any-order), bu yüzden ikisi de 436 verir. Çoğu kişi uzun sayıyı üste yazar, çünkü görmesi daha kolaydır. Bir farkta ise içinden çıkardığınız sayı üstte olmalıdır: $382 - 54$ için 382'yi üste yazın.
:::

::: pitfall pit:col-zero-in-middle (Sıfırı koruyun)
Canan panodan 307'yi kopyalıyor ama 37 yazıyor. 0, 307'nin onluğunun olmadığını gösterir ve 3'ü yüzler basamağında tutar (@sec:zero-keeps-a-place). 0 olmazsa 3 onlar basamağına kayar. Bu yüzden her rakamı kopyalayın, sıfırları da.
:::

::: check chk:col-line-up
1. $506 + 73$ işlemini alt alta yazın ve toplamı bulun.
2. $649 - 8$ işlemini alt alta yazın ve farkı bulun.
3. Eren, 25'i 312'nin altına, 2'yi 3'ün altına gelecek biçimde yazıyor. Hangi toplamı buluyor? Doğru toplam nedir?
:::
