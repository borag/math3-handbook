---
title: "Bir değer ötekileri verir"
source: content/S19-trigonometry/08-identities/02-idn-one-value.md
source_hash: "f6e447c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diyelim ki $\sin t = \frac35$ olduğunu biliyoruz. Pisagor özdeşliği $\cos^2 t = 1 - \frac{9}{25} = \frac{16}{25}$ verir, yani $\cos t$ ya $\frac45$ ya da $-\frac45$'tür. Bir değer ötekini belirlemez. @fig:idn-quadrants içindeki (a) resmi bunu gösteriyor: birim çemberin iki noktasının yüksekliği $\frac35$'tür. $P(t)$ noktasının hangisi olduğunu $t$'nin bulunduğu bölge belirler.

::: figure fig:idn-quadrants {fig=s19-idn-quadrants width=0.95}
(a) Birim çemberin sinüsü $\frac35$ olan iki noktası. (b) $y = 2x$ doğrusunun birim çemberle kesiştiği iki nokta; ikisinin de tanjantı 2'dir.
:::

## Sinüsten ya da kosinüsten

::: proposition prop:idn-from-sine (Sinüsten kosinüs)
Her $t$ gerçek sayısı için şu eşitlikler geçerlidir:
$$ \cos t = \sqrt{1 - \sin^2 t} \quad \text{eğer } \cos t \ge 0, \qquad \cos t = -\sqrt{1 - \sin^2 t} \quad \text{eğer } \cos t < 0 . $$
Aynı biçimde, $\sin t = \pm\sqrt{1 - \cos^2 t}$ olur ve işaret $\sin t$'nin işaretidir.
:::

::: proof
@eq:idn-pythagorean gereğince $\cos^2 t = 1 - \sin^2 t$. Bir $c$ sayısı için $\sqrt{c^2} = |c|$ olur. Böylece $|\cos t| = \sqrt{1 - \sin^2 t}$ ve $\cos t$, bu kökün $\cos t$ işaretini taşıyan hâlidir.
:::

$\cos t$'nin işaretini bölge belirler: kosinüs birinci ve dördüncü bölgede pozitif, ikinci ve üçüncü bölgede negatiftir. Sinüs birinci ve ikinci bölgede pozitiftir.

::: example ex:idn-from-sine (Sinüsten)
$\frac{\pi}{2} < t < \pi$ olmak üzere $\sin t = \frac35$ olsun. $\cos t$ ve $\tan t$ değerlerini bulun.

$P(t)$ noktası ikinci bölgededir, bu yüzden $\cos t < 0$ olur. O hâlde $\cos t = -\sqrt{1 - \frac{9}{25}} = -\frac45$ ve $\tan t = \frac{3/5}{-4/5} = -\frac34$ bulunur.
:::

::: example ex:idn-from-cosine (Kosinüsten)
$\pi < t < \frac{3\pi}{2}$ olmak üzere $\cos t = -\frac{5}{13}$ olsun. $\sin t$ ve $\tan t$ değerlerini bulun.

Üçüncü bölgede sinüs negatiftir. Böylece $\sin t = -\sqrt{1 - \frac{25}{169}} = -\sqrt{\frac{144}{169}} = -\frac{12}{13}$ ve $\tan t = \frac{-12/13}{-5/13} = \frac{12}{5}$ olur. Tanjant üçüncü bölgede pozitiftir, olması gerektiği gibi.
:::

Bir üçgenle hızlı bir yöntem de vardır. Bir dar açısı $\alpha$ olan ve $\cos\alpha = \frac{5}{13}$ eşitliğini sağlayan bir dik üçgen çizin: komşu kenar 5, hipotenüs 13, karşı kenar $\sqrt{169 - 25} = 12$ olur. Bu durumda @def:rtt-trig gereğince $\sin\alpha = \frac{12}{13}$ ve $\tan\alpha = \frac{12}{5}$ bulunur. $\alpha$ açısı $t$'nin referans açısıdır ve işaretler bölgeden gelir.

## Tanjanttan

::: proposition prop:idn-from-tan (Tanjanttan sinüs ve kosinüs)
$t$, $\cos t \ne 0$ olan bir gerçek sayı olsun ve $m = \tan t$ olsun. Bu durumda şu eşitlikler geçerlidir:
$$ \cos^2 t = \frac{1}{1 + m^2}, \qquad \sin^2 t = \frac{m^2}{1 + m^2}, \qquad \sin t = m\cos t . $$
:::

::: proof
Birinci eşitlik @eq:idn-tangent ile aynıdır. Üçüncüsü $\tan t = \frac{\sin t}{\cos t}$ tanımıdır. Bunun karesini alın ve birinciyi kullanın: $\sin^2 t = m^2\cos^2 t = \frac{m^2}{1 + m^2}$.
:::

Tanjant $\pi$ periyodu ile tekrar eder ve $P(t)$ ile $P(t + \pi)$ çemberin zıt noktalarıdır. Bu yüzden tanjant, @fig:idn-quadrants içindeki (b) resminde olduğu gibi, $P(t)$'nin yalnızca karşılıklı iki noktadan biri olduğunu söyler. Yine bölge karar verir.

::: example ex:idn-from-tan (Tanjanttan)
$\pi < t < \frac{3\pi}{2}$ olmak üzere $\tan t = 2$ olsun. $\sin t$ ve $\cos t$ değerlerini bulun.

@prop:idn-from-tan gereğince $\cos^2 t = \frac{1}{5}$ olur. Üçüncü bölgede $\cos t < 0$ olduğundan $\cos t = -\frac{1}{\sqrt5} = -\frac{\sqrt5}{5}$ bulunur. Sonra $\sin t = 2\cos t = -\frac{2\sqrt5}{5}$ olur. Kontrol edin: $\frac15 + \frac45 = 1$.
:::

::: example ex:idn-letters (Bütün değerler sinüs cinsinden)
$0 < t < \frac{\pi}{2}$ ve $s = \sin t$ olsun. $\cos t$ ve $\tan t$ değerlerini $s$ cinsinden yazın.

Birinci bölgede bütün değerler pozitiftir, bu yüzden $\cos t = \sqrt{1 - s^2}$ ve $\tan t = \frac{s}{\sqrt{1 - s^2}}$ olur. $s = \frac12$ için $\cos t = \frac{\sqrt3}{2}$ ve $\tan t = \frac{1}{\sqrt3}$ çıkar. Bunlar $\frac{\pi}{6}$ sayısının değerleridir.
:::

::: pitfall pit:idn-root (Bir karenin kökü)
$\sqrt{\cos^2 t}$ ifadesi $|\cos t|$'dir, $\cos t$ değil. $t = \pi$ için $\sqrt{\cos^2\pi} = \sqrt{1} = 1$ olur ama $\cos\pi = -1$'dir. Karekök aldığınız her yerde işareti ayrıca, bölgeye bakarak belirleyin.
:::

::: check chk:idn-one-value
1. $\frac{3\pi}{2} < t < 2\pi$ olmak üzere $\cos t = \frac{8}{17}$ olsun. $\sin t$ ve $\tan t$ değerlerini bulun.
2. $\frac{\pi}{2} < t < \pi$ olmak üzere $\tan t = -\frac34$ olsun. $\sin t$ ve $\cos t$ değerlerini bulun.
3. $\sin t = -1$ olsun. $\cos t$ kaçtır? $\tan t$ tanımlı mıdır?
:::
