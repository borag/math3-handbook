---
title: "En yüksek ve en alçak: en büyük ve en küçük değer problemleri"
source: content/S15-polynomials-and-quadratic-equations/10-max-min/index.md
source_hash: "8f503d23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çiftçinin 40 m çiti var. Keçileri için bir ahırın duvarı boyunca dikdörtgen biçiminde bir ağıl yapmak istiyor. Duvar ağılın bir kenarını oluşturur, çit de diğer üç kenarı oluşturur (@fig:mm-opening). Hangi biçim keçilere en çok yer verir?

::: figure fig:mm-opening {fig=s15-mm-opening width=0.8}
Uzun bir duvara dayalı dikdörtgen biçiminde bir ağıl. 40 m'lik çit, genişliği $x$ olan iki kenarı ve uzunluğu $40 - 2x$ olan bir kenarı oluşturur.
:::

Duvara dik olan iki kenarın genişliği $x$ metre olsun. O zaman duvara paralel kenarın uzunluğu $40 - 2x$ metredir ve alan $x(40 - 2x)$ metrekaredir. Birkaç deneme:

| genişlik $x$ (m) | 5 | 8 | 10 | 12 | 15 |
|---|---|---|---|---|---|
| uzunluk $40 - 2x$ (m) | 30 | 24 | 20 | 16 | 10 |
| alan (m$^2$) | 150 | 192 | 200 | 192 | 150 |

Alan artar, sonra yine azalır ve tablo $x = 10$ değerine göre simetriktir. En iyi genişlik 10 m gibi görünüyor. Ama bir tablo, 9.9 m ya da 10.3 m gibi başka hiçbir genişliğin daha fazla alan vermediğini gösteremez. Bu bölümde böyle cevapları ispatlıyoruz. Alan, $x$'in ikinci dereceden bir fonksiyonudur ve en büyük değeri parabolünün tepe noktasındadır.

::: note {for=teachers}
Kısım 1, bir fonksiyonun en büyük ve en küçük değerini tanımlar ve bunları her ikinci dereceden fonksiyon için tepe noktası biçiminden bulur. Kısım 2, 3 ve 4, bunu çitlere ve alanlara, atılan bir topa ve en iyi fiyata uygular. Kısım 5, $x$'i bir aralıkla sınırlar; burada tepe noktası izin verilen değerlerin dışında kalabilir. Her problem aynı üç adımı izler: değişkeni ve izin verilen değerlerini seçin, niceliği ikinci dereceden bir fonksiyon olarak yazın ve cevabı tepe noktasından okuyun. Öğrenciler soru değeri sorduğunda en büyük değerin yerini, yeri sorduğunda ise değeri verebilir. Her cevapta ikisini de isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. ikinci dereceden bir fonksiyonun en büyük ya da en küçük değerini ve bu değerin elde edildiği $x$ değerini bulmak;
2. çevresi verilen dikdörtgenler arasında en büyük alanın karede olduğunu ve iki pozitif sayının aritmetik ortalamasının, çarpımlarının kareköküne eşit ya da ondan büyük olduğunu ispatlamak;
3. atılan bir topun en yüksek noktasını ve havada kalma süresini bulmak;
4. satışlar fiyata bağlı olduğunda en iyi fiyatı bulmak;
5. ikinci dereceden bir fonksiyonun bir aralıkta en büyük ve en küçük değerini bulmak.

## Başlamadan önce

Bölüm 7'den tam kareye tamamlanmış $a(x - h)^2 + k$ biçimine ve bir karenin en küçük değerine (@prop:cs-least) ihtiyacınız var. Bölüm 8'den kök formülüne ihtiyacınız var. Bölüm 9'dan bir parabolün $\left(-\frac{b}{2a}, -\frac{D}{4a}\right)$ tepe noktasına (@thm:par-vertex) ve köklerin tam ortasından geçen eksene (@prop:par-factored-axis) ihtiyacınız var.
