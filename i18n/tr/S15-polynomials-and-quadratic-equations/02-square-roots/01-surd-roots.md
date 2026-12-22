---
title: Karekökler yeniden
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/01-surd-roots.md
source_hash: "b6748663"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi sayının karesi 49'dur? Hem 7 hem de $-7$ öyledir, çünkü $7^2 = 49$ ve $(-7)^2 = 49$. Bir uzunluk negatif olamaz, bu yüzden bir karenin kenarı için pozitif olanı isteriz. Karekök işareti bu sayıyı seçer.

::: remark rem:surd-sqrt ($\sqrt{a}$ ne demektir)
$a \ge 0$ olsun. $\sqrt{a}$ karekökü, 0 ya da pozitif olan ve karesi $a$ olan sayıdır. Yani $\sqrt{a} \ge 0$ ve $\left(\sqrt{a}\right)^2 = a$. S12, Bölüm 7, her $a \ge 0$ için böyle tek bir sayı olduğunu gösterir. $a < 0$ için bu kitabın sayıları arasında böyle bir sayı yoktur, çünkü her sayının karesi 0 ya da pozitiftir (Bölüm 1).
:::

Böylece $\sqrt{49} = 7$, $\sqrt{0} = 0$, $\sqrt{\frac{9}{25}} = \frac{3}{5}$ ve $\sqrt{0.01} = 0.1$ olur. Her durumda iki şeyi kontrol ederiz: sayı negatif değildir ve karesi kök işaretinin altındaki sayıdır. $\sqrt{-4}$ ifadesinin burada bir anlamı yoktur, çünkü hiçbir sayının karesi $-4$ değildir.

## Kareköklü ifadeler

Bazı kareköklerin değeri, $\sqrt{49} = 7$ gibi, bir doğal sayı ya da bir kesirdir. Çoğu öyle değildir. @fig:surd-opening içindeki küçük karelerin kenarı olan $\sqrt{2}$ bir kesir değildir (aşağıdaki @thm:surd-root2). Ondalık basamakları $1.41421356\ldots$ tekrar eden bir blok olmadan sonsuza kadar sürer. Bu tür köklerin bir adı vardır.

::: definition def:surd-surd (Kareköklü ifade)
Kendisi rasyonel sayı olmayan, $a \ge 0$ rasyonel sayısının $\sqrt{a}$ karekökü bir **kareköklü ifade**dir. Daha geniş anlamda, bu tür köklerle rasyonel sayılardan oluşan $3\sqrt{2}$ ya da $1 + \sqrt{5}$ gibi ifadelere de kareköklü ifade deriz.
:::

Böylece $\sqrt{2}$, $\sqrt{3}$, $\sqrt{50}$ ve $\sqrt{\frac{1}{2}}$ kareköklü ifadelerdir. İngilizcede İngiliz kitapları “surd” (kareköklü ifade), Amerikan kitapları ise çoğu zaman “radical” (köklü ifade) der. $\sqrt{\phantom{a}}$ işaretine kök işareti, altındaki sayıya kök içi denir.

::: example ex:surd-not-surd
$\sqrt{16} = 4$, $\sqrt{\frac{4}{9}} = \frac{2}{3}$ ve $\sqrt{1.44} = 1.2$ kökleri kareköklü ifade değildir, çünkü değerleri rasyoneldir. $\sqrt{-3}$ ifadesi de kareköklü ifade değildir: sayılarımız arasında bir anlamı yoktur.
:::

$\sqrt{2}$'nin bir kesir olmadığını nasıl biliriz? İspatı S12, Bölüm 8 verir. Burada yineliyoruz, çünkü aynı fikir birçok başka kökün de kareköklü ifade olduğunu gösterir.

::: theorem thm:surd-root2 ($\sqrt{2}$ bir kesir değildir)
$p$ ve $q \ge 1$ doğal sayıları için $\left(\frac{p}{q}\right)^2 = 2$ olacak şekilde bir $\frac{p}{q}$ kesri yoktur.
:::

