---
title: "Vieta formülleri"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/01-vieta-formulas.md
source_hash: "be40bd1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 - 10x + 21 = 0$ denkleminin kökleri 3 ve 7'dir, çünkü $x^2 - 10x + 21 = (x - 3)(x - 7)$. Köklerin toplamı $10$'dur, yani $x$'in katsayısının ters işaretlisidir. Köklerin çarpımı $21$'dir, yani sabit terimdir. Bu kısımda, gerçek kökleri olan her ikinci dereceden denklemin bu özelliği taşıdığını ispatlayacağız.

## Kökleri doğru saymak

@thm:qf-discriminant uyarınca, $a \ne 0$ ve $D = b^2 - 4ac$ olmak üzere $ax^2 + bx + c = 0$ denkleminin $D > 0$ iken iki farklı kökü, $D = 0$ iken bir kökü, $D < 0$ iken hiç kökü yoktur. Toplam ve çarpım için kökü olan her durumda iki sayı istiyoruz. Bu yüzden şunu kabul ederiz. $D = 0$ iken tek kök olan $-\frac{b}{2a}$, bir çift katlı köktür (@def:qf-double-root) ve onu iki kez sayarız: köklerin $r = s = -\frac{b}{2a}$ olduğunu söyleriz.

Bu kabulle, $D \ge 0$ olan bir denklemin her zaman iki kökü $r$ ve $s$ vardır ve kök formülü ikisini de verir:
$$ r = \frac{-b + \sqrt{D}}{2a}, \qquad s = \frac{-b - \sqrt{D}}{2a}. $$
$D = 0$ iken iki formül aynı sayıyı verir.

## Formüller

::: theorem thm:vieta-formulas (Vieta formülleri)
$a \ne 0$ olsun ve $ax^2 + bx + c = 0$ denkleminin diskriminantı $D = b^2 - 4ac \ge 0$, kökleri $r$ ve $s$ olsun (çift katlı kök iki kez sayılır). O zaman
$$ r + s = -\frac{b}{a}, \qquad rs = \frac{c}{a}. $$
:::

Bunlar, on altıncı yüzyılda yaşamış Fransız hukukçu François Viète'in adını taşıyan **Vieta formülleri**dir. Baş katsayısı 1 olan $x^2 + px + q = 0$ denklemi için şunu söylerler: köklerin toplamı $-p$, köklerin çarpımı $q$'dur. Okul kitaplarında bu konunun adı “kökler ile katsayılar arasındaki ilişkiler”dir.

::: proof
$d = \sqrt{D}$ olsun. Kök formülüne göre $r = \frac{-b + d}{2a}$ ve $s = \frac{-b - d}{2a}$. O zaman
$$ r + s = \frac{(-b + d) + (-b - d)}{2a} = \frac{-2b}{2a} = -\frac{b}{a}. $$
Çarpım için iki kare farkını kullanırız (@thm:sp-difference-squares):
$$ rs = \frac{(-b + d)(-b - d)}{4a^2} = \frac{b^2 - d^2}{4a^2} = \frac{b^2 - (b^2 - 4ac)}{4a^2} = \frac{4ac}{4a^2} = \frac{c}{a}. $$
Burada $D \ge 0$ olduğu için $d^2 = D$'dir.
:::

Bu ispat kök formülünü kullanır. İkinci bir ispat yalnızca $r$ ve $s$'nin kök olduğunu kullanır. Kökler farklı olduğunda işler.

::: proof (İkinci ispat, iki farklı kök için)
$r \ne s$ olsun. İkisi de kök olduğundan
$$ ar^2 + br + c = 0 \quad \text{ve} \quad as^2 + bs + c = 0. $$
Birinci denklemden ikincisini çıkarın: $a(r^2 - s^2) + b(r - s) = 0$, yani $(r - s)\big(a(r + s) + b\big) = 0$. $r - s$ çarpanı 0 değildir, bu yüzden sıfır çarpım özelliği (@thm:zp-zero-product) ile $a(r + s) + b = 0$ olur. Bu, $r + s = -\frac{b}{a}$ verir. Şimdi $b = -a(r + s)$ ve birinci denklem
$$ c = -ar^2 - br = -ar^2 + a(r + s)r = ars. $$
Böylece $rs = \frac{c}{a}$.
:::

::: example ex:vieta-check
$2x^2 - 7x + 3 = 0$ denkleminde $D = 49 - 24 = 25$ ve kökleri $\frac{7 \pm 5}{4}$, yani $3$ ve $\frac12$'dir. Vieta formülleri toplamı $-\frac{-7}{2} = \frac72$, çarpımı $\frac32$ olarak verir. Gerçekten $3 + \frac12 = \frac72$ ve $3 \cdot \frac12 = \frac32$.
:::

