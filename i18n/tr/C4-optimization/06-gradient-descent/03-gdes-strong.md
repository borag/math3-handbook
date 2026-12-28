---
title: Kuvvetli dışbükeylik ve doğrusal yakınsama
source: content/C4-optimization/06-gradient-descent/03-gdes-strong.md
source_hash: "ae37c1e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $f$, $\mu$ modülüyle kuvvetli dışbükey ve L-pürüzsüz bir fonksiyondur ve $0 < \mu \le L$ olur. $\kappa = L / \mu \ge 1$ oranı, $f$'nin [[condition-number|koşul sayısı]]dır; kuadratik bir fonksiyon için bu, Hesse matrisinin koşul sayısıdır. $f$'nin tek bir $x^*$ minimum noktası vardır (@sec:cvxf-strong-smooth). Gradyan inişinin doğrusal yakınsadığını ispatlarız: her ondalık basamak yaklaşık $\kappa$ adım gerektirir.

## Doğrusal hız

::: theorem thm:gdes-strong-rate (Gradyan inişinin doğrusal hızı)
$f$, $\mu$ modülüyle kuvvetli dışbükey ve L-pürüzsüz olsun. $t = 1/L$ sabit adımıyla gradyan inişi her $k \ge 0$ için şunu sağlar:
$$ f(x_k) - f^* \le \Big( 1 - \frac{\mu}{L} \Big)^k \big( f(x_0) - f^* \big) $$ {#eq:gdes-strong-rate}
ve
$$ \lVert x_k - x^* \rVert^2 \le \frac{2}{\mu} \Big( 1 - \frac{\mu}{L} \Big)^k \big( f(x_0) - f^* \big) . $$
:::

::: proof
İspat tek bir adımdan oluşur. @eq:cvxf-sufficient-decrease yeterli azalma eşitsizliğinden ve $\lVert \nabla f(x_k) \rVert^2 \ge 2\mu (f(x_k) - f^*)$ diyen @eq:cvxf-pl eşitsizliğinden şu elde edilir:
$$ f(x_{k+1}) - f^* \le f(x_k) - f^* - \frac{1}{2L} \lVert \nabla f(x_k) \rVert^2 \le \Big( 1 - \frac{\mu}{L} \Big) \big( f(x_k) - f^* \big) . $$
Bunu $k$ kez uygulayın. Uzaklık için, $\nabla f(x^*) = 0$ olan $x^*$ noktasındaki @eq:cvxf-strong-lower alt sınırı $f(x_k) - f^* \ge \frac{\mu}{2} \lVert x_k - x^* \rVert^2$ verir.
:::

::: lean thm:gdes-strong-rate
:::

Tek adımlık eşitsizlik farkı $1 - 1/\kappa$ çarpanıyla küçültür. Bu yüzden $\log(f(x_k) - f^*)$ değerinin $k$'ye karşı çizildiği grafikte sınır, eğimi $\log(1 - 1/\kappa)$ olan bir doğrudur.

İspat, kuvvetli dışbükeyliği yalnızca @eq:cvxf-pl aracılığıyla kullandı. Bu yüzden Polyak'ın gözlemlediği gibi [@polyak1963], aynı satırlar @eq:cvxf-pl eşitsizliğini sağlayan her L-pürüzsüz fonksiyon için, dışbükey olsun olmasın, doğrusal bir hız verir. Bu eşitsizlik [Polyak-Łojasiewicz eşitsizliği]{.idx}dir; @exr:gdes-pl-nonconvex bir örnek verir.

@fig:gdes-linear içindeki resim, @eq:gdes-valley vadisinde hızı gösterir. $t = 1/L = 1/\kappa$ ile @eq:gdes-valley-step dönüşümü ilk adımda $y$'yi yok eder ve $x$'i $1 - 1/\kappa$ ile çarpar. Böylece fark her adımda $(1 - 1/\kappa)^2$ çarpanıyla küçülür. Sonraki önerme bu karenin nedenini açıklar: uzaklık $1 - 1/\kappa$ çarpanıyla küçülür ve kuadratik bir fonksiyonun farkı bir uzaklığın karesidir.

::: figure fig:gdes-linear {fig=c4-gdes-linear width=0.8}
$t = 1/L$ ile gradyan inişinin, $\frac12 (x^2 + \kappa y^2)$ üzerinde $(1, 1)$ noktasından başlayarak elde ettiği $f(x_k) - f^*$ farkı. $\kappa = 10$, $100$ ve $1000$ için, logaritmik ölçekte ve $k = 1$'den itibaren çizilmiştir. Üç doğrunun adım başına eğimleri $2 \log_{10}(1 - 1/\kappa)$ değeridir: yaklaşık $-0.092$, $-0.0087$ ve $-0.00087$. Koşul sayısı on katına çıkınca basamak başına adım sayısı da yaklaşık on katına çıkar. $\kappa = 100$ için fark, $k = 653$'te $10^{-6}$'nın altına düşer.
:::

## Bir büzülme dönüşümü olarak adım

$C^2$ sınıfından bir fonksiyon için gradyan inişinin adımı, $\mathbb{R}^n$ üzerinde bir [[metric-contraction|büzülme dönüşümü]]dür ve Banach'ın sabit nokta teoremi (@thm:cmap-banach) uzaklığın hızını verir.

::: proposition prop:gdes-contraction (Gradyan inişinin adımı bir büzülme dönüşümüdür) {lean="none: Mathlib has no Hessian bounds for functions of several variables"}
$f$, $C^2$ sınıfından olsun ve her $x$ için $\mu I \preceq \nabla^2 f(x) \preceq L I$ sağlansın; burada $0 < \mu \le L$ olsun. $t > 0$ için $T(x) = x - t \nabla f(x)$ olsun. O zaman $T$, şu sabitle Lipschitz'tir:
$$ q(t) = \max \big( \lvert 1 - t\mu \rvert , \lvert 1 - tL \rvert \big) . $$ {#eq:gdes-contraction-factor}
$0 < t < 2/L$ için $q(t) < 1$ olur ve $t$ adımıyla gradyan inişinin yinelemeleri şunu sağlar:
$$ \lVert x_k - x^* \rVert \le q(t)^k \lVert x_0 - x^* \rVert . $$
:::

::: proof
$T$'nin türevi $DT(x) = I - t \nabla^2 f(x)$'tir. Bu simetrik bir matristir ve özdeğerleri, $\nabla^2 f(x)$'in $[\mu, L]$ aralığındaki $\lambda$ özdeğerleri için $1 - t\lambda$ olur. $\lambda \mapsto \lvert 1 - t\lambda \rvert$ fonksiyonu dışbükeydir, bu yüzden $[\mu, L]$ üzerinde en büyük değerini bir uçta alır. Dolayısıyla $DT(x)$'in operatör normu, yani en büyük $\lvert 1 - t\lambda \rvert$, en çok $q(t)$'dir. Ortalama değer eşitsizliği (@thm:mean-value-inequality) gereğince $\lVert T(x) - T(y) \rVert \le q(t) \lVert x - y \rVert$ olur.

$0 < t < 2/L$ için $-1 < 1 - tL \le 1 - t\mu < 1$ olduğundan $q(t) < 1$ olur. O zaman $T$, tam metrik uzay olan $\mathbb{R}^n$ üzerinde bir büzülme dönüşümüdür. $\nabla f(x^*) = 0$ olduğundan $x^*$, $T$'nin bir sabit noktasıdır. Böylece $\lVert x_{k+1} - x^* \rVert = \lVert T(x_k) - T(x^*) \rVert \le q(t) \lVert x_k - x^* \rVert$ olur ve bunu $k$ kez uygularız. @thm:cmap-banach gereğince $x^*$ tek sabit noktadır ve yinelemeler her başlangıçtan ona yakınsar.
:::

$q(t)$ sabiti iyileştirilemez: vadide @eq:gdes-valley-step dönüşümü koordinatları $1 - t$ ve $1 - \kappa t$ ile çarpar, bu yüzden $q(t)$ değerine bir eksen boyunca ulaşılır. En büyük özdeğeri $L$ olan kuadratik bir fonksiyon için $t > 2/L$ olduğunda, @fig:gdes-step-sizes içindeki gibi yinelemeler hemen her başlangıçtan ıraksar; @exr:gdes-quadratic-steps bunu ispatlar.

## En iyi sabit adım

::: proposition prop:gdes-optimal-step (En iyi sabit adım)
@eq:gdes-contraction-factor içindeki $q(t)$ çarpanı en küçük değerini $t = 2/(\mu + L)$ noktasında alır; orada şu eşitlik geçerlidir:
$$ q \Big( \frac{2}{\mu + L} \Big) = \frac{L - \mu}{L + \mu} = \frac{\kappa - 1}{\kappa + 1} . $$
Dolayısıyla @prop:gdes-contraction önermesinin varsayımları altında, $2/(\mu + L)$ adımıyla gradyan inişi $\lVert x_k - x^* \rVert \le \big( \frac{\kappa - 1}{\kappa + 1} \big)^k \lVert x_0 - x^* \rVert$ eşitsizliğini sağlar.
:::

::: proof
$t \le 1/L$ için çarpan $q(t) = 1 - t\mu$ olur ve $t$ büyüdükçe küçülür. $t \ge 1/\mu$ için $q(t) = tL - 1$ olur ve $t$ ile birlikte büyür. $1/L$ ile $1/\mu$ arasında $1 - t\mu$ terimi küçülür, $tL - 1$ terimi büyür ve $q(t)$ ikisinden büyük olandır. Dolayısıyla minimum, ikisinin eşit olduğu yerdedir: $1 - t\mu = tL - 1$, yani $t = 2/(\mu + L)$. Orada $q = 1 - 2\mu/(\mu + L) = (L - \mu)/(L + \mu)$ olur. $\mu$'ye bölün.
:::

::: lean prop:gdes-optimal-step
:::

En iyi adım düz yönle dik yönü dengeler; bu iki yön o zaman aynı çarpanla, ters işaretlerle küçülür. $\kappa = 10$ için adım $2/11$'dir ve $(10, 1)$ noktasından başlayan yinelemeler $(\frac{9}{11})^k (10, (-1)^k)$ olur, dolayısıyla $f(x_k) = 55 \, (\frac{81}{121})^k$ bulunur. Bu değer $k = 28$'de $10^{-3}$'ün altına düşer, $1/L$ adımında ise $52$ adım gerekir. Büyük $\kappa$ için bu adımın çarpanı yaklaşık $1 - 2/\kappa$'dır; yani hızı $1/L$ adımının hızının yaklaşık iki katıdır ama mertebe olarak daha hızlı değildir (`TestOptimalStep`).

En iyi adım, çoğu zaman bilinmeyen $\mu$ değerini gerektirir; kesin doğru araması buna gerek bırakmaz (@sec:gdes-line-search). @exr:gdes-strong-rate-proof alıştırmasının gösterdiği gibi, aynı hız $C^2$ varsayımı olmadan da geçerlidir.

## Bir tolerans için adımlar

::: corollary cor:gdes-iteration-count (Bir tolerans için adımlar) {lean="none: the proof needs the convergence rates of gradient descent, which Mathlib does not have"}
$\varepsilon > 0$ ve $\delta > 0$ olsun.

1. $f$ dışbükey ve L-pürüzsüzse ve bir $x^*$ minimum noktası varsa, $t = 1/L$ ile gradyan inişi için $k \ge L \lVert x_0 - x^* \rVert^2 / (2\varepsilon)$ olan her $k$ değerinde $f(x_k) - f^* \le \varepsilon$ olur.
2. $f$ ayrıca $\mu$ modülüyle kuvvetli dışbükeyse, $t = 1/L$ adımı, $k \ge \kappa \log \big( (f(x_0) - f^*)/\varepsilon \big)$ olan her $k$ için $f(x_k) - f^* \le \varepsilon$ verir.
3. @prop:gdes-contraction önermesinin varsayımları altında, $t = 2/(\mu + L)$ adımı, $k \ge \frac{\kappa + 1}{2} \log \big( \lVert x_0 - x^* \rVert / \delta \big)$ olan her $k$ için $\lVert x_k - x^* \rVert \le \delta$ verir.
:::

::: proof
Madde 1, @eq:gdes-convex-rate eşitsizliğidir. Madde 2 ve 3'te, her gerçek $s$ sayısında geçerli olan $1 - s \le e^{-s}$ eşitsizliğini kullanırız. Madde 2'de, verilen $k$ için $(1 - 1/\kappa)^k \le e^{-k/\kappa} \le \varepsilon / (f(x_0) - f^*)$ olur ve @eq:gdes-strong-rate iddiayı verir. Madde 3'te $\frac{\kappa - 1}{\kappa + 1} = 1 - \frac{2}{\kappa + 1}$ olduğundan $k$ adım sonraki çarpan en çok $e^{-2k/(\kappa + 1)} \le \delta / \lVert x_0 - x^* \rVert$'dir ve @prop:gdes-optimal-step iddiayı verir.
:::

Böylece farkın her ondalık basamağı en çok $\kappa \log 10 \approx 2.3 \kappa$ adıma, uzaklığın her basamağı ise yaklaşık $1.15 (\kappa + 1)$ adıma mal olur. Sınırlar küçük bir çarpanla kötümser olabilir. $\kappa = 10$ olan vadide $(10, 1)$ noktasından başlanınca madde 2, $10 \log(55 / 10^{-3}) \approx 109$ adım ister; oysa $52$ adım yeter. $\kappa = 100$, $(1, 1)$ başlangıç noktası ve $\varepsilon = 10^{-6}$ için madde 2 yaklaşık $1774$ adım ister; oysa $653$ adım yeter. Kuadratik bir fonksiyonun farkı, teoremdeki çarpanın karesiyle düşer; @exr:gdes-step-counts sayıları karşılaştırır.

Bir değişken değişikliği $\kappa$'yı küçültebilir (@sec:gdes-practice) ve Bölüm 7'deki momentum yöntemleri basamak başına yalnızca yaklaşık $\sqrt{\kappa}$ adıma ihtiyaç duyar.

::: check chk:gdes-strong
$f(x, y) = 2x^2 + 2xy + 2y^2$ olsun. $\mu$, $L$ ve $\kappa$ değerlerini bulun. En iyi sabit adım nedir ve bu adımla minimum noktasına uzaklık her adımda hangi çarpanla küçülür? Bu adım, uzaklığı $10^{-6}$ çarpanıyla küçültmek için yaklaşık kaç adım ister?
:::
