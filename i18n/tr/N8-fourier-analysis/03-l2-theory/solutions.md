---
title: "Çözümler"
source: content/N8-fourier-analysis/03-l2-theory/solutions.md
source_hash: "6894195b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ltwo-examples
1. Katsayılar $3$'te $1$, $-1$'de $2$ ve başka yerlerde $0$'dır, dolayısıyla enerji $1 + 4 = 5$'tir.
2. $n = 1$ ve $n = -1$'in her biri için $|\hat f(n)|^2 = \frac{4}{\pi^2}$'dir ve çift bunun iki katını taşır.
3. Kare dalga $0$'da ve $\pi$'de sıçrar, dolayısıyla sürekli değildir ve @prop:fser-derivative uygulanamaz. Türevi hemen her yerde $0$'dır ve enerjisi $0$'dır, oysa $\sum n^2 |\hat f(n)|^2 = \sum_{n \text{ tek}} \frac{4}{\pi^2}$ ıraksar.
:::

::: answer chk:ltwo-completeness
1. @eq:ltwo-projection gereğince $\lVert f - S_N f \rVert_2^2 = \sum_{|n| > N} |\hat f(n)|^2$'dir ve $N$ büyüdükçe toplam terim kaybeder.
2. $|\theta|$'nın katsayıları gerçektir ve $n$'ye göre çifttir; $\operatorname{sign} \theta$'nın katsayıları ise, tek sayı olan $n$'ler için $-\frac{2i}{\pi n}$'dir ve $n$'ye göre tek fonksiyondur. $\sum \overline{\hat f(n)} \hat g(n)$ toplamının $n$ ve $-n$ terimleri birbirini götürür ve ortalama $0$'dır. İntegrand tek fonksiyondur, dolayısıyla integrali $0$'dır.
3. İspat, $F_N \ge 0$'dan çıkan $\frac{1}{2\pi} \int |F_N| = 1$ eşitliğini kullanır. $|D_N|$'lerin ortalamaları, sonsuza ıraksayan Lebesgue sabitleridir.
:::

::: answer chk:ltwo-riesz-fischer
1. Hayır. Parseval özdeşliği $\lVert f \rVert_2^2 = \sum_n 1 = \infty$ verirdi.
2. $\sum_{n \ne 0} \frac{1}{n^2} = \frac{\pi^2}{3}$ sonludur, dolayısıyla @thm:ltwo-riesz-fischer $f$'yi verir. $f(-\theta)$ fonksiyonunun katsayıları $\hat f(-n) = \hat f(n)$'dir, dolayısıyla teklik gereğince hemen her yerde $f(-\theta) = f(\theta)$ olur ve $f$ çift fonksiyondur. $\overline{f(-\theta)}$ fonksiyonunun katsayıları $\overline{\hat f(n)} = \hat f(n)$'dir, dolayısıyla hemen her yerde $f(\theta) = \overline{f(-\theta)}$ olur. $f$ çift olduğundan bu $f(\theta) = \overline{f(\theta)}$ verir, dolayısıyla $f$ gerçek değerlidir.
3. $\sum_{|n| \le N} c_n e_n$ kısmi toplamları $L^2(\mathbb{T})$ içinde bir Cauchy dizisi oluşturur. Tamlık bir limit verir ve bu limit $f$ fonksiyonudur.
:::

::: answer chk:ltwo-sobolev
1. $\lVert e_n \rVert_{H^s} = (1 + n^2)^{s/2}$. $\lVert e_n \rVert_2 = 1$ ve $\lVert e_n \rVert_{H^1} = (1 + n^2)^{1/2}$ sınırsız olduğundan hiçbir $C$ sabiti işe yaramaz.
2. Üçgen dalga $s < \frac32$ için $H^s$ içindedir, dolayısıyla $\frac12 < s < \frac32$ olan her $s$ uygundur, örneğin $s = 1$.
3. $\lVert \cos \rVert_2^2 = \lVert \cos' \rVert_2^2 = \lVert \cos'' \rVert_2^2 = \frac12$, dolayısıyla @eq:ltwo-sobolev-norm $\frac12 (1 + 2 + 1) = 2$ verir. @def:ltwo-sobolev gereğince $(1 + 1)^2 (\frac14 + \frac14) = 2$'dir. Demek ki $\lVert \cos \rVert_{H^2} = \sqrt 2$ olur.
:::

