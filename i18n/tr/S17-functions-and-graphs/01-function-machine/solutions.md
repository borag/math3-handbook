---
title: Çözümler
source: content/S17-functions-and-graphs/01-function-machine/solutions.md
source_hash: "8231fd64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dom-machine
1. $f(x) = 3(x - 4)$. O zaman $f(0) = -12$ ve $f(-1) = -15$. $3(x - 4) = 0$ denkleminden $x = 4$ buluruz.
2. Yalnızca (a) bir fonksiyondur. (b) içinde 1'den iki ok çıkar. (c) içinde 2'den hiç ok çıkmaz.
3. $5 - 2x = 11$ denkleminden $x = -3$ buluruz. Her $y$ için $x = \frac{5 - y}{2}$ girdisi $f(x) = y$ verir. Bu, $m = -2$ ile @prop:dom-linear-range sonucudur.
4. Evet. Her $x$ için $(x - 1)(x + 1) + 1 = x^2 - 1 + 1 = x^2$ olur ve tanım kümeleri ile değer kümeleri aynıdır.
:::

::: answer chk:dom-notation
1. $g(2) = -1$, $g(-2) = -1$, $g(0.5) = 2.75$ ve $g(a - 1) = 3 - (a^2 - 2a + 1) = -a^2 + 2a + 2$.
2. $f(1 + 4) = f(5) = 15$ ama $f(1) + f(4) = 7 + 13 = 20$. $2x + 5$ kuralında $c = 5 \ne 0$ olduğu için @prop:dom-additive uyarınca fark her ikili için $-c = -5$ olur.
3. $\frac{3(x + h)^2 - 3x^2}{h} = \frac{6xh + 3h^2}{h} = 6x + 3h$.
4. $3 - x^2 = -6$ denkleminden $x^2 = 9$ olur, yani $x = 3$ ya da $x = -3$. $3 - x^2 = 4$ denkleminden $x^2 = -1$ olur ve bunun gerçek sayı çözümü yoktur, bu yüzden hiçbir girdi 4 vermez.
:::

::: answer chk:dom-graph
1. $f(1) = -1$, $f(-2) = 5$, $f(0) = -3$ ve $f(-1) = -1$. Demek ki $(1, -1)$, $(-2, 5)$ ve $(-1, -1)$ grafiğin üzerindedir, $(0, 3)$ değildir.
2. $x = 2$ doğrusu bir fonksiyonun grafiği değildir: $x = 2$ düşey doğrusu onunla sonsuz sayıda noktada kesişir. $y = 2$ doğrusu, her $x$ için değeri 2 olan fonksiyonun grafiğidir.
3. Hayır: $x = 3$ doğrusu $y^2 = x + 1$ eğrisiyle $(3, 2)$ ve $(3, -2)$ noktalarında kesişir. Alt yarı testi geçer. O, tanım kümesi $[-1, \infty)$ olan $x \mapsto -\sqrt{x + 1}$ fonksiyonunun grafiğidir.
4. Bir çözüm. $x \le 3$ için grafik $y = 2$ doğrusunun altında kalır, $x > 3$ için ise hep yükselir. $f(3) = 0$ ve $f(4) = 7.5$ olduğundan $y = 5$ yatay doğrusu grafikle yalnızca bir kez, $x = 3$ ile $x = 4$ arasında kesişir.
:::

::: answer chk:dom-domain
1. (a) $(-2, 5]$ (b) $[0, \infty)$ (c) $(-\infty, -1)$.
2. (a) $2x + 1 \ne 0$: $\left(-\infty, -\frac12\right) \cup \left(-\frac12, \infty\right)$. (b) $2x - 6 \ge 0$: $[3, \infty)$. (c) $4 - x > 0$: $(-\infty, 4)$.
3. $x^2 - 9 = (x + 3)(x - 3) \ge 0$. @prop:dom-two-factors uyarınca en geniş tanım kümesi $(-\infty, -3] \cup [3, \infty)$ olur.
4. Uzunluk $12 - w$ olduğu için $A(w) = w(12 - w)$. İki kenar da pozitif olmalıdır, bu yüzden tanım kümesi $(0, 12)$ olur.
:::

