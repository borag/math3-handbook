---
title: Dışbükey fonksiyonlar
source: content/N1-calculus/08-mean-value/07-mvt-convex.md
source_hash: "2c4ad033"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2$ fonksiyonunun grafiği yukarı doğru bükülür: her kiriş grafiğin üstünde kalır. Bu özelliğe dışbükeylik denir. Türev içermeyen bir tanımı vardır ve iki kez türevlenebilir bir fonksiyon için $f'' \ge 0$ demektir.

::: definition def:convex-function (Dışbükey fonksiyon)
$I$ bir aralık olsun. Her $x, y \in I$ ve her $t \in [0, 1]$ için şu eşitsizlik sağlanıyorsa $f : I \to \mathbb{R}$ fonksiyonuna **dışbükey** (convex) denir:
$$ f\big(tx + (1 - t)y\big) \le t f(x) + (1 - t) f(y) $$ {#eq:mvt-convex}
$-f$ dışbükey ise $f$ fonksiyonuna **içbükey** (concave) denir. $x \ne y$ ve $0 < t < 1$ için eşitsizlik kesin ise $f$ kesin dışbükeydir.
:::

::: lean def:convex-function
:::

$t$, 0'dan 1'e giderken $tx + (1 - t)y$ noktası, $y$ ile $x$ arasındaki doğru parçası üzerinde ilerler. @eq:mvt-convex içindeki eşitsizliğin sağ tarafı, $(x, f(x))$ noktasından $(y, f(y))$ noktasına çizilen kirişin bu noktanın üstündeki yüksekliğidir. Demek ki grafik her kirişinin altında kalıyorsa $f$ dışbükeydir, @fig:mvt-convex-chord içindeki gibi. $mx + c$ doğrusu hem dışbükey hem içbükeydir ve @eq:mvt-convex içinde eşitlik sağlanır.

::: figure fig:mvt-convex-chord {fig=n1-convex-chord width=0.8}
$f(x) = \tfrac14 x^2 - \tfrac12 x + 1$ dışbükey fonksiyonu ve $x = 0$ noktasından $y = 3$ noktasına çizilen kirişi. $t = \tfrac13$ için $z = tx + (1 - t)y = 2$ noktasının grafikteki değeri $f(z) = 1$'dir. Bu değer, kirişteki $t f(x) + (1 - t) f(y) = \tfrac32$ değerinin altındadır.
:::

Tanım, kirişlerin eğimlerini karşılaştırır. $I$ içinde $x < y$ için kirişin eğimini $s(x, y) = \big(f(y) - f(x)\big)/(y - x)$ ile yazalım.

::: lemma lem:mvt-three-chords (Kirişlerin eğimleri)
$f$, $I$ üzerinde dışbükey olsun ve $x < z < y$, $I$ içinde noktalar olsun. O zaman
$$ s(x, z) \le s(x, y) \le s(z, y) . $$
Tersine, bu tür bütün noktalar için $s(x, z) \le s(z, y)$ ise $f$ dışbükeydir.
:::

::: proof
$z = tx + (1 - t)y$ yazın; burada $t = (y - z)/(y - x) \in (0, 1)$. O zaman $z - x = (1 - t)(y - x)$ ve $y - z = t(y - x)$ olur. Dışbükeylikten $f(z) \le t f(x) + (1 - t) f(y)$ olur. İki taraftan $f(x)$ çıkarın: $f(z) - f(x) \le (1 - t)\big(f(y) - f(x)\big)$. $z - x = (1 - t)(y - x)$ ile bölün ve $s(x, z) \le s(x, y)$ bulun. Şimdi eşitsizliği $f(y)$'den çıkarın: $f(y) - f(z) \ge t\big(f(y) - f(x)\big)$. $y - z = t(y - x)$ ile bölün ve $s(x, y) \le s(z, y)$ bulun. Karşıtı için, $s(x, z) \le s(z, y)$ eşitsizliği $t(1 - t)(y - x)$ ile çarpıldıktan sonra $t\big(f(z) - f(x)\big) \le (1 - t)\big(f(y) - f(z)\big)$ biçimini alır. Bu da $f(z) \le t f(x) + (1 - t) f(y)$ demektir.
:::

::: lean lem:mvt-three-chords
:::

::: proposition prop:convex-second-derivative (Dışbükeylik ve türevler)
$f$, açık bir $I$ aralığında türevlenebilir olsun.

1. $f$, ancak ve ancak $f'$ türevi $I$ üzerinde artan ise $I$ üzerinde dışbükeydir.
2. $f$, $I$ üzerinde iki kez türevlenebilir ise $f$, ancak ve ancak her $x \in I$ için $f''(x) \ge 0$ ise $I$ üzerinde dışbükeydir.
3. $f$, $I$ üzerinde dışbükeyse her $x, c \in I$ için $f(x) \ge f(c) + f'(c)(x - c)$ olur: grafik her teğet doğrunun üstünde kalır.
:::

::: proof
1. $f$ dışbükey olsun ve $I$ içinde $x < y$ alın. @lem:mvt-three-chords gereğince $x < z < y$ için $s(x, z) \le s(x, y)$ olur. $z \to x^+$ iken sol taraf $f'(x)$ değerine yakınsar. Limitler zayıf eşitsizlikleri korur, bu yüzden $f'(x) \le s(x, y)$ olur. Aynı biçimde $s(x, y) \le s(z, y)$ ve $z \to y^-$ ifadeleri $s(x, y) \le f'(y)$ verir. Böylece $f'(x) \le f'(y)$ olur. Tersine, $f'$ artan olsun ve $x < z < y$ alın. @thm:mean-value gereğince $\xi_1 < z < \xi_2$ olmak üzere $s(x, z) = f'(\xi_1)$ ve $s(z, y) = f'(\xi_2)$ olur. Böylece $s(x, z) \le s(z, y)$ olur ve @lem:mvt-three-chords gereğince $f$ dışbükeydir.
2. @prop:derivative-sign-monotone önermesini $f'$ türevine uygulayın: $f'$, ancak ve ancak $I$ üzerinde $f'' \ge 0$ ise $I$ üzerinde artandır. Sonra madde 1'i kullanın.
3. $x > c$ için madde 1'in ispatı $f'(c) \le s(c, x)$ verir; bunu $x - c > 0$ ile çarpın. $x < c$ için $s(x, c) \le f'(c)$ verir; bunu $x - c < 0$ ile çarpın, bu eşitsizliğin yönünü çevirir. Her iki durumda da $f(x) - f(c) \ge f'(c)(x - c)$ olur.
:::

::: lean prop:convex-second-derivative
:::

Madde 3, dışbükey bir grafiğin teğet doğrularının üstünde kaldığını söyler, @fig:mvt-convex-tangent içindeki gibi.

::: figure fig:mvt-convex-tangent {fig=n1-convex-tangent width=0.8}
@fig:mvt-convex-chord içindeki dışbükey fonksiyon ve $-1$, $1$ ve $3$ noktalarındaki teğet doğruları, renkli çizilmiştir. Her teğet doğru grafiğin altında kalır ve ona tek bir noktada dokunur.
:::

Madde 2 birçok fonksiyonun dışbükeylik durumunu belirler. $x^2$ ve $x^4$ fonksiyonları $\mathbb{R}$ üzerinde dışbükeydir, çünkü $2 \ge 0$ ve $12x^2 \ge 0$. $1/x$ fonksiyonu $(0, \infty)$ üzerinde dışbükeydir, çünkü $(1/x)'' = 2/x^3 > 0$; $(-\infty, 0)$ üzerinde ise içbükeydir. $\sqrt x$ fonksiyonu $(0, \infty)$ üzerinde içbükeydir, çünkü $(\sqrt x)'' = -\tfrac14 x^{-3/2} < 0$. $|x|$ fonksiyonu üçgen eşitsizliği sayesinde dışbükeydir ama 0'da türevi yoktur. Yani @def:convex-function tanımı bu testten daha geneldir.

Dışbükeylik iki noktadan çok noktaya genişler. $t_i \ge 0$ ve $t_1 + \dots + t_n = 1$ olmak üzere $t_1 x_1 + \dots + t_n x_n$ toplamı, $x_i$ sayılarının ağırlıklı ortalamasıdır. Bu toplam en küçük $x_i$ ile en büyük $x_i$ arasında kalır, yani bütün $x_i$ değerlerini içeren her aralıkta bulunur.

::: proposition prop:jensen-finite (Jensen eşitsizliği)
$f$, bir $I$ aralığında dışbükey olsun. $x_1, \dots, x_n \in I$ olsun ve $t_1, \dots, t_n \ge 0$, $t_1 + \dots + t_n = 1$ olsun. O zaman
$$ f\Big(\sum_{i=1}^{n} t_i x_i\Big) \le \sum_{i=1}^{n} t_i f(x_i) . $$
:::

::: proof
İspat $n$ üzerinde tümevarımla yapılır. $n = 1$ için iki taraf da $f(x_1)$ olur. $n \ge 2$ olsun ve iddianın $n - 1$ nokta için doğru olduğunu varsayın. $t_n = 1$ ise diğer ağırlıklar 0'dır ve iki taraf da $f(x_n)$ olur. Aksi hâlde $s = 1 - t_n > 0$ olur. $y = \sum_{i < n} (t_i/s) x_i$ alın; bu, $x_1, \dots, x_{n-1}$ sayılarının ağırlıklı ortalamasıdır, dolayısıyla $y \in I$. O zaman $\sum_i t_i x_i = s y + t_n x_n$ olur ve $s + t_n = 1$ olur. Önce @def:convex-function tanımı, sonra $n - 1$ nokta için iddia şunu verir:
$$ f(s y + t_n x_n) \le s f(y) + t_n f(x_n) \le s \sum_{i < n} \frac{t_i}{s} f(x_i) + t_n f(x_n) = \sum_{i=1}^{n} t_i f(x_i) . $$
:::

::: lean prop:jensen-finite
:::

::: example ex:mvt-jensen (Jensen eşitsizliğinden ortalamalar)
Bütün ağırlıkları $t_i = 1/n$ alın.

1. $f(x) = x^2$ için Jensen eşitsizliği $\big(\tfrac1n \sum x_i\big)^2 \le \tfrac1n \sum x_i^2$ verir: ortalamanın karesi, karelerin ortalamasından büyük değildir.
2. $(0, \infty)$ üzerinde $f(x) = 1/x$ ve pozitif $x_i$ sayıları için $n / \sum x_i \le \tfrac1n \sum 1/x_i$ bulunur. Ters çevrilince bu, $n / \sum (1/x_i) \le \tfrac1n \sum x_i$ olur. Sol taraf harmonik ortalamadır, yani harmonik ortalama aritmetik ortalamadan büyük değildir.
:::

Bölüm 16'daki içbükey $\ln$ fonksiyonuyla aynı fikir, aritmetik ve geometrik ortalamalar eşitsizliğini verir; @exr:mvt-jensen-amgm bunu yapar.

::: check chk:mvt-convex
1. $x^4 - x$ fonksiyonu $\mathbb{R}$ üzerinde dışbükey midir?
2. $x^3 - 3x$ fonksiyonu hangi aralıklarda dışbükey, hangilerinde içbükeydir?
3. Bütün gerçek $a, b, c$ için $(a + b + c)^2 \le 3(a^2 + b^2 + c^2)$ olduğunu ispatlayın.
:::
