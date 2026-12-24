---
title: Yukarı, aşağı ve dik
source: content/S6-decimals-and-percent/11-line-graphs/04-lgraph-change.md
source_hash: "ab3a9779"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çizgi grafiği bir ölçümü gösterir, bu ölçümün nasıl değiştiğini de gösterir. Bir grafiğin çizgi parçalarına soldan sağa doğru bakın:

- Yukarı çıkan bir parça, ölçümün arttığını gösterir.
- Yatay bir parça, ölçümün aynı kaldığını gösterir.
- Aşağı inen bir parça, ölçümün azaldığını gösterir.

## İki zaman arasındaki değişim

İki zaman arasındaki değişim, sonraki okumadan önceki okumanın çıkarılmasıyla bulunur. Minh'in fasulye bitkisi 2. haftada 4 cm, 3. haftada 8.5 cm boyundaydı. Yani 3. haftada $8.5 - 4 = 4.5$ cm uzadı.

@fig:lgraph-steep, Minh'in grafiğinde her haftanın uzamasını gösteriyor. Her parçanın altında kesikli bir basamak bir hafta boyunca sağa gider, sonra o haftanın uzaması kadar yukarı çıkar.

::: figure fig:lgraph-steep {fig=s6-lgraph-steep width=0.9}
Fasulye bitkisinin çizgi grafiği. Her parçanın altındaki kesikli basamak o haftanın uzamasını gösterir: 1.5, 2.5, 4.5, 3.5, 1.5 ve 0.5 cm. 2. haftadan 3. haftaya giden parça en diktir ve basamağı en yüksektir.
:::

2\. haftadan 3. haftaya giden parça en diktir ve uzaması, 4.5 cm, en büyüktür. Bu bir rastlantı değildir.

::: proposition prop:lgraph-steep (Daha dik, daha çok değişim demektir)
Zamanlar arasındaki aralıkların eşit ve ölçeğin düzgün olduğu bir çizgi grafiğinde her parça, kendi zamanındaki ölçüm değişimi kadar yukarı çıkar. Bu yüzden yukarı çıkan parçaların en diki en büyük artışı, yatay bir parça ise değişim olmadığını gösterir.
:::

::: proof (Neden işe yarar)
Her parça, zaman ekseninde bir aralık kadar yol alır. Aralıklar eşittir, bu yüzden bütün parçalar aynı uzaklığı alır. Bir parça, önceki okumanın yüksekliğinden başlar ve sonraki okumanın yüksekliğinde biter. Ölçek düzgün olduğundan ölçümün her basamağının yüksekliği aynıdır. Bu yüzden parça, (sonraki okuma eksi önceki okuma) basamak kadar, yani değişim kadar yukarı çıkar. Aynı uzaklığı alan iki parçadan, daha çok yukarı çıkanı daha diktir. @fig:lgraph-steep içinde kesikli basamakların hepsi aynı genişliktedir ve yükseklikleri 1.5, 2.5, 4.5, 3.5, 1.5 ve 0.5 değişimleridir. En yüksek basamak, 4.5, en dik parçanın altındadır.
:::

::: example ex:lgraph-temp-change (Sıcak bir sabah)
Canan'ın sıcaklık grafiğinde okuma saat 6'da 12 °C, saat 14'te 26 °C idi. Yani sıcaklık $26 - 12 = 14$ derece yükseldi. Saat 14'ten 18'e kadar 26 °C'den 18 °C'ye düştü, bu da $26 - 18 = 8$ derece eder.
:::

::: example ex:lgraph-fever-change (Ateş düşüyor)
Kim'in sıcaklığı saat 12'de 38.8 °C, saat 18'de 37.0 °C idi. $38.8 - 37.0 = 1.8$ derece düştü. Çıkarma, Bölüm 4'teki gibidir: noktaları alt alta getirin.
:::

::: example ex:lgraph-fastest (En hızlı düşüş)
Canan'ın grafiğinde iki parça aşağı iner: saat 14'ten 16'ya ve saat 16'dan 18'e. Birincisi $26 - 21 = 5$ derece, ikincisi $21 - 18 = 3$ derece düşer. Birinci parça daha diktir ve sıcaklık en hızlı saat 14'ten 16'ya kadar düştü.
:::

::: pitfall pit:lgraph-high-steep (En yüksek, en dik demek değildir)
Eren, Minh'in bitkisinin en çok 6. haftada uzadığını söylüyor, çünkü 6. haftanın noktası en yüksektir. Bitki 6. haftada en uzun boydaydı. Ama o hafta yalnızca $14 - 13.5 = 0.5$ cm uzadı. Uzamayı bir parçanın ne kadar dik olduğu gösterir, bir noktanın ne kadar yüksek olduğu değil.
:::

::: pitfall pit:lgraph-unequal-times (Eşit zamanlarla karşılaştırın)
@prop:lgraph-steep ile verilen kural, zamanlar arasındaki aralıkların eşit olmasını ister. Bir parça bir haftayı, bir başkası iki haftayı kapsıyorsa onları gözle karşılaştırmayın. Her parçanın değişimini hesaplayın ve değişimleri eşit zamanlar için karşılaştırın.
:::

::: check chk:lgraph-change
1. Minh'in bitkisi 0. haftadan 6. haftaya kaç santimetre uzadı?
2. Bitki en az hangi haftada uzadı?
3. Saat 8'den 10'a kadar Kim'in sıcaklığı yükseldi mi, düştü mü? Ne kadar?
:::
