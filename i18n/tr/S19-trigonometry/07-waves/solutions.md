---
title: Çözümler
source: content/S19-trigonometry/07-waves/solutions.md
source_hash: "55898a12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wav-graphs
1. $\sin x = 0$ olur: $x = 0, \pi, 2\pi, 3\pi, 4\pi$ için. $\cos x = -1$ olur: $x = -\pi$ ve $x = \pi$ için.
2. $[0, 2\pi]$ aralığında kosinüs, $[\pi, 2\pi]$ üzerinde artar. $0 \le x < \frac{\pi}{2}$ için ve $\frac{3\pi}{2} < x \le 2\pi$ için pozitiftir.
3. Hayır. $x = \frac{\pi}{2}$ için $\sin\left(\frac{\pi}{2} + \frac{\pi}{2}\right) = \sin\pi = 0$ olur ama $\sin\frac{\pi}{2} = 1$'dir.
:::

::: answer chk:wav-stretch
1. $y = 5\sin 4x$ için genlik 5, periyot $\frac{\pi}{2}$'dir. $y = -\frac12\cos\frac{x}{3}$ için genlik $\frac12$, periyot $6\pi$'dir. $y = 2\sin\pi x$ için genlik 2, periyot 2'dir.
2. $\frac{2\pi}{B} = 10$ denkleminden $B = \frac{\pi}{5}$ bulunur.
3. $\frac{7 - (-3)}{2} = 5$.
:::

::: answer chk:wav-shift
1. $2\sin\left(3x + \frac{\pi}{2}\right) - 4 = 2\sin\left(3\left(x + \frac{\pi}{6}\right)\right) - 4$. Genlik 2, periyot $\frac{2\pi}{3}$, orta çizgi $y = -4$'tür ve bir faz kayması $-\frac{\pi}{6}$'dir.
2. Kosinüs $-1$'den 1'e kadar değer alır, bu yüzden $5 - 3\cos 2x$ ifadesi 2'den 8'e kadar değer alır. En büyük değer 8, en küçük değer 2'dir.
3. $A = \frac{9 - 1}{2} = 4$, $D = 5$ ve yarım periyot 5'tir, yani $T = 10$ ve $B = \frac{\pi}{5}$. Dalga 0'da en alçak noktadadır, bu yüzden $y = 5 - 4\cos\frac{\pi x}{5}$.
:::

::: answer chk:wav-tangent
1. $\tan x = 0$ olur: $x = k\pi$ için. $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığında $\tan x = -\sqrt3$ yalnızca $x = -\frac{\pi}{3}$ için olur, bu yüzden bütün çözümler $x = -\frac{\pi}{3} + k\pi$'dir.
2. Periyot $\frac{\pi}{3}$'dir. Asimptotlar $3x = \frac{\pi}{2} + k\pi$ olan yerlerdedir, yani $x = \frac{\pi}{6} + \frac{k\pi}{3}$.
3. Tanjant tek fonksiyon olduğu ve $\left(0, \frac{\pi}{2}\right)$ üzerinde pozitif olduğu için $\tan 1.5 > 0 > \tan(-1.5)$. 1.6 sayısı $\frac{\pi}{2} \approx 1.571$'den büyüktür, bu yüzden tanjantın, mutlak değeri çok büyük negatif değerlerden başladığı bir sonraki kola düşer. Dolayısıyla $\tan 1.5 \approx 14.1$, $\tan 1.6 \approx -34.2$'den büyüktür.
:::

::: answer chk:wav-models
1. Öğleden sonra 3'ü 24 geçeden yarım periyot sonra, yani gece yarısından $15.4 + 6.2 = 21.6$ saat sonra, akşam saat 9'u 36 geçe. Derinlik o zaman 0.8 m'dir.
2. $A = 15$, $D = 35$, $T = \frac13$ s ve $B = 6\pi$. Ağırlık en üstten başlar, bu yüzden $y = 35 + 15\cos 6\pi t$.
3. $L(355) = 12 + 1.3\sin\frac{2\pi \cdot 275}{365} \approx 12 - 1.3 = 10.7$ saat.
:::

## Alıştırmalar

::: solution exr:wav-read
(a) $-\frac{3\pi}{2}$ ve $\frac{\pi}{2}$. (b) $-\frac{3\pi}{2}$, $-\frac{\pi}{2}$, $\frac{\pi}{2}$ ve $\frac{3\pi}{2}$. (c) $-\frac{\pi}{2}$ ve $\frac{3\pi}{2}$. (d) $-2\pi$, 0 ve $2\pi$. (e) Hiçbiri. $(\cos x, \sin x)$ noktası birim çember üzerindedir, bu yüzden hiçbir zaman $(0, 0)$ olmaz.
:::

