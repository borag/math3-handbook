---
title: Ondalık gösterimli ölçekler
source: content/S6-decimals-and-percent/11-line-graphs/03-lgraph-scale.md
source_hash: "78bb7e1b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in ateşi var. Annesi her iki saatte bir ateşini ölçüp not ediyor.

| saat | 8:00 | 10:00 | 12:00 | 14:00 | 16:00 | 18:00 |
|---|---|---|---|---|---|---|
| sıcaklık, °C | 37.2 | 38.4 | 38.8 | 38.6 | 37.8 | 37.0 |

## Ölçeği değerlerin olduğu yerden başlatın

Bütün ölçümler 37 ile 39 arasındadır. 0'dan 40'a giden bir ölçekte her nokta üst kısma yakın durur. Değişimler 2 dereceden azdır, bu yüzden çizgi neredeyse düz görünür ve onda birleri okuyamazsınız. Bu yüzden Kim'in annesi ölçeği 36'dan başlatıyor. @fig:lgraph-decimal-scale onun grafiğini gösteriyor. Eksenin altındaki zikzak, ölçeğin bir kısmının kesildiğini gösterir: 0'dan 36'ya kadar olan kısım.

::: figure fig:lgraph-decimal-scale {fig=s6-lgraph-decimal-scale width=0.9}
Kim'in sıcaklığını saat 8'den 18'e kadar gösteren bir çizgi grafiği. Ölçek, bir zikzak kesintiden sonra 36'dan başlar. Her 0.2 derecede bir çizgi vardır ve 36, 37, 38 ve 39'da birer sayı yazılıdır.
:::

## Ondalık adımı bulun

Ölçekteki sayılar 36, 37, 38 ve 39'dur. 37 ile 38 arasında 5 aralık vardır. Adım, ölçekteki iki sayının farkının aralarındaki aralık sayısına bölünmesiyle bulunur:

$$1 \div 5 = 0.2.$$

Demek ki 37 ile 38 arasındaki çizgiler 37.2, 37.4, 37.6 ve 37.8'dir. Bu ölçek, 0.2'lik adımlarla ilerleyen bir sayı doğrusudur. Bölüm 1'deki sayı doğruları da 0.1'lik adımlarla ilerliyordu.

::: example ex:lgraph-read-decimal (Saat 10'daki ölçüm)
Saat 10'dan noktaya kadar yukarı çıkın, sonra ölçeğe doğru yatay gidin. Nokta, 38'in üstündeki ikinci çizgidedir. Her çizgi 0.2 derecedir, bu yüzden ölçüm $38 + 0.2 + 0.2 = 38.4$ °C'dir.
:::

::: example ex:lgraph-other-steps (Başka adımlar)
Bir ölçekte 0'da ve 1'de birer sayı var ve aralarında 10 aralık var. Her adım $1 \div 10 = 0.1$'dir. 0 ile 1 arasında 2 aralık varsa her adım $1 \div 2 = 0.5$'tir. 20 ile 30 arasında 4 aralık varsa her adım $10 \div 4 = 2.5$'tir.
:::

::: pitfall pit:lgraph-tenth-step (Her adım 0.1 değildir)
Eren, saat 10'daki noktayı okuyor. Nokta 38'in iki çizgi üstündedir, bu yüzden 38.2 °C diyor. Her çizginin onda bir olduğunu düşünüyor. Önce 37 ile 38 arasındaki aralıkları sayın: 5 tanedir, yani her çizgi 0.2'dir ve ölçüm 38.4 °C'dir.
:::

::: pitfall pit:lgraph-break (Zikzağa bakın)
Kim'in grafiğinde saat 12'deki nokta, saat 8'deki noktadan iki kattan fazla yüksek görünür. Ama onun sıcaklığı 37.2 °C'den 38.8 °C'ye çıkmıştır ve bu yalnızca 1.6 derece fazladır. Ölçekte bir kesinti varsa, bir noktanın eksenden yüksekliği onun değeri değildir. Değeri her zaman ölçekten okuyun.
:::

::: check chk:lgraph-scale
1. Kim'in sıcaklığı saat 14'te ve saat 18'de kaçtı?
2. Bir ölçekte 0'da ve 1'de birer sayı var ve aralarında 4 aralık var. Her adım kaçtır?
3. Bir eksenin altındaki zikzak size ne söyler?
:::
