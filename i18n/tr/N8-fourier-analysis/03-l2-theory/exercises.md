---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/03-l2-theory/exercises.md
source_hash: "3a9bf5ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ltwo-energy-wave {level=1}
$f(\theta) = \cos \theta + 2 \sin 3\theta$ olsun. $f$'nin katsayılarını bulun ve $\lVert f \rVert_2^2 = \frac52$ olduğunu gösterin. Değeri, $f^2$'nin integralini doğrudan alarak kontrol edin.
:::

::: exercise exr:ltwo-abs-sine {level=1}
$|\sin \theta|$'nın katsayıları, $n$ çift sayı iken $\frac{2}{\pi(1 - n^2)}$, $n$ tek sayı iken $0$'dır (@exr:fser-abs-sine). Parseval özdeşliğini kullanarak $\sum_{m \ge 1} \frac{1}{(4m^2 - 1)^2} = \frac{\pi^2 - 8}{16}$ olduğunu gösterin.
:::

::: exercise exr:ltwo-sobolev-sine {level=1}
$\lVert \sin \rVert_{H^1} = 1$ olduğunu @def:ltwo-sobolev ile, sonra bir de @eq:ltwo-sobolev-norm ile gösterin.
:::

::: exercise exr:ltwo-lean {level=2 lean=true}
Mathlib'de `tsum_sq_fourierCoeff`, `AddCircle T` üzerinde `f : Lp ℂ 2 haarAddCircle` için Parseval özdeşliğidir. Onu Lean'de $T = 2\pi$ için ifade edin ve lemmayı uygulayarak ispatlayın. Neden $\frac{1}{2\pi}$ çarpanının görünmediğini açıklayın.
:::

::: exercise exr:ltwo-polarized {level=2}
$f, g \in L^2(\mathbb{T})$ olsun.

1. @eq:ltwo-polarized eşitliğini, $4 \langle f, g \rangle = \sum_{k=0}^{3} i^{k} \lVert i^k f + g \rVert_2^2$ kutuplama özdeşliğiyle @eq:ltwo-parseval eşitliğinden çıkarın.
2. $\widehat{f g}(n) = \sum_m \hat f(m) \hat g(n - m)$ olduğunu ve bu serinin mutlak yakınsadığını gösterin.
:::

::: exercise exr:ltwo-dirac-lebesgue {level=2}
$\mu$, $\mathbb{T}$ üzerinde sonlu bir pozitif ölçü olsun. $\frac{1}{2N+1} \sum_{|n| \le N} |\hat\mu(n)|^2 \to \sum_{a} \mu(\{a\})^2$ olduğunu gösterin. Sol tarafı $\iint D_N(\theta - \varphi) \, d\mu(\theta) \, d\mu(\varphi) / (2N + 1)$ olarak yazın ve baskın yakınsaklığı kullanın. Katsayıları $0$'a yakınsayan bir ölçünün atomu olmadığını çıkarın.
:::

::: exercise exr:ltwo-sawtooth-sobolev {level=2}
$(-\pi, \pi)$ üzerinde $f(\theta) = \theta$ olsun ve $f$, $2\pi$ periyoduyla genişletilsin. $f$'nin ancak ve ancak $s < \frac12$ ise $H^s(\mathbb{T})$ içinde olduğunu gösterin ve $\lVert f \rVert_2^2$'yi iki yolla hesaplayın.
:::

::: exercise exr:ltwo-poisson-positive {level=2}
$0 \le r < 1$ olsun. $c_n = r^{|n|}$'nin pozitif tanımlı bir dizi, ölçüsünün de $P_r(\theta) \, d\theta / 2\pi$ olduğunu gösterin ve bunu @thm:ltwo-herglotz teoremindeki $\mu(\mathbb{T}) = c_0$ ile karşılaştırarak kontrol edin.
:::

::: exercise exr:ltwo-wiener-inverse {level=2}
$f(\theta) = 2 + \cos \theta$ ve $q = 2 - \sqrt 3$ olsun.

1. $2 + \cos \theta = \frac{1}{2q} (1 + q e^{i\theta})(1 + q e^{-i\theta})$ biçiminde çarpanlara ayırın ve $1/f$'yi iki geometrik seriyle açın. $\widehat{1/f}(n) = \frac{1}{\sqrt 3} (\sqrt 3 - 2)^{|n|}$ olduğunu gösterin.
2. $\sum_n |\widehat{1/f}(n)| = 1$ olduğunu gösterin ve bu değeri, $1/f$'nin $\pi$'deki değerini bularak açıklayın.
:::

::: exercise exr:ltwo-algebra {level=2}
1. Kısım 3.5'teki, bir çarpımın katsayıları için olan evrişim formülünü ve norm eşitsizliğini @exr:ltwo-polarized alıştırmasının 2. maddesinden çıkarın.
2. $f = \sum_{k \ge 1} k^{-2} e_{2^k}$ olsun. $\sum_n |\hat f(n)| < \infty$ olduğunu, ama her $s > 0$ için $f \notin H^s(\mathbb{T})$ olduğunu gösterin.
:::

