---
title: Çözümler
source: content/S17-functions-and-graphs/10-polynomial-graphs/solutions.md
source_hash: "398dc22b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pgr-ends
1. $x^4 - 3x + 5$: iki uçta da yukarı. $7x - 2x^5$: baş terim $-2x^5$ olduğundan solda yukarı, sağda aşağı. $(2 - x)^3 (x + 1)$: baş terim $(-x)^3 \cdot x = -x^4$ olduğundan iki uçta da aşağı.
2. Oranlar $\left|\frac{-6}{2}\right| = 3$, $0$ ve $\left|\frac42\right| = 2$ olur, bu yüzden $C = 3$ ve $R = 2 \cdot 3 \cdot 3 = 18$. $|-7| < 18$ olduğundan lemma $p(-7)$ hakkında bir şey söylemez. Doğrudan hesap $p(-7) = -686 - 294 + 4 = -976 < 0$ verir.
3. Derece 5 olamaz: derecesi tek sayı olan bir polinomun iki ucu zıt yönlere gider. Gerçek kökü olmayabilir: $x^2 + 1$ ve $x^4 + 1$ iki uçta da yukarı gider ve her zaman pozitiftir.
:::

::: answer chk:pgr-multiplicity
1. $x^3 (x - 2)^2$: 0 üç katlı, 2 iki katlı köktür. $x^3 - 3x - 2 = (x - 2)(x + 1)^2$: 2 basit, $-1$ iki katlıdır. $x^4 - 8x^2 + 16 = (x^2 - 4)^2 = (x - 2)^2 (x + 2)^2$: $\pm 2$ iki katlı köklerdir.
2. $-2$'de (katlılık 5) ve 3'te (katlılık 1). 1'de katlılık 4'tür ve grafik eksene değer.
3. $-2x^2 (x - 1)^3$.
:::

::: answer chk:pgr-signs
1. $x(x + 1)^2 (2 - x) = -x(x + 1)^2 (x - 2)$ ve baş terim $-x^4$'tür. İşaretler: $(2, \infty)$ üzerinde $-$, $(0, 2)$ üzerinde $+$, $(-1, 0)$ üzerinde $-$ ve $(-\infty, -1)$ üzerinde $-$; çünkü $-1$ iki katlı köktür.
2. $x^2 + 4$ çarpanı her zaman pozitiftir. Bu yüzden çarpım, ancak ve ancak $(x - 1)(x + 5) < 0$, yani $-5 < x < 1$ ise negatiftir.
3. $p(0) = -1 < 0$ ve $p(1) = 1 > 0$ olduğundan @thm:pgr-ivt gereği 0 ile 1 arasında bir kök vardır. Beşinci kuvvet, küp gibi artandır, $x$ de öyle. Bu yüzden $p$ artandır, dolayısıyla birebirdir (@prop:finv-monotone) ve 0 değerini yalnızca bir kez alır.
:::

::: answer chk:pgr-sketch
1. $x^3 - x^2 - 4x + 4 = x^2 (x - 1) - 4(x - 1) = (x - 1)(x - 2)(x + 2)$. Basit kökler $-2$, 1 ve 2; $p(0) = 4$; solda aşağı, sağda yukarı. İşaretler: $(-\infty, -2)$ üzerinde $-$, $(-2, 1)$ üzerinde $+$, $(1, 2)$ üzerinde $-$, $(2, \infty)$ üzerinde $+$.
2. 0 kökü iki katlı (değme), 3 basit (kesme); $p(0) = 0$; solda aşağı, sağda yukarı. $x^2 (x - 3) + 4 = x^3 - 3x^2 + 4 = (x - 2)^2 (x + 1)$. $x > -1$ için bu en az 0'dır, yani $x^2 (x - 3) \ge -4$ ve eşitlik yalnızca $x = 2$'de olur. Bu yüzden $x > 0$ için en alçak nokta $(2, -4)$'tür.
3. Her kesme noktasında katlılık tek, yani en az 1, her değme noktasında çift, yani en az 2 olmalıdır. Toplam en az $1 + 1 + 1 + 2 = 5 > 4$ olurdu, bu da @thm:pgr-count ile çelişir.
:::

::: answer chk:pgr-from-graph
1. $p(x) = c(x - 3)^2 (x + 1)$ ve $p(0) = 9c = -9$, bu yüzden $p(x) = -(x - 3)^2 (x + 1)$.
2. Simetriden dolayı grafik eksene $-2$'de de değer. $2 + 2$ katlılıkları dereceyi tüketir, bu yüzden $p(x) = c(x - 2)^2 (x + 2)^2 = c(x^2 - 4)^2$. $p(0) = 16c = 8$ olduğundan $p(x) = \frac12 (x^2 - 4)^2$.
3. $0 < x < 5$ için $x(16 - 2x)(10 - 2x) = 144$ denklemi $x^3 - 13x^2 + 40x - 36 = 0$, yani $(x - 2)^2 (x - 9) = 0$ verir. Bu yüzden $x = 2$ cm. 2 iki katlı kök olduğundan $V = 144$ doğrusu grafiğe $x = 2$'de değer: $0 < x < 5$ için $V(x) - 144 = 4(x - 2)^2 (x - 9) \le 0$. Demek ki 144 cm³ en büyük hacimdir.
:::

