---
title: "Çözümler"
source: content/N8-fourier-analysis/02-convergence-summability/solutions.md
source_hash: "d2112a8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fejr-examples
1. Tek sayı olan $k$ için $\sin \frac{k\pi}{2} = (-1)^{(k-1)/2}$'dir, dolayısıyla $S_N w(\frac{\pi}{2}) = \frac{4}{\pi} (1 - \frac13 + \frac15 - \dots)$ olur; bu, Leibniz serisinin bir kısmi toplamını verir. Kural $w(\frac{\pi}{2}) = 1$ öngörür, dolayısıyla seri $\frac{\pi}{4}$ olmalıdır.
2. Çift sayı olan $k$ için $\sin \frac{k\pi}{2}$, $0$'dır, dolayısıyla yine $S_N v(\frac{\pi}{2}) = 2 (1 - \frac13 + \frac15 - \dots)$ olur; bu kez öngörülen toplam $\frac{\pi}{2}$'dir.
3. $\pi$ yakınında $w$, $1$'den $-1$'e, $v$ de $\pi$'den $-\pi$'ye geçer. Demek ki $f$, $1 + \pi$'den $-1 - \pi$'ye geçer ve iki yanın ortalaması $0$'dır.
:::

::: answer chk:fejr-dirichlet
1. $1 + 2 \cos t = 0$ denklemi $t = \pm \frac{2\pi}{3}$ verir. Kapalı biçim, $\frac{3t}{2}$'nin $\pi$'nin sıfırdan farklı bir katı olduğu yerde, yani $t = \frac{2\pi j}{3}$'te sıfırdır ve $[-\pi, \pi]$ içinde yalnızca $j = \pm 1$ kalır.
2. $D_N * f(\theta) = \frac{1}{2\pi} \int D_N(t) e^{ik(\theta - t)} \, dt = e^{ik\theta} \sum_{|n| \le N} \frac{1}{2\pi} \int e^{i(n - k)t} \, dt$'dir. $e^{i(n-k)t}$'nin ortalaması $n = k$ için $1$, değilse $0$'dır.
3. $L_N = \frac{1}{2\pi} \int |D_N| \ge \big| \frac{1}{2\pi} \int D_N \big| = 1$'dir.
:::

::: answer chk:fejr-pointwise
1. Limit $0$'dır. @prop:fejr-localization gereğince $S_N f(0)$'ın limit davranışı $S_N 0(0) = 0$'ınkiyle aynıdır.
2. Varsayım, $G = \varphi \cot \frac{t}{2}$'yi integrallenebilir yapar. $\cos Nt$'li terim yalnızca $\varphi$'nin integrallenebilir olmasını gerektirir ve $f$ integrallenebilir olduğundan bu sağlanır.
3. $0$'da tek yönlü limitler $1$ ve $0$'dır, dolayısıyla limit $\frac12$'dir. $\frac{\pi}{2}$'de fonksiyon süreklidir ve limit $1$'dir. $\pi$'de sol limit $1$, sağ limit $f(-\pi+) = 0$'dır, dolayısıyla limit $\frac12$'dir.
:::

::: answer chk:fejr-good-kernels
1. $K_n \ge 0$ ve $\frac{1}{2\pi} (n + 1) \frac{2\pi}{n + 1} = 1$'dir, dolayısıyla 1. ve 2. özellikler $A = 1$ ile sağlanır. Verilen bir $\delta$ için, $\frac{2\pi}{n + 1} < \delta$ olduğu andan başlayarak $\delta \le |t| \le \pi$ üzerinde $K_n = 0$'dır. $K_n * f(\theta)$ evrişimi, $f$'nin $[\theta - \frac{2\pi}{n+1}, \theta]$ üzerindeki ortalamasıdır; bu, genel olarak bir trigonometrik polinom değildir.
2. $K_n \ge 0$ ise $|K_n| = K_n$'dir ve $|K_n|$'nin ortalaması $1$'dir.
3. Sağlanmayan, 3. özelliktir. $|1 + 2 \cos nt|$'nin $\delta \le |t| \le \pi$ üzerindeki ortalaması $0$'a yakınsamaz: $u = nt$ ile, $|1 + 2 \cos u|$'nun bir periyot üzerindeki ortalamasının $\frac{\pi - \delta}{\pi}$ katına yakınsar.
:::

