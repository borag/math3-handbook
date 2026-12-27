---
title: Uzunluklardan şekiller
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/04-dist-shapes.md
source_hash: "338a27e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzaklık formülüyle bir şeklin köşelerinin koordinatlarından her kenarını bulabilirsiniz. Sonra önceki bölümlerin teoremleri size şeklin türünü söyler. Çoğu zaman kökler gerekmez: uzunlukların kareleri yeter.

## Açıölçersiz dik açı

Pisagor bağıntısının karşıtı (@thm:pyth-converse) gereğince $AB^2 + BC^2 = AC^2$ olan bir üçgenin $B$ köşesinde bir dik açı vardır. Kenarların kareleri doğrudan uzaklık formülünden gelir, kök almak gerekmez.

::: example ex:dist-right-test (Dik açı var mı?)
Köşeleri $A(-1, 0)$, $B(3, 2)$ ve $C(1, 6)$ olan üçgenin bir dik açısı olduğunu ve üçgenin ikizkenar olduğunu gösterin. Alanını bulun.

Çözüm. Üç kenarın karesini bulun.
$$
AB^2 = 4^2 + 2^2 = 20, \qquad BC^2 = (-2)^2 + 4^2 = 20, \qquad AC^2 = 2^2 + 6^2 = 40 .
$$
$20 + 20 = 40$ olduğundan, @thm:pyth-converse gereği $AC$'nin karşısındaki açı bir dik açıdır. Bu açı $B$ köşesindeki açıdır. $AB^2 = BC^2$ olduğundan @thm:sqr-one-root gereği $AB$ ve $BC$ kenarları eşittir, yani üçgen ikizkenardır. $AB$ ve $BC$ dik kenarları birbirine diktir, bu yüzden alan $\frac{1}{2} \cdot AB \cdot BC = \frac{1}{2} \cdot 20 = 10$ olur. @fig:dist-right-test üçgeni gösteriyor.
:::

::: figure fig:dist-right-test {fig=s12-dist-right-test width=0.4}
$A(-1, 0)$, $B(3, 2)$, $C(1, 6)$ üçgeni. Kenarların kareleri 20, 20 ve 40'tır, bu yüzden $B$ köşesindeki açı dik açıdır ve $AB = BC$'dir.
:::

Örnekte $AB \cdot BC$ çarpımı $\sqrt{20} \cdot \sqrt{20} = 20$ idi. Bunu üçgenin çevresine çizilen bir dikdörtgenle kontrol edebilirsiniz. $(-1, 0)$ noktasından $(3, 6)$ noktasına uzanan dikdörtgenin alanı 24'tür ve $ABC$'nin dışında kalan üç dik üçgenin alanları 4, 4 ve 6'dır. Böylece $ABC$'nin alanı $24 - 14 = 10$ olur.

## Eşit uzaklıktaki noktalar

Bölüm 5'teki @thm:cng-equidistant gereğince $A$ ve $B$ noktalarına eşit uzaklıktaki noktalar, $AB$ doğru parçasının orta dikmesinin noktalarıdır. Koordinatlarla bu tür noktaları bir denklemle bulabilirsiniz.

::: example ex:dist-equal (Eksen üzerinde bir nokta)
$x$ ekseni üzerinde, $A(1, 3)$ ve $B(5, 1)$ noktalarına eşit uzaklıktaki $P$ noktasını bulun.

Çözüm. $P(x, 0)$ yazın. İki uzunluk da pozitif olduğundan $PA = PB$ koşulu $PA^2 = PB^2$ ile aynıdır. Yani
$$
(x - 1)^2 + 3^2 = (x - 5)^2 + 1^2 .
$$
Parantezleri açın: $x^2 - 2x + 1 + 9 = x^2 - 10x + 25 + 1$. İki taraftaki $x^2$ terimleri sadeleşir ve $8x = 16$ olur. Yani $x = 2$ ve $P = (2, 0)$. Kontrol edin: $PA^2 = 1 + 9 = 10$ ve $PB^2 = 9 + 1 = 10$.
:::

Böyle bir denklemde $x^2$ terimleri her zaman sadeleşir. İki noktaya eşit uzaklıktaki noktaların bir doğru oluşturmasının nedeni budur.

## Paralelkenarın dördüncü köşesi

Bir paralelkenarda köşegenler birbirini ortalar (@thm:cng-parallelogram). Yani iki köşegenin orta noktası aynıdır. Orta nokta formülüyle bu bilgi dördüncü köşeyi verir.

::: example ex:dist-parallelogram (Dördüncü köşe)
$A(-2, -1)$, $B(3, 0)$ ve $D(0, 3)$ noktaları bir $ABCD$ paralelkenarının üç köşesidir. $C$ köşesini bulun.

Çözüm. $BD$ köşegeninin orta noktası $M\left(\frac{3 + 0}{2}, \frac{0 + 3}{2}\right) = M(1.5, 1.5)$'tir. $AC$ köşegeninin orta noktası da aynı olmalıdır. Bu yüzden $C$, @ex:dist-other-end ve @fig:dist-parallelogram içindeki gibi, $A$'dan başlayıp $M$'den geçen doğru parçasının öbür ucudur:
$$
C = (2 \cdot 1.5 - (-2), \ 2 \cdot 1.5 - (-1)) = (5, 4) .
$$
Cevabı kontrol edin. $A$'dan $B$'ye 5 sağa ve 1 yukarı gidersiniz. $D$'den $C$'ye de 5 sağa ve 1 yukarı gidersiniz. Yani $DC$, $AB$'nin ötelenmiş hâlidir ve iki kenar eşit ve paraleldir. @prop:cng-para-test gereği $ABCD$ bir paralelkenardır. Uzunluklar da bunu doğrular: $AB^2 = DC^2 = 26$ ve $AD^2 = BC^2 = 4 + 16 = 20$.
:::

::: figure fig:dist-parallelogram {fig=s12-dist-parallelogram width=0.5}
Köşeleri $A(-2, -1)$, $B(3, 0)$, $C(5, 4)$ ve $D(0, 3)$ olan paralelkenar. $AC$ ve $BD$ köşegenlerinin orta noktası aynıdır: $M(1.5, 1.5)$.
:::

Harflerin sırası önemlidir. Üç köşe $A$, $B$ ve $C$ ise ve $B$ ortadaysa eksik köşe $B$'nin karşısındadır ve $AC$'nin orta noktasını kullanırsınız.

::: check chk:dist-shapes
1. Köşeleri $(0, 0)$, $(4, 1)$ ve $(3, 5)$ olan üçgenin bir dik açısı var mı? Kenarların karelerini kullanın.
2. Köşeleri $(1, 1)$, $(7, 1)$ ve $(4, 5)$ olan üçgenin ikizkenar olduğunu gösterin.
3. $P(1, 1)$, $Q(4, 2)$ ve $S(2, 5)$ noktaları bir $PQRS$ paralelkenarının üç köşesidir. $R$'yi bulun.
:::