::: exercise exr:ltwo-bernoulli-parseval {level=2}
@prop:ltwo-bernoulli önermesindeki $g_k$'ye Parseval özdeşliğini uygulayarak $\int_0^1 B_k(x)^2 \, dx = \frac{2 (k!)^2 \zeta(2k)}{(2\pi)^{2k}}$ olduğunu gösterin. $k = 1$ ve $k = 2$ durumlarını doğrudan integral alarak kontrol edin.
:::

::: exercise exr:ltwo-basel-compute {level=2 compute=true}
`examples/N8/parseval` içindeki `BaselTail`'i $N = 10, 100, 1000$ ve $10^6$ için çalıştırın ve $N (\frac{\pi^2}{6} - \sum_{n \le N} n^{-2})$ değerinin $1 - \frac{1}{2N}$'ye yakın olduğunu kontrol edin. Kısım 3.7'deki $\frac{1}{N+1}$ ve $\frac{1}{N}$ sınırlarını teleskopik toplamla ispatlayın ve kayan noktalı toplamın, önce küçük terimleri toplamadıkça, $N = 10^6$ için neden basamak kaybettiğini açıklayın.
:::

::: exercise exr:ltwo-abel-proof {level=3}
@thm:ltwo-parseval-fejer teoreminin Abel ortalamalarıyla ikinci bir ispatını verin. $\lVert A_r f - f \rVert_2 \to 0$ olduğunu göstermek için @cor:fejr-dirichlet-problem sonucunun 2. maddesini kullanın, $\lVert A_r f \rVert_2^2 = \sum r^{2|n|} |\hat f(n)|^2$ eşitliğini hesaplayın ve monoton yakınsaklıkla $r \to 1$ limitini alın.
:::

::: exercise exr:ltwo-sobolev-holder {level=3}
$\frac12 < s < \frac32$ ve $f \in H^s(\mathbb{T})$ olsun. $f$'nin $s - \frac12$ mertebesinden Hölder sürekli olduğunu gösterin. $|e^{inh} - 1| \le \min(|n| h, 2)$ eşitsizliğini kullanın, seriyi $|n| = 1/h$'de ayırın ve her parçaya Cauchy-Schwarz eşitsizliğini uygulayın.
:::

::: exercise exr:ltwo-zygmund {level=3}
$f$, $[-\pi, \pi]$ üzerinde sınırlı değişimli ve bir $\alpha > 0$ mertebesinden Hölder sürekli olsun. $\sum |\hat f(n)| < \infty$ olduğunu gösterin. @thm:ltwo-bernstein teoreminin ispatında $\lVert g_h \rVert_2^2$'yi $\sup |g_h|$ ile $\frac{1}{2\pi} \int |g_h|$'nin çarpımıyla sınırlayın ve $\int_{-\pi}^{\pi} |g_h|$'nin en çok $2h$ ile $f$'nin değişiminin çarpımı olduğunu gösterin.
:::

::: exercise exr:ltwo-herglotz-abel {level=3}
$c$ pozitif tanımlı ve $0 \le r < 1$ olsun. Şunu gösterin:
$$ q_r(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} c_n e^{in\theta} = (1 - r^2) \sum_{j, k \ge 0} c_{j-k} \, r^{j+k} e^{i(j-k)\theta} \ge 0 , $$
sonra $p_N$ yerine $q_r$'yi kullanarak @thm:ltwo-herglotz teoreminin ikinci bir ispatını verin.
:::

::: exercise exr:ltwo-bernstein-modulus {level=4}
@thm:ltwo-bernstein teoreminin ispatı, Hölder sınırı yerine $\omega_f$ süreklilik modülüyle (@def:mcont-modulus) de yürür. $\sum_{j \ge 0} 2^{j/2} \omega_f(2^{-j}) < \infty$ ise $\sum |\hat f(n)| < \infty$ olduğunu gösterin. @thm:ltwo-bernstein teoremini çıkarın ve küçük $\delta$ için $\omega_f(\delta) \le \delta^{1/2} |\log \delta|^{-2}$ olmasının da yettiğini gösterin.
:::

::: exercise exr:ltwo-herglotz-harmonic {level=4 source=herglotz1911}
Herglotz teoremini kuvvet serileri için ifade etti. $F$, birim disk üzerinde $\operatorname{Re} F > 0$ olan holomorf bir fonksiyon olsun.

1. $c_0 = \operatorname{Re} F(0)$ ve $n \ge 1$ için $c_n = F^{(n)}(0) / (2 \cdot n!)$ ve $c_{-n} = \overline{c_n}$ olsun. $r^{|n|} c_n$'lerin $\theta \mapsto \operatorname{Re} F(r e^{i\theta})$ fonksiyonunun katsayıları olduğunu gösterin ve $c$'nin pozitif tanımlı olduğunu çıkarın.
2. Sonlu bir pozitif $\mu$ ölçüsü için $F(z) = i \operatorname{Im} F(0) + \int_{\mathbb{T}} \frac{e^{i\theta} + z}{e^{i\theta} - z} \, d\mu(\theta)$ olduğunu çıkarın.
3. Disk üzerindeki pozitif bir harmonik fonksiyonun, pozitif bir ölçünün Poisson integrali olduğunu çıkarın.
:::
