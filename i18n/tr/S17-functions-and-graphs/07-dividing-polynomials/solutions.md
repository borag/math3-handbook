---
title: Çözümler
source: content/S17-functions-and-graphs/07-dividing-polynomials/solutions.md
source_hash: "1da933ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pdiv-long
1. Adımlar önce $x$'i (ara kalan $2x + 10$), sonra 2'yi (ara kalan 0) verir. Bölüm $x + 2$, kalan 0'dır.
2. Bölüm $x^2 + 3x + 2$, kalan 5'tir. Kontrol: $(x - 1)\left(x^2 + 3x + 2\right) + 5 = x^3 + 2x^2 - x + 3$.
3. Her kuvvetin kendi sütunu olmalıdır. Sıfırlar yazılmazsa $-8$ yanlış sütuna girer.
4. Hayır. $x^2$ kısmının derecesi 2'dir ve bu, $x + 1$'in derecesi olan 1'den küçük değildir. Bir bölme adımı daha $x^2 = (x + 1)(x - 1) + 1$ verir, yani $x^3 + 2x^2 = (x + 1)\left(x^2 + x - 1\right) + 1$.
:::

::: answer chk:pdiv-theorem
1. Evet: kalan 0 olabilir. Bu, kalansız bir bölmedir. Bölüm $x$, kalan 0'dır; yani $x^3 + x$, $x^2 + 1$ polinomuna tam bölünür.
2. $\left(x^2 - 1\right)\left(x^2 + 1\right) = x^4 - 1$ olduğundan $x^4 + 3 = \left(x^2 - 1\right)\left(x^2 + 1\right) + 4$ olur. Bölüm $x^2 + 1$, kalan 4'tür.
3. @prop:pdiv-quotient-degree uyarınca derece $7 - 3 = 4$, baş katsayı $\frac{6}{2} = 3$'tür.
4. $x^2 + 1$ için evet, çünkü derecesi olan 1, 2'den küçüktür. $x - 1$ için hayır, çünkü $x - 1$ ile bölmenin kalanı 0'dır ya da derecesi 0'dır.
:::

::: answer chk:pdiv-synthetic
1. Üst satır $1, 4, -3, -10$ ve $a = 2$'dir. Alt satır $1$, $4 + 2 = 6$, $-3 + 12 = 9$, $-10 + 18 = 8$ olur. Bölüm $x^2 + 6x + 9$, kalan 8'dir.
2. $-5$ sayısı, çünkü $x + 5 = x - (-5)$.
3. Üst satır $2, 0, -1, 3$ ve $a = -1$'dir. Alt satır $2, -2, 1, 2$ olur. Bölüm $2x^2 - 2x + 1$, kalan 2'dir.
4. $x - \frac{1}{3}$ ile bölün: alt satır $3$, $5 + 1 = 6$, $-2 + 2 = 0$ olur. Yani $Q = 3x + 6$ ve $r = 0$. @prop:pdiv-linear-divisor uyarınca $3x - 1$ ile bölmede bölüm $\frac{1}{3}Q = x + 2$, kalan 0'dır: $3x^2 + 5x - 2 = (3x - 1)(x + 2)$.
:::

::: answer chk:pdiv-fractions
1. $\frac{3}{x + 1}$ ve $\frac{x^2}{x^3 - 1}$ basittir. $\frac{x + 1}{x + 3}$ basit değildir, çünkü pay ile paydanın derecesi aynıdır. $\frac{5}{1}$ de basit değildir: iki derece de 0'dır.
2. $3x + 7 = 3(x + 2) + 1$ olduğundan $x \ne -2$ için $\frac{3x + 7}{x + 2} = 3 + \frac{1}{x + 2}$ olur.
3. $x^3 + x = x\left(x^2 + 1\right) + 0$ olduğundan her $x$ için $\frac{x^3 + x}{x^2 + 1} = x$ olur. Basit kısım 0'dır.
4. $\frac{2n + 3}{n + 1} = 2 + \frac{1}{n + 1}$. Bu, ancak ve ancak $n + 1$ sayısı 1 ya da $-1$ ise, yani $n = 0$ ya da $n = -2$ ise tam sayıdır. Değerler 3 ve 1'dir.
:::

