---
title: "Fejér teoremi"
source: content/N8-fourier-analysis/02-convergence-summability/05-fejr-fejer.md
source_hash: "5b7fc7bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:fejr-cesaro-mean (Cesàro ortalaması)
$\sum_{n \ge 0} a_n$, kısmi toplamları $s_N = a_0 + \dots + a_N$ olan bir karmaşık sayı serisi olsun. Şu sayıya serinin $N$ mertebeli **Cesàro ortalaması** (Cesàro mean) denir:
$$ \sigma_N = \frac{s_0 + s_1 + \dots + s_N}{N + 1} . $$
$\sigma_N \to s$ ise seri $s$'ye Cesàro toplanabilirdir. Çember üzerinde integrallenebilir bir $f$ için, Fourier serisinin Cesàro ortalamaları $\sigma_N f = \frac{1}{N + 1} \sum_{k=0}^{N} S_k f$'dir; bunlar $f$'nin Fejér ortalamalarıdır.
:::

::: lean def:fejr-cesaro-mean
:::

$s_N \to s$ ise $\sigma_N \to s$ olur. Verilen bir $\varepsilon > 0$ için, $k > K$ iken $|s_k - s| < \varepsilon$ olacak biçimde $K$ seçin. O zaman şu elde edilir:
$$ |\sigma_N - s| \le \frac{1}{N + 1} \sum_{k=0}^{K} |s_k - s| + \varepsilon , $$
ve birinci terim $0$'a yakınsar. Karşıtı doğru değildir (@exr:fejr-grandi).

## Fejér çekirdeği

::: definition def:fejr-fejer-kernel (Fejér çekirdeği)
$N \ge 0$ için şu fonksiyona **Fejér çekirdeği** (Fejér kernel) denir:
$$ F_N(t) = \frac{D_0(t) + D_1(t) + \dots + D_N(t)}{N + 1} . $$
:::

::: lean def:fejr-fejer-kernel
:::

::: proposition prop:fejr-fejer-formula (Fejér çekirdeği) {lean="none: Mathlib has no Fejér kernel"}
$N \ge 0$ olsun.

1. Çember üzerinde integrallenebilir her $f$ için $\sigma_N f = F_N * f$ olur.
2. $F_N(t) = \sum_{n=-N}^{N} \big( 1 - \frac{|n|}{N + 1} \big) e^{int}$ olur.
3. $t \notin 2\pi\mathbb{Z}$ için $F_N(t) = \dfrac{1}{N + 1} \, \dfrac{\sin^2 \big( (N + 1) t / 2 \big)}{\sin^2 (t / 2)}$ ve $F_N(0) = N + 1$ olur.
4. $F_N \ge 0$, $\frac{1}{2\pi} \int_{-\pi}^{\pi} F_N = 1$ ve $0 < |t| \le \pi$ için $F_N(t) \le \min \big( N + 1, \frac{\pi^2}{(N + 1) t^2} \big)$ olur.
:::

::: proof
Madde 1, $S_k f = D_k * f$ eşitliğinden ve evrişimin doğrusallığından çıkar.

Madde 2. $e^{int}$ terimi $D_k$'de ancak ve ancak $k \ge |n|$ ise, yani $k = 0, \dots, N$ indislerinin $N + 1 - |n|$ tanesinde bulunur. $N + 1$'e bölün.

Madde 3. Sinüslerin çarpım formülü $2 \sin \frac{t}{2} \sin \big( (k + \frac12) t \big) = \cos kt - \cos (k + 1) t$ verir. $k = 0, \dots, N$ üzerinden toplandığında sağ taraf teleskopik olarak $1 - \cos (N + 1) t = 2 \sin^2 \frac{(N + 1) t}{2}$'ye sadeleşir. $2 \sin^2 \frac{t}{2}$'ye bölün:
$$ \sum_{k=0}^{N} D_k(t) = \sum_{k=0}^{N} \frac{\sin \big( (k + \frac12) t \big)}{\sin \frac{t}{2}} = \frac{\sin^2 \big( (N + 1) t / 2 \big)}{\sin^2 (t/2)} . $$
$t = 0$'da madde 2, $\sum_n \big( 1 - \frac{|n|}{N + 1} \big) = (2N + 1) - \frac{N (N + 1)}{N + 1} = N + 1$ verir.

Madde 4. Madde 3, $F_N \ge 0$ olduğunu gösterir; ortalama, madde 2'deki $e^{i0t}$'nin katsayısıdır ve bu $1$'dir. Madde 2 ve üçgen eşitsizliği gereğince $F_N(t) \le F_N(0) = N + 1$ olur. Madde 3'teki kesrin payı için $\sin^2 \le 1$, paydası için de $|t| \le \pi$ iken $|\sin \frac{t}{2}| \ge \frac{|t|}{\pi}$ kullanılır; bu, ikinci sınırı verir.
:::

