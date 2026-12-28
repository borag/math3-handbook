---
title: Çözümler
source: content/S19-trigonometry/09-addition-formulas/solutions.md
source_hash: "e7432df1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:afm-difference
1. $\cos 15^\circ = \cos 60^\circ \cos 45^\circ + \sin 60^\circ \sin 45^\circ = \frac12 \cdot \frac{\sqrt2}{2} + \frac{\sqrt3}{2} \cdot \frac{\sqrt2}{2} = \frac{\sqrt2 + \sqrt6}{4}$, önceki değerin aynısı.
2. $\cos(x - \pi) = \cos x \cos\pi + \sin x \sin\pi = -\cos x$, çünkü $\cos\pi = -1$ ve $\sin\pi = 0$.
3. Sol taraf $\cos 60^\circ = 0.5$'tir. Sağ taraf yaklaşık $(-0.1736)(0.7660) + (0.9848)(0.6428) \approx -0.1330 + 0.6330 = 0.5000$'dir.
:::

::: answer chk:afm-sum
1. $\cos 75^\circ = \cos 45^\circ \cos 30^\circ - \sin 45^\circ \sin 30^\circ = \frac{\sqrt6 - \sqrt2}{4}$ ve $\sin 15^\circ = \sin 45^\circ \cos 30^\circ - \cos 45^\circ \sin 30^\circ = \frac{\sqrt6 - \sqrt2}{4}$.
2. Birincisi $\sin 60^\circ = \frac{\sqrt3}{2}$, ikincisi $\cos 60^\circ = \frac12$'dir.
3. $\sin\left(x + \frac{\pi}{2}\right) = \sin x \cdot 0 + \cos x \cdot 1 = \cos x$ ve $\cos(x + \pi) = \cos x \cdot (-1) - \sin x \cdot 0 = -\cos x$.
:::

::: answer chk:afm-tangent
1. $\tan 75^\circ = \frac{1 + \frac{1}{\sqrt3}}{1 - \frac{1}{\sqrt3}} = \frac{\sqrt3 + 1}{\sqrt3 - 1} = \frac{(\sqrt3 + 1)^2}{2} = 2 + \sqrt3$.
2. $\tan(a + b) = \frac{2 + 3}{1 - 6} = -1$. $a$ ve $b$ dar açı olduğunda $0^\circ < a + b < 180^\circ$ olur ve bu aralıkta tanjantı $-1$ olan tek açı $135^\circ$'dir.
3. Eğimler 2 ve $-3$'tür, bu yüzden $\tan\varphi = \left| \frac{2 + 3}{1 - 6} \right| = 1$ ve $\varphi = 45^\circ$.
:::

::: answer chk:afm-one-wave
1. $R = \sqrt2$, $\cos\varphi = \frac{1}{\sqrt2}$ ve $\sin\varphi = -\frac{1}{\sqrt2}$, bu yüzden $\varphi = -\frac{\pi}{4}$ ve $\sin x - \cos x = \sqrt2 \sin\left(x - \frac{\pi}{4}\right)$.
2. $R = \sqrt{25 + 144} = 13$. En büyük değer 13, en küçük değer $-13$'tür.
3. $a = -\sqrt3$, $b = 1$ ve $R = 2$. O zaman $\cos\varphi = -\frac{\sqrt3}{2}$ ve $\sin\varphi = \frac12$, bu yüzden $\varphi = \frac{5\pi}{6}$ ve $\cos x - \sqrt3 \sin x = 2\sin\left(x + \frac{5\pi}{6}\right)$.
:::

## Alıştırmalar

::: solution exr:afm-exact
(a) $\sin 105^\circ = \sin 60^\circ \cos 45^\circ + \cos 60^\circ \sin 45^\circ = \frac{\sqrt6 + \sqrt2}{4}$.

(b) $\cos 105^\circ = \cos 60^\circ \cos 45^\circ - \sin 60^\circ \sin 45^\circ = \frac{\sqrt2 - \sqrt6}{4}$.

(c) $\tan 105^\circ = \frac{\sqrt6 + \sqrt2}{\sqrt2 - \sqrt6} = -\frac{(\sqrt6 + \sqrt2)^2}{6 - 2} = -\frac{8 + 4\sqrt3}{4} = -2 - \sqrt3$.

(d) $\sin 165^\circ = \sin 135^\circ \cos 30^\circ + \cos 135^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} - \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 - \sqrt2}{4}$.
:::

::: solution exr:afm-one-term
(a) $\sin(3x + x) = \sin 4x$. (b) $\cos(5x - 2x) = \cos 3x$. (c) $\sin(70^\circ - 25^\circ) = \sin 45^\circ = \frac{\sqrt2}{2}$. (d) $\cos\left(x + \frac{\pi}{3}\right)$.
:::