::: answer chk:fejr-fejer
1. Önermenin 2. maddesi $F_1(t) = \frac12 e^{-it} + 1 + \frac12 e^{it} = 1 + \cos t$ verir. 3. madde $\frac12 \sin^2 t / \sin^2 \frac{t}{2} = \frac12 \cdot 4 \cos^2 \frac{t}{2} = 1 + \cos t$ verir.
2. @eq:fejr-fejer-mean gereğince $N = 0, 1, 2$ için $\sigma_N f = 0$, ayrıca $\sigma_3 f = \frac14 \cos 3\theta$ ve $\sigma_4 f = \frac25 \cos 3\theta$ olur. Genel olarak $N \ge 3$ için $\sigma_N f = (1 - \frac{3}{N + 1}) \cos 3\theta$'dır ve sup normundaki hata $\frac{3}{N + 1}$'dir.
3. $f - g$ süreklidir ve bütün katsayıları $0$'dır, dolayısıyla Fejér ortalamaları $0$'dır. @thm:fejr-fejer teoreminin 1. maddesi gereğince bunlar $f - g$'ye düzgün yakınsar, dolayısıyla her noktada $f - g = 0$ olur.
:::

::: answer chk:fejr-abel
1. $\cos 2\theta = \frac12 (e^{2i\theta} + e^{-2i\theta})$'dır, dolayısıyla $A_r f(\theta) = r^2 \cos 2\theta$ olur. $z = re^{i\theta} = x + iy$ ile bu, N5'teki harmonik fonksiyon olan $\operatorname{Re} z^2 = x^2 - y^2$'dir.
2. $P_{0.8}(\pi) = \frac{0.36}{1 + 1.6 + 0.64} = \frac{1}{9}$'dur; bu, $P_r$'nin en küçük değeri olan $\frac{1 - r}{1 + r}$'dir. $\delta = \pi$ ile @eq:fejr-poisson-bound sınırı $\frac{0.36}{1.6 \cdot 2} = \frac{9}{80}$'dir ve bu, $\frac19$'dan büyüktür.
3. Abel ortalaması $\frac{1 - r^2}{1 - r^3} = \frac{1 + r}{1 + r + r^2}$'dir ve $\frac23$'e yakınsar.
:::

::: answer chk:fejr-gibbs
1. Türev $\frac{4}{\pi} (\cos \theta + \cos 3\theta) = \frac{8}{\pi} \cos 2\theta \cos \theta$'dır; $(0, \pi)$ içindeki sıfırları $\frac{\pi}{4}$, $\frac{\pi}{2}$ ve $\frac{3\pi}{4}$'tür. Maksimumlar $\frac{\pi}{4}$ ve $\frac{3\pi}{4}$'tedir ve değerleri $\frac{8\sqrt2}{3\pi}$'dir; $\frac{\pi}{2}$ ise değeri $\frac{8}{3\pi}$ olan bir minimumdur. Burada $m = 2$'dir ve 2. maddenin söylediği gibi $\frac{\pi}{4} = \frac{\pi}{N + 1}$'dir.
2. Bir $c$ sabiti yalnızca $\hat f(0)$ katsayısını değiştirir, dolayısıyla her kısmi toplama ve fonksiyona $c$ ekler. Sıçrama ve aşma aynı kalır.
3. $F_N \ge 0$'ın ortalaması $1$ olduğundan her $N$ için $0 \le \sigma_N f \le 1$'dir. Kısmi toplamlar $[0, 1]$'in dışına çıkabilir: $(0, \pi)$'nin gösterge fonksiyonu olan $\frac12 (1 + w)$ için, $0+$ yakınında, @thm:fejr-gibbs teoremindeki gibi, $1$ olan sıçramanın $\%8.95$'i kadar $1$'in üstüne çıkarlar.
:::

