---
title: Haritalar ve çizgi ölçekler
source: content/S9-ratio-and-rate/10-scale-drawings/02-maps-and-scale-bars.md
source_hash: "edc9fb43"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Harita, bir arazinin ölçekli çizimidir. Haritanın ölçeği küçüktür: bir şehir haritasının ölçeği $1 : 10{,}000$, yürüyüşçüler için bir haritanın ölçeği $1 : 25{,}000$, bir karayolu haritasının ölçeği $1 : 250{,}000$ olabilir. $n$ sayısı ne kadar büyükse bir kâğıda o kadar çok arazi sığar ve harita o kadar az ayrıntı gösterebilir.

## Haritada uzaklıklar

@fig:scl-map, yürüyüşçüler için hazırlanmış bir haritanın bir bölümünü $1 : 25{,}000$ ölçeğiyle gösteriyor. Köyden göle giden patika haritada 6.4 cm uzunluğundadır.

::: figure fig:scl-map {fig=s9-scl-map width=1}
$1 : 25{,}000$ ölçekli bir haritanın bir bölümü: bir köy, bir göl ve aralarında düz bir patika. Patika haritada 6.4 cm uzunluğundadır. Altta bir çizgi ölçek 0, 250 m, 500 m, 1 km ve 1.5 km değerlerini gösterir.
:::

@prop:scl-lengths uyarınca gerçek patika $25{,}000 \times 6.4 = 160{,}000$ cm uzunluğundadır. Birimi değiştirin: $160{,}000$ cm, 1600 m eder, bu da 1.6 km'dir. Daha hızlı bir yol, haritadaki 1 cm'nin uzunluğunu kullanmaktır. 1 cm, $25{,}000$ cm'dir, bu da 250 m eder. Demek ki 6.4 cm, $6.4 \times 250 = 1600$ m'dir.

::: example ex:scl-road-map (Bir karayolu haritası)
$1 : 250{,}000$ ölçekli bir karayolu haritasında iki kasaba arasındaki uzaklık 9 cm'dir. Kasabalar arasındaki gerçek uzaklık kaçtır?

Haritadaki 1 cm, $250{,}000$ cm'dir, bu da 2500 m ya da 2.5 km eder. Demek ki 9 cm, $9 \times 2.5 = 22.5$ km'dir. Bu, düz çizgi üzerindeki uzaklıktır. Kıvrılan bir yol daha uzundur.
:::

::: example ex:scl-back-to-map (Araziden haritaya)
Bir gölün uzunluğu 1.2 km'dir. $1 : 20{,}000$ ölçekli bir haritada kaç cm uzunluğunda görünür?

1.2 km, $120{,}000$ cm'dir. Haritada $120{,}000 \div 20{,}000 = 6$ cm olur.
:::

## Çizgi ölçek

Çoğu harita ölçeği, üzerinde işaretler olan bir çizgi olarak da gösterir.

::: definition def:scl-bar (Çizgi ölçek) {lean="none: the name of a picture; the propositions of this chapter state the facts"}
Bir harita ya da planın üzerindeki, parçalarının gösterdiği gerçek uzunluklarla işaretlenmiş çizgiye **çizgi ölçek** denir.
:::

Çizgi ölçek, haritanın üzerine çizilmiş bir çift sayı doğrusudur. İşaretler gerçek uzunluklardır, çizginin parçalarının uzunlukları ise harita uzunluklarıdır. Kullanmak için haritadaki bir uzunluğu cetvelle ya da bir kâğıt şeritle ölçün ve onu ölçeğin boyunca yerleştirin. @fig:scl-bar bunun nasıl yapıldığını gösteriyor.

::: figure fig:scl-bar {fig=s9-scl-bar width=1}
$1 : 25{,}000$ ölçekli bir harita için çizgi ölçek. Çizginin her 2 cm'si 500 m eder. Patikanın uzunluğu olan 6.4 cm ile işaretlenmiş bir kâğıt şerit, 1.5 km işaretini geçerek 1.6 km'ye ulaşır.
:::

::: proposition prop:scl-bar-copy (Çizgi ölçek kopyadan etkilenmez)
Bir harita, bütün uzunlukları aynı sayıyla çarpılarak daha büyük ya da daha küçük kopyalanır. O zaman kopyadaki çizgi ölçek yine doğru gerçek uzunlukları verir, ama yazılı $1 : n$ ölçeği artık doğru sonuç vermez.
:::

::: proof
Kopya bütün uzunlukları $c$ ile çarpsın ve $c$, 0'dan büyük olsun. Haritada $d$ uzunluğunda olan bir patikanın kopyadaki uzunluğu $c \times d$ olur. Çizgi ölçek de haritada bir uzunluktur, bu yüzden uzunluğu $b$ olan bir parçası $c \times b$ olur. Patikanın çizgi ölçeğin parçasına oranı $c \times d : c \times b$'dir ve bu oran, @prop:eqr-same-mix uyarınca $d : b$ oranına denktir. Yani patika, çizgi ölçeğin daha önceki işaretlerini aynen kaplar ve çizgi ölçek aynı gerçek uzunluğu verir. Ama kopyada patikanın uzunluğu $c \times d$'dir ve $c$, 1 değilse $n \times (c \times d)$, $n \times d$'ye eşit olmaz. Yani yazılı ölçek yanlış bir uzunluk verir.
:::

@fig:scl-copy iki katı büyüklükte kopyalanmış bir haritayı gösteriyor.

::: figure fig:scl-copy {fig=s9-scl-copy width=1}
Bir harita ve iki katı büyüklükte bir kopyası. Kopyada patika iki kat uzundur, 3 cm yerine 6 cm, ama çizgi ölçek de iki kat uzundur. İkisinde de patika aynı işarete, 750 m'ye ulaşır.
:::

::: pitfall pit:scl-old-scale (Kopyalanmış haritanın ölçeği)
Leo, $1 : 25{,}000$ ölçekli bir haritayı iki katı büyüklükte kopyalar. Kopyada 4 cm'lik bir patika ölçer ve bunun $4 \times 250 = 1000$ m olduğunu söyler. Ama kopyada 1 cm yalnızca 125 m'dir ve kopyanın ölçeği $1 : 12{,}500$'dür. Patika 500 m'dir. Çizgi ölçek ona doğru cevabı söylerdi.
:::

::: check chk:scl-map
1. Bir haritanın ölçeği $1 : 50{,}000$'dir. Haritadaki 1 cm, arazide kaç metredir? Haritadaki 7 cm, kaç metre uzaklıktır?
2. İki tepe arasındaki uzaklık 3 km'dir. $1 : 25{,}000$ ölçekli bir haritada aralarındaki uzaklık kaç cm'dir?
3. Bir çizgi ölçekte 4 cm, 1 km olarak işaretlenmiştir. Ölçeği $1 : n$ oranı olarak yazın.
:::