::: answer chk:dom-range
1. $-1 \le x \le 2$ için $-6 \le -3x \le 3$ olur, yani $-1 \le 5 - 3x \le 8$. $-1 \le y \le 8$ için $x = \frac{5 - y}{3}$ girdisi $[-1, 2]$ içinde kalır. Görüntü kümesi $[-1, 8]$ olur.
2. @prop:dom-quadratic-range uyarınca $-2(x + 1)^2 + 7$ ifadesinin görüntü kümesi $(-\infty, 7]$ olur. Ayrıca $x^2 + 6x = (x + 3)^2 - 9$ ifadesinin görüntü kümesi $[-9, \infty)$ olur.
3. $-1 \le x \le 3$ için $0 \le x^2 \le 9$ olur. $0 \le y \le 9$ için $\sqrt{y}$ girdisi $[0, 3]$ içinde kalır. Görüntü kümesi $[0, 9]$ olur.
4. $\frac{2x}{x + 3} = y$ denklemini çözün: $2x = yx + 3y$, yani $x(2 - y) = 3y$. $y = 2$ için bu $0 = 6$ olur ve çözüm yoktur. $y \ne 2$ için $x = \frac{3y}{2 - y}$ olur ve $x = -3$ olsaydı $3y = 3y - 6$ çıkardı, bu yanlıştır. Görüntü kümesi $(-\infty, 2) \cup (2, \infty)$ olur.
:::

## Alıştırmalar

::: solution exr:dom-which
(a) Bir fonksiyondur: $1 \to 2$, $2 \to 4$, $3 \to 6$. Görüntü kümesi $\{2, 4, 6\}$ olur.

(b) Fonksiyon değildir: 4 girdisi 2'ye ve $-2$'ye, 1 girdisi 1'e ve $-1$'e gider.

(c) Bir fonksiyondur: her günün tek bir en yüksek sıcaklığı vardır. Görüntü kümesi yedi sıcaklığın kümesidir (iki günün sıcaklığı aynıysa daha az eleman olur).

(d) $A$'dan bir fonksiyon değildir: 3 elemanının çıktısı yoktur.
:::

::: solution exr:dom-values
$f(0) = 1$, $f(-2) = 4 + 6 + 1 = 11$, $f\left(\frac12\right) = \frac14 - \frac32 + 1 = -\frac14$, $f(-a) = a^2 + 3a + 1$ ve $f(a + 1) = a^2 + 2a + 1 - 3a - 3 + 1 = a^2 - a - 1$.
:::

::: solution exr:dom-on-graph
Her $x$ değerini $x^3 - 2x$ içine koyun: $8 - 4 = 4$, $-1 + 2 = 1$, $0$, $-8 + 4 = -4$, $\frac18 - 1 = -\frac78$. Demek ki $(2, 4)$, $(-2, -4)$ ve $\left(\frac12, -\frac78\right)$ grafiğin üzerindedir, $(-1, -1)$ ve $(0, -2)$ değildir.
:::

::: solution exr:dom-intervals
(a) $[-3, 2)$; $(-1, \infty)$; $(-\infty, 4]$; $(0, 1)$. (b) $-5 \le x \le 0$; $x > 2$; $x \le -1$; $-4 < x \le 4$.
:::

::: solution exr:dom-natural-basic
(a) $x \ne -3$: $(-\infty, -3) \cup (-3, \infty)$. (b) $4 - 2x \ge 0$, yani $x \le 2$: $(-\infty, 2]$. (c) $x - 1 > 0$: $(1, \infty)$. (d) $x \ge 0$ ve $x \ne 0$: $(0, \infty)$. (e) $x^2 + 4 \ge 4 > 0$, bu yüzden koşul yoktur: $\mathbb{R}$.
:::

::: solution exr:dom-vlt
(a) Fonksiyon grafiğidir. (b) Fonksiyon grafiği değildir: $x = -2$ doğrusunun kendisi onunla sonsuz sayıda noktada kesişir. (c) Fonksiyon grafiği değildir: $x = 0$ doğrusu onunla $(0, 1)$ ve $(0, -1)$ noktalarında kesişir. (d) Fonksiyon grafiğidir. (e) Fonksiyon grafiği değildir: $x = 0$ doğrusu onunla $(0, 1)$ ve $(0, -1)$ noktalarında kesişir.
:::