@fig:fejr-fejer içindeki resim iki çekirdeği karşılaştırıyor.

::: figure fig:fejr-fejer {fig=n8-fejr-fejer width=0.95}
\(a) $N = 5$ ve (b) $N = 10$ için $D_N$ Dirichlet çekirdeği (ince) ve $F_N$ Fejér çekirdeği (kalın). Tepeler $2N + 1$ ve $N + 1$'dir. Fejér çekirdeği pozitiftir ve $0$'dan uzakta küçüktür.
:::

## Teorem

::: theorem thm:fejr-fejer (Fejér teoremi) {lean="none: Mathlib has no Fejér kernel and no Cesàro means of Fourier series"}
$f$ çember üzerinde integrallenebilir olsun.

1. $f$ sürekliyse $\sigma_N f \to f$ yakınsaması çember üzerinde düzgündür.
2. $1 \le p < \infty$ ile $f \in L^p(\mathbb{T})$ ise $\lVert \sigma_N f - f \rVert_p \to 0$ olur.
3. $f$ sınırlıysa ve $\theta$'da tek yönlü limitleri varsa $\sigma_N f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$ olur.
:::

::: proof
Fejér çekirdekleri iyi çekirdeklerdir. @def:fejr-good-kernel tanımının 1. ve 2. özellikleri, @prop:fejr-fejer-formula önermesinin 4. maddesi gereğince $A = 1$ ile sağlanır. 3. özellik için $\delta \in (0, \pi)$ olsun. $\delta \le |t| \le \pi$ üzerinde 3. madde $F_N(t) \le \frac{1}{(N + 1) \sin^2 (\delta/2)}$ verir, dolayısıyla şu elde edilir:
$$ \int_{\delta \le |t| \le \pi} F_N(t) \, dt \le \frac{2\pi}{(N + 1) \sin^2 (\delta / 2)} \to 0 . $$
Her $F_N$ çift fonksiyondur. @thm:fejr-good-kernel teoreminin 2., 3. ve 4. maddeleri, bu teoremin 1., 2. ve 3. maddelerini verir.
:::

