---
title: Tek terimliler
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/01-poly-monomials.md
source_hash: "4058cb20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kare biçimli bir çiçek tarhının bir kenarı $3x$ metredir. Alanı $3x \cdot 3x = 9x^2$ metrekaredir. Ayrıtları $x$, $2x$ ve $5x$ cm olan bir kutunun hacmi $x \cdot 2x \cdot 5x = 10x^3$ cm³'tür. $9x^2$ ve $10x^3$ gibi ifadeler, bir sayı çarpı bir harfin kuvvetidir. Polinomları bu yapı taşlarından kurarız.

## Tek terimliler ve dereceleri

::: definition def:poly-monomial (Tek terimli)
$x$ harfi cinsinden bir **tek terimli**, $ax^n$ biçimindeki bir ifadedir. Burada $a$ bir sayı, $n$ ise $0, 1, 2, \ldots$ doğal sayılarından biridir. $a$ sayısına tek terimlinin *katsayısı* denir.
:::

Buna göre $9x^2$, $-4x^3$, $\frac{1}{2}x$ ve $x^5$ birer tek terimlidir. Katsayıları $9$, $-4$, $\frac{1}{2}$ ve $1$'dir. 7 sayısı da bir tek terimlidir, çünkü Bölüm 1'deki sıfır üs ile $7 = 7x^0$ olur. Ayrıca $-x^2 = (-1)x^2$, katsayısı $-1$ olan bir tek terimlidir. Katsayı, $\sqrt{2}\,x^3$ örneğindeki gibi bir kesir ya da bir kareköklü ifade olabilir.

::: example ex:poly-not-monomial
Bu ifadeler tek terimli değildir.

(a) $\dfrac{3}{x} = 3x^{-1}$. $-1$ üssü bir doğal sayı değildir.

(b) $\sqrt{x}$. Hiçbir $n$ doğal sayısı için $x^n$ biçiminde değildir, çünkü öyle olsaydı $\left(\sqrt{x}\right)^2 = x$ eşitliği her $x > 0$ için $x^{2n} = x$ verirdi ve $2n = 1$ olurdu.

(c) $x^2 + x$. Bu, iki tek terimlinin toplamıdır, tek bir tek terimli değildir.
:::

Bir tek terimlinin üssü, onda kaç tane $x$ çarpanı olduğunu söyler. Bu sayının bir adı vardır.

::: definition def:poly-degree-monomial (Tek terimlinin derecesi)
$a \ne 0$ olsun. $ax^n$ biçimindeki bir **tek terimlinin derecesi** $n$ üssüdür. $ax^my^k$ gibi birkaç harfli bir tek terimlinin derecesi, bütün harflerinin üslerinin toplamı olan $m + k$'dır. 0 tek terimlisinin derecesi yoktur.
:::

Buna göre $9x^2$'nin derecesi 2, $-4x^3$'ün derecesi 3, $5x$'in derecesi 1, 7 sayısının derecesi 0'dır. İki harfli tek terimlilerde $3x^2y$'nin derecesi $2 + 1 = 3$, $xy$'nin derecesi 2'dir. Geometride derece, büyüklüğün türünü gösterir: $3x$ gibi uzunlukların derecesi 1, $xy$ gibi alanların derecesi 2, $xyz$ gibi hacimlerin derecesi 3'tür.

0'ın derecesi neden yoktur? $0 = 0x^2 = 0x^7 = 0x^{100}$ yazabiliriz. Bu yazımların hepsi doğrudur, bu yüzden hiçbir üs ötekilerden daha uygun değildir. Tanım bu yüzden $a \ne 0$ ister.

::: example ex:poly-degree-monomial
(a) $-\frac{2}{3}x^4$ tek terimlisinin katsayısı $-\frac{2}{3}$, derecesi 4'tür.

(b) $x^3y^2z$ tek terimlisinin katsayısı 1, derecesi $3 + 2 + 1 = 6$'dır.

(c) $0.5$ tek terimlisinin derecesi 0'dır. $0x^5$ tek terimlisi 0 tek terimlisidir, bu yüzden derecesi yoktur.
:::

## İki tek terimlinin çarpımı

Tek terimlileri çarpmak için katsayıları çarparız, üsleri toplarız. @fig:poly-mono-product bunu bir alan olarak gösterir: kenarları $2x$ ve $3x$ olan bir dikdörtgen, kenarı $x$ olan 6 kareye ayrılır, bu yüzden alanı $6x^2$'dir.

::: figure fig:poly-mono-product {fig=s15-poly-mono-product width=0.6}
Kenarları $2x$ ve $3x$ olan bir dikdörtgen. Kenarı $x$ olan $2 \cdot 3 = 6$ kareye ayrılır, bu yüzden alanı $(2x)(3x) = 6x^2$'dir. Karelerden biri boyalıdır.
:::

::: proposition prop:poly-mono-product (Tek terimlilerin çarpımı)
$a$ ve $b$ sayıları, $m$ ve $n$ doğal sayıları için
$$ \left(ax^m\right)\left(bx^n\right) = ab\,x^{m+n}. $$
$a \ne 0$ ve $b \ne 0$ ise çarpımın derecesi, derecelerin toplamı olan $m + n$'dir.
:::

