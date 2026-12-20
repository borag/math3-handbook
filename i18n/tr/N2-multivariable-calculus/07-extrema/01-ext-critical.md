---
title: Kritik noktalar
source: content/N2-multivariable-calculus/07-extrema/01-ext-critical.md
source_hash: "8833178c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U \subseteq \mathbb{R}^n$ açık bir küme ve $f \colon U \to \mathbb{R}$ olsun. N1'in sözcükleri, mutlak değerin yerine norm konarak aynen geçerlidir (@def:local-maximum, @def:local-minimum). $\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$ koşulunu sağlayan her $\mathbf{x} \in U$ için $f(\mathbf{x}) \le f(\mathbf{a})$ olacak biçimde bir $\delta > 0$ varsa, $f$ fonksiyonunun $\mathbf{a} \in U$ noktasında bir yerel maksimumu vardır. Bu $\mathbf{x} \ne \mathbf{a}$ noktaları için $f(\mathbf{x}) < f(\mathbf{a})$ ise $f$ fonksiyonunun orada kesin bir yerel maksimumu vardır. Yerel minimumlar eşitsizlikler ters çevrilerek aynı biçimde tanımlanır; yerel ekstremum ise bir yerel maksimum ya da bir yerel minimumdur. Global maksimum, tanım kümesindeki her $\mathbf{x}$ için $f(\mathbf{x}) \le f(\mathbf{a})$ olan bir $\mathbf{a}$ noktasıdır.

## Birden çok değişkende Fermat kuralı

$f$ fonksiyonunun $\mathbf{a}$ noktasında bir yerel maksimumu varsa, tek değişkenli $t \mapsto f(\mathbf{a} + t\mathbf{e}_i)$ fonksiyonunun $t = 0$ noktasında bir yerel maksimumu vardır. O zaman N1'deki Fermat kuralı bu fonksiyonun türevini sıfır yapar ve bu türev, $f$ fonksiyonunun bir kısmi türevidir.

::: theorem thm:fermat-rn ($\mathbb{R}^n$ içinde Fermat kuralı)
$U \subseteq \mathbb{R}^n$ açık bir küme olsun, $f \colon U \to \mathbb{R}$ olsun ve $f$ fonksiyonunun $\mathbf{a} \in U$ noktasında bir yerel ekstremumu olsun.

1. $\partial_i f(\mathbf{a})$ kısmi türevi varsa, $\partial_i f(\mathbf{a}) = 0$ olur.
2. $f$ fonksiyonu $\mathbf{a}$ noktasında türevlenebilir ise $\nabla f(\mathbf{a}) = \mathbf{0}$ olur ve her birim vektör $\mathbf{u}$ için $D_{\mathbf{u}} f(\mathbf{a})$ yönlü türevi sıfırdır.
:::

::: proof
$f$ fonksiyonunun $\mathbf{a}$ noktasında, $\delta$ sayısıyla bir yerel maksimumu olsun. $U$ açık olduğundan $B(\mathbf{a}, r) \subseteq U$ olacak biçimde bir $r > 0$ vardır ve $r \le \delta$ alabiliriz. $|t| < r$ için $g(t) = f(\mathbf{a} + t\mathbf{e}_i)$ olsun. $\mathbf{a} + t\mathbf{e}_i$ noktasının $\mathbf{a}$ noktasına uzaklığı $|t|$ olduğundan, $|t| < r$ için $g(t) \le g(0)$ olur. Yani $g$ fonksiyonunun, aralığının iç noktası olan 0 noktasında bir yerel maksimumu vardır. $g'(0)$ türevi, $\big(f(\mathbf{a} + t\mathbf{e}_i) - f(\mathbf{a})\big)/t$ ifadesinin limitidir ve bu limit $\partial_i f(\mathbf{a})$ değerine eşittir (@def:partial-derivative). Fermat kuralı (@thm:fermat-extremum) gereğince $g'(0) = 0$ olur. Bu, 1. maddedir.

$f$ fonksiyonu $\mathbf{a}$ noktasında türevlenebilir ise bütün kısmi türevler orada vardır ve bunlar $\nabla f(\mathbf{a})$ vektörünün bileşenleridir (@def:gradient). 1. madde gereğince hepsi sıfırdır. O zaman $D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = 0$ olur. Bir yerel minimumda aynı akıl yürütmeyi $-f$ fonksiyonuna uygulayın.
:::

::: lean thm:fermat-rn
:::

Teorem, yerel ekstremumlar için kısa bir aday listesi verir. N1'deki gibi bu noktalara bir ad verelim.

::: definition def:critical-point (Kritik nokta)
$U \subseteq \mathbb{R}^n$ açık bir küme olsun ve $f \colon U \to \mathbb{R}$ fonksiyonu $\mathbf{a} \in U$ noktasında türevlenebilir olsun. $\nabla f(\mathbf{a}) = \mathbf{0}$ ise $\mathbf{a}$ noktasına $f$ fonksiyonunun bir **kritik nokta**sı (critical point) denir. O zaman $f(\mathbf{a})$ değerine $f$ fonksiyonunun bir kritik değeri denir.
:::

Yani $f$ fonksiyonunun türevlenebilir olduğu ve bir yerel ekstremumu bulunduğu nokta bir kritik noktadır. Kritik noktaları bulmak için $n$ bilinmeyenli $n$ denklemden oluşan $\partial_1 f = 0, \dots, \partial_n f = 0$ sistemini çözersiniz. Sistem çoğu zaman doğrusal değildir ve genel bir yöntem yoktur. Yapabildiğiniz yerde çarpanlara ayırın ve bir denklemi kullanarak diğerlerinden bir bilinmeyeni yok edin.