::: solution exr:dom-substitute
$f(x + 1) = 2(x + 1)^2 - (x + 1) = 2x^2 + 3x + 1$. $f(2x) = 8x^2 - 2x$. $f(x - 1) = 2x^2 - 5x + 3$, bu yüzden $f(x + 1) - f(x - 1) = 8x - 2$. Son olarak $2f(x) = 4x^2 - 2x$ olur ve $8x^2 - 2x = 4x^2 - 2x$ eşitliği yalnızca $4x^2 = 0$ için, yani $x = 0$ için doğrudur.
:::

::: solution exr:dom-sum-rule
(a) $f(a + b) = a^2 + 2ab + b^2 + 1$ ve $f(a) + f(b) = a^2 + b^2 + 2$. Bunlar ancak ve ancak $2ab + 1 = 2$, yani $2ab = 1$ ise eşittir.

(b) $a = 1$, $b = \frac12$: $f\left(\frac32\right) = \frac{13}{4}$ ve $f(1) + f\left(\frac12\right) = 2 + \frac54 = \frac{13}{4}$. Sağlamayan bir çift: $a = b = 1$ için $f(2) = 5$ ve $f(1) + f(1) = 4$.
:::

::: solution exr:dom-difference
(a) $\frac{2xh + h^2 - 3h}{h} = 2x + h - 3$. (b) $\frac{5h}{h} = 5$, doğrunun eğimi. (c) $\frac{1}{h}\left(\frac{1}{x + h} - \frac{1}{x}\right) = \frac{1}{h} \cdot \frac{x - (x + h)}{x(x + h)} = -\frac{1}{x(x + h)}$.
:::

::: solution exr:dom-natural-quadratic
(a) $(x - 2)(x - 3) \ge 0$: @prop:dom-two-factors uyarınca $(-\infty, 2] \cup [3, \infty)$. (b) $x^2 - x - 6 = (x - 3)(x + 2) \ne 0$: $-2$ ve $3$ dışındaki bütün gerçek sayılar, yani $(-\infty, -2) \cup (-2, 3) \cup (3, \infty)$. (c) $x \ge -2$ ve $x \ne 1$: $[-2, 1) \cup (1, \infty)$. (d) $9 - x^2 > 0$, yani $(x + 3)(x - 3) < 0$: $(-3, 3)$.
:::

::: solution exr:dom-range-linear
(a) $-1 \le x \le 2$ için: $-3 \le 3x \le 6$, yani $-5 \le 3x - 2 \le 4$. $-5 \le y \le 4$ için $x = \frac{y + 2}{3}$ girdisi $[-1, 2]$ içinde kalır. Görüntü kümesi $[-5, 4]$ olur.

(b) $0 < x \le 5$ için: $-5 \le -x < 0$, yani $-1 \le 4 - x < 4$. $-1 \le y < 4$ için $x = 4 - y$ girdisi $(0, 5]$ içinde kalır. Görüntü kümesi $[-1, 4)$ olur. 4 değeri eksiktir, çünkü 0 girdisi eksiktir.

(c) Her değer 7'dir, bu yüzden görüntü kümesi tek elemanlı $\{7\}$ kümesidir.
:::

::: solution exr:dom-range-quadratic
(a) $(x - 3)^2 + 1$: $[1, \infty)$. (b) $-(x - 1)^2 + 4$: $(-\infty, 4]$. (c) $[0, 4]$ üzerinde: $-3 \le x - 3 \le 1$, yani $0 \le (x - 3)^2 \le 9$ ve değerler $[1, 10]$ içinde kalır; $1 \le y \le 10$ için $3 - \sqrt{y - 1}$ girdisi $[0, 3]$ içinde kalır. Görüntü kümesi $[1, 10]$ olur. (d) $[4, 6]$ üzerinde: $1 \le x - 3 \le 3$, yani değerler $[2, 10]$ içinde kalır; $2 \le y \le 10$ için $3 + \sqrt{y - 1}$ girdisi $[4, 6]$ içinde kalır. Görüntü kümesi $[2, 10]$ olur.
:::

::: solution exr:dom-equal
(a) Eşit değildir: $\frac{x^2}{x}$ ifadesi 0'da tanımlı değildir. (b) Eşit değildir: $f(-1) = 1$ ve $g(-1) = -1$. (c) Eşittir: $x^4 - 1 = (x^2 - 1)(x^2 + 1)$ ve $x^2 + 1 \ne 0$, bu yüzden ikisinin de tanım kümesi $\mathbb{R}$'dir ve değerleri aynıdır. (d) Eşittir: $(-1)^{2n} = \left((-1)^2\right)^n = 1$.
:::

