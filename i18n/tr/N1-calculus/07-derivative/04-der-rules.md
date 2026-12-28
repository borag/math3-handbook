---
title: Türev alma kuralları
source: content/N1-calculus/07-derivative/04-der-rules.md
source_hash: "39e82218"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanım, birkaç fonksiyonun türevini verir. Bu kısmın kuralları, bu fonksiyonlardan toplamlar, çarpımlar, oranlar ve bileşkeler yoluyla kurulan bütün fonksiyonların türevini, her fonksiyon için yeni bir limit almadan verir.

::: theorem thm:derivative-rules (Toplam, çarpım ve bölüm kuralları)
$f$ ve $g$, $a$ noktasında türevlenebilir olsun ve $c$ bir sayı olsun. O zaman $f + g$, $cf$ ve $fg$ fonksiyonları $a$ noktasında türevlenebilirdir ve türevleri şunlardır:
$$ (f + g)'(a) = f'(a) + g'(a) , \qquad (cf)'(a) = c f'(a) , \qquad (fg)'(a) = f'(a) g(a) + f(a) g'(a) . $$
Ayrıca $g(a) \ne 0$ ise $f/g$, $a$ yakınında tanımlıdır ve $a$ noktasında türevlenebilirdir; türevi şudur:
$$ \Big( \frac fg \Big)'(a) = \frac{f'(a) g(a) - f(a) g'(a)}{g(a)^2} . $$
:::

::: proof
$f + g$ fonksiyonunun fark bölümü $f$ ve $g$ fonksiyonlarının fark bölümlerinin toplamıdır, $cf$ fonksiyonunun fark bölümü ise $f$ fonksiyonununkinin $c$ katıdır. Bu yüzden ilk iki kural @prop:cont-limit-algebra sonucundan çıkar. Çarpım için paya $f(a) g(a + h)$ ekleyip çıkarırız:
$$ \frac{f(a + h) g(a + h) - f(a) g(a)}{h} = \frac{f(a + h) - f(a)}{h} \, g(a + h) + f(a) \, \frac{g(a + h) - g(a)}{h} . $$
$h \to 0$ iken iki fark bölümü $f'(a)$ ve $g'(a)$ değerlerine yakınsar. Ayrıca @thm:differentiable-continuous gereğince $g$, $a$ noktasında sürekli olduğu için $g(a + h) \to g(a)$ olur. Limit kuralları $f'(a) g(a) + f(a) g'(a)$ sonucunu verir.

