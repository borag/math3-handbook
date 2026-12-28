---
title: Uç değer teoremi
source: content/N1-calculus/06-intervals/03-int-evt.md
source_hash: "dbf35ed4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda $[0, 1]$ üzerinde $x(1 - x)$ ifadesinin en büyük değeri $x = \tfrac12$ noktasında $\tfrac14$'tür ve yöntem bunu türevi sıfıra eşitleyerek bulur. Yöntem, en büyük bir değerin var olduğunu varsayar. @fig:int-evt-failures, en büyük değerin olmadığı aralıklarda üç fonksiyon gösteriyor. $(0, 1]$ üzerinde $1/x$ fonksiyonunun üst sınırı yoktur. $(0, 1)$ üzerinde $x$ fonksiyonunun supremumu 1'dir ama hiçbir nokta 1 değerini vermez. Üçüncü fonksiyon $[0, 1]$ kapalı aralığında tanımlıdır, ama değerlerinin supremuma yaklaştığı noktada sıçrar.

::: figure fig:int-evt-failures {fig=n1-evt-failures width=1}
En büyük değeri olmayan üç fonksiyon. (a) $(0, 1]$ üzerinde $1/x$ süreklidir ve sınırlı değildir. (b) $(0, 1)$ üzerinde $x$ süreklidir ve sınırlıdır, ama 1 supremumu değerler arasında yoktur; içi boş nokta eksik ucu işaretler. (c) $x < 1$ için $f(x) = x$ ve $f(1) = 0$ olan fonksiyon $[0, 1]$ üzerinde tanımlıdır ve supremumu 1 yine bir değer değildir, çünkü $f$, 1'de sıçrar.
:::

::: definition def:int-extremum (Maksimum ve minimum)
$f : D \to \mathbb{R}$ ve $c \in D$ olsun. Her $x \in D$ için $f(x) \le f(c)$ ise $f$ fonksiyonunun $c$ noktasında bir **maksimum**u (maximum) vardır. Her $x \in D$ için $f(x) \ge f(c)$ ise $f$'nin $c$ noktasında bir **minimum**u vardır. O zaman $f(c)$ sayısı, $f$'nin $D$ üzerindeki maksimum değeri ya da minimum değeridir.
:::

::: lean def:int-extremum
:::

Değerler kümesinin supremumu bir değer olduğunda maksimum değer bu supremumdur. Aşağıdaki teorem, kapalı ve sınırlı bir aralıkta sürekli bir fonksiyonda bu üç aksaklıktan hiçbirinin olmadığını söyler. İspatın iki adımı vardır. İlk adım (a) kısmındaki aksaklığı dışarıda bırakır.

::: lemma lem:int-bounded (Kapalı aralıkta sürekli fonksiyonlar sınırlıdır)
$f$ fonksiyonu $[a, b]$ üzerinde sürekli olsun. O zaman öyle bir $K$ sayısı vardır ki her $x \in [a, b]$ için $|f(x)| \le K$ olur.
:::

::: proof
Öyle olmadığını varsayalım. O zaman her $n$ için $|f(x_n)| > n$ olan bir $x_n \in [a, b]$ vardır. $(x_n)$ dizisi sınırlıdır, bu yüzden @thm:bolzano-weierstrass gereğince limiti $c$ olan bir $(x_{n_k})$ alt dizisi vardır. Her $k$ için $a \le x_{n_k} \le b$ olduğundan @prop:limit-preserves-le, $a \le c \le b$ sonucunu verir. @cor:cont-sequential gereğince $f(x_{n_k}) \to f(c)$ olur. Yakınsak bir dizi sınırlıdır (@prop:convergent-bounded), ama her $k$ için $|f(x_{n_k})| > n_k \ge k$ olur. Bu bir çelişkidir.
:::

::: lean lem:int-bounded
:::

Kapalı aralık ispata tek bir yerde girer: $c$ limiti, $f$'nin sürekli olduğu $[a, b]$ aralığında kalır. $(0, 1]$ üzerinde $1/x$ için $x_n = 1/(n + 1)$ noktalarının limiti $0$'dır ve bu nokta tanım kümesinde değildir.

::: theorem thm:extreme-value (Uç değer teoremi)
$f$ fonksiyonu $[a, b]$ üzerinde sürekli olsun. O zaman $f$ fonksiyonunun $[a, b]$ üzerinde bir maksimumu ve bir minimumu vardır: her $x \in [a, b]$ için $f(d) \le f(x) \le f(c)$ olan $c, d \in [a, b]$ vardır.
:::

