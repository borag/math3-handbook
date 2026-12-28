---
title: Arkkosinüs ve arktanjant
source: content/S19-trigonometry/11-inverse-trig/02-atr-arccos-arctan.md
source_hash: "2e972b21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kosinüs ve tanjant için aynı yöntemi kullanırız. Tek soru, tanım kümesinin hangi parçasını tutacağımızdır.

## Arkkosinüs

Kosinüs, $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığında birebir değildir: $\frac12$ değerini hem $-\frac{\pi}{3}$ hem de $\frac{\pi}{3}$ noktasında alır. $[0, \pi]$ aralığında kosinüs 1'den $-1$'e doğru azalır (@exr:wav-cos-decreasing). Bu yüzden $[-1, 1]$ aralığının her değerini bu aralıkta yalnızca bir kez alır.

::: definition def:atr-arccosine (Arkkosinüs)
$y$, $-1 \le y \le 1$ koşulunu sağlayan bir sayı olsun. $y$'nin **arkkosinüs**ü $\arccos y$ diye yazılır. Bu, şu koşulları sağlayan $x$ açısıdır:
$$ 0 \le x \le \pi \qquad \text{ve} \qquad \cos x = y . $$
$\arccos$ fonksiyonunun tanım kümesi $[-1, 1]$, görüntü kümesi $[0, \pi]$ aralığıdır.
:::

$\arccos y$ açısı, $\cos x = y$ denkleminin çözümlerinin esas değeridir. Grafiği @fig:atr-graphs içindeki (a) resmindedir.

::: example ex:atr-arccos (Arkkosinüs değerleri)
$\arccos\frac12 = \frac{\pi}{3}$ ve $\arccos 0 = \frac{\pi}{2}$. Ayrıca $\arccos\left(-\frac{\sqrt3}{2}\right) = \frac{5\pi}{6}$, çünkü $\frac{5\pi}{6}$, $[0, \pi]$ aralığındadır ve kosinüsü $-\frac{\sqrt3}{2}$'tür. $-1 < y < 0$ için $y$'nin arkkosinüsü geniş bir açıdır, $\arccos(-1)$ ise $\pi$'dir. Arkkosinüs hiçbir zaman negatif olmaz.
:::

Bu yüzden bir hesap makinesi bir üçgenin geniş açısını sinüsle değil, kosinüsle bulur. Bölüm 4'teki kosinüs teoremi bir üçgenin bir açısının kosinüsünü verir ve bunun arkkosinüsü, dar ya da geniş, o açıdır. Geniş bir açının sinüsü, dar bir açının da sinüsüdür; bu yüzden arksinüs ikisini birbirinden ayıramaz.

::: proposition prop:atr-arccos-neg (Negatif bir sayının arkkosinüsü)
$[-1, 1]$ aralığındaki her $y$ için $\arccos(-y) = \pi - \arccos y$.
:::

::: proof
$x = \arccos y$ olsun ve $0 \le x \le \pi$ olsun. O zaman $0 \le \pi - x \le \pi$ ve $\cos(\pi - x) = -\cos x = -y$ olur (@thm:uci-symmetry). Demek ki $\pi - x$, $-y$'nin arkkosinüsüdür.
:::

## Arktanjant

Tanjant, $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ açık aralığında artar ve Bölüm 7'deki @thm:wav-tangent gereğince burada her gerçek değeri alır. Bu yüzden her gerçek sayı, bu aralıktaki tek bir açının tanjantıdır.

::: definition def:atr-arctan (Arktanjant)
$y$ bir gerçek sayı olsun. $y$'nin arktanjantı $\arctan y$ diye yazılır. Bu, şu koşulları sağlayan $x$ açısıdır:
$$ -\frac{\pi}{2} < x < \frac{\pi}{2} \qquad \text{ve} \qquad \tan x = y . $$
$\arctan$ fonksiyonunun tanım kümesi $\mathbb{R}$, görüntü kümesi $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığıdır.
:::

Arktanjantın grafiği @fig:atr-graphs içindeki (b) resmindedir. Tanjantın düşey asimptotları $y = \pm\frac{\pi}{2}$ yatay doğruları olur. Arktanjant bu doğrulara gitgide yaklaşır ama hiçbir zaman ulaşmaz. Arktanjant, arksinüs gibi tek fonksiyondur: $\arctan(-y) = -\arctan y$.

::: figure fig:atr-graphs {fig=s19-atr-graphs width=1}
(a) $y = \arccos x$ grafiği. $x = -1$ noktasında $\pi$ iken $x = 1$ noktasında 0'a kadar azalır. (b) $y = \arctan x$ grafiği. Artar ve kesikli $y = -\frac{\pi}{2}$ ile $y = \frac{\pi}{2}$ doğruları arasında kalır.
:::

::: example ex:atr-arctan (Arktanjant değerleri)
$\arctan 1 = \frac{\pi}{4}$, $\arctan\sqrt3 = \frac{\pi}{3}$ ve $\arctan\left(-\frac{1}{\sqrt3}\right) = -\frac{\pi}{6}$. Bir hesap makinesiyle $\arctan 100 \approx 1.5608$ bulunur; bu, $\frac{\pi}{2} \approx 1.5708$'den biraz küçüktür.
:::

::: example ex:atr-slope (Bir yolun açısı)
Bir yol levhası, yolun yatayda her 100 m için 12 m yükseldiğini söylüyor. Eğim $0.12$'dir, bu yüzden yol yatayla $\arctan 0.12 \approx 6.84^\circ$ açı yapar. Eğimi $m$ olan bir doğru için Bölüm 5, $\tan\alpha = m$ olan eğim açısı $\alpha$'yı verir (@prop:uci-slope). $m \ge 0$ için bu açı $\arctan m$'dir. $m < 0$ için $\pi + \arctan m$'dir, çünkü eğim açısı $[0, \pi)$ aralığındadır.
:::

::: check chk:atr-arccos-arctan
1. $\arccos\left(-\frac12\right)$, $\arccos\frac{\sqrt2}{2}$ ve $\arctan(-1)$ değerlerini bulun.
2. $\arccos\left(\cos\left(-\frac{\pi}{3}\right)\right)$ değeri neden $-\frac{\pi}{3}$ değildir? Değerini bulun.
3. Kenarları 4, 5 ve 7 olan bir üçgenin en büyük açısını kosinüs teoremi ve arkkosinüs ile bulun.
:::
