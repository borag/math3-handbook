---
title: "Hangi konik?"
source: content/S24-precalculus/04-conic-sections/05-con-general.md
source_hash: "75683db1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün denklemleri, paydalar kaldırılarak yazıldığında hep şu biçimdedir:
$$ Ax^2 + Cy^2 + Dx + Ey + F = 0 $$
Burada $A$, $C$, $D$, $E$ ve $F$ sayılardır ve $A$ ile $C$ birlikte 0 değildir. Merkezi $(h, k)$ noktasında olan bir çember, elips ya da hiperbol, ya da tepe noktası orada olan bir parabol, kareler açıldığında böyle bir denklem verir. Bu kısım ters yönde ilerler: denklem verildiğinde eğriyi bulur.

## Tam kareye tamamlama

Yöntem S15'teki yöntemdir ve iki kez kullanılır. $x$ içeren terimleri ve $y$ içeren terimleri gruplayın, her birinde [[completing-the-square|tam kareye tamamlayın]].

::: example ex:con-general-ellipse (Kılık değiştirmiş bir elips)
$4x^2 + 9y^2 - 16x + 18y - 11 = 0$ eğrisini bulun. Terimleri gruplayın ve baştaki sayıları dışarı alın:
$$ 4\left(x^2 - 4x\right) + 9\left(y^2 + 2y\right) = 11. $$
Parantezlerin içinde kareleri tamamlayın: $x^2 - 4x = (x - 2)^2 - 4$ ve $y^2 + 2y = (y + 1)^2 - 1$. O zaman şu eşitlik bulunur:
$$ 4(x - 2)^2 - 16 + 9(y + 1)^2 - 9 = 11, \quad\text{yani}\quad 4(x - 2)^2 + 9(y + 1)^2 = 36. $$
36'ya bölün: $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$. Bu, yarı eksenleri 3 ve 2 olan ve merkezi $(2, -1)$ olacak biçimde ötelenmiş $\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsidir; özellikleri @ex:con-ellipse-read örneğindeki gibi okunur. Tepe noktaları $(2 \pm 3, -1)$, yani $(-1, -1)$ ve $(5, -1)$'dir. $c = \sqrt{9 - 4} = \sqrt{5}$ olduğundan odakları $\left(2 \pm \sqrt{5}, -1\right)$ noktalarıdır.
:::

::: example ex:con-general-hyperbola (Kılık değiştirmiş bir hiperbol)
$x^2 - 4y^2 - 2x - 8y - 7 = 0$ eğrisini bulun. Gruplayın: $\left(x^2 - 2x\right) - 4\left(y^2 + 2y\right) = 7$. Kareleri tamamlayın:
$$ (x - 1)^2 - 1 - 4(y + 1)^2 + 4 = 7, \quad\text{yani}\quad (x - 1)^2 - 4(y + 1)^2 = 4. $$
4'e bölün: $\frac{(x - 1)^2}{4} - (y + 1)^2 = 1$. Bu, merkezi $(1, -1)$ olan, $a = 2$ ve $b = 1$ olan bir hiperboldür. Sola ve sağa açılır, tepe noktaları $(-1, -1)$ ve $(3, -1)$'tür. $c = \sqrt{5}$ olduğundan odakları $\left(1 \pm \sqrt{5}, -1\right)$ noktalarıdır. Asimptotları, ötelenmiş $y + 1 = \pm\frac{1}{2}(x - 1)$ doğrularıdır.
:::

@fig:con-general her iki eğriyi gösteriyor. Yalnızca bir kare olursa sonuç bir parabol olur.

::: figure fig:con-general {fig=s24-con-general width=0.9}
(a) @ex:con-general-ellipse örneğindeki $4x^2 + 9y^2 - 16x + 18y - 11 = 0$ elipsi, merkezi $(2, -1)$. (b) @ex:con-general-hyperbola örneğindeki $x^2 - 4y^2 - 2x - 8y - 7 = 0$ hiperbolü, merkezi $(1, -1)$, tepe noktaları ve asimptotlarıyla.
:::

::: example ex:con-general-parabola (Kılık değiştirmiş bir parabol)
$y^2 - 4y - 8x + 28 = 0$ eğrisini bulun. $x^2$ yok, bu yüzden yalnızca $y$ için kareyi tamamlayın: $(y - 2)^2 - 4 = 8x - 28$, yani $(y - 2)^2 = 8(x - 3)$. Bu, $y^2 = 8x$ parabolünün 3 birim sağa ve 2 birim yukarı ötelenmiş hâlidir. Tepe noktası $(3, 2)$'dir, sağa açılır ve ekseni $y = 2$ doğrusudur. $4f = 8$ alınırsa @ex:con-parabola-family örneği gereğince odağı $(3 + 2, 2) = (5, 2)$ noktasıdır.
:::

## İşaret testi

Üç örnekte de eğrinin türü, hiçbir işlem yapmadan, $A$ ve $C$'nin işaretlerinden okunabilirdi.

::: proposition prop:con-sign-test (İşaret testi)
$A$ ve $C$ birlikte 0 olmasın. $Ax^2 + Cy^2 + Dx + Ey + F = 0$ eğrisi

1. $AC > 0$ ise bir elips, bir çember, tek bir nokta ya da boş kümedir;
2. $AC < 0$ ise bir hiperbol ya da kesişen iki doğrudur;
3. $AC = 0$ ise bir parabol, paralel iki doğru, tek bir doğru ya da boş kümedir.
:::

