---
title: Çözümler
source: content/N6-measure/08-lp-spaces/solutions.md
source_hash: "06c5cd32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lsp-norms
1. $\lVert f \rVert_1 = \frac12$, $\lVert f \rVert_2 = (\frac13)^{1/2} \approx 0.577$ ve $\lVert f \rVert_\infty = 1$.
2. $7$, $5$ ve $4$.
3. $\{|f| > 1\}$ kümesi artık $\frac12$ noktasıdır ve sıfır ölçülü bir kümedir. Bu yüzden $1$, hemen her yerde $|f| \le M$ olacak şekildeki en küçük $M$ olarak kalır.
:::

::: answer chk:lsp-holder
1. $\frac43$ ve $5$.
2. $ab = 3$ ve $\frac{a^2}{2} + \frac{b^2}{2} = 5$, yani $3 \le 5$. Eşitlik için $b = a^{p - 1} = 3$ olmalıdır.
3. $\int_0^1 x^{-p/3} \, dx < \infty$ koşulu ancak ve ancak $p < 3$ ise sağlanır. Fonksiyon sınırlı değildir, bu yüzden $L^\infty$ içinde değildir.
:::

::: answer chk:lsp-complete
1. $h_{k+1} - h_k = 2^{-k} \mathbf{1}_{[0, 2^{-k}]}$, bu yüzden normu $4^{-k}$'dır. Zarf $G = \sum_{j \ge 1} 2^{-j} \mathbf{1}_{[0, 2^{-j}]}$ fonksiyonudur. Bu fonksiyon $(2^{-m-1}, 2^{-m}]$ üzerinde $1 - 2^{-m}$ değerini alır ve $\int G = \sum_j 4^{-j} = \frac13$ olur.
2. Minkowski eşitsizliği gereğince $\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + \sum_{j < K} \lVert h_{j+1} - h_j \rVert_p$ olur ve toplamın her terimi en çok $2^{-j}$'dir.
3. Evet, çünkü $\lVert f_m - f_n \rVert_\infty \le \sup |f_m - f_n|$.
:::

::: answer chk:lsp-dense
1. $\frac{1}{2n} \le 0.01$ koşulu için $n \ge 50$ gerekir.
2. $[0, 2]$ ve $[-h, 2 - h]$ aralıkları, uzunluğu $|h|$ olan iki parça kadar farklıdır, bu yüzden norm $2|h|$'dir.
3. $a^+ - a^- = a$ olduğundan fark $t_1 + \sum_{j < k} (t_{j+1} - t_j) = t_k$ olur.
:::

::: answer chk:lsp-modes
1. Hemen her yerde: evet, çünkü $n > 1/x$ için $f_n(x) = 0$ olur, yani yakınsama yalnızca $x = 0$ noktasında bozulur. Ölçüde ve $L^1$ içinde: evet, çünkü $\lVert f_n \rVert_1 = \frac1n$. $L^\infty$ içinde: hayır, çünkü $\lVert f_n \rVert_\infty = 1$.
2. Küme $(0, \frac1n)$'dir ve ölçüsü $\frac1n$'dir.
3. Sonlu ölçü varsayımı, çünkü $m(\mathbb{R}) = \infty$. Tümsekler her yerde $0$'a yakınsar ama $m\{\mathbf{1}_{[n, n + 1]} > \frac12\} = 1$ olur.
:::

::: answer chk:lsp-convolution
1. $f * g(x) = m([0, 1] \cap [x - 2, x])$ fonksiyonu $[0, 1]$ üzerinde $0$'dan $1$'e çıkar, $[1, 2]$ üzerinde $1$ olur ve $[2, 3]$ üzerinde $0$'a iner. $p = \infty$ için: $1 \le 1 \cdot 1$. $p = 1$ için: $\int f * g = 2 = 1 \cdot 2$, yani eşitlik vardır.
2. Değer $\int_{x - 1}^{x} \varphi_\varepsilon$ ifadesidir. $[-\varepsilon, \varepsilon] \subseteq [x - 1, x]$ olduğunda, yani $\varepsilon \le x \le 1 - \varepsilon$ için bu değer $1$'dir.
3. Hölder eşitsizliği, her $x$ için $\int |g(x - y)| \varphi_\varepsilon(y) \, dy$ ifadesini $\lVert g \rVert_p \lVert \varphi_\varepsilon \rVert_q$ ile sınırlar, bu yüzden hiçbir nokta kaybolmaz.
:::