::: proof
Sayıların çarpımında çarpanların sırasını değiştirebilir ve parantezleri istediğimiz yere koyabiliriz. Bu yüzden
$$ \left(ax^m\right)\left(bx^n\right) = (ab)\left(x^m x^n\right) = ab\,x^{m+n}, $$
olur. Burada @prop:exp-product içindeki $x^m x^n = x^{m+n}$ çarpım kuralını kullandık. $a \ne 0$ ve $b \ne 0$ ise $ab \ne 0$ olur, çünkü 0 olmayan iki sayının çarpımı 0 değildir. Böylece çarpım, katsayısı 0 olmayan bir tek terimlidir ve derecesi $m + n$'dir.
:::

::: example ex:poly-mono-product
(a) $\left(4x^3\right)\left(-5x^2\right) = -20x^5$.

(b) $\left(\frac{1}{2}x\right)\left(6x^4\right) = 3x^5$.

(c) $\left(3x^2y\right)\left(2xy^3\right) = 6x^3y^4$. Her harfin üslerini ayrı ayrı toplarız: $x$ için $2 + 1 = 3$, $y$ için $1 + 3 = 4$. Çarpanların dereceleri $3$ ve $4$'tür, çarpımın derecesi $7 = 3 + 4$'tür.

(d) $\left(-2x^3\right)^2 = (-2)^2\left(x^3\right)^2 = 4x^6$. Bu, çarpımın kuvveti ve kuvvetin kuvveti kurallarıyla bulunur (@prop:exp-product-base ve @prop:exp-power).
:::

::: pitfall pit:poly-mono-product
Tek terimlilerin çarpımında üsler toplanır. Üsler çarpılmaz ve katsayılar üsse girmez.

| Yanlış | Doğru |
| --- | --- |
| $2x \cdot 3x = 6x$ | $2x \cdot 3x = 6x^2$ |
| $x^2 \cdot x^3 = x^6$ | $x^2 \cdot x^3 = x^5$ |
| $\left(3x^2\right)^2 = 3x^4$ | $\left(3x^2\right)^2 = 9x^4$ |
:::

## Benzer tek terimliler

$x$ cinsinden iki tek terimlide $x$'in kuvveti aynıysa bunlar *benzer* tek terimlilerdir. Yani $3x^2$ ve $-7x^2$ benzer tek terimlilerdir ama $3x^2$ ve $3x^3$ değildir. Benzer tek terimlileri, S11'de benzer terimleri topladığımız gibi, dağılma özelliğiyle toplarız:
$$ ax^n + bx^n = (a + b)x^n. $$
Örneğin $3x^2 + 5x^2 = 8x^2$ ve $4x^3 - 9x^3 = -5x^3$. Katsayıların toplamı 0 ise toplam 0 tek terimlisidir: $2x^4 - 2x^4 = 0$.

Benzer olmayan iki tek terimlinin toplamının daha kısa bir yazımı yoktur. Örneğin $x^2 + x^3$, $x^5$ değildir: $x = 2$ için toplam $4 + 8 = 12$'dir, oysa $2^5 = 32$'dir.

::: pitfall pit:poly-add-unlike
Tek terimlileri toplarken üsleri toplamayın. “Üsleri toplayın” kuralı çarpımlar içindir. Toplamlarda yalnızca benzer tek terimliler birleşir ve üs aynı kalır: $x^2 + x^2 = 2x^2$, $x^4$ değil.
:::

## İki tek terimlinin bölümü

Tek terimlilerin bölümü bir tek terimli olabilir. $b \ne 0$ ve $n \ge m$ için @prop:exp-quotient içindeki bölüm kuralı şunu verir:
$$ \frac{ax^n}{bx^m} = \frac{a}{b}\,x^{n - m} \quad (x \ne 0). $$
Örneğin $\frac{12x^5}{4x^2} = 3x^3$ ve $\frac{-6x^4}{9x^4} = -\frac{2}{3}$.

$n < m$ ise bölüm bir tek terimli değildir. Örneğin $\frac{2x^2}{x^5} = 2x^{-3} = \frac{2}{x^3}$ olur ve $-3$ üssü bir doğal sayı değildir.

::: check chk:poly-monomials
1. Şunlardan hangileri tek terimlidir: $-x^4$, $\frac{x}{5}$, $\frac{5}{x}$, $x^2 - 1$, $\sqrt{3}\,x^2$? Her tek terimlinin derecesini yazın.
2. $7x^2y^5$ ve $-y$ tek terimlilerinin derecesini bulun.
3. $\left(-3x^2\right)\left(4x^5\right)$, $\left(2x^3\right)^3$ ve $\frac{15x^6}{5x^2}$ ifadelerini hesaplayın.
4. $6x^3 - 2x^3 + x^3$ ifadesini sadeleştirin. $6x^3 + 2x^2$ ifadesini sadeleştirebilir misiniz?
:::
