---
title: Çözümler
source: content/S17-functions-and-graphs/05-composite-functions/solutions.md
source_hash: "1bce0ee2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fcomp-row
1. $f(3) = 1$, bu yüzden $(g \circ f)(3) = g(1) = 2$. $g(3) = 12$, bu yüzden $(f \circ g)(3) = f(12) = 19$. $(g \circ f)(x) = (2x - 5)^2 + (2x - 5) = 4x^2 - 18x + 20$.
2. $f \circ f$: $1 \mapsto 3$, $2 \mapsto 3$, $3 \mapsto 3$, $4 \mapsto 2$. $g \circ g$: $1 \mapsto 4$, $2 \mapsto 4$, $3 \mapsto 1$, $4 \mapsto 4$.
3. $(g \circ f)(2) = g(3) = 1$ ve $(f \circ g)(4) = f(2) = 3$.
4. $f(3x) - 1 = \big(s_{-1} \circ (f \circ m_3)\big)(x)$.
:::

::: answer chk:fcomp-order
1. $(f \circ g)(x) = 2(x - 3) = 2x - 6$ ve $(g \circ f)(x) = 2x - 3$. $-6 \ne -3$ olduğu için hiçbir $x$ için eşit olmazlar.
2. Evet. $b(c - 1) = 3 \cdot (-3) = -9$ ve $d(a - 1) = (-3) \cdot 3 = -9$. İki bileşke de $-8x - 9$'dur.
3. $x \ne -1$ için $(h \circ g \circ f)(x) = \frac{1}{(x + 1)^2}$ ve $x \ne 0$ için $(f \circ g \circ h)(x) = \frac{1}{x^2} + 1$.
:::

::: answer chk:fcomp-domain
1. $9 - x^2 \ge 0$ koşulu $[-3, 3]$ aralığını verir. $x^2 - 9 \ne 0$ koşulu $\pm 3$ dışındaki bütün $x$ değerlerini verir.
2. Tanım kümesi $[1, \infty)$'dur ve orada $(g \circ f)(x) = (x - 1) + 1 = x$ olur. Grafik, $y = x$ doğrusu üzerinde $(1, 1)$ noktasından başlayıp sağa doğru uzanan ışındır.
3. İçteki $x^2 + 16$ fonksiyonunun görüntü kümesi $[16, \infty)$'dur, bu yüzden $\sqrt{x^2 + 16}$ fonksiyonunun görüntü kümesi $[4, \infty)$ olur. $x^4 - 2x^2$ için $u = x^2 \ge 0$ alın ve $g(u) = (u - 1)^2 - 1$ yazın. $u = 1$ tepe noktasına $x = \pm 1$ için ulaşılır, bu yüzden görüntü kümesi $[-1, \infty)$'dur.
:::

::: answer chk:fcomp-split
1. $f(x) = 3x - 2$ ve $g(u) = \sqrt u$; $f(x) = x^2 + 1$ ve $g(u) = u^3$; $f(x) = x + 5$ ve $g(u) = \frac2u$.
2. $B(x) = x + 1$ ve $A(u) = -2u + 3$.
3. $(u - 1)(u - 9) = 0$ denklemi $x = \pm 1$ ve $x = \pm 3$ değerlerini verir. $(u + 2)(u - 1) = 0$ denklemi, $u = x^2 \ge 0$ olduğu için yalnızca $u = 1$ verir, yani $x = \pm 1$.
:::

::: answer chk:fcomp-iterate
1. $f^2(x) = 3 - (3 - x) = x$. Yani $n$ çift sayı olduğunda $f^n$ birim fonksiyondur ve $f^{100}(5) = 5$.
2. $x^2 - 6 = x$ denklemi $(x - 3)(x + 2) = 0$ verir, yani 3 ve $-2$. $\frac x4 + 3 = x$ denklemi $x = 4$ verir.
3. $p = \frac{2}{1 - 1/3} = 3$ ve $f^n(0) = 3 + \frac{0 - 3}{3^n} = 3 - \frac{3}{3^n}$.
:::

## Alıştırmalar

::: solution exr:fcomp-values
(a) $g(5) = 26$ (b) $f(10) = 19$ (c) $f(5) = 9$ (d) $g(2) = 5$ (e) $f(5) = 9$ (f) $g(-1) = 2$
:::

