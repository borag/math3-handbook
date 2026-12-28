---
title: Alıştırmalar
source: content/S17-functions-and-graphs/07-dividing-polynomials/exercises.md
source_hash: "ac6ce92a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pdiv-long-basic {level=1}
Yazılı bölmeyle bölün. Bölümü ve kalanı yazın.

(a) $x^2 + 8x + 15$ polinomunu $x + 3$ ile (b) $x^3 - 3x^2 + 5x - 2$ polinomunu $x - 1$ ile (c) $2x^3 + x^2 - 5$ polinomunu $x - 2$ ile (d) $x^3 + 27$ polinomunu $x + 3$ ile
:::

::: exercise exr:pdiv-synthetic-basic {level=1}
Horner yöntemiyle bölün. Bölümü ve kalanı yazın.

(a) $x^3 - 4x^2 + x + 6$ polinomunu $x - 2$ ile (b) $2x^4 - x^2 + 3$ polinomunu $x + 1$ ile (c) $x^5 - 1$ polinomunu $x - 1$ ile
:::

::: exercise exr:pdiv-check {level=1}
$3x^3 - 2x^2 + x - 5 = (x - 1)\left(3x^2 + x + 2\right) - 3$ eşitliğini çarpma yaparak gösterin. $3x^3 - 2x^2 + x - 5$ polinomunun $x - 1$ ile bölümünde bölüm ve kalan nedir? Neden?
:::

::: exercise exr:pdiv-which-remainder {level=1}
Bu polinomlardan hangileri $x^2 - 4$ ile bir bölmenin kalanı olabilir? Açıklayın.

(a) $7$ (b) $3x - 1$ (c) $x^2$ (d) $0$ (e) $x^3 - x$
:::

::: exercise exr:pdiv-proper-form {level=1}
Bir polinom ile bir basit cebirsel kesrin toplamı olarak yazın.

(a) $\dfrac{x^2 + 3x + 5}{x + 1}$ (b) $\dfrac{2x^2 - x}{x - 3}$ (c) $\dfrac{x^3 + 2}{x^2 + 1}$
:::

::: exercise exr:pdiv-degrees {level=1}
Derecesi 9 ve baş katsayısı 6 olan bir $p$ polinomu, derecesi 4 ve baş katsayısı 3 olan bir $d$ polinomuna bölünüyor.

(a) Bölümün derecesini ve baş katsayısını yazın.

(b) Kalan hangi derecelerde olabilir?

(c) $d$ polinomunun derecesi bunun yerine 10 olsaydı bölüm ve kalan ne olurdu?
:::

::: exercise exr:pdiv-quadratic-divisor {level=2}
Yazılı bölmeyle bölün. Her sonucu çarpma yaparak kontrol edin.

(a) $x^4 + 2x^3 - x + 1$ polinomunu $x^2 + x - 1$ ile (b) $2x^3 + x^2 + 3$ polinomunu $x^2 + x + 1$ ile
:::

::: exercise exr:pdiv-linear-divisor {level=2}
Horner yöntemiyle ve @prop:pdiv-linear-divisor ile bölün.

(a) $4x^3 - 2x^2 + 6x - 1$ polinomunu $2x - 1$ ile (b) $2x^2 - 3x + 4$ polinomunu $2x + 1$ ile
:::

::: exercise exr:pdiv-two-ways {level=2}
$x^3 + 3x^2 + 3x + 5$ polinomunu $x + 1$ ile üç yolla bölün: yazılı bölmeyle, Horner yöntemiyle ve $(x + 1)^3$ açılımını kullanarak. Burada en hızlı yol hangisidir?
:::

::: exercise exr:pdiv-find-k {level=2}
(a) $x^3 + kx^2 - 4x + 12$ polinomunun $x - 2$ polinomuna tam bölünmesi için $k$ sayısını bulun. $k$ harfiyle Horner yöntemini kullanın.

(b) Bu $k$ için polinomu derecesi 1 olan üç çarpanın çarpımı olarak yazın.
:::

::: exercise exr:pdiv-integer-values {level=2}
$\dfrac{n^2 + 2n + 5}{n + 1}$ ifadesinin bir tam sayı olması için bütün $n$ tam sayılarını bulun.
:::

