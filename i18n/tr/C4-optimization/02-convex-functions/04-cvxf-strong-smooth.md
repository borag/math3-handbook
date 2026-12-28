---
title: Kuvvetli dışbükeylik ve L-pürüzsüzlük
source: content/C4-optimization/02-convex-functions/04-cvxf-strong-smooth.md
source_hash: "69314523"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dışbükeylik, bir fonksiyonun yukarı doğru eğrildiğini söyler ama ne kadar eğrildiğini söylemez. Bölüm 6-8'deki yöntemlerin hızları, $f$ fonksiyonunun eğriliğini alttan ve üstten sınırlayan iki sayıya bağlıdır.

## İki kuadratik sınır

Bu kısımda $f \colon \mathbb{R}^n \to \mathbb{R}$ türevlenebilirdir.

::: definition def:cvxf-strongly-convex (Kuvvetli dışbükey fonksiyon)
$\mu > 0$ olsun. $f(x) - \frac{\mu}{2} \lVert x \rVert^2$ dışbükey ise $f$ fonksiyonuna $\mu$ modülüyle **kuvvetli dışbükey** (strongly convex) denir.
:::

::: lean def:cvxf-strongly-convex
:::

::: definition def:cvxf-l-smooth (L-pürüzsüz fonksiyon)
$L > 0$ olsun. $f$'nin gradyanı $L$ sabitli bir [[lipschitz-map|Lipschitz dönüşümü]] ise, yani her $x, y$ için $\lVert \nabla f(x) - \nabla f(y) \rVert \le L \lVert x - y \rVert$ ise $f$ fonksiyonuna **L-pürüzsüz** (L-smooth) denir.
:::

::: lean def:cvxf-l-smooth
:::

Kuvvetli dışbükey bir fonksiyon kesin dışbükeydir. $\frac{\mu}{2} \lVert x \rVert^2$ fonksiyonunun kendisi $\mu$ modülüyle kuvvetli dışbükeydir ve gradyanı $\mu x$ olduğu için $\mu$-pürüzsüzdür. $\mathbb{R}$ üzerinde $e^x$ fonksiyonu kesin dışbükeydir ama kuvvetli dışbükey değildir, çünkü $e^x - \frac{\mu}{2} x^2$ fonksiyonunun ikinci türevi $e^x - \mu$'dür ve $x < \log \mu$ için negatiftir. $e^x$ L-pürüzsüz de değildir, çünkü $e^x$ her doğrusal fonksiyondan daha hızlı büyür.