::: proof
@lem:int-bounded gereğince $\{f(x) : x \in [a, b]\}$ değerler kümesi üstten sınırlıdır, bu yüzden bir $M$ supremumu vardır (@def:reals-supremum). Her $n \ge 1$ için $M - 1/n$ sayısı bir üst sınır değildir (@prop:reals-sup-approx), bu yüzden şu eşitsizliği sağlayan bir $x_n \in [a, b]$ vardır:
$$ M - \frac1n < f(x_n) \le M . $$
@thm:bolzano-weierstrass gereğince bir $(x_{n_k})$ alt dizisinin limiti $c$'dir ve lemmanın ispatındaki gibi $c \in [a, b]$ olur. @cor:cont-sequential gereğince $f(x_{n_k}) \to f(c)$ olur. $M - 1/n_k < f(x_{n_k}) \le M$ eşitsizlikleri ve @prop:limit-preserves-le, $M \le f(c) \le M$ sonucunu verir. Yani $f(c) = M$ ve $f$ fonksiyonunun $c$ noktasında bir maksimumu vardır. Minimum için aynı işlemi $-f$ fonksiyonuna uygulayın.
:::

::: lean thm:extreme-value
:::

@fig:int-evt, üçüncü dereceden bir polinom için teoremin iki noktasını gösteriyor. Teorem bu noktaların var olduğunu garanti eder, ama nerede olduklarını söylemez.

::: figure fig:int-evt {fig=n1-evt width=0.8}
$[a, b] = [0, 3.3]$ üzerinde $f(x) = 1.2 + 1.5x - 1.1x^2 + 0.2x^3$ fonksiyonu. Maksimum değeri $M$'ye $c \approx 0.905$ noktasında, minimum değeri $m$'ye $d \approx 2.761$ noktasında ulaşır. $M$ ve $m$ yüksekliklerindeki kesikli doğrular grafiğin tamamını çevreler.
:::

::: example ex:int-cubic-extremes (Türevsiz bir maksimum)
$[-2, 2]$ üzerinde $f(x) = x^3 - 3x$ olsun. Teorem bir maksimumun ve bir minimumun var olduğunu söyler. $x \in [-2, 2]$ için $f(x) \le 2$ ve $f(x) \ge -2$ olduğunu şu çarpanlara ayırmalar gösterir:
$$ 2 - f(x) = (2 - x)(x + 1)^2 , \qquad f(x) + 2 = (x + 2)(x - 1)^2 $$
2 maksimum değerine $x = -1$ noktasında ve $x = 2$ ucunda, $-2$ minimum değerine ise $x = 1$ noktasında ve $x = -2$ ucunda ulaşılır. Yalnızca türevin sıfır olduğu noktalara bakan bir yöntem $-1$ ve $1$'i bulur, uçları kaçırır. Burada bunun bir zararı yoktur, ama $[0, 1]$ üzerinde $f(x) = x$ için ekstremumlar yalnızca uçlardadır.
:::

@cor:int-image-interval ile iki teorem, görüntüler hakkında tek bir ifadede birleşir.

::: corollary cor:int-image-closed (Kapalı bir aralığın görüntüsü)
$f$ fonksiyonu $[a, b]$ üzerinde sürekli olsun, minimum değeri $m$ ve maksimum değeri $M$ olsun. O zaman $f([a, b]) = [m, M]$ olur.
:::

::: proof
$m$ ve $M$'nin tanımı gereğince değerler $[m, M]$ içinde yer alır. $m$ ve $M$'nin ikisi de değerdir ve $d$ ile $c$ noktaları arasındaki aralığa uygulanan @thm:intermediate-value gereğince aradaki her sayı da bir değerdir.
:::

::: lean cor:int-image-closed
:::

@thm:extreme-value içindeki her varsayım gereklidir; @fig:int-evt-failures, varsayımlardan biri olmadığında neyin bozulduğunu gösterir. Sınırlı olmayan bir aralıkta da sonuç bozulur: $[0, \infty)$ üzerinde $x$ fonksiyonunun maksimumu yoktur. $[0, \infty)$ üzerinde $1/(1 + x^2)$ fonksiyonunun maksimumu 0 noktasında 1'dir ama minimumu yoktur, çünkü değerleri 0'a yaklaşır ve ona hiç ulaşmaz.

::: pitfall pit:int-evt-location
Teorem bir varlık önermesidir. Maksimumun türevin sıfır olduğu bir noktada olduğunu söylemez ve onu bulmak için bir yöntem vermez. $[a, b]$ üzerinde ekstremumlar, $[0, 1]$ üzerinde $x$ için olduğu gibi uçlarda ya da $[-1, 1]$ üzerinde $|x|$ için olduğu gibi $f$ fonksiyonunun türevinin olmadığı noktalarda bulunabilir; $|x|$ fonksiyonunun minimumu 0'dadır. Bölüm 8 üç tür adayı sıralar: uçlar, türevi sıfır olan noktalar ve türevi olmayan noktalar.
:::

::: check chk:int-evt
1. $(-1, 2]$ üzerinde $x^2$ fonksiyonunun bir maksimumu var mı? Bir minimumu var mı? Teorem uygulanır mı?
2. $(0, 1)$ üzerinde hem maksimumu hem minimumu olan sürekli bir fonksiyon verin, bir de ikisi de olmayan bir fonksiyon verin.
3. @thm:extreme-value için verilen ispat, $f$ fonksiyonunun $c$ noktasında sürekli olduğunu nerede kullanır?
:::
