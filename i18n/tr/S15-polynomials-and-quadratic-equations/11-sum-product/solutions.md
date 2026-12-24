---
title: Çözümler
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/solutions.md
source_hash: "fb458684"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vieta-formulas
1. (a) $D = 81 - 56 = 25 > 0$: toplam 9, çarpım 14'tür. (b) $D = 16 + 48 = 64 > 0$: toplam $-1$, çarpım $-\frac34$'tür. (c) $D = 4 - 20 < 0$: kök yoktur, bu yüzden toplam da çarpım da yoktur.
2. Köklerin çarpımı $-10$'dur, bu yüzden diğer kök $-10 \div 5 = -2$'dir. Kontrol: $5 + (-2) = 3$.
3. $D = 9 + 16 = 25$ ve kökler $\frac{3 \pm 5}{4}$'tür, yani $2$ ve $-\frac12$. Böylece $2x^2 - 3x - 2 = 2(x - 2)\left(x + \frac12\right) = (x - 2)(2x + 1)$.
4. İki kare farkıyla $(x - 3 - \sqrt2)(x - 3 + \sqrt2) = (x - 3)^2 - 2 = x^2 - 6x + 7$. Ya da: $x^2 - 6x + 7 = 0$ denkleminin kökleri $3 \pm \sqrt2$'dir; @thm:vieta-factor kullanın.
:::

::: answer chk:vieta-two-numbers
1. (a) $t^2 - 11t + 30 = 0$: sayılar 5 ve 6. (b) $t^2 + 3t - 10 = 0$: sayılar 2 ve $-5$. (c) $S^2 = 36 < 40 = 4P$: böyle sayılar yoktur.
2. (a) $3$ ve $4$ (b) $4$ ve $-5$ (c) $-2$ ve $-7$.
3. Toplam $\frac16$, çarpım $-\frac16$'dır. Böylece $x^2 - \frac16 x - \frac16 = 0$, yani $6x^2 - x - 1 = 0$.
4. Kenarların toplamı 13, çarpımı 40'tır: $t^2 - 13t + 40 = 0$ denkleminin kökleri 5 ve 8'dir.
:::

::: answer chk:vieta-symmetric
1. (a) Simetrik. (b) Simetrik değil: yer değiştirme $s^2 - r^2$ verir. (c) Simetrik. (d) Simetrik değil.
2. $D = 36 - 16 = 20 > 0$, $S = 6$, $P = 4$. Böylece $r^2 + s^2 = 36 - 8 = 28$, $\frac1r + \frac1s = \frac64 = \frac32$ ve $|r - s| = \sqrt{20} = 2\sqrt5$.
3. $(r + 1)(s + 1) = rs + r + s + 1 = P + S + 1$.
4. $D = 5 > 0$, $S = 3$, $P = 1$. O zaman $p_2 = 9 - 2 = 7$, $p_3 = 3 \cdot 7 - 3 = 18$, $p_4 = 3 \cdot 18 - 7 = 47$.
:::

::: answer chk:vieta-signs
1. (a) $D = 64 - 20 > 0$, $S = 8$, $P = 5$: iki pozitif kök. (b) $D = 81 - 32 > 0$, $S < 0$, $P > 0$: iki negatif kök. (c) $P = -\frac72 < 0$: zıt işaretli kökler. (d) $D = 9 - 16 < 0$: kök yok.
2. (a) $3 - 7 + 4 = 0$: kökler $1$ ve $\frac43$. (b) $4 - 3 - 1 = 0$: kökler $-1$ ve $\frac14$.
3. Toplam $2$ olmalıydı, ama $-5 + 3 = -2$. $-15$ çarpımı doğrudur. Kökler $5$ ve $-3$'tür.
:::

::: answer chk:vieta-parameter
1. $4 + 10 + q = 0$ denkleminden $q = -14$ bulunur. Köklerin toplamı 5'tir, bu yüzden diğer kök 7'dir. Kontrol: $-2 \cdot 7 = -14$.
2. Kökler $s$ ve $3s$ olsun. O zaman $4s = 12$, yani kökler 3 ve 9'dur ve $k = 27$.
3. Zıt işaretli kökler: $P = m < 0$. İki farklı pozitif kök: $D' = 1 - m > 0$, $S = 2 > 0$ ve $P = m > 0$, yani $0 < m < 1$.
4. Her $m$ için $D' = m^2 - (m^2 - 4) = 4 > 0$. O zaman $r^2 + s^2 = 4m^2 - 2(m^2 - 4) = 2m^2 + 8 = 26$, yani $m = 3$ ya da $m = -3$. Her iki değer de uygundur.
:::

