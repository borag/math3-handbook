---
title: "Toplam ile farkın çarpımı: iki kare farkı"
source: content/S15-polynomials-and-quadratic-equations/04-special-products/02-sp-difference-squares.md
source_hash: "cec9ed6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x + 3$ ile $x - 3$ ifadelerini bir ızgarayla çarpın: $x^2 - 3x + 3x - 9 = x^2 - 9$. Ortadaki iki terim birbirini götürür ve yalnızca iki kare kalır. Bu, her toplamın ona karşılık gelen farkla çarpımında olur.

::: theorem thm:sp-difference-squares (İki kare farkı)
Her $a$ ve $b$ sayısı için,
$$ (a + b)(a - b) = a^2 - b^2. $$
:::

Sağ taraf **iki kare farkı**dır. Soldan sağa okunduğunda teorem şunu söyler: aynı iki sayının toplamı ile farkının çarpımı, birincinin karesinden ikincinin karesinin çıkarılmasına eşittir.

::: proof
| Adım | Gerekçe |
| --- | --- |
| $(a + b)(a - b) = a \cdot a - a \cdot b + b \cdot a - b \cdot b$ | her terim her terimle çarpılır |
| $= a^2 - ab + ab - b^2$ | $b \cdot a = a \cdot b$ |
| $= a^2 - b^2$ | $-ab + ab = 0$ |
:::

@fig:sp-diff-squares teoremi $a > b > 0$ için gösterir. Kenarı $a$ olan bir kareden kenarı $b$ olan küçük bir kare keseriz. Geriye alanı $a^2 - b^2$ olan L biçiminde bir parça kalır. Bu parçayı iki dikdörtgene böleriz ve birinin yerini değiştiririz. İki dikdörtgen birlikte, kenarları $a + b$ ve $a - b$ olan bir dikdörtgen oluşturur.

::: figure fig:sp-diff-squares {fig=s15-sp-diff-squares width=1}
(a) Kenarı $a$ olan bir kare ve köşesinden kesilmiş kenarı $b$ olan bir kare. Geriye kalanın alanı $a^2 - b^2$'dir ve iki dikdörtgene ayrılır. (b) Kenarları $b$ ve $a - b$ olan üstteki dikdörtgen döndürülür ve alttakinin sağ ucuna taşınır. İkisi birlikte kenarları $a + b$ ve $a - b$ olan bir dikdörtgen oluşturur.
:::

## Formülü kullanmak

::: example ex:sp-difference-squares
(a) $(x + 7)(x - 7) = x^2 - 49$.

(b) $(2x - 5)(2x + 5) = (2x)^2 - 5^2 = 4x^2 - 25$. Çarpanların sırası önemli değildir.

(c) $\left(3a + b^2\right)\left(3a - b^2\right) = 9a^2 - b^4$.

(d) $\left(\sqrt{5} + \sqrt{3}\right)\left(\sqrt{5} - \sqrt{3}\right) = 5 - 3 = 2$. Bu, Bölüm 2'deki bir [[conjugate-surd]] çiftinin çarpımıdır.

(e) $(x + 1)(x - 1)\left(x^2 + 1\right) = \left(x^2 - 1\right)\left(x^2 + 1\right) = x^4 - 1$. Teoremi iki kez kullanırız.
:::

Bazen önce toplamı ve farkı bulmamız gerekir. $(x + y + 2)(x + y - 2)$ çarpımında toplam $(x + y) + 2$, fark $(x + y) - 2$'dir. Böylece çarpım $(x + y)^2 - 4 = x^2 + 2xy + y^2 - 4$ olur.

::: pitfall pit:sp-difference-sign
Çıkarılan kare, iki işaretli terimin karesidir: bir çarpanda $+b$, ötekinde $-b$ olan terimin. $(5 + x)(5 - x)$ çarpımında bu terim $x$'tir, bu yüzden çarpım $25 - x^2$ olur, $x^2 - 25$ değil. $(x - 3)(-x - 3) = (-3 + x)(-3 - x)$ çarpımında ortak terim $-3$, iki işaretli terim $x$'tir, bu yüzden çarpım $9 - x^2$ olur.
:::

