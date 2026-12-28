---
title: Alıştırmalar
source: content/S17-functions-and-graphs/05-composite-functions/exercises.md
source_hash: "724ccdcc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fcomp-values {level=1}
$f(x) = 2x - 1$ ve $g(x) = x^2 + 1$ olsun. Hesaplayın.

(a) $(g \circ f)(3)$ (b) $(f \circ g)(3)$ (c) $(f \circ f)(3)$ (d) $(g \circ g)(1)$ (e) $(f \circ g)(-2)$ (f) $(g \circ f)(0)$
:::

::: exercise exr:fcomp-formulas {level=1}
$f(x) = 3x + 2$ ve $g(x) = x^2 - 1$ olsun. $g \circ f$, $f \circ g$, $f \circ f$ ve $g \circ g$ için formüller bulun. Her formülü açın.
:::

::: exercise exr:fcomp-table {level=1}
$\{1, 2, 3, 4\}$ kümesinde tanımlı $f$ ve $g$ fonksiyonlarının değerleri şöyledir.

| $x$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $f(x)$ | 3 | 1 | 4 | 2 |
| $g(x)$ | 2 | 4 | 3 | 1 |

(a) $g \circ f$, $f \circ g$ ve $f \circ f$ tablolarını yapın.

(b) Her $x$ için $f^4(x)$ değerini bulun.
:::

::: exercise exr:fcomp-graph-read {level=1}
@fig:fcomp-read içindeki grafikleri kullanın. $(f \circ g)(0)$, $(f \circ g)(4)$, $(g \circ f)(2)$, $(f \circ f)(0)$ ve $(g \circ g)(1)$ değerlerini bulun.
:::

::: exercise exr:fcomp-fixed {level=1}
Bütün sabit noktaları bulun.

(a) $f(x) = x^2 - 2x$ (b) $f(x) = 3x - 4$ (c) $f(x) = \frac1x$ (d) $f(x) = x^3$
:::

::: exercise exr:fcomp-iterate-values {level=1}
$f(x) = 3x - 2$ olsun.

(a) $f(2)$, $f^2(2)$ ve $f^3(2)$ değerlerini hesaplayın.

(b) $f^2(x)$ ve $f^3(x)$ için formüller bulun. $f^2(x)$ ile $\big(f(x)\big)^2$ ifadelerini karşılaştırın.
:::

::: exercise exr:fcomp-domain {level=2}
$g \circ f$ ve $f \circ g$ fonksiyonlarını tanım kümesiyle birlikte bulun.

(a) $f(x) = \sqrt x$ ve $g(x) = \frac{1}{x - 4}$

(b) $f(x) = \sqrt{x - 1}$ ve $g(x) = x^2$
:::

::: exercise exr:fcomp-decompose {level=2}
Her fonksiyonu, ne $f$ ne de $g$ birim fonksiyon olacak biçimde $g \circ f$ olarak yazın. (e) için üç makine kullanın.

(a) $(x^2 - 3x)^4$ (b) $\sqrt{5 - 2x}$ (c) $\frac{1}{(x^2 + 1)^3}$ (d) $(x + 1)^2 + 3(x + 1) - 2$ (e) $\sqrt{1 + (x - 2)^2}$
:::

::: exercise exr:fcomp-commute {level=2}
(a) $f(x) = 2x + 1$ ile yer değiştiren bütün $g(x) = cx + d$ doğrusal fonksiyonlarını bulun.

(b) Her birinin $-1$ sabit noktasına sahip olduğunu gösterin. Bunu @thm:fcomp-linear-iterate ile açıklayın.
:::

::: exercise exr:fcomp-range {level=2}
Görüntü kümesini bulun.

(a) $\sqrt{x^2 + 9}$ (b) $\frac{1}{x^2 + 4}$ (c) $x^4 - 4x^2 + 1$ (d) $x^4 + 4x^2 + 1$
:::

::: exercise exr:fcomp-solve {level=2}
Çözün.

(a) $(x^2 + x)^2 - 8(x^2 + x) + 12 = 0$ (b) $x^4 - 7x^2 - 18 = 0$ (c) $x - 5\sqrt x + 6 = 0$
:::

::: exercise exr:fcomp-parity {level=2}
(a) $f$ tek, $g$ çift olsun ve ikisinin de tanım kümesi $\mathbb{R}$ olsun. $g \circ f$ fonksiyonunun çift olduğunu ispatlayın.

(b) (a) maddesini $f(x) = x^3$ ve $g(x) = |x| - 1$ ile kontrol edin.

(c) $f(x) = x^3$ ve $g(x) = x + 1$ olsun. $g \circ f$ çift mi, tek mi, yoksa hiçbiri mi?
:::

::: exercise exr:fcomp-linear-iterate {level=2}
$f(x) = \frac x3 + 4$ olsun.

(a) $f$ fonksiyonunun sabit noktasını bulun.

(b) $f^n(0)$ için bir formül bulun.

(c) $|f^n(0) - 6| < 0.01$ olacak en küçük $n$ değerini bulun.
:::