::: answer chk:pdiv-gcd
1. $x^2 + x - 2 = 1 \cdot \left(x^2 - 1\right) + (x - 1)$ ve $x^2 - 1 = (x + 1)(x - 1) + 0$. Yani en büyük ortak bölen $x - 1$'dir.
2. Aynı yöntemle: $x^2 - 5x + 6 = 1 \cdot \left(x^2 - 7x + 12\right) + (2x - 6)$ ve $x^2 - 7x + 12 = (x - 3)(x - 4)$, $2x - 6 = 2(x - 3)$ polinomuna tam bölünür. Yani en büyük ortak bölen $x - 3$'tür ve tek ortak kök 3'tür.
3. Doğru, @prop:pdiv-common-roots uyarınca: bir ortak kök, en büyük ortak bölen olan 1'in de kökü olurdu, ama 1'in kökü yoktur.
4. Hayır. Bu, en büyük dereceli bir ortak bölendir ama monik değildir. En büyük ortak bölen $x - 1$'dir.
:::

## Alıştırmalar

::: solution exr:pdiv-long-basic
(a) $x^2 + 8x + 15 = (x + 3)(x + 5)$: bölüm $x + 5$, kalan 0'dır.

(b) Adımlar $x^2$, sonra $-2x$, sonra 3 verir: bölüm $x^2 - 2x + 3$, kalan 1'dir.

(c) $2x^3 + x^2 + 0x - 5$ yazın. Ara kalanlar $5x^2 + 0x - 5$, sonra $10x - 5$, sonra 15'tir. Bölüm $2x^2 + 5x + 10$, kalan 15'tir.

(d) $x^3 + 0x^2 + 0x + 27$ yazın. Bölüm $x^2 - 3x + 9$, kalan 0'dır; yani $x^3 + 27 = (x + 3)\left(x^2 - 3x + 9\right)$.
:::

::: solution exr:pdiv-synthetic-basic
(a) Üst satır $1, -4, 1, 6$, $a = 2$: alt satır $1, -2, -3, 0$. Bölüm $x^2 - 2x - 3$, kalan 0'dır.

(b) Üst satır $2, 0, -1, 0, 3$, $a = -1$: alt satır $2, -2, 1, -1, 4$. Bölüm $2x^3 - 2x^2 + x - 1$, kalan 4'tür.

(c) Üst satır $1, 0, 0, 0, 0, -1$, $a = 1$: alt satır $1, 1, 1, 1, 1, 0$. Bölüm $x^4 + x^3 + x^2 + x + 1$, kalan 0'dır.
:::

::: solution exr:pdiv-check
$(x - 1)\left(3x^2 + x + 2\right) = 3x^3 + x^2 + 2x - 3x^2 - x - 2 = 3x^3 - 2x^2 + x - 2$ ve $-2 - 3 = -5$. Bölüm $3x^2 + x + 2$, kalan $-3$'tür. Nedeni @thm:pdiv-division içindeki teklik özelliğidir, çünkü $-3$ sayısının derecesi 0'dır ve 1'den küçüktür.
:::

::: solution exr:pdiv-which-remainder
Bölenin derecesi 2'dir, bu yüzden kalan 0'dır ya da derecesi 0 veya 1'dir. Yani (a), (b) ve (d) kalan olabilir. (c) ve (e) olamaz.
:::

::: solution exr:pdiv-proper-form
(a) $x^2 + 3x + 5 = (x + 1)(x + 2) + 3$, yani kesir $x + 2 + \dfrac{3}{x + 1}$ olur.

(b) $2, -1, 0$ için $x - 3$ ile Horner yöntemi $2, 5, 15$ verir. Yani kesir $2x + 5 + \dfrac{15}{x - 3}$ olur.

(c) $x^3 + 2 = \left(x^2 + 1\right)x + (2 - x)$, yani kesir $x + \dfrac{2 - x}{x^2 + 1}$ olur.
:::

::: solution exr:pdiv-degrees
(a) @prop:pdiv-quotient-degree uyarınca bölümün derecesi $9 - 4 = 5$, baş katsayısı $\frac{6}{3} = 2$'dir.

(b) Kalan 0'dır ya da derecesi 0, 1, 2 veya 3'tür.

(c) $p$ polinomunun derecesi 9, 10'dan küçüktür; bu yüzden bölüm 0, kalan $p$'dir.
:::

::: solution exr:pdiv-quadratic-divisor
(a) $x^4 + 2x^3 + 0x^2 - x + 1$ yazın. Önce $x^2$: $x^4 + x^3 - x^2$ çıkarılır ve $x^3 + x^2 - x + 1$ kalır. Sonra $x$: $x^3 + x^2 - x$ çıkarılır ve 1 kalır. Bölüm $x^2 + x$, kalan 1'dir. Kontrol: $\left(x^2 + x - 1\right)\left(x^2 + x\right) + 1 = x^4 + 2x^3 - x + 1$.

