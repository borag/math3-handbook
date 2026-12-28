---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/solutions.md
source_hash: "53143097"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fta-polynomials
1. Derece $2 + 1 = 3$, baş katsayı $1 \cdot 2 = 2$'dir.
2. $(1 + i)^2 - 2(1 + i) + 2 = 2i - 2 - 2i + 2 = 0$, yani evet. $z^2 - 2z + 2 = (z - 1)^2 + 1 = (z - 1 - i)(z - 1 + i)$ olduğundan $q(z) = z - 1 + i$ olur.
3. $z^3 + 4z = z(z^2 + 4) = z(z - 2i)(z + 2i)$.
:::

::: answer chk:fta-fundamental
1. @thm:fta-conjugate-roots gereğince $2 + i$.
2. $z^2 + 2z + 5$ polinomunun kökleri $-1 \pm 2i$'dir, yani $z^2 + 2z + 5 = (z + 1 - 2i)(z + 1 + 2i)$. Sonra $x^3 - 8 = (x - 2)(x^2 + 2x + 4)$ ve $x^2 + 2x + 4$ için $b^2 - 4d = -12 < 0$'dır.
3. Hayır. Katlılığıyla sayılan üçüncü kök gerçek olmayan bir kök olamaz, çünkü onun eşleniği dördüncü bir kök olurdu. Demek ki üçüncü kök gerçektir. O zaman ya üçüncü bir gerçek köktür ya da iki gerçek kökten birinin katlılığı $2$'dir.
:::

::: answer chk:fta-winding
1. $M = |1| + |-3| = 4$ ve $|a_2| = 1$. $R > 4$ olan her sayı uygundur, örneğin $R = 5$.
2. $L = |a_1| + |a_2| = 0 + 1 = 1$ ve $r L = 1 < 3 = |a_0|$. @lem:fta-small gereğince dolanım sayısı $0$'dır.
3. Hiçbir kök iki çemberin üzerinde değilse üç: $|z| = 2$ içinde $4$ kök, bunlardan $1$'i $|z| = 1$ içinde.
:::

::: answer chk:fta-vieta
1. Toplam $-\frac{-2}{1} = 2$, çarpım $(-1)^4\,\frac{5}{1} = 5$'tir.
2. $(z - 1)(z + 1)(z - 2i) = (z^2 - 1)(z - 2i) = z^3 - 2iz^2 - z + 2i$.
3. $b = -(3 + i + 1 - 2i) = -4 + i$ ve $c = (3 + i)(1 - 2i) = 3 - 6i + i + 2 = 5 - 5i$.
:::

## Alıştırmalar

::: solution exr:fta-degree
(a) Derece $4$, baş katsayı $3$, sabit terim $2$. (b) $(z - i)^3 = z^3 - 3iz^2 - 3z + i$: derece $3$, baş katsayı $1$, sabit terim $i$. (c) İkinci dereceden terimler birbirini götürür, bu yüzden polinom $5z - 1$'dir: derece $1$, baş katsayı $5$, sabit terim $-1$. (d) $(2z + i)(iz - 1) = 2iz^2 - 3z - i$: derece $2$, baş katsayı $2i$, sabit terim $-i$.
:::

::: solution exr:fta-is-root
(a) $i^3 - i^2 + i - 1 = -i + 1 + i - 1 = 0$: evet. (b) $(1 + i)^2 = 2i$ ve $2i - 2 - 2i + 2 = 0$: evet. (c) $(-1 + i)^2 = -2i$ ve $-2i - 2 + 2i - 2 = -4$: hayır. (d) $(2i)^4 = 16$: evet.
:::

::: solution exr:fta-factor
(a) $(z - 3i)(z + 3i)$. (b) Diskriminant $-4$'tür ve karekökleri $\pm 2i$'dir. Yani kökler $\frac{4 \pm 2i}{2} = 2 \pm i$ ve çarpanlar $(z - 2 - i)(z - 2 + i)$'dir. (c) $z^4 - 16 = (z^2 - 4)(z^2 + 4) = (z - 2)(z + 2)(z - 2i)(z + 2i)$. (d) $z^3 + z^2 + z + 1 = (z + 1)(z^2 + 1) = (z + 1)(z - i)(z + i)$.
:::

