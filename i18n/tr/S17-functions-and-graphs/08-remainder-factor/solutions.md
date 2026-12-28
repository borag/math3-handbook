---
title: Çözümler
source: content/S17-functions-and-graphs/08-remainder-factor/solutions.md
source_hash: "e8fd9ca2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rft-remainder
1. $x - 2$ ile: $16 - 12 + 5 = 9$. $x + 2$ ile: $-2$ için değer de $16 - 12 + 5 = 9$'dur, çünkü yalnızca çift kuvvetler var.
2. $-1$ için değer: $1 + 1 + 1 = 3$.
3. $3x - 2$ ifadesinin kökü $\frac{2}{3}$'tür ve $3 \cdot \frac{4}{9} - \frac{2}{3} + 2 = \frac{4}{3} - \frac{2}{3} + 2 = \frac{8}{3}$.
4. 2 için değer $4 + 2k - 3 = 1 + 2k$'dir. $1 + 2k = 7$ eşitliğinden $k = 3$ bulunur.
:::

::: answer chk:rft-factor
1. 2 için değer $8 - 12 + 4 = 0$'dır, bu yüzden $x - 2$ bir çarpandır. $-1$ için değer $-1 - 3 + 4 = 0$'dır, bu yüzden $x + 1$ de bir çarpandır. Gerçekte $x^3 - 3x^2 + 4 = (x + 1)(x - 2)^2$.
2. 1 için değer $1 - 7 + 6 = 0$'dır. $x - 1$ ile Horner yöntemi alt satır olarak $1, 1, -6, 0$ verir, bu yüzden $x^3 - 7x + 6 = (x - 1)\left(x^2 + x - 6\right) = (x - 1)(x - 2)(x + 3)$.
3. 1 için değer $1 + k + k - 6 = 2k - 5$'tir. Bu yalnızca $k = \frac{5}{2}$ için 0 olur.
4. @cor:rft-distinct-roots gereğince $(x - 3)(x + 1) = x^2 - 2x - 3$ bir çarpandır.
:::

::: answer chk:rft-at-most-n
1. En çok altı. Örneğin $x^6 + 1$'in kökü yoktur, çünkü $x^6 + 1 \ge 1$.
2. $x^3 - 4x = x(x - 2)(x + 2)$ ve kökleri 0, 2 ve $-2$'dir. Derece 3'tür, bu yüzden @thm:rft-at-most-n gereğince başka kök yoktur.
3. Dört kökü var, bu 3'ten fazladır. @cor:rft-zero gereğince $p$ sıfır polinomudur.
4. Hayır. @cor:rft-horizontal gereğince bir doğru, üçüncü dereceden bir polinomun grafiğiyle en çok üç noktada kesişir.
:::

::: answer chk:rft-identity
1. $x^2$'nin katsayılarını karşılaştırın: $a = 1$. $x = 2$ için: $c = 4 - 2 + 1 = 3$. $x$'in katsayıları $-4a + b = -1$ verir, bu yüzden $b = 3$.
2. Evet: ikisi de 0'dır ya da derecesi en çok 4'tür ve beş sayıda aynı değeri alırlar, bu yüzden @thm:rft-identity gereğince eşittirler. Dört sayı yetmez. Örneğin $x^4$ ile $x^4 + x(x - 1)(x - 2)(x - 3)$ 0, 1, 2, 3'te aynı değeri alır ama farklıdırlar.
3. $3 = A(x + 3) + Bx$ olmalı. $x = 0$ için: $A = 1$. $x = -3$ için: $3 = -3B$, yani $B = -1$.
:::

::: answer chk:rft-interpolate
1. İki noktadan geçen doğrunun eğimi $\frac{10 - 4}{3 - 1} = 3$'tür, bu yüzden doğru $y = 4 + 3(x - 1) = 3x + 1$'dir.
2. 3 ile başlayın. Sonra $3 + bx$ için $3 + b = 2$ olduğundan $b = -1$. Sonra $3 - x + c\,x(x - 1)$ için $3 - 2 + 2c = 3$ olduğundan $c = 1$. Polinom $3 - x + x(x - 1) = x^2 - 2x + 3$'tür.
3. $2x - 1$ polinomu. Derecesi 1'dir, yani en çok 3'tür ve doğru değerleri alır, bu yüzden @thm:rft-interpolation içindeki teklik gereğince interpolasyon polinomu odur.
4. İki noktanın birinci koordinatları aynı, ikinci koordinatları farklıdır. Bir polinomun 2'de yalnızca bir değeri vardır.
:::

## Alıştırmalar

