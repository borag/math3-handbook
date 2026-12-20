---
title: $x^2 = c$ denklemi
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/05-surd-equations.md
source_hash: "c2c783c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kare biçimindeki bir karonun alanı 20 cm²'dir. Kenarı $s$ için $s^2 = 20$ olur, yani $s = \sqrt{20} = 2\sqrt{5} \approx 4.47$ cm. Şimdi karoyu bırakın ve yalnızca sayılar hakkında bir soru sorun: hangi $x$ sayıları $x^2 = 20$ denklemini sağlar? $2\sqrt{5}$ sayısı sağlar, $-2\sqrt{5}$ sayısı da sağlar, çünkü $\left(-2\sqrt{5}\right)^2 = 4 \cdot 5 = 20$. Başka sayı var mı?

## İki, bir ya da hiç çözüm

::: proposition prop:surd-square-equation ($x^2 = c$ denklemi)
$c$ bir sayı olsun.

1. $c > 0$ ise $x^2 = c$ denkleminin tam olarak iki çözümü vardır: $x = \sqrt{c}$ ve $x = -\sqrt{c}$.
2. $c = 0$ ise tek bir çözümü vardır: $x = 0$.
3. $c < 0$ ise çözümü yoktur.
:::

::: proof
Durum 3. Her sayının karesi 0 ya da pozitiftir (Bölüm 1), bu yüzden karesi negatif bir $c$ sayısına hiç eşit olmaz.

Durum 1. Önce iki sayı da çözümdür: $\left(\sqrt{c}\right)^2 = c$ ve çift kuvvetler için işaret kuralına göre $\left(-\sqrt{c}\right)^2 = \left(\sqrt{c}\right)^2 = c$. $\sqrt{c} > 0$ olduğu için bu iki sayı farklıdır. Sonra $x$ herhangi bir çözüm olsun. O zaman $|x| \ge 0$ ve $|x|^2 = x^2 = c$ olur. @lem:surd-unique gereğince $|x| = \sqrt{c}$ bulunur. Yani $x = \sqrt{c}$ ya da $x = -\sqrt{c}$ olur ve başka çözüm yoktur.

Durum 2. 0 sayısı bir çözümdür. $x^2 = 0$ ise $|x|^2 = 0$ olur, dolayısıyla @lem:surd-unique gereğince $|x| = \sqrt{0} = 0$ ve $x = 0$ bulunur.
:::

Durum 1'deki iki çözüm yalnızca işaretleriyle ayrılır. Onları birlikte $x = \pm\sqrt{c}$ diye yazarız ve “artı eksi kök $c$” diye okuruz. $\pm$ işareti iki sayıyı kısa yazmanın bir yoludur: biri $+$ ile, öbürü $-$ ile.

@fig:surd-parabola üç durumu gösteriyor. $x^2 = c$ denkleminin çözümleri, $y = x^2$ grafiğinin $y = c$ doğrusuyla buluştuğu noktaların ilk koordinatlarıdır.

::: figure fig:surd-parabola {fig=s15-surd-parabola width=0.8}
$y = x^2$ grafiği ve üç yatay doğru. $y = 5$ doğrusu grafikle $x = \pm\sqrt{5} \approx \pm 2.24$ olan iki noktada buluşur. $y = 0$ doğrusu grafiğe $x = 0$ olan tek noktada değer. $y = -2$ doğrusu grafikle buluşmaz.
:::

::: example ex:surd-square-equation
Denklemleri çözün.

(a) $x^2 = 49$. Burada $c = 49 > 0$, yani $x = \pm 7$.

(b) $x^2 = 12$. Yani $x = \pm\sqrt{12} = \pm 2\sqrt{3}$.

(c) $3x^2 = 15$. İki tarafı 3'e bölün: $x^2 = 5$, yani $x = \pm\sqrt{5}$.

(d) $x^2 + 9 = 0$. O zaman $x^2 = -9$ olur ve çözümü yoktur.

(e) $4x^2 - 1 = 0$. O zaman $x^2 = \frac{1}{4}$, yani $x = \pm\frac{1}{2}$.
:::

::: pitfall pit:surd-plus-minus ($\sqrt{9} = \pm 3$ mü?)
Hayır. $\sqrt{9}$ tek bir sayıdır, 3'tür, çünkü bir karekök hiçbir zaman negatif olmaz. $x^2 = 9$ denkleminin iki çözümü vardır: $x = 3$ ve $x = -3$. $\pm$ işareti denklemden gelir, kökten gelmez. $x = \pm\sqrt{9} = \pm 3$ yazın, $\sqrt{9} = \pm 3$ yazmayın.
:::

::: pitfall pit:surd-lose-root ($x = \sqrt{c}$ cevabın tamamı mı?)
Hayır. $x^2 = 16$ denkleminin $x = -4$ çözümü de vardır. $x^2 = c$ denkleminin iki tarafının karekökünü alınca @prop:surd-sqrt-square gereğince $x = \sqrt{c}$ değil, $|x| = \sqrt{c}$ elde edersiniz. Negatif çözümü ancak bir karenin kenarında olduğu gibi $x \ge 0$ olduğunu bildiğimizde atarız.
:::

## Kaydırılmış bir sayının karesi

