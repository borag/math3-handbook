---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/solutions.md
source_hash: "c6bae97a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cx-cubic
1. $p = 9$ ve $q = 28$, bu yüzden $\frac{q^2}{4} - \frac{p^3}{27} = 196 - 27 = 169$ ve karekökü 13'tür. $t$ değerleri $14 + 13 = 27$ ve $14 - 13 = 1$'dir, küpkökleri 3 ve 1'dir, bu yüzden $x = 3 + 1 = 4$. Kontrol: $64 = 36 + 28$.
2. $x^3 = 6x + 2$ için sayı $1 - 8 = -7$'dir ve negatiftir. $x^3 = 3x + 5$ için sayı $\frac{25}{4} - 1 = \frac{21}{4}$'tür ve pozitiftir. Yalnızca birinci denklem negatif bir sayının karekökünü gerektirir.
3. $1 + 2\sqrt{-1} + \left(\sqrt{-1}\right)^2 = 2\sqrt{-1}$.
:::

::: answer chk:cx-numbers
1. $-2$ ve $5$; $7$ ve $0$; $0$ ve $-1$; $\frac{1}{2}$ ve $-\frac{3}{2}$.
2. $0 + 4i$ ve $-\frac{1}{3}i$ saf sanaldır, $\pi$ gerçektir, $2 - i$ ise ikisi de değildir.
3. $2x = 6$ ve $x + y = 1$, bu yüzden $x = 3$ ve $y = -2$.
:::

::: answer chk:cx-arithmetic
1. $2 + 3i$, $4 - 7i$ ve $-3 + 15i + 2i - 10i^2 = 7 + 17i$.
2. $i^7 = i^4 i^3 = -i$, $i^{100} = (i^4)^{25} = 1$ ve $2027 = 4 \cdot 506 + 3$ olduğu için $i^{2027} = -i$.
3. $(1 - i)^2 = 1 - 2i + i^2 = -2i$ ve $(1 - i)^4 = (-2i)^2 = -4$.
:::

::: answer chk:cx-conjugate
1. $4 + 7i$, $3i$ ve $6$.
2. $25 + 4 = 29$.
3. $\frac{(2 + 3i)(1 - i)}{2} = \frac{2 - 2i + 3i - 3i^2}{2} = \frac{5}{2} + \frac{1}{2}i$. Kontrol: $\left(\frac{5}{2} + \frac{1}{2}i\right)(1 + i) = \frac{5}{2} + \frac{5}{2}i + \frac{1}{2}i - \frac{1}{2} = 2 + 3i$. Ayrıca $\frac{1}{3 - 4i} = \frac{3 + 4i}{25}$.
:::

::: answer chk:cx-quadratics
1. $z = \pm 5i$ ve $z = \pm i\sqrt{8} = \pm 2\sqrt{2}\,i$.
2. $D = 16 - 52 = -36$, bu yüzden $z = \frac{-4 \pm 6i}{2} = -2 \pm 3i$.
3. Diğer çözüm $2 + 5i$'dir. Toplam 4, çarpım $4 + 25 = 29$'dur, bu yüzden $z^2 - 4z + 29 = 0$.
4. Hayır. $\sqrt{-2} \cdot \sqrt{-8} = i\sqrt{2} \cdot i\sqrt{8} = i^2 \sqrt{16} = -4$.
:::

## Alıştırmalar

::: solution exr:cx-parts
(a) $6$ ve $-1$, hiçbiri. (b) $-4$ ve $0$, gerçek. (c) $0$ ve $7$, saf sanal. (d) $\frac{2}{3}$ ve $\frac{1}{3}$, hiçbiri. (e) $i^2 = -1$, bu yüzden $-1$ ve $0$, gerçek. (f) $0$ ve $0$, gerçek. Sanal kısmı 0 olduğu için saf sanal değildir.
:::