::: answer chk:lsp-hilbert
1. Sabit $\int_0^1 x^2 \, dx = \frac13$'tür. Uzaklığın karesi $\frac15 - \frac19 = \frac{4}{45}$'tir, yani uzaklık $\frac{2}{3 \sqrt 5} \approx 0.298$'dir.
2. $\lVert x + y \rVert_\infty = \lVert x - y \rVert_\infty = 1$, bu yüzden sol taraf $2$'dir. Sağ taraf $4$'tür.
3. $g(x) = x$. En iyi $A$ değeri $\lVert g \rVert_2 = \frac{1}{\sqrt 3}$'tür ve $f = g$ için elde edilir.
:::

::: answer chk:lsp-compact
1. Bunlar sınırlıdır ve her biri için $|h| \le 1$ iken $\lVert \tau_h f - f \rVert_1 = 2|h|$ olur. Kuyruk koşulu bozulur: $k > R$ için bütün $1$ kütlesi $|x| > R$ bölgesinde yer alır.
2. $[0, 1 - h]$ üzerinde $\sin(2 \pi k (x + h)) = -\sin(2 \pi k x)$ olur, bu yüzden orada fark $-2 w_k$'dir. Normunun karesi yaklaşık $4 \cdot \frac12 = 2$'dir, yani norm yaklaşık $\sqrt 2$'dir.
3. Evet. $t \mapsto \mathbf{1}_{[0, t]}$ dönüşümü $L^1$ içine sürekli bir dönüşümdür, çünkü $\lVert \mathbf{1}_{[0, s]} - \mathbf{1}_{[0, t]} \rVert_1 = |s - t|$. Bu yüzden küme, kompakt $[0, 1]$ aralığının görüntüsüdür ve kompakttır.
:::

::: answer chk:lsp-link-p1
1. $\frac12$, $\frac{1}{\sqrt 3} \approx 0.577$ ve $1$.
2. Olasılıkta yakınsar, çünkü $\mathbb{P}(X_n > \varepsilon) \le \frac1n$. $p < \infty$ için $L^p$ içinde de yakınsar, çünkü $\lVert X_n \rVert_p = n^{-1/p}$. $L^\infty$ içinde yakınsamaz ve hemen hemen kesin yakınsama her seçim için geçerli değildir: uzunluğu $\frac1n$ olan aralıkları $[0, 1)$ çevresine uç uca dizin. $\sum \frac1n = \infty$ olduğundan bu aralıklar her noktayı sonsuz kez örter.
3. $\sigma = \frac12$, yani $\lVert \overline{X}_n - \frac12 \rVert_2 = \frac{1}{2 \sqrt n}$.
:::

## Alıştırmalar

::: solution exr:lsp-indicator
$p < \infty$ için $\int |c \mathbf{1}_A|^p = |c|^p \mu(A)$, yani $\lVert c \mathbf{1}_A \rVert_p = |c| \mu(A)^{1/p}$. $\mu(A) > 0$ olduğundan $\lVert c \mathbf{1}_A \rVert_\infty = |c|$. $\mu(A) = \infty$ ise $\mathbf{1}_A$ yalnızca $L^\infty$ içindedir.
:::

::: solution exr:lsp-conjugate
Eşlenikler $3$, $2$ ve $\frac32$'dir. $\frac1p + \frac1q = 1$ koşulundan $p + q = pq$ bulunur, yani $(p - 1)(q - 1) = pq - p - q + 1 = 1$ ve $q = 1 + \frac{1}{p - 1} = \frac{p}{p - 1}$ olur.
:::

::: solution exr:lsp-inverse-sqrt
$(0, 1)$ üzerinde $\int_0^1 x^{-ap} \, dx < \infty$ koşulu ancak ve ancak $ap < 1$ ise sağlanır. Fonksiyon $0$ yakınında sınırlı değildir, bu yüzden $L^\infty(0, 1)$ içinde değildir. $(1, \infty)$ üzerinde $\int_1^\infty x^{-ap} \, dx < \infty$ koşulu ancak ve ancak $ap > 1$ ise sağlanır ve $x^{-a} \le 1$ olduğundan fonksiyon $L^\infty$ içindedir. $(0, \infty)$ üzerinde sonlu bir $p$ için hem $ap < 1$ hem $ap > 1$ gerekirdi, $p = \infty$ ise $0$ yakınında bozulur.
:::