::: solution exr:rft-remainder-basic
(a) $8 - 4 + 5 = 9$. (b) $-1 + 2 + 5 = 6$. (c) $1 + 1 + 1 + 1 + 1 = 5$. (d) @cor:rft-linear gereğince $\frac{1}{2}$ için değer: $2 \cdot \frac{1}{8} - \frac{1}{2} + 4 = \frac{1}{4} - \frac{1}{2} + 4 = \frac{15}{4}$.
:::

::: solution exr:rft-factor-check
(a) $p(1) = 1 - 3 + 2 = 0$, $p(-1) = -1 + 3 + 2 = 4$, $p(2) = 8 - 6 + 2 = 4$, $p(-2) = -8 + 6 + 2 = 0$.

(b) Çarpan teoremi gereğince $x - 1$ ve $x + 2$ çarpandır, $x + 1$ ve $x - 2$ çarpan değildir.

(c) @cor:rft-distinct-roots gereğince $(x - 1)(x + 2) = x^2 + x - 2$ bir çarpandır. Yazılı bölme $x^3 - 3x + 2 = \left(x^2 + x - 2\right)(x - 1)$ verir, bu yüzden $p(x) = (x - 1)^2(x + 2)$.
:::

::: solution exr:rft-root-count
(a) Hayır. @thm:rft-at-most-n gereğince en çok dört farklı kökü olabilir.

(b) Örneğin $x^3 + x = x\left(x^2 + 1\right)$ polinomunun tek kökü 0'dır, $x^4 - 1 = (x - 1)(x + 1)\left(x^2 + 1\right)$ polinomunun kökleri ise yalnızca 1 ve $-1$'dir.

(c) Üç kökü var, bu 2'den fazladır. @cor:rft-zero gereğince $p$ sıfır polinomudur.
:::

::: solution exr:rft-compare
Açın: $a(x - 1)^2 + b(x - 1) + c = a\,x^2 + (b - 2a)\,x + (a - b + c)$. @thm:rft-identity gereğince $a = 3$, $b - 2a = -5$ ve $a - b + c = 3$. Böylece $a = 3$, $b = 1$ ve $c = 1$. $x = 2$ için kontrol: sol taraf $3 + 1 + 1 = 5$, sağ taraf $12 - 10 + 3 = 5$.
:::

::: solution exr:rft-factor-cubic
$p(x) = x^3 + 2x^2 - 5x - 6$ olsun. O zaman $p(-1) = -1 + 2 + 5 - 6 = 0$. $x + 1$ ile Horner yöntemi alt satır olarak $1, 1, -6, 0$ verir, bu yüzden $p(x) = (x + 1)\left(x^2 + x - 6\right) = (x + 1)(x - 2)(x + 3)$.
:::

::: solution exr:rft-interpolate-line
(a) Noktaları teker teker ekleyin. 0 ile başlayın. Sonra $bx$ için $b = 1$. Sonra $x + c\,x(x - 1)$ için $2 + 2c = 4$, yani $c = 1$. Polinom $x + x(x - 1) = x^2$'dir.

(b) 2 ile başlayın. Sonra $2 + b(x - 1)$ için $2 + b = 5$, yani $b = 3$. Sonra $2 + 3(x - 1) + c(x - 1)(x - 2)$ için $2 + 6 + 2c = 10$, yani $c = 1$. Polinom $2 + 3(x - 1) + (x - 1)(x - 2) = x^2 + 1$'dir.
:::

::: solution exr:rft-find-k
(a) Kalan, $-2$ için değerdir: $-8 + 4k + 2 + 2 = 4k - 4$. $4k - 4 = 4$ eşitliğinden $k = 2$ bulunur.

(b) 1 için değer 0 olmalıdır: $1 + k - 1 + 2 = k + 2 = 0$, yani $k = -2$.
:::

::: solution exr:rft-two-unknowns
Çarpan teoremi gereğince 1 ve $-2$ için değerler 0'dır:
$$ 1 + a + b - 6 = 0, \qquad -8 + 4a - 2b - 6 = 0. $$
Böylece $a + b = 5$ ve $2a - b = 7$. Toplayınca $3a = 12$, yani $a = 4$ ve $b = 1$. $x^3 + 4x^2 + x - 6$ polinomunun $(x - 1)(x + 2) = x^2 + x - 2$ çarpanı vardır ve yazılı bölme bölüm olarak $x + 3$ verir. Böylece $x^3 + 4x^2 + x - 6 = (x - 1)(x + 2)(x + 3)$.
:::