::: proof
Böyle bir kesir olduğunu varsayalım. Ortak çarpanları sadeleştirebiliriz, bu yüzden $\frac{p}{q}$ kesrinin en sade biçimde olduğunu varsayabiliriz: $p$ ve $q$'nun 1'den büyük ortak böleni yoktur. $\frac{p^2}{q^2} = 2$ eşitliğinden $p^2 = 2q^2$ buluruz. Yani $p^2$ çifttir. O zaman $p$ de çifttir, çünkü tek sayının karesi tek sayıdır: $(2k + 1)^2 = 4k^2 + 4k + 1$. $p = 2m$ yazalım. O zaman $4m^2 = 2q^2$ olur, yani $q^2 = 2m^2$ ve $q^2$ çifttir. Aynı gerekçeyle $q$ de çifttir. Şimdi $p$ ve $q$'nun ortak çarpanı 2'dir ve bu, en sade biçimdeki bir kesir için yanlıştır. Demek ki böyle bir kesir olamaz.
:::

Aynı ispat, 2 yerine 3 alınarak, $\sqrt{3}$'ün kareköklü ifade olduğunu gösterir (@exr:surd-root3). Genel olarak @exr:surd-whole-or-surd, bir $n$ doğal sayısı için $\sqrt{n}$ kökünün ya bir doğal sayı ya da bir kareköklü ifade olduğunu gösterir. Hiçbir zaman $\frac{7}{2}$ gibi bir kesir olmaz.

## Köklerden bir sarmal

Pisagor bağıntısı (S12, Bölüm 9), her $\sqrt{n}$ kökünü bir uzunluk olarak çizmenin bir yolunu verir. İki kenarı 1 uzunluğunda olan bir dik üçgenle başlayın. Uzun kenarı $\sqrt{1 + 1} = \sqrt{2}$ olur. Bu kenarın üzerine, diğer kısa kenarı 1 olan ikinci bir dik üçgen koyun. Uzun kenarı $\sqrt{2 + 1} = \sqrt{3}$ olur. Bu şekilde devam edin (@fig:surd-spiral).

::: figure fig:surd-spiral {fig=s15-surd-spiral width=0.7}
Theodoros sarmalı. Her üçgenin bir dik açısı ve uzunluğu 1 olan bir dış kenarı vardır. Merkezden çıkan uzun kenarların uzunlukları $\sqrt{2}, \sqrt{3}, \sqrt{4} = 2, \sqrt{5}, \ldots, \sqrt{17}$'dir. Bir üçgen daha ilk üçgenin üzerine biner.
:::

Her adımda uzun kenarın karesi $1^2 = 1$ kadar artar. Böylece $n - 1$ üçgenden sonra uzun kenar $\sqrt{n}$ olur. Yunan matematikçi Theodoros, $\sqrt{3}, \sqrt{5}, \ldots, \sqrt{17}$ sayılarının kesir olmadığını gösterdi ve sarmal onun adını taşır (notlara bakın).

## Bir karenin kökü

$\sqrt{a^2}$ nedir? $a = 5$ için $\sqrt{25} = 5$ buluruz. $a = -5$ için $\sqrt{(-5)^2} = \sqrt{25} = 5$ buluruz, $-5$ değil. Cevap $a$'nın mutlak değeridir.

::: proposition prop:surd-sqrt-square (Bir karenin kökü)
Her $a$ sayısı için $\sqrt{a^2} = |a|$.
:::

::: proof
$|a|$ sayısı 0 ya da pozitiftir. Karesi $|a|^2 = a^2$'dir: $a \ge 0$ için bu $a \cdot a$, $a < 0$ için $(-a)(-a) = a^2$ olur. Yani $|a|$, 0 ya da pozitif olan ve karesi $a^2$ olan sayıdır. @rem:surd-sqrt gereği bu sayı $\sqrt{a^2}$'dir.
:::

@fig:surd-abs iki tarafı grafik olarak gösteriyor. $x \ge 0$ için $\sqrt{x^2}$ grafiği $y = x$ doğrusudur, $x < 0$ için $y = -x$ doğrusudur.

::: figure fig:surd-abs {fig=s15-surd-abs width=0.6}
$y = \sqrt{x^2}$ grafiği, $y = |x|$ grafiğidir: köşesi orijinde olan bir V. Kesikli $y = x$ doğrusu ona yalnızca $x \ge 0$ için uyar.
:::

::: pitfall pit:surd-sqrt-square ($\sqrt{a^2}$ her zaman $a$ mıdır?)
Hayır. Yalnızca $a \ge 0$ olduğunda $a$'dır. $a = -3$ için $\sqrt{(-3)^2} = \sqrt{9} = 3 = -a$ buluruz. Yani “kök kareyi geri alır” yalnızca 0 ya da pozitif sayılar için doğrudur. Öbür sıra güvenlidir: her $a \ge 0$ için $\left(\sqrt{a}\right)^2 = a$.
:::

