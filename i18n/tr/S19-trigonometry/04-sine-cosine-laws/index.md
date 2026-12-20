---
title: "Sinüs teoremi ve kosinüs teoremi"
source: content/S19-trigonometry/04-sine-cosine-laws/index.md
source_hash: "38839c42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$ ve $B$ noktaları bir gölün kıyısında duruyor (@fig:law-opening). Aralarındaki uzaklık nedir? Suyun üzerinden ölçemezsiniz. Ama karada bir $C$ noktasına yürüyebilir, $CA$ ve $CB$ uzaklıklarını ölçebilir ve $C$ köşesindeki açıyı ölçebilirsiniz. S16'daki KAK eşlik kuralına göre bu üç sayı $ABC$ üçgenini belirler. Dolayısıyla $AB$ uzunluğunu da belirler. Sorun, bu uzunluğun nasıl hesaplanacağıdır.

::: figure fig:law-opening {fig=s19-law-opening width=0.6}
$A$ ile $B$ arasında bir göl. Karada $a = CB$, $b = CA$ ve $C$ açısını ölçebiliriz ama suyun karşısındaki $AB$ uzaklığını ölçemeyiz.
:::

$ABC$ üçgeninde dik açı yoktur, bu yüzden Bölüm 1 ve 3'teki yöntemler hemen uygulanamaz. Bu bölüm, her üçgende geçerli olan iki teorem verir. Sinüs teoremi her kenarı karşısındaki açının sinüsüyle bağlar. Kosinüs teoremi, bir düzeltme terimi eklenmiş Pisagor bağıntısıdır. İkisi birlikte, S16'daki eşlik kurallarının belirlediği her üçgeni çözer.

::: note {for=teachers}
Kısım 1 sinüsü, kosinüsü ve tanjantı, açının ikinci kenarı üzerinde bir nokta alarak $0^\circ$ ile $180^\circ$ arasındaki açılara genişletir. Bölüm 5 bunları birim çemberle bütün açılara yeniden genişletir ve iki tanım birbiriyle uyuşur. Kısım 2, $\frac12 ab \sin C$ alan formülünü ve sinüs teoremini, çevrel çemberin $2R$ çapını kullanarak ispatlar. Kısım 3 kosinüs teoremini koordinatlarla ispatlar. Kısım 4 üçgenleri eşlik kurallarının dört durumunda çözer ve iki kenar ile bunlardan birinin karşısındaki açının verildiği, iki üçgen verebilen durumu ele alır. Öğrencilerden hesaplamadan önce bu durumu pergelle çizmelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir geniş açının sinüsünü, kosinüsünü ve tanjantını bulmak ve $\sin(180^\circ - \theta) = \sin \theta$ ile $\cos(180^\circ - \theta) = -\cos \theta$ eşitliklerini kullanmak;
2. iki kenarı ve aralarındaki açısı verilen bir üçgenin alanını bulmak;
3. sinüs teoremini ve kosinüs teoremini ifade etmek ve ispatlamak;
4. bir üçgeni üç elemanından çözmek için doğru teoremi seçmek;
5. iki kenarı ve bunlardan birinin karşısındaki açısı verilen kaç üçgen olduğuna karar vermek.

## Başlamadan önce

Bölüm 1'den üç oranı (@def:rtt-trig) ve $\sin^2 A + \cos^2 A = 1$ özdeşliğini (@prop:rtt-basic) bilmeniz gerekir. Bölüm 2'den özel açıların tam değerlerini (@prop:spa-values) bilmeniz gerekir. S16'dan eşlik kurallarını (@thm:cgr-sss, @thm:cgr-asa), üçgenin alanını (@thm:ara-triangle), uzaklık formülünü (@cor:pyt-distance), çevrel çemberi (@def:ctr-circumcentre) ve bir çemberdeki açılarla ilgili teoremleri (@thm:cir-inscribed, @cor:cir-semicircle, @thm:cir-cyclic) bilmeniz gerekir.