::: solution exr:lsp-decay
$1 < s < \infty$ için $\int_{\mathbb{R}} (1 + |x|)^{-s} \, dx = \frac{2}{s - 1}$ olur ve $s = 1$ için integral $\infty$'dur. Fonksiyon en çok $1$'dir. Bu, ilk iddiayı ispatlar. Şimdi $(1 + |x|)^{-1/p}$ fonksiyonu $L^r$ içindedir, çünkü $\frac rp > 1$, ama $L^p$ içinde değildir. Ayrıca $x^{-1/r} \mathbf{1}_{(0, 1)}$ fonksiyonu $L^p$ içindedir, çünkü $\frac pr < 1$, ama $L^r$ içinde değildir.
:::

::: solution exr:lsp-ell-p
$r < \infty$ için $\sum_k k^{-r/p} < \infty$ olur, çünkü $\frac rp > 1$. $r = \infty$ için $k^{-1/p} \le 1$'dir. Ama $\sum_k (k^{-1/p})^p = \sum_k \frac1k = \infty$.
:::

::: solution exr:lsp-typewriter
$f_n$ fonksiyonu, uzunluğu $2^{-k}$ olan bir parçanın gösterge fonksiyonudur; burada $2^k \le n + 1 < 2^{k+1}$. Bu yüzden $\lVert f_n \rVert_p = 2^{-k/p} \to 0$ ve $m\{f_n > \varepsilon\} \le 2^{-k} \to 0$. Ama $\lVert f_n \rVert_\infty = 1$. Uzunluğu $2^{-k}$ olan parçalarla yapılan gezinmenin ilk parçası $[0, 2^{-k}]$'dir ve bu gösterge fonksiyonları her $x > 0$ noktasında $0$'a yakınsar.
:::

::: solution exr:lsp-three-holder
$\frac1s = \frac1q + \frac1r$ olsun. O zaman $s > 1$ ve $s$, $p$'nin eşleniğidir. Hölder eşitsizliği $\int |f g h| \le \lVert f \rVert_p \lVert g h \rVert_s$ verir. $\frac qs$ ve $\frac rs$ üsleri eşlenik olduğundan Hölder eşitsizliği bir kez daha uygulanınca şu bulunur:
$$ \int |g|^s |h|^s \le \Big( \int |g|^q \Big)^{s/q} \Big( \int |h|^r \Big)^{s/r} , $$
yani $\lVert g h \rVert_s \le \lVert g \rVert_q \lVert h \rVert_r$ olur.
:::

::: solution exr:lsp-limit-infinity
$M = \lVert f \rVert_\infty$ olsun ve $0 < t < M$ olsun. $A = \{|f| > t\}$ kümesi için $\mu(A) > 0$'dır ve Markov eşitsizliği gereğince $\mu(A) \le t^{-r} \lVert f \rVert_r^r < \infty$. O zaman $\lVert f \rVert_p \ge t \mu(A)^{1/p} \to t$, yani $\liminf_p \lVert f \rVert_p \ge M$. $M < \infty$ ve $p > r$ ise hemen her yerde $|f|^p \le M^{p - r} |f|^r$ olur, bu yüzden $\lVert f \rVert_p \le M^{1 - r/p} \lVert f \rVert_r^{r/p} \to M$.
:::

::: solution exr:lsp-interpolation
$|f|^p = |f|^{p \theta} |f|^{p (1 - \theta)}$ yazın ve Hölder eşitsizliğini $\frac{p_0}{p \theta}$ ve $\frac{p_1}{p (1 - \theta)}$ üsleriyle kullanın. Bunlar eşleniktir, çünkü $\frac{p \theta}{p_0} + \frac{p (1 - \theta)}{p_1} = 1$. Böylece şu bulunur:
$$ \int |f|^p \le \Big( \int |f|^{p_0} \Big)^{p \theta / p_0} \Big( \int |f|^{p_1} \Big)^{p (1 - \theta) / p_1} = \lVert f \rVert_{p_0}^{p \theta} \lVert f \rVert_{p_1}^{p (1 - \theta)} . $$
Her iki tarafın $p$-inci kökünü alın.
:::

::: solution exr:lsp-escape
Her $x$ için $k > x$ olunca $f_k(x) = 0$ olur. Ama her $k$ ve $p$ için $m\{f_k > \frac12\} = 1$ ve $\lVert f_k \rVert_p = 1$'dir. $\mu(X) < \infty$ koşulu sağlanmaz.
:::