::: solution exr:cx-compute
(a) $6 - 2i$. (b) $2 + 4i$. (c) $8 - 12i + 2i - 3i^2 = 11 - 10i$. (d) $1 + 4i + 4i^2 = -3 + 4i$. (e) $4 - i^2 = 5$. (f) $i - i^2 = 1 + i$. (g) $(1 + i)^2 (1 + i) = 2i(1 + i) = -2 + 2i$.
:::

::: solution exr:cx-powers
(a) $i^9 = i^8 \cdot i = i$. (b) $i^{15} = i^{12} \cdot i^3 = -i$. (c) $42 = 4 \cdot 10 + 2$, bu yüzden $i^{42} = -1$. (d) $(-i)^5 = -i^5 = -i$. (e) Döngünün iki tam turu vardır ve her birinin toplamı $i - 1 - i + 1 = 0$'dır, bu yüzden toplam 0'dır. (f) $i^3 = -i$ ve $(-i) \cdot i = 1$ olduğu için $\frac{1}{-i} = i$.
:::

::: solution exr:cx-conjugates
$\overline{z} = 2 + 5i$, $\overline{w} = -1 - 3i$, $z\overline{z} = 4 + 25 = 29$, $z + \overline{z} = 4$ ve $z - \overline{z} = -10i$. Sonra, $zw = -2 + 6i + 5i - 15i^2 = 13 + 11i$, bu yüzden $\overline{zw} = 13 - 11i$. Ayrıca $\overline{z}\,\overline{w} = (2 + 5i)(-1 - 3i) = -2 - 6i - 5i - 15i^2 = 13 - 11i$. İkisi, @prop:cx-conj-rules önermesinin (c) maddesinin söylediği gibi eşittir.
:::

::: solution exr:cx-solve-simple
(a) $\pm 4i$. (b) $\pm i\sqrt{7}$. (c) $\pm 3i$. (d) $D = 4 - 8 = -4$, bu yüzden $z = \frac{-2 \pm 2i}{2} = -1 \pm i$.
:::

::: solution exr:cx-root-pitfall
(a) $\sqrt{-3} \cdot \sqrt{-12} = i\sqrt{3} \cdot i\sqrt{12} = i^2 \sqrt{36} = -6$, ama $\sqrt{(-3)(-12)} = \sqrt{36} = 6$.

(b) $\sqrt{-3} \cdot \sqrt{12} = i\sqrt{36} = 6i$ ve $\sqrt{-36} = 6i$. Bunlar uyuşur.

(c) Kural (a) şıkkında geçerli değildir, çünkü köklerin içindeki iki sayı da negatiftir ve iki $i$ çarpanı $i^2 = -1$ verir.
:::

::: solution exr:cx-divide
(a) $\frac{(1 + 3i)(1 + i)}{2} = \frac{1 + i + 3i + 3i^2}{2} = \frac{-2 + 4i}{2} = -1 + 2i$. Kontrol: $(-1 + 2i)(1 - i) = -1 + i + 2i - 2i^2 = 1 + 3i$.

(b) $\frac{(4 - 2i)(-i)}{i \cdot (-i)} = -4i + 2i^2 = -2 - 4i$.

(c) $\frac{5(2 + i)}{5} = 2 + i$.

(d) $\frac{(2 + i)(3 - 4i)}{25} = \frac{6 - 8i + 3i - 4i^2}{25} = \frac{10 - 5i}{25} = \frac{2}{5} - \frac{1}{5}i$.
:::

::: solution exr:cx-equal-solve
(a) $2x - y = 1$ ve $x + y = 5$. Toplayın: $3x = 6$, bu yüzden $x = 2$ ve $y = 3$.

(b) $x + yi = \frac{7 + 4i}{1 + 2i} = \frac{(7 + 4i)(1 - 2i)}{5} = \frac{7 - 14i + 4i - 8i^2}{5} = \frac{15 - 10i}{5} = 3 - 2i$, bu yüzden $x = 3$ ve $y = -2$.
:::