::: proof
$A \ne 0$ ve $C \ne 0$ ise iki kareyi de tamamlayın:
$$ A(x - h)^2 + C(y - k)^2 = G, \qquad h = -\frac{D}{2A},\quad k = -\frac{E}{2C}, $$
burada $G$ bir sayıdır. $AC > 0$ ise gerekirse $-1$ ile çarpın ki $A$ ve $C$ pozitif olsun. $G > 0$ için $G$'ye bölmek bir elips verir, $A = C$ olduğunda bu bir çemberdir. $G = 0$ için tek nokta $(h, k)$'dir, $G < 0$ için hiç nokta yoktur. $AC < 0$ ise, örneğin $A > 0 > C$ ise, denklem $A(x - h)^2 - |C|(y - k)^2 = G$ olur. $G \ne 0$ için $G$'ye bölmek bir hiperbol verir: $G > 0$ ise sola ve sağa, $G < 0$ ise yukarı ve aşağı açılır. $G = 0$ için denklem, $(h, k)$ noktasından geçen iki doğruya ayrılır:
$$ \left(\sqrt{A}(x - h) - \sqrt{|C|}(y - k)\right)\left(\sqrt{A}(x - h) + \sqrt{|C|}(y - k)\right) = 0. $$
$AC = 0$ ise, örneğin $C = 0$ ve $A \ne 0$ ise, $x$ için kareyi tamamlayın: $A(x - h)^2 + Ey + G = 0$. $E \ne 0$ ise bu $y = -\frac{A}{E}(x - h)^2 - \frac{G}{E}$ olur ve bir parabol verir. $E = 0$ ise $(x - h)^2 = -\frac{G}{A}$ olur. Bu, $-\frac{G}{A}$'nın işaretine göre $x = h \pm \sqrt{-G/A}$ paralel iki doğrusunu, tek bir doğruyu ya da boş kümeyi verir. $A = 0$ durumu, $x$ ile $y$ yer değiştirerek aynıdır.
:::

Nokta, doğru ve boş küme veren durumlar dejenere koniklerdir. İlk iki doğru türü, @prop:con-degenerate önermesindeki, tepe noktasından geçen kesitlerdir. Paralel doğrular, tepe noktası sonsuza gönderilmiş bir koni olan silindirin kesitidir.

::: example ex:con-degenerate (Üç dejenere denklem)
(a) $x^2 - y^2 = 0$ için $AC < 0$'dır ve $(x - y)(x + y) = 0$ biçiminde çarpanlarına ayrılır: $y = x$ ve $y = -x$ doğruları. (b) $x^2 + 2y^2 + 1 = 0$ için $AC > 0$'dır ama sol taraf en az 1'dir, bu yüzden hiçbir nokta denklemi sağlamaz. (c) $x^2 + y^2 - 2x + 1 = 0$ denklemi $(x - 1)^2 + y^2 = 0$ olur, yani tek nokta $(1, 0)$: yarıçapı 0 olan bir çember.
:::

::: pitfall pit:con-constant (Sabit terimi izleyin)
Önünde bir çarpan olan bir parantezin içinde kareyi tamamladığınızda, eklediğiniz sayı o çarpanla çarpılır. @ex:con-general-ellipse örneğinde $9\left(y^2 + 2y\right)$ ifadesi $9(y + 1)^2 - 9$ olur, $9(y + 1)^2 - 1$ değil. Burada yapılan bir hata $G$'yi değiştirir ve $G$'nin işaretinin yanlış çıkması bir elipsi boş kümeye, bir hiperbolü de ters yöne açılan bir hiperbole çevirir.
:::

## $xy$ terimi

İkinci dereceden genel denklemin bir terimi daha vardır: $Bxy$. @ex:con-xy örneğindeki $xy = 1$ eğrisi bu terimin ne yaptığını gösterir: koniği döndürür, öyle ki eksenleri artık koordinat eksenlerine paralel olmaz. Eksenleri uygun bir açıyla döndürmek $Bxy$ terimini ortadan kaldırır ve sonra işaret testi uygulanır. Genel durumun kuralını burada ispatlamıyoruz ama söylemesi kısadır. $Ax^2 + Bxy + Cy^2 + Dx + Ey + F = 0$ eğrisi, $B^2 - 4AC < 0$ ise bir elips (ya da dejenere), $B^2 - 4AC > 0$ ise bir hiperbol (ya da dejenere), $B^2 - 4AC = 0$ ise bir parabol (ya da dejenere) olur. $xy = 1$ için $B = 1$ ve $A = C = 0$ olduğundan $B^2 - 4AC = 1 > 0$'dır: bulduğumuz gibi bir hiperbol. $B = 0$ için kural, işaret testidir, çünkü $-4AC$'nin işareti $AC$'nin işaretinin tersidir.

::: check chk:con-general
1. $x^2 + 4y^2 + 6x - 8y + 9 = 0$ eğrisinin merkezini ve yarı eksenlerini bulun.
2. $4x^2 - y^2 - 8x - 4y - 4 = 0$ eğrisinin merkezini, tepe noktalarını ve asimptotlarını bulun.
3. $x^2 + 6x - 4y + 1 = 0$ eğrisinin tepe noktasını ve eksenini bulun.
4. Kareleri tamamlamadan, $3x^2 - 5y^2 + x - y + 7 = 0$ eğrisinin hangi türden olabileceğini söyleyin.
:::
