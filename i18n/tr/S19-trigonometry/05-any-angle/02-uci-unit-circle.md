---
title: "Birim çember"
source: content/S19-trigonometry/05-any-angle/02-uci-unit-circle.md
source_hash: "4d404601"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de dar bir açının sinüsü bir dik üçgenden geliyordu ve oran üçgenin büyüklüğüne bağlı değildi. Bu yüzden hipotenüsü 1 olan üçgeni alabiliriz. O zaman sinüs karşı kenardır, kosinüs de komşu kenardır. Hipotenüs, merkezi $O$ olan bir çemberin yarıçapıysa, bu iki kenar yarıçapın uç noktasının koordinatlarıdır. Bu fikir her açı için işe yarar.

## Tanım

::: definition def:uci-unit-circle (Birim çember)
**Birim çember**, merkezi $O(0, 0)$ ve yarıçapı 1 olan çemberdir. @eq:pyt-distance uzaklık formülüne göre, $x^2 + y^2 = 1$ koşulunu sağlayan $(x, y)$ noktalarının kümesidir.
:::

Standart konumdaki bir $\theta$ açısının bitiş kenarı, $O$ noktasından çıkan bir ışındır. Bu ışın birim çemberle tek bir noktada kesişir. Bu noktaya $P(\theta)$ deriz.

::: definition def:uci-sin-cos (Herhangi bir açının sinüsü, kosinüsü ve tanjantı)
$P(\theta) = (x, y)$, $\theta$ açısının bitiş kenarının birim çemberle kesiştiği nokta olsun. Bu durumda şunlar tanımlanır:
$$ \cos\theta = x, \qquad \sin\theta = y, \qquad \tan\theta = \frac{y}{x} \quad \text{koşul: } x \ne 0. $$
Yani $P(\theta) = (\cos\theta, \sin\theta)$. $x = 0$ olduğunda $\theta$ açısının tanjantı tanımsızdır.
:::

$\theta$ açısının **kosinüs**ü $P(\theta)$ noktasının birinci koordinatı, yani apsisi, **sinüs**ü ise ikinci koordinatı, yani ordinatıdır. **Tanjant** bunların bölümüdür: $\tan\theta = \frac{\sin\theta}{\cos\theta}$. @fig:uci-unit-circle içindeki resim $\theta = 140^\circ$ için bu noktayı gösteriyor. Birinci koordinatı negatiftir, yani $\cos 140^\circ < 0$. İkinci koordinatı pozitiftir, yani $\sin 140^\circ > 0$.

::: figure fig:uci-unit-circle {fig=s19-uci-unit-circle width=0.55}
$\theta = 140^\circ$ için birim çember üzerindeki $P(\theta)$ noktası. Koordinatları $\cos\theta$ ve $\sin\theta$'dır.
:::

## Eski tanım ve yeni tanım

Yeni bir tanım, ikisinin de geçerli olduğu yerde eskisiyle uyuşmalıdır. Dar açı için uyuşur.

::: proposition prop:uci-agree (Dik üçgenle uyum)
$0^\circ < \theta < 90^\circ$ olsun. O zaman @def:uci-sin-cos içindeki $\sin\theta$, $\cos\theta$ ve $\tan\theta$, dar $\theta$ açısı için @def:rtt-trig içindeki oranlardır.
:::

::: proof
$P(\theta) = (x, y)$ noktası birinci bölgededir, yani $x > 0$ ve $y > 0$. $Q = (x, 0)$ olsun. $OQP$ üçgeninin $Q$ köşesinde dik açısı, $OP = 1$ hipotenüsü ve $O$ köşesinde $\theta$ açısı vardır. $\theta$ açısının karşı kenarı $QP = y$, komşu kenarı $OQ = x$'tir. Bölüm 1'e göre $\theta$ açısının sinüsü $\frac{y}{1} = y$, kosinüsü $\frac{x}{1} = x$, tanjantı $\frac{y}{x}$'dir. Bunlar @def:uci-sin-cos içindeki değerlerdir.
:::

$0^\circ$ ile $180^\circ$ arasındaki açılar için tanım, bitiş kenarı üzerindeki bir noktanın koordinatlarını aynı biçimde kullanan Bölüm 4'teki tanımla da uyuşur. Bu yüzden bundan sonra bütün açılar için tanımlı tek bir sinüs, tek bir kosinüs ve tek bir tanjant vardır. Bir hesap makinesi bu değerleri her açı için hesaplar: $\sin 140^\circ \approx 0.643$ ve $\cos 140^\circ \approx -0.766$ değerlerini deneyin.

## Eksenler üzerindeki ve aralarındaki değerler

Dört eksen açısının birim çemberdeki noktaları eksenlerin üzerindedir. Bu açıların değerlerini şekilden okuyabiliriz:

