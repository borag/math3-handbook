---
title: Çözümler
source: content/S17-functions-and-graphs/09-rational-roots/solutions.md
source_hash: "a47c3a90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rrt-integer
1. Bir tam sayı kök 6'yı böler, bu yüzden $\pm 1$, $\pm 2$, $\pm 3$ ve $\pm 6$ sayılarından biridir. $-1$, 2 ve 3'teki değerler $-1 - 4 - 1 + 6 = 0$, $8 - 16 + 2 + 6 = 0$ ve $27 - 36 + 3 + 6 = 0$'dır. Demek ki kökler $-1$, 2 ve 3'tür. Derece 3 olduğu için başka kök yoktur. Aslında $x^3 - 4x^2 + x + 6 = (x + 1)(x - 2)(x - 3)$.
2. Hayır. Bir tam sayı kök, sabit terim $-10$'u böler ve 4, $-10$'u bölmez.
3. Bir tam sayı kök $\pm 1$ ve $\pm 3$ sayılarından biridir. Değerler $f(1) = 3$, $f(-1) = 3$, $f(3) = 27$ ve $f(-3) = -21$'dir. Hiçbiri 0 değildir.
:::

::: answer chk:rrt-theorem
1. Pay 2'yi, payda 3'ü böler. Bu yüzden adaylar $\pm 1$, $\pm 2$, $\pm\frac{1}{3}$ ve $\pm\frac{2}{3}$'tür. $\frac{1}{3}$'teki değer $\frac{3}{27} - \frac{1}{9} + 2 - 2 = 0$'dır. Gruplandırma $3x^3 - x^2 + 6x - 2 = x^2(3x - 1) + 2(3x - 1) = (3x - 1)\left(x^2 + 2\right)$ verir. $x^2 + 2$ çarpanının kökü yoktur, bu yüzden $\frac{1}{3}$ tek rasyonel köktür.
2. Pay 10'u, payda 6'yı böler. Bu yüzden $\frac{5}{3}$ ve $\frac{5}{6}$ kök olabilir. $\frac{2}{5}$ olamaz, çünkü 5, 6'yı bölmez. $\frac{1}{4}$ de olamaz, çünkü 4, 6'yı bölmez.
3. Polinom monik olduğu için @cor:rrt-monic uyarınca bir rasyonel kök $\pm 1$'dir. Ama $f(1) = 1 + 3 + 7 - 1 = 10$ ve $f(-1) = 1 + 3 - 7 - 1 = -4$.
:::

::: answer chk:rrt-search
1. Adaylar $\pm 1$, $\pm 2$, $\pm\frac{1}{3}$ ve $\pm\frac{2}{3}$'tür. $-1$'deki değer $-3 - 4 + 5 + 2 = 0$'dır. $x + 1$'e Horner yöntemiyle bölmek $3, -7, 2, 0$ verir ve $3x^2 - 7x + 2 = (3x - 1)(x - 2)$. Böylece $3x^3 - 4x^2 - 5x + 2 = (x + 1)(3x - 1)(x - 2)$ ve kökler $-1$, $\frac{1}{3}$ ve 2'dir.
2. Hiçbir katsayı negatif değildir, bu yüzden @prop:rrt-positive (a) uyarınca pozitif kök yoktur.
3. Adaylar $\pm 1$ ve $\pm 2$'dir. Değerler $f(1) = -1$, $f(-1) = 5$, $f(2) = 2$ ve $f(-2) = 2$'dir. Rasyonel kök yoktur, bu yüzden @prop:rrt-cubic-factor uyarınca böyle bir çarpım yoktur.
:::

::: answer chk:rrt-irrational
1. $9 < 12 < 16$ olduğu için $\sqrt{12}$ irrasyoneldir. $\sqrt[3]{27} = 3$ rasyoneldir. $27 < 30 < 64$ olduğu için $\sqrt[3]{30}$ irrasyoneldir. $\sqrt[4]{16} = 2$ rasyoneldir.
2. $x - 1 = \sqrt{3}$ eşitliğinden $(x - 1)^2 = 3$ bulunur, bu yüzden $1 + \sqrt{3}$, $x^2 - 2x - 2$ polinomunun köküdür. Birinci ispat: adaylar $\pm 1$ ve $\pm 2$'dir, değerler $-3$, 1, $-2$ ve 6'dır, yani rasyonel kök yoktur. İkinci ispat: @thm:rrt-roots uyarınca $\sqrt{3}$ irrasyoneldir ve @prop:rrt-sum-rational uyarınca 1 ile toplamı irrasyoneldir.
3. $\sqrt{3} \cdot \sqrt{12} = \sqrt{36} = 6$ rasyoneldir. Ama $\sqrt{3} + \sqrt{12} = \sqrt{3} + 2\sqrt{3} = 3\sqrt{3}$, @prop:rrt-sum-rational uyarınca irrasyoneldir.
:::

