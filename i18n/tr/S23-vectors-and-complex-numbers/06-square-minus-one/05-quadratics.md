---
title: Karekökler ve ikinci dereceden denklemler
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/05-quadratics.md
source_hash: "74dd4c1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$z^2 = -9$ denkleminin gerçek sayılarda çözümü yoktur. $\mathbb{C}$ içinde iki çözümü vardır: $(3i)^2 = 9i^2 = -9$ ve $(-3i)^2 = 9i^2 = -9$. Başka çözüm yoktur. $z^2 = -9$ ise $z^2 - (3i)^2 = 0$ olur, yani $(z - 3i)(z + 3i) = 0$. İki karmaşık sayının çarpımı yalnızca bunlardan biri 0 olduğunda 0'dır. Gerçekten de $uv = 0$ ve $u \ne 0$ ise $v = \frac{1}{u}\,uv = 0$ olur. Demek ki $z = 3i$ ya da $z = -3i$.

## Negatif sayıların karekökleri

::: definition def:cx-sqrt-negative (Negatif bir sayının karekökü)
$a > 0$ olan bir gerçek sayı için şöyle tanımlarız:
$$ \sqrt{-a} = i\sqrt{a}. $$
:::

::: lean def:cx-sqrt-negative
:::

Böylece $\sqrt{-9} = 3i$, $\sqrt{-121} = 11i$ ve $\sqrt{-2} = i\sqrt{2}$ olur. $\sqrt{-a}$ sayısı $z^2 = -a$ denkleminin bir çözümüdür, $-\sqrt{-a} = -i\sqrt{a}$ ise öbür çözümüdür. Bu, pozitif sayılardaki seçimle aynıdır: $\sqrt{9}$ sayısı 3'tür ve $x^2 = 9$ denkleminin öbür çözümü $-3$'tür.

Önceki ciltlerdeki $\sqrt{a}\sqrt{b} = \sqrt{ab}$ kuralı yalnızca $a, b \ge 0$ için ispatlanmıştır. İki sayıdan biri negatif olduğunda da geçerlidir. İkisi de negatif olduğunda geçerli değildir.

::: pitfall pit:cx-root-product (Negatif iki sayının kareköklerinin çarpımı)
$\sqrt{-4} \cdot \sqrt{-9}$ sayısı $-6$'dır, $6$ değil. @def:cx-sqrt-negative tanımına göre şunu buluruz:
$$ \sqrt{-4} \cdot \sqrt{-9} = 2i \cdot 3i = 6i^2 = -6, \qquad \text{ama} \qquad \sqrt{(-4)(-9)} = \sqrt{36} = 6. $$
Demek ki $a$ ve $b$ ikisi de negatif olduğunda $\sqrt{a}\sqrt{b} = \sqrt{ab}$ yanlıştır. $\sqrt{-a}$ ile hesap yapmadan önce onu $i\sqrt{a}$ diye yazın.
:::

## İkinci dereceden denklemler

Önceki ciltlerdeki kök formülü, [diskriminant]{.idx} $D = b^2 - 4ac$ sıfır ya da pozitif olduğunda $az^2 + bz + c = 0$ denklemini çözer. Karmaşık sayılarla negatif $D$ için de işe yarar.