::: solution exr:wav-amp-period
(a) 4 ve $2\pi$. (b) 1 ve $\frac{2\pi}{5}$. (c) 3 ve $8\pi$. (d) $\frac12$ ve 3. (e) 7 ve $4\pi$. (f) $-\sin(-2x) = \sin 2x$, yani 1 ve $\pi$.
:::

::: solution exr:wav-parts
(a) Genlik 2, periyot $2\pi$, orta çizgi $y = 3$, faz kayması $\frac{\pi}{4}$, en büyük değer 5, en küçük değer 1.

(b) $5\sin(4x + \pi) - 1 = 5\sin\left(4\left(x + \frac{\pi}{4}\right)\right) - 1$. Genlik 5, periyot $\frac{\pi}{2}$, orta çizgi $y = -1$, faz kayması $-\frac{\pi}{4}$, en büyük değer 4, en küçük değer $-6$.

(c) @prop:rad-symmetry içindeki (a) ve (d) kurallarına göre $\sin\left(u - \frac{\pi}{2}\right) = -\sin\left(\frac{\pi}{2} - u\right) = -\cos u$. $u = \frac12\left(x - \frac{\pi}{3}\right)$ ile bu, $\sin\left(\frac12\left(x - \frac{4\pi}{3}\right)\right)$ verir. Genlik 1, periyot $4\pi$, orta çizgi $y = 0$, faz kayması $\frac{4\pi}{3}$, en büyük değer 1, en küçük değer $-1$.

(d) Genlik 6, periyot 24, orta çizgi $y = 10$, faz kayması 2, en büyük değer 16, en küçük değer 4.
:::

::: solution exr:wav-five
(a) Periyot $\frac{2\pi}{3}$'dir. Noktalar $(0, 0)$, $\left(\frac{\pi}{6}, 2\right)$, $\left(\frac{\pi}{3}, 0\right)$, $\left(\frac{\pi}{2}, -2\right)$ ve $\left(\frac{2\pi}{3}, 0\right)$'dır.

(b) Periyot $4\pi$'dir. Noktalar $(0, -1)$, $(\pi, 0)$, $(2\pi, 1)$, $(3\pi, 0)$ ve $(4\pi, -1)$'dir.

(c) Periyot $2\pi$'dir ve $\frac{\pi}{4}$'den başlar. Noktalar $\left(\frac{\pi}{4}, 1\right)$, $\left(\frac{3\pi}{4}, 2\right)$, $\left(\frac{5\pi}{4}, 1\right)$, $\left(\frac{7\pi}{4}, 0\right)$ ve $\left(\frac{9\pi}{4}, 1\right)$'dir.
:::

::: solution exr:wav-compare
(a) $\sin 0.5 < \sin 1.2$, çünkü sinüs $\left[0, \frac{\pi}{2}\right]$ üzerinde artar.

(b) $\sin 2 > \sin 2.5$, çünkü ikisi de sinüsün azaldığı $\left[\frac{\pi}{2}, \pi\right]$ aralığındadır.

(c) $\cos 1 > \cos 1.2$, çünkü kosinüs $[0, \pi]$ üzerinde azalır.

(d) $\tan 1.2 < \tan 1.4$, çünkü ikisi de tanjantın arttığı $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığındadır.

(e) $\cos(-0.3) = \cos 0.3 > \cos 0.5$, çünkü kosinüs çift fonksiyondur ve $[0, \pi]$ üzerinde azalır.
:::

::: solution exr:wav-tan-basic
(a) Periyot $\frac{\pi}{2}$, asimptotlar $x = \frac{\pi}{4} + \frac{k\pi}{2}$. (b) Periyot $2\pi$, asimptotlar $x = \pi + 2k\pi$. (c) Periyot $\pi$, asimptotlar $x = \frac{3\pi}{4} + k\pi$.
:::

::: solution exr:wav-match
(a) Evet, (e) kuralına göre. (b) Hayır: (a) ve (d) kurallarına göre $\sin\left(x - \frac{\pi}{2}\right) = -\sin\left(\frac{\pi}{2} - x\right) = -\cos x$. (c) Evet, (b)'ye göre. (d) Evet, kosinüs çift fonksiyondur. (e) Hayır: (c) kuralına göre $\cos(x + \pi) = -\cos x$. (f) Evet, @prop:rad-repeat önermesinde $k = -1$ alınarak.
:::

