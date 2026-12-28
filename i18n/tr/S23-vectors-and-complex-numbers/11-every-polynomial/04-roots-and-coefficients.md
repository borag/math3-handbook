---
title: Kökler ve katsayılar
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/04-roots-and-coefficients.md
source_hash: "082cfdc9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki ciltlerde ikinci dereceden bir denklemin köklerinin toplamını ve çarpımını gördünüz. @eq:fta-linear-factors ile verilen çarpanlara ayırma, aynı kuralları her derece için verir ve $\mathbb{C}$ üzerinde bu kurallar istisnasız geçerlidir.

## İkinci ve üçüncü dereceden polinomlar

İki çarpanı çarpın:
$$ (z - z_1)(z - z_2) = z^2 - (z_1 + z_2)\,z + z_1 z_2. $$
Buna göre $z^2 + bz + c = (z - z_1)(z - z_2)$ için katsayıları karşılaştırın: $z_1 + z_2 = -b$ ve $z_1 z_2 = c$. @ex:fta-quadratic örneğinde $2 + i$ ve $-i$ köklerinin toplamı $2$, çarpımı $(2 + i)(-i) = 1 - 2i$'dir ve polinom $z^2 - 2z + (1 - 2i)$'dir.

Üç çarpan için bir kez daha çarpın:
$$ (z - z_1)(z - z_2)(z - z_3) = z^3 - (z_1 + z_2 + z_3)\,z^2 + (z_1 z_2 + z_1 z_3 + z_2 z_3)\,z - z_1 z_2 z_3. $$ {#eq:fta-cubic}
Her katsayı, köklerin çarpımlarının bir toplamıdır ve işaretler sırayla değişir.

## Genel kural

::: theorem thm:fta-vieta (Vieta formülleri)
$p(z) = a_n z^n + a_{n - 1} z^{n - 1} + \dots + a_0$ polinomunda $a_n \ne 0$ olsun ve kökleri, her biri katlılığıyla sayılarak, $z_1, \dots, z_n$ olsun. $k = 1, \dots, n$ için $e_k$, indisleri farklı olan $k$ kökün bütün çarpımlarının toplamı olsun. O zaman şu eşitlik geçerlidir:
$$ e_k = (-1)^k\,\frac{a_{n - k}}{a_n}. $$
Özel olarak şu eşitlikler geçerlidir:
$$ z_1 + z_2 + \dots + z_n = -\frac{a_{n - 1}}{a_n}, \qquad z_1 z_2 \cdots z_n = (-1)^n\,\frac{a_0}{a_n}. $$ {#eq:fta-vieta}
:::

::: proof
@cor:fta-linear-factors gereğince $p(z) = a_n (z - z_1) \cdots (z - z_n)$ olur. $n$ parantezin çarpımını açmak için her parantezden ya $z$ ya da $-z_j$ seçin ve bütün seçimlerin sonuçlarını toplayın. Tam $k$ parantezden $-z_j$ alan bir seçim, $(-1)^k$ çarpı $k$ kökün bir çarpımı çarpı $z^{n - k}$ verir. Bu yüzden parantezlerin çarpımında $z^{n - k}$'nın katsayısı $(-1)^k e_k$'dir. $p$ içinde aynı katsayı $a_{n - k}$'dir. Böylece $a_n (-1)^k e_k = a_{n - k}$ olur. $\frac{(-1)^k}{a_n}$ ile çarpın ve $(-1)^{2k} = 1$ eşitliğini kullanın.
:::

::: lean thm:fta-vieta
:::

Köklerin toplamının $n$'ye bölümü köklerin ağırlık merkezidir, yani ortalama noktalarıdır. @eq:fta-vieta gereğince bu nokta $-\frac{a_{n - 1}}{n\,a_n}$'dir ve denklemi çözmeden iki katsayıdan okunabilir (@fig:fta-vieta).

::: figure fig:fta-vieta {fig=s23-fta-vieta width=0.95}
Köklerin ağırlık merkezi (içi boş nokta) $-\frac{a_{n - 1}}{n\,a_n}$'dir. (a) $z^3 - 3z^2 + z - 3$ polinomunun $3$, $i$, $-i$ köklerinin ağırlık merkezi $\frac{3}{3} = 1$'dir. (b) $z^3 - z + 1$ polinomunun köklerinin ağırlık merkezi $0$'dır, çünkü $z^2$'nin katsayısı $0$'dır.
:::

::: example ex:fta-unity-vieta
$n \ge 2$ için @eq:fta-vieta bağıntısını $z^n - 1$ polinomuna uygulayın. Bu polinomun kökleri $n$. dereceden birim köklerdir. $z^{n - 1}$'in katsayısı $0$'dır, bu yüzden köklerin toplamı $0$'dır. Sabit terim $-1$'dir, bu yüzden köklerin çarpımı $(-1)^n \cdot (-1) = (-1)^{n + 1} = (-1)^{n - 1}$'dir. Bunlar Bölüm 10'daki toplam ve çarpımdır ve burada açılar kullanılmadan bulundu.
:::

::: example ex:fta-sum-squares
$z_1, z_2, z_3$, $z^3 - z + 1$ polinomunun kökleri olsun. $z_1^2 + z_2^2 + z_3^2$ değerini hesaplayın.

Kökler basit sayılar değildir ama onlara ihtiyacımız yok. @eq:fta-cubic gereğince $e_1 = z_1 + z_2 + z_3 = 0$ ve $e_2 = z_1 z_2 + z_1 z_3 + z_2 z_3 = -1$'dir. Şimdi şu eşitlik geçerlidir:
$$ (z_1 + z_2 + z_3)^2 = z_1^2 + z_2^2 + z_3^2 + 2\,e_2, $$
bu yüzden $z_1^2 + z_2^2 + z_3^2 = e_1^2 - 2e_2 = 0 + 2 = 2$ bulunur. $-1.3247$ ve $0.6624 \pm 0.5623\,i$ yaklaşık kökleriyle kontrol edin: $1.7549 + 2(0.4387 - 0.3162) = 2.0000$.
:::

::: example ex:fta-build
Gerçek katsayılı, baş katsayısı $1$ olan ve kökleri arasında $2$ ve $1 + i$ bulunan en küçük dereceli polinomu bulun.

@thm:fta-conjugate-roots gereğince $1 - i$ de bir köktür. Üç kökün toplamı $e_1 = 4$, çarpımlarının toplamı $e_2 = 2(1 + i) + 2(1 - i) + (1 + i)(1 - i) = 4 + 2 = 6$ ve çarpımı $e_3 = 2 \cdot 2 = 4$'tür. @eq:fta-cubic gereğince polinom $z^3 - 4z^2 + 6z - 4$'tür.
:::

::: pitfall pit:fta-vieta-signs (İşaretler ve baş katsayı)
@thm:fta-vieta teoremindeki işaretler sırayla değişir ve her formülde $a_n$'ye bölme vardır. $2z^3 + 4z^2 - 6$ için köklerin toplamı $4$ değil, $-\frac{4}{2} = -2$'dir ve çarpım $(-1)^3\,\frac{-6}{2} = 3$'tür. Formüller her kökü katlılığıyla da sayar: $(z - 1)^2(z + 2)$ polinomunun köklerinin toplamı $1 + 1 - 2 = 0$'dır.
:::

::: check chk:fta-vieta
1. $z^4 - 2z^3 + iz + 5$ polinomunun köklerinin toplamını ve çarpımını bulun.
2. Baş katsayısı $1$ olan ve kökleri $1$, $-1$ ve $2i$ olan polinomu bulun.
3. $z^2 + bz + c$ polinomunun kökleri $3 + i$ ve $1 - 2i$'dir. $b$ ve $c$ değerlerini bulun.
:::
