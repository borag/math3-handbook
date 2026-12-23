---
title: "İyi çekirdekler"
source: content/N8-fourier-analysis/02-convergence-summability/04-fejr-good-kernels.md
source_hash: "4564e238"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç özellik, $f$ ile alınan evrişimlerin $f$'ye yakınsamasını sağlar.

::: definition def:fejr-good-kernel (Yaklaşık birim)
Çember üzerinde integrallenebilir fonksiyonların bir $(K_n)_{n \ge 0}$ dizisine, şu koşulları sağlıyorsa bir **yaklaşık birim** (approximate identity) ya da bir **iyi çekirdekler** (good kernels) dizisi denir:

1. her $n$ için $\frac{1}{2\pi} \int_{-\pi}^{\pi} K_n(t) \, dt = 1$;
2. öyle bir $A$ sayısı vardır ki her $n$ için $\frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, dt \le A$ olur;
3. her $\delta \in (0, \pi)$ için, $n \to \infty$ iken $\int_{\delta \le |t| \le \pi} |K_n(t)| \, dt \to 0$.

Aynı sözler, $n \to \infty$ yerine $r \to 1$ ile, bir $(K_r)_{0 \le r < 1}$ ailesi için de kullanılır.
:::

::: lean def:fejr-good-kernel
:::

Her $K_n \ge 0$ ise 2. özellik, $A = 1$ ile 1. özellikten çıkar.

N5, Kısım 8.3 böyle bir aileyle, $P_r$ Poisson çekirdekleriyle karşılaştı (@prop:harm-kernel-properties) ve Kısım 8.4 bu düzenin Fourier serileri için geri döneceğine söz verdi. N6 bunu $\mathbb{R}^n$ üzerinde genleşmeler için ispatladı (@prop:ldiff-approximate-identity). Sonraki teorem, çember üzerindeki biçimdir.

Çember üzerindeki bir $f$ fonksiyonu ve gerçek bir $t$ için $\tau_t f(\theta) = f(\theta - t)$ ve $\lVert g \rVert_p = \big( \frac{1}{2\pi} \int_{-\pi}^{\pi} |g|^p \big)^{1/p}$ yazın.

::: theorem thm:fejr-good-kernel (İyi çekirdeklerle evrişim) {lean="none: Mathlib has no good kernels on the circle and no convolution on the circle"}
$(K_n)$ iyi çekirdekler, $A$ da 2. özellikteki sınır olsun.

1. $f$ sınırlı ve integrallenebilir, $\theta$'da da sürekliyse $K_n * f(\theta) \to f(\theta)$ olur.
2. $f$ çember üzerinde sürekliyse $K_n * f \to f$ yakınsaması düzgündür.
3. $1 \le p < \infty$ ve $f \in L^p(\mathbb{T})$ ise $\lVert K_n * f - f \rVert_p \to 0$ olur.
4. Her $K_n$ çift fonksiyonsa ve $f$ sınırlı, integrallenebilir ve $\theta$'da tek yönlü limitleri olan bir fonksiyonsa $K_n * f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$ olur.
:::