::: solution exr:lsp-nearest-step
$V_n$ sonlu boyutludur, bu yüzden kapalıdır. $Pf$, $I_j = (\frac{j - 1}{n}, \frac jn)$ üzerinde $c_j = n \int_{I_j} f$ olsun. O zaman her $j$ için $\int (f - Pf) \mathbf{1}_{I_j} = 0$'dır, yani $f - Pf \in V_n^\perp$ ve @thm:lsp-projection içindeki 3. madde uygulanır. $f(x) = x$ için her $I_j$ üzerinde hata $f - Pf$, $c_j$ orta nokta olmak üzere $x - c_j$'dir, bu yüzden $\int_{I_j} (x - c_j)^2 \, dx = \frac{1}{12 n^3}$. Uzaklığın karesi $\frac{1}{12 n^2}$'dir ve uzaklık $\frac{1}{2 \sqrt 3 \, n}$'dir.
:::

::: solution exr:lsp-mollify-error
$u = \mathbf{1}_{[0, 1]} * \varphi_\varepsilon$ olsun, yani $u(x) = \int_{x - 1}^x \varphi_\varepsilon$, ve $\Phi(x) = \int_{-\infty}^x \varphi_\varepsilon$ olsun. $x \le 1 - \varepsilon$ için $u(x) = \Phi(x)$'tir ve $[\varepsilon, \infty)$ üzerinde $\Phi = 1$'dir. Bu yüzden $(-\infty, 1 - \varepsilon]$ üzerinde hata, $x < 0$ için $\Phi$, $x \ge 0$ için $1 - \Phi$'dir. Tonelli teoremi gereğince şu bulunur:
$$ \int_{-\infty}^0 \Phi + \int_0^\infty (1 - \Phi) = \int y^- \varphi_\varepsilon(y) \, dy + \int y^+ \varphi_\varepsilon(y) \, dy = \int |y| \varphi_\varepsilon(y) \, dy = \varepsilon \int |y| \varphi(y) \, dy . $$
$\varphi$ çift olduğundan $u(1 - x) = u(x)$ olur ve $[\varepsilon, \infty)$ üzerindeki hata aynıdır. $(-\infty, 1 - \varepsilon]$ ve $[\varepsilon, \infty)$ parçaları $\mathbb{R}$'yi örter ve $[\varepsilon, 1 - \varepsilon]$ üzerinde kesişir; orada $u = 1$ ve hata $0$'dır. Bu yüzden toplam hata $2 \varepsilon \int |y| \varphi(y) \, dy$'dir.
:::

::: solution exr:lsp-compute
`examples/N6/lp` paketi iki oranı aşağıdaki gibi bulur. `Trials(p, 10, 10000, 1)` vektörleri sabit bir tohumla çeker ve en büyük oranları döndürür.

```go file=examples/N6/lp/lp.go region=ratios
q := Conjugate(p)
prod := make([]float64, len(a))
sum := make([]float64, len(a))
for i := range a {
    prod[i] = a[i] * b[i]
    sum[i] = a[i] + b[i]
}
h = Norm(prod, 1) / (Norm(a, p) * Norm(b, q))
m = Norm(sum, p) / (Norm(a, p) + Norm(b, p))
```

$p = \frac32, 2, 3, 6$ için en büyük $H$ değerleri $0.979$, $0.989$, $0.984$ ve $0.960$, en büyük $M$ değerleri $0.981$, $0.974$, $0.987$ ve $0.998$ olmuştur. Hepsi $1$'in altındadır; Hölder ve Minkowski eşitsizlikleri de bunu söyler. $H$ değeri $0.99$'un altında kalır, $M$ ise büyük $p$ için $1$'e yaklaşır. Hölder eşitsizliğinde eşitlik $b_i = |a_i|^{p - 1} \operatorname{sign} a_i$ için sağlanır, çünkü o zaman $|b|^q = |a|^p$. Minkowski eşitsizliğinde eşitlik $b = 2a$ için sağlanır. Paketin testleri ikisini de kontrol eder.
:::

::: solution exr:lsp-lean
Mathlib'in `eLpNorm` tanımı $p \in [0, \infty]$ alır ve üçgen eşitsizliği için ölçülebilirlik gerekmez.

