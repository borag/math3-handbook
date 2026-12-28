---
title: Alıştırmalar
source: content/S23-vectors-and-complex-numbers/09-de-moivre/exercises.md
source_hash: "01cfcbd1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:moivre-powers-basic {level=1}
@thm:moivre-formula ile hesaplayın ve sonucu $a + bi$ biçiminde yazın.

(a) $\left(\cos\frac{\pi}{8} + i\sin\frac{\pi}{8}\right)^4$ (b) $(1 + \sqrt{3}\,i)^6$ (c) $(-2 + 2i)^4$
:::

::: exercise exr:moivre-negative-powers {level=1}
$a + bi$ biçiminde hesaplayın.

(a) $(1 + i)^{-6}$ (b) $\left(\cos\frac{\pi}{9} + i\sin\frac{\pi}{9}\right)^{-3}$
:::

::: exercise exr:moivre-exp-convert {level=1}
\(a) ile (d) arasındaki sayıları esas argümanla üstel biçimde yazın, (e) ve (f) sayılarını $a + bi$ biçiminde yazın.

(a) $5$ (b) $-4$ (c) $3i$ (d) $\sqrt{3} - i$ (e) $2e^{-i\pi/3}$ (f) $\sqrt{2}\,e^{3\pi i/4}$
:::

::: exercise exr:moivre-exp-compute {level=1}
Üstel biçimde hesaplayın, sonra $a + bi$ biçiminde yazın.

(a) $3e^{i\pi/4} \cdot 2e^{i\pi/12}$ (b) $\dfrac{8e^{i\pi/2}}{2e^{i\pi/6}}$ (c) $\left(2e^{i\pi/6}\right)^3$
:::

::: exercise exr:moivre-sin3-check {level=1}
@eq:moivre-cos3 ve @eq:moivre-sin3 eşitliklerini $\theta = \pi/3$ ve $\theta = \pi/2$ için kontrol edin.
:::

::: exercise exr:moivre-real-power {level=2}
(a) Hangi pozitif $n$ tam sayıları için $(1 + \sqrt{3}\,i)^n$ bir gerçek sayıdır? Hangileri için pozitif bir gerçek sayıdır?

(b) Hangi pozitif $n$ tam sayıları için $(1 + i)^n$, $b \ne 0$ olmak üzere $bi$ biçiminde bir saf sanal sayıdır?
:::

::: exercise exr:moivre-cos5 {level=2}
@prop:moivre-triple önermesindeki yöntemi kullanarak $\cos 5\theta = 16\cos^5\theta - 20\cos^3\theta + 5\cos\theta$ eşitliğini ispatlayın.
:::

::: exercise exr:moivre-tan3 {level=2}
$t = \tan\theta$ olsun ve $\cos\theta \ne 0$, $\cos 3\theta \ne 0$ olsun. Şunu ispatlayın:
$$ \tan 3\theta = \frac{3t - t^3}{1 - 3t^2}. $$
Formülü kullanarak $\tan\theta = \frac{1}{2}$ iken $\tan 3\theta$ değerini bulun.
:::

::: exercise exr:moivre-sin-power {level=2}
@ex:moivre-cos-cubed örneğindeki yöntemi kullanarak şunları ispatlayın:

(a) $\sin^4\theta = \frac{1}{8}(\cos 4\theta - 4\cos 2\theta + 3)$;

(b) $\cos^5\theta = \frac{1}{16}(\cos 5\theta + 5\cos 3\theta + 10\cos\theta)$.
:::

::: exercise exr:moivre-sum-check {level=2}
(a) $\sin 0 + \sin\frac{\pi}{4} + \sin\frac{\pi}{2} + \sin\frac{3\pi}{4}$ toplamını önce doğrudan, sonra @thm:moivre-cos-sum ile hesaplayın.

(b) $\sum_{k = 0}^{11} \cos\frac{k\pi}{6}$ toplamını hesaplayın.
:::

::: exercise exr:moivre-cos-pi5 {level=2}
@cor:moivre-full-turn sonucunu $n = 5$ için ve $\cos(\pi - x) = -\cos x$ kuralını kullanarak şunu ispatlayın:
$$ \cos\frac{\pi}{5} - \cos\frac{2\pi}{5} = \frac{1}{2}. $$
:::