::: answer chk:fejr-divergence
1. $B_{3,1} = \cos 2\theta - \cos 4\theta$ ve $S_3 B_{3,1}(0) = 1$'dir. $B_{4,2} = \cos 3\theta - \cos 5\theta + \frac12 (\cos 2\theta - \cos 6\theta)$ ve $S_4 B_{4,2}(0) = 1 + \frac12 = \frac32$'dir.
2. İki bant örtüşseydi, $S_{m_q}$ başka bir bloku bandının ortasında keserdi. Tutulan parça, iki işaretten herhangi biriyle, ana terim kadar büyük olabilirdi ve alt sınır kaybolurdu.
3. Carleson teoremi $f \in L^2(\mathbb{T})$ ister. Kolmogorov'un fonksiyonu integrallenebilirdir, ama karesi integrallenebilir değildir.
:::

## Çözümler

::: solution exr:fejr-kernels-at-zero
$t = 0$'da her $e^{int}$ terimi $1$'dir. Demek ki $D_N(0) = 2N + 1$ ve $F_N(0) = \sum_{|n| \le N} (1 - \frac{|n|}{N + 1}) = 2N + 1 - \frac{N(N + 1)}{N + 1} = N + 1$ olur. Limitler için $\sin ((N + \frac12) t) / \sin \frac{t}{2} \to (N + \frac12)/\frac12 = 2N + 1$'dir ve $\sin^2 (\frac{(N + 1) t}{2}) / \sin^2 \frac{t}{2} \to (N + 1)^2$'dir; bu, $N + 1$'e bölününce $N + 1$ verir.
:::

::: solution exr:fejr-grandi
$s_N$, çift sayı olan $N$ için $1$, tek sayı olan $N$ için $0$'dır. Demek ki $\sigma_0 = 1$, $\sigma_1 = \frac12$, $\sigma_2 = \frac23$ ve $\sigma_3 = \frac12$ olur. $N = 2k$ için $s_0, \dots, s_N$ arasında $k + 1$ tane 1 vardır, dolayısıyla $\sigma_{2k} = \frac{k + 1}{2k + 1}$'dir. $N = 2k + 1$ için $2k + 2$ terim arasında $k + 1$ tane 1 vardır, dolayısıyla $\sigma_{2k+1} = \frac12$'dir. İkisi de $\frac12$'ye yakınsar.
:::

::: solution exr:fejr-abel-sum
$\sum (-1)^n r^n$ kuvvet serisinin yarıçapı $1$'dir ve seri bunun içinde terim terim türevlenebilir: $\sum_{n \ge 1} (-1)^n n r^{n-1} = -\frac{1}{(1 + r)^2}$. $r$ ile çarpın. $r \to 1-$ iken $-\frac{r}{(1 + r)^2} \to -\frac14$ olur.
:::

::: solution exr:fejr-square-quarter
$w$, $\frac{\pi}{4}$'te süreklidir ve değeri $1$'dir, dolayısıyla $S_N w(\frac{\pi}{4}) \to 1$ olur. Tek sayı olan $k$ için $\sin \frac{k\pi}{4}$, $k \equiv 1, 3$ ise $\frac{\sqrt2}{2}$, $k \equiv 5, 7 \pmod 8$ ise $-\frac{\sqrt2}{2}$'dir. Demek ki $\frac{4}{\pi} \cdot \frac{\sqrt2}{2} (1 + \frac13 - \frac15 - \frac17 + \dots) = 1$'dir ve seri $\frac{\pi}{2\sqrt2}$'dir. $S_N$ kısmi toplamlarının limiti tek sayı olan bütün $N$'ler boyunca alınır, dolayısıyla seri verilen sırada yakınsar.
:::