::: solution exr:wav-from-graph
$A = \frac{7 - 1}{2} = 3$ ve $D = \frac{7 + 1}{2} = 4$. Yarım periyot $5 - 2 = 3$'tür, yani $T = 6$ ve $B = \frac{\pi}{3}$. Dalga, orta çizgiyi yukarı doğru tepe noktasından çeyrek periyot önce, $2 - 1.5 = 0.5$ noktasında keser. Böylece formüller şunlardır:
$$ y = 3\sin\left(\frac{\pi}{3}\left(x - \frac12\right)\right) + 4 \quad\text{ve}\quad y = 3\cos\left(\frac{\pi}{3}(x - 2)\right) + 4 . $$
$x = 5$ için birinci parantez $\frac{\pi}{3} \cdot \frac92 = \frac{3\pi}{2}$, ikincisi $\pi$ olur. İkisi de $y = -3 + 4 = 1$ verir.
:::

::: solution exr:wav-cos-decreasing
$0 \le a < b \le \pi$ olsun. O zaman $-\frac{\pi}{2} \le \frac{\pi}{2} - b < \frac{\pi}{2} - a \le \frac{\pi}{2}$. @prop:wav-increasing gereğince $\sin\left(\frac{\pi}{2} - b\right) < \sin\left(\frac{\pi}{2} - a\right)$. @prop:rad-symmetry içindeki (d) kuralına göre bu, $\cos b < \cos a$ demektir.
:::

::: solution exr:wav-count
(a) 4: iki periyodun her birinde $y = 0.3$ doğrusu dalgayı, dalga yükselirken bir kez, alçalırken bir kez keser. (b) 2: $\frac{3\pi}{2}$ ve $\frac{7\pi}{2}$. (c) Hiç yok, çünkü $\sin x \le 1$. (d) 8: dördü $\sin x = \frac12$ için, dördü $\sin x = -\frac12$ için.
:::

::: solution exr:wav-big-wheel
(a) $A = 60$, $D = 67$ ve $B = \frac{2\pi}{30} = \frac{\pi}{15}$. Yolcu en alttan başlar, bu yüzden $h(t) = 67 - 60\cos\frac{\pi t}{15}$.

(b) $h(5) = 67 - 60\cos\frac{\pi}{3} = 37$ m ve $h(25) = 67 - 60\cos\frac{5\pi}{3} = 37$ m.

(c) $h(t) > 97$ eşitsizliği ancak ve ancak $\cos\frac{\pi t}{15} < -\frac12$ ise sağlanır. Bir turda bu, $\frac{2\pi}{3} < \frac{\pi t}{15} < \frac{4\pi}{3}$ için, yani $10 < t < 20$ için geçerlidir. Böylece yolcu her turun 10 dakikası boyunca 97 m'nin üzerindedir.
:::

::: solution exr:wav-temperature
$A = \frac{29 - 17}{2} = 6$, $D = 23$, $T = 12$ ay ve $B = \frac{\pi}{6}$. En büyük değer $n = 7$'dedir, bu yüzden model şudur:
$$ C(n) = 23 + 6\cos\frac{\pi(n - 7)}{6} . $$
Nisan için $n = 4$ ve $\cos\left(-\frac{\pi}{2}\right) = 0$, yani tahmin $23^\circ$C'dir. Ekim için $n = 10$ ve tahmin yine $23^\circ$C'dir.
:::

::: solution exr:wav-spring
Yükseklikler 20'den 50'ye kadar gider, bu yüzden $A = 15$ ve $D = 35$. Dalga, 0.4 s sonra 35'e yukarı doğru geri gelir, yani $T = 0.4$ ve $B = 5\pi$. $t = 0$ anında orta çizgidedir ve yukarı doğru gider, bu yüzden $y = 35 + 15\sin 5\pi t$. $t = 1.25$ için $5\pi t = 6\pi + \frac{\pi}{4}$, yani $y = 35 + 15 \cdot \frac{\sqrt2}{2} \approx 45.6$ cm.
:::

::: hint exr:wav-squares
(a) $|\sin(x + \pi)| = |-\sin x| = |\sin x|$. $0 < p < \pi$ bir periyot olsaydı $|\sin p| = |\sin 0| = 0$ olurdu, yani $p$ bir $\pi$ katı olurdu. (b) Aynısı karelerle. (c) Hayır. Bir $p$ periyodu, bütün $x \ge 0$ için $\sin(x + p) = \sin x$ verirdi ve @thm:wav-period teoreminin ispatı $k \ge 1$ için $p = 2k\pi$ sonucunu verir. Ama $x = -\frac{\pi}{2}$ noktasında fonksiyon 1'dir, $-\frac{\pi}{2} + 2k\pi$ noktasında ise $-1$'dir.
:::

