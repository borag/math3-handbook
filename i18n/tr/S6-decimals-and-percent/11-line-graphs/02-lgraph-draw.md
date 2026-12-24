---
title: Çizgi grafiği çizin
source: content/S6-decimals-and-percent/11-line-graphs/02-lgraph-draw.md
source_hash: "c67079eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minh bir saksıya fasulye tohumu ekiyor. Her cumartesi bitkinin boyunu cetvelle ölçüyor. İşte tablosu.

| hafta | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| boy (cm) | 0 | 1.5 | 4 | 8.5 | 12 | 13.5 | 14 |

## Üç adım

@fig:lgraph-draw-steps, Minh'in çizgi grafiğini nasıl çizdiğini gösteriyor.

1. İki ekseni cetvelle çizer. Zaman ekseni boyunca haftaları, 0'dan 6'ya kadar, eşit aralıklarla yazar. Eksenin altına adını yazar: hafta.
2. Boy için bir ölçek seçer. En büyük boy 14 cm'dir, bu yüzden ölçek 14'e ya da biraz fazlasına kadar gitmelidir. Her santimetre için bir çizgi çizince 0'dan 16'ya kadar 16 çizgi olur ve bunlar kâğıda sığar. Her dördüncü çizgiye bir sayı yazar: 0, 4, 8, 12 ve 16. Eksenin adını yazar: boy (cm).
3. Tablonun her sütunu için bir nokta koyar ve noktaları sırayla cetvelle birleştirir. Son olarak bir başlık yazar: Minh'in fasulye bitkisi.

::: figure fig:lgraph-draw-steps {fig=s6-lgraph-draw-steps width=0.95}
Fasulye bitkisinin çizgi grafiğinin üç adımı. (a) Haftalar yatay, ölçek 0'dan 16 cm'ye kadar olan eksenler. (b) Her hafta için bir nokta. (c) Düz çizgilerle birleştirilmiş noktalar.
:::

3\. haftanın noktasını koymak için 3'e kadar yatay gidin. Sonra 8.5'e kadar yukarı çıkın. Bu, 8 çizgisiyle 9 çizgisinin tam ortasıdır. Aynı biçimde 1.5, 1 ile 2'nin tam ortasıdır ve 13.5, 13 ile 14'ün tam ortasıdır.

## İyi bir ölçek seçin

İyi bir ölçeğin dört özelliği vardır:

- Aksini gerektiren bir neden yoksa 0'dan başlar. @sec:lgraph-scale bir neden veriyor.
- Eşit aralıklar eşit adımları gösterir.
- En büyük değerin biraz ötesine kadar gider.
- Ölçeğin yaklaşık 5 ile 20 arası adımı vardır, böylece kâğıda sığar ve noktalar birbirine çok yakın olmaz.

::: example ex:lgraph-choose-scale (Bir haftada yağmur)
Kim bir hafta boyunca her gün yağmuru milimetre cinsinden ölçüyor. En büyük miktar 38 mm. 1 mm'lik bir adım için 38 çizgi gerekir ve bu çok fazladır. 10 mm'lik bir adım yalnızca 4 çizgi verir ve 38 mm'lik bir değeri yerleştirmek zordur. 5 mm'lik bir adım 0'dan 40'a kadar 8 çizgi verir. Bu iyi bir seçimdir.
:::

::: example ex:lgraph-check-scale (Bir ölçeği kontrol edin)
Canan ölçeğine 0, 2, 4, 6, 8 ve 10 sayılarını eşit aralıklarla yazıyor. Her sayıdan sonrakine adım 2'dir, bu yüzden ölçek iyidir.
:::

::: pitfall pit:lgraph-uneven (Eşit aralıklar, eşit adımlar)
Eren'in kâğıdında az yer var. 16 sığsın diye 0, 1, 2, 4, 8 ve 16 sayılarını eşit aralıklarla yazıyor. @fig:lgraph-bad-scale içindeki (a) grafiğine bakın. Bitki başta hızlı büyüyor, sonra duruyor gibi görünür. Bu doğru değildir. 8'den 16'ya aralık, 0'dan 1'e aralık kadar uzundur, bu yüzden noktalar yanlış yüksekliklerde durur. Bir ölçekte eşit aralıklar her zaman eşit adımları göstermelidir. (b) grafiği doğrudur.
:::

::: figure fig:lgraph-bad-scale {fig=s6-lgraph-bad-scale width=0.95}
Aynı fasulye bitkisinin iki grafiği. (a) 0, 1, 2, 4, 8, 16 ölçeği eşit olmayan adımlara eşit aralıklar verir ve şekil yanlıştır. (b) 1 cm'lik eşit adımlı bir ölçek gerçek şekli gösterir.
:::

::: pitfall pit:lgraph-time-gaps (Zaman ekseni de bir ölçektir)
Kim bitkisini 0, 1, 2, 4 ve 8. haftalarda ölçüyor. Bu beş haftayı eşit aralıklarla yazıyor. Ama 4. haftadan 8. haftaya dört hafta, 0. haftadan 1. haftaya bir hafta vardır. Zaman ekseninde de eşit zamanlar için eşit aralıklar gerekir. Bu yüzden Kim, 0'dan 8'e kadar bütün haftaları yazmalı ve ölçüm olmayan haftaları noktasız bırakmalıdır.
:::

::: check chk:lgraph-draw
1. Bir tablodaki boylar 45 cm'ye kadar çıkıyor. Ölçek için en iyi adım hangisidir: 1 cm, 5 cm ya da 20 cm? Neden?
2. Eren'in ölçeği eşit aralıklarla 0, 10, 20, 25, 30 gösteriyor. Yanlış olan ne?
3. Minh'in grafiğinde 5. hafta için nokta nerededir?
:::