::: exercise exr:fcomp-tank {level=2}
Bir bahçe havuzunda 300 litre su var. Her hafta suyun $\%10$'u buharlaşıyor, sonra havuza 50 litre yağmur suyu doluyor.

(a) Bir haftanın başındaki miktarı sonraki haftanın başındaki miktara götüren $f$ makinesini yazın. Sabit noktasını bulun.

(b) $n$ hafta sonraki miktar için bir formül bulun ve $n = 4$ için hesaplayın.

(c) Havuzdaki su kaç hafta sonra ilk kez 450 litreden fazla olur?
:::

::: exercise exr:fcomp-inner {level=3}
$g(x) = 2x + 3$ olsun.

(a) Her $x$ için $g(f(x)) = 4x^2 + 1$ olacak biçimde $f$ bulun.

(b) Her $x$ için $f(g(x)) = 4x^2 + 12x + 10$ olacak biçimde $f$ bulun.

(c) Tanım kümesi $[0, \infty)$ olan ve her gerçek $x$ için $f(x^2) = x$ olan bir $f$ fonksiyonu var mıdır?
:::

::: exercise exr:fcomp-involution {level=3}
(a) $x \ne 1$ için $f(x) = \frac{x + 1}{x - 1}$ olsun. Her $x \ne 1$ için $f(f(x)) = x$ olduğunu gösterin.

(b) $f \circ f = \mathrm{id}$ olan bütün $f(x) = ax + b$ doğrusal fonksiyonlarını bulun.
:::

::: exercise exr:fcomp-cycle {level=3}
$f(x) = x^2 - 2$ olsun.

(a) $f$ fonksiyonunun sabit noktalarını bulun.

(b) $f(f(x)) - x = (x^2 - x - 2)(x^2 + x - 1)$ olduğunu gösterin.

(c) $f(f(x)) = x$ ve $f(x) \ne x$ koşullarını sağlayan iki $x$ sayısını bulun. $f$ fonksiyonunun her birini diğerine götürdüğünü gösterin.
:::

::: exercise exr:fcomp-heron {level=3}
$x > 0$ için $f(x) = \frac12\left(x + \frac2x\right)$ olsun.

(a) $f(x) - \sqrt 2 = \frac{(x - \sqrt 2)^2}{2x}$ olduğunu gösterin.

(b) Her $x > 0$ için $f(x) \ge \sqrt 2$ olduğunu gösterin.

(c) $x_1 = 1.5$ ve $x_{n + 1} = f(x_n)$ olsun. $0 \le x_3 - \sqrt 2 < 0.00001$ olduğunu gösterin.
:::

::: exercise exr:fcomp-nested-abs {level=3}
(a) $y = |x| - 1$, $y = \big||x| - 1\big|$, $y = \big||x| - 1\big| - 1$ ve $y = \Big|\big||x| - 1\big| - 1\Big|$ grafiklerini art arda çizin.

(b) $\Big|\big||x| - 1\big| - 1\Big| = \frac12$ denklemini çözün.
:::

::: exercise exr:fcomp-dedekind {level=4 source=miller2026fn}
Richard Dedekind 1888'de bir fonksiyonu bir kümenin bir kümeye dönüşümü olarak tanımladı ve dönüşümlerin bileşkesini ve birebir dönüşümleri ortaya koydu. Farklı girdiler farklı çıktılar veriyorsa dönüşüme birebir denir. $S$, $N$ elemanlı sonlu bir küme ve $f$, $S$ kümesinden $S$ kümesine bir fonksiyon olsun.

(a) $x$, $S$ kümesinde olsun. $x, f(x), f^2(x), \dots, f^N(x)$ listesinde bir tekrar olduğunu gösterin: $0 \le i < j \le N$ olan bazı $i$ ve $j$ için $f^i(x) = f^j(x)$.

(b) $f$ birebir olsun. Bir $k \ge 1$ için $f^k(x) = x$ olduğunu gösterin.

(c) $f$ birebir olsun. $S$ üzerinde $f^m = \mathrm{id}$ olan bir $m \ge 1$ bulunduğunu gösterin.

(d) $\{1, 2, 3\}$ kümesinden kendisine, hiçbir $k \ge 1$ için $f^k$ yinelemesi birim fonksiyon olmayan bir fonksiyon örneği verin.
:::

## Konuşalım

1. Günlük hayatta art arda dizilmiş makineler bulun: bir yemek tarifi, iki otobüsle yapılan bir yolculuk ya da bir hesap makinesinin tuşları. Örneklerinizde adımların sırası önemli mi?
2. $g \circ f$ fonksiyonunun tanım kümesi neden hem $f$'ye hem $g$'ye bağlıdır, ama $f$'nin tanım kümesi $g$'ye bağlı değildir?
3. Aynı fonksiyon birkaç farklı biçimde makinelere ayrılabilir. İşe yarayan bir ayırmayı nasıl seçersiniz?
4. Depo örneğinde su miktarı 20 litreye yaklaşır. Zamanla sabit bir değere yaklaşan başka hangi nicelikleri biliyorsunuz? Ne kadar hızlı oturacağını ne belirler?