| $\theta$ | $0^\circ$ | $90^\circ$ | $180^\circ$ | $270^\circ$ |
|---|---|---|---|---|
| $P(\theta)$ | $(1, 0)$ | $(0, 1)$ | $(-1, 0)$ | $(0, -1)$ |
| $\cos\theta$ | 1 | 0 | $-1$ | 0 |
| $\sin\theta$ | 0 | 1 | 0 | $-1$ |
| $\tan\theta$ | 0 | tanımsız | 0 | tanımsız |

::: proposition prop:uci-bounds (Sınırlar ve periyotlar)
Her $\theta$ açısı için:

(a) $-1 \le \sin\theta \le 1$ ve $-1 \le \cos\theta \le 1$;

(b) her $k$ tam sayısı için $\sin(\theta + k \cdot 360^\circ) = \sin\theta$ ve $\cos(\theta + k \cdot 360^\circ) = \cos\theta$ olur. Tanjant için de tanımlı olduğu yerde aynısı geçerlidir.
:::

::: proof
(a) $(\cos\theta, \sin\theta)$ noktası birim çember üzerindedir, yani $\cos^2\theta + \sin^2\theta = 1$. Bir kare hiçbir zaman negatif olmaz, bu yüzden $\sin^2\theta \le 1$ ve $-1 \le \sin\theta \le 1$ olur. Aynı akıl yürütme kosinüs için de geçerlidir.

(b) $\theta$ ve $\theta + k \cdot 360^\circ$ açıları, @prop:uci-coterminal gereğince esas ölçüleri eşit açılardır. Bitiş kenarları aynıdır, bu yüzden aynı $P$ noktasını ve aynı koordinatları verirler.
:::

İspattaki $\cos^2\theta + \sin^2\theta = 1$ denklemi her açı için geçerlidir. Bölüm 8 bu denklemden başlar.

## Dört bölgedeki işaretler

$\cos\theta$ değerinin işareti $P(\theta)$ noktasının birinci koordinatının işaretidir, $\sin\theta$ değerinin işareti ikinci koordinatın işaretidir. İki koordinatın işareti aynıysa tanjant pozitiftir. İşaretler @fig:uci-signs içindeki resimde toplu olarak verilmiştir.

::: figure fig:uci-signs {fig=s19-uci-signs width=0.5}
Dört bölgede sinüsün, kosinüsün ve tanjantın işaretleri. Birinci bölgede üçü de pozitiftir. Diğer bölgelerin her birinde yalnızca biri pozitiftir.
:::

::: example ex:uci-signs (İşaretleri okumak)
(a) $250^\circ$ üçüncü bölgededir, bu yüzden $\sin 250^\circ < 0$, $\cos 250^\circ < 0$ ve $\tan 250^\circ > 0$.

(b) $\sin\theta > 0$ ve $\tan\theta < 0$ ise $\theta$ ikinci bölgededir: sinüs ilk iki bölgede pozitiftir ve bunlardan tanjant yalnızca ikincisinde negatiftir.
:::

::: example ex:uci-wheel (Koltuğun yüksekliği)
@fig:uci-opening içindeki dönme dolabın merkezi $C$'yi orijine, $A$ koltuğunu pozitif $x$ ekseni üzerine koyun. Dönme dolabın yarıçapı 10'dur, bu yüzden koltuk yarıçapı 10 olan çember üzerinde hareket eder. $\theta$ kadar dönüşten sonra koltuk, $\theta$ açısının bitiş kenarı üzerinde, $C$ noktasından 10 uzaklıktadır. Kısım 4'te koltuğun $(10\cos\theta, 10\sin\theta)$ noktasında olduğunu ispatlayacağız. Bu yüzden yerden yüksekliği $12 + 10\sin\theta$ olur. $\theta = 210^\circ$ için hesap makinesi $\sin 210^\circ = -0.5$ verir ve yükseklik $12 - 5 = 7$ m olur.
:::

::: pitfall pit:uci-tan-ninety (90 derecenin tanjantı)
$P(90^\circ) = (0, 1)$ ve $\frac{1}{0}$ tanımsızdır. Bu yüzden $\tan 90^\circ$ tanımsızdır. $\tan 270^\circ$ ve esas ölçüsü $90^\circ$ ya da $270^\circ$ olan bütün açıların tanjantları da tanımsızdır. Hesap makinesi $\tan 90$ için hata gösterir. Bu, tanjantın $90^\circ$'de “sonsuz” olduğu anlamına gelmez: tanjant orada tanımsızdır.
:::

::: check chk:uci-unit-circle
1. $\theta = 180^\circ$, $-90^\circ$ ve $450^\circ$ için $\sin\theta$, $\cos\theta$ ve $\tan\theta$ değerlerini bulun.
2. $\cos\theta < 0$ ve $\tan\theta > 0$ ise açı hangi bölgededir?
3. $P(\theta)$ noktası $\left(-\frac{5}{13}, -\frac{12}{13}\right)$ olsun. Bu noktanın birim çember üzerinde olduğunu kontrol edin ve $\sin\theta$, $\cos\theta$ ve $\tan\theta$ değerlerini bulun.
:::
