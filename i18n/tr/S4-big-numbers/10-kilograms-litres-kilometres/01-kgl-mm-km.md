---
title: Milimetre ve kilometre
source: content/S4-big-numbers/10-kilograms-litres-kilometres/01-kgl-mm-km.md
source_hash: "f9b96423"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S2'de uzunlukları santimetre ve metre ile ölçtünüz. Bir kurşun kalem yaklaşık 15 cm uzunluğundadır, bir kapı da yaklaşık 2 m yüksekliktedir. Ama bazı şeyler santimetre için çok küçüktür, bazı yollar da metre için çok uzundur. Bu yüzden daha küçük bir birime ve daha büyük bir birime ihtiyacımız var.

## Küçük bir birim: milimetre

Bir cetvele bakın. İki sayının arasında küçük çizgiler var. Bu çizgiler her santimetreyi 10 eşit parçaya böler. Her küçük parça bir **milimetre**dir. Bunu mm diye yazarız. Yani 1 cm, 10 mm'dir. @fig:kgl-mm-ruler bir cetveli ve bir kurşun kalemi gösteriyor.

::: figure fig:kgl-mm-ruler {fig=s4-kgl-mm-ruler width=0.95}
Her milimetrede küçük bir çizgi olan bir cetvel. İlk santimetrede 10 küçük aralık vardır, bu yüzden 1 cm, 10 mm'dir. Bir kurşun kalem cetvelin üzerinde 0'dan 43 mm'ye kadar uzanır.
:::

Milimetre küçük bir birimdir. Bir madenî para yaklaşık 2 mm kalınlığındadır ve bir karınca yaklaşık 3 mm uzunluğunda olabilir. Bir boncuk, bir vida ya da bir düğme için tam ölçü gerektiğinde milimetre kullanırız.

::: example ex:kgl-pencil (Kurşun kalem ne kadar uzun?)
@fig:kgl-mm-ruler içindeki kurşun kalem ne kadar uzun?

*Cevap.* Kurşun kalem 0'dan başlar. Ucu 4'ü geçer ve üçüncü küçük çizgide durur. Yani 4 cm ve 3 mm uzunluğundadır. Her santimetre 10 mm'dir, bu yüzden 4 cm, $4 \times 10 = 40$ mm eder. Kurşun kalem $40 + 3 = 43$ mm uzunluğundadır.
:::

Milimetre sayısı, santimetre sayısının on katıdır. Yani 6 cm, 60 mm; 12 cm, 120 mm'dir. Ters yönde, 70 mm, $70 \div 10 = 7$ cm'dir.

::: pitfall pit:kgl-count-marks (Çizgileri değil, aralıkları sayın)
Eren bir boncuğu ölçüyor. Boncuk 0'da başlıyor ve 0'dan sonraki beşinci küçük çizgide bitiyor. Eren çizgileri 0 çizgisinden başlayarak sayıyor ve 6 mm diyor. Ama bir milimetre, iki çizgi arasındaki bir aralıktır, bir çizgi değil. 0 çizgisinden beşinci çizgiye kadar 5 aralık vardır, bu yüzden boncuk 5 mm uzunluğundadır. S2, Bölüm 9'daki gibi aralıkları sayın.
:::

## Büyük bir birim: kilometre

Bir kasabadan sonraki kasabaya giden yol binlerce metre uzunluğundadır. Uzun mesafeler için daha büyük bir birim kullanırız. Bir **kilometre**, 1000 metredir. Bunu km diye yazarız. Yani 1 km, 1000 m'dir.

Canan'ın okulu evinden 1 km uzaktadır. Yürüyüş yolunda her 100 m'de bir lamba direği var. @fig:kgl-km-line içindeki resme bakın.

::: figure fig:kgl-km-line {fig=s4-kgl-km-line width=1}
Canan'ın okula giden yolu, metre cinsinden bir sayı doğrusu üzerinde. Her 100 m'de bir çizgi var. 100 m'lik on sıçrama 1000 m eder, bu da 1 km'dir.
:::

Canan 10 lamba direğinin yanından geçer. Bir direkten sonraki direğe her adım 100 m'dir ve $10 \times 100 = 1000$. Yani yürüyüş 1000 m'dir, bu da 1 km'dir.

::: example ex:kgl-km-farm (Çiftliğe üç kilometre)
@fig:kgl-opening içindeki tabela 3 km diyor. Bu kaç metredir? Kim'in evinden okula olan 600 m'den fazla mı, az mı?

*Cevap.* Her kilometre 1000 m'dir. Yani 3 km, $3 \times 1000 = 3000$ m'dir. Sonra, 3000 m, 600 m'den fazladır.
:::

“Kilo” sözcük parçası bin demektir. Onu bu bölümde kilogramda yeniden göreceksiniz. “Mili” sözcük parçası binde bir demektir. Bir milimetre, bir metrenin binde biridir, bu yüzden 1000 mm, 1 m eder. Kontrol edin: 1 m, 100 cm'dir ve her santimetre 10 mm'dir, bu yüzden 1 m, $100 \times 10 = 1000$ mm'dir.

::: proposition prop:kgl-cm-mm (Her santimetrede on milimetre)
$1 \text{ cm} = 10 \text{ mm}$. Yani her $n$ doğal sayısı için $n$ cm, $n \times 10$ mm'dir.
:::

::: proof (Neden işe yarar)
@fig:kgl-mm-ruler içindeki cetvele bakın. Her santimetrede 10 küçük aralık vardır ve her aralık 1 mm'dir. Yani $n$ santimetrede 10'luk $n$ grup aralık vardır, bu da $n \times 10$ mm eder. Aynı fikir kilometreler için de, 1000 m'lik gruplarla işler. Bunu @sec:kgl-change gösterir.
:::

Birimi şeye uygun seçin. Bir boncuk birkaç milimetredir, bir kitap birkaç santimetredir, bir oda birkaç metredir, bir sonraki kasabaya giden yol da birkaç kilometredir.

::: check chk:kgl-mm-km
1. 8 cm kaç milimetredir? 90 mm kaç santimetredir?
2. 5 km kaç metredir? 12 km kaç metredir?
3. Bir nehrin uzunluğu için hangi birimi kullanırdınız: mm, cm, m ya da km? Bir düğmenin genişliği için?
:::
