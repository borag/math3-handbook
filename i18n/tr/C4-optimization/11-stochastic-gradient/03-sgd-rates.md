---
title: "Yakınsama hızları"
source: content/C4-optimization/11-stochastic-gradient/03-sgd-rates.md
source_hash: "eed792fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ortalama örneğinin kesin formülleri vardır. Genel bir dışbükey sonlu toplam için sınırları, Bölüm 10'daki alt gradyan yönteminde kullandığımız araçla ispatlarız: bir adım, $x^*$'a uzaklığın karesini denetimli bir miktarda değiştirir.

## Bir adım

Stokastik gradyanların normlarının karelerinin ortalaması üzerinde, çalıştırma boyunca geçerli olan bir sınır varsayarız:
$$ \mathbb{E} \lVert \nabla f_{i_k}(x_k) \rVert^2 \le G^2 \quad \text{şu değerlerin her biri için: } k . $$ {#eq:sgd-bounded}
@eq:sgd-variance-shortcut gereğince sol taraf $\mathbb{E} \lVert \nabla f(x_k) \rVert^2 + \mathbb{E}\, \sigma^2(x_k)$'dir: sınır hem gradyanı hem gürültüyü kapsar. Kuvvetli dışbükey bir $f$ için $\lVert \nabla f(x) \rVert \ge \mu \lVert x - x^* \rVert$ olur, bu yüzden @eq:sgd-bounded, $\mathbb{R}^d$'nin bütün noktaları için sağlanamaz. Yinelemeler sınırlı bir kümede kaldığında, örneğin her yineleme $x^*$'ı içeren bir yuvara izdüşürüldüğünde sağlanır. İzdüşüm $x^*$'a uzaklığı artırmaz (@prop:cvxs-nonexpansive), bu yüzden aşağıdaki ispatlar onunla da geçerlidir.

::: proposition prop:sgd-one-step (SGD'nin bir adımı) {lean="none: the claim is about expected values over random index sequences, which needs probability that is long to set up in Lean"}
$f$, @eq:sgd-finite-sum biçiminde, bir $x^*$ minimum noktası olan sonlu bir toplam olsun ve @eq:sgd-step ile verilen SGD'yi çalıştırın. O zaman
$$ \mathbb{E} \lVert x_{k+1} - x^* \rVert^2 = \mathbb{E} \lVert x_k - x^* \rVert^2 - 2 \alpha_k \mathbb{E} \langle \nabla f(x_k), x_k - x^* \rangle + \alpha_k^2 \mathbb{E} \lVert \nabla f_{i_k}(x_k) \rVert^2 . $$ {#eq:sgd-one-step-identity}
$f$ dışbükeyse ve @eq:sgd-bounded sağlanıyorsa
$$ \mathbb{E} \lVert x_{k+1} - x^* \rVert^2 \le \mathbb{E} \lVert x_k - x^* \rVert^2 - 2 \alpha_k \big( \mathbb{E} f(x_k) - f^* \big) + \alpha_k^2 G^2 . $$ {#eq:sgd-one-step}
$f$, $\mu$ modülüyle kuvvetli dışbükeyse ve @eq:sgd-bounded sağlanıyorsa
$$ \mathbb{E} \lVert x_{k+1} - x^* \rVert^2 \le (1 - 2 \alpha_k \mu) \, \mathbb{E} \lVert x_k - x^* \rVert^2 + \alpha_k^2 G^2 . $$ {#eq:sgd-one-step-strong}
:::

::: proof
$g_k = \nabla f_{i_k}(x_k)$ ile $\lVert x_k - \alpha_k g_k - x^* \rVert^2$ ifadesini açın:
$$ \lVert x_{k+1} - x^* \rVert^2 = \lVert x_k - x^* \rVert^2 - 2 \alpha_k \langle g_k, x_k - x^* \rangle + \alpha_k^2 \lVert g_k \rVert^2 . $$
Ortalama alın. $x_k - x^*$ vektörü yalnızca $i_0, \dots, i_{k-1}$ indislerine bağlıdır, bu yüzden @eq:sgd-last-index ortadaki terimde $g_k$ yerine $\nabla f(x_k)$ koyar. Bu, @eq:sgd-one-step-identity eşitliğini verir. Dışbükey bir $f$ için, $x_k$'de $x^*$ noktasıyla yazılan @eq:cvxf-first-order birinci mertebe koşulu $\langle \nabla f(x_k), x_k - x^* \rangle \ge f(x_k) - f^*$ verir ve bu @eq:sgd-one-step eşitsizliğini verir. Kuvvetli dışbükey bir $f$ için @eq:cvxf-strong-lower eşitsizliğini $x$'te $x^*$ noktasıyla ve $x^*$'da $x$ noktasıyla yazıp toplayın. $\nabla f(x^*) = 0$ olduğundan bu, $\langle \nabla f(x), x - x^* \rangle \ge \mu \lVert x - x^* \rVert^2$ verir ve @eq:sgd-one-step-strong elde edilir.
:::

@eq:sgd-one-step eşitsizliği, alt gradyan yönteminin @eq:prox-subgradient-one-step eşitsizliğidir; yalnızca sayıların yerinde ortalamalar vardır. Ortadaki terim yinelemeyi $\alpha_k$ ile orantılı olarak $x^*$'a doğru çeker, son terim ise $\alpha_k^2$ ile orantılı olarak ondan uzağa iter.

## Dışbükey fonksiyonlar

::: theorem thm:sgd-convex-rate (Dışbükey fonksiyonlar için SGD'nin hızı) {lean="none: Mathlib has no convergence rates for stochastic gradient descent"}
$f$, bir $x^*$ minimum noktası olan dışbükey bir sonlu toplam olsun, $\lVert x_0 - x^* \rVert \le R$ olsun ve @eq:sgd-bounded sağlansın. Bir $K$ adım sayısı sabitleyin, SGD'yi $\alpha = R/(G \sqrt{K})$ sabit adımıyla çalıştırın ve $\bar x_K = \frac1K (x_0 + \dots + x_{K-1})$ olsun. O zaman
$$ \mathbb{E} f(\bar x_K) - f^* \le \frac{RG}{\sqrt{K}} . $$ {#eq:sgd-convex-rate}
:::

İspatın planı iki adımdan oluşur; ayrıntılar @exr:sgd-convex-rate-proof alıştırmasında istenir.

1. @eq:sgd-one-step eşitsizliğini $k = 0, \dots, K - 1$ üzerinden toplayın. Uzaklıklar teleskopik olarak sadeleşir ve $\mathbb{E} \lVert x_K - x^* \rVert^2 \ge 0$ ile toplam, $\frac1K \sum_k (\mathbb{E} f(x_k) - f^*) \le R^2/(2 \alpha K) + \alpha G^2/2$ verir. $\alpha$ adımı iki terimi de $RG/(2\sqrt{K})$'ye eşit yapar.
2. @eq:cvxf-jensen Jensen eşitsizliği gereğince her çalıştırmada $f(\bar x_K) \le \frac1K \sum_k f(x_k)$ olur. Çalıştırmalar üzerinden ortalama alın.

Sınır, @thm:prox-subgradient-rate teoremindeki sınırdır. Yöntem en iyi yinelemeyi değil, yinelemelerinin ortalamasını döndürür, çünkü $f(x_k)$ değerlerini hesaplamak $f$'nin gradyanını hesaplamak kadar pahalıdır. Nemirovski ve Yudin, yalnızca stokastik gradyanları gören hiçbir yöntemin bu problem sınıfında $RG/\sqrt{K}$ mertebesini geçemeyeceğini gösterdi [@nemirovski1983].

Bölüm 10'dan farkı maliyettedir. $\varepsilon$ farkına ulaşmak için SGD'ye $(RG/\varepsilon)^2$ terim gradyanı gerekir ve bu sayı $n$'ye bağlı değildir. L-pürüzsüz bir $f$ üzerinde gradyan inişine, her biri $n$ terim gradyanı tutan $LR^2/(2\varepsilon)$ adım gerekir (@thm:gdes-convex-rate). $n$ büyük ve $\varepsilon$ orta büyüklükte olduğunda SGD daha ucuzdur. Öğrenmede durum budur: ampirik risk, bütün veriler üzerindeki ortalama kaybın $1/\sqrt{n}$ mertebesinde hatası olan bir kestirimidir ve daha küçük bir $\varepsilon$ az şey kazandırır [@bottou2018].

## Kuvvetli dışbükey fonksiyonlar

Kuvvetli dışbükey bir $f$ için adımlar, ortalama örneğinde olduğu üzere, $1/k$ gibi küçülebilir.

::: theorem thm:sgd-strong-rate (Kuvvetli dışbükey fonksiyonlar için SGD'nin hızı) {lean="none: Mathlib has no convergence rates for stochastic gradient descent"}
$f$, $\mu$ modülüyle kuvvetli dışbükey olan ve minimum noktası $x^*$ olan sonlu bir toplam olsun ve @eq:sgd-bounded sağlansın. SGD'yi, bir $k_0 \ge 1$ sayısı için $\alpha_k = 1/\big(\mu (k + k_0)\big)$ adımlarıyla çalıştırın. O zaman her $k \ge 1$ için
$$ \mathbb{E} \lVert x_k - x^* \rVert^2 \le \frac{C}{k + k_0 - 1} , \qquad C = \max\Big( (k_0 - 1) \lVert x_0 - x^* \rVert^2 , \frac{G^2}{\mu^2} \Big) . $$ {#eq:sgd-strong-rate}
$k_0 = 1$ için sınır $G^2/(\mu^2 k)$'dir. $f$ ayrıca L-pürüzsüzse $\mathbb{E} f(x_k) - f^* \le \frac{L}{2} \mathbb{E} \lVert x_k - x^* \rVert^2$ olur.
:::

İspatın planı (ayrıntılar @exr:sgd-strong-rate-proof alıştırmasında):

1. $E_k = \mathbb{E} \lVert x_k - x^* \rVert^2$ ve $t = k + k_0$ olsun. O zaman @eq:sgd-one-step-strong, $E_{k+1} \le (1 - 2/t) E_k + G^2/(\mu^2 t^2)$ biçimini alır. $t < 2$ için ilk katsayı negatiftir ve $E_{k+1} \le G^2/(\mu^2 t^2) \le C/t$ sınırı çıkar. Bu, $k_0 < 2$ olduğunda ilk adımı kapsar.
2. $t \ge 2$ için $E_k \le C/(t - 1)$ varsayın; $k_0 > 1$ olduğunda bu $k = 0$ için geçerlidir. O zaman $E_{k+1} \le C \big( \frac{t-2}{t(t-1)} + \frac{1}{t^2} \big)$ olur ve $\frac{t-2}{t-1} + \frac1t \le 1$ eşitsizliği $E_{k+1} \le C/t$ verir. Fark üzerindeki sınır, $\nabla f(x^*) = 0$ olan $x^*$ noktasında @eq:cvxf-descent eşitsizliğinden çıkar.

$1/k$ hızı dışbükey durumdaki $1/\sqrt{k}$'den iyidir ama $\mu$'yü gerektirir. $\theta \mu < \frac12$ olan bir $\theta/(k + 1)$ adımı, yalnızca $k^{-2\theta\mu}$ gibi düşen bir hata verebilir. @sec:sgd-minibatch kısmındaki gibi ortalama alınarak kullanılan daha uzun adımlar bunu önler [@nemirovski2009]. @exr:sgd-fragile-steps, ortalama örneğinde bu yavaş hızı hesaplar.

## Sabit adımlar

Sabit bir adım yakınsamaz ama uygulamada yaygın seçim odur.

::: theorem thm:sgd-constant-step (Sabit adımlı SGD) {lean="none: Mathlib has no convergence rates for stochastic gradient descent"}
$f$, $\mu$ modülüyle kuvvetli dışbükey olan ve minimum noktası $x^*$ olan sonlu bir toplam olsun ve @eq:sgd-bounded sağlansın. SGD'yi sabit bir $0 < \alpha \le 1/(2\mu)$ adımıyla çalıştırın. O zaman her $k \ge 0$ için
$$ \mathbb{E} \lVert x_k - x^* \rVert^2 \le (1 - 2 \alpha \mu)^k \lVert x_0 - x^* \rVert^2 + \frac{\alpha G^2}{2 \mu} . $$ {#eq:sgd-constant-step}
:::

İspatın planı (ayrıntılar @exr:sgd-constant-step-proof alıştırmasında):

1. $\alpha G^2/(2\mu)$ sayısı $E \mapsto (1 - 2\alpha\mu) E + \alpha^2 G^2$ dönüşümünün sabit noktasıdır. Onu @eq:sgd-one-step-strong eşitsizliğinin iki tarafından çıkarın.
2. $1 - 2\alpha\mu$ katsayısı $[0, 1)$ içindedir, bu yüzden aradaki fark her adımda bu çarpanla küçülür. Tümevarım @eq:sgd-constant-step eşitsizliğini verir.

Bu, ortalama örneğindeki resimdir: doğrusal bir evre, ardından $\alpha$ ile orantılı bir taban. @fig:sgd-rates içindeki resim bunu @fig:sgd-opening içindeki en küçük kareler problemi üzerinde gösterir. Daha küçük sabit adım tabanına yaklaşık on kat geç ulaşır ve $0.1$'den başlayan $1/\big(\mu (k + 480)\big)$ adımları @thm:sgd-strong-rate teoremindeki $1/k$ hızını izler.

::: figure fig:sgd-rates {fig=c4-sgd-rates width=1}
@fig:sgd-opening içindeki en küçük kareler probleminde SGD'nin $100$ çalıştırması üzerinden $\mathbb{E} f(x_k) - f^*$ ortalama farkı, logaritmik ölçeklerde $k$'ye karşı. $0.1$ sabit adımı $2.0 \cdot 10^{-3}$ yakınında, $0.01$ adımı $2.0 \cdot 10^{-4}$ yakınında durur. $\alpha_k = 1/\big(\mu (k + 480)\big)$ adımları $k = 10^3$, $10^4$ ve $10^5$ için $3.8 \cdot 10^{-3}$, $1.34 \cdot 10^{-4}$ ve $1.19 \cdot 10^{-5}$ farklarını verir. Kesikli çizginin eğimi, $1/k$ hızının eğimi olan $-1$'dir.
:::

Sabit bir adımla $\mathbb{E} \lVert x_k - x^* \rVert^2 \le \varepsilon$ koşuluna ulaşmak için $\alpha = \varepsilon \mu/G^2$ seçin, böylece taban $\varepsilon/2$ olur. Bu yaklaşık $\frac{G^2}{2\mu^2 \varepsilon} \log \frac{2 \lVert x_0 - x^* \rVert^2}{\varepsilon}$ adım ister. Gradyan inişine, her biri $n$ gradyan tutan yaklaşık $\frac{L}{\mu} \log \frac{1}{\varepsilon}$ adım gerekir (@thm:gdes-strong-rate). Küçük bir $\varepsilon$ için onun logaritması, @fig:sgd-opening içindeki gibi, SGD'nin $1/\varepsilon$'una üstün gelir.

::: check chk:sgd-rates
@thm:sgd-convex-rate içinde $R = 1$ ve $G = 10$ olsun. Kaç adım $0.01$ sınırını verir ve adım uzunluğu nedir? $k_0 = 1$ ile @thm:sgd-strong-rate içinde $\mu = 0.1$ ve $G = 1$ olsun. Kaç adımdan sonra $\mathbb{E} \lVert x_k - x^* \rVert^2 \le 0.01$ olur? @thm:sgd-constant-step, $\alpha = 1/(2\mu)$ adımı için ne verir?
:::