::: example ex:surd-root-square
(a) $\sqrt{(-7)^2} = |-7| = 7$.

(b) $\sqrt{x^2 - 6x + 9} = \sqrt{(x - 3)^2} = |x - 3|$. İlk adımı açarak kontrol ederiz: $(x - 3)^2 = x^2 - 6x + 9$. $x = 1$ için değer $|1 - 3| = 2$ olur ve $\sqrt{1 - 6 + 9} = \sqrt{4} = 2$ ile uyuşur.

(c) $\sqrt{x^4} = \sqrt{\left(x^2\right)^2} = \left|x^2\right| = x^2$, çünkü $x^2 \ge 0$.
:::

## Daha büyük sayıların kökü daha büyüktür

$4 < 9$ olduğundan $\sqrt{4} < \sqrt{9}$ bekleriz ve gerçekten $2 < 3$ olur. @fig:surd-graph, $y = \sqrt{x}$ grafiğini gösteriyor: soldan sağa doğru yükselir.

::: figure fig:surd-graph {fig=s15-surd-graph width=0.8}
$0 \le x \le 10$ için $y = \sqrt{x}$ grafiği. $(1, 1)$, $(4, 2)$ ve $(9, 3)$ noktalarından geçer ve her yerde yükselir. $\sqrt{2} \approx 1.41$ ve $\sqrt{3} \approx 1.73$ kökleri 1 ile 2 arasındadır.
:::

::: proposition prop:surd-increasing (Karekökler sıralamayı korur)
$0 \le a < b$ olsun. O zaman $\sqrt{a} < \sqrt{b}$.
:::

::: proof
$x = \sqrt{a}$ ve $y = \sqrt{b}$ yazalım. Böylece $x \ge 0$, $y \ge 0$, $x^2 = a$ ve $y^2 = b$ olur. $y \le x$ olduğunu varsayalım. O zaman $y \cdot y \le x \cdot y \le x \cdot x$ olur: ilk adımda $y \le x$ eşitsizliği $y \ge 0$ ile, ikinci adımda $x \ge 0$ ile çarpılır. Yani $b = y^2 \le x^2 = a$ olur. Bu yanlıştır, çünkü $a < b$. Demek ki $y \le x$ olamaz ve $x < y$ olur.
:::

Önerme, bir kökü iki doğal sayı arasına yerleştirmemizi sağlar. $36 < 40 < 49$ olduğundan $6 < \sqrt{40} < 7$ buluruz. İlk ondalık basamağı bulmak için $6.3^2 = 39.69$ ve $6.4^2 = 40.96$ değerlerini deneriz. Yani $6.3 < \sqrt{40} < 6.4$.

::: example ex:surd-compare
$3\sqrt{5}$ ile $5\sqrt{2}$ sayılarından hangisi daha büyüktür? İkisi de pozitiftir, bu yüzden Bölüm 1 ve @prop:surd-increasing ile karelerini karşılaştırabiliriz. $\left(3\sqrt{5}\right)^2 = 9 \cdot 5 = 45$ ve $\left(5\sqrt{2}\right)^2 = 25 \cdot 2 = 50$ buluruz. $45 < 50$ olduğundan $3\sqrt{5} < 5\sqrt{2}$ olur.
:::

“Karelerini karşılaştırın” adımı yalnızca 0 ya da pozitif sayılar için güvenlidir. $-3$ ve $2$ için $-3 < 2$ olur ama $(-3)^2 = 9 > 4 = 2^2$.

::: check chk:surd-roots
1. $\sqrt{121}$, $\sqrt{\frac{16}{49}}$, $\sqrt{0.09}$ ve $\sqrt{(-11)^2}$ değerlerini bulun.
2. Bunlardan hangileri kareköklü ifadedir: $\sqrt{8}$, $\sqrt{\frac{25}{4}}$, $\sqrt{0.4}$, $\sqrt{0.04}$?
3. $\sqrt{90}$ hangi iki doğal sayı arasındadır?
4. $2\sqrt{7}$ ile $3\sqrt{3}$ sayılarından hangisi daha büyüktür?
:::