$x^2 - 10x + 21 = 0$ denkleminin kökleri, formülleri grafikte gösterir (@fig:vieta-parabola). $y = x^2 - 10x + 21$ parabolünün ekseni köklerin tam ortasındadır (@prop:par-factored-axis), yani $x = \frac{r + s}{2} = 5$ noktasında, toplamın yarısındadır. Tepe noktasının yüksekliği $21 - 25 = -4$'tür.

::: figure fig:vieta-parabola {fig=s15-vieta-parabola width=0.8}
$y = x^2 - 10x + 21$ parabolü $x$ ekseniyle 3 ve 7 köklerinde kesişir. Ekseni olan $x = 5$, köklerin toplamının yarısındadır ve her kök eksenden 2 uzaklıktadır.
:::

::: pitfall pit:vieta-no-roots (Kökü olmayan denklemde formüller)
Vieta formülleri için gerçek kökler gerekir. $x^2 + x + 1 = 0$ denkleminde $D = 1 - 4 = -3 < 0$ olduğu için kök yoktur. $-1$ ve $1$ sayıları “köklerinin toplamı ve çarpımı” değildir. Formülleri kullanmadan önce diskriminantı hesaplayın.
:::

## Çarpanlara ayrılmış biçim

Bölüm 6, verilen köklerden bir denklem kurdu (@prop:zp-given-roots). Şimdi ters yoldan gidip bir polinomu köklerinden çarpanlarına ayıracağız.

::: theorem thm:vieta-factor (Kökleri kullanarak çarpanlara ayırma)
$a \ne 0$ ve $D = b^2 - 4ac \ge 0$ olsun; $r$ ve $s$, $ax^2 + bx + c = 0$ denkleminin kökleri olsun (çift katlı kök iki kez sayılır). O zaman her $x$ sayısı için
$$ ax^2 + bx + c = a(x - r)(x - s). $$
:::

::: proof
@thm:vieta-formulas uyarınca $b = -a(r + s)$ ve $c = ars$. Böylece
$$ ax^2 + bx + c = ax^2 - a(r + s)x + ars = a\big(x^2 - (r + s)x + rs\big) = a(x - r)(x - s). $$
Son adım, $(x - r)(x - s) = x^2 - rx - sx + rs$ açılımıdır.
:::

Teorem, $D \ge 0$ olan her ikinci dereceden polinomu, kökler tam sayı olmasa bile, birinci dereceden çarpanların çarpımına dönüştürür.

::: example ex:vieta-factor
(a) $6x^2 - x - 15$ ifadesini çarpanlarına ayırın. Burada $D = 1 + 360 = 361 = 19^2$ ve kökler $\frac{1 \pm 19}{12}$, yani $\frac53$ ve $-\frac32$'dir. @thm:vieta-factor uyarınca
$$ 6x^2 - x - 15 = 6\left(x - \frac53\right)\left(x + \frac32\right) = 3\left(x - \frac53\right) \cdot 2\left(x + \frac32\right) = (3x - 5)(2x + 3). $$
(b) $x^2 - 4x + 1$ ifadesini çarpanlarına ayırın. İndirgenmiş diskriminant $D' = 4 - 1 = 3$ ve kökler $2 \pm \sqrt3$'tür. Böylece $x^2 - 4x + 1 = (x - 2 - \sqrt3)(x - 2 + \sqrt3)$.
:::

$D < 0$ iken gerçek sayılarla çarpanlara ayrılmış bir biçim olamaz. $ax^2 + bx + c = a(x - r)(x - s)$ olsun, $r$ ve $s$ gerçek sayılar olsun. O zaman $x = r$ sağ tarafı 0 yapar, yani $r$ bir köktür. Ama $D < 0$ iken kök yoktur. Örneğin $x^2 + x + 1$, gerçek katsayılı iki birinci dereceden çarpanın çarpımı değildir.

::: example ex:vieta-other-root
$-2$ sayısı $3x^2 + 5x - 2 = 0$ denkleminin bir köküdür, çünkü $12 - 10 - 2 = 0$. Diğer kökü formül kullanmadan bulun.

Köklerin çarpımı $\frac{c}{a} = -\frac23$'tür. Böylece diğer kök $s = -\frac23 \div (-2) = \frac13$'tür. Toplamla kontrol edin: $-2 + \frac13 = -\frac53 = -\frac{b}{a}$.
:::

::: check chk:vieta-formulas
1. Diskriminantı kontrol ettikten sonra köklerin toplamını ve çarpımını bulun: (a) $x^2 - 9x + 14 = 0$ (b) $4x^2 + 4x - 3 = 0$ (c) $x^2 - 2x + 5 = 0$.
2. 5 sayısı $x^2 - 3x - 10 = 0$ denkleminin bir köküdür. Diğer kökü Vieta formülleriyle bulun.
3. $2x^2 - 3x - 2$ ifadesini köklerini kullanarak çarpanlarına ayırın.
4. $x^2 - 6x + 7 = (x - 3 - \sqrt2)(x - 3 + \sqrt2)$ olduğunu gösterin.
:::