::: solution exr:rft-two-remainders
Bölenin derecesi 2'dir, bu yüzden $p(x) = (x - 1)(x + 2)\,q(x) + cx + d$. Kalan teoremi gereğince $p(1) = 2$ ve $p(-2) = -1$. 1 ve $-2$'de çarpım 0'dır, bu yüzden $c + d = 2$ ve $-2c + d = -1$. Çıkarınca $3c = 3$, yani $c = 1$ ve $d = 1$. Kalan $x + 1$'dir.
:::

::: solution exr:rft-powers
(a) $-1$ için değer $-1 + 1 = 0$'dır, bu yüzden $x + 1$ bir çarpandır. $1, 0, 0, 0, 0, 1$ katsayılarıyla $x + 1$'e Horner yöntemiyle bölme, alt satır olarak $1, -1, 1, -1, 1, 0$ verir. Bölüm $x^4 - x^3 + x^2 - x + 1$'dir.

(b) Hayır. $-1$ için değer $1 + 1 = 2$'dir, bu 0 değildir.

(c) $x^n - 1$ polinomunun 1 için değeri 0'dır, bu yüzden $x^n - 1 = (x - 1)\,q(x)$. Bölen $x - 1$ moniktir ve bütün katsayılar tam sayıdır, bu yüzden @prop:pdiv-integer gereğince $q$ bölümünün katsayıları tam sayıdır. $x = 8$ için: $8^n - 1 = 7\,q(8)$ ve $q(8)$ bir tam sayıdır.
:::

::: solution exr:rft-horizontal
(a) $x^3 - 3x = x\left(x^2 - 3\right)$ ifadesi 0, $\sqrt{3}$ ve $-\sqrt{3}$ için 0 olur. Noktalar $(0, 0)$, $(\sqrt{3}, 0)$ ve $(-\sqrt{3}, 0)$'dır.

(b) $(x + 1)^2(x - 2) = \left(x^2 + 2x + 1\right)(x - 2) = x^3 - 3x - 2$. $y = 2$ doğrusu grafikle $x^3 - 3x - 2 = 0$ olduğu yerlerde, yani $x = -1$ ve $x = 2$'de kesişir. Demek ki grafikle iki kez kesişir.

(c) Derece 3'tür, bu yüzden @cor:rft-horizontal gereğince her yatay doğru grafikle en çok üç kez kesişir.
:::

::: solution exr:rft-shift-form
$t = x - 1$ alın, yani $x = t + 1$. O zaman
$$ (t + 1)^3 - 2(t + 1) + 1 = t^3 + 3t^2 + 3t + 1 - 2t - 2 + 1 = t^3 + 3t^2 + t. $$
@thm:rft-identity gereğince $a = 1$, $b = 3$, $c = 1$ ve $d = 0$. $d$ sayısı 1 için değerdir. $d = 0$ olduğundan çarpan teoremi $x - 1$'in bir çarpan olduğunu söyler: $x^3 - 2x + 1 = (x - 1)\left((x - 1)^2 + 3(x - 1) + 1\right)$.
:::

::: solution exr:rft-partial
(a) $2 = A(x + 1) + B(x - 1)$ olmalı. @thm:rft-identity gereğince bu her $x$ için geçerlidir. $x = 1$ için: $2 = 2A$, yani $A = 1$. $x = -1$ için: $2 = -2B$, yani $B = -1$.

(b) (a) gereğince $\frac{2}{n^2 - 1} = \frac{1}{n - 1} - \frac{1}{n + 1}$. $n = 2, \ldots, 10$ için toplamda $3 \le k \le 9$ olan her $\frac{1}{k}$ bir kez $+$ ile, bir kez $-$ ile görünür. Geriye şu kalır:
$$ 1 + \frac{1}{2} - \frac{1}{10} - \frac{1}{11} = \frac{72}{55}. $$
:::

::: solution exr:rft-sequence
(a) @exr:rft-interpolate-line (b) gereğince polinom $x^2 + 1$'dir.

(b) Evet: $4^2 + 1 = 17$ ve $5^2 + 1 = 26$.

(c) Örneğin $x^2 + 1 + (x - 1)(x - 2)(x - 3)(x - 4)(x - 5)$. Çarpım ilk beş konumda 0'dır, bu yüzden beş terim aynıdır. 6'da değer $37 + 120 = 157$'dir, $37$ değil.
:::

::: solution exr:rft-sum-coefficients
(a) $p(x) = a_nx^n + \cdots + a_1x + a_0$ için $p(1) = a_n + \cdots + a_1 + a_0$ bulunur, çünkü 1'in her kuvveti 1'dir.