::: answer chk:ltwo-absolute
1. $e_1$'in $1$'deki katsayısı $1$'dir; $1 + e_{-1}$'in $0$'daki ve $-1$'deki katsayıları $1$'dir. Evrişim $n = 1$'de ve $n = 0$'da $1$ verir. Doğrudan, $e_1 (1 + e_{-1}) = e_1 + 1$'dir.
2. @thm:ltwo-bernstein, $\alpha = 1$ ile $\sum |\hat f(n)| < \infty$ verir. Formül $\sum |\hat f(n)| = \frac{\pi}{2} + \frac{4}{\pi} \cdot \frac{\pi^2}{8} = \pi$ verir; $n \ne 0$ için $\hat f(n) (-1)^n = |\hat f(n)|$ olduğundan bu, $f(\pi)$'dir.
3. Kare dalga sıçrar, dolayısıyla hiçbir mertebeden Hölder sürekli değildir. $\sum_{n \text{ tek}} \frac{2}{\pi |n|} = \infty$ olduğundan katsayıları toplanabilir değildir.
:::

::: answer chk:ltwo-measures
1. $\hat\delta_\pi(n) = e^{-in\pi} = (-1)^n$. Dizi, @thm:ltwo-herglotz gereğince ya da form $|\sum_j (-1)^j z_j|^2$'ye eşit olduğundan doğrudan, pozitif tanımlıdır.
2. Form $\sum_{j,k} c_{j-k} z_j \overline{z_k} = 3 \cdot 1 + 4 \cdot (1 \cdot (-1)) = -1$'dir: üç köşegen terimi ve $|j - k| = 1$ olan dört terim. Demek ki $c$ pozitif tanımlı değildir ve pozitif bir ölçünün katsayı dizisi değildir.
3. Teklik gereğince (@prop:ltwo-measure-unique) $\delta_0$.
:::

::: answer chk:ltwo-sums
1. $\zeta(6) = (-1)^{4} \frac{2^5 \pi^6}{6!} \cdot \frac{1}{42} = \frac{32 \pi^6}{720 \cdot 42} = \frac{\pi^6}{945}$.
2. $k = 1$ için $\sum \frac{1}{|n|}$ serisi ıraksar ve $g_1$, $0$'da sıçrar. $\pm n$ terimleri birbirini götürdüğünden $g_1$'in $0$'daki simetrik kısmi toplamları $0$'dır. Bu, @thm:fejr-jordan teoreminin öngördüğü gibi, $g_1(0+) = B_1(0) = -\frac12$ ile $g_1(0-) = B_1(1) = \frac12$'nin ortalamasıdır.
3. $B_2(\frac12) = -\frac{1}{12}$'dir ve sağ taraf $\frac{1}{2\pi^2} \sum_{n \ne 0} \frac{(-1)^n}{n^2} = \frac{1}{\pi^2} \sum_{n \ge 1} \frac{(-1)^n}{n^2}$'dir. Demek ki $\sum_{n \ge 1} \frac{(-1)^n}{n^2} = -\frac{\pi^2}{12}$ olur.
:::

## Çözümler

::: solution exr:ltwo-energy-wave
$\cos \theta = \frac12 (e_1 + e_{-1})$ ve $2 \sin 3\theta = -i e_3 + i e_{-3}$. Enerji $\frac14 + \frac14 + 1 + 1 = \frac52$'dir. Doğrudan, $\frac{1}{2\pi} \int \cos^2 = \frac12$, $\frac{1}{2\pi} \int 4 \sin^2 3\theta = 2$ ve ortogonallik gereğince çapraz terim $\frac{1}{2\pi} \int 4 \cos \theta \sin 3\theta = 0$'dır.
:::

::: solution exr:ltwo-abs-sine
$\frac{1}{2\pi} \int \sin^2 = \frac12$. Ortalama $\frac{4}{\pi^2}$, $n = \pm 2m$ çifti ise $\frac{8}{\pi^2 (4m^2 - 1)^2}$ taşır. Demek ki $\frac12 = \frac{4}{\pi^2} + \frac{8}{\pi^2} \sum_{m \ge 1} \frac{1}{(4m^2 - 1)^2}$ olur ve toplam $\frac{\pi^2}{8} (\frac12 - \frac{4}{\pi^2}) = \frac{\pi^2 - 8}{16}$'dır.
:::

::: solution exr:ltwo-sobolev-sine
$\hat{\sin}(\pm 1) = \mp \frac{i}{2}$, dolayısıyla $\lVert \sin \rVert_{H^1}^2 = 2 \cdot 2 \cdot \frac14 = 1$ olur. @eq:ltwo-sobolev-norm ile $\lVert \sin \rVert_2^2 + \lVert \cos \rVert_2^2 = \frac12 + \frac12 = 1$ olur.
:::

