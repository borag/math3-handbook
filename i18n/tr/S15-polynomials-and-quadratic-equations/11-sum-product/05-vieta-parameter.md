---
title: "Parametreli denklemler"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/05-vieta-parameter.md
source_hash: "f7085e85"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok problem, katsayılarında bir $m$ harfi bulunan bir denklem verir. Örneğin $x^2 - 2(m + 1)x + m^2 + 3 = 0$ denklemi böyledir. $m$ harfi, S11'de olduğu gibi bir parametredir: $m$'nin her değeri için bir denklem elde ederiz. Problem, köklerin belirli bir özelliği taşıdığı $m$ değerlerini sorar. Bu kısımda böyle problemleri Vieta formülleriyle çözeriz ve diskriminanta dikkat ederiz.

## Bir yöntem

Parametreli bir problemin üç adımı vardır.

1. Denklemin ikinci dereceden olduğu ve kökleri bulunduğu $m$ değerlerini bulun: $a \ne 0$ ve $D \ge 0$ (problem iki farklı kök isterse $D > 0$).
2. Köklerle ilgili koşulu $S$ ve $P$ ile, böylece $m$ ile yazın ve $m$'yi bulun.
3. 2\. adımdan gelen $m$ değerlerinden yalnızca 1. adımı sağlayanları tutun.

@fig:vieta-family, 1. adımın neden önemli olduğunu gösteriyor. Parametrenin bazı değerlerinde parabol $x$ ekseniyle kesişmez ve denklemin kökü yoktur.

::: figure fig:vieta-family {fig=s15-vieta-family width=0.8}
$m = 0, 1, 2, 3$ için $y = x^2 - 2(m + 1)x + m^2 + 3$ parabolleri. $m = 0$ için grafik $x$ ekseniyle kesişmez. $m = 1$ için grafik eksene 2 çift katlı kökünde değer. $m = 2$ ve $m = 3$ için iki kök vardır.
:::

::: example ex:vieta-parameter
$x^2 - 2(m + 1)x + m^2 + 3 = 0$ denkleminin $r^2 + s^2 = 22$ koşulunu sağlayan $r$ ve $s$ kökleri olması için $m$ kaç olmalıdır?

Adım 1. Burada $a = 1 \ne 0$ ve $b = -2(m + 1)$ çift olduğu için indirgenmiş diskriminantı kullanırız (@def:qf-reduced):
$$ D' = (m + 1)^2 - (m^2 + 3) = 2m - 2. $$
Kökler ancak ve ancak $2m - 2 \ge 0$ olduğunda, yani $m \ge 1$ olduğunda vardır.

Adım 2. @thm:vieta-formulas gereği $S = 2(m + 1)$ ve $P = m^2 + 3$ olur. Buradan
$$ r^2 + s^2 = S^2 - 2P = 4(m + 1)^2 - 2(m^2 + 3) = 2m^2 + 8m - 2. $$
$2m^2 + 8m - 2 = 22$ koşulu $m^2 + 4m - 12 = 0$ olur, yani $(m + 6)(m - 2) = 0$. Demek ki $m = 2$ ya da $m = -6$.

Adım 3. Yalnızca $m = 2$ değeri $m \ge 1$ koşulunu sağlar. Kontrol edin: $m = 2$ için denklem $x^2 - 6x + 7 = 0$ olur, kökleri $3 \pm \sqrt2$'dir ve $(3 + \sqrt2)^2 + (3 - \sqrt2)^2 = 2(9 + 2) = 22$. Cevap $m = 2$'dir.
:::

::: pitfall pit:vieta-forget-discriminant (Kaybolan koşul)
@ex:vieta-parameter içinde $m = -6$ değeri 2. adımın denklemini sağlar. Ama $m = -6$ için $x^2 + 10x + 39 = 0$ denkleminde $D' = 25 - 39 < 0$ olur ve kök yoktur. O zaman 2. adımdaki formüller, var olmayan köklerin toplamını ve çarpımını verir. 3. adımı her zaman yapın.
:::

## Köklerden biri verilmiş

::: example ex:vieta-given-root
3 sayısı $x^2 + mx - 12 = 0$ denkleminin bir köküdür. $m$'yi ve diğer kökü bulun.

Köklerin çarpımı $-12$'dir, bu yüzden diğer kök $-12 \div 3 = -4$'tür. Köklerin toplamı $3 + (-4) = -1 = -m$ olur, yani $m = 1$. Kontrol edin: $x^2 + x - 12 = (x - 3)(x + 4)$.
:::

## Kökler arasında bir bağıntı

::: example ex:vieta-twice
$x^2 - 6x + k = 0$ denkleminin köklerinden biri diğerinin iki katı olacak biçimde $k$'yi bulun.

Kökler $s$ ve $2s$ olsun. Toplamları $3s = 6$ olur, yani $s = 2$ ve kökler 2 ile 4'tür. Çarpımları $k = 8$'dir. Kontrol edin: $x^2 - 6x + 8 = (x - 2)(x - 4)$.
:::

::: example ex:vieta-opposite
$(m - 1)x^2 + 2x + m + 3 = 0$ denkleminin işaretleri zıt iki kökü olması için $m$ kaç olmalıdır?

Adım 1. Denklem $m \ne 1$ iken ikinci derecedendir. @prop:vieta-signs içindeki 1. maddeye göre diskriminanta ihtiyacımız yoktur: $P < 0$ ise iki kök vardır.

Adım 2. Kökler ancak ve ancak $P = \frac{m + 3}{m - 1} < 0$ olduğunda zıt işaretlidir. Bir bölüm, pay ile paydanın işaretleri zıt olduğunda negatiftir. Burada $m + 3 > m - 1$ olduğundan $m + 3 > 0$ ve $m - 1 < 0$ olmalıdır, yani $-3 < m < 1$.

Adım 3. Bu değerlerin hepsi $m \ne 1$ koşulunu sağlar. Cevap $-3 < m < 1$'dir.
:::

## Köklerin farkı

::: example ex:vieta-gap
$x^2 + kx + 6 = 0$ denkleminin kökleri arasındaki uzaklığın tam olarak 1 olması için $k$ kaç olmalıdır?

@prop:vieta-distance gereği $(r - s)^2 = D = k^2 - 24$ olur. $|r - s| = 1$ koşulu $(r - s)^2 = 1$ demektir, yani $k^2 = 25$ ve $k = 5$ ya da $k = -5$. İki değer için de $D = 1 > 0$'dır. Kontrol edin: $x^2 + 5x + 6 = (x + 2)(x + 3)$ ve $x^2 - 5x + 6 = (x - 2)(x - 3)$.
:::

::: check chk:vieta-parameter
1. $-2$ sayısı $x^2 - 5x + q = 0$ denkleminin bir köküdür. $q$'yu ve diğer kökü bulun.
2. $x^2 - 12x + k = 0$ denkleminin köklerinden biri diğerinin üç katı olacak biçimde $k$'yi bulun.
3. $x^2 - 2x + m = 0$ denkleminin işaretleri zıt iki kökü olması için $m$ kaç olmalıdır? İki farklı pozitif kökü olması için $m$ kaç olmalıdır?
4. $x^2 - 2mx + m^2 - 4 = 0$ denkleminin $r^2 + s^2 = 26$ koşulunu sağlayan $r$ ve $s$ kökleri olması için $m$ kaç olmalıdır?
:::
