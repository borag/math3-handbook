---
title: Birim köklerin toplamları ve çarpımları
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/03-sums-and-products.md
source_hash: "8fcd11be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş tane beşinci dereceden birim kökü $0$'dan çıkan oklar olarak çizin ve onları vektörler gibi uç uca ekleyin. Yürüyüş başladığı yerde biter (@fig:unity-sum-zero). Yani beş sayının toplamı $0$'dır. Aynısı her $n \ge 2$ için doğrudur.

::: figure fig:unity-sum-zero {fig=s23-unity-sum-zero width=0.75}
(a) Beşinci dereceden birim kökler, $0$'dan çıkan oklar olarak. (b) Aynı oklar uç uca. Her ok, kendinden öncekinin $72^\circ$ döndürülmüşüdür, yol düzgün bir beşgendir ve $0$'da kapanır.
:::

::: theorem thm:uni-sum-zero (Birim kökler toplamda sıfır eder)
$n \ge 2$ olsun ve $\omega$ sayısı @eq:uni-omega eşitliğindeki gibi olsun. O zaman şu eşitlik geçerlidir:
$$ 1 + \omega + \omega^2 + \dots + \omega^{n - 1} = 0. $$ {#eq:uni-sum-zero}
:::

::: proof
Bu toplam $S$ olsun. Onu $\omega$ ile çarpalım:
$$ \omega S = \omega + \omega^2 + \dots + \omega^{n - 1} + \omega^n = \omega + \omega^2 + \dots + \omega^{n - 1} + 1 = S, $$
çünkü $\omega^n = 1$. Demek ki $(\omega - 1)\,S = 0$. $\omega$'nın açısı $\frac{2\pi}{n}$'dir ve $n \ge 2$ için bu açı $0$'dan büyük ve $2\pi$'den küçüktür. Bu yüzden $\omega \ne 1$. İki karmaşık sayının çarpımı yalnızca biri $0$ ise $0$ olur, çünkü $|uv| = |u|\,|v|$. Böylece $S = 0$.
:::

::: lean thm:uni-sum-zero
:::

İspatın bir resmi vardır. $\omega$ ile çarpma, kökler kümesinin tamamını kendi üzerine döndürür, dolayısıyla $S$ toplamını da kendi üzerine döndürür. $0$ etrafında, açısı $0$'dan büyük ve $2\pi$'den küçük olan bir dönme, $0$ dışındaki her noktayı yerinden oynatır. Yani $S = 0$.

@eq:uni-sum-zero eşitliğinin gerçek ve sanal kısımları, kosinüslerin ve sinüslerin iki toplamını verir:
$$ \sum_{k = 0}^{n - 1} \cos\frac{2\pi k}{n} = 0, \qquad \sum_{k = 0}^{n - 1} \sin\frac{2\pi k}{n} = 0 \qquad (n \ge 2). $$
$n = 3$ için birincisi $1 - \frac{1}{2} - \frac{1}{2} = 0$ olur.

Aynı ispat, $\omega$'nın sabit adımlı kuvvetlerinin toplamları için de işler.

::: proposition prop:uni-power-sums (Kuvvetlerin toplamları)
$n \ge 1$ olsun ve $m$ bir tam sayı olsun. O zaman şu eşitlik geçerlidir; $n \mid m$, “$n$, $m$'yi böler” demektir:
$$ 1 + \omega^m + \omega^{2m} + \dots + \omega^{(n - 1)m} = \begin{cases} n & \text{eğer } n \text{ | } m, \\ 0 & \text{aksi hâlde.} \end{cases} $$
:::

::: proof
$\zeta = \omega^m$ diyelim. $n$, $m$'yi bölüyorsa @prop:uni-powers gereğince $\zeta = 1$ olur ve $n$ terimin her biri $1$'dir. Aksi hâlde $\zeta \ne 1$ ve $\zeta^n = (\omega^n)^m = 1$ olur. @thm:uni-sum-zero teoreminin ispatındaki gibi, $S$ toplamı $\zeta S = S$ eşitliğini sağlar, bu yüzden $S = 0$.
:::

::: lean prop:uni-power-sums
:::

::: example ex:uni-cos72
$\cos 72^\circ$ değerinin tam değerini hesaplayın.

$n = 5$ alın, yani $\omega = \cos 72^\circ + i\sin 72^\circ$ olsun. Her kökü eşleniğiyle eşleştirin ($\overline{\omega} = \omega^4$ ve $\overline{\omega^2} = \omega^3$) ve şunları tanımlayın:
$$ a = \omega + \omega^4 = 2\cos 72^\circ, \qquad b = \omega^2 + \omega^3 = 2\cos 144^\circ. $$
@thm:uni-sum-zero gereğince $1 + a + b = 0$, yani $a + b = -1$. Çarpımı açın ve $\omega^5 = 1$ eşitliğini kullanın:
$$ ab = \omega^3 + \omega^4 + \omega^6 + \omega^7 = \omega^3 + \omega^4 + \omega + \omega^2 = -1. $$
Böylece $a$ ve $b$, $t^2 + t - 1 = 0$ denkleminin iki köküdür, bunlar da $\frac{-1 \pm \sqrt{5}}{2}$'dir. $72^\circ < 90^\circ$ olduğu için $a > 0$'dır (@fig:unity-cos72). Dolayısıyla $a = \frac{\sqrt{5} - 1}{2}$ olur ve şunu buluruz:
$$ \cos 72^\circ = \frac{\sqrt{5} - 1}{4} \approx 0.309. $$ {#eq:uni-cos72}
:::

::: figure fig:unity-cos72 {fig=s23-unity-cos72 width=0.55}
Eşlenik beşinci dereceden birim köklerin $a = \omega + \omega^4$ ve $b = \omega^2 + \omega^3$ toplamları gerçek eksen üzerindedir. $a + b = -1$ ve $ab = -1$ olduğundan bunlar $t^2 + t - 1 = 0$ denkleminin kökleridir, yani $a \approx 0.618$ ve $b \approx -1.618$.
:::

## Köklerin çarpımı

::: proposition prop:uni-product (n. dereceden birim köklerin çarpımı)
$n \ge 1$ olsun. $n$ farklı $n$. dereceden birim kökün çarpımı $(-1)^{n - 1}$'dir.
:::

::: proof
@thm:uni-roots-of-unity gereğince çarpım $\omega^0\,\omega^1 \cdots \omega^{n - 1} = \omega^{0 + 1 + \dots + (n - 1)} = \omega^{n(n - 1)/2}$ olur. $n$ tek sayı ise $\frac{n - 1}{2}$ bir doğal sayıdır ve $\omega^{n(n - 1)/2} = (\omega^n)^{(n - 1)/2} = 1 = (-1)^{n - 1}$ olur. $n$ çift ise $\omega^{n/2} = \cos\pi + i\sin\pi = -1$ ve $\omega^{n(n - 1)/2} = (\omega^{n/2})^{n - 1} = (-1)^{n - 1}$ olur.
:::

::: lean prop:uni-product
:::

$n = 4$ için: $1 \cdot i \cdot (-1) \cdot (-i) = i^2 = -1 = (-1)^3$. İkinci bir ispat, gerçek olmayan her $z$ kökünü eşleniğiyle eşleştirir: $z\,\overline{z} = |z|^2 = 1$. Geriye gerçek köklerin çarpımı kalır: $n$ tek için $1$, $n$ çift için $1 \cdot (-1) = -1$.

## İlkel birim kökler

Dördüncü dereceden birim kökler $1, i, -1, -i$'dir. $i$'nin kuvvetleri $i, -1, -i, 1$'dir: dördü de. $-1$'in kuvvetleri ise yalnızca $-1$ ve $1$'dir. Demek ki bazı birim kökler, diğerlerinin hepsini kuvvet olarak verir, bazıları vermez.

::: definition def:uni-primitive (İlkel birim kök)
$n \ge 1$ olsun ve $\zeta$ bir $n$. dereceden birim kök olsun. $m = 1, 2, \dots, n - 1$ için $\zeta^m \ne 1$ ise $\zeta$'ya **ilkel** denir. Yani $n$, $\zeta^n = 1$ eşitliğini sağlayan en küçük pozitif tam sayıdır.
:::

::: lean def:uni-primitive
:::

$i$ sayısı ilkel bir dördüncü dereceden birim köktür, $-1$ ise değildir, çünkü $(-1)^2 = 1$. @eq:uni-omega eşitliğindeki $\omega$ sayısı ilkel bir $n$. dereceden birim köktür, çünkü $\omega, \omega^2, \dots, \omega^{n - 1}$ kuvvetlerinin açıları $\frac{2\pi}{n}, \dots, \frac{2\pi(n - 1)}{n}$'dir ve hiçbiri $1$ değildir.

::: proposition prop:uni-primitive (İlkel kökler)
$n \ge 1$ olsun.

1. $\zeta$ ilkel bir $n$. dereceden birim kök ise $1, \zeta, \zeta^2, \dots, \zeta^{n - 1}$ sayıları, her biri bir kez olmak üzere, bütün $n$. dereceden birim köklerdir.
2. $0 \le k \le n - 1$ için $\omega^k$ kökü, ancak ve ancak $k$ ile $n$'nin $1$'den büyük bir ortak böleni yoksa ilkeldir.
:::

::: proof
1. Her $\zeta^j$ kuvveti bir $n$. dereceden birim köktür, çünkü $(\zeta^j)^n = (\zeta^n)^j = 1$. $0 \le j < l \le n - 1$ olmak üzere $\zeta^j = \zeta^l$ olduğunu varsayın. O zaman $0 < l - j < n$ için $\zeta^{l - j} = 1$ olur ve bu ilkel bir kök için mümkün değildir. Demek ki $n$ kuvvet birbirinden farklıdır. Yalnızca $n$ tane birim kök vardır (@thm:uni-roots-of-unity), bu yüzden kuvvetler köklerin hepsidir.

2. @prop:uni-powers gereğince $(\omega^k)^m = \omega^{km}$, ancak ve ancak $n$, $km$'yi bölüyorsa $1$'dir. $d$, $k$ ile $n$'nin en büyük ortak böleni olsun. $d > 1$ ise $m = \frac{n}{d}$ alın. O zaman $1 \le m < n$ ve $km = \frac{k}{d}\,n$ sayısı $n$'nin katıdır, dolayısıyla $\omega^k$ ilkel değildir. $d = 1$ ve $n$, $km$'yi bölüyorsa $n$, $m$'yi böler. Bu, doğal sayıların aritmetiğinden bir bilgidir: bir çarpımı bölen ve çarpanlardan biriyle ortak böleni olmayan bir sayı, öbür çarpanı böler. Böylece $(\omega^k)^m = 1$ eşitliğini sağlayan en küçük $m \ge 1$ sayısı $m = n$ olur ve $\omega^k$ ilkeldir. @fig:unity-primitive içindeki resim, $n = 12$ için iki durumu da gösteriyor.
:::

::: lean prop:uni-primitive
:::

::: figure fig:unity-primitive {fig=s23-unity-primitive width=1.0}
On ikinci dereceden birim kökler. (a) İlkel olanlar $\omega$, $\omega^5$, $\omega^7$ ve $\omega^{11}$'dir, çünkü $1$, $5$, $7$ ve $11$ sayılarının $12$ ile ortak böleni yoktur. (b) $\omega^5$'in kuvvetleri on iki noktanın hepsine uğrar. (c) $\omega^4$'ün kuvvetleri yalnızca üçüne uğrar, çünkü $(\omega^4)^3 = 1$.
:::

@fig:unity-primitive içindeki (c) resminde $\omega^4$ bir on ikinci dereceden birim köktür, ama aynı zamanda ilkel bir üçüncü dereceden birim köktür. Her $n$. dereceden birim kök, tek bir $d$ sayısı için ilkel bir $d$. dereceden birim köktür ve $d$, $n$'yi böler (@exr:uni-order-divides).

::: check chk:uni-sums
1. $1 + i + i^2 + \dots + i^{99}$ toplamını hesaplayın.
2. İlkel sekizinci dereceden birim kökleri $a + bi$ biçiminde yazın.
3. Üç tane üçüncü dereceden birim kökün çarpımını iki yolla hesaplayın.
:::
