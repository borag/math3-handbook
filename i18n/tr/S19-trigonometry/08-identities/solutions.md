---
title: Çözümler
source: content/S19-trigonometry/08-identities/solutions.md
source_hash: "83eef3a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:idn-pythagorean
1. $\sin\frac{4\pi}{3} = -\frac{\sqrt3}{2}$ ve $\cos\frac{4\pi}{3} = -\frac12$. Kareleri $\frac34$ ve $\frac14$'dir, toplamları 1'dir.
2. $\cos^2 t = \frac{1}{1 + \tan^2 t} = \frac{1}{1 + \frac14} = \frac45$.
3. Hayır. $0.6^2 + 0.7^2 = 0.85 \ne 1$, bu yüzden $(0.7, 0.6)$ noktası birim çember üzerinde değildir.
:::

::: answer chk:idn-one-value
1. Dördüncü bölgede $\sin t < 0$ olduğu için $\sin t = -\sqrt{1 - \frac{64}{289}} = -\frac{15}{17}$ ve $\tan t = -\frac{15}{8}$.
2. $\cos^2 t = \frac{1}{1 + \frac{9}{16}} = \frac{16}{25}$. İkinci bölgede $\cos t = -\frac45$ ve $\sin t = \tan t\cos t = \frac35$.
3. $\cos^2 t = 1 - 1 = 0$, yani $\cos t = 0$ ve $\tan t$ tanımsızdır.
:::

::: answer chk:idn-proving
1. Bu bir özdeşlik değildir. $x = 0$ için sol taraf $\cos\pi = -1$, sağ taraf 2'dir.
2. $\cos^2 x - \sin^2 x = (1 - \sin^2 x) - \sin^2 x = 1 - 2\sin^2 x$.
3. Sol taraf için $\tan x$ tanımlı ve 0'dan farklı olmalıdır, yani $\cos x \ne 0$ ve $\sin x \ne 0$. Tanım kümesi, $\frac{\pi}{2}$'nin katı olmayan bütün $x$ değerleridir.
:::

::: answer chk:idn-simplify
1. $\dfrac{\sin^2 x}{1 - \cos x} = \dfrac{(1 - \cos x)(1 + \cos x)}{1 - \cos x} = 1 + \cos x$.
2. $\sin x \cdot \sin x - (-\cos x)\cos x = \sin^2 x + \cos^2 x = 1$.
3. $x = \cos t$ ve $\frac{y}{5} = \sin t$, yani $x^2 + \frac{y^2}{25} = 1$.
:::

## Alıştırmalar

::: solution exr:idn-from-sine
(a) $\cos t = -\frac{12}{13}$ ve $\tan t = -\frac{5}{12}$. (b) $\sin t = -0.8$ ve $\tan t = -\frac43$. (c) $\cos t = -\frac12$ ve $\tan t = \sqrt3$. (d) $\sin t = \frac{24}{25}$ ve $\tan t = -\frac{24}{7}$.
:::

::: solution exr:idn-from-tan
(a) $\cos^2 t = \frac{16}{25}$. Üçüncü bölgede $\cos t = -\frac45$ ve $\sin t = -\frac35$. (b) $\cos^2 t = \frac15$. İkinci bölgede $\cos t = -\frac{\sqrt5}{5}$ ve $\sin t = -2\cos t = \frac{2\sqrt5}{5}$. (c) $\cos t = \frac12$ ve $\sin t = \frac{\sqrt3}{2}$.
:::

::: solution exr:idn-possible
(a) Evet: $0.64 + 0.36 = 1$, bu yüzden @prop:idn-converse önermesine göre ikinci bölgede böyle bir $t$ vardır. (b) Hayır: $0.25 + 0.25 \ne 1$. (c) Evet, $t = \frac{\pi}{2}$. (d) Hayır: @eq:idn-tangent uyarınca $1 + 25 = 26$ sayısının $\frac{1}{0.04} = 25$ sayısına eşit olması gerekirdi.
:::

::: solution exr:idn-counter
(a) $x = 0$ için: $1 \ne 2$. (b) $x = \frac{\pi}{4}$ için: $\sqrt2 \ne 1$. (c) $x = -\frac{\pi}{2}$ için: $1 \ne -1$. (d) $x = \frac{\pi}{4}$ için: $\tan\frac{5\pi}{4} = 1$ ama $-\tan\frac{\pi}{4} = -1$.
:::

::: solution exr:idn-simplify
(a) $\cos^2 x\,(1 + \tan^2 x) = 1$, $\cos x \ne 0$ için. (b) $\frac{-\sin^2 x}{\sin x} = -\sin x$, $\sin x \ne 0$ için. (c) $1 - \cos^2 x + \cos^2 x = 1$. (d) $-\sin x \cdot \sin x + \sin^2 x = 0$. (e) $\sin x$, $\cos x \ne 0$ için.
:::