::: solution exr:afm-reduce
(a) $\sin\pi \cos x - \cos\pi \sin x = 0 + \sin x$. (b) $\cos\pi \cos x + \sin\pi \sin x = -\cos x$. (c) $\sin\frac{3\pi}{2} \cos x + \cos\frac{3\pi}{2} \sin x = -\cos x$, çünkü $\frac{3\pi}{2}$ açısının noktası $(0, -1)$'dir. (d) $\sin(x + \pi)$ ve $\cos(x + \pi)$ formüllerine göre $\tan(\pi + x) = \frac{-\sin x}{-\cos x} = \tan x$.
:::

::: solution exr:afm-quadrants
İkinci bölgede kosinüs negatiftir, bu yüzden $\cos a = -\frac35$. Üçüncü bölgede sinüs negatiftir, bu yüzden $\sin b = -\frac{12}{13}$. O zaman şunlar bulunur:
$$ \sin(a + b) = \frac45 \cdot \left(-\frac{5}{13}\right) + \left(-\frac35\right)\left(-\frac{12}{13}\right) = \frac{16}{65} , \qquad \cos(a - b) = \left(-\frac35\right)\left(-\frac{5}{13}\right) + \frac45 \cdot \left(-\frac{12}{13}\right) = -\frac{33}{65} . $$
:::

::: solution exr:afm-half-third
$\tan(a + b) = \frac{\frac12 + \frac13}{1 - \frac16} = 1$. $0^\circ < a + b < 180^\circ$ olduğundan ve bu aralıkta tanjantı 1 olan tek açı $45^\circ$ olduğundan $a + b = 45^\circ$.
:::

::: solution exr:afm-harmonic-basic
(a) $R = 2$, $\cos\varphi = \frac12$ ve $\sin\varphi = \frac{\sqrt3}{2}$, bu yüzden $\sin x + \sqrt3 \cos x = 2\sin\left(x + \frac{\pi}{3}\right)$.

(b) $R = 2\sqrt2$, $\cos\varphi = \frac{1}{\sqrt2}$ ve $\sin\varphi = -\frac{1}{\sqrt2}$, bu yüzden $2\sin x - 2\cos x = 2\sqrt2 \sin\left(x - \frac{\pi}{4}\right)$.

(c) $R = 10$, $\cos\varphi = 0.6$ ve $\sin\varphi = 0.8$. Birinci bölgede $\cos\varphi = 0.6$ olan açı $\varphi \approx 0.93$'tür, bu yüzden $6\sin x + 8\cos x \approx 10\sin(x + 0.93)$.
:::

::: solution exr:afm-prove
(a) $\sin(a + b)$ ve $\sin(a - b)$ formüllerini toplayın. $\pm\cos a \sin b$ terimleri birbirini götürür.

(b) Çarpım $(\cos a \cos b)^2 - (\sin a \sin b)^2 = \cos^2 a\left(1 - \sin^2 b\right) - \left(1 - \cos^2 a\right)\sin^2 b = \cos^2 a - \sin^2 b$'dir.

(c) Çarpım $(\sin a \cos b)^2 - (\cos a \sin b)^2 = \sin^2 a\left(1 - \sin^2 b\right) - \left(1 - \sin^2 a\right)\sin^2 b = \sin^2 a - \sin^2 b$'dir.
:::

::: solution exr:afm-products
(a) $\cos(a - b) + \cos(a + b) = 2\cos a \cos b$ ve $\cos(a - b) - \cos(a + b) = 2\sin a \sin b$. 2'ye bölün.

(b) $\cos 75^\circ \cos 15^\circ = \frac12(\cos 60^\circ + \cos 90^\circ) = \frac14$ ve $\sin 75^\circ \sin 15^\circ = \frac12(\cos 60^\circ - \cos 90^\circ) = \frac14$.
:::

::: solution exr:afm-line-angles
(a) Eğimler 2 ve $-\frac13$'tür. O zaman $\tan\varphi = \left| \frac{2 + \frac13}{1 - \frac23} \right| = 7$, bu yüzden $\varphi \approx 81.9^\circ$.

(b) Bir $m$ eğimi, $\left| \frac{m - 2}{1 + 2m} \right| = 1$ olduğunda uygundur. $m - 2 = 1 + 2m$ denkleminden $m = -3$, $m - 2 = -(1 + 2m)$ denkleminden $m = \frac13$ bulunur. Doğrular $y = -3x$ ve $y = \frac13 x$'tir.
:::

