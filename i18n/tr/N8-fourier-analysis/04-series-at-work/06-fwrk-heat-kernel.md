---
title: "Çember üzerinde ısı çekirdeği"
source: content/N8-fourier-analysis/04-series-at-work/06-fwrk-heat-kernel.md
source_hash: "ed7d1412"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:fwrk-heat-series çözümü $f$'nin katsayılarını $e^{-n^2 t}$ ile çarpar. @thm:fser-convolution teoreminin 2. maddesi gereğince katsayıları çarpmak, fonksiyonların evrişimini almaktır. Demek ki $u(\cdot, t)$, $f$ ile katsayıları $e^{-n^2 t}$ olan fonksiyonun evrişimi olmalıdır.

## Çekirdek

::: definition def:fwrk-heat-kernel (Çember üzerinde ısı çekirdeği)
$t > 0$ için şu fonksiyona **çember üzerinde ısı çekirdeği** (heat kernel on the circle) denir:
$$ H_t(\theta) = \sum_{n \in \mathbb{Z}} e^{-n^2 t} e^{in\theta} = 1 + 2 \sum_{n=1}^{\infty} e^{-n^2 t} \cos n\theta . $$ {#eq:fwrk-heat-kernel}
:::

::: lean def:fwrk-heat-kernel
:::

Seri, $e^{-n^2 t}$ sınırlarıyla düzgün yakınsar, dolayısıyla $H_t$ sürekli ve gerçek değerli bir çift fonksiyondur. Terim terim integral almak $\hat H_t(n) = e^{-n^2 t}$ verir. $f \in L^1(\mathbb{T})$ için düzgün yakınsaklık, şu eşitlikte de terim terim integral almamıza izin verir:
$$ (H_t * f)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} H_t(\theta - \varphi) f(\varphi) \, d\varphi = \sum_{n} e^{-n^2 t} e^{in\theta} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\varphi) e^{-in\varphi} \, d\varphi . $$
Demek ki $H_t * f$, @eq:fwrk-heat-series serisidir. Sade bir dille, $H_t(\theta)$, $\theta = 0$'da toplanmış bir birim ısı olarak başlayan sıcaklıktır. @fig:fwrk-heat-kernel onu çizer.

::: figure fig:fwrk-heat-kernel {fig=n8-fwrk-heat-kernel panels=1 width=0.8}
$t = 0.01$, $0.1$ ve $1$ için $[-\pi, \pi]$ üzerinde $H_t$, yani çember üzerinde ısı çekirdeği. $H_t(0)$ tepe değerleri $17.72454$, $5.60499$ ve $1.77264$, $\theta = \pi$'deki değerler $0.00000$, $0.00000$ ve $0.30063$'tür. Her eğrinin çember üzerindeki ortalaması $1$'dir.
:::

$H_1(0) = \sum_n e^{-n^2} = 1.7726372$ tepe değeri $\sqrt\pi = 1.7724539$'a yakındır; $H_{0.01}(0)$ ve $H_{0.1}(0)$ ise gösterilen bütün basamaklarda $\sqrt{\pi/t}$ ile uyuşur. Bölüm 7, Poisson toplama formülüyle $\sum_n e^{-n^2 t} = \sqrt{\pi/t} \sum_k e^{-\pi^2 k^2/t}$ olduğunu ispatlar. $t = 1$'de $k = \pm 1$ terimleri $2 e^{-\pi^2} = 0.00010$ bağıl miktarını ekler.

## Bir iyi çekirdek

::: proposition prop:fwrk-heat-kernel-good (Çember üzerinde ısı çekirdeği bir iyi çekirdektir) {lean="none: Mathlib has no heat kernel on the circle and no good kernels"}
$(H_t)_{t > 0}$ ailesi, $n \to \infty$ yerine $t \to 0$ ile @def:fejr-good-kernel anlamında, $t \to 0$ iken bir iyi çekirdekler ailesidir. Daha kesin olarak, her $t > 0$ için:

1. $\frac{1}{2\pi} \int_{-\pi}^{\pi} H_t = 1$;
2. $H_t \ge 0$, dolayısıyla $\frac{1}{2\pi} \int_{-\pi}^{\pi} |H_t| = 1$;
3. $0 < \delta < \pi$ için $\int_{\delta \le |\theta| \le \pi} H_t(\theta) \, d\theta \le \frac{2\pi (1 - e^{-t})}{1 - \cos\delta}$ ve bu, $t \to 0$ iken $0$'a yakınsar.
:::

::: proof
Madde 1, $\hat H_t(0) = 1$ eşitliğidir.