::: solution exr:fcomp-formulas
$(g \circ f)(x) = (3x + 2)^2 - 1 = 9x^2 + 12x + 3$. $(f \circ g)(x) = 3(x^2 - 1) + 2 = 3x^2 - 1$. $(f \circ f)(x) = 3(3x + 2) + 2 = 9x + 8$. $(g \circ g)(x) = (x^2 - 1)^2 - 1 = x^4 - 2x^2$.
:::

::: solution exr:fcomp-table
(a) $g \circ f$: $1 \mapsto 3$, $2 \mapsto 2$, $3 \mapsto 1$, $4 \mapsto 4$. $f \circ g$: $1 \mapsto 1$, $2 \mapsto 2$, $3 \mapsto 4$, $4 \mapsto 3$. $f \circ f$: $1 \mapsto 4$, $2 \mapsto 3$, $3 \mapsto 2$, $4 \mapsto 1$.

(b) $f \circ f$, 1 ile 4'ü ve 2 ile 3'ü birbiriyle değiştirir. Bu yüzden $f^4 = (f \circ f) \circ (f \circ f)$ her $x$'i yine kendisine götürür: $x = 1, 2, 3, 4$ için $f^4(x) = x$.
:::

::: solution exr:fcomp-graph-read
$(f \circ g)(0) = f(4) = 2$, $(f \circ g)(4) = f(2) = 3$, $(g \circ f)(2) = g(3) = 1$, $(f \circ f)(0) = f(1) = 2$ ve $(g \circ g)(1) = g(2) = 0$.
:::

::: solution exr:fcomp-fixed
(a) $x^2 - 2x = x$ denklemi $x(x - 3) = 0$ verir: 0 ve 3. (b) $3x - 4 = x$ denklemi 2 verir. (c) $\frac1x = x$ denklemi $x^2 = 1$ verir: $-1$ ve 1. (d) $x^3 = x$ denklemi $x(x - 1)(x + 1) = 0$ verir: $-1$, 0 ve 1.
:::

::: solution exr:fcomp-iterate-values
(a) $f(2) = 4$, $f^2(2) = f(4) = 10$ ve $f^3(2) = f(10) = 28$.

(b) $f^2(x) = 3(3x - 2) - 2 = 9x - 8$ ve $f^3(x) = 3(9x - 8) - 2 = 27x - 26$. Ama $\big(f(x)\big)^2 = 9x^2 - 12x + 4$ başka bir fonksiyondur: $x = 0$ için birincisi $-8$, ikincisi 4'tür.
:::

::: solution exr:fcomp-domain
(a) $(g \circ f)(x) = \frac{1}{\sqrt x - 4}$. $x \ge 0$ ve $\sqrt x \ne 4$ olmalıdır, bu yüzden tanım kümesi $[0, 16) \cup (16, \infty)$'dur. $(f \circ g)(x) = \sqrt{\frac{1}{x - 4}}$. $x \ne 4$ ve $\frac{1}{x - 4} \ge 0$ olmalıdır, bu yüzden tanım kümesi $(4, \infty)$'dur.

(b) $(g \circ f)(x) = (\sqrt{x - 1})^2 = x - 1$ ve tanım kümesi $[1, \infty)$'dur. $(f \circ g)(x) = \sqrt{x^2 - 1}$ ve tanım kümesi $|x| \ge 1$, yani $(-\infty, -1] \cup [1, \infty)$'dur.
:::

::: solution exr:fcomp-decompose
(a) $f(x) = x^2 - 3x$ ve $g(u) = u^4$. (b) $f(x) = 5 - 2x$ ve $g(u) = \sqrt u$. (c) $f(x) = x^2 + 1$ ve $g(u) = \frac{1}{u^3}$. (d) $f(x) = x + 1$ ve $g(u) = u^2 + 3u - 2$. (e) $f(x) = x - 2$, $g(u) = 1 + u^2$ ve $h(v) = \sqrt v$, yani fonksiyon $h \circ g \circ f$'dir. Başka cevaplar da mümkündür.
:::

::: solution exr:fcomp-commute
(a) $a = 2$ ve $b = 1$ ile @prop:fcomp-linear-commute uyarınca koşul $1 \cdot (c - 1) = d \cdot 1$'dir, yani $d = c - 1$. Fonksiyonlar, her $c$ için $g(x) = cx + c - 1$ biçimindedir; örneğin $3x + 2$ ve $-x - 2$.