::: solution exr:fejr-cesaro-trig
$\hat P(\pm 1) = \hat P(\pm 2) = \frac12$'dir ve öteki katsayılar $0$'dır. Demek ki $\sigma_0 P = 0$, $\sigma_1 P = \frac12 \cos \theta$ ve $N \ge 2$ için $\sigma_N P = \frac{N}{N + 1} \cos \theta + \frac{N - 1}{N + 1} \cos 2\theta$ olur. O zaman $P - \sigma_N P = \frac{1}{N + 1} (\cos \theta + 2 \cos 2\theta)$'dır; en büyük mutlak değeri $\theta = 0$'da $\frac{3}{N + 1}$'dir. $S_N P$ kısmi toplamı, derecesi en çok $N$ olan her terimi $1$ ağırlığıyla tutar; $\sigma_N$ ise $n \ne 0$ olan her terime $1 - \frac{|n|}{N + 1} < 1$ ağırlığını verir.
:::

::: solution exr:fejr-fejer-square
$\big| \sum_{k=0}^{N} e^{ikt} \big|^2 = \sum_{j,k=0}^{N} e^{i(k - j)t}$'dir ve $k - j = n$ olan $(j, k)$ çiftlerinin sayısı $N + 1 - |n|$'dir. @prop:fejr-fejer-formula önermesinin 2. maddesi gereğince bu $(N + 1) F_N(t)$'dir. Demek ki $F_N \ge 0$'dır ve ortalaması, $e^{i0t}$'nin katsayısı olan $1$'dir. $t \notin 2\pi\mathbb{Z}$ için $\sum_{k=0}^N e^{ikt} = \frac{e^{i(N+1)t} - 1}{e^{it} - 1}$'dir ve $|e^{is} - 1| = 2 |\sin \frac{s}{2}|$ eşitliği $\big| \sum e^{ikt} \big|^2 = \frac{\sin^2 ((N+1) t/2)}{\sin^2 (t/2)}$ verir.
:::

::: solution exr:fejr-poisson-lebesgue
1. $1 - \cos t = 2 \sin^2 \frac{t}{2}$'dir ve $|t| \le \pi$ için $|\sin \frac{t}{2}| \ge \frac{|t|}{\pi}$'dir. Demek ki $1 - \cos t \ge \frac{2t^2}{\pi^2}$ olur. $P_r$'nin paydası $r \ge \frac12$ için $(1 - r)^2 + 2r (1 - \cos t) \ge 2r \cdot \frac{2t^2}{\pi^2} \ge \frac{2 t^2}{\pi^2}$, payı $1 - r^2 \le 2(1 - r)$'dir. Bu, $P_r(t) \le \frac{\pi^2 (1 - r)}{t^2}$ verir. Ayrıca $P_r \le P_r(0) = \frac{1 + r}{1 - r} \le \frac{2}{1 - r}$'dir.
2. $a = 1 - r$ olsun; $\Phi$, $\varepsilon$, $\eta$ ve $J$ de $a \le \eta$ olmak üzere @cor:fejr-lebesgue-points ispatındaki gibi olsun. $|t| \le a$ üzerinde $P_r \le \frac{2}{a}$ sınırını kullanın; bu parça en çok $\frac{2}{2\pi a} \cdot 2\varepsilon a = \frac{2\varepsilon}{\pi}$'dir. $2^j a < |t| \le 2^{j+1} a$ kabuğu üzerinde $P_r \le \frac{\pi^2 a}{4^j a^2}$ sınırını kullanın; bu parça en çok $\frac{\pi}{2 \cdot 4^j a} \cdot 2\varepsilon \, 2^{j+1} a = \frac{2\pi\varepsilon}{2^j}$'dir ve toplam en çok $4\pi\varepsilon$'dur. $|t| > \frac{\eta}{2}$ üzerinde $P_r \le \frac{4\pi^2 a}{\eta^2}$'dir ve bu parça $a$ ile birlikte $0$'a yakınsar. $P_r \ge 0$'ın ortalaması $1$ olduğundan $\limsup_{r \to 1} |A_r f(\theta) - f(\theta)| \le (\frac{2}{\pi} + 4\pi) \varepsilon$ olur.
:::

