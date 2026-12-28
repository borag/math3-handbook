---
title: Alıştırmalar
source: content/S22-statistics/07-least-squares-line/exercises.md
source_hash: "124ea43a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lsl-from-summary {level=1}
Bazı çiftler için $\bar{x} = 20$, $\sigma_x = 4$, $\bar{y} = 50$, $\sigma_y = 6$ ve $r = -0.6$ olsun. En küçük kareler doğrusunu ve $x = 25$ için tahmin edilen $y$ değerini bulun.
:::

::: exercise exr:lsl-residuals-small {level=1}
$(1, 3)$, $(2, 5)$, $(3, 4)$, $(4, 8)$ noktaları ve $y = 1 + 1.5x$ doğrusu için tahmin edilen değerleri, artıkları ve artık kareler toplamını bulun.
:::

::: exercise exr:lsl-z {level=1}
İki değişken için $r = 0.7$ olsun. $x$ değerinin z puanı (a) $-1.5$, (b) 2, (c) 0 olan bir nokta için $y$ değerinin z puanını tahmin edin.
:::

::: exercise exr:lsl-share {level=1}
Her korelasyon için en küçük kareler doğrusunun açıkladığı, $y$ varyansındaki payı ve artıkların standart sapmasını $\sigma_y$'nin bir kesri olarak bulun: (a) $r = 0.3$, (b) $r = -0.9$, (c) $r = 0.7$.
:::

::: exercise exr:lsl-extrapolate {level=1}
Doğumdan 12 aylığa kadar bebeklerin kütlelerine bir doğru uydurulmuştur. Hangi tahminler ekstrapolasyondur? (a) 6 aylıkken kütle. (b) 3 yaşındayken kütle. (c) 2 haftalıkken kütle. (d) 20 yaşındayken kütle.
:::

::: exercise exr:lsl-pattern {level=1}
Her artık grafiğinin doğru hakkında ne söylediğini açıklayın. (a) 0 çevresinde, hiçbir örüntü göstermeyen bir şerit. (b) U biçimi: iki uçta pozitif, ortada negatif artıklar. (c) Soldan sağa doğru genişleyen bir şerit.
:::

::: exercise exr:lsl-four-points {level=2}
@exr:lsl-residuals-small alıştırmasındaki dört noktanın en küçük kareler doğrusunu ve artık kareler toplamını bulun. Bunun $y = 1 + 1.5x$ doğrusunun kareler toplamından küçük olduğunu kontrol edin.
:::

::: exercise exr:lsl-five {level=2}
@exr:crr-five alıştırmasındaki $(2, 9)$, $(4, 7)$, $(6, 8)$, $(8, 4)$, $(10, 2)$ çiftleri için en küçük kareler doğrusunu, artıkları, artık kareler toplamını ve $r^2$ değerini bulun. @thm:lsl-residuals teoreminin üç maddesini kontrol edin.
:::

::: exercise exr:lsl-check-data {level=2}
@chk:crr-coefficient içindeki $(1, 4)$, $(3, 2)$, $(5, 3)$, $(7, 1)$ çiftlerinin en küçük kareler doğrusunu bulun. Bu çiftler için $r = -0.8$'dir.
:::

::: exercise exr:lsl-fahrenheit {level=2}
İçecekler doğrusu $y = a + bx$ biçimindedir ve $x$ santigrat derece cinsindendir. $t = 1.8x + 32$ olmak üzere, Fahrenheit derece cinsinden $t$ sıcaklığı için doğruyu yazın. $a = -67.16$ ve $b = 7.2455$ için eğimini ve $y$-kesenini bulun.
:::

::: exercise exr:lsl-study-back {level=2}
@ex:crr-study örneğindeki beş öğrenci için, puandan saati tahmin eden en küçük kareler doğrusunu bulun. 70 puan alan bir öğrencinin saatini tahmin edin ve $y = 46.5 + 4.5x$ denkleminin $x$ için çözülmesiyle elde edilen değerle karşılaştırın.
:::

::: exercise exr:lsl-slope-sums {level=2}
En küçük kareler doğrusunun eğiminin $b = \frac{\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}}{\sigma_x^2}$ olduğunu ispatlayın. Bunu @exr:lsl-residuals-small alıştırmasındaki dört nokta için kullanın.
:::

::: exercise exr:lsl-add-trend {level=2}
$(x_i, y_i)$ çiftlerinin en küçük kareler doğrusunun eğimi $b$ olsun. $(x_i, y_i + k x_i)$ çiftlerinin en küçük kareler doğrusunun eğiminin $b + k$ olduğunu ispatlayın.
:::