(b) Önce $2x$: $2x^3 + 2x^2 + 2x$ çıkarılır ve $-x^2 - 2x + 3$ kalır. Sonra $-1$: $-x^2 - x - 1$ çıkarılır ve $-x + 4$ kalır. Bölüm $2x - 1$, kalan $4 - x$'tir.
:::

::: solution exr:pdiv-linear-divisor
(a) $x - \frac{1}{2}$ ile bölün: üst satır $4, -2, 6, -1$, alt satır $4, 0, 6, 2$. Yani $Q = 4x^2 + 6$ ve $r = 2$. $2x - 1$ ile bölmede bölüm $\frac{1}{2}Q = 2x^2 + 3$, kalan 2'dir.

(b) $a = -\frac{1}{2}$ ile $x + \frac{1}{2}$'ye bölün: üst satır $2, -3, 4$, alt satır $2, -4, 6$. Yani $Q = 2x - 4$ ve $r = 6$. $2x + 1$ ile bölmede bölüm $x - 2$, kalan 6'dır.
:::

::: solution exr:pdiv-two-ways
Yazılı bölme: ara kalanlar $2x^2 + 3x + 5$, $x + 5$ ve 4'tür. $a = -1$ ile Horner yöntemi: üst satır $1, 3, 3, 5$, alt satır $1, 2, 1, 4$. Açılım: $(x + 1)^3 = x^3 + 3x^2 + 3x + 1$, yani $x^3 + 3x^2 + 3x + 5 = (x + 1)(x + 1)^2 + 4$. Üçü de $x^2 + 2x + 1$ bölümünü ve 4 kalanını verir. Polinom bir küpe yakın olduğu için burada en hızlısı açılımdır.
:::

::: solution exr:pdiv-find-k
(a) Üst satır $1, k, -4, 12$ ve $a = 2$. Alt satır $1$, $k + 2$, $-4 + 2(k + 2) = 2k$ ve $12 + 4k$ olur. $12 + 4k$ kalanı $k = -3$ için 0'dır.

(b) $k = -3$ için alt satır $1, -1, -6, 0$ olur. Yani $x^3 - 3x^2 - 4x + 12 = (x - 2)\left(x^2 - x - 6\right) = (x - 2)(x - 3)(x + 2)$.
:::

::: solution exr:pdiv-integer-values
$n^2 + 2n + 5 = (n + 1)^2 + 4$ olduğundan $n \ne -1$ için kesir $n + 1 + \dfrac{4}{n + 1}$ olur. Bu, ancak ve ancak $n + 1$ sayısı 4'ü bölerse, yani $n + 1 \in \{1, -1, 2, -2, 4, -4\}$ ise tam sayıdır. Yani $n \in \{0, -2, 1, -3, 3, -5\}$. $n = -1$ için kesrin değeri yoktur.
:::

::: solution exr:pdiv-gcd-compute
(a) $x^3 - 1 = x\left(x^2 - 1\right) + (x - 1)$ ve $x^2 - 1 = (x + 1)(x - 1) + 0$. En büyük ortak bölen $x - 1$'dir.

(b) $x^4 - 1 = (x - 2)\left(x^3 + 2x^2 + 2x + 1\right) + \left(2x^2 + 3x + 1\right)$. Sonra $x^3 + 2x^2 + 2x + 1 = \left(\frac{1}{2}x + \frac{1}{4}\right)\left(2x^2 + 3x + 1\right) + \frac{3}{4}(x + 1)$. $\frac{3}{4}(x + 1)$ yerine $x + 1$ alırız. Sonra $2x^2 + 3x + 1 = (x + 1)(2x + 1) + 0$. En büyük ortak bölen $x + 1$'dir.
:::

::: solution exr:pdiv-common-root
Fark $\left(x^3 - 3x + 2\right) - \left(x^3 - x^2 - x + 1\right) = x^2 - 2x + 1$ olur; yani ilk bölmenin bölümü 1, kalanı $x^2 - 2x + 1$'dir. Sonra $x^3 - x^2 - x + 1 = (x + 1)\left(x^2 - 2x + 1\right) + 0$. Yani en büyük ortak bölen $x^2 - 2x + 1 = (x - 1)^2$'dir. Tek kökü 1'dir; bu yüzden @prop:pdiv-common-roots uyarınca tek ortak kök 1'dir.
:::

::: solution exr:pdiv-close-line
(a) Fark $\frac{2}{x - 1}$'dir ve $x > 1$ için pozitiftir. Bu, ancak ve ancak $x - 1 > 200$, yani $x > 201$ ise $0.01$'den küçüktür.

