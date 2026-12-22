---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/02-convergence-summability/exercises.md
source_hash: "3717d1c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fejr-kernels-at-zero {level=1}
$D_N(0) = 2N + 1$ ve $F_N(0) = N + 1$ olduğunu iki yolla gösterin: üstel fonksiyonların toplamlarından ve @prop:fejr-dirichlet-formula ile @prop:fejr-fejer-formula içindeki kapalı biçimlerin $t \to 0$ iken limitleri olarak.
:::

::: exercise exr:fejr-grandi {level=1}
$1 - 1 + 1 - 1 + \dots$ Grandi serisinin $s_N$ kısmi toplamlarını ve $\sigma_0, \sigma_1, \sigma_2, \sigma_3$ Cesàro ortalamalarını hesaplayın. $N$ çift sayı ve $N$ tek sayı iken $\sigma_N$ için kapalı biçimler bulun ve $\sigma_N \to \frac12$ olduğunu gösterin.
:::

::: exercise exr:fejr-abel-sum {level=1}
$\sum_{n \ge 0} (-1)^n r^n = \frac{1}{1 + r}$ eşitliğinin türevini alarak $0 \le r < 1$ için $\sum_{n \ge 0} (-1)^n n r^n = -\frac{r}{(1 + r)^2}$ olduğunu gösterin. $\sum (-1)^n n = 0 - 1 + 2 - 3 + \dots$ serisinin $-\frac14$'e Abel toplanabilir olduğu sonucuna varın.
:::

::: exercise exr:fejr-square-quarter {level=1}
$\theta = \frac{\pi}{4}$'te @ex:fejr-pointwise-waves örneğini kullanarak $1 + \frac13 - \frac15 - \frac17 + \frac19 + \frac{1}{11} - \dots = \frac{\pi}{2\sqrt2}$ olduğunu gösterin; burada işaretler $+ + - -$ düzeninde yinelenir.
:::

::: exercise exr:fejr-cesaro-trig {level=1}
$P(\theta) = \cos \theta + \cos 2\theta$ olsun. Her $N \ge 0$ için $\sigma_N P$'yi @eq:fejr-fejer-mean eşitliğinden hesaplayın ve $N \ge 2$ için $\lVert \sigma_N P - P \rVert_\infty$ değerini bulun. Neden $N \ge 2$ için $S_N P = P$'dir de her $N$ için $\sigma_N P \ne P$'dir?
:::

::: exercise exr:fejr-fejer-square {level=2}
$\big| \sum_{k=0}^{N} e^{ikt} \big|^2 = \sum_{n=-N}^{N} (N + 1 - |n|) e^{int}$ olduğunu gösterin ve $F_N(t) = \frac{1}{N + 1} \big| \sum_{k=0}^{N} e^{ikt} \big|^2$ sonucuna varın. Buradan $F_N \ge 0$ olduğunu ve $F_N$'nin ortalamasının $1$ olduğunu yeniden çıkarın; geometrik toplamdan da @prop:fejr-fejer-formula önermesinin 3. maddesindeki kapalı biçimi yeniden elde edin.
:::

::: exercise exr:fejr-poisson-lebesgue {level=2}
1. $|t| \le \pi$ için $1 - \cos t \ge \frac{2t^2}{\pi^2}$ olduğunu gösterin ve $\frac12 \le r < 1$ ile $0 < |t| \le \pi$ için $P_r(t) \le \min \big( \frac{2}{1 - r}, \frac{\pi^2 (1 - r)}{t^2} \big)$ olduğunu çıkarın.
2. @cor:fejr-lebesgue-points sonucundaki gibi, $a = 1 - r$ ile, $f \in L^1(\mathbb{T})$'nin her $\theta$ Lebesgue noktasında $A_r f(\theta) \to f(\theta)$ olduğunu gösterin.
:::

