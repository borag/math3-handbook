---
title: "Referans açılar ve simetriler"
source: content/S19-trigonometry/05-any-angle/03-uci-reference.md
source_hash: "5d19568f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hesap makinesi $\sin 150^\circ = 0.5$ verir, bu $\sin 30^\circ$ ile aynı değerdir. Aynı makine $\cos 150^\circ \approx -0.866$ de verir, bu da $\cos 30^\circ$ değerinin ters işaretlisidir. Bu bir rastlantı değildir. @fig:uci-reference ile gösterildiği gibi, $P(150^\circ)$ noktası $P(30^\circ)$ noktasının $y$ eksenine göre yansımasıdır. Bu kısımda S12'deki yansımaları ve dönmeleri kullanarak sinüsün ve kosinüsün bütün değerlerini dar açıların değerlerinden elde ederiz.

::: figure fig:uci-reference {fig=s19-uci-reference width=0.55}
$150^\circ$ açısı $x$ ekseniyle $30^\circ$'lik dar açı yapar. $P = P(150^\circ)$ noktası, $Q = P(30^\circ)$ noktasının $y$ eksenine göre yansımasıdır.
:::

## Çemberin dört simetrisi

Bir eksene göre her yansıma, $y = x$ doğrusuna göre yansıma ve $O$ etrafındaki yarım dönüş uzaklıkları korur. Bu yüzden her biri birim çemberi kendisine götürür. Şimdi bunların her birinin $P(\theta)$ noktasını nereye götürdüğünü bulalım.

::: theorem thm:uci-symmetry (Simetri kuralları)
Her $\theta$ açısı için:

(a) $\sin(-\theta) = -\sin\theta$ ve $\cos(-\theta) = \cos\theta$;

(b) $\sin(180^\circ - \theta) = \sin\theta$ ve $\cos(180^\circ - \theta) = -\cos\theta$;

(c) $\sin(180^\circ + \theta) = -\sin\theta$ ve $\cos(180^\circ + \theta) = -\cos\theta$;

(d) $\sin(90^\circ - \theta) = \cos\theta$ ve $\cos(90^\circ - \theta) = \sin\theta$.
:::

::: proof
$P(\theta) = (x, y)$ olsun. Yani $x = \cos\theta$ ve $y = \sin\theta$ olur.

(a) @prop:mov-flip-axes uyarınca $x$ eksenine göre yansıma $(x, y)$ noktasını $(x, -y)$ noktasına götürür. Pozitif $x$ eksenini yerinde bırakır ve $O$ etrafındaki her dönmenin yönünü tersine çevirir, çünkü yansıma düzlemi ters yüz eder. Bu yüzden $\theta$ açısının bitiş kenarını $-\theta$ açısının bitiş kenarına götürür ve $P(-\theta) = (x, -y)$ olur.

(b) $y$ eksenine göre yansıma $(x, y)$ noktasını $(-x, y)$ noktasına götürür. Pozitif $x$ eksenini, $180^\circ$ açısının bitiş kenarı olan negatif $x$ eksenine götürür ve dönmelerin yönünü tersine çevirir. Bu yüzden pozitif $x$ ekseninden $\theta$ kadar dönmeyle ulaşılan ışın, $180^\circ$ açısının bitiş kenarından $-\theta$ kadar dönmeyle ulaşılan ışına gider. Bu ışın $180^\circ - \theta$ açısının bitiş kenarıdır ve $P(180^\circ - \theta) = (-x, y)$ olur.

(c) $O$ etrafındaki yarım dönüş $180^\circ$'lik bir dönmedir, bu yüzden $\theta$ açısının bitiş kenarını $180^\circ + \theta$ açısının bitiş kenarına götürür. @prop:mov-half-turn uyarınca $P(180^\circ + \theta) = (-x, -y)$ olur.

(d) $y = x$ doğrusuna göre yansıma, @prop:mov-flip-diagonal uyarınca $(x, y)$ noktasını $(y, x)$ noktasına götürür. Pozitif $x$ eksenini, $90^\circ$ açısının bitiş kenarı olan pozitif $y$ eksenine götürür ve dönmelerin yönünü tersine çevirir. (b) şıkkındaki gibi, $\theta$ açısının bitiş kenarını $90^\circ - \theta$ açısının bitiş kenarına götürür. Bu yüzden $P(90^\circ - \theta) = (y, x)$ olur.

Her durumda sinüsü ve kosinüsü görüntünün koordinatlarından okuruz.
:::

@fig:uci-symmetry içindeki resim ilk üç kuralı gösteriyor. $P(\theta)$, $P(-\theta)$, $P(180^\circ - \theta)$ ve $P(180^\circ + \theta)$ noktaları, merkezi $O$ olan bir dikdörtgenin köşeleridir ve koordinatları yalnızca işaretleriyle ayrılır. (d) kuralı, tümler açılar için olan @prop:rtt-complement kuralıdır, ama şimdi bütün açılar için geçerlidir.