::: answer chk:rrt-cubics
1. $(t + 1)^3 - 3(t + 1)^2 + 4(t + 1) - 2 = t^3 + t$. $t^3 + t = t\left(t^2 + 1\right)$ olduğu için tek gerçek kökü $t = 0$'dır. Demek ki $x = 1$ bir köktür ve tek gerçek köktür.
2. $D = 2^2 + (-2)^3 = -4 < 0$, bu yüzden teorem uygulanmaz. Adaylar $\pm 1$, $\pm 2$ ve $\pm 4$'tür ve $8 - 12 + 4 = 0$ olduğu için 2 bir köktür.
3. $\left(1 + \sqrt{2}\right)^3 = 1 + 3\sqrt{2} + 6 + 2\sqrt{2} = 7 + 5\sqrt{2}$ ve aynı biçimde $\left(1 - \sqrt{2}\right)^3 = 7 - 5\sqrt{2}$. Burada $D = 49 + 1 = 50$ ve $\sqrt{50} = 5\sqrt{2}$. Formül $\left(1 + \sqrt{2}\right) + \left(1 - \sqrt{2}\right) = 2$ verir. Kontrol: $8 + 6 - 14 = 0$.
:::

## Alıştırmalar

::: solution exr:rrt-integer-candidates
(a) Adaylar $\pm 1$, $\pm 2$, $\pm 3$ ve $\pm 6$'dır. 1, 3 ve $-2$'deki değerler $1 - 2 - 5 + 6 = 0$, $27 - 18 - 15 + 6 = 0$ ve $-8 - 8 + 10 + 6 = 0$'dır. Demek ki kökler 1, 3 ve $-2$'dir ve polinom $(x - 1)(x - 3)(x + 2)$'dir.

(b) Adaylar $\pm 1$, $\pm 2$ ve $\pm 4$'tür. 1, 2 ve $-2$'deki değerler 0'dır. Demek ki kökler 1, 2 ve $-2$'dir. Gruplandırma bunu doğrular: $x^2(x - 1) - 4(x - 1) = (x - 1)(x - 2)(x + 2)$.
:::

::: solution exr:rrt-list
(a) Adaylar $\pm 1$, $\pm 3$, $\pm\frac{1}{2}$ ve $\pm\frac{3}{2}$'dir. Sekiz değerin hiçbiri 0 değildir. Örneğin $f(1) = 4$ ve $f\left(-\frac{3}{2}\right) = -\frac{9}{4}$. Rasyonel kök yoktur.

(b) Adaylar $\pm 1$, $\pm 2$, $\pm\frac{1}{3}$ ve $\pm\frac{2}{3}$'tür. Kökler $-2$ ve $\frac{1}{3}$'tür ve $3x^2 + 5x - 2 = (x + 2)(3x - 1)$.

(c) Adaylar $\pm 1$, $\pm\frac{1}{2}$ ve $\pm\frac{1}{4}$'tür. Bir kök için $x^3 = \frac{1}{4}$ olmalıdır. Adayların küpleri $\pm 1$, $\pm\frac{1}{8}$ ve $\pm\frac{1}{64}$'tür, bu yüzden rasyonel kök yoktur.
:::

::: solution exr:rrt-check-root
(a) $3 \cdot \frac{8}{27} - 2 \cdot \frac{4}{9} + 3 \cdot \frac{2}{3} - 2 = \frac{8}{9} - \frac{8}{9} + 2 - 2 = 0$. Gruplandırma $x^2(3x - 2) + (3x - 2) = (3x - 2)\left(x^2 + 1\right)$ verir.

