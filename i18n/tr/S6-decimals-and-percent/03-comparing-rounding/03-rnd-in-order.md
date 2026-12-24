---
title: Ondalık gösterimleri sıralamak
source: content/S6-decimals-and-percent/03-comparing-rounding/03-rnd-in-order.md
source_hash: "72591571"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayı doğrusunda sayılar soldan sağa doğru büyür. Yani sayı doğrusu ondalık gösterimleri sıraya koyar.

## Doğru üzerinde sıralama

@fig:rnd-order-line içindeki doğruya bakın. Doğru 2'den 2.5'e gider ve her yüzde birde bir çentik vardır. Üç balkabağı doğrunun üzerindedir: Kim'inki 2.08'de, Eren'inki 2.25'te ve Canan'ınki 2.3'te. Kim'in noktası soldan ilk noktadır, bu yüzden onun balkabağı en hafiftir. Sıralamayı $<$ işaretiyle yazarız:
$$2.08 < 2.25 < 2.3.$$

::: figure fig:rnd-order-line {fig=s6-rnd-order-line width=1}
2'den 2.5'e giden ve her yüzde birde bir çentik olan bir sayı doğrusu. Noktalar soldan sağa şu sırayla 2.08 (Kim), 2.25 (Eren) ve 2.3 (Canan) üzerindedir.
:::

Daha çok sayıyı sıraya koymak için bir doğru çizmeniz gerekmez. Bütün sayıları aynı sayıda ondalık basamakla yazın. O zaman hepsi aynı parçaları sayar ve parça sayılarını sıraya koyabilirsiniz.

::: example ex:rnd-order-five (Beş ondalık gösterimi sıralamak)
0.5, 0.45, 0.405, 0.054 ve 0.54 sayılarını en küçükten başlayarak sıraya koyun. En uzun ondalık gösterimlerde noktadan sonra üç rakam vardır, bu yüzden her sayıyı noktadan sonra üç rakamla yazın: 0.500, 0.450, 0.405, 0.054 ve 0.540. Bunlar 500, 450, 405, 54 ve 540 tane binde birdir. Sıralı olarak parça sayıları 54, 405, 450, 500 ve 540'tır. Böylece
$$0.054 < 0.405 < 0.45 < 0.5 < 0.54.$$
:::

## İki ondalık gösterimin arasında bir ondalık gösterim

2 ile 3 arasında hiçbir doğal sayı yoktur. 0.3 ile 0.4 arasında bir ondalık gösterim var mı? @fig:rnd-between içindeki üst doğruya bakın. 0.3'ten 0.4'e kadar olan parça yüzde birlere bölünmüştür: 0.31, 0.32 ve 0.39'a kadar olan sayıların hepsi 0.3 ile 0.4 arasındadır. Ortası 0.35'tir.

::: figure fig:rnd-between {fig=s6-rnd-between width=1}
İki sayı doğrusu. Üst doğru 0.3'ten 0.4'e yüzde birlerle gider ve 0.35'te bir nokta vardır. Alt doğru 0.35'ten 0.36'ya kadar olan parçayı büyütür ve binde birlere böler. 0.355'te bir nokta vardır.
:::

Şimdi 0.35 ve 0.36'yı alın. Üst doğruda bunlar yan yanadır. Ama alt doğru, 0.35'ten 0.36'ya kadar olan parçayı büyütür ve binde birlere böler. 0.35 ile 0.36 arasında 0.351, 0.352 ve 0.359'a kadar olan sayılar vardır. Ortası 0.355'tir.

::: proposition prop:rnd-always-between (Arada her zaman bir ondalık gösterim vardır)
Eşit olmayan iki ondalık gösterimin arasında her zaman başka bir ondalık gösterim vardır.
:::