```lean
import Mathlib.MeasureTheory.Function.LpSeminorm.TriangleInequality

open MeasureTheory
open scoped ENNReal

theorem minkowski_eLpNorm {α : Type*} [MeasurableSpace α] (μ : Measure α) {p : ℝ≥0∞}
    (hp : 1 ≤ p) (f g : α → ℝ) :
    eLpNorm (f + g) p μ ≤ eLpNorm f p μ + eLpNorm g p μ :=
  eLpNorm_add_le hp
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edilmiştir.
:::

::: solution exr:lsp-dominated-measure
$L^p$ içinde $f_k \to f$ değilse bir $\delta > 0$ ve $\lVert f_k - f \rVert_p \ge \delta$ koşulunu sağlayan bir alt dizi vardır. Bu alt dizi hâlâ ölçüde yakınsar, bu yüzden @prop:lsp-riesz-subsequence gereğince onun bir alt dizisi hemen her yerde $f$'ye yakınsar. O zaman hemen her yerde $|f| \le g$ olur ve $|f_k - f|^p \le (2g)^p$ integrallenebilirdir. Baskın yakınsaklık teoremi gereğince bu ikinci alt dizi boyunca $\lVert f_k - f \rVert_p \to 0$ olur. Bu, $\delta$'nın seçimiyle çelişir.
:::

::: solution exr:lsp-clarkson
1. $(a + b, a - b)$ çifti için @prop:lsp-inclusions içindeki 2. madde gereğince $|a + b|^p + |a - b|^p \le \big( (a + b)^2 + (a - b)^2 \big)^{p/2} = 2^{p/2} (a^2 + b^2)^{p/2}$. $t \mapsto t^{p/2}$ dışbükey olduğundan $\big( \frac{a^2 + b^2}{2} \big)^{p/2} \le \frac{|a|^p + |b|^p}{2}$. İkisi birlikte $2^{p/2} \cdot 2^{p/2 - 1} = 2^{p - 1}$ sınırını verir.
2. $a = f(x)$ ve $b = g(x)$ koyun, $2^p$'ye bölün ve integralini alın.
3. Madde 2'den $\lVert \frac{f + g}{2} \rVert_p^p \le 1 - \lVert \frac{f - g}{2} \rVert_p^p \le 1 - (\delta / 2)^p$ bulunur.
:::

::: solution exr:lsp-riesz-dual
1. $\mu[0, 1] = 1$ olduğundan @prop:lsp-inclusions gereğince $\lVert f \rVert_p \le \lVert f \rVert_2$. Bu yüzden $\Lambda$, $L^2$ üzerinde sınırlıdır ve @prop:lsp-l2-functional, $f \in L^2$ için $\Lambda f = \int f g$ olacak şekilde bir $g \in L^2$ verir.
2. $g_N = g \mathbf{1}_{\{|g| \le N\}}$ olsun. $f$ test fonksiyonu sınırlıdır, bu yüzden $L^2$ içindedir ve $f g = |g_N|^q$ olur. $(q - 1) p = q$ olduğundan şu geçerlidir:
$$ \int |g_N|^q = \Lambda f \le C \lVert f \rVert_p = C \Big( \int |g_N|^q \Big)^{1/p} . $$
Böylece $\lVert g_N \rVert_q \le C$ ve monoton yakınsaklık teoremi $\lVert g \rVert_q \le C$ verir.
3. $f \in L^p$ için $f \mathbf{1}_{\{|f| \le N\}}$ kesilmiş fonksiyonları $L^2$ içindedir ve baskın yakınsaklık gereğince $L^p$ içinde $f$'ye yakınsar. $f$, $f'$ olarak değiştiğinde hem $\Lambda f$ hem de $\int f g$ en çok $C \lVert f - f' \rVert_p$ kadar değişir; ikincisi için Hölder eşitsizliği kullanılır. Bu yüzden formül limite geçer.
:::

::: solution exr:lsp-kr-converse
$\delta > 0$ olsun ve $f_1, \dots, f_N$ merkezli $\delta$ yarıçaplı yuvarlar $\mathcal{F}$'yi örtsün. Her $f \in \mathcal{F}$ için $\lVert f - f_i \rVert_p < \delta$ olan bir $i$ vardır.

1. $\lVert f \rVert_p < \max_i \lVert f_i \rVert_p + \delta$.
2. @prop:lsp-translation gereğince, bütün $i$ ve $|h| < \eta$ için $\lVert \tau_h f_i - f_i \rVert_p < \delta$ olacak şekilde bir $\eta > 0$ vardır. $\tau_h$ normları koruduğundan $\lVert \tau_h f - f \rVert_p \le \lVert \tau_h (f - f_i) \rVert_p + \lVert \tau_h f_i - f_i \rVert_p + \lVert f_i - f \rVert_p < 3 \delta$.
3. Her $i$ için $|f_i|^p \mathbf{1}_{\{|x| > R\}}$, $|f_i|^p$ sınırı altında $R \to \infty$ iken $0$'a yakınsar. Bu yüzden baskın yakınsaklık, $\lVert f_i \mathbf{1}_{\{|x| > R\}} \rVert_p < \delta$ eşitsizliğini bütün $i$ için sağlayan bir $R$ verir. O zaman $\lVert f \mathbf{1}_{\{|x| > R\}} \rVert_p < 2 \delta$.
:::
