---
title: "Birimleri değiştirmek"
source: content/S22-statistics/03-standard-deviation/03-sdv-change.md
source_hash: "14b7206f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Veriler çoğu zaman birimlerini değiştirir. Notlara ek puan verilir, dakikalar saate dönüşür, bir test puanı ölçeklenir. Bölüm 2, ortalamaya ne olduğunu gösterdi (@prop:dst-linear). Standart sapma daha basit bir kurala uyar.

## Toplamak ve çarpmak

::: proposition prop:sdv-linear (a + bx listesinin standart sapması)
$x_1, \ldots, x_n$ listesinin standart sapması $\sigma_x$ olsun ve $a$ ile $b$ sayıları için $y_i = a + b x_i$ olsun. O zaman $y_1, \ldots, y_n$ listesinin standart sapması $\sigma_y = |b| \, \sigma_x$ olur.
:::

::: proof
@prop:dst-linear gereğince $\bar{y} = a + b\bar{x}$ olur. Bu yüzden her sapma $y_i - \bar{y} = (a + b x_i) - (a + b \bar{x}) = b(x_i - \bar{x})$ biçimindedir. Buradan şunu buluruz:
$$ \sigma_y^2 = \frac{1}{n} \sum_{i=1}^{n} b^2 (x_i - \bar{x})^2 = b^2 \sigma_x^2 , $$
Burada @prop:sig-factor kullanıldı. Karekökleri alın: $\sigma_y = \sqrt{b^2} \, \sigma_x = |b| \, \sigma_x$.
:::

En çok kullanılan iki özel durum vardır. Her değere aynı $a$ sayısını eklemek listeyi kaydırır ama yayılımını değiştirmez, bu yüzden standart sapma aynı kalır. Her değeri $b$ ile çarpmak standart sapmayı $|b|$ ile çarpar. @fig:sdv-units ikisini de gösteriyor.

::: figure fig:sdv-units {fig=s22-sdv-units width=1}
$x$ = 1, 2, 4, 7, 11 listesi, $x + 5$ listesi ve $2x$ listesi. Her çubuk, ortalamanın bir standart sapma altından bir standart sapma üstüne kadar uzanır. 5 eklemek çubuğu kaydırır, 2 ile çarpmak çubuğun uzunluğunu iki katına çıkarır.
:::

::: example ex:sdv-hours (Dakikadan saate)
Bekleme sürelerinin standart sapması 13.87 dakikadır. Saat cinsinden her bekleme süresi, dakika cinsinden değerinin $\frac{1}{60}$ katıdır, bu yüzden standart sapma $\frac{13.87}{60} \approx 0.231$ saattir. Her bekleme süresi 10 dakika kısaltılsaydı standart sapma 13.87 dakika olarak kalırdı.
:::

::: pitfall pit:sdv-negative (Standart sapma asla negatif olmaz)
$y = 100 - x$ için kural $\sigma_y = |-1| \, \sigma_x = \sigma_x$ verir, $-\sigma_x$ vermez. Liste ters döner ama yayılımı aynı kalır.
:::

## Ortalama, kareler ortalamasını en küçük yapar

Bölüm 2'de ortanca, uzaklıkların toplamını en küçük yapıyordu (@prop:dst-median-min). Ortalama, kareler için aynı rolü üstlenir. Aşağıdaki özdeşlik, ortalamadan başka bir $c$ sayısından ölçtüğümüzde kareler ortalamasının tam olarak ne kadar büyüdüğünü söyler.

::: proposition prop:sdv-min (c sayısından sapmaların kareler ortalaması)
Her liste ve her $c$ sayısı için şu eşitlik geçerlidir:
$$ \frac{1}{n} \sum_{i=1}^{n} (x_i - c)^2 = \sigma^2 + (\bar{x} - c)^2 . $$
Bu yüzden sol taraf en küçük değerini yalnızca $c = \bar{x}$ için alır ve bu en küçük değer $\sigma^2$'dir.
:::

::: proof
$x_i - c = (x_i - \bar{x}) + (\bar{x} - c)$ yazın ve karesini alın:
$$ (x_i - c)^2 = (x_i - \bar{x})^2 + 2(\bar{x} - c)(x_i - \bar{x}) + (\bar{x} - c)^2 . $$
$i$ üzerinden ortalamayı alın. İlk terimler $\sigma^2$ verir. Ortadaki terimler, @prop:dst-deviations gereğince $2(\bar{x} - c) \cdot \frac{1}{n} \sum (x_i - \bar{x}) = 0$ verir. Son terim her $i$ için aynıdır, bu yüzden ortalaması $(\bar{x} - c)^2$ olur. $(\bar{x} - c)^2$ karesi ancak ve ancak $c = \bar{x}$ ise 0'dır, aksi hâlde pozitiftir.
:::

@fig:sdv-parabola, 1, 2, 4, 7, 11 listesi için parabolü gösteriyor. Bunu Bölüm 2'deki @fig:dst-absdev içindeki resimle karşılaştırın. Uzaklıkların toplamının köşeleri vardır ve ortancada en küçüktür. Kareler ortalaması düzgündür ve ortalamada en küçüktür. İki merkez, iki farklı soruyu cevaplar.

::: figure fig:sdv-parabola {fig=s22-sdv-parabola width=0.85}
1, 2, 4, 7, 11 listesi için $c$ sayısından sapmaların kareler ortalaması $Q(c)$. Bu, $13.2 + (5 - c)^2$ parabolüdür ve ortalama olan 5'te en küçüktür.
:::

::: check chk:sdv-change
1. Notların ortalaması 61, standart sapması 8. Her öğrenci 5 ek puan alıyor. Yeni ortalamayı ve standart sapmayı verin.
2. Uzunlukların standart sapması 4.2 cm. Milimetre cinsinden standart sapmaları kaçtır?
3. 2, 4, 9 listesinin varyansı $\frac{26}{3}$'tür. @prop:sdv-min önermesini kullanarak $\frac13 \sum (x_i - 4)^2$ değerini bulun ve doğrudan kontrol edin.
:::