::: solution exr:idn-prove
(a) $\cos^4 x - \sin^4 x = (\cos^2 x - \sin^2 x)(\cos^2 x + \sin^2 x) = \cos^2 x - \sin^2 x = 1 - 2\sin^2 x$.

(b) $(1 - \sin x)(1 + \sin x) = 1 - \sin^2 x = \cos^2 x$.

(c) $\sin^2 x - \sin^2 x\cos^2 x = \sin^2 x\,(1 - \cos^2 x) = \sin^2 x \cdot \sin^2 x = \sin^4 x$.

(d) İki kare, @ex:idn-square ve onun eksi işaretli biçimine göre $1 - 2\sin x\cos x$ ve $1 + 2\sin x\cos x$'tir. Toplamları 2'dir.
:::

::: solution exr:idn-prove-fractions
(a) Tanım kümesi $\cos x \ne 0$ koşuluyla verilir: bu durumda $\sin^2 x < 1$ olur, yani $\sin x \ne 1$ ve iki payda da 0 değildir. Böyle $x$ için şu eşitlik geçerlidir:
$$ \frac{\cos x}{1 - \sin x} = \frac{\cos^2 x}{(1 - \sin x)\cos x} = \frac{(1 - \sin x)(1 + \sin x)}{(1 - \sin x)\cos x} = \frac{1 + \sin x}{\cos x} . $$
(b) Tanım kümesi $\cos x \ne 0$ koşuluyla verilir. @eq:idn-tangent uyarınca sol taraf $\tan x\cos^2 x = \frac{\sin x}{\cos x}\cos^2 x = \sin x\cos x$ olur.

(c) Tanım kümesi $\sin x \ne \pm 1$, yani $\cos x \ne 0$ koşuluyla verilir. Ortak paydayla sol taraf $\frac{(1 + \sin x) + (1 - \sin x)}{1 - \sin^2 x} = \frac{2}{\cos^2 x}$ olur.
:::

::: solution exr:idn-wrong
$\cos^2 x = 1 - \sin^2 x$ eşitliğinden yalnızca $|\cos x| = \sqrt{1 - \sin^2 x}$ sonucu çıkar, çünkü $\sqrt{c^2} = |c|$. $\cos x$'in işareti bölgeden gelmelidir. $x = \pi$ için nokta $(-1, 0)$'dır ve $\cos\pi = -1$'dir.
:::

::: solution exr:idn-sum-given
(a) Karesini alın: $1 + 2\sin t\cos t = \frac{1}{25}$, yani $\sin t\cos t = -\frac{12}{25}$.

(b) $\sin t$ ve $\cos t$ sayılarının toplamı $\frac15$, çarpımı $-\frac{12}{25}$'dir. Demek ki bunlar $z^2 - \frac{z}{5} - \frac{12}{25} = 0$ denkleminin, yani $(5z - 4)(5z + 3) = 0$ denkleminin kökleridir. Kökler $\frac45$ ve $-\frac35$'tür. $0 < t < \pi$ için sinüs pozitiftir, bu yüzden $\sin t = \frac45$ ve $\cos t = -\frac35$.

(c) $\tan t = -\frac43$.
:::

::: solution exr:idn-param
(a) $x^2 + y^2 = 4$: merkezi $O$, yarıçapı 2 olan çember. (b) $(x - 1)^2 + (y + 2)^2 = 1$: merkezi $(1, -2)$, yarıçapı 1 olan çember. (c) $y = 1 - \sin^2 t = 1 - x^2$, $-1 \le x \le 1$ için: $(-1, 0)$ noktasından $(0, 1)$ üzerinden $(1, 0)$ noktasına giden bir parabol parçası. @prop:idn-converse uyarınca bu eğrilerin her noktasına ulaşılır.
:::

::: solution exr:idn-equations
(a) $2 - 2\sin^2 x = 1 + \sin x$ denkleminden $(2\sin x - 1)(\sin x + 1) = 0$ çıkar. Yani ya $\sin x = \frac12$ ve $x = \frac{\pi}{6}$ ya da $\frac{5\pi}{6}$, ya da $\sin x = -1$ ve $x = \frac{3\pi}{2}$.

(b) $\cos x = 0$ olsaydı $\sin^2 x = 1 \ne 0$ olurdu, bu yüzden bir çözüm için $\cos x \ne 0$ olur. $\cos^2 x$'e bölün: $\tan^2 x = 3$ ve $\tan x = \pm\sqrt3$. Çözümler $\frac{\pi}{3}$, $\frac{2\pi}{3}$, $\frac{4\pi}{3}$ ve $\frac{5\pi}{3}$'dir.

