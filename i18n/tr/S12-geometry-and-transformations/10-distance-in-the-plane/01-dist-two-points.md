---
title: İki nokta arasındaki uzaklık
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/01-dist-two-points.md
source_hash: "73eede20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S10'da tek bir ızgara doğrusu üzerindeki iki nokta arasındaki uzaklığı bulmuştunuz (@prop:quad-distance). $(a, b)$ ve $(c, b)$ noktaları aynı yatay doğru üzerindedir ve aralarındaki uzaklık $|a - c|$'dir. $(a, b)$ ve $(a, d)$ noktaları aynı düşey doğru üzerindedir ve aralarındaki uzaklık $|b - d|$'dir. Şimdi iki nokta düzlemin herhangi bir yerinde olabilir.

## Izgara üzerinde bir dik üçgen

$A(x_1, y_1)$ ve $B(x_2, y_2)$ noktalarını alın. Harflerin altındaki küçük 1 ve 2 sayıları, koordinatın hangi noktaya ait olduğunu söyler. $A$'dan yatay doğru boyunca, $B$'nin altına ya da üstüne gelene kadar gidin. @fig:dist-legs içindeki gibi $C(x_2, y_1)$ köşesinde durursunuz.

::: figure fig:dist-legs {fig=s12-dist-legs width=0.55}
$A(x_1, y_1)$ ve $B(x_2, y_2)$ noktaları ve $C(x_2, y_1)$ köşesi. $AC$ dik kenarı yataydır, $CB$ dik kenarı düşeydir, bu yüzden $C$'deki açı bir dik açıdır.
:::

$AC$ doğru parçası yatay, $CB$ doğru parçası düşeydir. Bu yüzden $ACB$ üçgeninin $C$'de bir dik açısı vardır ve $AB$ onun hipotenüsüdür. @prop:quad-distance gereğince dik kenarlar şunlardır:
$$
AC = |x_2 - x_1|, \qquad CB = |y_2 - y_1| .
$$
Pisagor bağıntısı $AB^2 = AC^2 + CB^2$ eşitliğini verir. Bir sayının karesi ile mutlak değerinin karesi aynıdır, bu yüzden mutlak değer çizgilerini kaldırabiliriz.

::: theorem thm:dist-formula (Uzaklık formülü)
$A(x_1, y_1)$ ve $B(x_2, y_2)$ noktaları arasındaki uzaklık şudur:
$$
AB = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} .
$$
:::

::: proof
$x_1 = x_2$ ya da $y_1 = y_2$ ise iki nokta aynı ızgara doğrusu üzerindedir. O zaman iki karenin biri 0 olur ve formül, @prop:quad-distance içindeki gibi $|y_2 - y_1|$ ya da $|x_2 - x_1|$ verir.

Diğer durumda $C(x_2, y_1)$ köşesi hem $A$'dan hem $B$'den farklıdır. $AC$ doğru parçası $y = y_1$ yatay doğrusu üzerinde, $CB$ doğru parçası $x = x_2$ düşey doğrusu üzerindedir. Bu doğrular birbirine diktir, bu yüzden $ACB$ üçgeninin $C$'de bir dik açısı vardır. @prop:quad-distance gereğince $AC = |x_2 - x_1|$ ve $CB = |y_2 - y_1|$'dir. @thm:pyth-theorem gereğince
$$
AB^2 = |x_2 - x_1|^2 + |y_2 - y_1|^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2 .
$$
$AB$ uzunluğu pozitiftir, bu yüzden bu sayının pozitif kareköküdür.
:::

Bu formüle **uzaklık formülü** denir. Sözle: birinci koordinatları çıkarın, ikinci koordinatları çıkarın, iki farkın karesini alın, toplayın ve karekökünü alın. Noktaların sırası önemli değildir. Örneğin $(x_1 - x_2)^2 = (x_2 - x_1)^2$ olur, çünkü bir sayının ve ters işaretlisinin kareleri aynıdır.

::: example ex:dist-first (İlk uzaklıklar)
Noktalar arasındaki uzaklığı bulun.