::: exercise exr:moivre-exp-equal {level=2}
(a) $e^{2i\theta} = e^{i\pi/3}$ eşitliğini sağlayan, $(-\pi, \pi]$ aralığındaki bütün $\theta$ değerlerini bulun.

(b) $e^{4i\theta} = -1$ eşitliğini sağlayan, $[0, 2\pi)$ aralığındaki bütün $\theta$ değerlerini bulun.
:::

::: exercise exr:moivre-odd-cos-sum {level=3}
Şunu ispatlayın:
$$ \cos\frac{\pi}{7} + \cos\frac{3\pi}{7} + \cos\frac{5\pi}{7} = \frac{1}{2}. $$
:::

::: exercise exr:moivre-cos36 {level=3}
$c = \cos\frac{\pi}{5}$ olsun. @exr:moivre-cos-pi5 alıştırmasını ve $\cos 2x = 2\cos^2 x - 1$ eşitliğini kullanarak $c$ için ikinci dereceden bir denklem bulun ve $\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$ olduğunu ispatlayın.
:::

::: exercise exr:moivre-binomial-sum {level=3}
$n$ pozitif bir tam sayı ve $\theta$ bir gerçek sayı olsun. Şunu ispatlayın:
$$ \sum_{k = 0}^{n} \binom{n}{k} \cos k\theta = \left(2\cos\frac{\theta}{2}\right)^n \cos\frac{n\theta}{2}. $$
:::

::: exercise exr:moivre-chebyshev {level=3}
(a) @prop:moivre-z-plus-inverse önermesini kullanarak $\cos(n + 1)\theta + \cos(n - 1)\theta = 2\cos\theta\cos n\theta$ eşitliğini ispatlayın.

(b) $T_0(x) = 1$, $T_1(x) = x$ ve $T_{n + 1}(x) = 2xT_n(x) - T_{n - 1}(x)$ olsun. Her $n \ge 0$ için $\cos n\theta = T_n(\cos\theta)$ olduğunu ispatlayın.

(c) $T_4$ polinomunu hesaplayın ve @ex:moivre-cos4 ile karşılaştırın. $n \ge 1$ için $T_n$ polinomunun baş katsayısı nedir?
:::

::: exercise exr:moivre-cos-squares {level=3}
$n \ge 3$ olsun. Şunu ispatlayın:
$$ \sum_{k = 0}^{n - 1} \cos^2\frac{2\pi k}{n} = \frac{n}{2}. $$
$n = 2$ için toplam nedir ve ispat orada neden işlemez?
:::

::: exercise exr:moivre-viete {level=4 source=oconnor2000a}
(a) $\sin 5\theta = 16\sin^5\theta - 20\sin^3\theta + 5\sin\theta$ eşitliğini ispatlayın.

(b) $n$ tek sayı olsun. $\sin n\theta = P(\sin\theta)$ olacak şekilde $n$. dereceden bir $P$ polinomu olduğunu ispatlayın.

(c) Viète, $\sin 45\theta$ ifadesinden gelen $45$. dereceden bir denklemi çözdü. $45 = 3 \cdot 3 \cdot 5$ eşitliğini kullanarak böyle bir denklemin $3$., $3$. ve $5$. dereceden denklemlerle nasıl çözülebileceğini açıklayın.
:::

## Konuşalım

1. Bir arkadaşınız $(-8)^{1/3} = -2$ olduğunu söylüyor. Bir başkası $-8 = 8(\cos\pi + i\sin\pi)$ yazıp De Moivre formülünü kullanıyor ve $1 + \sqrt{3}\,i$ buluyor. Hangisinin dediğinin doğru olduğunu ve @pit:moivre-integer-only uyarısının bu konuda ne söylediğini tartışın.
2. $e^{i\theta}$ ifadesini tanımladık, ispatlamadık. Burada tanım ile teorem arasındaki farkı ve hangi nedenlerin bu tanımı iyi bir tanım yaptığını tartışın.
3. $\cos 3\theta = 4\cos^3\theta - 3\cos\theta$ eşitliğini $\cos(2\theta + \theta)$ için toplam formülleriyle ispatlayın. Bu işi @prop:moivre-triple ispatıyla karşılaştırın.
4. $\theta$ derece cinsinden ölçüldüğünde $e^{i\theta}$ yine iyi bir gösterim midir? Cevabınızda @rem:moivre-derivative açıklamasını kullanın.