::: solution exr:fta-conjugate-given
Katsayılar gerçek olduğundan @thm:fta-conjugate-roots gereğince $1 - 2i$ bir köktür. Köklerin toplamı $-\frac{-3}{1} = 3$ olduğundan üçüncü kök $3 - (1 + 2i) - (1 - 2i) = 1$'dir. Kontrol: $1 - 3 + 7 - 5 = 0$.
:::

::: solution exr:fta-sum-product
(a) Toplam $3 + i$, çarpım $4$. (b) Toplam $-\frac{-4}{2} = 2$, çarpım $(-1)^3\,\frac{6}{2} = -3$. (c) Toplam $0$, çarpım $(-1)^5 \cdot (-1) = 1$.
:::

::: solution exr:fta-build-roots
(a) $(z - 2)(z - i)(z + i) = (z - 2)(z^2 + 1) = z^3 - 2z^2 + z - 2$.

(b) $(z - i)(z - 2 - i) = z^2 - (2 + 2i)\,z + i(2 + i) = z^2 - (2 + 2i)\,z + (-1 + 2i)$.

(c) Katsayılar gerçek olduğundan $-3i$ de kök olmalıdır. Yani polinom $(z - 1)(z^2 + 9) = z^3 - z^2 + 9z - 9$'dur.
:::

::: solution exr:fta-multiplicity
$1 - 3 + 2 = 0$. $z^3 - 3z + 2 = (z^3 - 1) - 3(z - 1) = (z - 1)(z^2 + z + 1 - 3) = (z - 1)(z^2 + z - 2)$ yazın ve $z^2 + z - 2 = (z - 1)(z + 2)$ olur. Yani $z^3 - 3z + 2 = (z - 1)^2(z + 2)$. $1$ kökünün katlılığı $2$, $-2$ kökünün katlılığı $1$'dir. $1 + 1 - 2 = 0$ toplamı $-\frac{a_2}{a_3} = 0$ ile uyuşur.
:::

::: solution exr:fta-real-sixth
Altıncı dereceden birim kökler $\pm 1$, $\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$ ve $-\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$'dir. @eq:fta-real-quadratic gereğince gerçek olmayan ilk çift $x^2 - x + 1$, ikinci çift $x^2 + x + 1$ verir. Böylece şu eşitlik geçerlidir:
$$ x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1). $$
:::

::: solution exr:fta-odd
(a) $x^4 + 1$ ya da $(x^2 + 1)^2$.

(b) @cor:fta-real-factors gereğince $5$, $x - r$ çarpanlarının sayısı ile ikinci dereceden çarpanların sayısının iki katının toplamıdır. Yani $x - r$ çarpanlarının sayısı tek sayıdır: $1$, $3$ ya da $5$. Her $x - r$ çarpanı katlılığıyla sayılan bir gerçek kök verir, ikinci dereceden çarpanlar ise vermez.
:::

::: solution exr:fta-symmetric
@thm:fta-vieta gereğince $z_1 + z_2 + z_3 = 2$, $z_1 z_2 + z_1 z_3 + z_2 z_3 = 3$ ve $z_1 z_2 z_3 = 4$. @ex:fta-sum-squares örneğindeki gibi $z_1^2 + z_2^2 + z_3^2 = 2^2 - 2 \cdot 3 = -2$. Bir gerçek sayının karesi negatif değildir, bu yüzden üç kök de gerçek olsaydı toplam en az $0$ olurdu.
:::

::: solution exr:fta-two-circles
$r = 1$ için: $L = |a_1| + |a_2| = 1$ ve $1 \cdot 1 < 2 = |a_0|$, yani dolanım sayısı $0$'dır. $R = 3$ için: $M = |a_0| + |a_1| = 2$ ve $3 > 1$, $3 > 2$, yani dolanım sayısı $2$'dir. $\pm\sqrt{2}\,i$ köklerinin modülü $\sqrt{2}$'dir, $1$ ile $3$ arasındadır: küçük çemberin içinde kök yoktur, her ikisi de büyük çemberin içindedir.
:::

::: solution exr:fta-unity-vieta
$z^5 - 1$ polinomunun kökleri için toplam $e_2$'dir. @thm:fta-vieta gereğince bu $(-1)^2\,\frac{a_3}{a_5} = 0$'dır.
:::