::: solution exr:cx-real-condition
$(1 + ti)(2 + i) = 2 + i + 2ti + ti^2 = (2 - t) + (1 + 2t)i$. $1 + 2t = 0$, yani $t = -\frac{1}{2}$ olduğunda gerçektir ve değeri $\frac{5}{2}$'dir. $2 - t = 0$ ve $1 + 2t \ne 0$, yani $t = 2$ olduğunda saf sanaldır ve değeri $5i$'dir.
:::

::: solution exr:cx-quadratics
(a) $D = 36 - 52 = -16$, bu yüzden $z = \frac{6 \pm 4i}{2} = 3 \pm 2i$.

(b) $D = 4 - 12 = -8$, bu yüzden $z = \frac{2 \pm i\sqrt{8}}{6} = \frac{1 \pm i\sqrt{2}}{3}$.

(c) $D = 1 - 4 = -3$, bu yüzden $z = \frac{-1 \pm i\sqrt{3}}{2}$. Toplam $-1 = -\frac{b}{a}$, çarpım $\frac{1}{4} + \frac{3}{4} = 1 = \frac{c}{a}$'dır.
:::

::: solution exr:cx-from-roots
(a) Diğer çözüm $-1 - 4i$'dir. Toplam $-2$, çarpım $1 + 16 = 17$'dir, bu yüzden $z^2 + 2z + 17 = 0$.

(b) Toplam 0, çarpım $-4i^2 = 4$'tür, bu yüzden $z^2 + 4 = 0$.

(c) Hayır. Katsayılar gerçekse ya iki çözüm de gerçektir ya da diskriminant negatiftir ve çözümler eşleniktir. $i$ gerçek değildir, bu yüzden diğer çözüm $1 + i$ değil, $\overline{i} = -i$ olmalıdır.
:::

::: solution exr:cx-sqrt
$-5 + 12i$ için: $x^2 - y^2 = -5$ ve $xy = 6$. $y = \frac{6}{x}$ ile $x^4 + 5x^2 - 36 = 0$ buluruz, bu yüzden $(x^2 + 9)(x^2 - 4) = 0$ ve $x^2 = 4$. Kökler $2 + 3i$ ve $-2 - 3i$'dir. Kontrol: $(2 + 3i)^2 = 4 + 12i - 9 = -5 + 12i$.

$2i$ için: $x^2 - y^2 = 0$ ve $xy = 1$. Bu yüzden $y = x$ ya da $y = -x$ olur ve $xy = 1 > 0$ olduğu için $y = -x$ elenir. Sonra $x^2 = 1$ olur ve kökler $1 + i$ ve $-1 - i$'dir. Kontrol: $(1 + i)^2 = 2i$.
:::

::: solution exr:cx-false-proof
Üçüncü adım, $\sqrt{-1} \cdot \sqrt{-1} = \sqrt{(-1)(-1)}$, yanlıştır. $\sqrt{a}\sqrt{b} = \sqrt{ab}$ kuralını $a$ ve $b$ ikisi de negatifken kullanır ve orada kural yanlıştır (@pit:cx-root-product). Doğru değer $\sqrt{-1} \cdot \sqrt{-1} = i \cdot i = -1$'dir.
:::

::: solution exr:cx-cardano-use
$p = 6$ ve $q = 6$, bu yüzden $\frac{q^2}{4} - \frac{p^3}{27} = 9 - 8 = 1$. $t$ değerleri $3 + 1 = 4$ ve $3 - 1 = 2$'dir, bu yüzden $x = \sqrt[3]{4} + \sqrt[3]{2}$. Kontrol: $uv = \sqrt[3]{8} = 2$, bu yüzden $3uv = 6$ ve $u^3 + v^3 = 4 + 2 = 6$. Kısım 1'deki $(u + v)^3$ açılımına göre $x^3 = 3uv \cdot x + (u^3 + v^3) = 6x + 6$.
:::