::: solution exr:fejr-holder
$c = f(\theta)$ ile $0 < t \le \eta$ için $|\varphi(t)| \le |f(\theta + t) - f(\theta)| + |f(\theta - t) - f(\theta)| \le 2K t^\alpha$'dır. Demek ki $\int_0^\eta \frac{|\varphi(t)|}{t} \, dt \le 2K \int_0^\eta t^{\alpha - 1} \, dt = \frac{2K \eta^\alpha}{\alpha}$ olur. $[\eta, \pi]$ üzerinde $\frac{|\varphi(t)|}{t} \le \frac{|\varphi(t)|}{\eta}$'dır ve bu integrallenebilirdir. Demek ki @thm:fejr-dini uygulanır. $0$'da $f = \sqrt{|\theta|}$ için $|f(t) - f(0)| = |t|^{1/2}$'dir, dolayısıyla $\alpha = \frac12$, $K = 1$ ve $S_N f(0) \to 0$ olur.
:::

::: solution exr:fejr-abel-not-cesaro
Kısmi toplamlar $0, -1, 1, -2, 2, \dots$'dir; tümevarımla $s_{2k} = k$ ve $s_{2k+1} = s_{2k} - (2k + 1) = -(k + 1)$, ayrıca $s_{2k+2} = -(k + 1) + (2k + 2) = k + 1$ olur. Çiftler $s_{2j} + s_{2j+1} = -1$ verir, dolayısıyla $s_0 + \dots + s_{2k+1} = -(k + 1)$ ve $\sigma_{2k+1} = -\frac12$ olur. $s_{2k+2} = k + 1$ eklemek $N = 2k + 2$ için $0$ toplamını verir, dolayısıyla her $k$ için $\sigma_{2k} = 0$ olur. Ortalamalar $0$ ile $-\frac12$ arasında salınır. @prop:fejr-cesaro-abel önermesinin karşıtı için Cesàro ortalamalarının yakınsaması gerekirdi ve sağlanmayan da budur; $-\frac{r}{(1 + r)^2}$ Abel ortalaması ise yine $-\frac14$'e yakınsar.
:::

::: solution exr:fejr-vallee-poussin
1. @prop:fejr-fejer-formula önermesinin 2. maddesi gereğince, $x^+ = \max(x, 0)$ olmak üzere, $|n| \le N + 1$ için $\hat T_N(n) = 2 \big( 1 - \frac{|n|}{2N + 2} \big) - \big( 1 - \frac{|n|}{N + 1} \big)^+ = 1$ olur. O zaman $|k| \le N + 1$ için $T_N * e^{ik\theta} = \hat T_N(k) e^{ik\theta} = e^{ik\theta}$ olur.
2. $T_N$'nin ortalaması $2 - 1 = 1$'dir, $|T_N|$'nin ortalaması en çok $2 + 1 = 3$'tür ve $\int_{\delta \le |t| \le \pi} |T_N| \le 2 \int_{\delta \le |t|} F_{2N+1} + \int_{\delta \le |t|} F_N \to 0$ olur. $t = \frac{\pi}{N + 1}$'de @prop:fejr-fejer-formula önermesinin 3. maddesi $F_{2N+1}(t) = 0$ verir, çünkü $\sin \big( (N + 1) t \big) = \sin \pi = 0$'dır. Ayrıca $F_N(t) = \frac{1}{(N + 1) \sin^2 (\pi / (2N + 2))} > 0$ verir. Demek ki her $N$ için $T_N \big( \frac{\pi}{N + 1} \big) < 0$ olur.
3. $T_N * P = P$'dir, dolayısıyla $T_N * f - f = T_N * (f - P) - (f - P)$ olur ve bunun sup normu en çok $3 \lVert f - P \rVert_\infty + \lVert f - P \rVert_\infty$'dur.
:::