::: proof (Neden işe yarar)
İki ondalık gösterimi aynı sayıda basamakla yazın. Sonra her birinin sonuna bir sıfır daha ekleyin. 0.35 ve 0.36 için 0.350 ve 0.360 elde edersiniz. Şimdi iki sayı aynı parçaları sayar ve parça sayıları olan 350 ile 360 arasındaki fark 10 ya da daha fazladır, çünkü her parça sayısı 0 ile biter. Bu yüzden iki parça sayısının arasında 355 gibi bir doğal sayı vardır. Parça sayısı bu olan ondalık gösterim, 0.355, iki ondalık gösterimin arasındadır. Bunu 0.35 ve 0.355 ile yeniden, yeni çiftle yine yeniden yapabilirsiniz. Hiçbir zaman sona gelmezsiniz.
:::

::: example ex:rnd-between (Aradaki ondalık gösterimleri bulun)
1.9 ile 2 arasında bir ondalık gösterim bulun. $1.9 = 1.90$ ve $2 = 2.00$ yazın. Parça sayıları 190 ve 200 tane yüzde birdir, bu yüzden 1.95 bunların arasındadır. 0.7 ile 0.71 arasında üç ondalık gösterim bulun. 0.700 ve 0.710 yazın. O zaman 0.701, 0.705 ve 0.709 bunların arasındadır.
:::

::: pitfall pit:rnd-neighbours (Ondalık gösterimlerin bir sonraki sayısı yoktur)
Eren, 0.35 ile 0.36'nın yan yana olduğunu, bu yüzden aralarında hiçbir şey olmadığını söylüyor. Doğal sayılarda 35 ile 36 yan yanadır: 36, 35'ten sonraki sayıdır. Ama bir ondalık gösterimin bir sonraki sayısı yoktur. 0.35 ile 0.36 arasında 0.355 vardır, 0.35 ile 0.355 arasında 0.352 vardır ve böyle devam eder.
:::

## Oyun: En büyük kazanır

İki ya da daha çok oyuncu için bir oyun. 20 rakam kartı yapın: 0'dan 9'a kadar her rakam için iki kart. Her oyuncu kâğıda bir tahta çizer: birler için bir kutu, bir nokta ve onda birler ile yüzde birler için iki kutu. @fig:rnd-game-cards bir turdan sonraki tahtaları gösteriyor.

::: figure fig:rnd-game-cards {fig=s6-rnd-game-cards width=0.8}
Oyunun bir turu. 6, 2 ve 9 kartları açıldı. Canan tahtasına 6.92, Eren ise 2.69 yazdı.
:::

1. Kartları karıştırın ve yüzleri aşağı bakacak biçimde üst üste koyun.
2. Bir oyuncu üstteki kartı açar. Her oyuncu bu rakamı kendi tahtasında boş bir kutuya yazar. Bir rakam yazıldığı yerde kalır.
3. Her tahta dolana kadar aynı biçimde iki kart daha açın.
4. Tahtalardaki sayıları karşılaştırın. Sayısı en büyük olan oyuncu 1 puan alır. Her oyuncu sayısının neden daha büyük ya da daha küçük olduğunu söylemelidir.
5. 5 tur oynayın. En çok puanı olan oyuncu kazanır.

@fig:rnd-game-cards içinde Eren, 6'yı onda birler kutusuna yazdı. Sonra 2 geldi ve onu birler kutusuna koydu. Canan, 6'yı birler kutusuna koydu. Canan'ın sayısı daha büyüktür: $6.92 > 2.69$. Büyük bir rakam nereye gitmelidir? Oyunu yeniden oynayın, bu kez en küçük sayı kazansın.

::: check chk:rnd-order
1. En küçükten başlayarak sıraya koyun: 4.2, 4.02, 4.12, 4.21.
2. 6.4 ile 6.5 arasında bir ondalık gösterim ve 0.09 ile 0.1 arasında bir ondalık gösterim yazın.
3. Oyunda kartlar 3, 8 ve 1'dir. Hangi tahta en büyük sayıyı verir? Hangi tahta en küçük sayıyı verir?
:::