Madde 2. $N \ge 0$ için $F_N$ Fejér çekirdeği, @prop:fejr-fejer-formula gereğince $F_N \ge 0$ olan bir trigonometrik polinomdur. Yalnızca sonlu sayıda katsayısı sıfırdan farklı olduğundan katsayıları toplanabilirdir. @thm:fwrk-heat teoreminin 3. maddesi gereğince, $F_N$ olarak başlayan $H_t * F_N$ sıcaklığı en az $\min F_N \ge 0$'dır. Ayrıca $H_t * F_N = F_N * H_t$'dir ve $H_t$ sürekli olduğundan, @thm:fejr-fejer gereğince $N \to \infty$ iken $F_N * H_t \to H_t$ düzgün yakınsar. Demek ki $H_t \ge 0$'dır ve o zaman 1. madde gereğince $|H_t| = H_t$'nin ortalaması $1$'dir.

Madde 3. $1 - \cos\theta = 1 - \frac12 (e^{i\theta} + e^{-i\theta})$ olduğundan katsayılar şunu verir:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} H_t(\theta) (1 - \cos\theta) \, d\theta = \hat H_t(0) - \frac12 \big( \hat H_t(1) + \hat H_t(-1) \big) = 1 - e^{-t} . $$
$\delta \le |\theta| \le \pi$ üzerinde $1 - \cos\theta \ge 1 - \cos\delta$'dır ve 2. madde gereğince integrand her yerde en az $0$'dır. Demek ki $(1 - \cos\delta) \frac{1}{2\pi} \int_{\delta \le |\theta| \le \pi} H_t \le 1 - e^{-t}$ olur.
:::

Çekirdek yoğunlaşmıştır: $\delta = \frac12$ ve $t = 0.01$ için 3. maddenin sınırı $0.51$, toplam ise $2\pi$'dir.

## Her sürekli başlangıç sıcaklığı

Çekirdekle birlikte @thm:fwrk-heat her sürekli $f$'ye genişler. $t > 0$ için $u(\cdot, t) = H_t * f$ ve $u(\cdot, 0) = f$ koyun.

1. @thm:fwrk-heat teoreminin 1. maddesi, kare dalgadaki gibi geçerlidir.
2. @thm:fejr-good-kernel teoreminin 2. maddesi gereğince $u(\cdot, t) \to f$ düzgün yakınsar.
3. Gerçek $f$ için, $H_t \ge 0$ ve ortalaması $1$ olduğundan $\min f \le u \le \max f$ olur.
4. @thm:fwrk-heat teoreminin 4. maddesinin ispatı yalnızca $f$'nin sürekliliğini kullandı, dolayısıyla $u$ tek çözümdür.

Sınırlı ve integrallenebilir bir $f$ için sıcaklık, @thm:fejr-good-kernel teoreminin 1. maddesi gereğince, her süreklilik noktasında $f(\theta)$'ya yakınsar. Bir sıçramada, $H_t$ çift fonksiyon olduğundan, aynı teoremin 4. maddesi gereğince iki tek yönlü limitin ortalamasına yakınsar. Demek ki @fig:fwrk-heat içindeki eğriler $w$'nin sıçramalarında $0$'dan geçer.

## Isıyla Weierstrass teoremi

@exr:sw-heat alıştırmasında N3, Weierstrass'ın yaklaşım teoremi için verdiği kendi ispatını izledi; bu ispat bir fonksiyonu, doğru üzerinde $e^{-x^2/s}$ çekirdeğiyle yumuşatır. Çember üzerinde aynı düşünce, teoremin trigonometrik biçimini ispatlar. $f$, $\mathbb{T}$ üzerinde sürekli ve $\varepsilon > 0$ olsun. Her yerde $|H_t * f - f| < \varepsilon$ olan bir $t$ seçin. $H_t * f$'nin $e^{-n^2 t} \hat f(n)$ katsayıları toplanabilirdir, dolayısıyla @thm:fser-absolute-convergence gereğince kısmi toplamları ona düzgün yakınsar. $|P - H_t * f| < \varepsilon$ olan bir $P$ kısmi toplamı, $|P - f| < 2\varepsilon$ olan bir trigonometrik polinomdur.

::: check chk:fwrk-heat-kernel
1. $\hat H_t(n)$'yi hesaplayın ve onu kullanarak $s, t > 0$ için $H_s * H_t = H_{s + t}$ olduğunu gösterin.
2. @prop:fwrk-heat-kernel-good önermesinin 3. maddesi neden $H_t \ge 0$ olmasını gerektirir?
3. $f(\theta) = \cos 2\theta$ için $H_t * f$'yi bulun.
:::