::: exercise exr:fejr-holder {level=2}
$f$ çember üzerinde integrallenebilir olsun ve $K$, $\eta > 0$ ile $0 < \alpha \le 1$ sabitleriyle, $|t| \le \eta$ için $|f(\theta + t) - f(\theta)| \le K |t|^\alpha$ olsun. $c = f(\theta)$ ile Dini testinin (@thm:fejr-dini) $\theta$'da geçerli olduğunu, dolayısıyla $S_N f(\theta) \to f(\theta)$ olduğunu gösterin. Bunu $[-\pi, \pi]$ üzerinde $f(\theta) = \sqrt{|\theta|}$'ya $\theta = 0$'da uygulayın.
:::

::: exercise exr:fejr-abel-not-cesaro {level=2}
$\sum_{n \ge 0} (-1)^n n$ serisi için $s_{2k} = k$ ve $s_{2k+1} = -(k + 1)$ olduğunu, ayrıca $\sigma_{2k} = 0$ ve $\sigma_{2k+1} = -\frac12$ olduğunu gösterin. Demek ki Abel toplamı $-\frac14$ olduğu hâlde (@exr:fejr-abel-sum) serinin Cesàro toplamı yoktur. Karşıtı için @prop:fejr-cesaro-abel önermesinin hangi varsayımı sağlanmaz?
:::

::: exercise exr:fejr-vallee-poussin {level=2}
$T_N = 2 F_{2N+1} - F_N$, de la Vallée Poussin çekirdeği olsun.

1. $|n| \le N + 1$ için $\hat T_N(n) = 1$ olduğunu, dolayısıyla derecesi en çok $N + 1$ olan her $P$ trigonometrik polinomu için $T_N * P = P$ olduğunu gösterin.
2. $T_N$ negatif değerler aldığı hâlde $(T_N)$'nin $A = 3$ sınırıyla bir iyi çekirdekler dizisi olduğunu gösterin.
3. $f$ sürekli ve $P$'nin derecesi en çok $N$ olsun. $\lVert T_N * f - f \rVert_\infty \le 4 \lVert f - P \rVert_\infty$ olduğunu gösterin.
:::

::: exercise exr:fejr-rate {level=3}
$f$ çember üzerinde Lipschitz olsun: uzaklık çember üzerinde alınmak üzere $|x - y| \le \pi$ için $|f(x) - f(y)| \le K |x - y|$.

1. $\lVert \sigma_N f - f \rVert_\infty \le \frac{K}{\pi} \int_0^\pi t F_N(t) \, dt$ olduğunu gösterin.
2. $a = \frac{1}{N + 1}$'de bölün ve @prop:fejr-fejer-formula önermesinin 4. maddesini kullanarak şunu elde edin:
$$ \lVert \sigma_N f - f \rVert_\infty \le \frac{K}{\pi} \Big( \frac{1}{2(N + 1)} + \frac{\pi^2 \log (\pi (N + 1))}{N + 1} \Big) . $$
3. $f = \cos \theta$ için, $N \ge 1$ iken $\lVert \sigma_N f - f \rVert_\infty = \frac{1}{N + 1}$ olduğunu gösterin. Demek ki $f$ ne kadar pürüzsüz olursa olsun $\frac{1}{N}$ mertebesi iyileştirilemez.
:::

::: exercise exr:fejr-jordan-tauber {level=3}
Bu alıştırma, $[-\pi, \pi]$ üzerinde sınırlı değişimli, toplam değişimi $V$ olan bir $f$ fonksiyonu için @thm:fejr-jordan teoreminin ikinci bir ispatını verir.

1. $p$, $q$ artan ve $p(-\pi) = q(-\pi) = 0$ olmak üzere $f = f(-\pi) + p - q$ yazın (@thm:bv-jordan). @thm:fejr-jordan ispatındaki katmanlı pasta formülüyle, $n \ne 0$ için $|\hat f(n)| \le \frac{V}{\pi |n|}$ olduğunu gösterin.
2. Hardy'nin Tauber türü teoremi: $\sum a_n$, $s$'ye Cesàro toplanabilir ve her $n \ge 1$ için $n |a_n| \le C$ olsun. $M > N$ için şunu gösterin:
$$ s_N - \sigma_M = \frac{N + 1}{M - N} (\sigma_M - \sigma_N) - \frac{1}{M - N} \sum_{k=N+1}^{M} (s_k - s_N) , $$
ve $M = \lfloor (1 + \varepsilon) N \rfloor$ ile $\limsup_N |s_N - s| \le C \varepsilon$ olduğunu çıkarın. Demek ki $s_N \to s$ olur.
3. Böyle $f$'ler için @thm:fejr-jordan teoremini ispatlamak üzere madde 1 ve 2'yi @thm:fejr-fejer teoreminin 3. maddesiyle birleştirin.
:::