(c) $\cos^2 x + \cos x = 1 - \cos^2 x$ denkleminden $(2\cos x - 1)(\cos x + 1) = 0$ çıkar. Çözümler $\frac{\pi}{3}$, $\pi$ ve $\frac{5\pi}{3}$'dir.
:::

::: solution exr:idn-range
(a) $\sin^2 x + 2\cos^2 x = 1 + \cos^2 x$; en küçük değer $x = \frac{\pi}{2}$ için 1, en büyük değer $x = 0$ için 2'dir.

(b) $c = \cos x$ alınca: $1 - c^2 - c = \frac54 - \left(c + \frac12\right)^2$, $-1 \le c \le 1$ için. En büyük değer $c = -\frac12$ için $\frac54$'tir. En küçük değer $c = 1$ için $-1$'dir.

(c) @prop:idn-fourth önermesinin ispatına göre $0 \le \sin^2 x\cos^2 x \le \frac14$. Bu yüzden en büyük değer $x = 0$ için 3, en küçük değer $x = \frac{\pi}{4}$ için 2'dir.
:::

::: hint exr:idn-sixth
$a = \sin^2 x$ ve $b = \cos^2 x$ olsun, yani $a + b = 1$. O zaman $a^3 + b^3 = (a + b)(a^2 - ab + b^2) = (a + b)^2 - 3ab = 1 - 3ab$. $0 \le ab \le \frac14$ olduğundan görüntü kümesi $\left[\frac14, 1\right]$ aralığıdır ve $\frac14$ değeri $x = \frac{\pi}{4}$ için alınır.
:::

::: hint exr:idn-independent
$x = 0$, $x = \pi$ ve $x = \frac{\pi}{2}$ koyun: $b = c$, $-b = c$ ve $a = c$. Yani $b = c = 0$ ve $a = 0$. Kareler için bu önerme yanlıştır: $\sin^2 x + \cos^2 x = 1$. $x = 0$ ve $x = \frac{\pi}{2}$ koymak, böyle her denklemde $a = b = c$ olduğunu gösterir.
:::

::: hint exr:idn-tan-bound
@ex:idn-tan-sum uyarınca sol taraf $\frac{1}{|\sin x\cos x|}$'dir. @prop:idn-fourth önermesinin ispatına göre $\sin^2 x\cos^2 x \le \frac14$, yani $|\sin x\cos x| \le \frac12$. Eşitlik $\sin^2 x = \frac12$ iken, yani $x = \frac{\pi}{4} + \frac{k\pi}{2}$ için sağlanır.
:::

::: hint exr:idn-rational
(a) $(1 - m^2)^2 + 4m^2 = 1 + 2m^2 + m^4 = (1 + m^2)^2$. (b) @prop:idn-converse önermesini kullanın. Rasyonel sayıların toplamı, çarpımı ve bölümü rasyoneldir. (c) $m = \frac12$ için $\left(\frac35, \frac45\right)$ ve 3, 4, 5 üçlüsü bulunur. $m = \frac23$ için $\left(\frac{5}{13}, \frac{12}{13}\right)$ ve 5, 12, 13 bulunur. $m = \frac14$ için $\left(\frac{15}{17}, \frac{8}{17}\right)$ ve 8, 15, 17 bulunur.
:::

::: hint exr:idn-tan-symmetry
Payı ve paydayı $\cos^2 x$ ile çarpın. Payda $\cos^2 x + \sin^2 x = 1$ olur.
:::

::: hint exr:idn-all-rational
$m$ rasyoneldir. $x^2 + y^2 = 1$ eşitliğini kullanın: $1 + m^2 = \frac{(1 + x)^2 + y^2}{(1 + x)^2} = \frac{2 + 2x}{(1 + x)^2} = \frac{2}{1 + x}$. Sonra $1 - m^2 = 2 - (1 + m^2) = \frac{2x}{1 + x}$. Bölün: $\frac{1 - m^2}{1 + m^2} = x$ ve $\frac{2m}{1 + m^2} = \frac{2y}{1 + x} \cdot \frac{1 + x}{2} = y$.
:::

::: hint exr:idn-cauchy
(a) İki karenin de açılımını yazın. $\pm 2ab\sin x\cos x$ terimleri sadeleşir, kalan $(a^2 + b^2)(\sin^2 x + \cos^2 x)$'tir. (b) İkinci kare negatif değildir, bu yüzden birincisi en çok $a^2 + b^2$ olur. (c) $R = \sqrt{a^2 + b^2}$ olsun. $\left(\frac{b}{R}\right)^2 + \left(\frac{a}{R}\right)^2 = 1$ olduğundan $\cos x = \frac{b}{R}$ ve $\sin x = \frac{a}{R}$ olan bir $x$ vardır. O zaman $a\sin x + b\cos x = \frac{a^2 + b^2}{R} = R$.
:::