::: hint exr:fta-diagonals
$z^{n - 1} + z^{n - 2} + \dots + z + 1$ ifadesini birinci dereceden çarpanların çarpımı olarak yazın ve $z = 1$ koyun.
:::

::: solution exr:fta-diagonals
$q(z) = z^{n - 1} + \dots + z + 1$ olsun. O zaman $z^n - 1 = (z - 1)\,q(z)$. $k = 1, \dots, n - 1$ için $(\omega^k - 1)\,q(\omega^k) = 0$ ve $\omega^k \ne 1$ olduğundan $q(\omega^k) = 0$. Yani $q$ polinomunun $\omega, \dots, \omega^{n - 1}$ biçiminde $n - 1$ farklı kökü vardır. Derecesi $n - 1$, baş katsayısı $1$ olduğundan @cor:fta-linear-factors gereğince şu eşitlik geçerlidir:
$$ q(z) = (z - \omega)(z - \omega^2) \cdots (z - \omega^{n - 1}). $$
$z = 1$ koyun: $n = (1 - \omega)(1 - \omega^2) \cdots (1 - \omega^{n - 1})$. İki tarafın modülünü alın.
:::

::: hint exr:fta-equal
$p - q$ polinomunun köklerine bakın.
:::

::: solution exr:fta-equal
$d = p - q$ olsun. Katsayıları $p$ ve $q$ katsayılarının farklarıdır ve $n + 1$ farklı $c$ sayısı için $d(c) = 0$'dır. $d$'nin sıfır polinomu olmadığını varsayın. $d$ sabitse $0$ değildir ve kökü yoktur. Aksi hâlde $d$'nin derecesi $1$ ile $n$ arasındadır ve @cor:fta-at-most-n gereğince en fazla $n$ kökü vardır. İki durum da $n + 1$ kök ile çelişir. Demek ki $d$ sıfır polinomudur ve $p$ ile $q$'nun katsayıları aynıdır.
:::

::: hint exr:fta-root-bound
$|c|$'nin sınırdan büyük olduğunu varsayın ve @lem:fta-large lemmasının ispatının ilk kısmını $R = |c|$ ile kullanın.
:::

::: solution exr:fta-root-bound
$R = |c|$ olsun ve $R > 1$, $R > \frac{M}{|a_n|}$ varsayın. @lem:fta-large lemmasının ispatı $|p(c) - a_n c^n| < |a_n c^n|$ verir. $p(c) = 0$ ise bu, yanlış olan $|a_n c^n| < |a_n c^n|$ eşitsizliğini verir. Yani hiçbir kökün modülü sınırdan büyük değildir. $z^3 - z + 1$ için $M = 1 + 1 = 2$ ve sınır $2$'dir. Köklerin modülleri $1.32$ ve $0.87$'dir.
:::

::: hint exr:fta-cubes
Her kök $z_j^3 = z_j - 1$ eşitliğini sağlar. İkinci toplam için ortak paydada yazın.
:::

::: solution exr:fta-cubes
@thm:fta-vieta gereğince $e_1 = 0$, $e_2 = -1$ ve $e_3 = (-1)^3 \cdot 1 = -1$. $j = 1, 2, 3$ için $z_j^3 = z_j - 1$ eşitliklerini toplayın: küplerin toplamı $e_1 - 3 = -3$ olur. Sonra şunu buluruz:
$$ \frac{1}{z_1} + \frac{1}{z_2} + \frac{1}{z_3} = \frac{z_2 z_3 + z_1 z_3 + z_1 z_2}{z_1 z_2 z_3} = \frac{e_2}{e_3} = 1. $$
$e_3 \ne 0$ olduğundan hiçbir kök $0$ değildir.
:::

::: hint exr:fta-real-roots-pair
@cor:fta-real-factors sonucunun ispatındaki son kısmı iki kez kullanın: gerçek bir polinom, gerçek bir ikinci dereceden polinom ile $t$'nin çarpımıysa $t$'nin katsayıları gerçektir.
:::

