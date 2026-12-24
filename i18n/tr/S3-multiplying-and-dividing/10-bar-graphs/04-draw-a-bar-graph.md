---
title: Sütun grafiği çizin
source: content/S3-multiplying-and-dividing/10-bar-graphs/04-draw-a-bar-graph.md
source_hash: "16e64026"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Haziran ayında 3C sınıfı her günün havasını bir çetele tablosuna yazıyor: 14 güneşli gün, 9 yağmurlu gün ve 7 bulutlu gün. Sınıf, @fig:bgr-weather içindeki gibi çetele tablosunun sütun grafiğini çiziyor.

::: figure fig:bgr-weather {fig=s3-bgr-weather width=0.65}
Haziran ayında hava: güneşli 14, yağmurlu 9, bulutlu 7. Ölçek ikişer ikişer artıyor.
:::

::: proposition prop:bgr-draw (Sütun grafiği çizme adımları)
Bir başlık yazın. Altta yatay bir çizgi, yanda yukarı doğru bir çizgi çizin. En büyük sayıyı geçen bir ölçek seçin, adımların uzunluğu aynı olsun, sonra sayıları yazın. Her sayı için bir sütun çizin. Sütunların genişliği aynı olsun ve aralarında boşluk bulunsun. Her sütunun altına bir ad yazın.
:::

::: proof (Neden işe yarar)
Her adımın bir işi vardır. Başlık, grafiğin neyi gösterdiğini söyler. Ölçek en büyük sayıyı geçmelidir, yoksa onun sütunu sığmaz. Eşit adımlar yükseklikleri sayılarla uyumlu yapar. Genişlikleri aynı olan sütunlar, gözün yalnızca yüksekliklerini karşılaştırmasını sağlar.
:::

::: example ex:bgr-choose-scale (Ölçeği seçin)
En büyük sayı 14'tür. Birer birer artan bir ölçek 14 adım ister ve grafik uzar. İkişer ikişer artan bir ölçek 14'e ulaşmak için yalnızca 7 adım ister. Sınıf ikişer ikişer artan ölçeği seçiyor. O zaman 9 ve 7, iki işaretin ortasında biter.
:::

::: pitfall pit:bgr-uneven (Aynı uzunlukta adımlar)
Eren ölçeğine, aralarındaki uzaklık aynı olacak şekilde 0, 2, 4, 10, 20 yazıyor. O zaman 20'nin sütunu 4'ün sütununun beş katı olmaz ve grafik sayıları doğru göstermez. Her adım aynı sayıyı eklemelidir.
:::

## Oyun: Zar at ve grafiğe dök

İki oyunculu bir oyun. Bir zar, kareli kâğıt ve iki kalem gerekir. Her oyuncu, 20 atışta zarın en çok hangi sayıyı göstereceğini tahmin eder. Sonra zarı 20 kez atın ve sayıların çetele tablosunu yapın. Çetele tablosunun sütun grafiğini çizin. Sayısının sütunu en yüksek olan oyuncu kazanır. İki sütun da aynı yükseklikteyse yeniden oynayın. @fig:bgr-game, 20 atıştan sonraki bir grafiği gösteriyor.

::: figure fig:bgr-game {fig=s3-bgr-game width=0.7}
Zar at ve grafiğe dök, 20 atıştan sonra: 1'den 6'ya kadar olan sayılar sırasıyla 3, 4, 2, 5, 3 ve 3 kez geldi.
:::

::: check chk:bgr-draw
1. Şu evcil hayvanların sütun grafiğini çizin: 5 köpek, 3 kedi, 6 balık.
2. En büyük sayı 30'dur. Hangi ölçek daha iyidir: birer birer, ikişer ikişer ya da onar onar? Neden?
3. @fig:bgr-game içinde hangi sayı en çok geldi? Sütunların gösterdiği sayıların toplamı 20 ediyor mu?
:::
