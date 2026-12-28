---
title: Yarı dışbükey ve log-içbükey fonksiyonlar
source: content/C4-optimization/02-convex-functions/07-cvxf-quasiconvex.md
source_hash: "8727e9de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı problemler dışbükey değildir ama dışbükey problemleri kolay yapan özelliklerden birini korur: alt düzey kümeleri dışbükeydir. Bu kısım, böyle fonksiyonların iki sınıfını adlandırır.

## Yarı dışbükey fonksiyonlar

::: definition def:cvxf-quasiconvex (Yarı dışbükey fonksiyon)
Bir $f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ fonksiyonunun bütün alt düzey kümeleri $\{ x : f(x) \le \alpha \}$ dışbükey ise $f$ fonksiyonuna **yarı dışbükey** (quasiconvex) denir.
:::

::: lean def:cvxf-quasiconvex
:::

Her dışbükey fonksiyon, @def:cvxf-sublevel-set tanımından sonraki not gereğince yarı dışbükeydir. Karşıtı doğru değildir. $\mathbb{R}$ üzerinde sürekli bir fonksiyon, ancak ve ancak bir noktaya kadar azalıp ondan sonra artıyorsa ya da monotonsa yarı dışbükeydir (@exr:cvxf-quasiconvex-line). Bu yüzden $\sqrt{\lvert x \rvert}$, $x > 0$ üzerinde $\log x$ ve $\lceil x \rceil$ basamak fonksiyonu yarı dışbükeydir ve hiçbiri dışbükey değildir. @fig:cvxf-quasiconvex içindeki resim, bunlardan ilkini ve alt düzey kümesi olan bir aralığı gösterir.

::: figure fig:cvxf-quasiconvex {fig=c4-cvxf-quasiconvex width=0.95}
(a) $\sqrt{\lvert x \rvert}$ fonksiyonu yarı dışbükeydir: $1$ düzeyindeki alt düzey kümesi $[-1, 1]$ aralığıdır. Dışbükey değildir, çünkü $(0, 0)$ noktasından $(1, 1)$ noktasına çizilen kiriş grafiğin altında kalır. (b) $y > -1$ bölgesinde $f(x, y) = (x + 1) / (y + 1)$ fonksiyonunun düzey eğrileri $(-1, -1)$ noktasından geçen doğrulardır ve her alt düzey kümesi, bölgenin bu doğrulardan birinin bir yanında kalan kısmıdır. $f \le 1$ alt düzey kümesi boyalıdır.
:::

