---
title: Küpler
source: content/S15-polynomials-and-quadratic-equations/04-special-products/03-sp-cubes.md
source_hash: "66abcc4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kenarı $a + b$ olan bir küpün hacmi $(a + b)^3$'tür. Kare için olduğu gibi bunun için de bir formül var mı? Toplamın karesini bir kez daha $a + b$ ile çarparız.

## Toplamın küpü

::: proposition prop:sp-cube-sum (Toplamın ve farkın küpü)
Her $a$ ve $b$ sayısı için,
$$ (a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3, \qquad (a - b)^3 = a^3 - 3a^2b + 3ab^2 - b^3. $$
:::

İlk formül **toplamın küpü**dür. İkincisinde işaretler terimden terime değişir.

::: proof
@thm:sp-square-sum gereği $(a + b)^2 = a^2 + 2ab + b^2$. Buradan
$$ (a + b)^3 = (a + b)^2(a + b) = \left(a^2 + 2ab + b^2\right)(a + b). $$
Altı çarpım $a^3$, $a^2b$, $2a^2b$, $2ab^2$, $ab^2$ ve $b^3$'tür. Benzer terimleri toplarız: $a^2b + 2a^2b = 3a^2b$ ve $2ab^2 + ab^2 = 3ab^2$. Bu, ilk formülü verir.

İkincisi için $b$ yerine $-b$ koyun. $(-b)^2 = b^2$ ve $(-b)^3 = -b^3$ olduğundan,
$$ (a - b)^3 = a^3 + 3a^2(-b) + 3a(-b)^2 + (-b)^3 = a^3 - 3a^2b + 3ab^2 - b^3. $$
:::

@fig:sp-cube ilk formülü pozitif $a$ ve $b$ için gösterir. Kenarı $a + b$ olan küpü, her yüz çiftine paralel birer düzlemle, bir köşeden $a$ uzaklıkta kesin. Küp 8 kutuya ayrılır: bir $a^3$ küpü, bir $b^3$ küpü, boyutları $a$, $a$, $b$ olan üç kutu ve boyutları $a$, $b$, $b$ olan üç kutu.

::: figure fig:sp-cube {fig=s15-sp-cube width=0.9}
(a) Kenarı $a + b$ olan bir küp, üç düzlemle kesilerek 8 kutuya ayrılmış. (b) Birbirinden ayrılmış 8 kutu: $a^3$ küpü (boyalı), üç $a^2b$ kutusu, üç $ab^2$ kutusu ve küçük $b^3$ küpü. Böylece $(a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3$.
:::

::: example ex:sp-cube-sum
(a) $(x + 2)^3 = x^3 + 3 \cdot x^2 \cdot 2 + 3 \cdot x \cdot 2^2 + 2^3 = x^3 + 6x^2 + 12x + 8$.

(b) $(2x - 1)^3 = (2x)^3 - 3(2x)^2 \cdot 1 + 3 \cdot 2x \cdot 1^2 - 1^3 = 8x^3 - 12x^2 + 6x - 1$.

(c) $11^3 = (10 + 1)^3 = 1000 + 300 + 30 + 1 = 1331$.

(d) $\left(1 + \sqrt{2}\right)^3 = 1 + 3\sqrt{2} + 3 \cdot 2 + 2\sqrt{2} = 7 + 5\sqrt{2}$.
:::

::: pitfall pit:sp-cube
Kareler için olduğu gibi, $(a + b)^3$ ifadesi $a^3 + b^3$ değildir. $a = b = 1$ denemesi $8$ ve $2$ verir. @fig:sp-cube içinde ortadaki altı kutu eksik kalır.
:::

## Katsayılar ve Pascal üçgeni

$(a + b)^2$ ifadesinin katsayıları $1, 2, 1$, $(a + b)^3$ ifadesinin katsayıları $1, 3, 3, 1$'dir. $(a + b)^3$ ifadesini bir kez daha $a + b$ ile çarparsak, $(a + b)^4$ ifadesinin her katsayısı, üstteki satırdaki iki komşunun toplamıdır:
$$ (a + b)^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4. $$
Gerçekten de $(a + b)^4$ ifadesindeki $a^2b^2$ terimi $3a^2b \cdot b$ ve $3ab^2 \cdot a$ çarpımlarından gelir, bu yüzden katsayısı $3 + 3 = 6$'dır. @fig:sp-pascal satırları gösterir. Bu tabloya, 1654'te onun hakkında yazan Blaise Pascal'ın adıyla Pascal üçgeni denir. Çin'de, Hindistan'da ve İran'da çok daha önce biliniyordu [@stillwell2010].

::: figure fig:sp-pascal {fig=s15-sp-pascal width=0.6}
$n = 0, 1, \ldots, 5$ için $(a + b)^n$ ifadesinin katsayıları. Her sayı, üstündeki iki sayının toplamıdır. $(a + b)^3$ satırı boyalıdır.
:::

## Küplerin toplamı ve farkı

İki karenin farkının bir çarpımı vardır: $a^2 - b^2 = (a + b)(a - b)$. Küpler için de benzer bir kural vardır.

::: proposition prop:sp-sum-cubes (İki küpün toplamı ve farkı)
Her $a$ ve $b$ sayısı için,
$$ a^3 + b^3 = (a + b)\left(a^2 - ab + b^2\right), \qquad a^3 - b^3 = (a - b)\left(a^2 + ab + b^2\right). $$
:::

İlk formülün sol tarafı **iki küp toplamı**dır. İkinci çarpan $a^2 - ab + b^2$ bir kareye benzer ama orta terimi $-2ab$ değil, $-ab$'dir.

::: proof
Sağ tarafları bir ızgarayla açarız.
$$ (a + b)\left(a^2 - ab + b^2\right) = a^3 - a^2b + ab^2 + a^2b - ab^2 + b^3 = a^3 + b^3. $$
$a^2b$ ve $ab^2$ terimleri bir kez $+$ ile, bir kez $-$ ile görünür, bu yüzden birbirini götürür. İkinci formül için $b$ yerine $-b$ koyun: $a^3 + (-b)^3 = a^3 - b^3$ ve $\left(a + (-b)\right)\left(a^2 - a(-b) + (-b)^2\right) = (a - b)\left(a^2 + ab + b^2\right)$.
:::

@fig:sp-cube-diff, $a > b > 0$ için iki küpün farkını gösterir. Kenarı $a$ olan bir küpün köşesinden kenarı $b$ olan küçük bir küp alınır. Kalan parça üç kutuya ayrılır. Üçünün de bir yöndeki yüksekliği $a - b$'dir ve öteki kenarları $a^2 + ab + b^2$ ifadesini verir.

::: figure fig:sp-cube-diff {fig=s15-sp-cube-diff width=0.5}
Üst ön köşesinden kenarı $b$ olan bir küp çıkarılmış, kenarı $a$ olan bir küp. Kalan parça üç kutudan oluşur: altta $a \cdot a \cdot (a - b)$, arkada $a \cdot b \cdot (a - b)$ ve yanda $b \cdot b \cdot (a - b)$. Toplamları $(a - b)(a^2 + ab + b^2)$'dir.
:::

::: example ex:sp-sum-cubes
(a) $x^3 + 8 = x^3 + 2^3 = (x + 2)\left(x^2 - 2x + 4\right)$.

(b) $27y^3 - 1 = (3y)^3 - 1^3 = (3y - 1)\left(9y^2 + 3y + 1\right)$.

(c) $1001 = 10^3 + 1 = (10 + 1)(100 - 10 + 1) = 11 \cdot 91$. $91 = 7 \cdot 13$ olduğundan $1001 = 7 \cdot 11 \cdot 13$ bulunur.

(d) $999 = 10^3 - 1 = 9 \cdot 111$ ve $x^3 - 1 = (x - 1)\left(x^2 + x + 1\right)$ ifadesi $x = 10$ için aynı şeyi söyler.
:::

::: pitfall pit:sp-sum-cubes-factor
$a^3 + b^3 = (a + b)^3$ yazmayın ve $a^2 - ab + b^2 = (a - b)^2$ da yazmayın. $a^2 - ab + b^2$ çarpanı, birinci dereceden gerçek çarpanların çarpımı olarak yazılamaz (nedenini Bölüm 8'de göreceğiz). İşaretleri bir sayıyla kontrol edin: $a = 2$, $b = 1$ için $a^3 + b^3 = 9$ ve $(a + b)\left(a^2 - ab + b^2\right) = 3 \cdot 3 = 9$.
:::

::: check chk:sp-cubes
1. $(x + 3)^3$ ve $(1 - 2x)^3$ ifadelerini açın.
2. $21^3$ değerini toplamın küpüyle hesaplayın.
3. $x^3 - 64$ ve $8 + y^3$ ifadelerini çarpım olarak yazın.
4. $(x + 1)^5$ ifadesini açmak için Pascal üçgenini kullanın.
:::