::: theorem thm:cx-quadratic (Diskriminantı negatif olan ikinci dereceden denklemler)
$a$, $b$ ve $c$ gerçek sayılar, $a \ne 0$ ve $D = b^2 - 4ac < 0$ olsun. O zaman $az^2 + bz + c = 0$ denkleminin tam olarak iki karmaşık çözümü vardır:
$$ z = \frac{-b + i\sqrt{-D}}{2a} \qquad \text{ve} \qquad z = \frac{-b - i\sqrt{-D}}{2a}, $$ {#eq:cx-quadratic-formula}
ve bu çözümler birbirinin eşleniğidir.
:::

::: proof
Gerçek sayılardaki gibi tam kareye tamamlayın:
$$ az^2 + bz + c = a\left[\left(z + \frac{b}{2a}\right)^2 - \frac{D}{4a^2}\right]. $$
$w = z + \frac{b}{2a}$ ve gerçek bir sayı olan $r = \frac{\sqrt{-D}}{2a}$ olsun. O zaman $\frac{D}{4a^2} = -r^2 = (ir)^2$ olur. $a \ne 0$ olduğundan denklem ancak ve ancak $w^2 - (ir)^2 = 0$, yani $(w - ir)(w + ir) = 0$ ise sağlanır. Demek ki $w = ir$ ya da $w = -ir$, yani $z = -\frac{b}{2a} \pm ir$ olur. Bunlar @eq:cx-quadratic-formula eşitliğindeki iki sayıdır. Gerçek kısımları aynı, yani $-\frac{b}{2a}$, sanal kısımları ters işaretlidir. Bu yüzden eşleniktirler. $r \ne 0$ olduğundan birbirinden farklıdırlar.
:::

::: lean thm:cx-quadratic
:::

Böylece $\mathbb{C}$ içinde gerçek katsayılı her ikinci dereceden denklemin çözümü vardır: $D > 0$ iken iki gerçek çözüm, $D = 0$ iken bir çift katlı gerçek çözüm, $D < 0$ iken bir eşlenik çifti (@fig:cx-parabolas).

::: figure fig:cx-parabolas {fig=s23-cx-parabolas width=0.95}
$y = x^2 - 2x + c$ parabolleri ve tepe noktaları. (a) $c = -3$ için grafik $x$ eksenini $-1$ ve $3$ noktalarında keser. (b) $c = 1$ için eksene $1$ noktasında değer. (c) $c = 5$ için ekseni kesmez ve $x^2 - 2x + 5 = 0$ denkleminin çözümleri $1 \pm 2i$ olur. Gerçek kısım 1, tepe noktasının $x$ değeridir ve tepe noktasının yüksekliği $4 = 2^2$'dir.
:::

::: example ex:cx-quadratic
$z^2 - 2z + 5 = 0$ denklemini çözün. Burada $D = 4 - 20 = -16$ ve $\sqrt{16} = 4$ olduğundan şunu buluruz:
$$ z = \frac{2 \pm 4i}{2} = 1 \pm 2i. $$
Kontrol: $(1 + 2i)^2 - 2(1 + 2i) + 5 = (-3 + 4i) - 2 - 4i + 5 = 0$. $2z^2 + 2z + 1 = 0$ için $D = 4 - 8 = -4$ ve $z = \frac{-2 \pm 2i}{4} = -\frac{1}{2} \pm \frac{1}{2}i$ bulunur.
:::

Vieta formülleri de geçerlidir. $z_1$ ve $z_2$, $az^2 + bz + c = 0$ denkleminin çözümleri ise $az^2 + bz + c = a(z - z_1)(z - z_2)$ olur. Buradan $z_1 + z_2 = -\frac{b}{a}$ ve $z_1 z_2 = \frac{c}{a}$ çıkar. $p \pm qi$ eşlenik çifti için toplam $2p$, çarpım ise @prop:cx-conj-rules önermesi gereğince $p^2 + q^2$ olur.

::: example ex:cx-from-roots
Gerçek katsayılı ve bir çözümü $3 + i$ olan bir ikinci dereceden denklem bulun. Öbür çözüm eşlenik olan $3 - i$ olmalıdır. Toplam 6, çarpım $9 + 1 = 10$ olduğundan $z^2 - 6z + 10 = 0$ bulunur.
:::

## Bir karmaşık sayının karekökleri

Yalnızca negatif gerçek sayıların değil, her karmaşık sayının karekökleri vardır. Onları @eq:cx-equal eşitliğiyle buluruz.

::: example ex:cx-sqrt-3-4i
$z^2 = 3 + 4i$ eşitliğini sağlayan bütün $z$ sayılarını bulun. $x$ ve $y$ gerçek sayılar olmak üzere $z = x + yi$ olsun. O zaman $z^2 = (x^2 - y^2) + 2xyi$ olur ve şunlar gerekir:
$$ x^2 - y^2 = 3, \qquad xy = 2. $$
Çözümler, iki eğrinin kesiştiği noktalardır (@fig:cx-sqrt-curves). İkinci denklemden $x \ne 0$ ve $y = \frac{2}{x}$ çıkar. Bunu birincide yerine koyun: $x^2 - \frac{4}{x^2} = 3$, yani $x^4 - 3x^2 - 4 = 0$ ve $(x^2 - 4)(x^2 + 1) = 0$. $x$ gerçek olduğundan $x^2 + 1 > 0$ olur, bu yüzden $x^2 = 4$ olur. O zaman $x = 2$, $y = 1$ ya da $x = -2$, $y = -1$ bulunur. $3 + 4i$ sayısının karekökleri $2 + i$ ve $-2 - i$'dir. Kontrol: $(2 + i)^2 = 4 + 4i + i^2 = 3 + 4i$.
:::

::: figure fig:cx-sqrt-curves {fig=s23-cx-sqrt-curves width=0.5}
$x^2 - y^2 = 3$ ve $xy = 2$ eğrileri $(2, 1)$ ve $(-2, -1)$ olmak üzere iki noktada kesişir. Bu noktalar, $3 + 4i$ sayısının iki karekökü olan $2 + i$ ve $-2 - i$'yi verir.
:::

Aynı yöntem, 0'dan farklı her karmaşık sayının iki karekökünü bulur (@exr:cx-sqrt-general). Bunlarla kök formülü, katsayıları karmaşık olan denklemler için de işe yarar (@exr:cx-complex-coefficients). Bölüm 7, $x$ ve $y$'yi bulmanın daha hızlı bir yolunu verir. Bölüm 11 ise herhangi bir dereceden her polinom denkleminin bir karmaşık çözümü olduğunu gösterir ([[fundamental-theorem-of-algebra>]]).

::: check chk:cx-quadratics
1. $z^2 = -25$ ve $z^2 + 8 = 0$ denklemlerini çözün.
2. $z^2 + 4z + 13 = 0$ denklemini çözün.
3. Gerçek katsayılı ve bir çözümü $2 - 5i$ olan bir ikinci dereceden denklem bulun.
4. $\sqrt{-2} \cdot \sqrt{-8}$ sayısı 4'e eşit midir?
:::