(b) Bütün katsayıların toplamı $p(1) = 1^{10} = 1$'dir. $-1$'de her çift kuvvet işaretini korur, her tek kuvvet işaret değiştirir. Bu yüzden $p(1) + p(-1)$, çift kuvvetlerin katsayıları toplamı $E$'nin iki katıdır. Burada $p(-1) = 3^{10} = 59049$, bu yüzden $E = \frac{1 + 59049}{2} = 29525$.
:::

::: hint exr:rft-three-values
$q(x) = p(x) - x$ polinomuna bakın. Derecesi 3, baş katsayısı 1 ve kökleri 1, 2, 3'tür. @cor:rft-distinct-roots gereğince $q(x) = (x - 1)(x - 2)(x - 3)$. Böylece $p(4) = 3 \cdot 2 \cdot 1 + 4 = 10$.
:::

::: solution exr:rft-periodic
$p(x + 1) = p(x)$ eşitliğinden $p(1) = p(0)$, $p(2) = p(1) = p(0)$ bulunur ve tümevarım ile her $k \ge 0$ doğal sayısı için $p(k) = p(0)$ olur. $q(x) = p(x) - p(0)$ olsun. O zaman $q$'nun $0, 1, 2, \ldots$ kökleri vardır, yani sonsuz sayıda kökü vardır. $q$ sıfır polinomu olmasaydı bir $n$ derecesi olurdu ve @thm:rft-at-most-n gereğince en çok $n$ kökü olurdu. Demek ki $q$ sıfır polinomudur ve her $x$ için $p(x) = p(0)$'dır.
:::

::: solution exr:rft-big-remainder
$x^2 - 3x + 2 = (x - 1)(x - 2)$ olduğundan $x^{100} = (x - 1)(x - 2)\,q(x) + cx + d$ yazarız. $x = 1$ için: $c + d = 1$. $x = 2$ için: $2c + d = 2^{100}$. Böylece $c = 2^{100} - 1$ ve $d = 2 - 2^{100}$. Kalan şudur:
$$ \left(2^{100} - 1\right)x + 2 - 2^{100}. $$
:::

::: hint exr:rft-no-quadratic
@exr:rft-interpolate-line (a) gereğince ilk üç noktadan geçen, derecesi en çok 2 olan tek polinom $x^2$'dir (@thm:rft-interpolation içindeki teklik). 3'te 9 verir, 10 değil. Dört nokta için de $x(x - 1)(x - 2)$'nin bir katını ekleyin: $x^2 + c\,x(x - 1)(x - 2)$ için $9 + 6c = 10$, yani $c = \frac{1}{6}$. Sonuç $\frac{x^3 + 3x^2 + 2x}{6} = \frac{x(x + 1)(x + 2)}{6}$'dır.
:::

::: solution exr:rft-girard
(a) $p(x) = x^4 - 4x^3 - 7x^2 + 34x - 24$ olsun. O zaman $p(1) = 1 - 4 - 7 + 34 - 24 = 0$, $p(2) = 16 - 32 - 28 + 68 - 24 = 0$, $p(-3) = 81 + 108 - 63 - 102 - 24 = 0$ ve $p(4) = 256 - 256 - 112 + 136 - 24 = 0$. @cor:rft-distinct-roots gereğince $p(x) = (x - 1)(x - 2)(x + 3)(x - 4)\,s(x)$. İki tarafın da derecesi 4 ve baş katsayısı 1'dir, bu yüzden $s = 1$. @thm:rft-at-most-n gereğince başka kök yoktur.

(b) Toplam $1 + 2 - 3 + 4 = 4$'tür. İki kökün çarpımları $2 - 3 + 4 - 6 + 8 - 12 = -7$ verir. Üç kökün çarpımları $-6 + 8 - 12 - 24 = -34$ verir. Dördünün çarpımı $-24$'tür. Bunlar 4, $-7$, $-34$ ve $-24$'tür. $x^3$, $x^2$, $x$ ve 1'in katsayıları, bu sayıların önüne $-, +, -, +$ işaretleri konmuş hâlleridir.

(c) $(x - a)(x - b)(x - c)(x - d)$ ifadesini açın. Açılımdaki her terim, her çarpandan ya $x$'i ya da kökün ters işaretlisini alarak oluşur. $x^3$ içeren terimler bir kök seçer, bu yüzden $x^3$'ün katsayısı $-(a + b + c + d)$'dir. Aynı biçimde $x^2$'nin katsayısı iki kökün çarpımlarının toplamıdır. $x$'in katsayısı üç kökün çarpımları toplamının ters işaretlisidir ve sabit terim $abcd$'dir. Bu, (b)'deki örüntüdür ve S15'teki @thm:vieta-formulas bunun 2. dereceden durumudur.
:::
