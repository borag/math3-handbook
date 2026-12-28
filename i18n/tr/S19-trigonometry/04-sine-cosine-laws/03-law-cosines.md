---
title: "Kosinüs teoremi"
source: content/S19-trigonometry/04-sine-cosine-laws/03-law-cosines.md
source_hash: "b40aef12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sinüs teoremi bir açıya ve onun karşısındaki kenara ihtiyaç duyar. @fig:law-opening içindeki gölde iki kenarı ve aralarındaki açıyı biliyoruz, ama bilinen bir açının karşısında bir kenar yok. Bu yüzden sinüs teoremi işe başlayamaz. Üç kenarı bir açıyla bağlayan bir teoreme ihtiyacımız var.

## Düzeltmeli Pisagor bağıntısı

::: theorem thm:law-cosines (Kosinüs teoremi)
Her $ABC$ üçgeninde şu eşitlik geçerlidir:
$$ c^2 = a^2 + b^2 - 2ab \cos C . $$ {#eq:law-cosines}
Aynı biçimde $a^2 = b^2 + c^2 - 2bc \cos A$ ve $b^2 = c^2 + a^2 - 2ca \cos B$ olur.
:::

::: proof
Üçgeni bir koordinat düzlemine yerleştirin: $C$ orijinde, $B = (a, 0)$ pozitif $x$ ekseni üzerinde ve $A$ noktası $x$ ekseninin yukarısında olsun (@fig:law-cosines). $C$ açısının köşesi orijindedir, bir kenarı pozitif $x$ ekseni üzerindedir ve ikinci kenarı üzerinde, $b$ uzaklığında $A$ noktası vardır. Bu yüzden @def:law-obtuse gereği, $A = (x, y)$ için $\cos C = \frac{x}{b}$ ve $\sin C = \frac{y}{b}$ olur. Yani $A = (b \cos C, b \sin C)$. Bu, $C$ açısı dar, dik ya da geniş olsun, geçerlidir. Uzaklık formülüne (@cor:pyt-distance) göre şu eşitlik geçerlidir:
$$ c^2 = (b \cos C - a)^2 + (b \sin C)^2 = b^2 \cos^2 C - 2ab \cos C + a^2 + b^2 \sin^2 C . $$
$\cos^2 C + \sin^2 C = 1$ olduğundan bu, $a^2 + b^2 - 2ab \cos C$ eder.
:::

::: figure fig:law-cosines {fig=s19-law-cosines width=1}
$C$ köşesi orijinde ve $B = (a, 0)$. $A$ köşesi $(b \cos C, b \sin C)$ noktasıdır. (a) $C$ dar açı olduğunda birinci koordinatı pozitiftir. (b) $C$ geniş açı olduğunda negatiftir.
:::

**Kosinüs teoremi** Pisagor bağıntısını içerir. $C = 90^\circ$ ise $\cos C = 0$ olur ve $c^2 = a^2 + b^2$ elde edilir. Diğer açılarda $-2ab \cos C$ terimi, $a^2 + b^2$ toplamını düzeltir. $C$ dar açıysa $\cos C > 0$ olur ve $c^2$, $a^2 + b^2$'den küçüktür. $C$ geniş açıysa $\cos C < 0$ olur ve $c^2$, $a^2 + b^2$'den büyüktür. Bu, S16'daki dar, dik ve geniş açılı üçgenlerin kenar koşuludur (@thm:pyt-acute-obtuse); artık farkın ne kadar olduğunu da biliyoruz.

::: example ex:law-lake (Gölün karşısına)
@fig:law-opening içinde $a = CB = 320$ m, $b = CA = 250$ m ve $C = 72^\circ$ olsun. O zaman şunu buluruz:
$$ c^2 = 320^2 + 250^2 - 2 \cdot 320 \cdot 250 \cos 72^\circ \approx 102400 + 62500 - 49442.7 = 115457.3 , $$
yani gölün karşısındaki uzaklık $c \approx 339.8$ m olur.
:::

## Üç kenardan açılar

@eq:law-cosines denklemini $\cos C$ için çözün:

::: corollary cor:law-cos-angle (Kenarlardan açılar)
Her $ABC$ üçgeninde şu eşitlikler geçerlidir:
$$ \cos C = \frac{a^2 + b^2 - c^2}{2ab}, \qquad \cos A = \frac{b^2 + c^2 - a^2}{2bc}, \qquad \cos B = \frac{c^2 + a^2 - b^2}{2ca} . $$
:::

@prop:law-cosine-fixes gereği kosinüs açıyı belirler. Yani üç kenar üç açıyı belirler. Bunu S16'daki KKK eşlik kuralından biliyorduk (@thm:cgr-sss). Artık açıları hesaplayabiliriz.

::: example ex:law-sss (Kenarları 4, 5 ve 6 olan üçgen)
$a = 4$, $b = 5$ ve $c = 6$ olsun. O zaman şunlar bulunur:
$$ \cos C = \frac{16 + 25 - 36}{40} = \frac18, \qquad \cos A = \frac{25 + 36 - 16}{60} = \frac34 . $$
Yani $C \approx 82.82^\circ$ ve $A \approx 41.41^\circ$ olur, $B = 180^\circ - A - C \approx 55.77^\circ$ bulunur. En büyük açı dar olduğundan üçgen dar açılıdır. Sayılara bakın: $C$, $A$'nın iki katıdır. @exr:law-double bunu ispatlar.
:::

::: example ex:law-walk (Tek üçgende bir yolculuk)
@ex:hgt-two-legs içinde bir yürüyüşçü $030^\circ$ yön açısıyla 10 km yürüyerek $T$'ye gider, sonra $110^\circ$ yön açısıyla 6 km yürüyerek $E$'ye gider. $T$ noktasından başlangıç noktası $S$'nin yön açısı $210^\circ$'dir (@prop:hgt-back), $E$'nin yön açısı ise $110^\circ$'dir. Bu yüzden $STE$ açısı $210^\circ - 110^\circ = 100^\circ$ olur. Kosinüs teoremine göre şunu buluruz:
$$ SE^2 = 10^2 + 6^2 - 2 \cdot 10 \cdot 6 \cos 100^\circ \approx 136 + 20.84 = 156.84 , $$
ve Bölüm 3'teki gibi $SE \approx 12.52$ km bulunur. Burada geniş açının kosinüsü negatif olduğundan, düzeltme terimi $136$'ya eklenir.
:::

::: pitfall pit:law-order (Doğru sırayla hesaplayın)
$a^2 + b^2 - 2ab \cos C$ ifadesinde çıkarmadan önce çarpın. Sık yapılan bir hata $(a^2 + b^2 - 2ab) \cos C$ hesabıdır. $C = 90^\circ$ ile kontrol edin: doğru formül $a^2 + b^2$ verir, yanlış olan 0 verir.
:::

::: check chk:law-cosines
1. Bir üçgende $b = 5$, $c = 8$ ve $A = 60^\circ$ olsun. $a$'yı tam olarak bulun.
2. Kenarları 7, 8 ve 13 olan üçgenin en büyük açısını bulun.
3. Kenarları 6, 9 ve 11 olan üçgen dar açılı mı, dik açılı mı, geniş açılı mı?
:::
