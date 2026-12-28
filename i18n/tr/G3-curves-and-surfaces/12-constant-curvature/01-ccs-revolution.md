---
title: Sabit eğrilikli dönel yüzeyler
source: content/G3-curves-and-surfaces/12-constant-curvature/01-ccs-revolution.md
source_hash: "7572b3dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönel yüzeyin profili ikinci mertebeden bir doğrusal diferansiyel denklemi çözüyorsa yüzeyin eğriliği sabittir. Bu kısım denklemi $K = 0$, $1$ ve $-1$ için çözer ve çözümler arasında psödoküreyi bulur.

## Profilin denklemi

$\boldsymbol{\beta}(s) = (\varphi(s), \psi(s))$, $xz$ düzleminde yay uzunluğuyla parametrize edilmiş ve $\varphi > 0$ olan bir eğri olsun. Bu eğriyi $z$ ekseni etrafında döndürmek şu haritayı verir:
$$ \mathbf{x}(s, \theta) = \big( \varphi(s)\cos\theta, \ \varphi(s)\sin\theta, \ \psi(s) \big) , $$ {#eq:ccs-chart}
burada $E = 1$, $F = 0$, $G = \varphi^2$ ve $K = -\varphi''/\varphi$ olur (@prop:gcv-revolution). Yani $K$ ancak ve ancak şu eşitlik sağlanırsa sabittir:
$$ \varphi'' + K\varphi = 0 . $$ {#eq:ccs-profile}
$\varphi'^2 + \psi'^2 = 1$ olduğundan yükseklik, işaret ve bir sabit farkıyla şudur:
$$ \psi(s) = \int_0^s \sqrt{1 - \varphi'(t)^2}\, dt , $$ {#eq:ccs-height}
Bu yüzden @eq:ccs-profile denkleminin bir çözümü, $\lvert \varphi' \rvert \le 1$ olan aralıklarda bir profil verir ve yalnızca bu aralıklarda verir.

$c > 0$ için $\mathbf{p} \mapsto c\,\mathbf{p}$ homotetisi uzunlukları $c$ ile, Gauss eğriliğini $1/c^2$ ile çarpar. Bu yüzden $K = 1$, $0$ ve $-1$ olan yüzeyleri bulmak yeterlidir.

::: theorem thm:ccs-revolution (Sabit eğrilikli dönel yüzeyler) {lean="none: Lean checks only that each listed function solves the equation of the profile, not that the profile of a surface of revolution with constant curvature must be one of these functions"}
$S$, profili $(\varphi, \psi)$ bir aralıkta yay uzunluğuyla parametrize edilmiş ve $\varphi > 0$ olan bir dönel yüzey olsun ve $K$, $S$ üzerinde sabit olsun. $s$ kaydırıldıktan sonra ve gerekirse $s \mapsto -s$ değişimiyle, $\varphi$ fonksiyonu aşağıdakilerden biridir ve $\psi$ @eq:ccs-height ile verilir.

1. $K = 0$ ise $\varphi = as + b$ ve $\lvert a \rvert \le 1$ olur.
2. $K = 1$ ise $C > 0$ için $\varphi = C\cos s$ olur.
3. $K = -1$ ise $C > 0$ için $\varphi = C\cosh s$ ya da $\varphi = C\sinh s$ olur, ya da $\varphi = e^{-s}$ olur.
:::

::: proof
@eq:ccs-profile denkleminin çözümleri $K = 0$ için $as + b$ biçimindedir ve $\lvert a \rvert = \lvert \varphi' \rvert \le 1$ olur. $K = 1$ için çözümler $A\cos s + B\sin s = C\cos(s - s_0)$ biçimindedir, burada $C = \sqrt{A^2 + B^2}$ ve $\varphi > 0$ olduğundan $C > 0$ olur. $K = -1$ için çözümler $\varphi = A\cosh s + B\sinh s$ biçimindedir.

- $\lvert A \rvert > \lvert B \rvert$ ise $C = \sqrt{A^2 - B^2}$ ve $\tanh s_0 = -B/A$ alın. O zaman $\varphi = \pm C\cosh(s - s_0)$ olur ve $\varphi > 0$ olduğundan işaret $+$ çıkar.
- $\lvert A \rvert < \lvert B \rvert$ ise $C = \sqrt{B^2 - A^2}$ ve $\tanh s_0 = -A/B$ alın. O zaman $\varphi = \pm C\sinh(s - s_0)$ olur. $\sinh$ tek fonksiyon olduğundan $s \mapsto -s$ değişimi işareti değiştirir.
- $\lvert A \rvert = \lvert B \rvert$ ise $A > 0$ için $\varphi = A e^{\pm s}$ olur. $s \mapsto -s$ değişimi $A e^{-s}$ verir ve $\log A$ kadar kaydırma $e^{-s}$ verir.

$\varphi > 0$ olduğundan $A = B = 0$ durumu ortaya çıkmaz.
:::

## Eğrilik 1 ve eğrilik 0

$K = 1$ ve $C = 1$ için profil $(\cos s, \sin s)$ olur ve $S$, kutupları çıkarılmış birim küredir. $C < 1$ için $\lvert \varphi' \rvert = C\lvert \sin s \rvert < 1$ olur ve $(-\pi/2, \pi/2)$ üzerindeki profil iki ucunda da eksene ulaşır. Orada eksenle sıfırdan farklı bir açı yapar, çünkü $s = \pm\pi/2$ için $\boldsymbol{\beta}' = (\mp C, \sqrt{1 - C^2})$ olur. Yüzey, bir koninin köşelerine benzeyen iki köşesi olan bir [iğ]{.idx}dir. $C > 1$ için profil yalnızca $\lvert \sin s \rvert \le 1/C$ olan yerlerde vardır. İki uçta $\psi' = 0$ olur, yani teğet düzlem yataydır ve profil $\lvert \varphi' \rvert \le 1$ ile devam edemez. Yüzey bir [şişkinlik]{.idx}tir, yani yarıçapı $\sqrt{C^2 - 1}$ olan iki çember arasında bir fıçıdır. @fig:ccs-revolution içindeki resim bir iğ ile bir şişkinliği gösterir. Yalnızca $C = 1$ köşesiz ve kenarsız kompakt bir yüzey verir ve @sec:ccs-liebmann kısmındaki Liebmann teoremi bunun bir rastlantı olmadığını söyler.

$K = 0$ için profil bir doğrudur. $a = 0$ için silindiri, $0 < \lvert a \rvert < 1$ için bir koniyi, $\lvert a \rvert = 1$ için düzlemde bir dairesel halkayı verir.

## Eğrilik $-1$

$K = -1$ için üç durum üç yüzey verir.

- [Hiperboloit türü]{.idx}: $\lvert s \rvert \le \operatorname{arsinh}(1/C)$ üzerinde $\varphi = C\cosh s$. Bu bir makaradır ve $s = 0$ noktasındaki en dar çemberinin yarıçapı $C$'dir. İki uçta $\lvert \varphi' \rvert = 1$ olur, yani teğet düzlem orada yataydır ve yarıçap $\sqrt{C^2 + 1}$'dir.
- [Koni türü]{.idx}: $0 < s \le \operatorname{arcosh}(1/C)$ üzerinde $\varphi = C\sinh s$. Bunun için $C < 1$ gerekir. $s = 0$ noktasında profil, bir konide olduğu gibi eksenle sıfırdan farklı bir açıyla buluşur. Öbür uçta teğet düzlem yataydır.
- $s > 0$ üzerinde $\varphi = e^{-s}$ durumu. $s = 0$ noktasında yarıçap $1$'dir ve teğet düzlem yataydır. $s \to \infty$ iken yüzey eksene yaklaşır ve ona hiç ulaşmaz. Bu, sonraki tanımdaki psödoküredir.

::: figure fig:ccs-revolution {fig=g3-ccs-revolution width=1.0}
Sabit eğrilikli dönel yüzeyler. Üstte: $K = 1$, küre ($C = 1$), bir iğ ($C = 0.7$) ve bir şişkinlik ($C = 1.5$). Altta: $K = -1$, hiperboloit türü ($C = 1$), koni türü ($C = 0.5$) ve psödoküre.
:::

$K = -1$ olan yüzeylerin hiçbiri kenarlarının ötesine aynı eğrilikle devam ettirilemez. @sec:ccs-hilbert kısmındaki Hilbert teoremi, bunun yalnızca dönel yüzeyler için değil, $K = -1$ olan her yüzey için geçerli olduğunu gösterir.

## Traktris ve psödoküre

::: definition def:ccs-pseudosphere (Traktris ve psödoküre)
$xz$ düzlemindeki şu eğriye **traktris** (tractrix) denir:
$$ \boldsymbol{\beta}(v) = \Big( \sin v, \ \cos v + \log\tan\frac{v}{2} \Big) , \qquad 0 < v < \pi , $$ {#eq:ccs-tractrix}
Bu eğrinin $\pi/2 < v < \pi$ olan parçasının $z$ ekseni etrafındaki dönel yüzeyine **psödoküre** (pseudosphere) denir.
:::

::: lean def:ccs-pseudosphere
:::

Traktriste $\boldsymbol{\beta}(\pi/2) = (1, 0)$ olur ve $\boldsymbol{\beta}(v) = (x, z)$ iken $\boldsymbol{\beta}(\pi - v) = (x, -z)$ olur. Yani iki yarısı $x$ eksenine göre birbirinin yansımasıdır. Hız vektörü şudur:
$$ \boldsymbol{\beta}'(v) = \Big( \cos v, \ -\sin v + \frac{1}{\sin v} \Big) = \frac{\cos v}{\sin v}\,(\sin v, \cos v) , $$
ve bu vektör $v = \pi/2$ noktasında $\mathbf{0}$ olur. Eğri orada bir sivri uca sahiptir. Ad, Latince *trahere* (sürüklemek) sözcüğünden gelir. Düzlemde uzunluğu $1$ olan bir ipin ucundaki ağırlık, $z$ ekseni boyunca yürüyen bir elle sürüklenirse bir traktris boyunca hareket eder, çünkü ip her zaman ağırlığın izlediği yola teğettir. @fig:ccs-tractrix içindeki resim bu özelliği gösterir.

::: proposition prop:ccs-pseudosphere (Psödoküre)
1. $v \ne \pi/2$ için traktrisin $\boldsymbol{\beta}(v)$ noktasındaki teğet doğrusu, $z$ eksenini $\boldsymbol{\beta}(v)$ noktasına $1$ uzaklıkta keser.
2. $\pi/2 < v < \pi$ için $s = -\log\sin v$ olsun. O zaman $s$ traktrisin bir yay uzunluğudur, $(0, \infty)$ üzerinde değişir ve psödoküre, $\varphi = e^{-s}$ ile @eq:ccs-chart haritasına sahiptir. Katsayıları $E = 1$, $F = 0$, $G = e^{-2s}$ ve $K = -1$'dir.
:::

::: proof
1. Teğet doğru $\boldsymbol{\beta}(v) + \lambda\,(\sin v, \cos v)$ biçimindedir. $x = 0$ eksenini $\lambda = -1$ için keser ve $(\sin v, \cos v)$ bir birim vektördür.
2. $\pi/2 < v < \pi$ için $\lVert \boldsymbol{\beta}' \rVert = -\cos v/\sin v = ds/dv$ olur. Yani $s$, $v$ ile birlikte artar, $v = \pi/2$ için $0$'dan $v = \pi$ için $\infty$'a gider ve bir yay uzunluğudur. O zaman $\varphi = \sin v = e^{-s}$ olur ve @prop:gcv-revolution gereğince $K = -\varphi''/\varphi = -1$ bulunur.
:::

::: lean prop:ccs-pseudosphere
:::

::: figure fig:ccs-tractrix {fig=g3-ccs-tractrix width=0.8}
$z$ ekseni yatay çizilmiş @eq:ccs-tractrix traktrisi ve sivri ucu $\boldsymbol{\beta}(\pi/2) = (1, 0)$. Eğrinin bir noktasından $z$ eksenine giden her teğet doğru parçasının uzunluğu $1$'dir.
:::

Psödoküre, @thm:ccs-revolution teoreminin $\varphi = e^{-s}$ durumudur. Kenarı, meridyenlerin sonlu bir uzunlukta ulaştığı $s = 0$ çemberidir. Alanı $2\pi$'dir (@exr:ccs-pseudosphere-area), yani yarıçapı $1$ olan bir yarım kürenin alanıyla aynıdır. Beltrami, sabit negatif eğrilikli yüzeylere psödoküresel dedi, çünkü bunlar küre gibi sabit eğriliğe sahiptir ama işareti zıttır.

::: check chk:ccs-revolution
1. $C = 1/2$ olan iğin profilinin $s = \pi/2$ noktasında eksenle $\pi/6$ açısı yaptığını gösterin.
2. $C = 1$ olan hiperboloit türünün uç çemberlerinin yarıçapını bulun.
3. Traktrisin $z \ge 0$ olan yarısının, $0 < x \le 1$ üzerinde $z = \operatorname{arcosh}(1/x) - \sqrt{1 - x^2}$ grafiği olduğunu gösterin.
:::
