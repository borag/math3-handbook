---
title: Karmaşık bir sayının kuvvetleri
source: content/S23-vectors-and-complex-numbers/09-de-moivre/01-powers.md
source_hash: "c8706997"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$z$ karmaşık bir sayı ve $n$ pozitif bir tam sayı olsun. $z^n$ kuvveti, $n$ tane $z$ çarpanının çarpımıdır. Gerçek sayılarda olduğu gibi $z^0 = 1$ olur ve $z \ne 0$ için negatif kuvvet $z^{-n}$, $1/z^n$ demektir. Bilinen kurallar olan $z^m z^n = z^{m + n}$ ve $(z^m)^n = z^{mn}$, $m$ ve $n$ tam sayıları için geçerlidir. İspatlar gerçek sayılardakiyle aynıdır.

## Formül

@thm:polar-product modülleri çarpar ve argümanları toplar. Bir kuvvet ise aynı sayıyı birçok kez çarpar.

::: theorem thm:moivre-formula (De Moivre formülü)
$z = r(\cos\theta + i\sin\theta)$ ve $r > 0$ olsun. Her $n$ tam sayısı için şu eşitlik geçerlidir:
$$ z^n = r^n(\cos n\theta + i\sin n\theta). $$ {#eq:moivre-power}
Özel olarak, $(\cos\theta + i\sin\theta)^n = \cos n\theta + i\sin n\theta$.
:::

İkinci formüle, yani $r = 1$ durumuna, **De Moivre formülü** denir. İspatın planı şöyledir: $n \ge 0$ için $n$ üzerinden tümevarım yaparız ve adımda @thm:polar-product kullanırız. Sonra negatif $n$ için bölüm kuralını kullanırız.

::: proof
$n = 0$ için iki taraf da $1$'dir. Formül bir $n \ge 0$ için geçerli olsun. @thm:polar-product gereğince şunu buluruz:
$$ z^{n + 1} = z^n \cdot z = r^n(\cos n\theta + i\sin n\theta) \cdot r(\cos\theta + i\sin\theta) = r^{n + 1}\big(\cos(n + 1)\theta + i\sin(n + 1)\theta\big). $$
Demek ki formül her $n \ge 0$ için geçerlidir.

Şimdi $m > 0$ olmak üzere $n = -m$ olsun. O zaman $z^m = r^m(\cos m\theta + i\sin m\theta)$ olur ve @prop:polar-quotient gereğince şunu buluruz:
$$ z^{-m} = \frac{1}{z^m} = r^{-m}\big(\cos(-m\theta) + i\sin(-m\theta)\big). $$
Bu, $n = -m$ için @eq:moivre-power eşitliğidir.
:::

::: lean thm:moivre-formula
:::

Demek ki bir sayının $n$. kuvvetini almak için modülün $n$. kuvvetini alın ve argümanı $n$ ile çarpın. $n\theta$ açısı $z^n$ için bir argümandır ama çoğu zaman esas argüman değildir.

::: example ex:moivre-powers
$\sqrt{3} + i = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$ için şunu buluruz:
$$ (\sqrt{3} + i)^6 = 2^6(\cos\pi + i\sin\pi) = -64. $$
$1 - i = \sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$ ve $n = -4$ için $(\sqrt{2})^{-4}(\cos\pi + i\sin\pi) = -\frac{1}{4}$ buluruz. Kontrol edin: $(1 - i)^2 = -2i$ olduğundan $(1 - i)^4 = (-2i)^2 = -4$.
:::

## Birim çember üzerindeki kuvvetler

$|z| = 1$ olduğunda $z$'nin bütün kuvvetleri birim çember üzerinde durur ve her kuvvet bir adım daha döner.

::: example ex:moivre-unit-powers
$w = \cos 40^\circ + i\sin 40^\circ$ olsun. Kuvvetleri olan $w$, $w^2$, $w^3$ ve sonrakiler her seferinde $40^\circ$ döner (@fig:moivre-powers-unit). $9 \cdot 40^\circ = 360^\circ$ olduğundan şu eşitlik geçerlidir:
$$ w^9 = \cos 360^\circ + i\sin 360^\circ = 1. $$
Böylece $w^{10} = w$, $w^{11} = w^2$ olur ve kuvvetler $9$ adımda bir tekrar eder. $1, w, \dots, w^8$ sayılarının dokuzu da, dokuz kenarlı düzgün bir çokgenin köşeleridir. Bölüm 10 bu tür sayıları inceler.
:::

::: figure fig:moivre-powers-unit {fig=s23-moivre-powers-unit width=0.5}
$w = \cos 40^\circ + i\sin 40^\circ$ sayısının kuvvetleri. Her kuvvet $40^\circ$ daha döner ve $w^9 = 1$ olur. Noktalar, dokuz kenarlı düzgün bir çokgenin köşeleridir.
:::

::: remark rem:moivre-spiral
@eq:moivre-power gereğince $|z^n| = |z|^n$ olur. $|z| > 1$ ise kuvvetler $0$'dan uzaklaşır; $z$ gerçek değilse bir sarmal üzerinde dururlar. $|z| = 1$ ise birim çember üzerinde kalır. $|z| < 1$ ise $0$'a doğru yaklaşır (@fig:moivre-spiral).
:::

::: figure fig:moivre-spiral {fig=s23-moivre-spiral width=0.95}
$\arg z = 30^\circ$ ve üç farklı modül için $z^0, z^1, \dots, z^{12}$ kuvvetleri. (a) $|z| = 1.1$: kuvvetler dışa doğru sarmal çizer. (b) $|z| = 1$: birim çember üzerinde kalır. (c) $|z| = 0.9$: $0$'a doğru içe sarmal çizer.
:::

## Yalnızca tam sayı üsler

::: pitfall pit:moivre-integer-only (Yalnızca tam sayı üsler)
@thm:moivre-formula $n$ tam sayıları içindir. $n = 1/2$ için tek bir değer vermez. Örneğin $1 = \cos 0 + i\sin 0$ ve aynı zamanda $1 = \cos 2\pi + i\sin 2\pi$. Açıları 2'ye bölünce $\cos 0 + i\sin 0 = 1$ ve $\cos\pi + i\sin\pi = -1$ elde ederiz. İki sayının da karesi $1$'dir. $\theta$ ve $\theta + 2\pi$ açıları aynı sayıyı verir ama $\theta/2$ ve $\theta/2 + \pi$ farklı sayılar verir. $n$ tam sayı olduğunda bu olmaz, çünkü $n\theta$ ve $n\theta + 2\pi n$ aynı sayıyı verir.
:::

Demek ki bir sayının iki karekökü vardır, daha yüksek dereceden kökleri ise daha da çoktur. Bölüm 10 hepsini bulur.

::: check chk:moivre-powers
1. $\left(\cos\frac{\pi}{12} + i\sin\frac{\pi}{12}\right)^6$ ifadesini hesaplayın.
2. $(1 - i)^8$ ifadesini hesaplayın.
3. $\left(2\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)\right)^{-5}$ ifadesini hesaplayın.
4. $(-1 + i)^{10}$ gerçek bir sayı mıdır?
:::
