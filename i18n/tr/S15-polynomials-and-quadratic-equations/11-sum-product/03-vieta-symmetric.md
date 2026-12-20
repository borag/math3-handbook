---
title: "Köklerle yazılan ifadeler"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/03-vieta-symmetric.md
source_hash: "c89fbf18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 - 5x + 3 = 0$ denkleminin kökleri $\frac{5 \pm \sqrt{13}}{2}$ sayılarıdır. Bu köklerin karelerinin toplamı kaçtır? İki kökün karesini alıp toplayabiliriz, ama bunun için kareköklü ifadelerle biraz uğraşmak gerekir. Vieta formülleri cevabı daha hızlı verir ve kökleri hiç kullanmaz.

## Simetrik ifadeler

::: definition def:vieta-symmetric (Simetrik ifade)
$r$ ve $s$ harflerinden oluşan bir ifade, $r$ ile $s$ yer değiştirdiğinde değişmiyorsa **simetrik ifade**dir.
:::

$r + s$ toplamı ve $rs$ çarpımı simetriktir. $r^2 + s^2$, $\frac1r + \frac1s$, $(r - s)^2$ ve $r^2s + rs^2$ ifadeleri de simetriktir. $r - s$ farkı simetrik değildir: yer değiştirme $s - r$ verir ve $r \ne s$ iken bu farklı bir sayıdır. $r + 2s$ ifadesi de simetrik değildir.

Simetrik ifadeler neden Vieta formülleri için uygundur? Bir denklemin katsayıları hangi kökün $r$, hangisinin $s$ olduğunu söylemez. $S$ toplamı ve $P$ çarpımı çifti verir ama sırasını vermez. @fig:vieta-swap içinde $x + y = 5$ doğrusu ile $xy = 3$ eğrisi iki noktada buluşur: $(r, s)$ ve $(s, r)$. Bu noktalar birbirinin $y = x$ doğrusuna göre ayna görüntüsüdür. Yalnızca $S$ ve $P$ kullanarak hesapladığımız bir sayı, iki sıra için de aynı olmalıdır.

::: figure fig:vieta-swap {fig=s15-vieta-swap width=0.8}
Toplamı $x + y = 5$ olan (bir doğru) ve çarpımı $xy = 3$ olan (iki kollu bir eğri) $(x, y)$ noktaları. İki ortak nokta $(r, s)$ ve $(s, r)$ noktalarıdır ve kesik çizgili $y = x$ doğrusuna göre birbirinin ayna görüntüsüdür.
:::

## Temel formüller

$S = r + s$ ve $P = rs$ olsun. Toplamın karesi (@thm:sp-square-sum) $S^2 = r^2 + 2rs + s^2$ verir. Buradan
$$ r^2 + s^2 = S^2 - 2P. $$
@fig:vieta-square-sum bunu pozitif $r$ ve $s$ için alanlarla gösteriyor.

::: figure fig:vieta-square-sum {fig=s15-vieta-square-sum width=0.6}
Kenarı $r + s$ olan karenin alanı $S^2$'dir. Bu kare, $r^2$ ve $s^2$ alanlı iki kareden ve alanı $rs$ olan iki dikdörtgenden oluşur. Yani $r^2 + s^2 = S^2 - 2P$.
:::

Başka formüller de aynı yolla elde edilir.

::: proposition prop:vieta-symmetric (Toplam ve çarpımla yazılan formüller)
$S = r + s$ ve $P = rs$ olsun. O zaman
$$ r^2 + s^2 = S^2 - 2P, \qquad (r - s)^2 = S^2 - 4P, \qquad r^3 + s^3 = S^3 - 3PS, $$
ve $r$ ile $s$ sıfır değilse
$$ \frac1r + \frac1s = \frac{S}{P}, \qquad \frac{r}{s} + \frac{s}{r} = \frac{S^2 - 2P}{P}. $$
:::

::: proof
İlk formül yukarıda gösterildi. İkincisi için $(r - s)^2 = r^2 + s^2 - 2rs = (S^2 - 2P) - 2P = S^2 - 4P$. Üçüncüsü için toplamın küpü (@prop:sp-cube-sum) $S^3 = r^3 + 3r^2s + 3rs^2 + s^3 = r^3 + s^3 + 3rs(r + s)$ verir, buradan $r^3 + s^3 = S^3 - 3PS$ bulunur. Dördüncüsü için $\frac1r + \frac1s = \frac{s + r}{rs} = \frac{S}{P}$. Sonuncusu için $\frac{r}{s} + \frac{s}{r} = \frac{r^2 + s^2}{rs} = \frac{S^2 - 2P}{P}$.
:::

::: example ex:vieta-symmetric
$r$ ve $s$, $x^2 - 5x + 3 = 0$ denkleminin kökleri olsun. Diskriminant $25 - 12 = 13 > 0$ olduğu için kökler vardır ve $S = 5$, $P = 3$'tür. O zaman
$$ r^2 + s^2 = 25 - 6 = 19, \qquad \frac1r + \frac1s = \frac53, \qquad r^3 + s^3 = 125 - 45 = 80. $$
:::

