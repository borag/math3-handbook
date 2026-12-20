---
title: Özel çarpımları tanımak
source: content/S15-polynomials-and-quadratic-equations/05-factoring/04-fac-special.md
source_hash: "b840c9af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 + 6x + 9$ ifadesinin karoları bir kare oluşturur: bir $x^2$ karosu, iki kenarın her birinde üç şerit ve köşede dokuz birim kare (@fig:fac-perfect). Karenin kenarı $x + 3$ olduğu için $x^2 + 6x + 9 = (x + 3)^2$ olur. $x^2 + 6x + 8$ ifadesinin karoları neredeyse aynı kareyi oluşturur ama bir birim kare eksiktir. Onun yerine $(x + 2)(x + 4)$ dikdörtgenini oluştururlar.

::: figure fig:fac-perfect {fig=s15-fac-perfect width=0.9}
(a) $x^2 + 6x + 9$ ifadesinin karoları kenarı $x + 3$ olan bir kare oluşturur. (b) $x^2 + 6x + 8$ ifadesinin karoları kare oluşturmaz: aynı yerde bir birim kare eksiktir (kesik çizgili). Karolar $(x + 2)(x + 4)$ dikdörtgenini oluşturur.
:::

Bölüm 4'teki her özel çarpım, sağdan sola okunduğunda bir çarpanlara ayırma kuralıdır. Bu kısımda bir kuralın ne zaman uygulanabileceğini görmeyi öğreneceğiz.

## Tam kareler

::: definition def:fac-perfect-square (Tam kare üç terimli)
**Tam kare üç terimli**, $A^2 + 2AB + B^2$ ya da $A^2 - 2AB + B^2$ biçimindeki üç terimlidir. Burada $A$ ve $B$ tek terimlidir. Bu üç terimli $(A + B)^2$ ya da $(A - B)^2$ biçiminde çarpanlarına ayrılır.
:::

Bir üç terimlinin tam kare olup olmadığını anlamak için üç soru sorun. İlk terim bir $A^2$ karesi mi? Son terim bir $B^2$ karesi mi? Orta terim $2AB$ ya da $-2AB$ mi? Üç cevap da evet ise üç terimli bir tam karedir.

::: example ex:fac-perfect
(a) $9x^2 - 12x + 4$. Burada $9x^2 = (3x)^2$, $4 = 2^2$ ve $2 \cdot 3x \cdot 2 = 12x$ olur. Orta terim $-12x$ olduğu için $9x^2 - 12x + 4 = (3x - 2)^2$ olur.

(b) $4a^2 + 20ab + 25b^2 = (2a)^2 + 2 \cdot 2a \cdot 5b + (5b)^2 = (2a + 5b)^2$.

(c) $x^4 - 2x^2 + 1 = \left(x^2\right)^2 - 2 \cdot x^2 \cdot 1 + 1^2 = \left(x^2 - 1\right)^2 = (x - 1)^2(x + 1)^2$.
:::

::: example ex:fac-not-perfect
$4x^2 + 10x + 25$ bir tam kare üç terimli değildir. İlk ve son terimi $2x$ ile $5$'in kareleridir ama $2 \cdot 2x \cdot 5 = 20x$ eder ve orta terim $10x$'tir. Kısım 3'teki ayırma ile yapılan bir kontrol daha fazlasını gösterir: $ac = 100$ olur, çarpımı 100 olan ve iki sayısı da pozitif olan çiftlerin toplamları 101, 52, 29, 25 ve 20'dir, hiçbiri 10 değildir. Yani $4x^2 + 10x + 25$ tam sayılarla hiç çarpanlarına ayrılmaz.
:::

::: pitfall pit:fac-square-sign
Tam kare üç terimlinin son terimi bir kare olduğu için her zaman pozitiftir. Bu yüzden $x^2 - 6x - 9$ ifadesi $(x - 3)^2$ değildir: $(x - 3)^2$ ifadesinin açılımı $x^2 - 6x + 9$'dur.
:::

## İki kare farkı

Bir kare eksi bir kare biçiminde olan iki terimli bir polinom, $A^2 - B^2 = (A + B)(A - B)$ ile çarpanlarına ayrılır. İki terimde de kare arayın ve aralarında bir eksi işareti olup olmadığına bakın.

