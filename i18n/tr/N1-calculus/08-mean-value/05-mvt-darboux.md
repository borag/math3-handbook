---
title: Türevler sıçrayamaz
source: content/N1-calculus/08-mean-value/05-mvt-darboux.md
source_hash: "d44bcba5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir türev sürekli olmak zorunda değildir. $k(x) = x^2 \sin(1/x)$ ve $k(0) = 0$ için Bölüm 7, $k'(0) = 0$ buldu ve @exr:der-x2-sin, $k'$ fonksiyonunun 0'da limiti olmadığını gösteriyor. Ama bir türev yine de sürekli fonksiyonların ara değer özelliğine sahiptir. Darboux bunu 1875'te ispatladı [@darboux1875].

::: proposition prop:darboux (Darboux teoremi)
$f$ fonksiyonu $[a, b]$ üzerinde türevlenebilir olsun ve $a$ ile $b$ noktalarında tek yönlü türevleri bulunsun. $k$ de $f'(a)$ ile $f'(b)$ arasında kesin olarak yer alan bir sayı olsun. O zaman $f'(c) = k$ olacak şekilde bir $c \in (a, b)$ vardır.
:::

::: proof
$f'(a) < k < f'(b)$ olsun; öbür durum $-f$ ve $-k$ için aynı biçimde çıkar. $g(x) = f(x) - kx$ olsun. O zaman $g$, $[a, b]$ üzerinde süreklidir ve $g'(a) = f'(a) - k < 0$, $g'(b) = f'(b) - k > 0$ olur. @thm:extreme-value gereğince $g$ fonksiyonunun $[a, b]$ üzerinde bir $c$ noktasında minimumu vardır. Minimum $a$'da değildir. Gerçekten, $\big(g(a + h) - g(a)\big)/h$ fark bölümü $h \to 0^+$ iken $g'(a) < 0$ değerine yakınsar, bu yüzden bütün küçük $h > 0$ için negatiftir ve o zaman $g(a + h) < g(a)$ olur. Aynı biçimde $\big(g(b - h) - g(b)\big)/(-h)$ fark bölümü $g'(b) > 0$ değerine yakınsar, bu yüzden bütün küçük $h > 0$ için $g(b - h) < g(b)$ olur ve minimum $b$'de de değildir. Demek ki $c \in (a, b)$ ve @thm:fermat-extremum gereğince $g'(c) = 0$, yani $f'(c) = k$ olur.
:::

::: lean prop:darboux
:::

İspat, $f'$ fonksiyonunun sürekliliğini kullanmaz; bu süreklilik zaten olmayabilir. Yalnızca $g$ için uç değer teoremini kullanır ve $g$, @thm:differentiable-continuous gereğince süreklidir. Sürekli fonksiyonlar için ara değer teoreminin ikiye bölmeyle bir ispatı vardır; bu ispat ondan farklıdır.

Türevler hakkındaki ikinci bir olgu ortalama değer teoreminden gelir. Bu olgu, tek bir noktadaki türev için bir testtir ve çoğu zaman fark bölümünden daha kolaydır.

::: proposition prop:mvt-derivative-limit (Türevin limiti)
$f$ fonksiyonu $[c, c + \delta)$ üzerinde sürekli ve $(c, c + \delta)$ üzerinde türevlenebilir olsun. $x \to c^+$ iken $f'(x) \to L$ ise sağ türev $f'_+(c)$ vardır ve $L$'ye eşittir. Aynısı soldan da geçerlidir.
:::

::: proof
$0 < h < \delta$ için $[c, c + h]$ aralığında @thm:mean-value, şu eşitliği sağlayan bir $\xi_h \in (c, c + h)$ noktası verir:
$$ \frac{f(c + h) - f(c)}{h} = f'(\xi_h) . $$
$\varepsilon > 0$ olsun ve $c < x < c + \eta$ için $|f'(x) - L| < \varepsilon$ olacak şekilde bir $\eta \in (0, \delta)$ alın. $0 < h < \eta$ için $\xi_h$ noktası $(c, c + \eta)$ içinde yer alır, bu yüzden fark bölümü $L$'den $\varepsilon$'dan az farklıdır. Demek ki fark bölümü, $h \to 0^+$ iken $L$'ye yakınsar.
:::

::: lean prop:mvt-derivative-limit
:::

Örneğin $x \le 1$ için $f(x) = x^2$ ve $x > 1$ için $f(x) = 2x - 1$ olsun. Bu $f$, 1'de süreklidir ve $f'(x)$ her iki yandan 2'ye yakınsar. Böylece hesaplanacak bir fark bölümü olmadan $f'(1) = 2$ bulunur. Bu iki önerme birlikte, bir türevin sahip olabileceği süreksizliğin türünü verir.

::: corollary cor:mvt-no-jump (Türevlerde sıçrama olmaz)
$f$ fonksiyonu bir $I$ açık aralığında türevlenebilir olsun ve $c \in I$ olsun. $f'$ fonksiyonunun $c$'de sağdan bir $L$ limiti varsa $L = f'(c)$ olur; aynısı soldan da geçerlidir. Dolayısıyla $f'$ fonksiyonunun $I$ içinde ne sıçrama süreksizliği ne de kaldırılabilir süreksizliği vardır.
:::

::: proof
@prop:mvt-derivative-limit gereğince $f$ fonksiyonunun $c$'deki sağ türevi $L$'dir. $f$, $c$'de türevlenebilir olduğundan sağ türevi $f'(c)$'dir. Demek ki $L = f'(c)$ olur.
:::

::: lean cor:mvt-no-jump
:::

Bu yüzden Bölüm 5'teki $H$ basamak fonksiyonu, $\mathbb{R}$ üzerinde hiçbir fonksiyonun türevi değildir: 0'da bir sıçraması vardır. Bir türevin tek süreksizlikleri, $k'$ fonksiyonunun 0'daki durumu gibi, tek yönlü bir limitin bulunmadığı noktalardır. $k$ için Bölüm 16, $x \ne 0$ iken $k'(x) = 2x \sin(1/x) - \cos(1/x)$ verir. Bu ifade $x \to 0$ iken $-1$ ve $1$ yakınındaki değerler arasında salınır. Darboux teoremi gereğince $k'$, her $(0, \delta)$ aralığında $-1$ ile $1$ arasındaki her değeri alır.

::: check chk:mvt-darboux
1. $x < 0$ için $f'(x) = 0$ ve $x \ge 0$ için $f'(x) = 1$ olacak şekilde $\mathbb{R}$ üzerinde bir $f$ fonksiyonu var mıdır?
2. $f(x) = |x|^3$ olsun. $f'(0)$ değerini bulmak için @prop:mvt-derivative-limit önermesini kullanın.
3. $f$ fonksiyonu $\mathbb{R}$ üzerinde türevlenebilir olsun ve $f'(0) = -1$, $f'(2) = 3$ olsun. Bir $c \in (0, 2)$ için $f'(c) = 0$ olduğunu ispatlayın.
:::