::: solution exr:afm-range
(a) $R = \sqrt{4 + 1} = \sqrt5$. En büyük değer $\sqrt5$, en küçük değer $-\sqrt5$'tir.

(b) $\cos\left(x + \frac{\pi}{3}\right) = \frac12 \cos x - \frac{\sqrt3}{2} \sin x$, bu yüzden ifade $\left(1 - \frac{\sqrt3}{2}\right)\sin x + \frac12 \cos x$'tir. O zaman $R^2 = 1 - \sqrt3 + \frac34 + \frac14 = 2 - \sqrt3$. Değerler $-\sqrt{2 - \sqrt3}$ ile $\sqrt{2 - \sqrt3} \approx 0.518$ arasındadır.
:::

::: solution exr:afm-triangle
(a) $C = 180^\circ - (A + B)$ olur, bu yüzden @exr:afm-reduce (a) maddesine göre $\sin C = \sin(A + B) = \sin A \cos B + \cos A \sin B$.

(b) $C = 75^\circ$ olur. (a) maddesine göre $\sin C = \frac{\sqrt2}{2} \cdot \frac12 + \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} = \frac{\sqrt2 + \sqrt6}{4}$. Aynı şekilde $\cos C = -\cos(A + B) = -\frac{\sqrt2}{4} + \frac{\sqrt6}{4} = \frac{\sqrt6 - \sqrt2}{4}$.
:::

::: solution exr:afm-cos-picture
$OQ = 1$ olup $x$ ekseniyle $a + b$ açısını yapar, bu yüzden $Q$'nun $O$'ya yatay uzaklığı $\cos(a + b)$'dir. Öte yandan $R$, $O$'dan $OP\cos a = \cos a \cos b$ uzaklıktadır. $PQ = \sin b$ doğru parçası yukarı ve sola doğru gider, düşeyle $a$ açısı yapar, bu yüzden $Q$, $P$'nin $\sin b \sin a$ kadar solundadır. Böylece $\cos(a + b) = \cos a \cos b - \sin a \sin b$.
:::

::: solution exr:afm-equal-waves
$\sin\left(t + \frac{2\pi}{3}\right) = -\frac12 \sin t + \frac{\sqrt3}{2}\cos t$. Toplam $\frac12 \sin t + \frac{\sqrt3}{2}\cos t = \sin t \cos\frac{\pi}{3} + \cos t \sin\frac{\pi}{3} = \sin\left(t + \frac{\pi}{3}\right)$'tür. Genliği 1'dir, oysa $2\sin t$'nin genliği 2'dir. Eşit iki dalganın toplamı, aralarındaki ötelemeye bağlıdır.
:::

::: solution exr:afm-two-forms
Birinci yol: sol taraf $\left(\frac{\sqrt3}{2}\sin x + \frac12 \cos x\right) + \left(\frac12 \cos x + \frac{\sqrt3}{2}\sin x\right) = \sqrt3 \sin x + \cos x$'tir ve @thm:afm-harmonic ile bu $2\sin\left(x + \frac{\pi}{6}\right)$'dır.

İkinci yol: kosinüs çift fonksiyondur, bu yüzden $\cos\left(x - \frac{\pi}{3}\right) = \cos\left(\frac{\pi}{3} - x\right) = \cos\left(\frac{\pi}{2} - \left(x + \frac{\pi}{6}\right)\right) = \sin\left(x + \frac{\pi}{6}\right)$. Yani soldaki iki terim eşittir.
:::

::: solution exr:afm-solve-sum
Sol taraf $\sin\left(x + \frac{\pi}{5}\right)$'tir. $0 \le x \le \frac{\pi}{2}$ için $x + \frac{\pi}{5}$ açısı $\frac{\pi}{5}$ ile $\frac{7\pi}{10}$ arasındadır ve orada sinüs yalnızca $\frac{\pi}{2}$'de 1 olur. Yani $x = \frac{\pi}{2} - \frac{\pi}{5} = \frac{3\pi}{10}$.
:::

::: hint exr:afm-tan-triangle
$c = \pi - (a + b)$ yazın, bu durumda $\tan c = -\tan(a + b)$ olur.
:::

::: solution exr:afm-tan-triangle
$c \ne \frac{\pi}{2}$ olduğundan $\cos(a + b) = -\cos c \ne 0$, bu yüzden $\tan(a + b)$ tanımlıdır ve $\tan c = \tan(\pi - (a + b)) = -\tan(a + b)$. @thm:afm-tangent gereğince şu eşitlik geçerlidir:
$$ \tan c = -\frac{\tan a + \tan b}{1 - \tan a \tan b} , $$
bu eşitlikte payda 0 değildir. Paydayla çarpın: $\tan c - \tan a \tan b \tan c = -\tan a - \tan b$. Kural budur. Eşkenar üçgen için iki taraf da $3\sqrt3$'tür.
:::