::: example ex:fac-difference
(a) $25x^2 - 49 = (5x)^2 - 7^2 = (5x + 7)(5x - 7)$.

(b) $x^4 - 16 = \left(x^2\right)^2 - 4^2 = \left(x^2 + 4\right)\left(x^2 - 4\right) = \left(x^2 + 4\right)(x + 2)(x - 2)$. $x^2 - 4$ çarpanı yine bir iki kare farkıdır.

(c) $(x + 1)^2 - 9 = (x + 1 + 3)(x + 1 - 3) = (x + 4)(x - 2)$. Burada $A$, $x + 1$ parantezidir.

(d) $(2a - b)^2 - (a + b)^2 = \left((2a - b) + (a + b)\right)\left((2a - b) - (a + b)\right) = 3a(a - 2b)$.

(e) $3x^2 - 12 = 3\left(x^2 - 4\right) = 3(x + 2)(x - 2)$. Önce 3 ortak çarpanını dışarı alın.
:::

$x^2 + 4$ gibi iki karenin toplamı tam sayılarla çarpanlarına ayrılmaz. $x^2 + 4 = (x + p)(x + q)$ olsaydı @prop:fac-monic uyarınca $p + q = 0$ ve $pq = 4$ olurdu. Bu durumda $q = -p$ ve $-p^2 = 4$ olurdu, oysa hiçbir sayının karesi negatif değildir.

## İki küp toplamı ve farkı

Küp olan iki terim için Bölüm 4'teki özdeşlikler şunu verir:
$$ A^3 + B^3 = (A + B)\left(A^2 - AB + B^2\right), \qquad A^3 - B^3 = (A - B)\left(A^2 + AB + B^2\right). $$
Akılda tutmak için bir ipucu: kısa parantezdeki işaret, küplerin arasındaki işarettir. Uzun parantezdeki orta işaret ise onun tersidir.

::: example ex:fac-cubes
(a) $8x^3 - 27 = (2x)^3 - 3^3 = (2x - 3)\left(4x^2 + 6x + 9\right)$.

(b) $x^3 + 125 = (x + 5)\left(x^2 - 5x + 25\right)$.

(c) $a^6 - b^6$. Bir iki kare farkı olarak $a^6 - b^6 = \left(a^3 + b^3\right)\left(a^3 - b^3\right)$ olur. Sonra her parantez bir iki küp toplamı ya da farkıdır:
$$ a^6 - b^6 = (a + b)\left(a^2 - ab + b^2\right)(a - b)\left(a^2 + ab + b^2\right). $$
:::

## Doğal sayıların çarpanları

Aynı kurallar, karelere ya da küplere yakın büyük sayıları da çarpanlarına ayırır.

::: example ex:fac-numbers
(a) $899 = 900 - 1 = 30^2 - 1^2 = 31 \cdot 29$.

(b) $1001 = 10^3 + 1^3 = 11 \cdot (100 - 10 + 1) = 11 \cdot 91 = 7 \cdot 11 \cdot 13$.

(c) $2021 = 2025 - 4 = 45^2 - 2^2 = 47 \cdot 43$.

(d) $9991 = 10\,000 - 9 = 103 \cdot 97$.
:::

Bu sayılar ilk bakışta asal görünür ama her biri bir iki kare farkı ya da bir iki küp toplamıdır. Bu fikir, Fermat'nın büyük sayıların çarpanlarını bulma yönteminin temelidir (@exr:fac-fermat).

::: check chk:fac-special
1. Hangileri tam kare üç terimlidir? Olanları çarpanlarına ayırın: $x^2 - 14x + 49$, $9a^2 + 6a + 4$, $16x^2 + 40xy + 25y^2$.
2. $81 - x^2$ ve $(x - 2)^2 - 25$ ifadelerini çarpanlarına ayırın.
3. $x^3 - 8$ ve $27a^3 + 1$ ifadelerini çarpanlarına ayırın.
4. 391'i bir iki kare farkı olarak yazın ve çarpanlarına ayırın.
:::