::: exercise exr:fejr-gibbs-sawtooth {level=3}
$Q_N(x) = \sum_{k=1}^{N} \frac{\sin kx}{k}$, @ex:cip-sawtooth örneğindeki $\frac{\pi - x}{2}$ testere dişinin kısmi toplamları olsun.

1. $Q_N(x) = \frac12 \int_0^x D_N(t) \, dt - \frac{x}{2}$ olduğunu gösterin.
2. $h$, @lem:fejr-dirichlet-integrals ispatındaki gibi olmak üzere $Q_N(x) = \operatorname{Si} \big( (N + \frac12) x \big) - \frac{x}{2} + R_N(x)$ olduğunu gösterin; burada $R_N(x) = \frac12 \int_0^x h(t) \sin \big( (N + \frac12) t \big) \, dt$'dir. Kısmi integrasyonla, $0 \le x \le \pi$ için $|R_N(x)| \le \frac{C}{N}$ olduğunu gösterin; burada $C$ sabiti ne $x$'e ne de $N$'ye bağlıdır.
3. $\max_{[0, \pi]} Q_N \to \operatorname{Si}(\pi)$ olduğunu, her $\delta > 0$ için $Q_N \to \frac{\pi - x}{2}$ yakınsamasının $[\delta, \pi]$ üzerinde düzgün olduğunu ve aşmanın, $\pi$ olan sıçramanın $(\operatorname{Si}(\pi) - \frac{\pi}{2})/\pi = 0.0895$ katı olduğunu çıkarın.
:::

::: exercise exr:fejr-tauber {level=3 source=tauber1897}
Tauber 1897'de, terimleri küçük olan Abel toplanabilir bir serinin yakınsadığını ispatladı. $\sum a_n$, $s$'ye Abel toplanabilir ve $n a_n \to 0$ olsun. Şunu gösterin:
$$ \Big| s_N - \sum_n a_n r^n \Big| \le (1 - r) \sum_{n \le N} n |a_n| + \frac{1}{N (1 - r)} \sup_{n > N} n |a_n| , $$
sonra $r = 1 - \frac1N$ alın ve $s_N \to s$ sonucuna varın. Ardından @exr:fejr-abel-not-cesaro ile, $n a_n \to 0$ varsayımının kaldırılamayacağını gösterin.
:::

::: exercise exr:fejr-lebesgue-fejer-1900 {level=4 source=fejer1900}
Fejér, tek yönlü limitlerin var olduğu her noktada ortalamaların $\frac12 (f(\theta+) + f(\theta-))$'ye yakınsadığını ispatladı. Sınırsız fonksiyonlar için daha güçlü bir biçimi ispatlayın. $f \in L^1(\mathbb{T})$ ve $c$ bir sayı olsun; ayrıca şu geçerli olsun:
$$ \int_0^h |f(\theta + t) + f(\theta - t) - 2c| \, dt = o(h) \qquad (h \to 0+) . $$

1. @cor:fejr-lebesgue-points ispatındaki bölmeyle $\sigma_N f(\theta) \to c$ olduğunu gösterin.
2. $\theta$'da tek yönlü limitleri olan, $\theta$'dan uzakta sınırlı olan ya da olmayan integrallenebilir $f$ için Fejér'in sonucunu çıkarın.
3. $[-\pi, \pi]$ üzerinde $f(\theta) = \log |\theta|$ ve $\theta_0 = \frac{\pi}{2}$ olsun. Dini testi, Dirichlet-Jordan testi ve madde 1'den hangileri $\theta_0$'da uygulanır? Hangileri $0$'da uygulanır?
:::

