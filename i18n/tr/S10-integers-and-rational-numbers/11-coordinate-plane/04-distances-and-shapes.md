---
title: Uzaklıklar ve şekiller
source: content/S10-integers-and-rational-numbers/11-coordinate-plane/04-distances-and-shapes.md
source_hash: "c34e382f"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Kasaba haritasında park $(-3, 2)$ noktasında, okul ise $(3, 2)$ noktasındadır. İkisi de belediye binasının 2 tabela kuzeyinde, doğudan batıya uzanan aynı cadde üzerindedir. Bu cadde boyunca parktan okula yürüyüş ne kadar uzundur? Park, kuzeyden güneye uzanan yolun 3 tabela batısında, okul ise 3 tabela doğusundadır. Dolayısıyla yürüyüş $3 + 3 = 6$ tabela, yani 600 metredir. Bölüm 4, sayı doğrusunda böyle bir uzaklık için bir kural vermişti: $a$ ve $c$ sayıları için [[distance-between-numbers|iki sayı arasındaki uzaklık]] $|a - c|$'dir. Aynı kural, düzlemde yatay ya da düşey bir doğru boyunca da işe yarar.

::: proposition prop:quad-distance (Izgara çizgisi boyunca uzaklık)
1. İkinci koordinatları aynı olan $(a, b)$ ve $(c, b)$ noktaları aynı yatay doğru üzerindedir. Aralarındaki uzaklık $|a - c|$'dir.
2. Birinci koordinatları aynı olan $(a, b)$ ve $(a, d)$ noktaları aynı düşey doğru üzerindedir. Aralarındaki uzaklık $|b - d|$'dir.
:::

::: proof
İki noktadan geçen yatay doğru $b$ yüksekliğindedir. Bu doğruyu $b$ birim aşağı, $b$ negatifse yukarı öteleyin; böylece $x$ ekseniyle çakışır. İki nokta, $x$ ekseni üzerindeki $a$ ve $c$ sayılarına taşınır ve aralarındaki uzaklık değişmez. Bir sayı doğrusu olan $x$ ekseninde, $a$ ile $c$ arasındaki uzaklık Bölüm 4'e göre $|a - c|$'dir. Düşey doğruyu da aynı biçimde $y$ eksenine öteleyin. Noktalar $b$ ve $d$'ye gider, bu yüzden uzaklık $|b - d|$'dir.
:::

İki noktanın sırası önemli değildir, çünkü $|a - c| = |c - a|$'dır. Mutlak değer, ilk nokta ikincinin sağında olduğunda da uzaklığı pozitif yapar.

::: example ex:quad-distance (Izgara çizgileri boyunca uzaklıklar)
1. $(-3, 2)$ noktasından $(3, 2)$ noktasına: ikinci koordinatlar eşittir, bu yüzden uzaklık $|-3 - 3| = |-6| = 6$'dır.
2. $(4, -5)$ noktasından $(4, 1)$ noktasına: birinci koordinatlar eşittir, bu yüzden uzaklık $|-5 - 1| = |-6| = 6$'dır.
3. $(-7, 0)$ noktasından $(-2, 0)$ noktasına: uzaklık $|-7 - (-2)| = |-5| = 5$'tir.
4. $(1.5, -2)$ noktasından $(1.5, -4.5)$ noktasına: uzaklık $|-2 - (-4.5)| = |2.5| = 2.5$'tir.
:::

::: example ex:quad-distance-non (Örnek olmayan bir durum)
Eren, $(-3, 2)$ ile $(3, 2)$ arasındaki uzaklığı $3 - 3 = 0$ olarak buluyor. $-3$'ün eksi işaretini atlıyor. Uzaklığın 0 olması, iki noktanın aynı nokta olduğu anlamına gelirdi. Oysa bu noktalar $y$ ekseninin zıt taraflarındadır. Birinci koordinatların farkı $-3 - 3 = -6$'dır ve uzaklık bunun mutlak değeri olan 6'dır.
:::

Bu kural yalnızca aynı yatay doğru ya da aynı düşey doğru üzerindeki iki nokta içindir. $(0, 0)$ ve $(3, 4)$ noktaları aynı yatay ya da düşey doğru üzerinde değildir ve aralarındaki uzaklık $|0 - 3|$ ya da $|0 - 4|$ değildir. Aralarındaki uzaklık 5'tir ama bunun kuralı S12'de Pisagor bağıntısıyla birlikte gelir.

## Düzlemde dikdörtgenler