@prop:vieta-symmetric içindeki ikinci formül, kökler arasındaki uzaklığı verir.

::: proposition prop:vieta-distance (Kökler arasındaki uzaklık)
$ax^2 + bx + c = 0$ denkleminin kökleri $r$ ve $s$, diskriminantı $D \ge 0$ ise
$$ (r - s)^2 = \frac{D}{a^2} \quad \text{ve} \quad |r - s| = \frac{\sqrt{D}}{|a|}. $$
:::

::: proof
@thm:vieta-formulas ve @prop:vieta-symmetric uyarınca $(r - s)^2 = \frac{b^2}{a^2} - \frac{4c}{a} = \frac{b^2 - 4ac}{a^2} = \frac{D}{a^2}$. $|r - s|$ sayısı negatif değildir ve karesi $\frac{D}{a^2}$'dir. Yani $|r - s| = \sqrt{\frac{D}{a^2}} = \frac{\sqrt{D}}{|a|}$.
:::

$x^2 - 5x + 3 = 0$ denkleminin kökleri birbirinden $\sqrt{13}$ uzaktadır. Bu, formülle uyuşur: $\frac{5 + \sqrt{13}}{2}$ ve $\frac{5 - \sqrt{13}}{2}$ kökleri $\sqrt{13}$ kadar farklıdır.

::: pitfall pit:vieta-square-of-sum (Karelerin toplamı)
Karelerin toplamı, toplamın karesi değildir. $x^2 - 5x + 3 = 0$ denkleminin kökleri için $r^2 + s^2 = 19$ olur, ama $(r + s)^2 = 25$'tir. $-2P$ terimini unutmayın.
:::

## Eski denklemlerden yeni denklemler

Bu formüllerle, kökleri başka bir denklemin köklerinden oluşan bir denklemi, köklerin kendisini kullanmadan yazabiliriz.

::: example ex:vieta-new-equation
$r$ ve $s$, $x^2 - 5x + 3 = 0$ denkleminin kökleri olsun. Kökleri $r^2$ ve $s^2$ olan bir denklem bulun.

Yeni köklerin toplamı $r^2 + s^2 = 19$, çarpımı $r^2s^2 = (rs)^2 = 9$'dur. @prop:vieta-converse uyarınca bunlar $t^2 - 19t + 9 = 0$ denkleminin kökleridir.
:::

## Köklerin kuvvetleri

$n = 0, 1, 2, \ldots$ için $p_n = r^n + s^n$ olsun. Yani $p_0 = 2$, $p_1 = S$ ve $p_2 = S^2 - 2P$'dir. Sıradaki sonuç bütün $p_n$ değerlerini adım adım hesaplar.

::: proposition prop:vieta-power-sums (Kuvvetlerin toplamları)
$S = r + s$ ve $P = rs$ olsun ve $p_n = r^n + s^n$ alalım. O zaman her $n \ge 2$ için
$$ p_n = S\,p_{n-1} - P\,p_{n-2}. $$
:::

::: proof
Sağ tarafı açın:
$$ (r + s)(r^{n-1} + s^{n-1}) - rs(r^{n-2} + s^{n-2}) = r^n + rs^{n-1} + sr^{n-1} + s^n - r^{n-1}s - rs^{n-1}. $$
Ortadaki terimler birbirini götürür ve geriye $r^n + s^n = p_n$ kalır.
:::

$x^2 - 5x + 3 = 0$ için, $S = 5$ ve $P = 3$ ile:
$$ p_3 = 5 \cdot 19 - 3 \cdot 5 = 80, \qquad p_4 = 5 \cdot 80 - 3 \cdot 19 = 343. $$
$p_3$ değeri @ex:vieta-symmetric ile uyuşur. Kökler tam sayı olmadığı hâlde her $p_n$ bir tam sayıdır. @exr:vieta-power-sums bunu $x^2 - x - 1 = 0$ denklemi için kullanır.

Örnekler genel bir gerçeği düşündürür. $r$ ve $s$ cinsinden her simetrik polinom, $S$ ve $P$ cinsinden bir polinom olarak yazılabilir. Bunu burada ispatlamıyoruz. Bu, yüksek cebirin bir teoremidir ve harflerin sayısı ne olursa olsun doğrudur.

::: check chk:vieta-symmetric
1. Hangi ifadeler simetriktir? (a) $r^2s + rs^2$ (b) $r^2 - s^2$ (c) $(r + 1)(s + 1)$ (d) $\frac{r}{s}$.
2. $r$ ve $s$, $x^2 - 6x + 4 = 0$ denkleminin kökleri olsun. $r^2 + s^2$, $\frac1r + \frac1s$ ve $|r - s|$ değerlerini bulun.
3. $(r + 1)(s + 1)$ ifadesini $S$ ve $P$ ile yazın.
4. $r$ ve $s$, $x^2 - 3x + 1 = 0$ denkleminin kökleri olsun. $r^4 + s^4$ değerini bulun.
:::