## Alıştırmalar

::: solution exr:vieta-read
(a) $D = 9$: toplam 7, çarpım 10. (b) $D = 25 + 24 = 49$: toplam $-\frac52$, çarpım $-\frac32$. (c) $D = 16 + 4 = 20$: toplam $-4$, çarpım $-1$. (d) $D = 1 - 24 < 0$: kök yok.
:::

::: solution exr:vieta-mental
(a) $3$ ve $5$ (b) $4$ ve $-7$ (c) $6$ ve $-5$ (d) $-3$ ve $-8$.
:::

::: solution exr:vieta-other-root
(a) Çarpım 18'dir, bu yüzden diğer kök 9'dur. (b) $16 + 6 - 22 = 0$. Çarpım $-\frac{22}{4} = -\frac{11}{2}$'dir, bu yüzden diğer kök $-\frac{11}{4}$'tür. Kontrol: $2 - \frac{11}{4} = -\frac34 = -\frac{b}{a}$.
:::

::: solution exr:vieta-build
(a) $x^2 + 5x - 36 = 0$ (b) $x^2 - \frac72 x + \frac32 = 0$, yani $2x^2 - 7x + 3 = 0$ (c) toplam 6, çarpım $9 - 2 = 7$: $x^2 - 6x + 7 = 0$ (d) toplam $-\frac23$, çarpım $\frac19$: $9x^2 + 6x + 1 = 0$.
:::

::: solution exr:vieta-numbers
(a) 5 ve 8. (b) $3 + \sqrt2$ ve $3 - \sqrt2$. (c) $16 < 20$: yok. (d) $3$ ve $-4$.
:::

::: solution exr:vieta-one-root
(a) $7 - 9 + 2 = 0$: kökler $1$ ve $\frac27$. (b) $3 - 5 + 2 = 0$: kökler $-1$ ve $-\frac23$. (c) $1 - 2027 + 2026 = 0$: kökler $1$ ve $2026$. (d) $5 - 4 - 1 = 0$: kökler $-1$ ve $\frac15$.
:::

::: solution exr:vieta-symmetric
$D = 9 + 20 = 29 > 0$, $S = 3$, $P = -5$. (a) $9 + 10 = 19$ (b) $-\frac35$ (c) $9 + 20 = 29$ (d) $27 - 3(-5)(3) = 72$ (e) $\frac{19}{-5} = -\frac{19}{5}$.
:::

::: solution exr:vieta-new-equation
$D = 8 > 0$, $S = 4$, $P = 2$. (a) Toplam $S + 2 = 6$, çarpım $P + S + 1 = 7$: $t^2 - 6t + 7 = 0$. (b) Toplam $\frac{S}{P} = 2$, çarpım $\frac1P = \frac12$: $2t^2 - 4t + 1 = 0$. (c) Toplam $S^2 - 2P = 12$, çarpım $P^2 = 4$: $t^2 - 12t + 4 = 0$.
:::

::: solution exr:vieta-signs
(a) $D = 81 - 52 = 29 > 0$, $S = 9$, $P = 13$: iki pozitif kök. (b) $D = 49 - 32 = 17 > 0$, $S = -\frac72$, $P = 2$: iki negatif kök. (c) $P = -\frac95 < 0$: zıt işaretli kökler. Toplam $\frac25$ pozitiftir, bu yüzden pozitif kök 0'dan daha uzaktadır. (d) $D = 4 - 20 < 0$: kök yok.
:::

::: solution exr:vieta-rectangle
(a) Kenarların toplamı 25, çarpımı 150'dir. $t^2 - 25t + 150 = 0$ denkleminin kökleri 10 ve 15'tir: kenarlar 10 cm ve 15 cm'dir. (b) Hayır. Kenarların toplamı 10, çarpımı 30 olurdu, ama $10^2 = 100 < 120 = 4 \cdot 30$. Ayrıca @prop:mm-square-largest uyarınca, çevresi 20 cm olan bir dikdörtgenin alanı en çok 25 cm$^2$ olur.
:::

::: solution exr:vieta-error
Canan: $3 + \frac13 = \frac{10}{3}$ toplamı ve $1$ çarpımı, $\frac{10}{3}$ ve $\frac33$ ile uyuşuyor. Canan haklıdır. Minh: $-21$ çarpımı doğrudur, ama $7 - 3 = 4$ toplamı $-4$ olmalıdır. Kökler $-7$ ve $3$'tür.
:::