## Alıştırmalar

::: solution exr:pgr-ends
(a) İki uçta da yukarı. (b) Baş terim $-x^3$: solda yukarı, sağda aşağı. (c) Baş terim $-x^6$: iki uçta da aşağı. (d) Baş terim $x \cdot (-x) \cdot x = -x^3$: solda yukarı, sağda aşağı. (e) Baş terim $(-2x)^3 x^2 = -8x^5$: solda yukarı, sağda aşağı.
:::

::: solution exr:pgr-leading
(a) Derece 4, baş terim $x^4$. (b) $x \cdot x^2 \cdot 2x = 2x^4$, derece 4. (c) $x^2 \cdot (-x^2) \cdot x = -x^5$, derece 5.
:::

::: solution exr:pgr-mult
(a) 2 iki katlı (değme), $-1$ basit (kesme). (b) 0 üç katlı (kesme, yassı), 4 basit (kesme). (c) $-3$'ün katlılığı 4 (değme), 1 üç katlı (kesme, yassı). (d) $(x^2 - 9)^2 = (x - 3)^2 (x + 3)^2$: hem 3 hem $-3$ iki katlı köktür ve grafik eksene ikisinde de değer.
:::

::: solution exr:pgr-chart
(a) Basit kökler $-3$, 1 ve 4, baş katsayı 1. İşaretler: $(-\infty, -3)$ üzerinde $-$, $(-3, 1)$ üzerinde $+$, $(1, 4)$ üzerinde $-$, $(4, \infty)$ üzerinde $+$.

(b) 0 iki katlı, 2 basittir. İşaretler: $(-\infty, 0)$ üzerinde $-$, $(0, 2)$ üzerinde $-$, $(2, \infty)$ üzerinde $+$.

(c) Baş terim $-x^5$. $-1$ üç katlı, 2 iki katlıdır. İşaretler: $(2, \infty)$ üzerinde $-$, $(-1, 2)$ üzerinde $-$, $(-\infty, -1)$ üzerinde $+$.
:::

::: solution exr:pgr-intercepts
$p(0) = (-2) \cdot 1 \cdot (-5) = 10$. $x$-kesenleri $-1$, 2 ve 5'tir. Baş terim $x^3$ şunu verir: solda aşağı, sağda yukarı. İşaretler: $(-\infty, -1)$ üzerinde $-$, $(-1, 2)$ üzerinde $+$, $(2, 5)$ üzerinde $-$, $(5, \infty)$ üzerinde $+$. Grafik sol alttan yükselir, $-1$'de keser, $(0, 10)$ noktasından geçer, 2'de ekseni keserek iner, eksenin altında döner ve 5'te yeniden keser.
:::

::: solution exr:pgr-ivt-basic
$p(1) = -1 < 0$ ve $p(2) = 7 > 0$ olduğundan 1 ile 2 arasında bir kök vardır (@thm:pgr-ivt). Sonra $p(1.2) = -0.072 < 0$ ve $p(1.25) \approx 0.203 > 0$, yani kök 1.2 ile 1.25 arasındadır. Onda birler basamağına yuvarlanınca 1.2'dir. Tek köktür, çünkü $x^3 + x$ artandır (@ex:finv-sum-increasing).
:::

::: solution exr:pgr-sketch-cubic
$p(x) = x^2 (x + 2) - (x + 2) = (x + 2)(x - 1)(x + 1)$. Basit kökler $-2$, $-1$ ve 1'dir, $p(0) = -2$. İşaretler: $(-\infty, -2)$ üzerinde $-$, $(-2, -1)$ üzerinde $+$, $(-1, 1)$ üzerinde $-$, $(1, \infty)$ üzerinde $+$. Bu yüzden ancak ve ancak $x \le -2$ ya da $-1 \le x \le 1$ ise $p(x) \le 0$ olur.
:::

::: solution exr:pgr-sketch-quartic
(a) $p(x) = x^2 (x^2 - 4x + 4) = x^2 (x - 2)^2 = \big(x(x - 2)\big)^2 \ge 0$. 0 ve 2 kökleri iki katlıdır ve grafik eksene ikisinde de değer.

