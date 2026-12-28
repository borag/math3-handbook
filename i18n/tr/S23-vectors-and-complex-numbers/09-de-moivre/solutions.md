---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/09-de-moivre/solutions.md
source_hash: "9dc1c06d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:moivre-powers
1. $\cos\frac{6\pi}{12} + i\sin\frac{6\pi}{12} = \cos\frac{\pi}{2} + i\sin\frac{\pi}{2} = i$.
2. $1 - i = \sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$, bu yüzden $(1 - i)^8 = 16(\cos(-2\pi) + i\sin(-2\pi)) = 16$.
3. $2^{-5}(\cos(-\pi) + i\sin(-\pi)) = -\frac{1}{32}$.
4. Hayır. $-1 + i = \sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right)$, bu yüzden kuvvetin modülü $32$, argümanı $\frac{30\pi}{4} = \frac{15\pi}{2}$ olur ve bu $-\frac{\pi}{2}$ yönünü gösterir. Böylece $(-1 + i)^{10} = -32i$.
:::

::: answer chk:moivre-multiple
1. $\cos 3\theta = 4 \cdot \frac{1}{27} - 3 \cdot \frac{1}{3} = -\frac{23}{27}$.
2. $3 \cdot \frac{1}{2} - 4 \cdot \frac{1}{8} = 1$ ve $\sin\frac{\pi}{2} = 1$.
3. $(z - z^{-1})^3 = (z^3 - z^{-3}) - 3(z - z^{-1})$. @prop:moivre-z-plus-inverse gereğince sol taraf $(2i\sin\theta)^3 = -8i\sin^3\theta$, sağ taraf $2i\sin 3\theta - 6i\sin\theta$ olur. $-8i$'ye bölün.
:::

::: answer chk:moivre-sums
1. Toplam $\frac{i^8 - 1}{i - 1} = 0$'dır. Ayrıca $1 + i + i^2 + i^3 = 0$ ve sonraki dört terim bunları tekrar eder.
2. $n = 5$ için $1 + \cos 72^\circ + \cos 144^\circ + \cos 216^\circ + \cos 288^\circ = 0$. $\cos 216^\circ = \cos 144^\circ$ ve $\cos 288^\circ = \cos 72^\circ$ olduğundan bu, $1 + 2(\cos 72^\circ + \cos 144^\circ) = 0$ demektir.
3. $\theta = 2\pi$ için $z = 1$ ve $\sin(\theta/2) = 0$ olur, bu yüzden formül $0$'a böler. Her $\cos 2\pi k$ terimi $1$, her $\sin 2\pi k$ terimi $0$ olduğundan toplamlar $n$ ve $0$'dır.
:::

::: answer chk:moivre-exp
1. $-3i = 3e^{-i\pi/2}$ ve $1 - \sqrt{3}\,i = 2e^{-i\pi/3}$.
2. $e^{8i\pi/12} = e^{2\pi i/3} = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$.
3. $i = e^{i\pi/2}$ olduğundan @prop:moivre-exp-rules önermesindeki kural 4 gereğince $3\theta = \frac{\pi}{2} + 2\pi k$. Böylece $k$ tam sayıları için $\theta = \frac{\pi}{6} + \frac{2\pi k}{3}$ olur.
:::

## Alıştırmalar

::: solution exr:moivre-powers-basic
(a) $\cos\frac{\pi}{2} + i\sin\frac{\pi}{2} = i$. (b) $1 + \sqrt{3}\,i = 2\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$, bu yüzden kuvvet $64(\cos 2\pi + i\sin 2\pi) = 64$ olur. (c) $-2 + 2i = 2\sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right)$, bu yüzden kuvvet $64(\cos 3\pi + i\sin 3\pi) = -64$ olur.
:::

::: solution exr:moivre-negative-powers
(a) $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$, bu yüzden $(1 + i)^{-6} = \frac{1}{8}\left(\cos\left(-\frac{3\pi}{2}\right) + i\sin\left(-\frac{3\pi}{2}\right)\right) = \frac{1}{8}\,i$. Kontrol edin: $(1 + i)^6 = (2i)^3 = -8i$ ve $\frac{1}{-8i} = \frac{i}{8}$. (b) $\cos\left(-\frac{\pi}{3}\right) + i\sin\left(-\frac{\pi}{3}\right) = \frac{1}{2} - \frac{\sqrt{3}}{2}\,i$.
:::