::: solution exr:ltwo-lean
Lemma, bir `Fact (0 < T)` örneği olan her $T$ için ifade edilmiştir; dosya bu örneği $T = 2\pi$ için sağlar. `haarAddCircle` ölçüsü bir olasılık ölçüsüdür, dolayısıyla integral zaten $|f|^2$'nin ortalamasıdır ve $\frac{1}{2\pi}$ çarpanı görünmez. Bir aralık üzerinde `tsum_sq_fourierCoeffOn`, $(b - a)^{-1}$ çarpanını içerir.

```lean
import Mathlib.Analysis.Fourier.AddCircle

open scoped Real
open MeasureTheory AddCircle

instance : Fact (0 < 2 * π) := ⟨Real.two_pi_pos⟩

example (f : Lp ℂ 2 (haarAddCircle (T := 2 * π))) :
    ∑' n : ℤ, ‖fourierCoeff f n‖ ^ 2 = ∫ t : AddCircle (2 * π), ‖f t‖ ^ 2 ∂haarAddCircle :=
  tsum_sq_fourierCoeff f

example : IsProbabilityMeasure (haarAddCircle (T := 2 * π)) := inferInstance

example (f : ℝ → ℂ) (hf : MemLp f 2 (volume.restrict (Set.Ioc (-π) π))) :
    ∑' n : ℤ, ‖fourierCoeffOn (by linarith [Real.pi_pos] : -π < π) f n‖ ^ 2
      = (π - -π)⁻¹ • ∫ x in -π..π, ‖f x‖ ^ 2 :=
  tsum_sq_fourierCoeffOn _ hf
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:ltwo-polarized
1. Katsayıları $i^k \hat f(n) + \hat g(n)$ olan $i^k f + g$'ye @eq:ltwo-parseval eşitliğini uygulayın. $a, b$ karmaşık sayıları için aynı $4 \overline{a} b = \sum_k i^k |i^k a + b|^2$ özdeşliği geçerlidir. $n$ üzerinden toplamak $4 \langle f, g \rangle = 4 \sum_n \overline{\hat f(n)} \hat g(n)$ verir.
2. Cauchy-Schwarz eşitsizliği gereğince $fg \in L^1$'dir. $u = \overline{f} e_n$ olsun. O zaman $\hat u(m) = \overline{\hat f(n - m)}$ ve 1. madde gereğince $\widehat{fg}(n) = \langle u, g \rangle = \sum_m \hat f(n - m) \hat g(m)$ olur. Seri, diziler için Cauchy-Schwarz eşitsizliği gereğince mutlak yakınsar.
:::

::: solution exr:ltwo-dirac-lebesgue
Fubini teoremi gereğince $|\hat\mu(n)|^2 = \iint e^{-in(\theta - \varphi)} \, d\mu(\theta) \, d\mu(\varphi)$ olur. $D_N$ çift fonksiyon olduğundan, $|n| \le N$ üzerinden toplamak integralin içinde $D_N(\theta - \varphi)$ verir. $D_N(t)/(2N + 1)$ fonksiyonları $1$ ile sınırlıdır; $|D_N(t)| \le 1/|\sin(t/2)|$ olduğundan $t \in 2\pi\mathbb{Z}$'de $1$'e, başka yerlerde $0$'a yakınsar. $\mu \times \mu$ ölçüsü sonludur, dolayısıyla baskın yakınsaklık $(\mu \times \mu)(\{\theta = \varphi\})$ limitini verir. Fubini gereğince bu, sayılabilir çokluktaki atomlar üzerinden bir toplam olan $\int \mu(\{\varphi\}) \, d\mu(\varphi) = \sum_a \mu(\{a\})^2$'dir. $\hat\mu(n) \to 0$ ise ortalamalar $0$'a yakınsar, dolayısıyla atom yoktur.
:::

::: solution exr:ltwo-sawtooth-sobolev
$n \ne 0$ için $\hat f(n) = \frac{(-1)^n i}{n}$ ve $\hat f(0) = 0$'dır. Demek ki $\lVert f \rVert_{H^s}^2 = 2 \sum_{n \ge 1} (1 + n^2)^s n^{-2}$ olur ve terimleri $n^{2s - 2}$ mertebesindedir. Bu, ancak ve ancak $2s - 2 < -1$, yani $s < \frac12$ ise yakınsar. Doğrudan $\frac{1}{2\pi} \int_{-\pi}^{\pi} \theta^2 \, d\theta = \frac{\pi^2}{3}$, Parseval gereğince de $\lVert f \rVert_2^2 = 2 \zeta(2) = \frac{\pi^2}{3}$ olur.
:::

::: solution exr:ltwo-poisson-positive
@prop:fejr-poisson-good önermesinin 1. maddesi gereğince $P_r$'nin katsayıları $r^{|n|}$'dir ve serisi mutlak yakınsaktır. $P_r(\theta) = \frac{1 - r^2}{1 - 2r \cos \theta + r^2} > 0$ olduğundan $d\mu = P_r(\theta) \, d\theta / 2\pi$ ölçüsü pozitiftir ve $\hat\mu(n) = \hat P_r(n) = r^{|n|}$ olur. @thm:ltwo-herglotz teoreminin kolay yönü gereğince dizi pozitif tanımlıdır. Ölçünün toplam kütlesi $\hat P_r(0) = 1 = c_0$'dır.
:::

::: solution exr:ltwo-wiener-inverse
1. $(1 + q e^{i\theta})(1 + q e^{-i\theta}) = 1 + q^2 + 2q \cos \theta$'dır ve $q^2 - 4q + 1 = 0$ olduğundan $\frac{1 + q^2}{2q} = 2$ olur. $0 < q < 1$ olduğundan $\frac{1}{1 + q e^{\pm i\theta}} = \sum_{j \ge 0} (-q)^j e^{\pm ij\theta}$ olur. $n \ge 0$ için çarpımda $e^{in\theta}$'nın katsayısı $2q \sum_{k \ge 0} (-q)^{n+k} (-q)^k = \frac{2q}{1 - q^2} (-q)^n$'dir. $\frac{1}{q} = 2 + \sqrt 3$ olduğundan $\frac{2q}{1 - q^2} = \frac{2}{1/q - q} = \frac{1}{\sqrt 3}$ olur. $n < 0$ durumu simetriden çıkar.
2. $\sum_n |\widehat{1/f}(n)| = \frac{1}{\sqrt 3} \frac{1 + q}{1 - q} = \frac{1}{\sqrt 3} \cdot \frac{3 - \sqrt 3}{\sqrt 3 - 1} = 1$. $\theta = \pi$'de terimler $\widehat{1/f}(n) (-1)^n = |\widehat{1/f}(n)|$'dir ve seri $\frac{1}{2 + \cos \pi} = 1$'e yakınsar.
:::

::: solution exr:ltwo-algebra
1. @thm:fser-absolute-convergence gereğince $f$ ve $g$ hemen her yerde sürekli fonksiyonlara eşittir, dolayısıyla $L^2(\mathbb{T})$ içindedir. @exr:ltwo-polarized alıştırmasının 2. maddesi $\widehat{fg}(n) = \sum_m \hat f(m) \hat g(n - m)$ verir. Mutlak değerleri $n$ üzerinden toplamak ve negatif olmayan terimlerin toplamlarının sırasını değiştirmek $\sum_n |\widehat{fg}(n)| \le \sum_m |\hat f(m)| \sum_k |\hat g(k)|$ verir.
2. $\sum_n |\hat f(n)| = \sum_k k^{-2} < \infty$. Ama $s > 0$ için $\lVert f \rVert_{H^s}^2 = \sum_k (1 + 4^k)^s k^{-4} \ge \sum_k 4^{ks} k^{-4} = \infty$ olur.
:::

::: solution exr:ltwo-bernoulli-parseval
$\lVert g_k \rVert_2^2 = \int_0^1 B_k^2$ ve $\sum_{n \ne 0} \frac{(k!)^2}{(2\pi n)^{2k}} = \frac{2 (k!)^2 \zeta(2k)}{(2\pi)^{2k}}$ olur. $k = 1$ için $\int_0^1 (x - \frac12)^2 \, dx = \frac{1}{12}$ ve $\frac{2 \zeta(2)}{4\pi^2} = \frac{1}{12}$'dir. $k = 2$ için $B_2^2 = (x^2 - x)^2 + \frac13 (x^2 - x) + \frac{1}{36}$ yazın. $\int_0^1 (x^2 - x)^2 \, dx = \frac{1}{30}$ ve $\int_0^1 (x^2 - x) \, dx = -\frac16$ olduğundan integral $\frac{1}{30} - \frac{1}{18} + \frac{1}{36} = \frac{1}{180}$'dir. Formül $\frac{8 \zeta(4)}{16 \pi^4} = \frac{1}{180}$ verir.
:::

::: solution exr:ltwo-basel-compute
Paketin testi, $N = 10, 100, 1000, 10^6$ için $N (\frac{\pi^2}{6} - s_N) = 0.95166$, $0.99502$, $0.9995$ ve $0.9999995$ verir; bunlar $1 - \frac{1}{2N}$'ye yakındır. Sınırlar için, $\frac{1}{n^2}$ sayısı $\frac{1}{n(n+1)} = \frac1n - \frac{1}{n+1}$ ile $\frac{1}{n(n-1)} = \frac{1}{n-1} - \frac1n$ arasındadır ve $n > N$ üzerinden toplamlar teleskopik olarak $\frac{1}{N+1}$ ve $\frac{1}{N}$'ye iner. $1.64$'e yakın bir float64 toplamı, her toplamada yaklaşık $10^{-16}$'lık bir hata taşır. Önce büyük terimleri toplamak, her küçük terimi $1.64$'e yakın bir toplama göre yuvarlar ve böyle $10^6$ yuvarlama $10^{-10}$'a ulaşabilir; bu, büyüklüğü $10^{-6}$ olan bir kuyrukta $10^{-4}$'lük bir bağıl hatadır. Önce küçük terimleri toplamak, onların büyük bir birikimli toplam yanında kaybolmasını önler.
:::

::: hint exr:ltwo-abel-proof
$A_r f = P_r * f$'dir ve @cor:fejr-dirichlet-problem, $L^2$'de $A_r f \to f$ verir. $r < 1$ için $r^{|n|} \hat f(n)$ katsayıları toplanabilirdir, dolayısıyla $A_r f$'nin enerjisi, düzgün yakınsak seriden terim terim hesaplanır. $\sum r^{2|n|} |\hat f(n)|^2$ toplamları artarak $\sum |\hat f(n)|^2$'ye yakınsar.
:::

::: hint exr:ltwo-sobolev-holder
$A^2 = \lVert f \rVert_{H^s}^2$ ile, alçak frekanslı parça en çok $h A (\sum_{|n| \le 1/h} n^2 (1 + n^2)^{-s})^{1/2}$'dir ve $2 - 2s > -1$ olduğundan $h \cdot h^{s - 3/2}$ mertebesindedir. Yüksek frekanslı parça en çok $2A (\sum_{|n| > 1/h} n^{-2s})^{1/2}$'dir ve $h^{s - 1/2}$ mertebesindedir.
:::

::: hint exr:ltwo-zygmund
Blok sınırı, $h = \pi/2^{j+2}$ ile $\sum_{n \in B_j} |\hat f(n)|^2 \le C' h^{1 + \alpha}$ olur. Cauchy-Schwarz adımı o zaman $2^{j/2} \cdot 2^{-j(1+\alpha)/2} = 2^{-j\alpha/2}$ mertebesinde bir blok toplamı, yani bir geometrik seri verir.
:::

::: hint exr:ltwo-herglotz-abel
$n = j - k \ge 0$ için, $j - k = n$ olan çiftlerin katkısı $\sum_{k \ge 0} r^{n + 2k} = \frac{r^n}{1 - r^2}$'dir. Pozitiflik, $z_j = r^j e^{ij\theta}$, $j \le N$ ile alınan formdan, $N \to \infty$ iken gelir. O zaman $\frac{1}{2\pi} \int f q_r$, $\Lambda_r e_{-n} = r^{|n|} c_n$ olan pozitif fonksiyoneller tanımlar ve ispatın geri kalanı değişmez.
:::

::: hint exr:ltwo-bernstein-modulus
İspattaki blok sınırı $\sum_{n \in B_j} |\hat f(n)|^2 \le \frac12 \omega_f(\pi / 2^{j+1})^2$ olur ve $\omega_f(\pi \delta) \le 4 \omega_f(\delta)$'dır.
:::

::: hint exr:ltwo-herglotz-harmonic
Madde 2 için $\frac{e^{i\theta} + z}{e^{i\theta} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-in\theta}$ açılımını yazın ve $\mu$'ye göre terim terim integral alın. Madde 3 için: disk üzerindeki pozitif bir harmonik fonksiyon, holomorf bir fonksiyonun gerçek kısmıdır ve çekirdeğin gerçek kısmı Poisson çekirdeğidir.
:::