(b) $(x - 1)^2 (x^2 - 2x - 1) = \big((x^2 - 2x) + 1\big)\big((x^2 - 2x) - 1\big) = (x^2 - 2x)^2 - 1 = p(x) - 1$. Yani 1, $p(x) - 1$'in iki katlı köküdür. $x = 1$ yakınında $x^2 - 2x - 1$ çarpanı $-2$'ye yakındır, yani negatiftir ve $p(x) - 1 \le 0$ olur. @prop:pgr-level-touch gereği $y = 1$ doğrusu grafiğe $(1, 1)$ noktasında üstten değer: bu nokta iki çukur arasındaki bir tepedir.

(c) Grafik, $x = 1$ doğrusuna göre simetrik bir W'dir. Eksene $(0, 0)$ ve $(2, 0)$ noktalarında değer, $(1, 1)$ tepesine sahiptir ve iki uçta da yukarı gider.
:::

::: solution exr:pgr-division
$p(x) = x^2 (x^3 - 3x^2 + 3x - 1)$ ve ikinci çarpan 0'da $-1$'dir. Yani 0'ın katlılığı 2'dir. $x^3 - 3x^2 + 3x - 1$ polinomunu $x - 1$'e bölün: $1, -3, 3, -1$ katsayıları $1, -2, 1$ ve kalan 0 verir. $x^2 - 2x + 1$'i $x - 1$'e bölün: $1, -1$ ve kalan 0. $x - 1$'i $x - 1$'e bölün: bölüm 1, kalan 0. 1 bölümü 1'de 0 değildir, bu yüzden 1'in katlılığı 3'tür ve $p(x) = x^2 (x - 1)^3$.
:::

::: solution exr:pgr-find
(a) $p(x) = c(x + 3) x (x - 2)$ ve $p(1) = c \cdot 4 \cdot 1 \cdot (-1) = -4c = -8$. Bu yüzden $c = 2$ ve $p(x) = 2x(x + 3)(x - 2)$.

(b) İki değme 4. dereceyi tüketir: $p(x) = c(x - 1)^2 (x + 2)^2$ ve $p(0) = 4c = 12$. Bu yüzden $p(x) = 3(x - 1)^2 (x + 2)^2$.

(c) $p(x) = c x^3 (x - 1)(x + 1)$ ve $p(2) = c \cdot 8 \cdot 1 \cdot 3 = 24c = 6$. Bu yüzden $p(x) = \frac14 x^3 (x^2 - 1)$.
:::

::: solution exr:pgr-inequality
(a) İşaretler $(-\infty, 1)$, $(1, 2)$, $(2, 3)$, $(3, \infty)$ üzerinde sırasıyla $-$, $+$, $-$, $+$. Kökler dahil: $1 \le x \le 2$ ya da $x \ge 3$.

(b) $x^3 - 4x = x(x - 2)(x + 2) < 0$. İşaretler $(-\infty, -2)$, $(-2, 0)$, $(0, 2)$, $(2, \infty)$ üzerinde sırasıyla $-$, $+$, $-$, $+$. Bu yüzden $x < -2$ ya da $0 < x < 2$.

(c) $x \ne 3$ için $(x - 3)^2 > 0$, bu yüzden çarpım, ancak ve ancak $x > -1$ ve $x \ne 3$ ise pozitiftir.
:::

::: solution exr:pgr-three-roots
(a) Değerler $-1$, 3, 1, $-1$ ve 3'tür. İşaret $-2$ ile $-1$ arasında, 0 ile 1 arasında ve 1 ile 2 arasında değişir. @thm:pgr-ivt gereği bu üç aralığın her birinde bir kök vardır.

(b) Üçüncü dereceden bir polinomun en fazla 3 kökü vardır (@thm:rft-at-most-n). @thm:rrt-rational-root gereği tek rasyonel adaylar $\pm 1$'dir ve $p(1) = -1$, $p(-1) = 3$. Yani hiçbir kök rasyonel değildir.
:::

::: solution exr:pgr-level
(a) $p(x) - 2 = x^3 - 3x - 2 = (x + 1)^2 (x - 2)$ ve $p(x) + 2 = x^3 - 3x + 2 = (x - 1)^2 (x + 2)$.

(b) $x \le 2$ için $(x + 1)^2 \ge 0$ ve $x - 2 \le 0$, bu yüzden $p(x) - 2 \le 0$. $x \ge -2$ için $(x - 1)^2 \ge 0$ ve $x + 2 \ge 0$, bu yüzden $p(x) + 2 \ge 0$. Tepe $(-1, 2)$, çukur $(1, -2)$'dir. Bunlar bütün grafiğin en yüksek ve en alçak noktaları değildir, çünkü uçlarda $p(x) \to \pm\infty$.

(c) $p$ bir tek fonksiyondur, bu yüzden grafiği orijine göre simetriktir. Ekseni 0'da ve $\pm\sqrt3$'te keser, $y = 2$'ye $(-1, 2)$'de değer ve onunla $(2, 2)$'de yeniden kesişir, $y = -2$'ye $(1, -2)$'de değer ve onunla $(-2, -2)$'de yeniden kesişir.
:::