Oran için $g$, $a$ noktasında sürekli ve $g(a) \ne 0$ olduğundan, @prop:cont-sign gereğince $|x - a| < \delta$ için $g(x) \ne 0$ olacak şekilde bir $\delta > 0$ vardır. Bu aralıkta $1/g$ tanımlıdır ve $0 < |h| < \delta$ için şu eşitlik sağlanır:
$$ \frac1h \Big( \frac{1}{g(a + h)} - \frac{1}{g(a)} \Big) = - \frac{g(a + h) - g(a)}{h} \cdot \frac{1}{g(a + h) \, g(a)} . $$
Bu ifade $-g'(a)/g(a)^2$ değerine yakınsar. Yani $(1/g)'(a) = -g'(a)/g(a)^2$ olur. Sonra $f \cdot (1/g)$ için çarpım kuralı şunu verir:
$$ \Big( \frac fg \Big)'(a) = \frac{f'(a)}{g(a)} - \frac{f(a) g'(a)}{g(a)^2} = \frac{f'(a) g(a) - f(a) g'(a)}{g(a)^2} . $$
:::

::: lean thm:derivative-rules
:::

Çarpım kuralının bir resmi vardır. $f$ ve $g$ pozitif olsun ve $f(x) g(x)$ değerini kenarları $f(x)$ ve $g(x)$ olan bir dikdörtgenin alanı olarak düşünün. $x$, $h$ kadar artınca kenarlar $\Delta f = f(a + h) - f(a)$ ve $\Delta g = g(a + h) - g(a)$ kadar artar ve @fig:der-product-rule-area yeni alanı gösterir. Alanın artışı $\Delta f \, g(a) + f(a) \, \Delta g + \Delta f \, \Delta g$ olur. $h$'ye bölününce ilk iki terim çarpım kuralını verir ve köşedeki $\Delta f \, \Delta g / h$ terimi 0'a yakınsar.

::: figure fig:der-product-rule-area {fig=n1-product-rule-area width=0.7}
$f(a) g(a)$ çarpımı, bir dikdörtgenin alanı olarak. $x$, $a$ değerinden $a + h$ değerine artınca alan, $\Delta f \, g(a)$ ve $f(a) \, \Delta g$ şeritleri kadar ve $\Delta f \, \Delta g$ küçük köşesi kadar artar. Her şerit $h$ büyüklüğündedir, köşe ise $h^2$ büyüklüğündedir.
:::

::: proposition prop:power-rule (Kuvvet kuralı)
Her $n \ge 1$ tam sayısı için $x^n$ fonksiyonu $\mathbb{R}$ üzerinde türevlenebilirdir ve $(x^n)' = n x^{n - 1}$ olur.
:::

::: proof
$n$ üzerinden tümevarımla. $n = 1$ için @ex:der-from-definition gereğince $(x)' = 1 = 1 \cdot x^0$ olur. $(x^n)' = n x^{n - 1}$ olsun. $x^{n + 1} = x \cdot x^n$ olduğundan çarpım kuralı şunu verir:
$$ (x^{n + 1})' = 1 \cdot x^n + x \cdot n x^{n - 1} = (n + 1) x^n . $$
:::

::: lean prop:power-rule
:::

Toplam kuralıyla her polinom $\mathbb{R}$ üzerinde türevlenebilirdir ve türevi yine bir polinomdur: $p(x) = \sum_{k=0}^{n} c_k x^k$ için $p'(x) = \sum_{k=1}^{n} k c_k x^{k - 1}$ buluruz. Bölüm kuralıyla her $p/q$ rasyonel fonksiyonu, $q \ne 0$ olan her noktada türevlenebilirdir. @exr:der-integer-powers kuvvet kuralını bütün $n$ tam sayılarına genişletir.

::: example ex:der-rules (Kuralları kullanmak)
1. $p(x) = 3x^4 - 5x^2 + 7$ için $p'(x) = 12x^3 - 10x$ olur.
2. $x \ne 1$ için
$$ \Big( \frac{x^2 + 1}{x - 1} \Big)' = \frac{2x(x - 1) - (x^2 + 1) \cdot 1}{(x - 1)^2} = \frac{x^2 - 2x - 1}{(x - 1)^2} . $$
3. $x > 0$ için çarpım kuralı $(x \sqrt x)' = \sqrt x + x \cdot \frac{1}{2\sqrt x} = \frac32 \sqrt x$ sonucunu verir. Yani kuvvet kuralı $x^{3/2}$ için de geçerlidir. @sec:der-inverse bunu her rasyonel kuvvet için ispatlar.
:::

En yararlı kural, bileşkeler için olan kuraldır. $h(x) = (1 + x^2)^{10}$ için kuvveti 20. dereceden bir polinom olarak açabiliriz, ama **zincir kuralı** (chain rule) türevi hemen verir. Kuralın fikri @fig:der-chain-rule-gears içindedir: $a$ yakınında $g$ fonksiyonu küçük uzunlukları yaklaşık $g'(a)$ çarpanıyla uzatır, $g(a)$ yakınında da $f$ fonksiyonu onları yaklaşık $f'(g(a))$ çarpanıyla uzatır. Bu yüzden $f \circ g$ onları yaklaşık bu çarpımla uzatır.

::: figure fig:der-chain-rule-gears {fig=n1-chain-rule-gears width=0.9}
$a = 1$ noktasında $g(x) = x^2$ ve $b = g(1) = 1$ noktasında $f(u) = u^{3/2}$ için zincir kuralı; $g'(1) = 2$ ve $f'(1) = \tfrac32$. Uzunluğu $0.1$ olan $[1, 1.1]$ aralığı $g$ ile $[1, 1.21]$ aralığına gider, uzunluğu yaklaşık $2 \cdot 0.1$ olur. Sonra $f$ ile $[1, 1.331]$ aralığına gider, uzunluğu yaklaşık $\tfrac32 \cdot 2 \cdot 0.1 = 0.3$ olur. Bileşke $x^3$ fonksiyonudur ve 1 noktasında türevi 3'tür.
:::

::: theorem thm:chain-rule (Zincir kuralı)
$g$, $a$ noktasını içeren bir açık aralıkta tanımlı ve $a$ noktasında türevlenebilir olsun. $f$, $b = g(a)$ noktasını içeren bir $J$ açık aralığında tanımlı ve $b$ noktasında türevlenebilir olsun. O zaman $f \circ g$, $a$ noktasını içeren bir açık aralıkta tanımlıdır, $a$ noktasında türevlenebilirdir ve şu eşitlik sağlanır:
$$ (f \circ g)'(a) = f'(g(a)) \, g'(a) . $$
:::

::: proof
@thm:differentiable-continuous gereğince $g$, $a$ noktasında süreklidir ve $J$, $r > 0$ olan bir $(b - r, b + r)$ aralığını içerir. Bu yüzden $|x - a| < \delta$ için $|g(x) - b| < r$ olacak şekilde bir $\delta > 0$ vardır ve $f \circ g$, $(a - \delta, a + \delta)$ aralığında tanımlıdır.

@prop:linear-approximation gereğince şu eşitliği sağlayan bir $\varepsilon$ fonksiyonu vardır:
$$ f(b + k) = f(b) + f'(b) k + k \, \varepsilon(k) , $$
burada $\varepsilon$, 0 noktasında süreklidir ve $\varepsilon(0) = 0$ olur. $|h| < \delta$ için $k(h) = g(a + h) - g(a)$ yazalım. O zaman $g(a + h) = b + k(h)$ olur ve şu eşitlik sağlanır:
$$ f(g(a + h)) - f(g(a)) = f'(b) \, k(h) + k(h) \, \varepsilon(k(h)) = \big( f'(b) + \varepsilon(k(h)) \big) \, k(h) . $$
$h \ne 0$ için $h$'ye böleriz:
$$ \frac{f(g(a + h)) - f(g(a))}{h} = \big( f'(b) + \varepsilon(k(h)) \big) \, \frac{g(a + h) - g(a)}{h} . $$
$h \to 0$ iken son fark bölümü $g'(a)$ değerine yakınsar. $h \mapsto k(h)$ fonksiyonu 0 noktasında süreklidir ve $k(0) = 0$ olur, $\varepsilon$ da 0 noktasında süreklidir. Bu yüzden @thm:composition-continuous gereğince $\varepsilon(k(h)) \to \varepsilon(0) = 0$ olur. Limit kuralları $f'(b) \, g'(a)$ limitini verir.
:::

::: lean thm:chain-rule
:::

Leibniz gösteriminde, $y = f(u)$ ve $u = g(x)$ için zincir kuralı şöyle okunur:
$$ \frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} , $$
bu da $du$'nun sadeleşmesine benzer. Bu görünüm iyi bir anımsatıcıdır ama ispat daha fazlasını ister; aşağıdaki tuzak bunu gösterir.