(b) $\frac{2x + 3}{x + 1} - 2 = \frac{1}{x + 1}$ ve $x > -1$ için pozitiftir. Bu, ancak ve ancak $x + 1 > 1000$, yani $x > 999$ ise $0.001$'den küçüktür.
:::

::: hint exr:pdiv-same-remainder
$p = d\,q_1 + r_1$ ve $s = d\,q_2 + r_2$ yazın. Sonra $p - s = d\,(q_1 - q_2) + (r_1 - r_2)$ olur ve $r_1 - r_2$ ya 0'dır ya da derecesi $d$'nin derecesinden küçüktür. @thm:pdiv-division içindeki teklik özelliği uyarınca $r_1 - r_2$, $p - s$ polinomunun kalanıdır. Yani $p - s$, ancak ve ancak $r_1 - r_2 = 0$ ise $d$ polinomuna tam bölünür.
:::

::: solution exr:pdiv-high-power
$y = x^2$ ile $x^{100} - 1 = y^{50} - 1$ polinomu $y - 1 = x^2 - 1$ polinomuna tam bölünür. Yani bir $Q$ polinomu için $x^{100} = \left(x^2 - 1\right)Q(x) + 1$ olur. Kalan 1'dir. Sonra $x^{101} = \left(x^2 - 1\right)x\,Q(x) + x$, yani $x^{101}$'in kalanı $x$'tir.
:::

::: solution exr:pdiv-find-ab
$x^4 + 0x^3 + ax^2 + 0x + b$ polinomunu $x^2 + x + 1$'e yazılı bölmeyle bölmek, bölümün $x^2$, $-x$ ve $a$ terimlerini, ara kalanları da $-x^3 + (a - 1)x^2 + b$, sonra $ax^2 + x + b$, sonra $(1 - a)x + (b - a)$ olarak verir. Bölme, ancak ve ancak $1 - a = 0$ ve $b - a = 0$ ise geriye bir şey bırakmaz. Yani $a = 1$ ve $b = 1$.
:::

::: solution exr:pdiv-combination
(a) $x^2 + 1 = (x + 1)(x - 1) + 2$. Yani $2 = \left(x^2 + 1\right) - (x - 1)(x + 1)$ ve
$$ 1 = \tfrac{1}{2}\left(x^2 + 1\right) - \tfrac{1}{2}(x - 1)(x + 1). $$
Yani $u(x) = \frac{1}{2}$ ve $v(x) = -\frac{1}{2}(x - 1)$ uygundur.

(b) $a$ ortak kökünde (a)'nın sol tarafı $u(a) \cdot 0 + v(a) \cdot 0 = 0$ olurdu, 1 değil.
:::

::: solution exr:pdiv-proper-bound
(a) $(|x| - 1)^2 \ge 0$ eşitsizliği $x^2 - 2|x| + 1 \ge 0$ verir, yani $x^2 + 1 \ge 2|x|$. $2\left(x^2 + 1\right) > 0$ ile bölün: $\frac{|x|}{x^2 + 1} \le \frac{1}{2}$.

(b) $x \ne 0$ için $x^2 + 1 > x^2$ olduğundan $\frac{|x|}{x^2 + 1} < \frac{|x|}{x^2} = \frac{1}{|x|}$ olur. $|x| > 100$ için bu, $\frac{1}{100}$'den küçüktür.
:::

::: solution exr:pdiv-cube-trick
$x^3 - 1 = (x - 1)\left(x^2 + x + 1\right)$ ve $y^k - 1$ polinomu $y - 1$ polinomuna tam bölündüğü için her $x^{3k} - 1$, $x^2 + x + 1$ polinomuna tam bölünür. Şimdi şunu yazın:
$$ x^{100} = x\left(x^{99} - 1\right) + x, \quad x^{50} = x^2\left(x^{48} - 1\right) + x^2, \quad x^{10} = x\left(x^9 - 1\right) + x. $$
99, 48 ve 9 sayıları 3'ün katı olduğundan parantezler $x^2 + x + 1$ polinomuna tam bölünür. Yani
$$ \begin{aligned} x^{100} + x^{50} + x^{10} + 1 &= (\text{şu polinomun bir katı: } x^2 + x + 1) + x + x^2 + x + 1 \\ &= (\text{şu polinomun bir katı: } x^2 + x + 1) + \left(x^2 + x + 1\right) + x. \end{aligned} $$
Kalan $x$'tir, çünkü derecesi olan 1, 2'den küçüktür.
:::
