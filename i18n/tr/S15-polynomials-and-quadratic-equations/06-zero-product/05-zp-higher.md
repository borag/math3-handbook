---
title: Yüksek dereceli denklemler ve köklerden denklem kurmak
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/05-zp-higher.md
source_hash: "15f026ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sıfır çarpım özelliği çarpanların derecesine bakmaz. Derecesi 3 ya da 4 olan bir polinomu, derecesi 1 ya da 2 olan çarpanların çarpımı olarak yazabilirsek, Kısım 2'deki yöntem “polinom $= 0$” denklemini çözer. Bu kısmın ikinci yarısında yöntemi tersine çeviririz: köklerden başlar ve denklemi kurarız.

## Üçüncü ve dördüncü dereceden denklemler

::: example ex:zp-cubic
$x^3 - 4x = 0$ denklemini çözün.

Ortak çarpan $x$'tir ve geriye kalan iki kare farkıdır:
$$ x^3 - 4x = x(x^2 - 4) = x(x - 2)(x + 2). $$
@cor:zp-three-factors gereği $x = 0$ ya da $x - 2 = 0$ ya da $x + 2 = 0$ olur. Demek ki kökler $-2$, 0 ve 2'dir. @fig:zp-cubic içinde bu kökler, grafiğin $x$ ekseniyle buluştuğu üç nokta olarak görünür.

Başta $x$'e bölen bir öğrenci $x^2 = 4$ bulur ve 0 kökünü kaybeder. Bu, @pit:zp-divide içindeki hatadır.
:::

::: figure fig:zp-cubic {fig=s15-zp-cubic width=0.5}
$y = x^3 - 4x$ grafiği, $x$ ekseniyle $-2$, 0 ve 2 olan üç kökte buluşur.
:::

::: example ex:zp-grouping
$x^3 - 2x^2 - 9x + 18 = 0$ denklemini çözün.

Dört terimin hepsinde ortak çarpan yoktur. Bu yüzden Bölüm 5'teki gibi terimleri ikişer ikişer gruplandırırız:
$$ x^3 - 2x^2 - 9x + 18 = x^2(x - 2) - 9(x - 2) = (x^2 - 9)(x - 2) = (x - 3)(x + 3)(x - 2). $$
Kökler 3, $-3$ ve 2'dir. $x = 2$ için kontrol edin: $8 - 8 - 18 + 18 = 0$.
:::

::: example ex:zp-quartic
$x^4 - 5x^2 + 4 = 0$ denklemini çözün.

Polinomda yalnızca $x$'in çift kuvvetleri vardır. $x^2$'yi tek bir bilinmeyen $u$ olarak düşünün: $u^2 - 5u + 4 = (u - 1)(u - 4)$ olur. Böylece
$$ x^4 - 5x^2 + 4 = (x^2 - 1)(x^2 - 4) = (x - 1)(x + 1)(x - 2)(x + 2). $$
Dört çarpanın çarpımı, ancak ve ancak çarpanlardan biri 0 ise 0'dır. (Üçüncü çarpan olarak $(x - 2)(x + 2)$ ile @cor:zp-three-factors kullanın, sonra @thm:zp-zero-product özelliğini yeniden uygulayın.) Demek ki kökler $-2$, $-1$, 1 ve 2'dir. Bölüm 8 bu türden denklemlere geri döner.
:::

Derecesi 3 olan bir polinom, her zaman Bölüm 5'teki araçlarla çarpanlarına ayrılamaz. Çarpanlara ayırma işe yaradığında sıfır çarpım özelliği işi bitirir. İşe yaramadığında başka yöntemler gerekir ve S17 bunları verir.

## Köklerden denkleme

Şimdi soruyu tersine çevirelim. Kökleri 2 ve $-5$ olan ikinci dereceden denklem hangisidir? Sıfır çarpım özelliği hemen bir tane verir:
$$ (x - 2)(x + 5) = 0. $$
Bu denklemin kökleri tam olarak 2 ve $-5$'tir. Standart biçimi bulmak için çarpımı açın: $x^2 + 3x - 10 = 0$. $a \ne 0$ olmak üzere her $a(x - 2)(x + 5) = 0$ denkleminin kökleri aynıdır, örneğin $2x^2 + 6x - 20 = 0$. @fig:zp-given-roots, kökleri 1 ve 4 olan bu türden üç grafik gösterir.

