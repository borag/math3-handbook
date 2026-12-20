---
title: Formül
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/01-qf-formula.md
source_hash: "93027dce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'nin sonundan başlıyoruz. $a \ne 0$ olsun. @prop:cs-equivalent gereğince $ax^2 + bx + c = 0$ denkleminin çözümleri
$$ \left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}. $$
denkleminin çözümleriyle aynıdır. Sol taraf bir karedir, sağ taraf ise bir sayıdır. Bu yüzden @prop:cs-shifted-square uygulanır. Geriye kalan tek iş, sağ tarafın karekökünü iyi bir biçimde yazmaktır.

## Formülün çıkarılışı

$D = b^2 - 4ac$ olsun. $D \ge 0$ olduğunu varsayalım. Sağ tarafın karekökü
$$ \sqrt{\frac{D}{4a^2}} = \frac{\sqrt{D}}{\sqrt{4a^2}} = \frac{\sqrt{D}}{2|a|}, $$
olur. Burada bölümün kökü için olan kuralı (@prop:surd-quotient) ve $t = 2a$ ile $\sqrt{t^2} = |t|$ kuralını (@prop:surd-sqrt-square) kullandık. Böylece çözümler
$$ x + \frac{b}{2a} = \pm\frac{\sqrt{D}}{2|a|}. $$
olur. Mutlak değer bir sorun çıkarmaz. $a > 0$ ise $2|a| = 2a$ olur. $a < 0$ ise $2|a| = -2a$ olur ve işaret yalnızca $\pm$ çiftinin iki sayısının yerini değiştirir. Her iki durumda da $\pm\frac{\sqrt{D}}{2|a|}$ sayı çifti, $\pm\frac{\sqrt{D}}{2a}$ sayı çiftidir. Dolayısıyla
$$ x = -\frac{b}{2a} \pm \frac{\sqrt{D}}{2a} = \frac{-b \pm \sqrt{D}}{2a}. $$