::: solution exr:fejr-rate
1. $F_N$ çift fonksiyon olduğundan, @prop:fejr-fejer-formula önermesinin 1. maddesi gereğince $|\sigma_N f(\theta) - f(\theta)| \le \frac{1}{2\pi} \int_{-\pi}^{\pi} F_N(t) K |t| \, dt = \frac{K}{\pi} \int_0^\pi t F_N(t) \, dt$ olur.
2. $[0, a]$ üzerinde $t F_N(t) \le (N + 1) t$'dir ve bunun integrali $\frac{(N + 1) a^2}{2} = \frac{1}{2(N + 1)}$'dir. $[a, \pi]$ üzerinde $t F_N(t) \le \frac{\pi^2}{(N + 1) t}$'dir ve bunun integrali $\frac{\pi^2}{N + 1} \log \frac{\pi}{a} = \frac{\pi^2 \log (\pi (N + 1))}{N + 1}$'dir.
3. $\hat f(\pm 1) = \frac12$'dir, dolayısıyla $N \ge 1$ için $\sigma_N \cos = \frac{N}{N + 1} \cos$ ve $\lVert \sigma_N f - f \rVert_\infty = \frac{1}{N + 1}$ olur. Bu fonksiyon olabildiğince pürüzsüzdür, yine de hatanın mertebesi $\frac1N$'dir.
:::

::: solution exr:fejr-jordan-tauber
1. $n \ne 0$ için $f(-\pi)$ sabitinin katsayısı $0$'dır. Artan $p \ge 0$ için $p(\theta) = \int_0^{p(\pi)} \mathbf{1}_{E_s}(\theta) \, ds$ yazın; burada $E_s = \{ p > s \}$, sağ ucu $\pi$ olan bir aralıktır. Fubini teoremi $\int p(\theta) e^{-in\theta} \, d\theta = \int_0^{p(\pi)} \int_{E_s} e^{-in\theta} \, d\theta \, ds$ verir. Bir aralık üzerindeki iç integral mutlak değerce en çok $\frac{2}{|n|}$'dir, dolayısıyla $|\hat p(n)| \le \frac{p(\pi)}{\pi |n|}$ olur. Aynısı $q$ için de geçerlidir ve @thm:bv-jordan gereğince $p(\pi) + q(\pi) = V$'dir.
2. $(M + 1) \sigma_M - (N + 1) \sigma_N = \sum_{k=N+1}^{M} s_k = (M - N) s_N + \sum_{k=N+1}^{M} (s_k - s_N)$'dir. Buradan $s_N$'yi bulun ve $\sigma_M$'yi çıkarın; bu, istenen özdeşliktir. $N < k \le M$ için $|s_k - s_N| \le \sum_{j=N+1}^{k} \frac{C}{j} \le \frac{C (M - N)}{N}$'dir. $M = \lfloor (1 + \varepsilon) N \rfloor$ ve büyük $N$ ile $M - N \ge \frac{\varepsilon N}{2}$ ve $\frac{M - N}{N} \le \varepsilon$ olur. Demek ki $|s_N - \sigma_M| \le \frac{2(N + 1)}{\varepsilon N} |\sigma_M - \sigma_N| + C \varepsilon$'dur. $\sigma_M$ ve $\sigma_N$, $s$'ye yakınsadığından birinci terim $0$'a yakınsar. Demek ki her $\varepsilon > 0$ için $\limsup |s_N - s| \le C\varepsilon$ olur.
3. Bir $\theta$ noktasında serinin terimleri $a_0 = \hat f(0)$ ve $a_n = \hat f(n) e^{in\theta} + \hat f(-n) e^{-in\theta}$'dır ve madde 1 gereğince $n |a_n| \le \frac{2V}{\pi}$'dir. Cesàro ortalamaları $\sigma_N f(\theta)$'lardır; $f$ sınırlı olduğundan ve tek yönlü limitleri bulunduğundan bunlar @thm:fejr-fejer teoreminin 3. maddesi gereğince $\frac12 (f(\theta+) + f(\theta-))$'ye yakınsar. Madde 2 gereğince $S_N f(\theta)$ kısmi toplamları aynı değere yakınsar.
:::

