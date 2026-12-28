---
title: Kareköklerin çarpımı ve bölümü
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/02-surd-rules.md
source_hash: "590b59f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt{4} \cdot \sqrt{9}$ ve $\sqrt{4 \cdot 9}$ değerlerini hesaplayın. Birincisi $2 \cdot 3 = 6$, ikincisi $\sqrt{36} = 6$ olur. İkisi eşittir. $\sqrt{2} \cdot \sqrt{8}$ işlemini bir hesap makinesiyle deneyin: makine $1.41421\ldots \times 2.82842\ldots = 4.0000\ldots$ gösterir ve $\sqrt{16} = 4$ olur. Yine eşittirler. Bu kısımda bunun her zaman böyle olduğunu ispatlayacağız ve bölümler için de aynı kuralı vereceğiz.

Bütün ispatlar tek bir sonuca dayanır. Negatif olmayan ve kareleri aynı olan iki sayı eşittir.

::: lemma lem:surd-unique (Eşit kareler)
$x \ge 0$ ve $y \ge 0$ olsun ve $x^2 = y^2$ olsun. O zaman $x = y$ olur.
:::

::: proof
$x < y$ olduğunu varsayalım. O zaman $y > 0$ olur, çünkü $y > x \ge 0$. $x < y$ eşitsizliğinden $x \cdot x \le x \cdot y < y \cdot y$ elde ederiz, yani $x^2 < y^2$. Bu yanlıştır. Aynı biçimde $y < x$ olsaydı $y^2 < x^2$ olurdu ve bu da yanlıştır. Demek ki $x = y$.
:::

Bu lemma karekökler için bir ölçüt verir. Bir $x$ sayısının $\sqrt{c}$ sayısına eşit olduğunu göstermek için iki şeyi gösteririz: $x \ge 0$ ve $x^2 = c$. O zaman $x$ de $\sqrt{c}$ de negatif değildir ve ikisinin de karesi $c$'dir, dolayısıyla eşittirler.

## Çarpım kuralı

::: proposition prop:surd-product (Çarpımın karekökü)
$a \ge 0$ ve $b \ge 0$ olsun. O zaman $\sqrt{a} \cdot \sqrt{b} = \sqrt{ab}$ olur.
:::

::: proof
Ölçütü $x = \sqrt{a} \cdot \sqrt{b}$ ve $c = ab$ ile uygularız.

| Adım | Gerekçe |
| --- | --- |
| $\sqrt{a} \ge 0$ ve $\sqrt{b} \ge 0$ | kökün anlamı, @rem:surd-sqrt |
| $x = \sqrt{a}\sqrt{b} \ge 0$ | negatif olmayan iki sayının çarpımı |
| $x^2 = \left(\sqrt{a}\right)^2 \left(\sqrt{b}\right)^2$ | çarpımın kuvveti, Bölüm 1 |
| $x^2 = ab$ | $\left(\sqrt{a}\right)^2 = a$ ve $\left(\sqrt{b}\right)^2 = b$ |
| $x = \sqrt{ab}$ | @lem:surd-unique, çünkü $\sqrt{ab} \ge 0$ ve $\left(\sqrt{ab}\right)^2 = ab$ |
:::

@fig:surd-product, $\sqrt{2} \cdot \sqrt{8} = 4$ örneğini bir alan olarak gösteriyor. Kenarları $\sqrt{2}$ ve $\sqrt{8}$ olan bir dikdörtgen bir ızgara üzerine çizilmiştir. Kenarları köşegendir ve alanı ızgaradan sayılabilir.

::: figure fig:surd-product {fig=s15-surd-product width=0.85}
(a) Birim karelerden oluşan bir ızgarada eğik bir dikdörtgen. Bir kenarı 1 birim sağa ve 1 birim yukarı gider, bu yüzden uzunluğu $\sqrt{2}$'dir. Öbür kenarı 2 birim sağa ve 2 birim aşağı gider, bu yüzden uzunluğu $\sqrt{8}$'dir. (b) Alanı: onu çevreleyen, kenarı 3, alanı 9 olan kareden, alanları $\frac{1}{2}, \frac{1}{2}, 2, 2$ olan dört dik üçgen çıkarılır. Böylece alan $9 - 5 = 4$ olur ve $\sqrt{2} \cdot \sqrt{8} = 4 = \sqrt{16}$ bulunur.
:::

::: example ex:surd-product
(a) $\sqrt{3} \cdot \sqrt{12} = \sqrt{36} = 6$.

(b) $\sqrt{5} \cdot \sqrt{7} = \sqrt{35}$.

(c) $\sqrt{2} \cdot \sqrt{3} \cdot \sqrt{6} = \sqrt{6} \cdot \sqrt{6} = 6$.

(d) $\left(2\sqrt{3}\right)\left(5\sqrt{6}\right) = 10\sqrt{18}$. Bir sonraki kısımda $\sqrt{18}$ ifadesini $3\sqrt{2}$ olarak sadeleştireceğiz, böylece çarpım $30\sqrt{2}$ olur.

(e) $\left(\sqrt{7}\right)^3 = \sqrt{7} \cdot \sqrt{7} \cdot \sqrt{7} = 7\sqrt{7}$.
:::

Kural sağdan sola da işler: $\sqrt{ab} = \sqrt{a}\sqrt{b}$. Bu yön, bir kökü bir çarpıma ayırır ve bir kareköklü ifadeyi sadeleştirmenin ana adımıdır.