1. $O(0, 0)$ ve $P(3, 4)$
2. $A(-4, -3)$ ve $B(1, 9)$
3. $K(2, -1)$ ve $L(4, 2)$

Çözüm.

1. $OP = \sqrt{(3 - 0)^2 + (4 - 0)^2} = \sqrt{9 + 16} = \sqrt{25} = 5$. Bu, S10'daki sorunun cevabıdır: $(3, 4)$ noktası orijine 5 birim uzaklıktadır.
2. Farklar $1 - (-4) = 5$ ve $9 - (-3) = 12$'dir. Böylece $AB = \sqrt{25 + 144} = \sqrt{169} = 13$ olur. @fig:dist-example dik üçgeni gösteriyor.
3. Farklar $4 - 2 = 2$ ve $2 - (-1) = 3$'tür. Böylece $KL = \sqrt{4 + 9} = \sqrt{13} \approx 3.61$ olur. Tam cevap, kesir olmayan bir sayı olan $\sqrt{13}$'tür.
:::

::: figure fig:dist-example {fig=s12-dist-example width=0.5}
$A(-4, -3)$ ve $B(1, 9)$ noktaları ve $C(1, -3)$ köşesi. Dik kenarlar 5 ve 12, hipotenüs 13'tür.
:::

Artık bölümün sorusunun bir cevabı var. $H(-3, 1)$ ve $S(9, 6)$ için farklar $9 - (-3) = 12$ ve $6 - 1 = 5$'tir. Böylece $HS = \sqrt{144 + 25} = \sqrt{169} = 13$ olur ve tekne 13 km gider.

::: pitfall pit:dist-signs (Negatif bir farkın karesi)
Bir öğrenci $(-2, 5)$ ve $(3, -7)$ noktaları arasındaki uzaklığı bulurken $(3 - 2)^2 + (-7 - 5)^2$ yazıyor. Birinci fark yanlıştır: $3 - (-2) = 5$ olur, 1 değil. Çıkarmadan önce her negatif koordinatı parantez içine alın. İkinci fark $-12$'dir ve karesi $(-12)^2 = 144$'tür, $-144$ değil. Bir farkın karesi hiçbir zaman negatif olmaz. Doğru cevap $\sqrt{25 + 144} = 13$'tür.
:::

## Orijine olan uzaklık

Noktalardan biri $O(0, 0)$ orijini olduğunda formül kısalır. @fig:dist-origin, $P(x, y)$ noktasını ve $x$ ekseni üzerindeki $F(x, 0)$ dikme ayağınü gösteriyor.

::: figure fig:dist-origin {fig=s12-dist-origin width=0.45}
$P(x, y)$ noktası, $O$ orijini ve $F(x, 0)$ dikme ayağı. $OFP$ dik üçgeninin dik kenarları $|x|$ ve $|y|$'dir, bu yüzden $OP = \sqrt{x^2 + y^2}$ olur.
:::

::: proposition prop:dist-origin (Orijine olan uzaklık)
$O(0, 0)$ orijininden $P(x, y)$ noktasına olan uzaklık şudur:
$$
OP = \sqrt{x^2 + y^2} .
$$
:::

::: proof
@thm:dist-formula içinde $A = O$ ve $B = P$ alın: $OP = \sqrt{(x - 0)^2 + (y - 0)^2} = \sqrt{x^2 + y^2}$.
:::

Örneğin $(-5, 12)$ noktasının orijine uzaklığı $\sqrt{25 + 144} = 13$'tür. $(1, 1)$ noktasının uzaklığı ise $\sqrt{2}$'dir: Bölüm 8'deki, kenarı 1 olan karenin köşegeni.

::: check chk:dist-two-points
1. $(1, 2)$ ve $(9, 17)$ arasındaki uzaklığı bulun.
2. $(-3, 4)$ ve $(2, -8)$ arasındaki uzaklığı bulun.
3. Orijinden $(-6, -8)$ noktasına ve $(2, 3)$ noktasına olan uzaklığı bulun. Tam cevapları verin.
4. Bir öğrenci $(0, 0)$ ve $(2, 2)$ arasındaki uzaklığın 4 olduğunu söylüyor. Hatayı açıklayın.
:::