::: solution exr:dom-fence
(a) Duvar boyunca olan kenar $60 - 2x$ m olur, yani $A(x) = x(60 - 2x)$. İki kenar da pozitif olmalıdır: $x > 0$ ve $60 - 2x > 0$. Tanım kümesi $(0, 30)$ olur.

(b) $A(x) = -2x^2 + 60x = -2(x - 15)^2 + 450$. Demek ki $A(x) \le 450$ ve tanım kümesinde $A(x) > 0$ olur. $0 < y \le 450$ için $x = 15 - \sqrt{\frac{450 - y}{2}}$ girdisi $A(x) = y$ sağlar. Bu girdi $(0, 15]$ içinde kalır, çünkü $\frac{450 - y}{2} < 225$. Görüntü kümesi $(0, 450]$ olur. En büyük alan olan 450 m$^2$, $x = 15$ ister ve duvar boyunca 30 m olur.
:::

::: hint exr:dom-range-fraction
(a) $\frac{2x - 1}{x + 1} = y$ denklemini çözün: $x(2 - y) = y + 1$. 2 değeri eksiktir ve $x = \frac{y + 1}{2 - y}$ hiçbir zaman $-1$ olmaz. Görüntü kümesi $(-\infty, 2) \cup (2, \infty)$ olur. (b) $x^2 + 1 \ge 1$ olduğundan $0 < f(x) \le 1$ olur. $0 < y \le 1$ için $x = \sqrt{\frac1y - 1}$ alın. Görüntü kümesi $(0, 1]$ olur.
:::

::: hint exr:dom-range-disc
$x + \frac1x = y$ denklemi $x^2 - yx + 1 = 0$ olur. Sabit terim 1 olduğu için kökü hiçbir zaman 0 değildir. Diskriminant $y^2 - 4 = (y + 2)(y - 2)$ en az 0 olmalıdır. 2 değeri yalnızca $x = 1$ için, $-2$ yalnızca $x = -1$ için ortaya çıkar.
:::

::: hint exr:dom-count
(a) $(0, 0, 0)$ ile $(1, 1, 1)$ arasında $2 \cdot 2 \cdot 2 = 8$ üçlü vardır. (b) $(0, 0, 0)$ ve $(1, 1, 1)$ dışındakilerin hepsi: 6. (c) $m$ girdinin her biri için çıktıda $n$ seçenek vardır ve seçimler serbesttir.
:::

::: hint exr:dom-equation
(a) $f(-x) + 2f(x) = -3x$. (b) $u = f(x)$ ve $v = f(-x)$ yazın: $u + 2v = 3x$ ve $2u + v = -3x$. O zaman $u = -3x$, yani $f(x) = -3x$. Kontrol: $-3x + 2 \cdot 3x = 3x$.
:::

::: hint exr:dom-count-solutions
$x^2 = c$ denkleminin çözümleri $c \ge 0$ için $\pm\sqrt{c}$ olur ve yalnızca $[-1, 2]$ içindekiler sayılır. $c < 0$ ve $c > 4$ için çözüm yoktur. $c = 0$ için ve $1 < c \le 4$ için bir çözüm vardır. $0 < c \le 1$ için iki çözüm vardır.
:::

::: hint exr:dom-dirichlet
(a) $0$, $1$, $0$, $1$. Her gerçek sayı ya rasyoneldir ya irrasyoneldir, ikisi birden değildir, bu yüzden her girdinin tek bir çıktısı vardır. Görüntü kümesi $\{0, 1\}$ olur. (b) $x$ rasyonelse $x + r$ de rasyoneldir. $x$ irrasyonelse verilen bilgi uyarınca $x + r$ de irrasyoneldir. (c) $D(x)$ ya 0 ya 1'dir ve ikisi de rasyoneldir. (d) Her düşey doğru grafikle yalnızca bir kez kesişir. Her aralıkta grafiğin hem 0 hem 1 yüksekliğinde, birbirine istediğimiz kadar yakın $x$ değerlerinde noktaları vardır, bu yüzden kalemle çizilen hiçbir çizgi onu gösteremez.
:::
