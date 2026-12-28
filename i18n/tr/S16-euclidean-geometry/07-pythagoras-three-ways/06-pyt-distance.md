---
title: Uzaklık ve diğer kullanımlar
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/06-pyt-distance.md
source_hash: "d6ac47bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pisagor bağıntısı, uzunluklarla ilgili soruları aritmetiğe çevirir. Bu kısımda onu koordinatları verilen iki nokta arasındaki uzaklık için, bir kutunun köşegeni için ve birkaç pratik uzunluk için kullanıyoruz.

## İki nokta arasındaki uzaklık

S10, Bölüm 11'de, birbirine dik iki eksenle bir düzlemde noktalar yerleştirdiniz ve her $P$ noktası $(x, y)$ koordinatlarını aldı. Yatay bir doğru üzerinde iki nokta arasındaki uzaklık, $x$ koordinatlarının farkının mutlak değeridir. Düşey bir doğru üzerinde ise $y$ koordinatlarının farkının mutlak değeridir. Bölüm 12 eksenleri aksiyomlarımızdan kurar. Burada bu bilgileri önceki ciltlerden alıyoruz. @fig:pyt-distance, Pisagor bağıntısının bunları nasıl bir formüle çevirdiğini gösteriyor.

::: corollary cor:pyt-distance (İki nokta arasındaki uzaklık)
$P = (x_1, y_1)$ ve $Q = (x_2, y_2)$ noktaları arasındaki uzaklık şudur:
$$ PQ = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} . $$ {#eq:pyt-distance}
:::

::: figure fig:pyt-distance {fig=s16-pyt-distance width=0.6}
$P$ ve $Q$ noktaları ve $R = (x_2, y_1)$ noktası. $PR$ doğru parçası yatay, $RQ$ doğru parçası düşeydir ve $PQ$, $PRQ$ dik üçgeninin hipotenüsüdür.
:::

::: proof
@fig:pyt-distance içindeki gibi $R = (x_2, y_1)$ olsun. $R$ noktası $P$'den geçen yatay doğru üzerinde ve $Q$'dan geçen düşey doğru üzerindedir. Bu yüzden $PR = |x_2 - x_1|$ ve $RQ = |y_2 - y_1|$ olur. İkisi de pozitifse $PRQ$ üçgeninin $R$'de bir dik açısı vardır, çünkü yatay ve düşey doğrular birbirine diktir. Pisagor bağıntısına göre şunu buluruz:
$$ PQ^2 = PR^2 + RQ^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2 , $$
ve $PQ$ bunun pozitif kareköküdür. $x_1 = x_2$ ise noktalar tek bir düşey doğru üzerindedir, $PQ = |y_2 - y_1|$ olur ve formül aynı sayıyı verir, çünkü $\sqrt{t^2} = |t|$. $y_1 = y_2$ durumu da aynıdır.
:::

::: example ex:pyt-distance-points (Bir ızgara üzerinde dik üçgen)
$K = (1, 1)$, $L = (4, 5)$ ve $M = (8, 2)$ alın. @eq:pyt-distance gereğince şunları buluruz:
$$ KL = \sqrt{3^2 + 4^2} = 5, \quad LM = \sqrt{4^2 + 3^2} = 5, \quad KM = \sqrt{7^2 + 1^2} = \sqrt{50} . $$
$5^2 + 5^2 = 50$ olduğundan $KLM$ üçgeninin $L$'de bir dik açısı vardır (@thm:pyt-converse) ve üçgen ikizkenardır. Yani açıları $45^\circ$, $45^\circ$ ve $90^\circ$'dir. Dik açıyı açıölçer kullanmadan, koordinatlardan bulduk.
:::

Merkezi $(x_0, y_0)$ ve yarıçapı $r$ olan bir çember, merkeze uzaklığı $r$ olan noktaların kümesidir. @eq:pyt-distance ile bunlar, $(x - x_0)^2 + (y - y_0)^2 = r^2$ eşitliğini sağlayan $(x, y)$ noktalarıdır. Bölüm 12 bu denklemi koordinatlarla yapılan ispatlarda kullanır.

## Bir kutunun köşegeni

Bir kutunun $a$, $b$ ve $c$ ayrıtları vardır ve her köşesinde dik açılar bulunur. Cisim köşegeni, bir köşeden kutunun içinden geçerek karşı köşeye gider (@fig:pyt-box).

::: figure fig:pyt-box {fig=s16-pyt-box width=0.5}
$a$, $b$ ve $c$ ayrıtlı bir kutu. Tabanın köşegeni $PR$ için $PR^2 = a^2 + b^2$ olur ve cisim köşegeni $PS$ için $PS^2 = PR^2 + c^2$ olur.
:::

::: proposition prop:pyt-box (Bir kutunun köşegeni)
$a$, $b$ ve $c$ ayrıtlı bir kutunun cisim köşegeni $d = \sqrt{a^2 + b^2 + c^2}$'dir.
:::

::: proof
$PR$, kenarları $a$ ve $b$ olan bir dikdörtgen olan tabanın köşegeni olsun. Tabandaki Pisagor bağıntısı $PR^2 = a^2 + b^2$ verir. Düşey $RS$ ayrıtı tabana diktir, bu yüzden tabanda bulunan $PR$ doğrusuna da diktir. $PRS$ dik üçgeninde $PS^2 = PR^2 + RS^2 = a^2 + b^2 + c^2$ olur.
:::

İspat, uzaya ait bir bilgiyi kullanır: tabana dik bir ayrıt, ayağından geçen ve tabanda bulunan her doğruya diktir. Aksiyomlarımız yalnızca bir düzlemi anlatır, bu yüzden kutularla ilgili bu bilgiyi S7, Bölüm 10'dan alıyoruz. S23'te uzaydaki vektörler, $(x, y, z)$ vektörünün uzunluğu için $\sqrt{x^2 + y^2 + z^2}$ ile aynı formülü verir.

::: example ex:pyt-box-rod (Kutudaki bir çubuk)
1.3 m uzunluğunda bir çubuk, 1.2 m, 0.4 m ve 0.3 m ayrıtlı bir kutunun içine sığar mı? Cisim köşegeni için $d^2 = 1.44 + 0.16 + 0.09 = 1.69$ olur, yani $d = 1.3$ m. Çubuk cisim köşegeni boyunca tam sığar ama hiçbir ayrıt boyunca ve hiçbir yüz köşegeni boyunca sığmaz: en uzun yüz köşegeni $\sqrt{1.44 + 0.16} \approx 1.26$ m'dir.
:::

## Pratikte bazı uzunluklar

::: example ex:pyt-door (Kapıdan geçen bir masa tablası)
Yuvarlak bir masa tablasının çapı 2.6 m'dir. 1 m genişliğinde ve 2.4 m yüksekliğinde bir kapıdan, eğersek geçebilir mi? Kapının köşegeninin uzunluğu $\sqrt{1^2 + 2.4^2} = \sqrt{6.76} = 2.6$ m'dir. Yani ince bir masa tablası köşegen boyunca, hiç boşluk kalmadan sığar. Sayılar, $(5, 12, 13)$ üçlüsünün 5'e bölünmüş hâlidir.
:::

::: example ex:pyt-horizon (Ne kadar uzağı görürsünüz)
Denizden $h$ yüksekliğindeki bir kulede duruyorsunuz ve ufuk üzerindeki $T$ noktasına bakıyorsunuz. $O$ Dünya'nın merkezi, $R \approx 6370$ km de yarıçapı olsun. Gözünüzden ($E$) çıkan $ET$ bakış doğrusu Dünya'ya $T$'de değer ve Bölüm 8 bu doğrunun $OT$ yarıçapına dik olduğunu ispatlar. $OTE$ dik üçgeninde şunu buluruz:
$$ ET^2 = (R + h)^2 - R^2 = 2Rh + h^2 . $$
$h = 0.05$ km için, yani 50 m yüksekliğindeki bir kulede, $ET^2 = 637 + 0.0025$ olur ve $ET \approx 25$ km bulunur. $h^2$, $2Rh$ yanında çok küçük olduğundan uzaklık yaklaşık $\sqrt{2Rh}$'dir ve yüksekliğin karekökü gibi büyür. Yükseklik 4 katına çıkarsa görebildiğiniz uzaklık 2 katına çıkar.
:::

::: check chk:pyt-distance
1. $(-2, 3)$ ve $(4, -5)$ noktaları arasındaki uzaklığı bulun.
2. Köşeleri $(0, 0)$, $(5, 0)$ ve $(1, 2)$ olan üçgen dik üçgen midir? Öyleyse dik açı hangi köşededir?
3. Ayrıtı 1 m olan bir küpün cisim köşegenini bulun.
:::