::: exercise exr:lsl-product {level=2}
$b_1$, $y$ değerini $x$ değerinden tahmin eden doğrunun eğimi olsun. $b_2$ ise $\hat{x} = \bar{x} + b_2 (y - \bar{y})$ biçimindeki, $x$ değerini $y$ değerinden tahmin eden doğrunun eğimi olsun. $b_1 b_2 = r^2$ olduğunu ispatlayın.
:::

::: exercise exr:lsl-tests-80 {level=2}
@ex:lsl-tests örneğinde ikinci sınav için doğru $\hat{y} = 23.3 + 0.614x$'tir; ayrıca $\bar{x} = 59.7$, $\sigma_x = 9.76$, $\bar{y} = 59.95$, $\sigma_y = 9.91$ ve $r = 0.605$'tir. İlk sınavdan 80 puan alan bir öğrencinin ikinci puanını iki yolla tahmin edin: doğruyla ve z puanlarıyla.
:::

::: exercise exr:lsl-median {level=3}
1, 2, 10 listesi için $T(c) = |1 - c| + |2 - c| + |10 - c|$ olsun. $T$ değerinin en küçük olduğu yerin $c = 2$, yani ortanca olduğunu ispatlayın. $T(2)$ değerini, $T$'nin ortalamadaki değeriyle karşılaştırın.
:::

::: exercise exr:lsl-origin {level=3}
Bazı doğrular orijinden geçmek zorundadır. Kilogram fiyatı sabit olan bir ürünün kütlesi ile fiyatı arasındaki doğru buna örnektir. Bütün $x_i$ değerleri 0 değilse, $y = bx$ doğruları arasında artık kareler toplamının en küçük olduğu değerin $b = \frac{\sum x_i y_i}{\sum x_i^2}$ olduğunu ispatlayın.
:::

::: exercise exr:lsl-orthogonal {level=3}
En küçük kareler doğrusunun tahmin edilen değerlerinin ve artıklarının $\sum_{i=1}^{n} \hat{y}_i e_i = 0$ eşitliğini sağladığını ispatlayın.
:::

::: exercise exr:lsl-mean-point {level=3}
Bir doğru ortalamalar noktasından geçiyor ve eğimi $b$, en küçük kareler eğimi olan $b^*$'tan farklı. Bu doğrunun artık kareler toplamı, en küçük kareler doğrusununkinden ne kadar büyüktür? @thm:lsl-line teoreminin ispatındaki $Q(b)$ formülünü kullanın ve @fig:lsl-slope içindeki eğimi 2 olan doğruyla kontrol edin.
:::

::: exercise exr:lsl-galton {level=4 source=galton1886}
Galton, yetişkin bir çocuğun boyunun ortalamadan sapmasının, ortalama olarak, anne ile babanın ortalamasının sapmasının yaklaşık üçte ikisi olduğunu buldu [@galton1886]. Anne ile babanın ortalamasının standart sapmasının $\frac{\sigma}{\sqrt{2}}$ olduğunu varsayın. Burada $\sigma$ çocukların standart sapmasıdır (bu alıştırma için bir varsayım). $r$ değerini bulun. Sonra regresyon etkisinin çocukları anne babalardan daha az yayılmış yapmadığını açıklayın.
:::

## Konuşalım

1. En iyi doğrunun neden artıkların kendisini değil, karelerini kullandığını bir arkadaşınıza açıklayın. Artık toplamı 0 olan iki doğru kullanın.
2. Bir okul, bir sınavda en düşük notu alan öğrencilere ek ders veriyor. Bir sonraki sınavda bu öğrenciler ortalamada daha başarılı oluyor. Bu, derslerin işe yaradığını ispatlar mı? Neyle karşılaştırırdınız?
3. Bir çalışma, uyku saatleri ile öğrencilerin notları arasında $r = 0.4$ buluyor. Bir gazete “uyku, notların %40'ını açıklıyor” diyor. Cümleyi düzeltin.
4. Proje. Gerçek çift veriler alın, örneğin sınıfınızın kulaç uzunlukları ve boyları ya da ücretsiz OpenIntro kitabından [@diez2019] bir veri kümesi. En küçük kareler doğrusunu, $r^2$ değerini ve artıkların standart sapmasını bulun. Artık grafiğini çizin ve doğrusal biçimin uygun olup olmadığını söyleyin.