::: pitfall pit:der-chain-false-proof
Zincir kuralının kısa bir ispatı, $g(a + h) - g(a)$ ile çarpıp bölür:
$$ \frac{f(g(a + h)) - f(g(a))}{h} = \frac{f(g(a + h)) - f(g(a))}{g(a + h) - g(a)} \cdot \frac{g(a + h) - g(a)}{h} . $$
Bu ispat, 0'a istediğimiz kadar yakın $h$ adımları için $g(a + h) = g(a)$ olduğunda bozulur. Bu, sabit bir $g$ için olur ve ayrıca 0 noktasında $g(x) = x^2 \sin(1/x)$ için de olur; bu fonksiyon her $x = 1/(n\pi)$ noktasında 0'dır. Yukarıdaki ispat $k(h)$'ye hiç bölmez, bu yüzden her durumda işler.
:::

::: example ex:der-chain (Zincir kuralını kullanmak)
1. $f(u) = u^{10}$ ve $g(x) = 1 + x^2$ ile $\big((1 + x^2)^{10}\big)' = 10 (1 + x^2)^9 \cdot 2x = 20x(1 + x^2)^9$.
2. $u > 0$ için türevlenebilir olan $f(u) = \sqrt u$ ile $\big(\sqrt{1 + x^2}\big)' = \dfrac{1}{2\sqrt{1 + x^2}} \cdot 2x = \dfrac{x}{\sqrt{1 + x^2}}$.
3. $f(u) = 1/u$ ve $g(x) = (1 + x^2)^3$ ile ve $g$ için zincir kuralını bir kez daha kullanarak $\Big(\dfrac{1}{(1 + x^2)^3}\Big)' = -\dfrac{1}{(1 + x^2)^6} \cdot 3(1 + x^2)^2 \cdot 2x = -\dfrac{6x}{(1 + x^2)^4}$.
4. Bölüm 16, $\sin' = \cos$ olduğunu ispatlar. Bununla $\big(\sin(x^2)\big)' = 2x \cos(x^2)$ olur.
:::

::: check chk:der-rules
1. $\dfrac{x^3 - 2x}{x^2 + 1}$ fonksiyonunun türevini alın.
2. $(2x + 1)^5$ fonksiyonunun türevini zincir kuralıyla alın ve türevdeki $x^4$ katsayısını $(2x + 1)^5$ açılımıyla kontrol edin.
3. $\sqrt{x^2 - 2x + 5}$ fonksiyonunun türevini alın ve fonksiyonun neden bütün $\mathbb{R}$ üzerinde türevlenebilir olduğunu açıklayın.
:::