::: hint exr:wav-sum
(a) $\sin(2x + 4\pi) = \sin 2x$ ve $\sin(3x + 6\pi) = \sin 3x$. (b) $f(x + \pi) = \sin 2x - \sin 3x$. $x = \frac{\pi}{6}$ için $f(x) = \frac{\sqrt3}{2} + 1$ ama $f(x + \pi) = \frac{\sqrt3}{2} - 1$. (c) (a)'daki gibi $2\pi$ bir periyottur.
:::

::: hint exr:wav-not-periodic
$p > 0$, $f$'nin bir periyodu olsaydı $f(p) = f(0) = 0$ olurdu, yani $\sin p = -p$. Ama @cor:rad-sin-bound gereğince $|\sin p| < p$. $g$ için: $[0, p]$ üzerinde $|g(x)| \le |x| \le p$. Her $x$, $0 \le x_0 < p$ ve bir $n$ tam sayısı ile $x_0 + np$ biçimindedir, bu yüzden her $x$ için $|g(x)| \le p$ olur. Ama $g\left(\frac{\pi}{2} + 2k\pi\right) = \frac{\pi}{2} + 2k\pi$ değeri büyük $k$ için $p$'den büyüktür.
:::

::: hint exr:wav-line
$|\sin x| \le 1$ olduğundan bir çözüm için $\left|\frac{x}{10}\right| \le 1$ olmalıdır. İki taraf da tek fonksiyondur, bu yüzden pozitif çözümleri sayın ve ikiyle çarpın. $(0, \pi]$ üzerinde doğru ve dalga, $\frac{\pi}{2}$ ile $\pi$ arasında bir kez kesişir. $(\pi, 2\pi)$ üzerinde sinüs negatif, doğru pozitiftir. $(2\pi, 3\pi)$ üzerinde dalga, $\frac{5\pi}{2} \approx 7.85$ noktasında doğrunun üzerinde olan 1 değerine yükselir, bu yüzden iki kez kesişirler. $(3\pi, 10]$ üzerinde sinüs negatiftir. $x = 0$ ile birlikte bu, $2 \cdot 3 + 1 = 7$ çözüm verir.
:::

::: hint exr:wav-cot
$0 < |x - \pi| < \frac{\pi}{3}$ olsun. O zaman @prop:rad-symmetry içindeki (c) kuralına göre $\cos x = -\cos(x - \pi)$ olur ve kosinüs çift fonksiyon olup $\left[0, \frac{\pi}{3}\right]$ üzerinde azaldığı için $\cos(x - \pi) > \frac12$. Ayrıca $|\sin x| = |\sin(x - \pi)| \le |x - \pi|$. Böylece $|f(x)| > \frac{1}{2|x - \pi|}$ olur ve $\delta = \min\left(\frac{\pi}{3}, \frac{1}{2M}\right)$ işe yarar.
:::

::: hint exr:wav-multiples
(a) $x$ tanım kümesindeyse $x - q$ ve $x - q + p$ de oradadır ve $f(x + p - q) = f(x - q) = f(x)$. Aynısını $x - (p - q)$ için yapın. (b) $p$ bir periyot olsun ve $n$, $nT \le p < (n + 1)T$ olan doğal sayı olsun. (a)'yı $n$ kez kullanarak, $p - nT$ pozitifse bir periyottur. Bu sayı $T$'den küçüktür, bu yüzden pozitif değildir ve $p = nT$ olur. (c) Sinüsün periyotları $k = 1, 2, 3, \ldots$ için $2k\pi$'dir.
:::

::: hint exr:wav-sin-square
Pozitif sıfırlar olan $\sqrt{k\pi}$ sayılarının aralarındaki farklar $\sqrt{(k + 1)\pi} - \sqrt{k\pi} = \frac{\pi}{\sqrt{(k + 1)\pi} + \sqrt{k\pi}}$ olup istediğiniz kadar küçülür. $p$ bir periyot olsaydı, $z$ sayısı ancak ve ancak $z - p$ bir sıfır ise bir sıfır olurdu. Aralarındaki fark küçük olan iki sıfırı, $p$'nin bir katı kadar aşağı öteleyerek $[0, p + 1]$ içine getirin. $[0, p + 1]$ içinde yalnızca sonlu sayıda sıfır vardır, bu yüzden aralarındaki farkların en küçüğü bir $\varepsilon > 0$ olur. Farkı hem $\varepsilon$'dan hem 1'den küçük olan bir $k$ seçin. Bu, $[0, p + 1]$ içinde birbirine $\varepsilon$'dan daha yakın iki sıfır verir.
:::