::: proof
Tanımın 1. özelliği gereğince $f(\theta) = \frac{1}{2\pi} \int K_n(t) f(\theta) \, dt$'dir, dolayısıyla şu elde edilir:
$$ K_n * f(\theta) - f(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} K_n(t) \big( f(\theta - t) - f(\theta) \big) \, dt . $$ {#eq:fejr-good-difference}

Madde 1. $\varepsilon > 0$ olsun ve $|t| < \delta$ için $|f(\theta - t) - f(\theta)| < \varepsilon$ olacak biçimde $\delta \in (0, \pi)$ seçin. @eq:fejr-good-difference integralini $|t| = \delta$'da bölün. İç parça 2. özellik gereğince en çok $\varepsilon A$'dır; dış parça en çok $\frac{2 \lVert f \rVert_\infty}{2\pi} \int_{\delta \le |t| \le \pi} |K_n|$'dir ve bu, 3. özellik gereğince $0$'a yakınsar. Demek ki her $\varepsilon > 0$ için $\limsup_n |K_n * f(\theta) - f(\theta)| \le \varepsilon A$ olur.

Madde 2. Çember üzerinde sürekli bir $f$ düzgün süreklidir, dolayısıyla madde 1'de tek bir $\delta$ her $\theta$ için işe yarar ve sınır $\theta$'ya bağlı değildir.

Madde 3. $\omega(t) = \lVert \tau_t f - f \rVert_p^p$ olsun. $F$, periyodik $f$ ile $[-2\pi, 2\pi]$'nin gösterge fonksiyonunun çarpımı olmak üzere $|t| \le \pi$ için $\omega(t) \le \frac{1}{2\pi} \int_{\mathbb{R}} |F(x - t) - F(x)|^p \, dx$'tir, dolayısıyla @prop:lsp-translation gereğince $t \to 0$ iken $\omega(t) \to 0$ olur. Ayrıca $\omega(t) \le 2^p \lVert f \rVert_p^p$'dir.

$p > 1$ için $q$ eşlenik üs olsun ve $|K_n| = |K_n|^{1/p} |K_n|^{1/q}$ yazın. @eq:fejr-good-difference içinde Hölder eşitsizliği her $\theta$ için şunu verir:
$$ |K_n * f(\theta) - f(\theta)|^p \le A^{p-1} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, |f(\theta - t) - f(\theta)|^p \, dt , $$
ve bu, $p = 1$ için de geçerlidir. $\theta$ üzerinden ortalama alın ve integrallerin sırasını Tonelli teoremiyle değiştirin:
$$ \lVert K_n * f - f \rVert_p^p \le A^{p-1} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, \omega(t) \, dt . $$
Madde 1'deki gibi $|t| = \delta$'da bölün; $|t| < \delta$ için $\omega < \varepsilon$'dur ve $\omega$ sınırlıdır; üst limit en çok $A^p \varepsilon$'dur.

Madde 4. $K_n$ çift fonksiyon olduğundan $\frac{1}{2\pi} \int_0^\pi K_n = \frac12$'dir ve @eq:fejr-symmetric içindeki katlama şunu verir:
$$ K_n * f(\theta) - c = \frac{1}{2\pi} \int_0^\pi K_n(t) \varphi(t) \, dt , \qquad c = \tfrac12 \big( f(\theta+) + f(\theta-) \big) , $$
burada $\varphi(t) = f(\theta + t) + f(\theta - t) - 2c$'dir. Şimdi $t \to 0+$ iken $\varphi(t) \to 0$ ve $|\varphi| \le 4 \lVert f \rVert_\infty$ olur ve madde 1'deki akıl yürütme uygulanır.
:::

Çember üzerinde, Landau çekirdeklerindeki $1 - t^2$'nin yerini $\cos^2 \frac{t}{2}$ alır (@eq:sw-landau, @fig:fejr-good-kernel).

::: example ex:fejr-landau-kernel (Çember üzerinde Landau çekirdekleri)
$V_n(t) = \kappa_n \cos^{2n} \frac{t}{2}$ olsun; burada $\kappa_n > 0$, $V_n$'nin ortalaması $1$ olacak biçimde seçilir. Ortalamayı veren integralde $s = \sin \frac{t}{2}$ alın. O zaman $dt = 2 \, ds / \sqrt{1 - s^2} \ge 2 \, ds$ olur, dolayısıyla @eq:sw-landau içindeki $c_n$ ile şu elde edilir:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \cos^{2n} \frac{t}{2} \, dt \ge \frac{1}{2\pi} \int_{-1}^{1} (1 - s^2)^n \, 2 \, ds = \frac{1}{\pi c_n} > \frac{1}{\pi \sqrt n} $$
son adım @lem:sw-landau-kernel lemmasının 2. maddesi gereğincedir. Demek ki $\kappa_n < \pi \sqrt n$'dir. $V_n$'ler pozitiftir, ortalamaları $1$'dir ve $\delta \le |t| \le \pi$ için şu geçerlidir:
$$ V_n(t) \le \pi \sqrt n \, \cos^{2n} \frac{\delta}{2} \to 0 , $$
çünkü $\cos \frac{\delta}{2} < 1$'dir. Demek ki $V_n$'ler iyi çekirdeklerdir. $\cos^2 \frac{t}{2} = \frac{1}{4} (2 + e^{it} + e^{-it})$ olduğundan $V_n$ ve $V_n * f$, $n$ dereceli trigonometrik polinomlardır ve @thm:fejr-good-kernel teoreminin 2. maddesi @cor:sw-trigonometric sonucunu yeniden ispatlar.
:::

::: figure fig:fejr-good-kernel {fig=n8-fejr-good-kernel width=0.95}
(a) Çember üzerinde $V_5$, $V_{20}$ ve $V_{80}$ Landau çekirdekleri; tepeleri $\kappa_5 = 4.06$, $\kappa_{20} = 7.98$ ve $\kappa_{80} = 15.88$'dir; $|t| < 0.5$ bandı gölgelidir. (b) $\delta = 0.5$ ve $\delta = 0.25$ ile $n \le 60$ için bandın dışındaki $\frac{1}{2\pi} \int_{\delta \le |t| \le \pi} V_n$ kütlesi. Her $\delta$ için $0$'a yakınsar, küçük olan $\delta$ için daha yavaş.
:::

::: check chk:fejr-good-kernels
1. $K_n = (n + 1) \mathbf{1}_{[0, 2\pi/(n+1)]}$'in bir iyi çekirdekler dizisi olduğunu gösterin. $K_n * f$ bir trigonometrik polinom mudur?
2. $K_n \ge 0$ olduğunda 2. özellik neden 1. özellikten çıkar?
3. $K_n(t) = 1 + 2 \cos nt$ için iyi çekirdeklerin hangi özelliği sağlanmaz?
:::