::: solution exr:vieta-parameter-root
$x = -\frac32$ koyun: $\frac92 - \frac32 m - 6 = 0$, yani $m = -1$. Köklerin çarpımı $-3$'tür, bu yüzden diğer kök $-3 \div \left(-\frac32\right) = 2$'dir. Kontrol: $-\frac32 + 2 = \frac12 = -\frac{m}{2}$.
:::

::: solution exr:vieta-twice
(a) $s$ ve $2s$ köklerinin toplamı $3s = 9$'dur, yani kökler 3 ve 6'dır ve $k = 18$. (b) $(r - s)^2 = S^2 - 4P = 81 - 4k = 25$, yani $k = 14$. Kökler 7 ve 2'dir.
:::

::: solution exr:vieta-babylon
(a) Uzunluk 12, genişlik 5'tir ve $12 \cdot 5 = 60$. (b) $w(w + 7) = w^2 + 7w = (w + 3.5)^2 - 3.5^2$. Böylece $(w + 3.5)^2 = 60 + 12.25 = 72.25$ ve $w + 3.5 = 8.5$ (uzunluk pozitiftir). Uzunluk $w + 7 = 8.5 + 3.5$, genişlik $w = 8.5 - 3.5$'tir. Şekilde şeridin yarısı üste taşınır ve kenarı 3.5 olan kare köşeyi doldurur. (c) $l$ ve $-w$, $t^2 - 7t - 60 = 0$ denkleminin kökleridir; bunlar 12 ve $-5$'tir.
:::

::: hint exr:vieta-power-sums
(a) @prop:vieta-power-sums önermesini $S = 1$ ve $P = -1$ ile kullanın. Değerler $1, 3, 4, 7, 11, 18, 29, 47$'dir. (b) $s = \frac{1 - \sqrt5}{2}$ ve $2 < \sqrt5 < 3$. (c) $r^8 = 47 - s^8$ ve $0 < s^8 < 1$; gerçekte $s^8 \approx 0.02$. En yakın doğal sayı 47'dir.
:::

::: hint exr:vieta-relation
$S = 2m + 2$ ve $P = m^2 + 3$. Birincisinden $m = \frac{S}{2} - 1$. Bunu ikincisine koyun: $4P = (S - 2)^2 + 12$, yani $4rs = (r + s - 2)^2 + 12$. $m = 2$ için: $rs = 7$ ve $r + s = 6$, ve $28 = 16 + 12$.
:::

::: hint exr:vieta-positive-roots
$m \ne 1$, $D' = 1 - (m - 1)(m + 3) = 4 - 2m - m^2 > 0$, $S = -\frac{2}{m - 1} > 0$ ve $P = \frac{m + 3}{m - 1} > 0$ olmalıdır. Birinci koşul $-1 - \sqrt5 < m < -1 + \sqrt5$ verir. İkincisi $m < 1$ verir. Üçüncüsü $m < -3$ ya da $m > 1$ verir. Hepsi birlikte: $-1 - \sqrt5 < m < -3$.
:::

::: hint exr:vieta-integer-roots
$r + s = a$ ve $rs = 2a$, bu yüzden $rs - 2r - 2s + 4 = 4$, yani $(r - 2)(s - 2) = 4$. 4'ün tam sayı çarpan çiftleri $(r, s) = (3, 6), (4, 4), (1, -2), (0, 0)$ ve sırası değişmiş hâllerini verir. Böylece $a = 9, 8, -1, 0$.
:::

::: hint exr:vieta-common-root
Denklemleri çıkarın: $(m - 1)x + (1 - m) = 0$, yani $(m - 1)(x - 1) = 0$. $m = 1$ ise iki denklem de $x^2 + x + 1 = 0$ olur ve bunun kökü yoktur. Aksi hâlde ortak kök $x = 1$'dir ve $1 + m + 1 = 0$ denkleminden $m = -2$ bulunur. Kontrol: $x^2 - 2x + 1 = (x - 1)^2$ ve $x^2 + x - 2 = (x - 1)(x + 2)$.
:::

::: hint exr:vieta-cubic
(a) $(x - r)(x - s)(x - q) = x^3 - (r + s + q)x^2 + (rs + rq + sq)x - rsq$. Her $x$ için eşit olan iki polinomun katsayıları aynıdır (S17 bunu ispatlar); katsayıları karşılaştırın. (b) $1 + 2 + 3 = 6$, $2 + 3 + 6 = 11$, $1 \cdot 2 \cdot 3 = 6$. (c) $r + s + q$ toplamının karesini alın. (d) Burada $b^2 - 2c = 9 - 10 = -1$. Ama gerçek sayıların kareleri toplamı hiçbir zaman negatif olmaz.
:::