::: proposition prop:zp-given-roots (Kökleri verilen denklem)
$r$, $s$ ve $a$ birer gerçek sayı olsun ve $a \ne 0$ olsun. Aşağıdaki
$$ a(x - r)(x - s) = 0 $$
denkleminin kökleri tam olarak $r$ ve $s$ sayılarıdır. Bu denklem ikinci derecedendir ve standart biçimi şöyledir:
$$ ax^2 - a(r + s)x + ars = 0. $$
:::

::: proof
Önce kökleri buluruz. $a \ne 0$ olduğundan, üç çarpanı $a$, $x - r$ ve $x - s$ olan @cor:zp-three-factors şunu verir: çarpım ancak ve ancak $x - r = 0$ ya da $x - s = 0$ ise, yani ancak ve ancak $x = r$ ya da $x = s$ ise 0'dır.

Sonra çarpımı açarız:

| Adım | Gerekçe |
|---|---|
| $(x - r)(x - s) = x^2 - sx - rx + rs$ | dağılma özelliği, dört çarpım |
| $= x^2 - (r + s)x + rs$ | $x$'li terimleri toplayın |
| $a(x - r)(x - s) = ax^2 - a(r + s)x + ars$ | her terimi $a$ ile çarpın |

$x^2$'nin katsayısı $a \ne 0$ olduğundan denklem ikinci derecedendir.
:::

::: figure fig:zp-given-roots {fig=s15-zp-given-roots width=0.5}
$a = 1$ (düz çizgi), $a = \frac{1}{2}$ (kesik çizgi) ve $a = -1$ (açık renk) için $y = a(x - 1)(x - 4)$ grafikleri. Hepsi $x$ ekseniyle aynı iki kökte, 1 ve 4'te buluşur.
:::

::: example ex:zp-from-roots
(a) Kökleri $\frac{1}{2}$ ve $-3$ olan, tam sayı katsayılı bir ikinci dereceden denklem bulun.

@prop:zp-given-roots gereği $(x - \frac{1}{2})(x + 3) = 0$ denkleminin kökleri bunlardır. Kesirden kurtulmak için $a = 2$ alın: $2(x - \frac{1}{2})(x + 3) = (2x - 1)(x + 3) = 2x^2 + 5x - 3$. Demek ki $2x^2 + 5x - 3 = 0$ denklemi işe yarar. Bu, @ex:zp-factor-2 içindeki denklemdir.

(b) Tek kökü 7 olan bir ikinci dereceden denklem bulun.

$r = s = 7$ alın: $(x - 7)^2 = 0$ denkleminin, yani $x^2 - 14x + 49 = 0$ denkleminin tek kökü 7'dir.
:::

@prop:zp-given-roots içindeki standart biçim bir örüntü gösterir. $a = 1$ olduğunda $x$'in katsayısı köklerin toplamının ters işaretlisidir ve sabit terim köklerin çarpımıdır. Yukarıdaki örnekte $-(2 + (-5)) = 3$ ve $2 \cdot (-5) = -10$ olur. Bölüm 11, bu örüntüyü her ikinci dereceden denklem için inceler (@thm:vieta-factor).

Önerme ayrıca, kökleri verilen bir denklemin tek olmadığını da gösterir: sıfırdan farklı her $a$ bir denklem verir. @fig:zp-given-roots içinde eğriler farklıdır ama $x$ ekseniyle aynı iki noktada buluşur. S17'de aynı fikir, herhangi bir $n$ derecesi için verilen $n$ kökten polinomlar kurar ve böyle bir polinomun en çok $n$ kökü olduğunu gösterir.

::: pitfall pit:zp-sign-of-root (Çarpandaki işaret)
$r$ kökü, eksi işaretli $x - r$ çarpanını verir. Yani $-5$ kökü $x - (-5) = x + 5$ çarpanını verir, $x - 5$ değil. Kökü çarpanda yerine koyarak kontrol edin: sonuç 0 olmalıdır.
:::

::: check chk:zp-higher
1. $2x^3 - 18x = 0$ denklemini çözün.
2. $x^3 + x^2 - 4x - 4 = 0$ denklemini çözün.
3. Kökleri 3 ve $-4$ olan, standart biçimde bir ikinci dereceden denklem bulun.
4. Kökleri $\frac{2}{3}$ ve 1 olan, tam sayı katsayılı bir ikinci dereceden denklem bulun.
:::