Kenarları ızgara çizgileri üzerinde olan bir dikdörtgenin köşeleri $(-3, -2)$, $(4, -2)$, $(4, 1)$ ve $(-3, 1)$ gibi dört noktadadır. @fig:quad-rectangle bu dikdörtgeni gösteriyor. Kenarları bir bölgeden başka bir bölgeye geçer ama uzaklık kuralı yine de bunların uzunluklarını verir.

::: figure fig:quad-rectangle {fig=s10-quad-rectangle width=0.7}
Köşeleri $(-3, -2)$, $(4, -2)$, $(4, 1)$ ve $(-3, 1)$ olan dikdörtgen. Alt kenarın uzunluğu $|-3 - 4| = 7$ ve sağ kenarın uzunluğu $|-2 - 1| = 3$'tür.
:::

::: example ex:quad-method-rectangle (Alanı ve çevreyi adım adım bulma)
Köşeleri $(-3, -2)$, $(4, -2)$, $(4, 1)$ ve $(-3, 1)$ olan dikdörtgenin alanını ve çevresini bulun.

Adım 1. $(-3, -2)$ noktasından $(4, -2)$ noktasına uzanan alt kenarı alın. İkinci koordinatlar eşittir, bu yüzden kenar yataydır. Uzunluğu $|-3 - 4| = 7$ birimdir.

Adım 2. $(4, -2)$ noktasından $(4, 1)$ noktasına uzanan sağ kenarı alın. Birinci koordinatlar eşittir, bu yüzden kenar düşeydir. Uzunluğu $|-2 - 1| = 3$ birimdir.

Adım 3. Alan $7 \times 3 = 21$ birim karedir. Sayarak kontrol edin: dikdörtgen, 7 sütun ve 3 satır birim kareyi kaplar.

Adım 4. Çevre $2 \times (7 + 3) = 20$ birimdir.
:::

## Sıfırın altına inen grafikler

Düzlem, bir ölçünün nasıl değiştiğini de gösterir. Bir hava istasyonu bir kış günü sıcaklığı her 3 saatte bir ölçüyor. Gece yarısı olan 0. saatte sıcaklık $-4$ °C'dir. 3. saatte $-6$ °C, 6. saatte $-5$ °C ve 9. saatte $-1$ °C'dir. 12. saatte 3 °C, 15. saatte 4 °C, 18. saatte 1 °C ve 21. saatte $-2$ °C'dir. Her ölçüm bir nokta verir: zaman yatay eksende, sıcaklık düşey eksendedir. Böylece ilk nokta $(0, -4)$, ikinci nokta $(3, -6)$ olur. @fig:quad-temperature, doğru parçalarıyla birleştirilmiş sekiz noktayı gösteriyor.

::: figure fig:quad-temperature {fig=s10-quad-temperature width=0.85}
Bir kış gününde her 3 saatte bir ölçülen sıcaklık. Saat cinsinden zaman yatay eksende, °C cinsinden sıcaklık düşey eksendedir. Zaman ekseninin altındaki noktalar, sıcaklığın 0'ın altında olduğu zamanlardır.
:::

Grafik yalnızca I. ve IV. bölgelerle eksenleri kullanır, çünkü zaman hiçbir zaman negatif değildir. En alttaki $(3, -6)$ noktası en soğuk ölçümü gösterir. 9. ve 12. saatler arasında çizgi zaman eksenini keser: sıcaklık yükselirken 0'ı geçer. 3. saat ile 15. saat arasındaki sıcaklık artışı $4 - (-6) = 10$ derecedir.

::: pitfall pit:quad-scale (Her eksenin ölçeğini okuyun)
Sıcaklık grafiğinde yatayda bir birim 3 saat, düşeyde bir birim 1 derecedir. Bir grafiğin iki ekseninin ölçekleri farklı olabilir. Bir noktayı okumadan önce her zaman eksenlerdeki sayıları okuyun. İlk üç kısımda kullanılan düzlemde her iki eksende de birim aynıdır. Böylece yatay ve düşey uzaklıklar karşılaştırılabilir.
:::

::: check chk:quad-distances-and-shapes
1. $(-6, 3)$ ile $(2, 3)$ arasındaki ve $(-1, -8)$ ile $(-1, -2)$ arasındaki uzaklıkları bulun.
2. Bir dikdörtgenin köşeleri $(-2, -1)$, $(3, -1)$, $(3, 4)$ ve $(-2, 4)$ noktalarıdır. Alanını ve çevresini bulun.
3. Sıcaklık grafiğinde, ölçüm yapılan hangi saatlerde sıcaklık 0'ın altındaydı?
4. Bu kısmın kuralı $(1, 1)$ ile $(2, 3)$ arasındaki uzaklığı verebilir mi? Nedenini söyleyin.
:::