(b) $\frac{3}{2}$ kesri en sade biçimdedir ve paydası 2, baş katsayı 3'ü bölmez.
:::

::: solution exr:rrt-factor
Adaylar $\pm 1$, $\pm 2$ ve $\pm\frac{1}{2}$'dir. 2'deki değer $16 - 12 - 6 + 2 = 0$'dır. $x - 2$'ye Horner yöntemiyle bölmek $2, 1, -1, 0$ verir ve $2x^2 + x - 1 = (2x - 1)(x + 1)$. Böylece $2x^3 - 3x^2 - 3x + 2 = (x - 2)(x + 1)(2x - 1)$.
:::

::: solution exr:rrt-no-rational
(a) Polinom monik olduğu için tek adaylar $\pm 1$'dir. Değerler $f(1) = 3$ ve $f(-1) = -1$'dir.

(b) $f(-1) = -1 < 0$ ve $f(0) = 1 > 0$. Grafikte boşluk yoktur, bu yüzden grafik $x$ eksenini $-1$ ile 0 arasında keser. (a) uyarınca bu kök irrasyoneldir.
:::

::: solution exr:rrt-sqrt-irrational
$\sqrt{5}$ sayısı, monik $x^2 - 5$ polinomunun köküdür. @cor:rrt-monic uyarınca bir rasyonel kök $\pm 1$ ve $\pm 5$'ten biridir. Bunların kareleri 1 ve 25'tir, 5 değildir. Demek ki $\sqrt{5}$ irrasyoneldir. Aynı biçimde $\sqrt[3]{3}$, $x^3 - 3$ polinomunun köküdür ve adayları $\pm 1$ ve $\pm 3$'tür. Bunların küpleri $\pm 1$ ve $\pm 27$'dir, 3 değildir.
:::

::: solution exr:rrt-solve-cubic
Adaylar $\pm 1$, $\pm 3$, $\pm\frac{1}{2}$ ve $\pm\frac{3}{2}$'dir. $-1$'deki değer $-2 - 5 + 4 + 3 = 0$'dır. $x + 1$'e Horner yöntemiyle bölmek $2, -7, 3, 0$ verir ve $2x^2 - 7x + 3 = (2x - 1)(x - 3)$. Çözümler $-1$, $\frac{1}{2}$ ve 3'tür.
:::

::: solution exr:rrt-quartic
Polinom monik olduğu için adaylar 6'nın bölenleridir. 1'deki değer $1 + 1 - 7 - 1 + 6 = 0$'dır ve Horner yöntemi bölüm olarak $g(x) = x^3 + 2x^2 - 5x - 6$ verir. Burada $g(1) = -8$ ama $g(-1) = -1 + 2 + 5 - 6 = 0$. $x + 1$'e bölmek $x^2 + x - 6 = (x + 3)(x - 2)$ verir. Böylece
$$ x^4 + x^3 - 7x^2 - x + 6 = (x - 1)(x + 1)(x - 2)(x + 3), $$
ve kökler 1, $-1$, 2 ve $-3$'tür.
:::

::: solution exr:rrt-mixed
Adaylar $\pm 1$ ve $\pm 3$'tür. $\pm 1$'deki değerler $1 - 4 + 3 = 0$, $\pm 3$'teki değerler $81 - 36 + 3 = 48$'dir. $y = x^2$ ile polinom $y^2 - 4y + 3 = (y - 1)(y - 3)$ olur. Böylece $x^4 - 4x^2 + 3 = (x - 1)(x + 1)\left(x^2 - 3\right)$. Gerçek kökler, rasyonel olan $\pm 1$ ve @thm:rrt-roots uyarınca irrasyonel olan $\pm\sqrt{3}$'tür.
:::

::: solution exr:rrt-fractions-coeff
2 ile çarpın: $2x^3 + x^2 - 5x + 2$ polinomunun kökleri aynıdır. Adayları $\pm 1$, $\pm 2$ ve $\pm\frac{1}{2}$'dir. 1'deki değer $2 + 1 - 5 + 2 = 0$'dır. Horner yöntemi $2, 3, -2, 0$ verir ve $2x^2 + 3x - 2 = (2x - 1)(x + 2)$. Kökler 1, $\frac{1}{2}$ ve $-2$'dir.
:::