::: solution exr:moivre-exp-convert
(a) $5e^{0i}$. (b) $4e^{i\pi}$. (c) $3e^{i\pi/2}$. (d) $2e^{-i\pi/6}$. (e) $2\left(\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right) = 1 - \sqrt{3}\,i$. (f) $\sqrt{2}\left(-\frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2}\,i\right) = -1 + i$.
:::

::: solution exr:moivre-exp-compute
(a) $6e^{i\pi/3} = 3 + 3\sqrt{3}\,i$. (b) $4e^{i\pi/3} = 2 + 2\sqrt{3}\,i$. (c) $8e^{i\pi/2} = 8i$.
:::

::: solution exr:moivre-sin3-check
$\theta = \pi/3$ için: $\cos\pi = -1$ ve $4 \cdot \frac{1}{8} - 3 \cdot \frac{1}{2} = -1$; $\sin\pi = 0$ ve $3 \cdot \frac{\sqrt{3}}{2} - 4 \cdot \frac{3\sqrt{3}}{8} = 0$. $\theta = \pi/2$ için: $\cos\frac{3\pi}{2} = 0 = 4 \cdot 0 - 3 \cdot 0$ ve $\sin\frac{3\pi}{2} = -1 = 3 - 4$.
:::

::: solution exr:moivre-real-power
(a) $(1 + \sqrt{3}\,i)^n = 2^n\left(\cos\frac{n\pi}{3} + i\sin\frac{n\pi}{3}\right)$. Bu sayı, $\sin\frac{n\pi}{3} = 0$ olduğunda, yani $n$ sayısı $3$'ün katı olduğunda gerçektir. Ayrıca $\cos\frac{n\pi}{3} = 1$ ise, yani $n$ sayısı $6$'nın katı ise pozitiftir. (b) $(1 + i)^n = 2^{n/2}\left(\cos\frac{n\pi}{4} + i\sin\frac{n\pi}{4}\right)$. $\cos\frac{n\pi}{4} = 0$ olmalıdır, yani $\frac{n\pi}{4} = \frac{\pi}{2} + m\pi$ ve $n = 2 + 4m$. Böylece $n = 2, 6, 10, \dots$
:::

::: solution exr:moivre-cos5
$(c + is)^5$ ifadesinin gerçek kısmı $c^5 - 10c^3 s^2 + 5cs^4$'tür. $s^2 = 1 - c^2$ ile bu, $c^5 - 10c^3(1 - c^2) + 5c(1 - c^2)^2 = 16c^5 - 20c^3 + 5c$ olur.
:::

::: solution exr:moivre-tan3
@prop:moivre-triple önermesinin ispatından $\cos 3\theta = c^3 - 3cs^2$ ve $\sin 3\theta = 3c^2 s - s^3$. $\sin 3\theta/\cos 3\theta$ kesrinin payını ve paydasını $c^3$'e bölün:
$$ \tan 3\theta = \frac{3t - t^3}{1 - 3t^2}. $$
$t = \frac{1}{2}$ için: $\tan 3\theta = \frac{3/2 - 1/8}{1 - 3/4} = \frac{11}{2}$.
:::

::: solution exr:moivre-sin-power
$z = \cos\theta + i\sin\theta$ olsun. (a) $(z - z^{-1})^4 = (z^4 + z^{-4}) - 4(z^2 + z^{-2}) + 6$. Sol taraf $(2i\sin\theta)^4 = 16\sin^4\theta$, sağ taraf $2\cos 4\theta - 8\cos 2\theta + 6$ olur. $16$'ya bölün. (b) $(z + z^{-1})^5 = (z^5 + z^{-5}) + 5(z^3 + z^{-3}) + 10(z + z^{-1})$, bu yüzden $32\cos^5\theta = 2\cos 5\theta + 10\cos 3\theta + 20\cos\theta$. $32$'ye bölün.
:::