::: solution exr:cx-bombelli-other
$x^3 - 15x - 4 = (x - 4)(x^2 + 4x + 1)$. $x^2 + 4x + 1 = 0$ denkleminde $D = 16 - 4 = 12$'dir, bu yüzden $x = \frac{-4 \pm \sqrt{12}}{2} = -2 \pm \sqrt{3}$. Bunlar, @fig:cx-opening içindeki grafiğin $x$ eksenini kestiği, yaklaşık $-3.73$ ve $-0.27$ olan diğer iki noktadır.
:::

::: hint exr:cx-associative
Önce $zw$'yi hesaplayıp $u$ ile çarpın, sonra önce $wu$'yu hesaplayın. Sonucun her kısmı, üç harfli dört çarpımın toplamıdır.
:::

::: solution exr:cx-associative
$zw = (ac - bd) + (ad + bc)i$, bu yüzden şunu buluruz:
$$ (zw)u = (ace - bde - adf - bcf) + (acf - bdf + ade + bce)i. $$
$wu = (ce - df) + (cf + de)i$, bu yüzden şunu buluruz:
$$ z(wu) = (ace - adf - bcf - bde) + (acf + ade + bce - bdf)i. $$
Gerçek kısımlarda aynı dört terim vardır, sanal kısımlarda da öyle.
:::

::: hint exr:cx-sqrt-general
\(a) için iki gerçek denklem $x^2 - y^2 = a$ ve $2xy = b$'dir. $(x^2 + y^2)^2 = (x^2 - y^2)^2 + (2xy)^2$ ifadesini hesaplayın.
:::

::: solution exr:cx-sqrt-general
(a) $(x^2 + y^2)^2 = (x^2 - y^2)^2 + 4x^2 y^2 = a^2 + b^2$. $x^2 + y^2 \ge 0$ olduğu için $x^2 + y^2 = \sqrt{a^2 + b^2}$ buluruz.

(b) Bunu $x^2 - y^2 = a$ ile toplayın ve çıkarın, şunu bulursunuz:
$$ x^2 = \frac{\sqrt{a^2 + b^2} + a}{2}, \qquad y^2 = \frac{\sqrt{a^2 + b^2} - a}{2}. $$
$b \ne 0$ olduğu için $\sqrt{a^2 + b^2} > |a|$ olur, bu yüzden ikisi de pozitiftir. Böylece $x$ için iki seçenek vardır ve her seçenek için $y = \frac{b}{2x}$ belirlidir. Bu, tam olarak iki karekök verir: $x + yi$ ve $-x - yi$. Bunlar ters işaretlidir. Her biri bir kareköktür: $x$ ve $y$ değerleri $2xy = b$'yi sağlar ve iki formül gereği $x^2 - y^2 = a$ olur.

(c) $3 + 4i$ için: $\sqrt{9 + 16} = 5$, bu yüzden $x^2 = 4$ ve $y^2 = 1$. $x = 2$ ile $y = \frac{4}{4} = 1$ buluruz. Kökler @ex:cx-sqrt-3-4i örneğindeki gibi $\pm(2 + i)$'dir.
:::

::: hint exr:cx-complex-coefficients
Tam kareye tamamlayın: $\left(z - \frac{3}{2}\right)^2 = \frac{-3 + 4i}{4}$. $-3 + 4i$ sayısının kareköklerini @ex:cx-sqrt-3-4i örneğindeki gibi bulun.
:::

