---
title: Aynı çevre uzunluğu, farklı şekiller
source: content/S7-shapes-area-and-volume/05-perimeter/05-perim-same-perimeter.md
source_hash: "415cdd9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi soruyu tersine çeviriyoruz. Çevre uzunluğunu biliyorsunuz. Kenarlar ne olabilir? Çevre uzunluğu, bir çitin içine aldığı toprağın ne kadar olduğunu da söyler mi?

## Çevre uzunluğunun yarısı

Bir dikdörtgenin çevresinde yarım tur yürümek, @fig:perim-half-way içinde gördüğünüz gibi bir uzunluk ve bir genişlik boyunca gider. Yani çevre uzunluğunun yarısı, uzunlukla genişliğin toplamıdır.

::: proposition prop:perim-half (Çevre uzunluğunun yarısı)
Her dikdörtgen için $\text{uzunluk} + \text{genişlik} = \text{çevre uzunluğu} \div 2$.
:::

::: proof (Neden işe yarar)
@prop:perim-rectangle uyarınca çevre uzunluğu, uzunluk + genişliğin iki katıdır. Yani uzunluk + genişliğin bir katı, çevre uzunluğunun yarısıdır, yani $\text{çevre uzunluğu} \div 2$.
:::

Bu kural eksik bir kenarı bulur. Önce çevre uzunluğunun yarısını alın. Sonra bildiğiniz kenarı çıkarın.

::: example ex:perim-missing-width (Eksik bir genişlik)
Bir dikdörtgenin çevre uzunluğu 30 cm, uzunluğu 9 cm. Genişliği kaçtır? Çevre uzunluğunun yarısı $30 \div 2 = 15$ cm'dir ve bu, uzunluk + genişliktir. Yani genişlik $15 - 9 = 6$ cm'dir. Kontrol edin: $2 \times (9 + 6) = 30$ cm.
:::

::: example ex:perim-missing-square (Bir karenin eksik kenarı)
Bir karenin çevre uzunluğu 36 cm. Dört kenarı eşittir, bu yüzden her kenar $36 \div 4 = 9$ cm'dir. Aynı biçimde, çevre uzunluğu 27 cm olan bir eşkenar üçgenin kenarları $27 \div 3 = 9$ cm'dir.
:::

::: pitfall pit:perim-half-first (Önce yarıya bölün)
Kim, çevre uzunluğu 30 cm ve uzunluğu 9 cm olan bir dikdörtgenin genişliğini bulmak istiyor. $30 - 9 = 21$ cm yazıyor. Ama 30 cm dikdörtgenin tamamını dolaşır ve içinde bir değil iki uzunluk vardır. İki uzunluğu da çıkarın: $30 - 9 - 9 = 12$ cm. Bu iki genişliktir, yani genişlik 6 cm'dir. Ya da @ex:perim-missing-width örneğindeki gibi önce yarıya bölün.
:::

## Yirmi santimetrelik çit

Eren'in 20 cm uzunluğunda bir ipi var. İpi kareli kâğıda çizgiler boyunca bir dikdörtgen olarak koyuyor ve kenarlar tam santimetredir. Hangi dikdörtgenleri yapabilir? @prop:perim-half uyarınca uzunlukla genişliğin toplamı $20 \div 2 = 10$ cm'dir. Yani kenarlar, toplamı 10 olan iki doğal sayıdır. @fig:perim-same-twenty hepsini gösteriyor.

::: figure fig:perim-same-twenty {fig=s7-perim-same-twenty width=0.62}
Kareli kâğıtta kenarları tam santimetre olan ve çevre uzunluğu 20 cm olan beş dikdörtgen: 9'a 1, 8'e 2, 7'ye 3, 6'ya 4 ve 5'e 5. Her dikdörtgenin içindeki sayı, karelerini sayar.
:::

Beşinin de çevre uzunluğu aynı, 20 cm. Ama S3, Bölüm 9'da yaptığınız gibi her birinin içindeki kareleri sayın: 9, 16, 21, 24 ve 25.

Uzun ince dikdörtgen yalnızca 9 kare alır. Kare ise 25 kare alır, yaklaşık üç kat fazla. Yani aynı çit, farklı miktarda toprağı içine alabilir. İçerideki karelerin sayısı şeklin [[area|alanıdır]] ve Bölüm 6'da onu bir çarpmayla bulursunuz. Orada karenin neden en çok yeri aldığını da görürsünüz.