::: solution exr:moivre-sum-check
(a) Doğrudan: $0 + \frac{\sqrt{2}}{2} + 1 + \frac{\sqrt{2}}{2} = 1 + \sqrt{2}$. $n = 4$ ve $\theta = \pi/4$ ile teorem $\frac{\sin(\pi/2)}{\sin(\pi/8)}\sin\frac{3\pi}{8} = \frac{\cos(\pi/8)}{\sin(\pi/8)}$ verir. $\tan\frac{\pi}{8} = \sqrt{2} - 1$ olduğundan bu, $\cot\frac{\pi}{8} = 1 + \sqrt{2}$'dir. (b) Burada $\frac{\pi}{6} = \frac{2\pi}{12}$ olduğundan toplam, $n = 12$ için @cor:moivre-full-turn gereğince $0$'dır.
:::

::: solution exr:moivre-cos-pi5
@cor:moivre-full-turn gereğince $1 + \cos\frac{2\pi}{5} + \cos\frac{4\pi}{5} + \cos\frac{6\pi}{5} + \cos\frac{8\pi}{5} = 0$. Son iki terim ortadaki iki terime eşittir, bu yüzden $1 + 2\cos\frac{2\pi}{5} + 2\cos\frac{4\pi}{5} = 0$. $\cos\frac{4\pi}{5} = -\cos\frac{\pi}{5}$ olduğundan $\cos\frac{\pi}{5} - \cos\frac{2\pi}{5} = \frac{1}{2}$ buluruz.
:::

::: solution exr:moivre-exp-equal
(a) $2\theta = \frac{\pi}{3} + 2\pi k$, bu yüzden $\theta = \frac{\pi}{6} + \pi k$. $(-\pi, \pi]$ aralığında: $\theta = \frac{\pi}{6}$ ve $\theta = -\frac{5\pi}{6}$. (b) $-1 = e^{i\pi}$, bu yüzden $4\theta = \pi + 2\pi k$ ve $\theta = \frac{\pi}{4} + \frac{\pi k}{2}$. $[0, 2\pi)$ aralığında: $\frac{\pi}{4}$, $\frac{3\pi}{4}$, $\frac{5\pi}{4}$ ve $\frac{7\pi}{4}$.
:::

::: hint exr:moivre-odd-cos-sum
@cor:moivre-full-turn sonucunu $n = 7$ ile kullanın, $\cos(\pi - x) = -\cos x$ eşitliğini de kullanın.
:::

::: solution exr:moivre-odd-cos-sum
$n = 7$ için @cor:moivre-full-turn gereğince $\sum_{k = 0}^{6} \cos\frac{2\pi k}{7} = 0$ olur. $\cos\frac{2\pi(7 - k)}{7} = \cos\frac{2\pi k}{7}$ olduğundan bu, $1 + 2\left(\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7}\right) = 0$ verir. $\cos(\pi - x) = -\cos x$ ile üç kosinüs $-\cos\frac{5\pi}{7}$, $-\cos\frac{3\pi}{7}$ ve $-\cos\frac{\pi}{7}$ olur. Böylece $\cos\frac{\pi}{7} + \cos\frac{3\pi}{7} + \cos\frac{5\pi}{7} = \frac{1}{2}$.
:::

::: hint exr:moivre-cos36
$\cos\frac{2\pi}{5} = 2c^2 - 1$ yazın.
:::

::: solution exr:moivre-cos36
@exr:moivre-cos-pi5 gereğince $c - (2c^2 - 1) = \frac{1}{2}$, bu yüzden $4c^2 - 2c - 1 = 0$. Kökler $c = \frac{1 \pm \sqrt{5}}{4}$'tür. $\frac{\pi}{5}$ sayısı $0$ ile $\frac{\pi}{2}$ arasında olduğundan $c > 0$, yani $c = \frac{1 + \sqrt{5}}{4}$.
:::

::: hint exr:moivre-binomial-sum
$z = e^{i\theta}$ olsun ve $(1 + z)^n$ ifadesini açın. $1 + z = e^{i\theta/2}\left(e^{-i\theta/2} + e^{i\theta/2}\right)$ yazın.
:::