::: solution exr:rrt-parameter
Polinom monik olduğu için bir rasyonel kök, 2'yi bölen bir tam sayıdır: $\pm 1$ ve $\pm 2$'den biri. 1'de değer $3 + k$, $-1$'de $1 - k$, 2'de $10 + 2k$ ve $-2$'de $-6 - 2k$'dır. Bunlar sırasıyla $k = -3$, $k = 1$, $k = -5$ ve $k = -3$ için 0'dır. Demek ki $k \in \{-5, -3, 1\}$. Rasyonel kök $k = -5$ için 2, $k = 1$ için $-1$'dir; $k = -3$ için rasyonel kökler 1 ve $-2$'dir.
:::

::: solution exr:rrt-depress
(a) $(t - 1)^3 + 3(t - 1)^2 - 2 = \left(t^3 - 3t^2 + 3t - 1\right) + \left(3t^2 - 6t + 3\right) - 2 = t^3 - 3t$.

(b) $t^3 - 3t = t\left(t^2 - 3\right)$ polinomunun kökleri 0 ve $\pm\sqrt{3}$'tür. $x = t - 1$ ile çözümler $-1$ ve $-1 \pm \sqrt{3}$'tür.
:::

::: solution exr:rrt-irrational-sum
(a) $\left(1 + \sqrt{2}\right)^2 - 2\left(1 + \sqrt{2}\right) - 1 = 3 + 2\sqrt{2} - 2 - 2\sqrt{2} - 1 = 0$.

(b) Monik $x^2 - 2x - 1$ polinomunun adayları $\pm 1$'dir ve değerler $-2$ ile 2'dir. Demek ki rasyonel kök yoktur ve $1 + \sqrt{2}$ irrasyoneldir. İkinci ispat: $\sqrt{2}$ irrasyoneldir ve @prop:rrt-sum-rational uyarınca $\sqrt{2}$ ile rasyonel sayı 1'in toplamı irrasyoneldir.
:::

::: solution exr:rrt-cardano-clean
Burada $\frac{q}{2} = -13$ ve $\frac{p}{3} = 3$, bu yüzden $D = 169 + 27 = 196$ ve $\sqrt{D} = 14$. Formül şunu verir:
$$ t_0 = \sqrt[3]{13 + 14} + \sqrt[3]{13 - 14} = \sqrt[3]{27} + \sqrt[3]{-1} = 3 - 1 = 2. $$
Kontrol: $8 + 18 - 26 = 0$. $D > 0$ olduğu için @prop:rrt-one-root uyarınca 2 tek gerçek köktür. Doğrudan: $t^3 + 9t - 26 = (t - 2)\left(t^2 + 2t + 13\right)$ ve ikinci dereceden çarpanın diskriminantı $4 - 52 < 0$'dır.
:::

::: solution exr:rrt-parity
(a) $f(x) = \sum a_kx^k$ yazın. O zaman $f(a) - f(b) = \sum a_k\left(a^k - b^k\right)$. İpucuna göre her $a^k - b^k$ farkı, $a - b$ çarpı bir tam sayıdır. Bu yüzden $a - b$ sayısı bu toplamı böler.

(b) $r$ bir tam sayı olsun. $r$ çiftse $r - 0$ çifttir ve (a) uyarınca $f(r) - f(0)$'ı böler. Böylece $f(r) - f(0)$ çift sayıdır ve $f(r)$, $f(0)$ gibi tek sayıdır. $r$ tekse $r - 1$ çifttir ve aynı biçimde $f(r)$, $f(1)$ gibi tek sayıdır. 0 tek sayı değildir, bu yüzden $r$ kök değildir.

(c) $f(0) = 7$ ve $f(1) = 11$ tek sayıdır. (b) uyarınca tam sayı kök yoktur.
:::

::: hint exr:rrt-cardano-sum
$u = \sqrt[3]{2 + \sqrt{5}}$ ve $v = \sqrt[3]{2 - \sqrt{5}}$ olsun. O zaman $u^3 + v^3 = 4$ ve $uv = \sqrt[3]{4 - 5} = -1$. $t = u + v$ için $t^3 = u^3 + v^3 + 3uv\,t = 4 - 3t$ bulunur, bu yüzden $t$, $t^3 + 3t - 4$ polinomunun köküdür. Bu polinom $(t - 1)\left(t^2 + t + 4\right)$'tür ve $1 - 16 < 0$ olduğu için ikinci dereceden çarpanın gerçek kökü yoktur. Demek ki $t = 1$.
:::