Buna **Fejér teoremi** (Fejér's theorem) denir [@fejer1900]. Kısım 2.3'teki testlerden farklı olarak yalnızca süreklilik gerektirir. Üç sonucu vardır.

Birincisi, trigonometrik polinomlar $C(\mathbb{T})$'de yoğundur, çünkü @prop:fejr-fejer-formula önermesinin 2. maddesi gereğince
$$ \sigma_N f(\theta) = \sum_{n=-N}^{N} \Big( 1 - \frac{|n|}{N + 1} \Big) \hat f(n) e^{in\theta} $$ {#eq:fejr-fejer-mean}
derecesi en çok $N$ olan bir trigonometrik polinomdur ve $f$ gerçekse gerçektir. Bu, @cor:sw-trigonometric sonucunun N3, Kısım 14.5 ve 14.8'de söz verilen yapıcı ispatıdır; orada sonuç, Stone-Weierstrass teoreminden gelmişti.

İkincisi, bir fonksiyon katsayılarıyla belirlenir. $f \in L^1(\mathbb{T})$ ve her $n$ için $\hat f(n) = 0$ ise her $N$ için $\sigma_N f = 0$ olur ve $p = 1$ ile madde 2, $\lVert f \rVert_1 = 0$ verir; demek ki hemen her yerde $f = 0$'dır.

Üçüncüsü, $f$ sınırlıysa ve $\theta$'da sürekliyse ve seri $\theta$'da yakınsıyorsa toplamı $f(\theta)$'dır, çünkü Cesàro ortalamaları @thm:fejr-good-kernel teoreminin 1. maddesi gereğince $f(\theta)$'ya yakınsar.

::: remark rem:fejr-two-proofs (Fejér teoreminin iki ispatı)
N7, Kısım 5.2 madde 1'i Banach-Steinhaus teoremiyle ispatladı. $C(\mathbb{T})$ üzerindeki $\sigma_N$ dönüşümlerinin normu $1$'dir, çünkü $F_N \ge 0$'ın ortalaması $1$'dir; ayrıca $P$ trigonometrik polinomları için @eq:fejr-fejer-mean gereğince $\sigma_N P \to P$ olur. Bunlar yoğun olduğundan @thm:omap-banach-steinhaus, $\sigma_N f \to f$ verir. O ispat N3'teki yoğunluğu gerektirir; buradaki ispat ise yoğunluğu verir. Doğrudan ispat ayrıca noktalarda ve $L^p$'de yakınsaklık ile bir hız da verir (@exr:fejr-rate).
:::

## Lebesgue noktaları

@prop:fejr-fejer-formula önermesinin 4. maddesi gereğince $F_N$ en çok $N + 1$'dir ve $t^{-2}$ gibi azalır; bu, N6'daki çekirdeklerin biçimidir. $f$'yi $[-\pi, \pi)$'den $\mathbb{R}$ üzerinde periyodik bir fonksiyona genişletin; bu fonksiyon yerel integrallenebilirdir. Bir $\theta$ noktası, @def:ldiff-lebesgue-point tanımının anlamında bu genişlemenin bir Lebesgue noktasıysa $f$'nin bir Lebesgue noktasıdır.

::: corollary cor:fejr-lebesgue-points (Lebesgue noktalarında yakınsaklık) {lean="none: Mathlib has Lebesgue points but no Fejér means of Fourier series"}
$f \in L^1(\mathbb{T})$ olsun. $f$'nin her $\theta$ Lebesgue noktasında $\sigma_N f(\theta) \to f(\theta)$ olur. Demek ki hemen her yerde $\sigma_N f \to f$ olur.
:::

::: proof
$0 < r \le \pi$ için $\Phi(r) = \int_{-r}^{r} |f(\theta - t) - f(\theta)| \, dt$ olsun. $\theta$ bir Lebesgue noktası olduğundan $r \to 0$ iken $\Phi(r)/(2r) \to 0$ olur. $\varepsilon > 0$ olsun ve $0 < r \le \eta$ için $\Phi(r) \le 2 \varepsilon r$ olacak biçimde $\eta \in (0, \pi]$ seçin. $N + 1 \ge 1/\eta$ ve $a = \frac{1}{N + 1}$ olsun, böylece $a \le \eta$ olur; $J \ge 0$ da $2^J a \le \eta < 2^{J+1} a$ koşulunu sağlayan tam sayı olsun. @prop:fejr-fejer-formula önermesinin 1. maddesi ve ortalaması $1$ olan $F_N \ge 0$ gereğince şu geçerlidir:
$$ |\sigma_N f(\theta) - f(\theta)| \le \frac{1}{2\pi} \int_{-\pi}^{\pi} F_N(t) \, |f(\theta - t) - f(\theta)| \, dt . $$
İntegrali üç parçaya bölün.

$|t| \le a$ üzerinde $F_N \le N + 1 = \frac1a$ sınırını kullanın. Bu parça en çok $\frac{1}{2\pi a} \Phi(a) \le \frac{\varepsilon}{\pi}$'dir.

$0 \le j < J$ olmak üzere $2^j a < |t| \le 2^{j+1} a$ kabuğu üzerinde $F_N(t) \le \frac{\pi^2}{(N + 1) t^2} \le \frac{\pi^2}{4^j a}$ sınırını kullanın. Bu parça en çok $\frac{1}{2\pi} \frac{\pi^2}{4^j a} \Phi(2^{j+1} a) \le \frac{\pi}{2 \cdot 4^j a} \, 2 \varepsilon \, 2^{j+1} a = \frac{2\pi \varepsilon}{2^j}$'dir. $j$ üzerinden toplam en çok $4 \pi \varepsilon$'dur.

$2^J a < |t| \le \pi$ üzerinde $|t| > \frac{\eta}{2}$'dir, dolayısıyla $F_N(t) \le \frac{4 \pi^2}{(N + 1) \eta^2}$ olur. Bu parça en çok $\frac{4 \pi^2}{(N + 1) \eta^2} \big( \lVert f \rVert_1 + |f(\theta)| \big)$'dır ve $N \to \infty$ iken $0$'a yakınsar.

Demek ki her $\varepsilon > 0$ için $\limsup_N |\sigma_N f(\theta) - f(\theta)| \le (\frac{1}{\pi} + 4\pi) \varepsilon$ olur. $f$'nin periyodik genişlemesi yerel integrallenebilirdir, dolayısıyla @thm:ldiff-lebesgue-differentiation gereğince hemen her nokta bir Lebesgue noktasıdır.
:::

::: remark rem:fejr-maximal (Maksimal Fejér ortalaması)
Aynı bölme $|f|$ ile yapıldığında $\sup_N |\sigma_N f|$'yi N6'daki maksimal fonksiyonun bir katıyla sınırlar; dolayısıyla N6'daki yöntem, @thm:ldiff-maximal-inequality ile, sonucu Lebesgue noktaları olmadan ispatlar.
:::

::: check chk:fejr-fejer
1. $F_1(t) = 1 + \cos t$'yi @prop:fejr-fejer-formula önermesinin 2. maddesinden hesaplayın ve 3. maddeyi $N = 1$ için kontrol edin.
2. $f(\theta) = \cos 3\theta$'nın $N = 0, \dots, 4$ için $\sigma_N f$ Fejér ortalamaları nedir ve bunlar $f$'ye ne kadar hızlı yakınsar?
3. $f$ sürekliyse ve $g$ sürekli olmak üzere her $n$ için $\hat f(n) = \hat g(n)$ ise, neden yalnızca hemen her yerde değil, her yerde $f = g$'dir?
:::
