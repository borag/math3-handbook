---
title: Trigonometri
source: content/G2-classical-geometry/10-hyperboloid/05-hyb-trigonometry.md
source_hash: "90e3e014"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:hyb-triangle-inequality içindeki kosinüs teoremi eksiksiz bir trigonometriyi başlatır. Bu kısımda hiperbolik bir üçgenin yasalarını çıkarırız, bunları @sec:sph-trigonometry ile karşılaştırırız ve açı toplamının $\pi$'den küçük olduğunu ispatlarız.

::: definition def:hyb-triangle (Hiperbolik üçgen)
$\mathbf{H}^2$'nin bir doğru üzerinde olmayan üç $A$, $B$, $C$ noktası ve bunlar arasındaki üç doğru parçasından oluşan şekle **hiperbolik üçgen** (hyperbolic triangle) denir. Kenarları $a = d(B, C)$, $b = d(C, A)$ ve $c = d(A, B)$'dir; $A$, $B$, $C$ köşelerindeki açıları $\alpha$, $\beta$, $\gamma$'dır.
:::

::: lean def:hyb-triangle
:::

Her açı $(0, \pi)$ aralığındadır ve üçgen eşitsizliğinde eşitlik olmaz. İspatlarda $x = \cosh a$, $y = \cosh b$ ve $z = \cosh c$ yazarız.

::: theorem thm:hyb-law-cosines (Kosinüs teoremi) {lean="none: the proof needs the hyperbolic triangle inequality, which this library has not stated yet"}
Hiperbolik bir üçgende $\cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma$ olur.
:::

::: proof
@thm:hyb-triangle-inequality teoremini $C$ köşesinde uygulayın.
:::

$a$ ve $b$ yerine $i a$ ve $i b$ koyun. $\cosh(i a) = \cos a$ ve $\sinh(i a) = i \sin a$ olduğundan bu yasa, @thm:sph-law-cosines içindeki küresel yasaya dönüşür. Hiperbolik düzlem, yarıçapı sanal olan bir küre gibi davranır. $\gamma = \pi / 2$ için bir sonraki sonucu elde ederiz.

::: theorem thm:hyb-pythagoras (Dik üçgenler) {lean="none: the proof needs the hyperbolic law of cosines, which this library has not stated yet"}
$\gamma = \pi / 2$ ise $\cosh c = \cosh a \cosh b$ olur.
:::

::: theorem thm:hyb-law-sines (Sinüs teoremi) {lean="none: the proof needs the hyperbolic law of cosines, which this library has not stated yet"}
Hiperbolik bir üçgende
$$\frac{\sin \alpha}{\sinh a} = \frac{\sin \beta}{\sinh b} = \frac{\sin \gamma}{\sinh c}.$$
:::

::: proof
Kosinüs teoremi gereğince $\cos \gamma = (x y - z) / (\sinh a \sinh b)$ olur. O zaman
$$\sin^2 \gamma = \frac{(x^2 - 1)(y^2 - 1) - (x y - z)^2}{\sinh^2 a \sinh^2 b} = \frac{\Delta}{\sinh^2 a \sinh^2 b}, \qquad \Delta = 1 - x^2 - y^2 - z^2 + 2 x y z.$$
Böylece $\sin^2 \gamma / \sinh^2 c = \Delta / (\sinh^2 a \sinh^2 b \sinh^2 c)$ olur ve bu ifade $a$, $b$, $c$ bakımından simetriktir.
:::

::: theorem thm:hyb-dual-law-cosines (Açılar için kosinüs teoremi) {lean="none: this library has not stated it yet"}
Hiperbolik bir üçgende $\cos \gamma = -\cos \alpha \cos \beta + \sin \alpha \sin \beta \cosh c$ olur.
:::

::: proof
@thm:hyb-law-sines teoreminin ispatı $\sin \alpha = \sqrt{\Delta} / (\sinh b \sinh c)$ ve $\sin \beta = \sqrt{\Delta} / (\sinh a \sinh c)$ sonuçlarını verir. Bunları ve $\cos \alpha$ ile $\cos \beta$ için kosinüs teoremini yerine koyun, sonra $\sinh a \sinh b \sinh^2 c$ ile çarpın. İddia şuna dönüşür:
$$-(y z - x)(x z - y) + \Delta z = (z^2 - 1)(x y - z),$$
ve iki taraf da açıldığında $x y z^2 - x y + z - z^3$ olur.
:::