::: hint exr:rrt-monic-trick
(a) $4f(x) = 8x^3 + 4x^2 + 4x - 4 = (2x)^3 + (2x)^2 + 2(2x) - 4$.

(b) $y$ cinsinden polinom monik olduğu için bir rasyonel kök 4'ü böler. $y = 1$'deki değer $1 + 1 + 2 - 4 = 0$'dır ve $y^3 + y^2 + 2y - 4 = (y - 1)\left(y^2 + 2y + 4\right)$, burada ikinci dereceden çarpanın gerçek kökü yoktur. Demek ki $y = 1$ ve $x = \frac{1}{2}$, $f$'nin tek rasyonel köküdür. Gerçekten $f(x) = (2x - 1)\left(x^2 + x + 1\right)$.

(c) $f(x) = a_nx^n + \cdots + a_0$ için $a_n^{n-1}$ ile çarpın. $a_kx^k$ terimi $a_ka_n^{n-1-k}\,(a_nx)^k$ olur ve baş terim $(a_nx)^n$ olur. Böylece $y = a_nx$ ile $y$ cinsinden, tam sayı katsayılı bir monik polinom elde ederiz. Rasyonel kökleri tam sayılardır ve $f$'nin rasyonel kökleri bu tam sayıların $a_n$'ye bölünmüş hâlidir.
:::

::: hint exr:rrt-negative-d
(a) 4 kökü ve $x^2 + 4x + 1$ bölümü, @ex:rrt-negative-d içindeki gibi 4 ve $-2 \pm \sqrt{3}$ köklerini verir.

(b) $(2 + i)^3 = 8 + 12i + 6i^2 + i^3 = 8 + 12i - 6 - i = 2 + 11i$. İkincisi için $i$ yerine $-i$ yazın.

(c) Burada $-\frac{q}{2} = 2$, bu yüzden formül $\sqrt[3]{2 + 11i} + \sqrt[3]{2 - 11i}$ verir. (b) uyarınca $(2 + i) + (2 - i) = 4$ alabiliriz; bu da rasyonel köktür.
:::

::: hint exr:rrt-sum-sqrt
$\alpha = \sqrt{2} + \sqrt{5}$ olsun. O zaman $\alpha^2 = 7 + 2\sqrt{10}$, bu yüzden $\left(\alpha^2 - 7\right)^2 = 40$ ve $\alpha$, $x^4 - 14x^2 + 9$ polinomunun köküdür. Adaylar $\pm 1$, $\pm 3$ ve $\pm 9$'dur ve değerler $-4$, $-36$ ve 5436'dır. Demek ki rasyonel kök yoktur ve $\alpha$ irrasyoneldir.
:::

::: solution exr:rrt-theodorus
(a) 2 ile 17 arasında 4, 9 ve 16 dışındaki bütün $n$ için, yani $n = 2, 3, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15, 17$ için.

(b) @thm:rrt-roots uyarınca $\sqrt{n}$ bir tam sayıdır ya da irrasyoneldir. $\sqrt{n}$, ancak ve ancak $n$ bir tam kare ise tam sayıdır. 2 ile 17 arasındaki tam kareler yalnızca 4, 9 ve 16'dır.

(c) $\sqrt{3} = \frac{p}{q}$ olduğunu ve $p$ ile $q$'nun aralarında asal doğal sayılar olduğunu varsayın. O zaman $p^2 = 3q^2$, bu yüzden 3 asalı $p \cdot p$'yi böler ve @prop:prm-euclid uyarınca $p$'yi böler. $p = 3k$ yazın. O zaman $9k^2 = 3q^2$, yani $q^2 = 3k^2$ ve aynı biçimde 3, $q$'yu böler. Demek ki 3, $p$ ile $q$'nun ortak bölenidir ve bu bir çelişkidir.

(d) $p^2 = 4q^2$ eşitliğinden $p = 2k$ ve sonra $q^2 = k^2$ bulunur, hiçbir şey $q$'nun çift olmasını gerektirmez. Gerçekten $\sqrt{4} = \frac{2}{1}$.
:::