::: solution exr:fejr-gibbs-sawtooth
1. $Q_N'(x) = \sum_{k=1}^N \cos kx = \frac12 (D_N(x) - 1)$ ve $Q_N(0) = 0$'dır.
2. $\frac12 D_N(t) = \frac{\sin ((N + \frac12) t)}{t} + \frac12 h(t) \sin ((N + \frac12) t)$ ve $\int_0^x \frac{\sin ((N + \frac12) t)}{t} \, dt = \operatorname{Si}((N + \frac12) x)$'tir. $h$ fonksiyonu, $0$ yakınındaki $h(t) = \frac{t}{12} + \dots$ kuvvet serisi gereğince, $[0, \pi]$ üzerinde türevi sürekli olan bir fonksiyona genişler. $M = N + \frac12$ ile $\int_0^x h(t) \sin Mt \, dt = \big[ -\frac{h(t) \cos Mt}{M} \big]_0^x + \frac{1}{M} \int_0^x h'(t) \cos Mt \, dt$ olur; bu, mutlak değerce en çok $\frac{1}{M} \big( \max |h| + \pi \max |h'| \big)$'dür.
3. $[0, \pi]$ üzerinde $Q_N(x) = \operatorname{Si}(Mx) - \frac{x}{2} + O(\frac1N)$'dir. $x = \frac{\pi}{M}$'de bu $\operatorname{Si}(\pi) + O(\frac1N)$'dir. $\operatorname{Si} \le \operatorname{Si}(\pi)$ ve $x \ge 0$ olduğundan her yerde en çok $\operatorname{Si}(\pi) + O(\frac1N)$'dir. Demek ki maksimum $\operatorname{Si}(\pi)$'ye yakınsar. $[\delta, \pi]$ üzerinde $Mx \ge M\delta \to \infty$'dur ve $\operatorname{Si}(Mx) \to \frac{\pi}{2}$ yakınsaması düzgündür, dolayısıyla $Q_N \to \frac{\pi - x}{2}$ yakınsaması düzgündür. Testere dişinin $0$'daki sağ limiti $\frac{\pi}{2}$, sıçraması $\pi$'dir, dolayısıyla aşma sıçramanın $\frac{\operatorname{Si}(\pi) - \pi/2}{\pi} = 0.0895$ katıdır.
:::

::: solution exr:fejr-tauber
$s_N - \sum_n a_n r^n = \sum_{n \le N} a_n (1 - r^n) - \sum_{n > N} a_n r^n$'dir. $1 - r^n = (1 - r)(1 + r + \dots + r^{n-1}) \le n(1 - r)$ olduğundan birinci toplam mutlak değerce en çok $(1 - r) \sum_{n \le N} n |a_n|$'dir. İkincisinde $|a_n| \le \frac{1}{N} \sup_{n > N} n |a_n|$ ve $\sum r^n \le \frac{1}{1 - r}$'dir. $r = 1 - \frac1N$ ile sınır $\frac1N \sum_{n \le N} n |a_n| + \sup_{n > N} n |a_n|$ olur. $n a_n \to 0$ olduğundan ikinci terim $0$'a yakınsar; birincisi, $0$'a yakınsayan bir dizinin bir Cesàro ortalamasıdır, dolayısıyla o da $0$'a yakınsar. $r = 1 - \frac1N \to 1$ iken $\sum a_n r^n \to s$ olduğundan $s_N \to s$ olur. $\sum (-1)^n n$ için $n a_n = \pm n^2$, $0$'a yakınsamaz; seri Abel toplanabilirdir ama ıraksar.
:::

::: solution exr:fejr-lebesgue-fejer-1900
1. $D_N$ yerine $F_N$ ile @eq:fejr-symmetric gereğince, $\varphi(t) = f(\theta + t) + f(\theta - t) - 2c$ olmak üzere $\sigma_N f(\theta) - c = \frac{1}{2\pi} \int_0^\pi F_N(t) \varphi(t) \, dt$'dir. $\Psi(r) = \int_0^r |\varphi|$ olsun, böylece $r \le \eta$ için $\Psi(r) \le \varepsilon r$ olur. @cor:fejr-lebesgue-points ispatının $[0, a]$ üzerindeki, kabuklar üzerindeki ve $[\frac{\eta}{2}, \pi]$ üzerindeki üç parçası $\frac{\varepsilon}{2\pi}$, $2\pi\varepsilon$ ve $\frac{4\pi^2}{(N + 1)\eta^2} \cdot \frac{1}{2\pi} \int_0^\pi |\varphi|$ sınırlarını verir.
2. $f(\theta\pm)$ varsa ve $c = \frac12 (f(\theta+) + f(\theta-))$ ise $t \to 0+$ iken $\varphi(t) \to 0$, dolayısıyla $\Psi(h) = o(h)$ olur. $f$ için $\theta$'dan uzakta hiçbir sınır kullanılmaz.
3. $\frac{\pi}{2}$'de $f$ noktanın yakınında pürüzsüzdür, dolayısıyla üçü de uygulanır. $0$'da her $c$ için $\varphi(t) = 2 \log t - 2c$'dir ve küçük $h$ için $\int_0^h |\varphi| \ge h \log \frac1h$ olur, dolayısıyla madde 1 uygulanmaz. Dini testi de uygulanmaz; $f$'nin $0$ yakınındaki değişimi sınırsız olduğundan Dirichlet-Jordan testi de uygulanmaz. Demek ki üçünden hiçbiri $0$'da uygulanmaz; gerçekten de $f(0\pm) = -\infty$'dur.
:::

::: solution exr:fejr-dense-divergence
1. Her terim mutlak değerce en çok $\frac{2(1 + \pi)}{q^2}$'dir, dolayısıyla seri düzgün yakınsar. $g(\theta - x)$'in $n$'deki katsayısı $\hat g(n) e^{-inx}$'tir, dolayısıyla $S_N$ ötelemelerle değişmelidir.
2. Bir öteleme frekansları kaydırmadığından $q$-uncu blokun bandı yine $n_q \le |j| \le 3 n_q$'dur. @thm:fejr-divergent ispatındaki gibi $S_{m_q} f = \sum_{p < q} \frac{1}{p^2} B_p(\theta - x_p) + \frac{1}{q^2} S_{m_q} B_q(\theta - x_q)$ olur. $\theta = x_q$'da son terim $\frac{1}{q^2} \sum_{k \le n_q} \frac1k \ge q \log 2$'dir ve ötekiler mutlak değerce en çok $\frac{2(1 + \pi)}{p^2}$'dir.
3. $\pi$'nin her $x$ rasyonel katı sonsuz sayıda $q$ için $x_q$'ya eşittir ve bunlar için $S_{m_q} f(x) \ge q \log 2 - 2(1 + \pi) \frac{\pi^2}{6}$ olur; bu sınırsızdır.
:::

::: solution exr:fejr-gibbs-compute
@alg:fejr-gibbs algoritmasının programı, @thm:fejr-gibbs teoreminin 2. maddesinin öngördüğü gibi, $\frac{\pi}{N + 1}$'e uzaklığı $10^{-12}$'den küçük olan noktalarda $1.18233$, $1.17901$ ve $1.17898$ tepelerini verir. Simpson kuralı $\operatorname{Si}(\pi) = 1.85194$ ve $\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$ verir. Tepelerle limit arasındaki farklar $(N + 1)^2$ ile çarpıldığında $N = 99$ ve $999$ için $\frac13$'e yakındır. Demek ki tepeler limite $\frac{1}{3 (N + 1)^2}$ gibi yaklaşır ve $N = 999$ şimdiden beş doğru basamak verir.
:::

::: solution exr:fejr-lean-summable
Mathlib'in lemması sonucu bir skaler çarpmayla ifade eder ve `smul_eq_mul` bunu bir çarpıma çevirir.

```lean
import Mathlib.Analysis.Fourier.AddCircle

example {T : ℝ} [Fact (0 < T)] (f : C(AddCircle T, ℂ)) (h : Summable (fourierCoeff f))
    (x : AddCircle T) :
    HasSum (fun n : ℤ => fourierCoeff f n * fourier n x) (f x) := by
  simpa [smul_eq_mul] using has_pointwise_sum_fourier_series_of_summable h x
```

Mathlib'deki ispat aynı teklik akıl yürütmesini kullanır, ama tekliği Fejér teoreminden değil, Fourier tabanının $L^2$'deki tamlığından (`hasSum_fourier_series_L2`) alır.
:::