## On iki kare, farklı çitler

Şimdi tersinden bakın. Kim'in 1 cm'lik 12 kâğıt karesi var. Onları üç biçimde dikdörtgen olarak diziyor. @fig:perim-same-area içindeki resme bakın.

::: figure fig:perim-same-area {fig=s7-perim-same-area width=0.8}
Her biri aynı 12 adet 1 cm'lik kareden yapılmış üç dikdörtgen. Çevre uzunlukları 12'ye 1 için 26 cm, 6'ya 2 için 16 cm ve 4'e 3 için 14 cm'dir.
:::

::: example ex:perim-twelve-squares (Aynı kareler)
Her dikdörtgenin içinde 12 kare var. Çevre uzunlukları $2 \times (12 + 1) = 26$ cm, $2 \times (6 + 2) = 16$ cm ve $2 \times (4 + 3) = 14$ cm'dir. Uzun ince dikdörtgen, 4'e 3'lük dikdörtgenden yaklaşık iki kat fazla çit ister.
:::

Demek ki çevre uzunluğu ile alan iki ayrı ölçüdür ve biri öbürünü söylemez.

::: pitfall pit:perim-not-area (Daha uzun çit, daha çok toprak mı?)
Eren'in seçebileceği iki bahçe var. Birincisinin çiti 26 m, ikincisinin çiti 14 m. “Birincisi daha büyük,” diyor, “çünkü çiti daha uzun.” Ama santimetre yerine metre alarak @fig:perim-same-area içindeki resme bakın: iki bahçe de 1 m'lik aynı 12 kareyi alabilir. Çitleri değil, içerideki kareleri karşılaştırın. İnsanlar bu hatayı iki bin yıl önce de yaptı, bölümün sonundaki notlar bunu anlatır.
:::

## Oyun: On iki çubuk

İki kişilik bir oyun. 12 kibrit çöpüne ya da aynı uzunlukta 12 kâğıt şeride ve kareleri bir çubuk uzunluğunda olan bir kareli kâğıda ihtiyacınız var. @fig:perim-game yapabileceğiniz dört çiti gösteriyor.

::: figure fig:perim-game {fig=s7-perim-game width=0.8}
Her biri kareli kâğıdın çizgileri boyunca 12 çubuktan yapılmış çiti olan dört şekil. (a) İçinde 9 kare olan 3'e 3'lük bir kare. (b) İçinde 8 kare olan 4'e 2'lik bir dikdörtgen. (c) Bir köşe karesi eksik olan 3'e 3'lük bir kare, içinde 8 kare. (d) İçinde 5 kare olan bir artı.
:::

1. İlk oyuncu 12 çubuğun hepsini kâğıdın çizgileri üzerine, içinde hiç çubuk kalmayan kapalı bir çit olarak koyar. Çit kendini kesmemelidir.
2. Oyuncu çitin içindeki kareleri sayar. Bu sayı puandır.
3. Şimdi ikinci oyuncu 12 çubuğun hepsiyle bir çit yapar. Çitin şekli daha önce yapılmamış olmalıdır.
4. Her biriniz 3 tur oynayın. Puanlarınızı toplayın. Toplamı büyük olan kazanır.

Her çit 12 çubuğun hepsini kullandığı için çevre uzunluğu her seferinde 12'dir. Ama resimdeki dört çitin puanları 5'ten 9'a kadar gider. Herhangi bir şekil 9'dan fazla verebilir mi? Daha zor bir oyun için 16 ya da 18 çubuk kullanın.

::: check chk:perim-same
1. Bir dikdörtgenin çevre uzunluğu 24 cm ve genişliği 5 cm. Uzunluğu kaçtır?
2. Bir karenin çevre uzunluğu 6 m. Her kenarı kaç metredir?
3. Kenarları tam santimetre olan ve çevre uzunluğu 16 cm olan bütün dikdörtgenleri sıralayın. Hangisinin içinde en çok kare var?
4. İki dikdörtgenin her birinin içinde 18 kare var: 9'a 2 ve 6'ya 3. Hangisinin çevre uzunluğu daha kısadır?
:::
