---
title: Türevin fonksiyon hakkında söyledikleri
source: content/N1-calculus/08-mean-value/04-mvt-consequences.md
source_hash: "e8040b57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ortalama değer teoremi, $f'$ hakkındaki bilgileri $f$ hakkındaki bilgilere çevirir. Bir aralıkta $f'$ için bir sınırı ya da işareti biliyorsak, @eq:mvt-mean-value her kiriş için aynı sınırı ya da işareti verir. Böylece $f(y) - f(x)$ farkları için de verir.

::: proposition prop:zero-derivative-constant (Sıfır türev)
$f$, bir $I$ aralığında sürekli olsun. $I$'nın her iç noktası $x$'te $f$ türevlenebilir ve $f'(x) = 0$ olsun. O zaman $f$, $I$ üzerinde sabittir.
:::

::: proof
$x < y$, $I$'nın noktaları olsun. $x$ ile $y$ arasındaki bütün noktalar $I$'nın iç noktalarıdır. @thm:mean-value gereğince $f(y) - f(x) = f'(c)(y - x) = 0$ olacak şekilde bir $c \in (x, y)$ vardır. Yani her $x, y \in I$ için $f(x) = f(y)$ olur.
:::

::: lean prop:zero-derivative-constant
:::

::: corollary cor:mvt-same-derivative (Eşit türevler)
$f$ ve $g$, bir $I$ aralığında türevlenebilir ve $f' = g'$ ise $f - g$, $I$ üzerinde sabittir.
:::

::: proof
@prop:zero-derivative-constant önermesini $f - g$ fonksiyonuna uygulayın. Türevi $f' - g' = 0$'dır.
:::

::: lean cor:mvt-same-derivative
:::

Demek ki bir aralıktaki fonksiyon, türevi ve bir değeri ile belirlenir. $\mathbb{R}$ üzerinde $f'(x) = 3x^2$ ve $f(1) = 2$ ise $f - x^3$ sabittir ve sabit $f(1) - 1 = 1$'dir. Yani $f(x) = x^3 + 1$. Bölüm 11 bunu integralleri hesaplamak için kullanır.

::: pitfall pit:mvt-interval-needed
@prop:zero-derivative-constant içindeki aralık, herhangi bir kümeyle değiştirilemez. $\mathbb{R} \setminus \{0\}$ üzerinde $f(x) = x/|x|$ fonksiyonunun her noktada türevi 0'dır ama $f(-1) = -1$ ve $f(1) = 1$'dir. Tanım kümesi iki aralıktan oluşur ve $f$ bunların her birinde sabittir.
:::

$f'$ fonksiyonunun işareti, $f$ fonksiyonunun yönünü verir. Her $x, y \in I$ için $x < y$ iken $f(x) \le f(y)$ oluyorsa $f$, $I$ üzerinde artan fonksiyondur deriz. $x < y$ iken $f(x) \ge f(y)$ oluyorsa azalan fonksiyondur deriz. Kesin biçimler @def:strictly-monotone içindeki biçimlerdir.

::: proposition prop:derivative-sign-monotone (Türevin işareti)
$f$, bir $I$ aralığında sürekli ve $I$'nın her iç noktasında türevlenebilir olsun.

1. İç noktalarda $f' \ge 0$ ise $f$, $I$ üzerinde artandır. Orada $f' > 0$ ise $f$, $I$ üzerinde kesin artandır.
2. İç noktalarda $f' \le 0$ ise $f$, $I$ üzerinde azalandır. Orada $f' < 0$ ise $f$, $I$ üzerinde kesin azalandır.
3. $f$, $I$ üzerinde artan ise her iç nokta $x$ için $f'(x) \ge 0$'dır.
:::

::: proof
$I$ içinde $x < y$ olsun. @thm:mean-value gereğince bir $c \in (x, y)$ için $f(y) - f(x) = f'(c)(y - x)$ olur ve $c$ bir iç noktadır. $f'(c) \ge 0$ ise fark $\ge 0$'dır, $f'(c) > 0$ ise fark $> 0$'dır. Bu, 1'i ispatlar. 2 de işaretler ters çevrilerek aynı biçimde ispatlanır. 3 için: $f$ artan ise $\big(f(x + h) - f(x)\big)/h$ fark bölümü hem $h > 0$ hem $h < 0$ için $\ge 0$'dır, çünkü payın işareti $h$'nin işaretidir. Bu fark bölümünün limiti olan $f'(x)$ de o zaman $\ge 0$'dır.
:::