::: figure fig:uci-symmetry {fig=s19-uci-symmetry width=0.6}
$P(\theta)$ noktası ve onun $x$ eksenine göre yansıması, $y$ eksenine göre yansıması ve yarım dönüş altındaki görüntüleri. Bu dört nokta bir dikdörtgenin köşeleridir.
:::

Sinüs kurallarını kosinüs kurallarına bölmek, tanımlı olduğu her yerde tanjant kurallarını verir: $\tan(-\theta) = -\tan\theta$, $\tan(180^\circ - \theta) = -\tan\theta$ ve $\tan(180^\circ + \theta) = \tan\theta$. Son kural, tanjantın yalnızca tam dönüşten sonra değil, yarım dönüşten sonra da tekrar ettiğini söyler.

S17'nin diliyle, (a) kuralı kosinüsün çift fonksiyon, sinüsün tek fonksiyon olduğunu söyler (@def:eo-even, @def:eo-odd). Bölüm 7 bunu grafiklerinde görür.

## Referans açılar

::: definition def:uci-reference (Referans açı)
$\theta$, standart konumda olan ve bir bölgede bulunan bir açı olsun. Bu açının **referans açı**sı, bitiş kenarı ile $x$ ekseni arasındaki dar açıdır.
:::

$0^\circ$ ile $360^\circ$ arasındaki bir $\theta$ için referans açı $\theta'$, birinci bölgede $\theta$, ikinci bölgede $180^\circ - \theta$, üçüncü bölgede $\theta - 180^\circ$ ve dördüncü bölgede $360^\circ - \theta$ olur. Diğer açılar için önce $0^\circ$ ile $360^\circ$ arasındaki esas ölçüleri eşit açıyı bulun.

::: proposition prop:uci-reference (Referans açıdan değerler)
$\theta$ bir bölgede bulunsun ve referans açısı $\theta'$ olsun. O zaman $\sin\theta = \pm\sin\theta'$, $\cos\theta = \pm\cos\theta'$ ve $\tan\theta = \pm\tan\theta'$ olur. Burada her işaret, fonksiyonun $\theta$ açısının bölgesindeki işaretidir.
:::

::: proof
@prop:uci-bounds uyarınca $0^\circ < \theta < 360^\circ$ alabiliriz. İkinci bölgede $\theta = 180^\circ - \theta'$, üçüncü bölgede $\theta = 180^\circ + \theta'$, dördüncü bölgede $\theta = -\theta' + 360^\circ$ olur ve bu açının değerleri $-\theta'$ açısının değerleridir. @thm:uci-symmetry uyarınca her durumda $\theta$ açısının sinüsü ve kosinüsü, işaret farkıyla $\theta'$ açısınınkilerle aynıdır. İşaret, @fig:uci-signs içindeki gibi, fonksiyonun $\theta$ açısının bölgesinde sahip olduğu işarettir. Tanjant kuralı bölmeyle elde edilir.
:::

Böylece üç adım herhangi bir değeri verir: bölgeyi bulun, referans açıyı bulun ve referans açının değerini bölgenin işaretiyle alın.

::: example ex:uci-exact (Tam değerler)
(a) $\sin 120^\circ$: açı ikinci bölgededir, referans açı $60^\circ$'dir ve sinüs orada pozitiftir. Yani $\sin 120^\circ = \sin 60^\circ = \frac{\sqrt3}{2}$.

(b) $\cos 225^\circ$: üçüncü bölge, referans açı $45^\circ$, kosinüs negatiftir. Yani $\cos 225^\circ = -\frac{\sqrt2}{2}$.

(c) $\tan 300^\circ$: dördüncü bölge, referans açı $60^\circ$, tanjant negatiftir. Yani $\tan 300^\circ = -\sqrt3$.

(d) $\sin(-750^\circ)$: $-750^\circ + 3 \cdot 360^\circ = 330^\circ$, dördüncü bölgededir ve referans açısı $30^\circ$'dir. Yani $\sin(-750^\circ) = -\frac12$.
:::

::: pitfall pit:uci-reference-wrong (Referans açı x eksenine göre ölçülür)
$\theta = 120^\circ$ için referans açı, negatif $x$ ekseniyle yapılan $60^\circ$'lik açıdır. $y$ ekseniyle yapılan $30^\circ$'lik açı değildir. $30^\circ$ ile $\sin 120^\circ = \frac12$ bulursunuz ve bu yanlıştır. Referans açıyı her zaman $x$ eksenine göre ölçün.
:::

::: check chk:uci-reference
1. $200^\circ$, $-50^\circ$ ve $520^\circ$ açılarının referans açısını bulun.
2. $\cos 150^\circ$, $\sin 315^\circ$ ve $\tan 240^\circ$ için tam değerleri bulun.
3. $\sin 20^\circ \approx 0.342$ verildiğine göre $\sin 160^\circ$, $\sin 200^\circ$, $\sin(-20^\circ)$ ve $\cos 70^\circ$ değerlerini bulun.
:::