Bu yasanın Öklid geometrisinde bir karşılığı yoktur. Açılar kenarları belirler, bu yüzden farklı büyüklükte benzer üçgenler yoktur (@exr:hyb-aaa).

Dik kenarları $1$ ve $1$ olan dik üçgen için $\cosh c = \cosh^2 1$ ve $c \approx 1.513$ olur. Öklid değeri ise $\sqrt{2} \approx 1.414$'tür. Küçük üçgenler, küredeki gibi, Öklid üçgenlerine yakındır (@prop:sph-small-triangles), ama üçüncü kenar daha uzun çıkar.

::: theorem thm:hyb-angle-sum (Açı toplamı) {lean="none: the proof is long and is left to a later pass"}
Hiperbolik bir üçgenin açıları $\alpha + \beta + \gamma < \pi$ eşitsizliğini sağlar.
:::

::: proof
Kosinüs teoremini yerine koyun ve $\sinh 2a + \sinh 2b = 2 \sinh(a + b) \cosh(a - b)$ eşitliğini kullanın:
$$\cos \alpha + \cos \beta = \frac{(y z - x) \sinh a + (x z - y) \sinh b}{\sinh a \sinh b \sinh c} = \frac{\sinh(a + b) (\cosh c - \cosh(a - b))}{\sinh a \sinh b \sinh c}.$$
$c > |a - b|$ olduğundan bu ifade pozitiftir. Böylece $\cos \alpha > \cos(\pi - \beta)$ ve $\alpha + \beta < \pi$ olur. $\cosh c > 1$ olduğundan @thm:hyb-dual-law-cosines teoremi $\cos \gamma > -\cos \alpha \cos \beta + \sin \alpha \sin \beta = \cos(\pi - \alpha - \beta)$ sonucunu verir. İki açı da $(0, \pi)$ aralığındadır, bu yüzden $\gamma < \pi - \alpha - \beta$ olur.
:::

::: definition def:hyb-defect (Eksiklik)
$\delta = \pi - (\alpha + \beta + \gamma)$ sayısına $\mathbf{H}^2$'deki bir **üçgenin eksikliği** (defect of a triangle) denir.
:::

::: lean def:hyb-defect
:::

Eksiklik pozitiftir. Her Hilbert düzleminde açı toplamı en çok $\pi$'dir (@thm:hax-saccheri-legendre) ve $\mathbf{H}^2$'de bu toplam hiçbir zaman $\pi$'ye eşit olmaz. Küre üzerinde açı toplamı $\pi$'yi küresel fazlalık kadar aşar (@def:sph-excess) ve bu fazlalık alana eşittir (@thm:sph-girard). Bölüm 11, eksikliğin hiperbolik bir üçgenin alanı olduğunu ispatlar.

::: example ex:hyb-equilateral (Eşkenar üçgenler)
$a = b = c = s$ olsun; böylece bütün açılar aynı bir $\alpha$ değerine eşit olur. Kosinüs teoremi şunu verir:
$$\cos \alpha = \frac{\cosh^2 s - \cosh s}{\sinh^2 s} = \frac{\cosh s}{1 + \cosh s}.$$
$s \to 0$ iken bu ifade $1/2$'ye yakınsar, yani $\alpha \to \pi / 3$ olur. $s \to \infty$ iken $1$'e yakınsar, yani $\alpha \to 0$ olur (@fig:hyb-trigonometry).
:::

::: figure fig:hyb-trigonometry {fig=g2-hyb-trigonometry width=0.66}
Kenarı $s$ olan eşkenar üçgenin açı toplamı $3 \alpha$'dır. Bu toplam $\pi$'den $0$'a azalır. Kesikli $\pi$ doğrusuna kadar olan fark eksikliktir.
:::

::: check chk:hyb-trigonometry
1. Dik kenarları $1$ ve $1$ olan bir dik üçgenin hipotenüsünü bulun.
2. Üç açısı da $\pi / 3$ olan bir hiperbolik üçgen var mıdır?
3. $s \to \infty$ iken eşkenar üçgenin eksikliğine ne olur?
:::