::: solution exr:moivre-binomial-sum
$z = e^{i\theta}$ olsun. Binom teoremi ve @thm:moivre-formula gereğince $(1 + z)^n = \sum_{k = 0}^{n} \binom{n}{k} z^k$ ifadesinin gerçek kısmı sol taraftır. @eq:moivre-cos-sin-exp gereğince $1 + z = e^{i\theta/2}\left(e^{-i\theta/2} + e^{i\theta/2}\right) = 2\cos\frac{\theta}{2}\, e^{i\theta/2}$. Böylece $(1 + z)^n = \left(2\cos\frac{\theta}{2}\right)^n e^{in\theta/2}$ olur ve bunun gerçek kısmı sağ taraftır.
:::

::: hint exr:moivre-chebyshev
\(a) için $z + z^{-1}$ ile $z^n + z^{-n}$ ifadelerini çarpın. (b) için tümevarım kullanın; adımda $n$ ve $n - 1$ olmak üzere iki durumu kullanın.
:::

::: solution exr:moivre-chebyshev
(a) $z = \cos\theta + i\sin\theta$ olsun. O zaman $(z + z^{-1})(z^n + z^{-n}) = (z^{n + 1} + z^{-(n + 1)}) + (z^{n - 1} + z^{-(n - 1)})$. @prop:moivre-z-plus-inverse gereğince bu, $2\cos\theta \cdot 2\cos n\theta = 2\cos(n + 1)\theta + 2\cos(n - 1)\theta$ demektir.

(b) İddia $n = 0$ ve $n = 1$ için doğrudur. $n - 1$ ve $n$ için doğru olsun ve $x = \cos\theta$ alalım. (a) maddesi gereğince $\cos(n + 1)\theta = 2x\cos n\theta - \cos(n - 1)\theta = 2xT_n(x) - T_{n - 1}(x) = T_{n + 1}(x)$.

(c) $T_2 = 2x^2 - 1$, $T_3 = 4x^3 - 3x$ ve $T_4 = 2x(4x^3 - 3x) - (2x^2 - 1) = 8x^4 - 8x^2 + 1$, @ex:moivre-cos4 örneğindeki gibi. $2xT_n$ terimi baş katsayıyı iki katına çıkarır ve $T_{n - 1}$ daha düşük derecelidir. Böylece $T_n$'nin baş katsayısı $2^{n - 1}$'dir. Bunlar Chebyshev (Çebişev) polinomlarıdır.
:::

::: hint exr:moivre-cos-squares
$\cos^2 x = \frac{1}{2}(1 + \cos 2x)$ eşitliğini kullanın, sonra $\theta = 4\pi/n$ ile @thm:moivre-cos-sum teoremini kullanın.
:::

::: solution exr:moivre-cos-squares
$\cos^2 x = \frac{1}{2}(1 + \cos 2x)$ eşitliğiyle toplam $\frac{n}{2} + \frac{1}{2}\sum_{k = 0}^{n - 1} \cos\frac{4\pi k}{n}$ olur. $\theta = \frac{4\pi}{n}$ olsun. $n \ge 3$ için $0 < \theta < 2\pi$, yani $\theta$ sayısı $2\pi$'nin katı değildir. Ayrıca $\sin\frac{n\theta}{2} = \sin 2\pi = 0$. Bu yüzden @thm:moivre-cos-sum gereğince son toplam $0$'dır ve toplam $\frac{n}{2}$ olur. $n = 2$ için toplam $\cos^2 0 + \cos^2\pi = 2$'dir, $1$ değil. Orada $\theta = 2\pi$ olur ve teorem uygulanmaz.
:::

::: hint exr:moivre-viete
(a) $(c + is)^5$ ifadesinin sanal kısmını alın ve $c^2 = 1 - s^2$ eşitliğini kullanın. (b) $(c + is)^n$ ifadesinin sanal kısmında her terimde $s$'nin üssü tek sayıdır, bu yüzden $c$'nin üssü çift sayıdır. $s^n$ teriminin katsayısını $\sum_{k \text{ tek}} \binom{n}{k} = 2^{n - 1}$ ile bulun. (c) $\sin 45\theta$ ifadesini $\sin 9\theta$ cinsinden, $\sin 9\theta$ ifadesini $\sin 3\theta$ cinsinden ve $\sin 3\theta$ ifadesini $\sin\theta$ cinsinden bir polinom olarak yazın.
:::
