---
title: Karekökler ve birebir dönüşümlerin limitleri
source: content/N5-complex-analysis/10-riemann-mapping/03-rmt-roots.md
source_hash: "c396e8e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dönüşüm teoreminin ispatı, Montel teoremi dışında iki araç daha kullanır. Birincisi, sıfırı olmayan bir fonksiyonun kareköküdür; bu kök, birebir bir dönüşümü, görüntüsü bir diskle kesişmeyen bir dönüşüme çevirir. İkincisi, birim diske giden birebir dönüşümlerin limitlerini denetler.

## Karekökler

::: proposition prop:rmt-square-root (Birebir dönüşümlerin karekökleri)
$U$ basit bağlantılı bir bölge olsun ve $f$, $U$ üzerinde sıfırı olmayan holomorf bir fonksiyon olsun. O zaman $U$ üzerinde $h^2 = f$ olan holomorf bir $h$ vardır. $f$ birebir ise $h$ de birebir olur ve $h(U)$ ile $-h(U)$ kümeleri kesişmez.
:::

::: proof
$h$ kökü, $m = 2$ ile @cor:cint-log-simply-connected sayesinde vardır. $f$ birebir olsun. $h(z_1) = h(z_2)$ ya da $h(z_1) = -h(z_2)$ ise $f(z_1) = h(z_1)^2 = h(z_2)^2 = f(z_2)$ olur, dolayısıyla $z_1 = z_2$ bulunur. İkinci durumda bu, $h(z_1) = -h(z_1)$ sonucunu verir. Buradan $h(z_1) = 0$ ve $f(z_1) = 0$ çıkar, ama bu varsayımla dışlanmıştır. Demek ki $h$ birebirdir ve $h$'nin hiçbir değeri başka bir değerinin eksilisi değildir.
:::

::: lean prop:rmt-square-root
:::

İşe yarayan, ikinci iddiadır. $h(U)$ kümesi, açık dönüşüm teoremi (@thm:argp-open-mapping) gereğince açıktır. Bu yüzden her $a \in U$ için $D(h(a), \rho)$ diskini içerir. O zaman $-h(U)$ kümesi $D(-h(a), \rho)$ diskini içerir ve $h(U)$ bu diskle kesişmez. @fig:rmt-square-root içindeki resim, C harfi biçimindeki bir bölge için durumu gösteriyor.

::: figure fig:rmt-square-root {fig=n5-rmt-square-root width=1}
(a) $0$'ı içermeyen $U = \{ \frac12 < |z| < 2 , \ |\arg z| < \frac{5\pi}{6} \}$ bölgesi ve $b = 1$ noktası. (b) $U$'nun esas karekök altındaki görüntüsü $V$ ve $-V$. Bunlar kesişmez, bu yüzden $V$, $-1$ merkezli ve yarıçapı $\rho = 1 - \frac{1}{\sqrt 2}$ olan, kesikli çizilmiş diskle kesişmez.
:::

## Birebir dönüşümlerin limitleri

$U$ bir bölge ve $a \in U$ bir nokta olsun. Şunu tanımlayalım:
$$ \mathcal{S}_a = \{ g \in H(U) : g \text{ birebir}, \ g(U) \subseteq \mathbb{D}, \ g(a) = 0 \} . $$ {#eq:rmt-family}
Dönüşüm teoreminin ispatı, dönüşümünü bu ailede arar. Üyeleri $1$ ile sınırlı olduğu için aile, Montel teoremi gereğince normaldir. Sıradaki teorem bu ailenin limitlerini bulur.

::: theorem thm:rmt-injective-limit (Ailedeki limitler) {lean="none: rests on cor:argp-univalent-limits"}
$U$ bir bölge, $a \in U$ olsun ve $g_n \in \mathcal{S}_a$ dizisi $g$'ye yerel düzgün yakınsasın. O zaman ya $g \in \mathcal{S}_a$ ya da $g$ sabit $0$ fonksiyonudur. Dolayısıyla $\mathcal{S}_a$'nın $H(U)$ içindeki kapanışı $\mathcal{S}_a \cup \{ 0 \}$ kümesidir.
:::

::: proof
$g$ limiti holomorftur, $g(a) = \lim g_n(a) = 0$ ve $U$ üzerinde $|g| \le 1$ sağlar. Hurwitz teoreminden gelen @cor:argp-univalent-limits gereğince $g$ ya birebirdir ya da sabittir. Sabitse, sabit $g(a) = 0$ fonksiyonudur. Birebirse sabit değildir, bu yüzden maksimum modül ilkesi (@thm:cif-maximum-modulus) gereğince $|g|$ fonksiyonunun $U$ içinde en büyük değeri yoktur. $|g(z)| = 1$ olan bir nokta böyle bir değer verirdi. Dolayısıyla $U$ üzerinde $|g| < 1$ olur ve $g \in \mathcal{S}_a$ bulunur.
:::

Sabit $0$ fonksiyonu gerçek bir olasılıktır: $U = \mathbb{D}$ için $g_n(z) = z/n$ fonksiyonu $\mathcal{S}_0$ içindedir ve $g_n \to 0$ olur. İspat, limiti $0$'dan uzak tutmak için $a$ noktasındaki türevi kullanacaktır. Her $n$ için $|g_n'(a)| \ge c > 0$ ise Weierstrass teoremi gereğince $|g'(a)| \ge c$ olur. Bu yüzden $g$ sabit değildir ve $g \in \mathcal{S}_a$ bulunur.

::: check chk:rmt-roots
$U = \mathbb{C} \setminus (-\infty, 0]$ ve $f(z) = z$ olsun. $f$'nin $U$ üzerinde bir $h$ karekökünü verin, $h(U)$ ve $-h(U)$ kümelerini betimleyin ve $h(U)$ ile kesişmeyen, $-1$ merkezli en büyük diski bulun.
:::