::: pitfall pit:surd-negative ($\sqrt{-4} \cdot \sqrt{-9} = \sqrt{36}$ midir?)
Hayır. Kural yalnızca $a \ge 0$ ve $b \ge 0$ için geçerlidir. $\sqrt{-4}$ ve $\sqrt{-9}$ kökleri, elimizdeki sayılar arasında bir anlam taşımaz, bu yüzden çarpımlarının da anlamı yoktur. S23'te negatif sayıların kökleri karmaşık sayılar olarak bir anlam kazanır ve orada kural bozulur: çarpım 6 değil, $-6$ olur.
:::

## Bölüm kuralı

::: proposition prop:surd-quotient (Bölümün karekökü)
$a \ge 0$ ve $b > 0$ olsun. O zaman $\dfrac{\sqrt{a}}{\sqrt{b}} = \sqrt{\dfrac{a}{b}}$ olur.
:::

::: proof
$x = \frac{\sqrt{a}}{\sqrt{b}}$ olsun. $b > 0$ olduğu için $\sqrt{b} > 0$ olur, dolayısıyla bölüm vardır. Negatif olmayan bir sayının pozitif bir sayıya bölümü olduğundan negatif değildir. Bölümün kuvvetine göre (Bölüm 1), $x^2 = \frac{\left(\sqrt{a}\right)^2}{\left(\sqrt{b}\right)^2} = \frac{a}{b}$ olur. @lem:surd-unique gereği $x = \sqrt{\frac{a}{b}}$ bulunur.
:::

::: example ex:surd-quotient
(a) $\dfrac{\sqrt{75}}{\sqrt{3}} = \sqrt{25} = 5$.

(b) $\sqrt{\dfrac{9}{16}} = \dfrac{\sqrt{9}}{\sqrt{16}} = \dfrac{3}{4}$.

(c) $\sqrt{\dfrac{5}{36}} = \dfrac{\sqrt{5}}{6}$.

(d) $\sqrt{0.0002} = \sqrt{\dfrac{2}{10\,000}} = \dfrac{\sqrt{2}}{100} \approx 0.0141$.
:::

\(d) şıkkı kuralın bir kullanımını gösterir: 10'un üssü çift olan bir kuvveti, kökten üssü yarıya inmiş bir 10 kuvveti olarak çıkar. Aynı biçimde $\sqrt{2\,000\,000} = \sqrt{2 \cdot 10^6} = 10^3\sqrt{2} \approx 1414$ olur.

## Kuvvetlerin kökleri

Çarpım kuralı ile üs kuralları birlikte kullanılabilir. $a \ge 0$ ve $n \ge 1$ bir doğal sayı olmak üzere $a^n$ sayısı negatif değildir ve $\left(a^n\right)^2 = a^{2n}$ olur. Böylece @lem:surd-unique gereği $\sqrt{a^{2n}} = a^n$ bulunur. Örneğin $\sqrt{3^4} = 3^2 = 9$ ve $\sqrt{x^6} = |x|^3$.

Son örnek mutlak değere ihtiyaç duyar. $x < 0$ ise $x^3 < 0$ olur ve bir kök hiçbir zaman negatif değildir. $x$ yerine $|x|$ yazınca her şey güvenli olur: $|x|^6 = x^6$ ve $|x|^3 \ge 0$. Harflerin pozitif sayıları gösterdiğini bildiğimizde mutlak değer işaretlerini kaldırabiliriz.

::: example ex:surd-letters
$x > 0$ ve $y > 0$ olsun. O zaman

(a) $\sqrt{x^3} = \sqrt{x^2 \cdot x} = \sqrt{x^2}\sqrt{x} = x\sqrt{x}$;

(b) $\sqrt{18x^2y^5} = \sqrt{9x^2y^4} \cdot \sqrt{2y} = 3xy^2\sqrt{2y}$;

(c) $\dfrac{\sqrt{12x^5}}{\sqrt{3x}} = \sqrt{\dfrac{12x^5}{3x}} = \sqrt{4x^4} = 2x^2$.
:::

::: pitfall pit:surd-cancel (Bir kökün içinde ve dışında sadeleştirme yapabilir miyiz?)
Hayır. $\frac{\sqrt{12}}{3}$ ifadesinde 3 ile 12'yi sadeleştiremeyiz, çünkü 12 kökün içindedir, 3 ise değildir. Önce iki sayıyı kök işaretinin aynı tarafına getirin: $\frac{\sqrt{12}}{3} = \frac{2\sqrt{3}}{3}$ ya da $\frac{\sqrt{12}}{3} = \frac{\sqrt{12}}{\sqrt{9}} = \sqrt{\frac{4}{3}}$. İkisi de doğrudur ve hiçbiri $\sqrt{4} = 2$ değildir.
:::

::: check chk:surd-rules
1. $\sqrt{2} \cdot \sqrt{32}$, $\sqrt{6} \cdot \sqrt{15} \cdot \sqrt{10}$ ve $\dfrac{\sqrt{98}}{\sqrt{2}}$ değerlerini hesaplayın.
2. $\sqrt{\dfrac{7}{25}}$ ve $\sqrt{0.03}$ ifadelerini kökün içinde bir doğal sayı kalacak biçimde yazın.
3. $x > 0$ olsun. $\sqrt{25x^8}$ ve $\sqrt{x^5}$ ifadelerini sadeleştirin.
4. $\sqrt{-2} \cdot \sqrt{-8} = 4$ eşitliği neden çarpım kuralının doğru bir kullanımı değildir?
:::