::: proposition prop:cvxf-strong-quadratic-bound (Kuadratik alt sınır)
$f$, $\mu$ modülüyle kuvvetli dışbükey olsun. O zaman her $x, y$ için şu eşitsizlik geçerlidir:
$$ f(y) \ge f(x) + \langle \nabla f(x), y - x \rangle + \frac{\mu}{2} \lVert y - x \rVert^2 . $$ {#eq:cvxf-strong-lower}
:::

::: proof
$g(x) = f(x) - \frac{\mu}{2} \lVert x \rVert^2$ fonksiyonu dışbükeydir ve $\nabla g(x) = \nabla f(x) - \mu x$ olur. $g$ için @eq:cvxf-first-order eşitsizliği şunu verir:
$$ f(y) - \frac{\mu}{2} \lVert y \rVert^2 \ge f(x) - \frac{\mu}{2} \lVert x \rVert^2 + \langle \nabla f(x) - \mu x, y - x \rangle . $$
$\lVert y \rVert^2 - \lVert x \rVert^2 - 2 \langle x, y - x \rangle = \lVert y - x \rVert^2$ olduğundan bu, @eq:cvxf-strong-lower eşitsizliğidir.
:::

::: lean prop:cvxf-strong-quadratic-bound
:::

::: theorem thm:cvxf-descent-lemma (İniş lemması)
$f$ L-pürüzsüz olsun. O zaman her $x, y$ için şu eşitsizlik geçerlidir:
$$ f(y) \le f(x) + \langle \nabla f(x), y - x \rangle + \frac{L}{2} \lVert y - x \rVert^2 . $$ {#eq:cvxf-descent}
:::

::: proof
$\varphi(t) = f(x + t(y - x))$ olsun. Bu durumda $\varphi'(t) = \langle \nabla f(x + t(y - x)), y - x \rangle$ olur. Analizin temel teoremine göre şu eşitlik geçerlidir:
$$ f(y) - f(x) - \langle \nabla f(x), y - x \rangle = \int_0^1 \langle \nabla f(x + t(y - x)) - \nabla f(x), y - x \rangle \, dt . $$
Cauchy-Schwarz eşitsizliği ve Lipschitz koşulu gereğince integralin içindeki ifade en çok $L t \lVert y - x \rVert^2$'dir ve $\int_0^1 L t \, dt = \frac{L}{2}$'dir.
:::

::: lean thm:cvxf-descent-lemma
:::

Bu sonuca **iniş lemması** (descent lemma) denir ve dışbükeylik gerektirmez. @fig:cvxf-strong-smooth içindeki resim iki sınırı birlikte gösterir. $\mu$-kuvvetli dışbükey ve L-pürüzsüz bir fonksiyonun grafiği, her $x$ noktasında, ona $x$'te değen ve eğrilikleri $\mu$ ile $L$ olan iki parabolün arasında kalır.

::: figure fig:cvxf-strong-smooth {fig=c4-cvxf-strong-smooth width=0.8}
$f(x) = \log(1 + e^x) + \frac{1}{10} x^2$ fonksiyonu $\mu = 0.2$ ile kuvvetli dışbükey ve $L = 0.45$ ile L-pürüzsüzdür. $x = 1$ noktasında grafiği, @eq:cvxf-strong-lower içindeki alt parabol ile @eq:cvxf-descent içindeki üst parabol arasında kalır. İkisi de grafiğe $x = 1$'de değer ve ikisinin de ortak teğeti orada ince çizilen teğet doğrudur.
:::

Bu ad, @eq:cvxf-descent eşitsizliğinin Bölüm 6'daki kullanımından gelir. Bir gradyan inişi adımı olan $y = x - \frac1L \nabla f(x)$ alın. O zaman şu bulunur:
$$ f(y) \le f(x) - \frac1L \lVert \nabla f(x) \rVert^2 + \frac{1}{2L} \lVert \nabla f(x) \rVert^2 = f(x) - \frac{1}{2L} \lVert \nabla f(x) \rVert^2 . $$ {#eq:cvxf-sufficient-decrease}
Yani her adım $f$ değerini en az $\frac{1}{2L} \lVert \nabla f(x) \rVert^2$ kadar düşürür. Alt sınır, minimuma olan uzaklık için karşılık gelen sonucu verir. @eq:cvxf-strong-lower eşitsizliğinin sağ tarafını $y$ üzerinden minimize edin: minimum $y = x - \frac{1}{\mu} \nabla f(x)$ noktasındadır ve değeri $f(x) - \frac{1}{2\mu} \lVert \nabla f(x) \rVert^2$'dir. Böylece kuvvetli dışbükey bir $f$ için şu geçerlidir:
$$ f(x) - \inf f \le \frac{1}{2\mu} \lVert \nabla f(x) \rVert^2 \qquad \text{şu noktaların her biri için: } x . $$ {#eq:cvxf-pl}
Küçük bir gradyan, minimuma yakın bir değeri garanti eder. @eq:cvxf-sufficient-decrease ve @eq:cvxf-pl birlikte, Bölüm 6'daki gradyan inişinin doğrusal hızını verir: her adım, $f(x) - \inf f$ farkının en az $\mu / L$ kesrini ortadan kaldırır.

Kuvvetli dışbükey bir fonksiyonun tek bir minimum noktası vardır. @eq:cvxf-strong-lower gereğince büyük $y$ için en az $\frac{\mu}{2} \lVert y \rVert^2$ gibi büyür. Bu yüzden koersiftir ve @prop:ext-coercive-min gereğince bir minimumu vardır. Minimum, @prop:cvxf-minimizers gereğince tektir.

## Hesse sınırları

Bir matris eşitsizliğinde $A \preceq B$, $B - A$ matrisinin pozitif yarı tanımlı olduğu anlamına gelir.

::: proposition prop:cvxf-hessian-bounds (Hesse matrisiyle kuvvetli dışbükeylik ve pürüzsüzlük) {lean="none: Mathlib has no Hessian test for convexity in several variables"}
$f$, $C^2$ sınıfından olsun ve $0 < \mu \le L$ olsun.

1. $f$ fonksiyonu ancak ve ancak her $x$ için $\mu I \preceq \nabla^2 f(x)$ ise $\mu$ modülüyle kuvvetli dışbükeydir.
2. $f$ dışbükeyse, ancak ve ancak her $x$ için $\nabla^2 f(x) \preceq L I$ ise L-pürüzsüzdür.
:::

::: proof
1. $f(x) - \frac{\mu}{2} \lVert x \rVert^2$ fonksiyonunun Hesse matrisi $\nabla^2 f(x) - \mu I$'dır. @prop:cvxf-hessian-test önermesini uygulayın.
2. $\nabla^2 f(x) \preceq LI$ olsun. $f$ dışbükey olduğundan $0 \preceq \nabla^2 f(x)$ de geçerlidir. Bu yüzden $\nabla^2 f(x)$ matrisinin özdeğerleri $[0, L]$ aralığındadır ve operatör normu en çok $L$'dir. Türevi $\nabla^2 f$ olan $\nabla f$ dönüşümüne N2'deki ortalama değer eşitsizliğini (@thm:mean-value-inequality) uygularsak $\lVert \nabla f(x) - \nabla f(y) \rVert \le L \lVert x - y \rVert$ buluruz. Tersine, $\nabla f$ L-Lipschitz ise $\lVert \nabla^2 f(x) v \rVert = \lim_{t \to 0} \lVert \nabla f(x + tv) - \nabla f(x) \rVert / t \le L \lVert v \rVert$ olur. Bu yüzden $v^{\mathsf T} \nabla^2 f(x) v \le L \lVert v \rVert^2$ olur.
:::

Simetrik pozitif tanımlı bir $A$ ile $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ kuadratik fonksiyonunda Hesse matrisi her noktada $A$'dır. A1'deki Rayleigh teoremi (@thm:rayleigh) gereğince en iyi sabitler $\mu = \lambda_{\min}(A)$ ve $L = \lambda_{\max}(A)$'dır. Bunların oranı $\kappa = L / \mu$, $A$ matrisinin [[condition-number|koşul sayısıdır]]. `examples/C4/convfn/` içindeki `Smoothness` programı bunları, `examples/C1/eigen` içindeki kuvvet yöntemi ve ters yineleme ile bulur. @fig:cvxf-level-sets içindeki resim, $\frac12 (x^2 + \kappa y^2)$ fonksiyonunun düzey kümelerini gösterir. Bunlar eksen oranı $\sqrt{\kappa}$ olan elipslerdir. Bölüm 6, gradyan inişinin hatayı sabit bir çarpanla küçültmek için yaklaşık $\kappa$ adıma ihtiyaç duyduğunu gösterir. Bölüm 7, bunun yaklaşık $\sqrt{\kappa}$'ya nasıl indirileceğini gösterir.

::: figure fig:cvxf-level-sets {fig=c4-cvxf-level-sets width=0.95}
$\kappa = 1$, $10$ ve $100$ için $\frac12 (x^2 + \kappa y^2) = c$ düzey kümeleri. Burada $\mu = 1$ ve $L = \kappa$'dır. $\kappa = 1$ için çemberler, eksen oranı $\sqrt{10} \approx 3.2$ ve $10$ olan uzun ince elipslere dönüşür. İnce bir elipsin bir noktasındaki gradyan, vadi boyunca değil, vadiyi neredeyse enine kesecek biçimde yönelir.
:::

En küçük kareler, sonraki bölümlerin ana örneğidir. $f(x) = \frac12 \lVert Ax - b \rVert^2$ için Hesse matrisi $A^{\mathsf T} A$'dır ve özdeğerleri $A$'nın tekil değerlerinin kareleridir (@thm:svd). Yani $L = \sigma_{\max}(A)^2$'dir ve $A$ tam sütun rankına sahipse $f$, $\mu = \sigma_{\min}(A)^2$ ile kuvvetli dışbükeydir. Ridge cezası $\frac{\lambda}{2} \lVert x \rVert^2$ terimini ekler. İki sabiti de $\lambda$ kadar yukarı taşır, böylece fonksiyon her $A$ için kuvvetli dışbükey olur ve $\kappa = (\sigma_{\max}^2 + \lambda) / (\sigma_{\min}^2 + \lambda)$ olur. Burada $\sigma_{\min}$, $n$'inci tekil değerdir ve rank $n$'den küçükse $0$'dır. Sayısal doğrusal cebir üzerine olan C3 cildi aynı problemi ayrışımlarla ele alır.

## Ko-koersiflik

Dışbükey ve L-pürüzsüz bir fonksiyonun gradyanı, monotonluktan daha güçlü bir özelliğe sahiptir. Bölüm 6 bunu, kuvvetli dışbükeylik olmadan gradyan inişinin hızını ispatlamak için kullanır.

::: proposition prop:cvxf-cocoercive (Gradyanın ko-koersifliği) {lean="none: the proof needs a chain of bounds on smooth convex functions that Mathlib does not have"}
$f$ dışbükey ve L-pürüzsüz olsun. O zaman her $x, y$ için
$$ \langle \nabla f(x) - \nabla f(y), x - y \rangle \ge \frac1L \lVert \nabla f(x) - \nabla f(y) \rVert^2 . $$ {#eq:cvxf-cocoercive}
:::

::: proof
@exr:cvxf-cocoercive-proof. Fikir şudur: $g(z) = f(z) - \langle \nabla f(x), z \rangle$ fonksiyonu dışbükey ve L-pürüzsüzdür ve minimumu $z = x$ noktasındadır. @eq:cvxf-sufficient-decrease eşitsizliğini $g$'ye $y$ noktasında uygulayın.
:::

::: check chk:cvxf-strong-smooth
$f(x, y) = 2x^2 + 2xy + 2y^2$ olsun. En iyi $\mu$ ve $L$ sabitlerini ve koşul sayısını bulun. $p = (1, 0)$ ve $q = (0, 0)$ noktaları için iniş lemması ne söyler?
:::