(b) $g(-1) = -c + c - 1 = -1$. Nedeni: $g$, $f$ ile yer değiştirsin. O zaman $f(-1) = -1$ olduğu için $f(g(-1)) = g(f(-1)) = g(-1)$ olur. Yani $g(-1)$, $f$'nin bir sabit noktasıdır. @thm:fcomp-linear-iterate uyarınca $f$'nin tek sabit noktası $-1$'dir, bu yüzden $g(-1) = -1$.
:::

::: solution exr:fcomp-range
(a) İçteki $x^2 + 9$ fonksiyonunun görüntü kümesi $[9, \infty)$'dur, bu yüzden $\sqrt{x^2 + 9}$ fonksiyonunun görüntü kümesi $[3, \infty)$ olur.

(b) İçteki $x^2 + 4$ fonksiyonunun görüntü kümesi $[4, \infty)$'dur. $u \ge 4$ için $0 < \frac1u \le \frac14$ olur ve $\left(0, \frac14\right]$ içindeki her $y$, $u = \frac1y \ge 4$ için $\frac1u$'dur. Görüntü kümesi $\left(0, \frac14\right]$ aralığıdır.

(c) $u = x^2 \ge 0$ ile dıştaki fonksiyon $u^2 - 4u + 1 = (u - 2)^2 - 3$ olur. $u = 2$ tepe noktasına $x = \pm\sqrt 2$ için ulaşılır ve her $u \ge 0$ değeri oluşur. Yani görüntü kümesi $[-3, \infty)$'dur.

(d) $u = x^2 \ge 0$ ile dıştaki fonksiyon $(u + 2)^2 - 3$ olur. $u \ge 0$ için en az $4 - 3 = 1$ olur ve her $y \ge 1$ değerine $u = \sqrt{y + 3} - 2 \ge 0$ için ulaşılır. Görüntü kümesi $[1, \infty)$'dur.
:::

::: solution exr:fcomp-solve
(a) $u = x^2 + x$ alın. O zaman $u^2 - 8u + 12 = (u - 2)(u - 6) = 0$ olur. $x^2 + x = 2$ denklemi $(x - 1)(x + 2) = 0$ verir, $x^2 + x = 6$ denklemi $(x - 2)(x + 3) = 0$ verir. Çözümler $-3$, $-2$, 1 ve 2'dir.

(b) $u = x^2$ ile $(u - 9)(u + 2) = 0$. $u = -2$ kökü ulaşılamaz bir değerdir ve $x^2 = 9$ denklemi $x = \pm 3$ verir.

(c) Tanım kümesi $x \ge 0$'dır. $u = \sqrt x$ alın, yani $x = u^2$ olur ve $u^2 - 5u + 6 = (u - 2)(u - 3) = 0$ elde edilir. O zaman $\sqrt x = 2$ ya da $\sqrt x = 3$ olur, yani $x = 4$ ya da $x = 9$. Kontrol: $4 - 10 + 6 = 0$ ve $9 - 15 + 6 = 0$.
:::

::: solution exr:fcomp-parity
(a) Her $x$ için $(g \circ f)(-x) = g(f(-x)) = g(-f(x)) = g(f(x)) = (g \circ f)(x)$. İkinci adımda $f$'nin tek olduğu, üçüncü adımda $g$'nin çift olduğu kullanılır.

(b) $(g \circ f)(x) = |x^3| - 1 = |x|^3 - 1$ ve $|-x|^3 - 1 = |x|^3 - 1$. Yani fonksiyon çifttir.

(c) $(g \circ f)(x) = x^3 + 1$. Bu fonksiyonun $-1$'deki değeri 0'dır. Bu değer, 1'deki değeri olan 2'den ve $-2$'den farklıdır. Yani fonksiyon ne çifttir ne de tektir.
:::

::: solution exr:fcomp-linear-iterate
(a) $p = \frac{4}{1 - 1/3} = 6$.

(b) @thm:fcomp-linear-iterate uyarınca $f^n(0) - 6 = \frac{0 - 6}{3^n}$, yani $f^n(0) = 6 - \frac{6}{3^n}$.