::: example ex:ext-four-critical (Dört kritik nokta)
$\mathbb{R}^2$ üzerinde $f(x, y) = x^3 - 3x + y^3 - 3y$ olsun. O zaman şu olur:
$$ \nabla f(x, y) = (3x^2 - 3, \ 3y^2 - 3) , $$
Bu vektör ancak ve ancak $x = \pm 1$ ve $y = \pm 1$ ise sıfırdır. Yani $f$ fonksiyonunun dört kritik noktası vardır ve bu noktalardaki değerler şunlardır:
$$ f(1, 1) = -4, \qquad f(-1, -1) = 4, \qquad f(1, -1) = f(-1, 1) = 0 . $$
Burada $g(t) = t^3 - 3t$ için $f(x, y) = g(x) + g(y)$ yazılır ve $g$ fonksiyonunun $t = 1$ noktasında $-2$ yerel minimumu, $t = -1$ noktasında $2$ yerel maksimumu vardır. $(1, 1)$ yakınında iki terim de en az $-2$ olduğundan, $f$ fonksiyonunun orada $-4$ yerel minimumu vardır. Aynı biçimde $f$ fonksiyonunun $(-1, -1)$ noktasında $4$ yerel maksimumu vardır. $(1, -1)$ noktasında $f(x, -1) = g(x) + 2$ fonksiyonunun $x = 1$ noktasında bir yerel minimumu vardır, ama $f(1, y) = -2 + g(y)$ fonksiyonunun $y = -1$ noktasında bir yerel maksimumu vardır. Yani $(1, -1)$ yakınında $f(1, -1)$ değerinden hem büyük hem küçük değerler vardır ve $f$ fonksiyonunun orada yerel ekstremumu yoktur. Aynısı $(-1, 1)$ için de geçerlidir. @fig:ext-critical-points içindeki resim grafiği ve düzey eğrilerini gösterir.

Dört noktanın hiçbiri global ekstremum değildir: $f(x, 0) = x^3 - 3x$, $x \to \infty$ iken $+\infty$'a, $x \to -\infty$ iken $-\infty$'a ıraksar.
:::

Düzey eğrileri kritik noktaların türlerini birbirinden ayırır. Bir yerel minimum ya da maksimum yakınında düzey eğrileri noktanın çevresinde küçük kapalı eğrilerdir. Diğer iki noktanın yakınında, noktadan geçen düzey eğrisi kendini keser ve kolları arasındaki dört bölge sırayla kritik değerin üstünde ve altında kalır.

::: example ex:ext-box (Yüzeyi en az olan bir kutu)
Kapaksız açık bir kutunun hacmi 32'dir. Tabanı $x$ çarpı $y$, yüksekliği $z = 32/(xy)$ olsun. Tabanının ve dört yan yüzünün alanı şudur:
$$ S(x, y) = xy + 2xz + 2yz = xy + \frac{64}{x} + \frac{64}{y} , \qquad x, y > 0 . $$
Kritik noktalar şu denklemlerin çözümleridir:
$$ \frac{\partial S}{\partial x} = y - \frac{64}{x^2} = 0, \qquad \frac{\partial S}{\partial y} = x - \frac{64}{y^2} = 0 . $$
İlk denklem $y = 64/x^2$ verir. Bunu ikinci denklemde yerine koyun: $x = 64 x^4 / 4096 = x^4/64$, yani $x^3 = 64$ ve $x = 4$ olur. O zaman $y = 4$ ve $z = 2$ olur, $S(4, 4) = 16 + 16 + 16 = 48$ bulunur. Yani $(4, 4)$ tek kritik noktadır. @sec:ext-second-test kısmında bunun bir yerel minimum olduğu, @sec:ext-compact kısmında ise global minimum olduğu gösterilir.
:::

::: pitfall pit:ext-critical-not-extremum
Fermat kuralı yalnızca bir yönde işler. Bir kritik nokta ekstremum olmak zorunda değildir: @ex:ext-four-critical örneğindeki $(1, -1)$ ve $(-1, 1)$ noktaları kritiktir ve $f$ fonksiyonunun orada yerel ekstremumu yoktur. Ayrıca bir ekstremum da iki durumda kritik nokta olmayabilir. Birincisi, $f$ orada türevlenebilir olmayabilir: $\lVert \mathbf{x} \rVert$ fonksiyonunun minimumu $\mathbf{0}$ noktasındadır ve orada kısmi türevleri yoktur. İkincisi, nokta tanım kümesinin sınırında olabilir: kapalı birim dairede $f(x, y) = x$ fonksiyonunun maksimumu $(1, 0)$ noktasındadır, ama orada $\nabla f = (1, 0)$ olur. Teorem açık bir $U$ kümesi ister, çünkü böylece $f$ fonksiyonu her eksen boyunca $\mathbf{a}$ noktasının iki yanında test edilebilir.
:::

::: check chk:ext-critical
1. $f(x, y) = x^2 + xy + y^2 - 3y$ fonksiyonunun kritik noktalarını ve orada $f$ fonksiyonunun değerini bulun.
2. $f(x, y) = 2x - y + 5$ fonksiyonunun $\mathbb{R}^2$ üzerinde neden yerel ekstremumu yoktur?
:::