::: solution exr:pgr-square-box
(a) Taban kenarı $12 - 2x$ olan bir karedir ve yükseklik $x$'tir, bu yüzden $0 < x < 6$ için $V(x) = x(12 - 2x)^2$.

(b) $V(x) = 4x(x - 6)^2$. 0 kökü basit (kesme), 6 iki katlı (değme). Baş terim $4x^3$ şunu verir: solda aşağı, sağda yukarı. İşaretler: $(-\infty, 0)$ üzerinde $-$, $(0, 6)$ ve $(6, \infty)$ üzerinde $+$.

(c) $4(x - 2)^2 (x - 8) = 4(x^3 - 12x^2 + 36x - 32) = 4x^3 - 48x^2 + 144x - 128 = V(x) - 128$. $0 < x < 6$ için $(x - 2)^2 \ge 0$ ve $x - 8 < 0$, bu yüzden $V(x) \le 128$ ve eşitlik yalnızca $x = 2$'de olur. En büyük hacim 128 cm³'tür ve $x = 2$ cm'lik kesimle elde edilir.
:::

::: solution exr:pgr-bound
İpucu. $C = 0$ ise $p = a_n x^n$ ve tek kök 0'dır. Değilse $|x| \ge 1 + C$ olsun. O zaman $|a_{n - 1} x^{n - 1} + \dots + a_0| \le |a_n| C (|x|^{n - 1} + \dots + 1) = |a_n| C \frac{|x|^n - 1}{|x| - 1} < |a_n| \, |x|^n$, çünkü $|x| - 1 \ge C$. Yani $p(x) \ne 0$. $x^5 - 10x + 3$ için $C = 10$ ve her gerçek kök $(-11, 11)$ içindedir.
:::

::: solution exr:pgr-even-two
İpucu. @thm:pgr-ends gereği iki uçta da $p(x) \to \infty$. $p(b) > 0$ olan bir $b > 0$ ve $p(a) > 0$ olan bir $a < 0$ seçin ve @thm:pgr-ivt teoremini $[0, b]$ ve $[a, 0]$ üzerinde kullanın. Örnek: $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$.
:::

::: solution exr:pgr-shift
İpucu. (a) $q(a) \ne 0$ olmak üzere $p(x) = (x - a)^k q(x)$ yazmak, $p(a + t) = t^k q(a + t)$ yazmakla aynıdır ve $q(a + t)$'nin sabit terimi $q(a) = c_k$'dir. (b) $x^4 - 4x^3 + 6x^2 - 4x + 1 = (x - 1)^4$, bu yüzden $p(1 + t) = t^4$: katlılık 4. $x^3 + 3x^2 + 3x + 1 = (x + 1)^3$: katlılık 3.
:::

::: solution exr:pgr-count-solutions
İpucu. (a) $p(x) + 1 = (x^2 - 1)^2$, bu yüzden en küçük değer $x = \pm 1$'de $-1$'dir. (b) $u = x^2 \ge 0$ alın ve $u^2 - 2u = k$ denklemini çözün: $u = 1 \pm \sqrt{1 + k}$. $u \ge 0$ değerlerini ve bunların kareköklerini sayın. $k < -1$ için çözüm yok, $k = -1$ için iki, $-1 < k < 0$ için dört, $k = 0$ için üç, $k > 0$ için iki çözüm vardır.
:::

::: solution exr:pgr-odd-cubic
İpucu. (a) $p(-x) = -p(x)$. $b < 0$ için kökler 0 ve $\pm\sqrt{-b}$'dir; $b \ge 0$ için yalnızca 0'dır, çünkü $x \ne 0$ için $x^2 + b > 0$. (b) $s = \sqrt{-b/3}$ alın, yani $b = -3s^2$. O zaman $p(x) - 2s^3 = (x + s)^2 (x - 2s)$ olur ve bu, $x \le 2s$ için en fazla 0'dır.
:::

::: solution exr:pgr-parity
İpucu. (a) Çarpımda her ikinci dereceden çarpanın derecesi 2'dir ve gerçek kökü yoktur. Bu yüzden $n$ derecesi, katlılıklarıyla sayılan gerçek köklerin sayısı artı bir çift sayıya eşittir. (b) $n$ tek sayıysa gerçek kök sayısı tek sayıdır, yani en az 1'dir. (c) $k_1$ ve $k_2$ katlılıklarının toplamı tek sayıdır, en fazla 5'tir ve geri kalan ya bir ikinci dereceden çarpandır ya da hiç yoktur. Örnekler: $(x - 1)(x - 2)^2 (x^2 + 1)$ ve $(x - 1)^2 (x - 2)^3$.
:::