(c) $\frac{6}{3^n} < 0.01$ olmalıdır, yani $3^n > 600$. $3^5 = 243$ ve $3^6 = 729$ olduğu için en küçük $n$ değeri 6'dır.
:::

::: solution exr:fcomp-tank
(a) $f(w) = 0.9w + 50$. Sabit nokta $p = \frac{50}{1 - 0.9} = 500$'dür.

(b) $f^n(300) - 500 = 0.9^n (300 - 500)$, yani $n$ hafta sonra havuzda $500 - 200 \cdot 0.9^n$ litre bulunur. $n = 4$ için: $500 - 200 \cdot 0.6561 = 368.78$ litre.

(c) $200 \cdot 0.9^n < 50$ olmalıdır, yani $0.9^n < 0.25$. $0.9^{13} = 0.254\dots$ ve $0.9^{14} = 0.228\dots$ olduğu için cevap 14 haftadır.
:::

::: hint exr:fcomp-inner
(a) $2f(x) + 3 = 4x^2 + 1$ denklemi $f(x) = 2x^2 - 1$ verir. (b) Sağ tarafı $u = 2x + 3$ cinsinden yazın: $4x^2 + 12x + 10 = (2x + 3)^2 + 1$, yani $f(u) = u^2 + 1$. (c) Hayır. $x = 2$ ile $x = -2$'yi karşılaştırın: ikisi de $f(4)$ değerini verir.
:::

::: hint exr:fcomp-involution
(a) $f(f(x))$ ifadesinin payını ve paydasını $x - 1$ ile çarpın. Ayrıca $f(f(x))$ tanımlı olsun diye her $x$ için $f(x) \ne 1$ olduğunu kontrol edin. (b) $f(f(x)) = a^2 x + ab + b$. $a^2 = 1$ ve $b(a + 1) = 0$ olmalıdır. Cevaplar $f(x) = x$ ve her $b$ için $f(x) = -x + b$'dir.
:::

::: hint exr:fcomp-cycle
(a) 2 ve $-1$. (b) İki tarafı açın: ikisi de $x^4 - 4x^2 - x + 2$ olur. (c) $x^2 + x - 1$ ifadesinin kökleri $\frac{-1 \pm \sqrt 5}{2}$'dir. Bu kökler için $x^2 = 1 - x$ eşitliğini kullanarak $f(x) = -1 - x$ hesaplayın.
:::

::: hint exr:fcomp-heron
(a) $f(x) - \sqrt 2 = \frac{x^2 + 2 - 2\sqrt 2\, x}{2x}$ yazın. (b) (a)'daki sağ taraf en az 0'dır. (c) Bütün $x_n$ değerleri 1'den büyüktür, bu yüzden $x_{n + 1} - \sqrt 2 < \frac{(x_n - \sqrt 2)^2}{2}$. $x_1 - \sqrt 2 < 0.09$ ile başlayın.
:::

::: hint exr:fcomp-nested-abs
(a) Her adım, Bölüm 2 ve 4'teki bir öteleme ya da katlamadır. Son grafiğin sıfırları $\pm 2$ ve 0'dır, tepeleri $(\pm 1, 1)$ noktalarıdır. (b) Dıştan içe doğru çözün: $\big||x| - 1\big| - 1 = \pm\frac12$, sonra $|x| - 1 = \pm\frac32$ ya da $\pm\frac12$. Altı çözüm vardır: $\pm\frac12$, $\pm\frac32$ ve $\pm\frac52$.
:::

::: hint exr:fcomp-dedekind
(a) Listede $N + 1$ terim vardır, ama $S$ kümesinde yalnızca $N$ eleman vardır. (b) (a)'daki $i < j$ değerlerini alın. $i \ge 1$ ise $f\big(f^{i - 1}(x)\big) = f\big(f^{j - 1}(x)\big)$ eşitliğine birebir olma özelliğini uygulamak iki indisi de 1 azaltır. Bunu $i = 0$ olana kadar tekrarlayın ve $k = j - i$ alın. (c) Her $x$ için (b)'den bir $k_x$ seçin ve $m$, bütün $k_x$ değerlerinin çarpımı olsun. (d) $f(1) = f(2) = f(3) = 1$ olan fonksiyon.
:::