::: definition def:qf-formula (Kök formülü)
$a \ne 0$ olmak üzere $ax^2 + bx + c = 0$ denklemi için **kök formülü**
$$ x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}. $$ {#eq:qf-formula}
biçimindedir. $\pm$ işareti iki sayı verir: biri $+$ ile, biri $-$ ile.
:::

Adımları bir teorem olarak toplayalım. Her adım bir denklikti, bu yüzden formül bütün kökleri verir ve yalnızca kökleri verir.

::: theorem thm:qf-formula (Kök formülü)
$a$, $b$ ve $c$ birer sayı olsun, $a \ne 0$ ve $b^2 - 4ac \ge 0$ olsun. O zaman $ax^2 + bx + c = 0$ denkleminin kökleri
$$ x_1 = \frac{-b + \sqrt{b^2 - 4ac}}{2a} \quad\text{ve}\quad x_2 = \frac{-b - \sqrt{b^2 - 4ac}}{2a}, $$
sayılarıdır ve denklemin başka kökü yoktur.
:::

::: proof
$D = b^2 - 4ac$ olsun, yani $D \ge 0$.

| Adım | Gerekçe |
|---|---|
| $ax^2 + bx + c = 0$ | verilen denklem |
| $\iff \left(x + \frac{b}{2a}\right)^2 = \frac{D}{4a^2}$ | @prop:cs-equivalent |
| $\iff x + \frac{b}{2a} = \sqrt{\frac{D}{4a^2}}$ veya $x + \frac{b}{2a} = -\sqrt{\frac{D}{4a^2}}$ | @prop:cs-shifted-square, çünkü $\frac{D}{4a^2} \ge 0$ |
| $\iff x + \frac{b}{2a} = \frac{\sqrt{D}}{2a}$ veya $x + \frac{b}{2a} = -\frac{\sqrt{D}}{2a}$ | $\sqrt{\frac{D}{4a^2}} = \frac{\sqrt{D}}{2\lvert a\rvert}$ ve $\pm\frac{1}{2\lvert a\rvert}$ çifti $\pm\frac{1}{2a}$ çiftidir |
| $\iff x = \frac{-b + \sqrt{D}}{2a}$ veya $x = \frac{-b - \sqrt{D}}{2a}$ | $\frac{b}{2a}$ çıkarılır |

$\iff$ işareti, iki satırın çözümlerinin aynı olduğunu söyler. Bu yüzden ilk satırın çözümleri tam olarak son satırdaki iki sayıdır.
:::

$D = 0$ olduğunda $x_1$ ve $x_2$ sayıları aynı $-\frac{b}{2a}$ sayısıdır ve denklemin yalnızca bir kökü vardır. Kısım 2 bu durumu ve $D < 0$ durumunu inceler. @fig:qf-steps çıkarılışın adımlarını bir arada gösteriyor.

::: figure fig:qf-steps {fig=s15-qf-steps width=1}
Kök formülünün beş adımda çıkarılışı. Her ok, çözümleri koruyan bir adımdır: $a$'ya bölün, sabit terimi taşıyın, $x$'in katsayısının yarısının karesini ekleyin, kareyi yazın ve karekökü alın.
:::

## Formülü kullanmak

Formülü kullanmak için önce denklemi $ax^2 + bx + c = 0$ standart biçiminde yazın. Sonra $a$, $b$ ve $c$ değerlerini işaretleriyle okuyun, $b^2 - 4ac$ değerini hesaplayın ve sayıları @eq:qf-formula içine yazın.

::: example ex:qf-opening
$2x^2 + 3x - 1 = 0$ denklemini çözün.

Burada $a = 2$, $b = 3$, $c = -1$. Böylece $b^2 - 4ac = 9 - 4 \cdot 2 \cdot (-1) = 9 + 8 = 17$ olur ve
$$ x = \frac{-3 \pm \sqrt{17}}{4}. $$
Bu, bölümün açılışındaki çözümle aynıdır.
:::

::: example ex:qf-whole
$x^2 - 5x + 6 = 0$ denklemini çözün.

Burada $a = 1$, $b = -5$, $c = 6$. Böylece $b^2 - 4ac = 25 - 24 = 1$ olur ve
$$ x = \frac{5 \pm 1}{2}, $$
yani $x = 3$ veya $x = 2$. Çarpanlara ayırmak aynı kökleri daha hızlı verir: $x^2 - 5x + 6 = (x - 2)(x - 3)$.
:::

::: example ex:qf-simplify
$3x^2 - 2x - 2 = 0$ denklemini çözün.

Burada $b^2 - 4ac = 4 + 24 = 28$ ve $\sqrt{28} = 2\sqrt{7}$. Böylece
$$ x = \frac{2 \pm 2\sqrt{7}}{6} = \frac{1 \pm \sqrt{7}}{3}. $$
Payı ve paydayı 2'ye böldük. Payda iki terim var ve ikisi de bölünür.
:::

::: example ex:qf-negative-a
$-x^2 + 4x - 1 = 0$ denklemini çözün.

Burada $a = -1$, $b = 4$, $c = -1$. Böylece $b^2 - 4ac = 16 - 4 = 12$ ve $\sqrt{12} = 2\sqrt{3}$ olur. O zaman
$$ x = \frac{-4 \pm 2\sqrt{3}}{-2} = 2 \mp \sqrt{3}. $$
Kökler $2 - \sqrt{3}$ ve $2 + \sqrt{3}$ sayılarıdır. Denklemi önce $-1$ ile de çarpabilirdik: $x^2 - 4x + 1 = 0$ denkleminin kökleri aynıdır ve baş katsayısı pozitiftir.
:::

Son örnekteki $\mp$ işareti “eksi veya artı” demektir. Çift, $\pm$ ile aynı çifttir, yalnızca sırası farklıdır.

::: pitfall pit:qf-bar
Formüldeki kesir çizgisi, $-b \pm \sqrt{D}$ payının tamamının altında durur. $x = -b \pm \frac{\sqrt{D}}{2a}$ biçimi yanlıştır. $x^2 - 5x + 6 = 0$ için bu biçim $5 \pm \frac{1}{2}$ verir ve $5.5$ bir kök değildir. Hesap makinesinde payın çevresine parantez koyun.
:::

::: pitfall pit:qf-signs
İşaretleri katsayılarla birlikte okuyun. $x^2 - 5x + 6 = 0$ denkleminde $b$ katsayısı $-5$'tir, bu yüzden $-b = 5$ ve $b^2 = 25$ olur. $2x^2 + 3x - 1 = 0$ denkleminde $c$ katsayısı $-1$'dir, bu yüzden $-4ac = +8$ olur. Formülle yapılan hataların çoğu işaret hatasıdır.
:::

## Ondalık gösterimle kontrol

Kareköklü ifadeler içeren bir denklemin köklerini tam olarak kontrol etmek zordur. Ondalık gösterimle kontrol hızlıdır. @ex:qf-simplify içindeki $x = \frac{1 + \sqrt{7}}{3} \approx 1.2153$ için:
$$ 3 \cdot 1.2153^2 - 2 \cdot 1.2153 - 2 \approx 4.4309 - 2.4306 - 2 = 0.0003. $$
Sonuç olması gerektiği gibi 0'a yakındır. Tam olarak 0 değildir, çünkü $1.2153$ yuvarlanmış bir değerdir.

::: check chk:qf-formula
1. Formülle çözün: (a) $x^2 + 4x - 21 = 0$ (b) $2x^2 - 5x + 1 = 0$ (c) $-3x^2 + x + 1 = 0$.
2. $5x = 2 - 3x^2$ denklemini standart biçimde yazın ve çözün.
3. Bir öğrenci $x^2 + 3x - 4 = 0$ denklemini çözüyor ve $x = -3 \pm \frac{5}{2}$ yazıyor. Hatayı bulun ve kökleri verin.
4. Formül neden $a \ne 0$ ister? $a = 0$ olduğunda formüle ne olur?
:::