Aynı yöntem $(x - h)^2 = c$ denklemini de çözer. $x - h$ ifadesini tek bir bilinmeyen sayı $u$ gibi ele alırız.

::: example ex:surd-shifted
$(x - 3)^2 = 5$ denklemini çözün.

$u = x - 3$ deyin. O zaman $u^2 = 5$ olur ve @prop:surd-square-equation gereğince $u = \pm\sqrt{5}$ bulunur. Yani $x - 3 = \sqrt{5}$ ya da $x - 3 = -\sqrt{5}$. Buradan $x = 3 + \sqrt{5}$ ya da $x = 3 - \sqrt{5}$ çıkar, bunu $x = 3 \pm \sqrt{5}$ diye yazarız.

$x = 3 + \sqrt{5}$ için kontrol edin: $(x - 3)^2 = \left(\sqrt{5}\right)^2 = 5$. $3 - \sqrt{5}$ için kontrol de aynıdır.

Ondalık gösterimle $x \approx 5.24$ ya da $x \approx 0.76$ olur. İki çözüm, 3'ün iki yanında, ona aynı $\sqrt{5}$ uzaklığındadır (@fig:surd-shifted).
:::

::: figure fig:surd-shifted {fig=s15-surd-shifted width=0.85}
$(x - 3)^2 = 5$ denkleminin $3 - \sqrt{5}$ ve $3 + \sqrt{5}$ çözümleri sayı doğrusunda. İkisi de 3'e $\sqrt{5} \approx 2.24$ uzaklıktadır ve biri bir yanında, biri öbür yanındadır.
:::

::: example ex:surd-shifted-more
(a) $(x + 2)^2 = 18$. O zaman $x + 2 = \pm\sqrt{18} = \pm 3\sqrt{2}$, yani $x = -2 \pm 3\sqrt{2}$.

(b) $(2x - 1)^2 = 9$. O zaman $2x - 1 = \pm 3$. Yani $2x = 4$ ya da $2x = -2$ olur, buradan $x = 2$ ya da $x = -1$ bulunur.

(c) $(x - 4)^2 + 7 = 0$. O zaman $(x - 4)^2 = -7$ olur ve çözümü yoktur.

(d) $2(x + 1)^2 = 6$. O zaman $(x + 1)^2 = 3$, yani $x = -1 \pm \sqrt{3}$.
:::

Bazı denklemler ilk bakışta $(x - h)^2 = c$ biçiminde görünmez. $x^2 - 6x + 9 = 5$ denklemi, @ex:surd-shifted içindeki denklemin kılık değiştirmiş hâlidir, çünkü $x^2 - 6x + 9 = (x - 3)^2$. Bölüm 7, her $x^2 + bx + c = 0$ denkleminin bu yolla $(x - h)^2 = k$ biçimine getirilebileceğini gösterir. Bölüm 7 ve 8, her ikinci dereceden denklemi böyle çözer.

## Kareköklü ifade olan uzunluklar

$x^2 = c$ denklemleri geometride karşımıza çıkar ve orada negatif çözüm atılır.

::: example ex:surd-diagonal
Bir karenin köşegeni 10 cm'dir. Kenarı kaç cm'dir? Kenar $s$ cm olsun ve $s > 0$ olsun. Pisagor bağıntısına göre $s^2 + s^2 = 10^2$, yani $2s^2 = 100$ ve $s^2 = 50$. Buradan $s = \sqrt{50} = 5\sqrt{2} \approx 7.07$ cm bulunur. Denklemin $-5\sqrt{2}$ çözümü bir uzunluk değildir.
:::

::: example ex:surd-triangle-height
Bir eşkenar üçgenin kenarları 6 cm'dir. Yüksekliği onu, uzun kenarı 6 ve bir kısa kenarı 3 olan iki dik üçgene böler. $h > 0$ yüksekliği için $h^2 + 3^2 = 6^2$ olur, yani $h^2 = 27$ ve $h = \sqrt{27} = 3\sqrt{3} \approx 5.20$ cm. Üçgenin alanı $\frac{1}{2} \cdot 6 \cdot 3\sqrt{3} = 9\sqrt{3} \approx 15.6$ cm²'dir.
:::

@fig:surd-line, bu bölümdeki bazı kareköklü ifadeleri ilk ondalık basamaklarıyla sayı doğrusuna yerleştiriyor.

::: figure fig:surd-line {fig=s15-surd-line width=1}
Sayı doğrusunda kareköklü ifadeler: $\sqrt{2} \approx 1.41$, $\sqrt{3} \approx 1.73$, $\sqrt{5} \approx 2.24$, $2\sqrt{2} = \sqrt{8} \approx 2.83$, $\sqrt{10} \approx 3.16$ ve $2\sqrt{3} = \sqrt{12} \approx 3.46$. @prop:surd-increasing ile gösterildiği gibi, her biri iki doğal sayı arasındadır.
:::

::: check chk:surd-equations
1. $x^2 = 81$, $x^2 = 32$ ve $x^2 = -4$ denklemlerini çözün.
2. $(x + 5)^2 = 7$ ve $(3x - 2)^2 = 16$ denklemlerini çözün.
3. Bir arkadaşınız $\sqrt{25} = \pm 5$ yazıyor. Neresi yanlış?
4. Bir karenin alanı 72 cm²'dir. Kenarını en sade kök biçimiyle bulun.
:::
