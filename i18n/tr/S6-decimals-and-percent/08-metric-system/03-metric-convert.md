---
title: Birimi değiştirin
source: content/S6-decimals-and-percent/08-metric-system/03-metric-convert.md
source_hash: "a1f425ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in boyu 1.32 m, 132 cm ya da 1320 mm'dir. Birimi değiştirdiğimizde uzunluk aynı kalır ama sayı değişir. Bu kısımda sayının nasıl değiştiğini ve nedenini öğreneceksiniz.

## Birim küçülünce sayı büyür

Metre uzundur, santimetre kısadır. Bu yüzden bir uzunluk için metreden daha çok santimetre gerekir. Bir metre 100 cm'dir, yani her metre 100 santimetre verir. İki metre $2 \times 100 = 200$ cm verir, 1.32 m ise $1.32 \times 100 = 132$ cm verir.

@fig:metric-ladder uzunluk birimlerini bir merdivenin basamakları olarak gösteriyor. Kilometre (km) en üsttedir: 1 km, 1000 m'dir. Bir basamak aşağı inmek, yani daha küçük bir birime geçmek için çarpın. Bir basamak yukarı çıkmak, yani daha büyük bir birime geçmek için bölün.

::: figure fig:metric-ladder {fig=s6-metric-ladder width=0.85}
km, m, cm ve mm birimlerinden oluşan bir merdiven. Bir basamak aşağı inerken önce 1000 ile, sonra 100 ile, sonra 10 ile çarpın. Bir basamak yukarı çıkarken aynı sayılara bölün.
:::

::: proposition prop:metric-change (Birimi değiştirin)
Bir ölçüyü 10, 100 ya da 1000 kat daha küçük bir birime çevirmek için sayıyı 10, 100 ya da 1000 ile çarpın. Onu 10, 100 ya da 1000 kat daha büyük bir birime çevirmek için sayıyı 10, 100 ya da 1000'e bölün.
:::

::: proof (Neden işe yarar)
Metreden santimetreye geçişi ele alalım. Her metre 100 cm'dir. Bu yüzden $n$ metrelik bir uzunluk, 100 cm'lik $n$ gruptur, yani $n \times 100$ cm'dir. Bu, $n$ bir ondalık gösterim olduğunda da doğrudur: 0.01 m, 1 cm'dir, yani metrenin her yüzde biri 1 cm verir. @fig:metric-move, 2.45 m'yi basamak tablosunda gösteriyor. 2 m, 200 cm verir; metrenin 4 tane onda biri 40 cm verir; metrenin 5 tane yüzde biri 5 cm verir. Böylece her rakam iki basamak sola kayar: 2.45 m, 245 cm'dir. Geri dönmek için, her santimetre $\frac{1}{100}$ m'dir, yani 245 cm, $245 \div 100 = 2.45$ m'dir. Diğer birimler de aynı biçimde işler.
:::

::: figure fig:metric-move {fig=s6-metric-move width=0.9}
Bir basamak tablosu. İlk satır 2.45 m'dir. İkinci satır 245 cm'dir. 100 ile çarptığımız için her rakam iki basamak sola kayar.
:::

Tabloda nokta yerinden oynamaz. Rakamlar kayar. Bu, Bölüm 2'deki 10, 100 ya da 1000 ile çarpma kuralıdır.

::: example ex:metric-km (Okula yürüyüş)
Canan okula 1.4 km yürüyor. Bu kaç metredir? Metre kilometreden küçüktür, bu yüzden çarparız: $1.4 \times 1000 = 1400$. Canan 1400 m yürür.
:::

::: example ex:metric-cm-to-m (Uzun atlama)
Eren 285 cm atlıyor. Uzunluğu metre cinsinden yazın. Metre santimetreden büyüktür, bu yüzden böleriz: $285 \div 100 = 2.85$. Eren 2.85 m atlar.
:::

::: example ex:metric-mm-to-cm (Bir vida)
Bir vida 35 mm uzunluğundadır. Santimetre cinsinden bu $35 \div 10 = 3.5$ cm'dir.
:::

## Yönü kontrol edin

Cevabı yazmadan önce tek bir soru sorun: “Yeni birim daha büyük mü, daha küçük mü?” Daha küçükse ondan daha çok gerekir, yani sayı büyümelidir. Daha büyükse ondan daha az gerekir, yani sayı küçülmelidir.

::: pitfall pit:metric-wrong-way (Çarpmak mı, bölmek mi?)
Kim 250 cm'yi metreye çeviriyor ve 25 000 m yazıyor. Bu 25 km'dir, uzun bir yolun uzunluğudur. 250 cm'lik bir kurdele o kadar uzun değildir. Kim çarptı, ama metre santimetreden büyüktür, bu yüzden bölmesi gerekir: $250 \div 100 = 2.5$ m. Bir tahmin bu hatayı bulur: 250 cm, 2 m'den biraz fazladır.
:::

::: pitfall pit:metric-two-steps (İki basamak aşağı)
Kilometreyi santimetreye çevirmek için iki basamak aşağı inin: önce 1000 ile, sonra 100 ile çarpın. Böylece 0.3 km, 300 m'dir ve bu $300 \times 100 = 30\,000$ cm eder. Yalnızca 100 ile çarpmayın.
:::

::: check chk:metric-convert
1. Santimetre cinsinden yazın: 3 m, 0.75 m, 4.2 m.
2. Metre cinsinden yazın: 600 cm, 2500 mm, 3.6 km.
3. Eren, 45 mm'nin 450 cm olduğunu söylüyor. Haklı mı? Merdiveni kullanarak açıklayın.
:::