::: solution exr:cx-complex-coefficients
$z^2 - 3z + (3 - i) = \left(z - \frac{3}{2}\right)^2 - \frac{9}{4} + 3 - i$, bu yüzden denklem $\left(z - \frac{3}{2}\right)^2 = \frac{-3 + 4i}{4}$ olur. $(x + yi)^2 = -3 + 4i$ için $x^2 - y^2 = -3$ ve $xy = 2$ gerekir, bu yüzden $x^4 + 3x^2 - 4 = 0$, $(x^2 + 4)(x^2 - 1) = 0$ olur ve kökler $\pm(1 + 2i)$'dir. Böylece $z - \frac{3}{2} = \pm\frac{1 + 2i}{2}$ ve $z = 2 + i$ ya da $z = 1 - i$. Vieta ile kontrol: toplam 3'tür ve $(2 + i)(1 - i) = 2 - 2i + i - i^2 = 3 - i$. Çözümler eşlenik değildir. $3 - i$ katsayısı gerçek olmadığı için @thm:cx-quadratic teoremi burada uygulanmaz.
:::

::: hint exr:cx-depress
\(c) için yalnızca $y^2$ içeren terimleri açın. Bunlar $\left(y - \frac{b}{3}\right)^3$ ifadesinden ve $b\left(y - \frac{b}{3}\right)^2$ ifadesinden gelir.
:::

::: solution exr:cx-depress
(a) $(y + 2)^3 - 6(y + 2)^2 + 9(y + 2) - 4 = (y^3 + 6y^2 + 12y + 8) - (6y^2 + 24y + 24) + (9y + 18) - 4 = y^3 - 3y - 2$. Bu yüzden denklem $y^3 = 3y + 2$ olur.

(b) $p = 3$ ve $q = 2$, bu yüzden $\frac{q^2}{4} - \frac{p^3}{27} = 1 - 1 = 0$. $t$'nin iki değeri de 1'dir, bu yüzden $y = 1 + 1 = 2$ ve $x = 4$. Kontrol: $64 - 96 + 36 - 4 = 0$.

(c) $\left(y - \frac{b}{3}\right)^3$ ifadesinin $y^2$ terimi $3 \cdot y^2 \cdot \left(-\frac{b}{3}\right) = -by^2$'dir ve $b\left(y - \frac{b}{3}\right)^2$ ifadesinin $y^2$ terimi $by^2$'dir. $cx$ ve $d$ terimleri $y^2$ vermez. Bu yüzden $y^2$ terimleri birbirini götürür.
:::

::: hint exr:cx-conj-poly
@prop:cx-conj-rules önermesinin (c) maddesi gereğince bir kuvvetin eşleniği, eşleniğin kuvvetidir. Gerçek bir sayının eşleniği sayının kendisidir.
:::

::: solution exr:cx-conj-poly
(a) @prop:cx-conj-rules önermesinin (c) ve (d) maddeleri gereğince $\overline{z^3} = \overline{z}^3$, $\overline{bz^2} = \overline{b}\,\overline{z}^2 = b\overline{z}^2$, $\overline{cz} = c\overline{z}$ ve $\overline{d} = d$. Bir toplamın eşleniği eşleniklerin toplamıdır, bu yüzden $\overline{p(z)} = \overline{z}^3 + b\overline{z}^2 + c\overline{z} + d = p(\overline{z})$.

(b) $p(z) = 0$ ise $p(\overline{z}) = \overline{0} = 0$ olur.

(c) $(1 + i)^2 = 2i$ ve $(1 + i)^3 = -2 + 2i$, bu yüzden $p(1 + i) = (-2 + 2i) - 8i + (6 + 6i) - 4 = 0$. (b) şıkkı gereğince $1 - i$ de bir çözümdür. İkisi $(z - 1 - i)(z - 1 + i) = z^2 - 2z + 2$ çarpanını verir ve $z^3 - 4z^2 + 6z - 4 = (z^2 - 2z + 2)(z - 2)$. Çözümler $1 + i$, $1 - i$ ve $2$'dir.
:::

::: hint exr:cx-z-squared-conj
$z = x + yi$ yazın ve kısımları karşılaştırın: $x^2 - y^2 = x$ ve $2xy = -y$. İkinci denklem $y = 0$ ya da $x = -\frac{1}{2}$ verir. Dört çözüm vardır. Bölüm 10'da bunlardan üçü yeniden karşımıza çıkar.
:::