::: solution exr:fta-real-roots-pair
$s(z) = (z - c)(z - \overline{c}) = z^2 - 2\operatorname{Re} c\; z + |c|^2$ olsun, bu gerçek bir ikinci dereceden polinomdur. $p(z) = (z - c)^2\,q(z)$ yazın. @thm:fta-conjugate-roots gereğince $p(\overline{c}) = 0$. $\overline{c} \ne c$ olduğundan $(\overline{c} - c)^2$ çarpanı $0$ değildir, yani $q(\overline{c}) = 0$ ve $q(z) = (z - \overline{c})\,q_1(z)$. Böylece $t(z) = (z - c)\,q_1(z)$ ile $p = s\,t$ olur. @cor:fta-real-factors sonucunun ispatındaki gibi $t$'nin katsayıları gerçektir. Şimdi $t(c) = 0$ ve @thm:fta-conjugate-roots gereğince $t(\overline{c}) = 0$; aynı şekilde gerçek bir $t_1$ ile $t = s\,t_1$ olur. Böylece $p = s^2\,t_1$ ve $p$'nin derecesi en az $4$'tür.
:::

::: hint exr:fta-min-modulus
$z = c + h$ koyun ve açın: $p(c + h) = p(c) + b_k h^k + b_{k + 1}h^{k + 1} + \dots + b_n h^n$, burada $b_k$, $p(c)$'den sonra gelen ve $0$ olmayan ilk katsayıdır. Bölüm 10 gereğince $u^k = -\frac{p(c)}{b_k}$ olan bir $u$ sayısı vardır. Küçük bir gerçek $t > 0$ için $h = t\,u$ deneyin.
:::

::: solution exr:fta-min-modulus
$h$ değişkenli $p(c + h)$ polinomunun derecesi $n$, baş katsayısı $a_n \ne 0$'dır, bu yüzden $k \ge 1$ olan bir $b_k$ sıfırdan farklıdır. $u$'yu ipucundaki gibi seçin. $0 < t \le 1$ için şu eşitlik geçerlidir:
$$ p(c + tu) = p(c) - p(c)\,t^k + t^{k + 1}\left(b_{k + 1}u^{k + 1} + b_{k + 2}u^{k + 2}\,t + \dots\right). $$
$C = |b_{k + 1}|\,|u|^{k + 1} + \dots + |b_n|\,|u|^n$ olsun. Üçgen eşitsizliği şunu verir:
$$ |p(c + tu)| \le |p(c)|\,(1 - t^k) + C\,t^{k + 1} = |p(c)| - t^k\left(|p(c)| - C\,t\right). $$
Ayrıca $C\,t < |p(c)|$ ise sağ taraf $|p(c)|$'den küçüktür. Yani küçük $t$ için $z = c + tu$ işe yarar. N3 Gerçek Analiz'deki bir teoreme göre $|p|$ düzlemde bir en küçük değer alır. Bu alıştırmaya göre bu değer $0$'dır, bu da @thm:fta-fundamental teoremini yeniden verir.
:::

::: hint exr:fta-real-enough
$p\,\overline{p}$ içinde $z^m$'in katsayısı $\sum_{j + k = m} a_j\,\overline{a_k}$'dır. İkinci kısım için @thm:fta-conjugate-roots teoreminin ispatını kullanın: $\overline{p}(c) = \overline{p(\overline{c})}$.
:::

::: solution exr:fta-real-enough
$\sum_{j + k = m} a_j\,\overline{a_k}$ toplamının eşleniği $\sum_{j + k = m} \overline{a_j}\,a_k$'dır. Bu, $j$ ve $k$ adları değiştirilmiş aynı toplamdır. Yani $p\,\overline{p}$ polinomunun her katsayısı kendi eşleniğine eşittir ve gerçektir.

$p$'nin derecesi $n \ge 1$ olsun ve karmaşık katsayıları olsun. O zaman $p\,\overline{p}$ gerçek katsayılıdır ve derecesi $2n \ge 1$'dir, bu yüzden varsayıma göre karmaşık bir $c$ kökü vardır. O zaman $p(c)\,\overline{p}(c) = 0$. $p(c) = 0$ ise işimiz biter. Değilse $\overline{p}(c) = 0$. @thm:fta-conjugate-roots teoreminin ispatındaki gibi terimlerin eşleniğini alın: $\overline{p}(c) = \overline{p(\overline{c})}$. Yani $p(\overline{c}) = 0$ ve $\overline{c}$, $p$'nin bir köküdür.
:::