::: exercise exr:pdiv-gcd-compute {level=2}
Öklid algoritmasıyla en büyük ortak böleni bulun.

(a) $x^3 - 1$ ve $x^2 - 1$ (b) $x^4 - 1$ ve $x^3 + 2x^2 + 2x + 1$
:::

::: exercise exr:pdiv-common-root {level=2}
$x^3 - 3x + 2$ ve $x^3 - x^2 - x + 1$ polinomlarının en büyük ortak bölenini ve ortak köklerini bulun.
:::

::: exercise exr:pdiv-close-line {level=2}
(a) Hangi $x > 1$ için $\dfrac{x^2 + 1}{x - 1}$ ile $x + 1$ arasındaki fark $0.01$'den küçüktür?

(b) Hangi $x > -1$ için $\dfrac{2x + 3}{x + 1}$ ifadesinin 2'ye uzaklığı $0.001$'den küçüktür?
:::

::: exercise exr:pdiv-same-remainder {level=3}
$d \ne 0$ olsun. $p$ ve $s$ polinomlarının $d$ ile bölümünden kalanların, ancak ve ancak $p - s$ polinomu $d$ polinomuna tam bölünüyorsa aynı olduğunu ispatlayın.
:::

::: exercise exr:pdiv-high-power {level=3}
$x^{100}$ polinomunun $x^2 - 1$ ile bölümünden kalanı ve $x^{101}$ polinomunun $x^2 - 1$ ile bölümünden kalanı bulun. İpucu: $y^{50} - 1$, $y - 1$ polinomuna tam bölünür.
:::

::: exercise exr:pdiv-find-ab {level=3}
$x^4 + ax^2 + b$ polinomunun $x^2 + x + 1$ polinomuna tam bölünmesi için $a$ ve $b$ sayılarını bulun.
:::

::: exercise exr:pdiv-combination {level=3}
(a) $u(x)\left(x^2 + 1\right) + v(x)\,(x + 1) = 1$ eşitliğini sağlayan $u$ ve $v$ polinomlarını bulun. $x^2 + 1$ polinomunun $x + 1$ ile bölümünü kullanın.

(b) (a) maddesinden yararlanarak $x^2 + 1$ ve $x + 1$ polinomlarının neden ortak kökü olmadığını açıklayın.
:::

::: exercise exr:pdiv-proper-bound {level=3}
(a) Her $x$ sayısı için $\left|\dfrac{x}{x^2 + 1}\right| \le \dfrac{1}{2}$ olduğunu ispatlayın. İpucu: $(|x| - 1)^2 \ge 0$.

(b) $|x| > 100$ için $\left|\dfrac{x}{x^2 + 1}\right| < 0.01$ olduğunu ispatlayın.
:::

::: exercise exr:pdiv-cube-trick {level=4 source=rusczyk2008}
$x^{100} + x^{50} + x^{10} + 1$ polinomunun $x^2 + x + 1$ ile bölümünden kalanı bulun. İpucu: önce $x^3 - 1$ polinomunun $x^2 + x + 1$ polinomuna tam bölündüğünü, sonra her $k \ge 1$ doğal sayısı için $x^{3k} - 1$ polinomunun $x^2 + x + 1$ polinomuna tam bölündüğünü gösterin.
:::

## Konuşalım

1. Arkadaşınız şöyle diyor: “Polinomlarda yazılı bölme, sayılardaki yazılı bölmenin eldesiz hâlidir.” Bu cümleyi destekleyen bir örnek bulun.
2. $x - a$ ile bir bölmenin kalanı neden hep bir sayı çıkar? Önce dereceyle, sonra Horner yöntemiyle açıklayın.
3. Doğal sayılar için bölme teoremini ve polinomlar için bölme teoremini karşılaştırın. Her durumda kalanı “küçük” yapan nedir?
4. Proje: $x - a$ ile Horner yöntemini uygulayan bir hesap tablosu hazırlayın. $x^5 - 1$, $x^6 - 1$ ve $x^{10} - 1$ polinomlarını $x - 1$ ile bölün. Bölümlerde nasıl bir örüntü görüyorsunuz?