::: exercise exr:fejr-dense-divergence {level=4 source=duboisreymond1876}
Du Bois-Reymond, Fourier serisi bir noktada ıraksayan sürekli bir fonksiyon buldu. Bu alıştırma ıraksaklığı yoğun bir kümeye yayar. $x_1, x_2, \dots$, çemberin noktalarından oluşan ve $\pi$'nin her rasyonel katının sonsuz sayıda kez geçtiği bir dizi olsun; $f(\theta) = \sum_q \frac{1}{q^2} B_{m_q, n_q}(\theta - x_q)$ de @thm:fejr-divergent içindeki bloklarla tanımlansın.

1. $f$'nin sürekli olduğunu ve bir ötelemenin $S_N$'sinin, $S_N$'nin ötelemesi olduğunu gösterin.
2. $S_{m_q} f(x_q) \ge q \log 2 - 2 (1 + \pi) \sum_{p \ge 1} \frac{1}{p^2}$ olduğunu gösterin.
3. $f$'nin kısmi toplamlarının $\pi$'nin her rasyonel katında sınırsız olduğu sonucuna varın.
:::

::: exercise exr:fejr-gibbs-compute {level=2 compute=true}
@alg:fejr-gibbs algoritmasıyla $N = 9$, $99$ ve $999$ için $S_N w$'nin $(0, \pi)$ üzerindeki en büyük değerini ve bu değerin alındığı noktayı hesaplayın. $1.18233$, $1.17901$ ve $1.17898$ değerlerini ve $\frac{\pi}{N + 1}$ noktalarını kontrol edin. Sonra $\frac{2}{\pi} \operatorname{Si}(\pi)$'yi Simpson kuralıyla hesaplayın ve tepelerin buna ne kadar hızlı yaklaştığını kestirin.
:::

::: exercise exr:fejr-lean-summable {level=2 lean=true}
Mathlib'li Lean'de `f : C(AddCircle T, ℂ)`, uzunluğu `T` olan çember üzerinde, `fourierCoeff f` Fourier katsayıları toplanabilir olan sürekli bir fonksiyon olsun. Fourier serisinin her `x` noktasında `f x`'e yakınsadığını `HasSum (fun n : ℤ => fourierCoeff f n * fourier n x) (f x)` biçiminde ispatlayın. `has_pointwise_sum_fourier_series_of_summable`'ı kullanın ve Kısım 2.5'teki Fejér teoreminin ikinci sonucuyla karşılaştırın.
:::

## Konuşalım

- Fourier, keyfî bir fonksiyonun, Fourier serisinin toplamı olduğunu öne sürdü. Bu bölüm, sürekli fonksiyonlarda bunun bozulabildiğini ve ortalamaların başarılı olduğunu buldu. “Bir serinin toplamı”nın ne anlama gelmesi gerektiğini ve Cesàro ile Abel toplamlarının bu adı hak edip etmediğini tartışın.
- Gibbs aşması $N$ büyüdükçe küçülmez, yine de seri her noktada yakınsar. İkisinin birlikte nasıl doğru olabildiğini, @fig:fejr-gibbs ile ve noktasal yakınsaklıkla düzgün yakınsaklık arasındaki farkla bir sınıf arkadaşınıza açıklayın.
- İyi çekirdek fikrini yalnızca ortalamaları bilen birine öğretin: ağırlıkları $0$ yakınında yoğunlaşmış ve toplamı $1$ olan bir ağırlıklı ortalama, sürekli bir fonksiyonun değerini neden geri verir? @fig:fejr-good-kernel ve bir formül kullanın.
- Proje: bir sıçraması ve bir köşesi olan, seçtiğiniz bir fonksiyon için $200$'e kadar $N$ ile $S_N f$ ve $\sigma_N f$'yi çizen kısa bir program yazın. Sıçramanın yakınındaki ve ondan uzaktaki en büyük hatayı ölçün ve bulduğunuz iki hızı sunun.