::: hint exr:afm-three-squares
Karelerin kenarı 1 olsun. $\tan a$, $\tan b$ ve $\tan c$ değerlerini bulun ve @exr:afm-half-third alıştırmasını kullanın.
:::

::: solution exr:afm-three-squares
Sağ üst köşeler $(1, 1)$, $(2, 1)$ ve $(3, 1)$'dir, bu yüzden $\tan a = 1$, $\tan b = \frac12$ ve $\tan c = \frac13$. Yani $a = 45^\circ$ ve @exr:afm-half-third gereğince $b + c = 45^\circ$ olur. Böylece $a + b + c = 90^\circ$.
:::

::: hint exr:afm-turn-formula
Dönme $r$ uzaklığını korur ve $\theta$ açısına $\varphi$ ekler.
:::

::: solution exr:afm-turn-formula
(a) Dönme $(r\cos\theta, r\sin\theta)$ noktasını $(r\cos(\theta + \varphi), r\sin(\theta + \varphi))$ noktasına götürür. @thm:afm-addition ile $r\cos(\theta + \varphi) = r\cos\theta \cos\varphi - r\sin\theta \sin\varphi = x\cos\varphi - y\sin\varphi$ ve $r\sin(\theta + \varphi) = r\sin\theta \cos\varphi + r\cos\theta \sin\varphi = y\cos\varphi + x\sin\varphi$.

(b) $\left(2 \cdot \frac12 - 1 \cdot \frac{\sqrt3}{2}, \; 2 \cdot \frac{\sqrt3}{2} + 1 \cdot \frac12\right) = \left(1 - \frac{\sqrt3}{2}, \; \sqrt3 + \frac12\right) \approx (0.134, 2.232)$. Kontrol edin: orijine uzaklığı $(2, 1)$ noktasında olduğu gibi $\sqrt5$'tir.

(c) $\varphi = 90^\circ$ için $\cos\varphi = 0$ ve $\sin\varphi = 1$, bu yüzden $(x, y)$ noktası $(-y, x)$ noktasına gider.
:::

::: hint exr:afm-three-phase
İkinci ve üçüncü terimi toplam formülleriyle açın, $\sin x$ ve $\cos x$ içeren terimleri toplayın.
:::

::: solution exr:afm-three-phase
Sol taraf şudur:
$$ \sin x\left(1 + \cos\tfrac{2\pi}{3} + \cos\tfrac{4\pi}{3}\right) + \cos x\left(\sin\tfrac{2\pi}{3} + \sin\tfrac{4\pi}{3}\right) . $$
Burada $\cos\frac{2\pi}{3} = \cos\frac{4\pi}{3} = -\frac12$, $\sin\frac{2\pi}{3} = \frac{\sqrt3}{2}$ ve $\sin\frac{4\pi}{3} = -\frac{\sqrt3}{2}$'tür. İki parantez de 0'dır.
:::

::: hint exr:afm-regiomontanus
İzleyici üst kenarı $\tan\beta = \frac{3}{d}$ olan $\beta$ açısıyla, alt kenarı $\tan\alpha = \frac{2}{d}$ olan $\alpha$ açısıyla görür. O zaman $\varphi = \beta - \alpha$.
:::

::: solution exr:afm-regiomontanus
(a) İpucu ve @eq:afm-tan-difference ile şunu buluruz:
$$ \tan\varphi = \frac{\frac3d - \frac2d}{1 + \frac{6}{d^2}} = \frac{\frac1d}{\frac{d^2 + 6}{d^2}} = \frac{d}{d^2 + 6} . $$
(b) $\left(d - \sqrt6\right)^2 \ge 0$ eşitsizliği $d^2 + 6 \ge 2\sqrt6\, d$ verir ve eşitlik yalnızca $d = \sqrt6$ için olur. $2\sqrt6\left(d^2 + 6\right) > 0$ ile bölün.

(c) $\varphi$ açısı $0^\circ$ ile $90^\circ$ arasındadır ve orada tanjant artandır (Bölüm 7). Yani en büyük $\tan\varphi$, en büyük $\varphi$'yi verir. En iyi uzaklık $d = \sqrt6 \approx 2.45$ m'dir; orada $\tan\varphi = \frac{1}{2\sqrt6} \approx 0.204$ ve $\varphi \approx 11.5^\circ$'dir.
:::