::: proposition prop:cvxf-quasiconvex-max (Yarı dışbükeylik için bir test)
Bir $f$ fonksiyonu ancak ve ancak bütün $x, y$ ve $0 \le t \le 1$ için şu eşitsizlik sağlanıyorsa yarı dışbükeydir:
$$ f((1 - t) x + t y) \le \max \big( f(x), f(y) \big) . $$ {#eq:cvxf-quasiconvex}
:::

::: proof
Alt düzey kümeleri dışbükey olsun ve $\alpha = \max(f(x), f(y))$ alalım. $x$ ve $y$ noktalarının ikisi de $\alpha$ düzeyindeki alt düzey kümesinde yer alır, bu yüzden $(1 - t) x + t y$ noktası da bu kümededir. Tersine, @eq:cvxf-quasiconvex sağlanıyorsa ve $f(x), f(y) \le \alpha$ ise $f((1 - t) x + t y) \le \alpha$ olur.
:::

::: lean prop:cvxf-quasiconvex-max
:::

Yarı dışbükey bir fonksiyonun, $\lceil x \rceil$ fonksiyonunun düz bir kısmında olduğu gibi, global olmayan yerel minimum noktaları olabilir. Ayrıca $x^3$ fonksiyonunun $0$ noktasında olduğu gibi, $\nabla f(x) = 0$ olduğu hâlde minimum noktası olmayan noktaları da olabilir. Bu yüzden @sec:cvxf-first-order kısmındaki birinci mertebeden teori buraya aktarılamaz. Her $\alpha$ için “$f(x) \le \alpha$ olan bir $x$ var mı?” sorusu bir dışbükey olurluluk problemidir. Bu durumda $\alpha$ üzerinde ikiye bölme yöntemi $\min f$ değerini bulur: $\alpha$ düzeyindeki küme boşsa minimum $\alpha$'dan büyüktür, değilse en çok $\alpha$'dır.

$c^{\mathsf T} x + d > 0$ yarı uzayında $f(x) = (a^{\mathsf T} x + b) / (c^{\mathsf T} x + d)$ doğrusal kesirli fonksiyonu başlıca örnektir. Onun $\alpha$ düzeyindeki alt düzey kümesi şudur:
$$ \{ x : a^{\mathsf T} x + b \le \alpha (c^{\mathsf T} x + d) , \ c^{\mathsf T} x + d > 0 \} , $$
yani iki yarı uzayın kesişimi; dolayısıyla dışbükeydir. Aynısı üst düzey kümeleri için de geçerlidir, bu yüzden hem $f$ hem $-f$ yarı dışbükeydir. Bu fonksiyonun bir çokyüzlü üzerinde minimizasyonu, değişken değiştirildikten sonra bir doğrusal programa dönüşür (@exr:cvxf-linear-fractional).

## Log-içbükey fonksiyonlar

::: definition def:cvxf-log-concave (Log-içbükey fonksiyon)
$\log f$ içbükey ise, $\log 0 = -\infty$ alınarak, $f \colon \mathbb{R}^n \to [0, \infty)$ fonksiyonuna **log-içbükey** (log-concave) denir. Denk olarak, bütün $x, y$ ve $0 \le t \le 1$ için şu eşitsizlik geçerlidir:
$$ f((1 - t) x + t y) \ge f(x)^{1 - t} f(y)^t . $$ {#eq:cvxf-log-concave}
:::

::: lean def:cvxf-log-concave
:::

Yani $-\log f$ dışbükeyse $f$ log-içbükeydir. O zaman $-\log f$ yarı dışbükeydir ve $f$ fonksiyonunun üst düzey kümeleri $\{ x : f(x) \ge \alpha \}$ dışbükeydir. Örnekler:

1. Standart normal dağılımın yoğunluğu $e^{-\lVert x \rVert^2 / 2} / (2\pi)^{n/2}$ log-içbükeydir, çünkü onun $-\log$ değeri bir sabit artı $\frac12 \lVert x \rVert^2$ olur. Daha genel olarak her dışbükey $g$ için $e^{-g}$ log-içbükeydir.
2. Dışbükey bir kümenin $\mathbf{1}_C$ gösterge fonksiyonu, yani $C$ üzerinde $1$ ve dışında $0$ olan fonksiyon, log-içbükeydir: $-\log \mathbf{1}_C = \iota_C$.
3. Lojistik fonksiyon $\sigma(u) = 1 / (1 + e^{-u})$ log-içbükeydir, çünkü $-\log \sigma(u) = \log(1 + e^{-u})$ dışbükeydir.
4. Log-içbükey fonksiyonların çarpımları log-içbükeydir, çünkü logaritmalar toplanır.

Log-içbükey fonksiyonların toplamı log-içbükey olmak zorunda değildir: merkezleri birbirinden uzak iki normal yoğunluğun toplamının iki tepesi vardır ve üst düzey kümeleri dışbükey değildir. Daha derin bir sonuç Prékopa teoremidir: $f(x, y)$, $\mathbb{R}^n \times \mathbb{R}^m$ üzerinde log-içbükeyse $\int f(x, y) \, dy$ fonksiyonu $x$ değişkenine göre log-içbükeydir [@boyd2004, Kısım 3.5].

::: check chk:cvxf-quasiconvex
$f(x) = x_1 x_2$ fonksiyonu $\mathbb{R}^2$ üzerinde yarı dışbükey midir? $x_1, x_2 > 0$ bölgesinde yarı dışbükey midir? Orada log-içbükey midir?
:::