::: lean prop:derivative-sign-monotone
:::

@fig:mvt-monotone-sign bu önermeyi üçüncü dereceden bir polinom için gösteriyor.

::: figure fig:mvt-monotone-sign {fig=n1-monotone-sign width=0.8}
Yukarıda $f(x) = \tfrac13 x^3 - x^2 - 3x$ fonksiyonunun grafiği. Aşağıda türevi $f'(x) = x^2 - 2x - 3 = (x + 1)(x - 3)$ ve işareti. $f' > 0$ olan yerlerde, yani $(-\infty, -1)$ ve $(3, \infty)$ aralıklarında $f$ yükselir. Bu aralıklarda grafiği renkli çizilmiştir. $f' < 0$ olan yerde, yani $(-1, 3)$ aralığında, $f$ alçalır.
:::

Kesin biçimin karşıtı doğru değildir: $x^3$ kesin artandır ama türevi 0'da 0'dır. Kesin artan bir fonksiyon için madde 3'ten $f' \ge 0$ çıkar, fazlası çıkmaz. Tek bir noktada türevin pozitif olması da yetmez: @exr:mvt-positive-at-point, $f'(0) > 0$ olan ama 0'ın çevresindeki hiçbir aralıkta artan olmayan bir fonksiyon veriyor.

Bu önerme, kritik noktalar arasındaki yerel ekstremumları bulur. @fig:mvt-monotone-sign içinde $f$, $(-\infty, -1]$ üzerinde yükselir ve $[-1, 3]$ üzerinde alçalır, bu yüzden $-1$'de yerel maksimumu vardır. $[-1, 3]$ üzerinde alçalır ve $[3, \infty)$ üzerinde yükselir, bu yüzden 3'te yerel minimumu vardır. Bu, birinci türev testidir: $f'$ işaretini $+$'dan $-$'ye değiştirdiği yerde yerel maksimum, $-$'den $+$'ya değiştirdiği yerde yerel minimum vardır.

::: example ex:mvt-bernoulli (Bernoulli eşitsizliği)
Her $n \ge 1$ tam sayısı ve her $x > -1$ için $(1 + x)^n \ge 1 + nx$ olur. $(-1, \infty)$ üzerinde $g(x) = (1 + x)^n - 1 - nx$ olsun. O zaman $g'(x) = n\big((1 + x)^{n - 1} - 1\big)$. Bu, $-1 < x \le 0$ için $\le 0$ ve $x \ge 0$ için $\ge 0$'dır. Yani $g$, $(-1, 0]$ üzerinde azalır ve $[0, \infty)$ üzerinde artar. Her $x > -1$ için $g(x) \ge g(0) = 0$ olur.
:::

$|f'|$ üzerindeki bir sınır, $f$'nin ne kadar hızlı değişebileceğine bir sınır verir.

::: proposition prop:mvt-lipschitz (Türev üzerinde bir sınır)
$f$, bir $I$ aralığında sürekli ve iç noktalarında türevlenebilir olsun ve orada $|f'(x)| \le M$ olsun. O zaman her $x, y \in I$ için $|f(x) - f(y)| \le M|x - y|$ olur.
:::

::: proof
$x \ne y$ için @thm:mean-value, $x$ ile $y$ arasında $|f(x) - f(y)| = |f'(c)|\,|x - y| \le M|x - y|$ olacak şekilde bir $c$ verir.
:::

::: lean prop:mvt-lipschitz
:::

Örneğin $x, y \in [-1, 1]$ için $|x^3 - y^3| \le 3|x - y|$ olur, çünkü orada $|3t^2| \le 3$'tür. Bir $M$ için bu özelliği taşıyan fonksiyona Lipschitz fonksiyonu denir. @exr:cont-lipschitz gereğince böyle bir fonksiyon düzgün süreklidir. Bölüm 13 bu sınırı, Newton yönteminin yakınsadığını ispatlamak için kullanır.

::: check chk:mvt-consequences
1. $x^3 + x$ fonksiyonunun $\mathbb{R}$ üzerinde kesin artan olduğunu ispatlayın.
2. $x^3 - 12x$ fonksiyonunun arttığı aralıkları, azaldığı aralıkları ve yerel ekstremumlarını bulun.
3. $\mathbb{R}$ üzerinde $f'(x) = 2x + 1$ ve $f(0) = 3$ olsun. $f$ fonksiyonunu bulun.
:::