## Zihinden hesap

Teorem, yuvarlak bir sayıya eşit uzaklıktaki iki sayıyı çarpmanın kısa bir yoludur. Yuvarlak sayı, bu iki sayının aritmetik ortalamasıdır.

::: example ex:sp-mental
(a) $49 \cdot 51 = (50 - 1)(50 + 1) = 2500 - 1 = 2499$.

(b) $103 \cdot 97 = (100 + 3)(100 - 3) = 10\,000 - 9 = 9991$.

(c) $38 \cdot 42 = (40 - 2)(40 + 2) = 1600 - 4 = 1596$.

(d) $2.1 \cdot 1.9 = (2 + 0.1)(2 - 0.1) = 4 - 0.01 = 3.99$.
:::

@fig:sp-mental (a) örneğinin fikrini daha küçük sayılarla kareli bir ızgara üzerinde gösterir: $9 \cdot 7 = (8 + 1)(8 - 1) = 8^2 - 1 = 63$.

::: figure fig:sp-mental {fig=s15-sp-mental width=0.8}
(a) Kenarı 8 olan bir kare; en üst satırındaki 8 birim kare boyalıdır. (b) Bu karelerden 7'sini yeni bir sütun olarak sağ yana taşıyın. Sonuç 9 × 7 boyutlarında bir dikdörtgendir ve bir birim kare artar. Yani $9 \cdot 7 = 8^2 - 1$.
:::

## Formülü tersten okumak

Sağdan sola doğru teorem, iki kare farkını bir çarpım olarak yazar:
$$ a^2 - b^2 = (a + b)(a - b). $$
Bu, çoğu zaman iki kare farkını hesaplamanın en hızlı yoludur.

::: example ex:sp-difference-backward
(a) $101^2 - 99^2 = (101 + 99)(101 - 99) = 200 \cdot 2 = 400$.

(b) $x^2 - 16 = (x + 4)(x - 4)$ ve $9y^2 - 1 = (3y + 1)(3y - 1)$.

(c) $x^4 - 81 = \left(x^2 + 9\right)\left(x^2 - 9\right) = \left(x^2 + 9\right)(x + 3)(x - 3)$.

(d) $x^2 - 5 = \left(x + \sqrt{5}\right)\left(x - \sqrt{5}\right)$. Her $b > 0$ sayısı bir karedir: $\sqrt{b}$ sayısının karesi.
:::

$x^2 + 16$ gibi iki kare toplamının gerçek sayılarla böyle bir çarpımı yoktur. Bölüm 6'da nedenini göreceğiz: $x^2 + 16 = (x - r)(x - s)$ olsaydı $r$, $x^2 + 16 = 0$ denkleminin bir kökü olurdu, oysa her $x$ için $x^2 + 16 \ge 16$'dır.

::: example ex:sp-difference-proof
Farkı 2 olan iki tek sayının çarpımına 1 eklenince bir kare elde edildiğini ispatlayın. Örneğin $3 \cdot 5 + 1 = 16$ ve $7 \cdot 9 + 1 = 64$.

İspat. Tek sayıları $2n - 1$ ve $2n + 1$ diye yazın; burada $n$ bir doğal sayıdır. O zaman
$$ (2n - 1)(2n + 1) + 1 = 4n^2 - 1 + 1 = 4n^2 = (2n)^2. $$
Bu kare, ikisinin arasındaki çift sayının karesidir.
:::

::: check chk:sp-difference-squares
1. $(x - 6)(x + 6)$, $(4a + 3b)(4a - 3b)$ ve $(1 - x^2)(1 + x^2)$ çarpımlarını açın.
2. $63 \cdot 57$ ve $1.02 \cdot 0.98$ çarpımlarını zihinden hesaplayın.
3. $75^2 - 25^2$ değerini hesap makinesi kullanmadan bulun.
4. $49x^2 - 1$ ve $x^2 - 7$ ifadelerini çarpım olarak yazın.
:::
