---
title: Alıştırmalar
source: content/P3-probability-theory/07-lindeberg-feller/exercises.md
source_hash: "75242ae7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lind-growing-uniform {level=1}
$Y_k$, $[-k, k]$ üzerinde düzgün dağılımlı ve bağımsız olsun ve $S_n = Y_1 + \cdots + Y_n$ olsun.

1. $s_n^2 = \operatorname{Var} S_n = n(n + 1)(2n + 1)/18$ olduğunu gösterin.
2. @prop:lind-lyapunov-implies önermesinin 4. maddesini kullanarak $S_n / s_n \Rightarrow Z$ olduğunu ispatlayın.
3. $Y_k$, $[-2^k, 2^k]$ üzerinde düzgün dağılımlı ise aynısı doğru mudur?
:::

::: exercise exr:lind-cycle-moments {level=1}
@prop:lind-cycles önermesindeki gibi $K_n = I_1 + \cdots + I_n$ devir sayısı olsun.

1. $\mathbb{E} K_n = H_n$ ve $\operatorname{Var} K_n = H_n - \sum_{k \le n} 1/k^2$ olduğunu gösterin ve $n = 10$ için $2.9290$ ile $1.3792$ değerlerini kontrol edin.
2. $\log(n + 1) \le H_n \le 1 + \log n$ olduğunu ve $\operatorname{Var} K_n / \log n \to 1$ olduğunu ispatlayın.
:::

::: exercise exr:lind-gaussian-linear {level=1}
@ex:lind-correlated-pair örneğindeki gibi $\Sigma = \begin{pmatrix} 1 & 0.8 \\ 0.8 & 1 \end{pmatrix}$ olmak üzere $X \sim N(0, \Sigma)$ olsun. $U = X_1 + X_2$ ve $V = X_1 - X_2$ olsun.

1. @prop:lind-gaussian-linear önermesini kullanarak $(U, V)$ çiftinin dağılımını bulun.
2. $U$ ile $V$'nin bağımsız olduğunu gösterin ve $\mathbb{P}(U > 0, V > 0)$ değerini hesaplayın.
:::

::: exercise exr:lind-records {level=2}
@ex:clt-records örneğindeki gibi $R_n$, $1, \ldots, n$ sayılarının düzgün rastgele bir sıralamasındaki rekor sayısı olsun.

1. Chebyshev eşitsizliğiyle $R_n / \log n$ değişkeninin olasılıkta $1$'e yakınsadığını ispatlayın.
2. $n = 1000$ için $\mathbb{P}(R_n \ge 12)$ değerini normal dağılımla üç yolla kestirin: $H_n$ ortalaması, $s_n$ yayılımı ve kafes için $\frac12$ düzeltmesiyle; düzeltme olmadan; ve $\log n$ ile $\sqrt{\log n}$ ile.
3. Kesin değer $0.05635$'tir. Hangi kestirim en iyisidir? Kesin değerin nasıl hesaplandığını @alg:lind-cycles ile açıklayın.
:::

::: exercise exr:lind-cycles-lyapunov {level=2}
Devir dizisi için $\rho_n = \sum_{k \le n} \mathbb{E} \lvert I_k - 1/k \rvert^3 / s_n^3$ olsun; bu, @def:lind-lyapunov tanımındaki Lyapunov toplamının $\delta = 1$ durumudur.

1. $\rho_n \le 1/s_n$ olduğunu gösterin ve Lyapunov koşulunun sağlandığı sonucuna varın.
2. $\rho_n s_n \to 1$ olduğunu gösterin. Go ile bulunan $\rho_n$ değerleri $n = 10$ ve $n = 10^5$ için $0.55918$ ve $0.29027$'dir. Bunları $1/s_n$ ile karşılaştırın.
:::

::: exercise exr:lind-binary-signs {level=2}
$\varepsilon_1, \varepsilon_2, \ldots$ bağımsız hilesiz işaretler olsun, $a_k = 2^k$ olsun ve $S_n = \sum_{k \le n} a_k \varepsilon_k$ ile $s_n^2 = \sum_{k \le n} 4^k$ olsun.

1. Son terimin varyanstaki payının $\frac34$'e yakınsadığını gösterin; böylece Feller koşulu sağlanmaz.
2. $S_n / 2^n$ değişkeninin dağılımının $\sum_{j=0}^{n-1} 2^{-j} \varepsilon_{j+1}$ ile aynı olduğunu ve bunun dağılımda $[-2, 2]$ üzerindeki düzgün dağılıma yakınsadığını gösterin. $\prod_j \cos(t/2^j)$ karakteristik fonksiyonunu ve $\sin 2u = 2 \sin u \cos u$ özdeşliğini kullanın.
3. $S_n / s_n$ değişkeninin dağılımda $[-\sqrt{3}, \sqrt{3}]$ üzerindeki düzgün dağılıma yakınsadığı sonucuna varın.
:::

::: exercise exr:lind-chi-squared {level=2}
$Z$, $\mathbb{R}^k$ içinde standart normal olsun, yani $Z \sim N(0, I)$.

1. $s < \frac12$ için $\mathbb{E} e^{s Z_1^2} = (1 - 2s)^{-1/2}$ olduğunu gösterin.
2. @thm:mgf-sum-independent ve @thm:mgf-uniqueness teoremlerini kullanarak, @def:cl-chi-squared tanımıyla $\lvert Z \rvert^2 \sim \chi^2(k)$ olduğunu ispatlayın.
3. $Q$, $k \times k$ boyutlu bir ortogonal matris olsun. $\lvert QZ \rvert^2$ ile $\lvert Z \rvert^2$'nin aynı dağılıma sahip olduğunu iki yolla gösterin: $\lvert QZ \rvert = \lvert Z \rvert$ eşitliğinden ve $QZ$'nin dağılımından.
:::

::: exercise exr:lind-sqrt-array {level=3}
$Y_k$, $+\sqrt{k}$ ve $-\sqrt{k}$ değerlerinin her birini $1/(2k)$ olasılıkla alsın, aksi hâlde $Y_k = 0$ olsun; $Y_k$'ler bağımsız olsun ve $S_n = Y_1 + \cdots + Y_n$ olsun.

1. $\operatorname{Var} Y_k = 1$ olduğunu, Feller koşulunun sağlandığını ve $0 < \varepsilon < 1$ için $L_n(\varepsilon) \to 1 - \varepsilon^2$ olduğunu gösterin.
2. @thm:lind-lindeberg-feller teoremiyle $S_n / \sqrt{n}$ değişkeninin dağılımda $N(0, 1)$'e yakınsamadığı sonucuna varın.
3. $\varphi_{S_n/\sqrt{n}}(t) \to \exp\big( -\int_0^1 (1 - \cos t\sqrt{u}) \, u^{-1} \, du \big)$ olduğunu ispatlayın ve limiti $t = 1$ ve $t = 2$ için hesaplayın. $e^{-t^2/2}$ ile karşılaştırın.
:::

::: exercise exr:lind-vector-lindeberg {level=3}
Her $n$ için $X_{n,1}, \ldots, X_{n,k_n}$, $\mathbb{R}^d$ içinde bağımsız rastgele vektörler olsun; ortalamaları $0$, kovaryans matrisleri $C_{n,k}$ olsun. $\sum_k C_{n,k} \to \Sigma$ olduğunu ve her $\varepsilon > 0$ için $\sum_k \mathbb{E}\big[\lvert X_{n,k} \rvert^2 \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon\}\big] \to 0$ olduğunu varsayın.

1. $\langle a, \Sigma a \rangle > 0$ olacak biçimde bir $a \in \mathbb{R}^d$ seçin. $\langle a, X_{n,k} \rangle$ gerçek dizisinin, satır toplamının yayılımına bölündükten sonra Lindeberg koşulunu sağladığını gösterin.
2. $\sum_k X_{n,k} \Rightarrow N(0, \Sigma)$ olduğunu ispatlayın. $\langle a, \Sigma a \rangle = 0$ olan yönleri Chebyshev eşitsizliğiyle ele alın.
:::

::: exercise exr:lind-gaussian-density {level=3}
$\Sigma$ simetrik ve pozitif tanımlı olsun ve $X \sim N(\mu, \Sigma)$ olsun.

1. $A$ tersinir olmak üzere $\Sigma = A A^{\mathsf T}$ yazın. $X = \mu + AZ$ eşitliğini ve değişken değiştirme formülünü kullanarak $X$'in yoğunluğunun şu olduğunu gösterin:
$$ f(x) = \frac{1}{(2\pi)^{d/2} \sqrt{\det \Sigma}} \exp\Big( -\frac12 \langle x - \mu, \Sigma^{-1} (x - \mu) \rangle \Big) . $$
2. $d = 2$ için bunun @def:bivariate-normal tanımındaki iki değişkenli normal yoğunluk olduğunu kontrol edin.
3. $f$'nin sabit olduğu kümelerin, @fig:lind-gaussian-vector içindeki resimde olduğu gibi elipsler olduğunu gösterin ve @ex:lind-correlated-pair örneğindeki matris için eksenlerini bulun.
:::

::: exercise exr:lind-sample-mean {level=3}
$X_1, \ldots, X_n$ bağımsız ve $N(\mu, \sigma^2)$ dağılımlı olsun; örneklem ortalaması $\bar X$ olsun.

1. $\mathbb{R}^{n+1}$ içindeki $(\bar X, X_1 - \bar X, \ldots, X_n - \bar X)$ vektörünün bir Gauss vektörü olduğunu gösterin.
2. $\bar X$'in her $X_i - \bar X$ ile korelasyonsuz olduğunu gösterin ve @prop:lind-uncorrelated-independent önermesinden $\bar X$'in $\frac{1}{n-1} \sum_i (X_i - \bar X)^2$ örneklem varyansından bağımsız olduğunu çıkarın.
3. @prop:lind-pearson ispatındaki yöntemle $\sum_i (X_i - \bar X)^2 / \sigma^2 \sim \chi^2(n - 1)$ olduğunu gösterin.
:::

::: exercise exr:lind-berry-esseen-bounded {level=3}
$X$'in ortalaması $\mu$, varyansı $\sigma^2 > 0$ olsun.

1. $\lvert X - \mu \rvert \le M$ ise $\rho/\sigma^3 \le M/\sigma$ olduğunu gösterin.
2. $p = 0.1$ olan Bernoulli dağılımı için, @thm:lind-berry-esseen teoremindeki sınırın en çok $0.01$ olduğu en küçük $n$'yi bulun; aynısını @prop:berry-esseen önermesindeki sınır için de bulun.
3. @ex:lind-binomial-error örneğindeki tablo, büyük $n$ için $\sqrt{n} \, d_n \approx 0.842$ verir. $d_n \le 0.01$ için $n$ yaklaşık ne kadar büyük olmalıdır?
:::

::: exercise exr:lind-one-sided-pareto {level=3}
$X \ge 1$ olsun ve $x \ge 1$ için $\mathbb{P}(X > x) = x^{-\alpha}$ olsun, burada $1 < \alpha < 2$ olsun; böylece $\mathbb{E} X = \alpha/(\alpha - 1)$ olur.

1. $\psi(s) = \mathbb{E}\big[e^{is(X - \mathbb{E} X)}\big]$ olsun. $n \big( \psi(t/n^{1/\alpha}) - 1 \big) \to \int_0^\infty (e^{itx} - 1 - itx) \, \alpha x^{-\alpha - 1} \, dx$ olduğunu gösterin.
2. Bu integralin $\alpha \Gamma(-\alpha) \lvert t \rvert^\alpha (\cos(\pi\alpha/2) - i \operatorname{sgn}(t) \sin(\pi\alpha/2))$ olduğunu kabul edin. $\alpha = 3/2$ için bunun $-\sqrt{2\pi} \lvert t \rvert^{3/2} (1 + i \operatorname{sgn} t)$ olduğunu gösterin.
3. $(S_n - n \mathbb{E} X)/n^{1/\alpha}$ değişkeninin dağılımda yakınsadığı ve limit üssünün gerçek kısmının @thm:lind-stable teoremindeki $c_\alpha$ ile uyuştuğu sonucuna varın.
:::

::: exercise exr:lind-cauchy-limit {level=2}
@thm:lind-stable teoreminde $\alpha = 1$ olsun.

1. Kısmi integrasyon yapın ve @lem:chf-sine-integral lemmasını kullanarak $c_1 = \int_0^\infty (1 - \cos u)/u^2 \, du = \pi/2$ olduğunu gösterin.
2. $S_n/n$ değişkeninin dağılımda bir Cauchy dağılımına yakınsadığı sonucuna varın ve çeyreklerini bulun.
3. Sonucu, @ex:lind-symmetric-pareto örneğinde $n = 1000$ alınarak $\mathbb{E} \cos(S_n/n)$ için simülasyonla bulunan $0.2058$ değeriyle karşılaştırın.
:::

::: exercise exr:lind-lindeberg-1922 {level=4 source=lindeberg1922}
Lindeberg'in 1922 tarihli makalesini okuyun. Koşulunu ve değiştirmede kullandığı test fonksiyonunu bulun. Tek bir değiştirme için bulduğu sınırı @thm:lind-replacement ispatındaki sınırla karşılaştırın ve neden üç sınırlı türeve ihtiyaç duyduğunu açıklayın.
:::

::: exercise exr:lind-feller-1936 {level=4 source=feller1936}
Feller'in merkezî limit teoremi üzerine makalesini okuyun. Her terimin küçük olması koşulunun onun verdiği biçimini ve Lindeberg koşulunun gerekli olduğuna dair ispatını bulun. Bunu, @thm:lind-lindeberg-feller ispatının, $1 - \varphi_{n,k}(t)$ ifadelerinin gerçek kısımlarını kullanan 2. maddesiyle karşılaştırın.
:::

::: exercise exr:lind-cycle-distance {level=2 compute=true}
@alg:lind-cycles algoritmasından elde edilen $K_n$ dağılımını ve Go paketinin `KolmogorovLattice` fonksiyonunu kullanın.

1. $n = 10, 10^2, \ldots, 10^4$ için $d_n = \sup_x \lvert \mathbb{P}(K_n \le x) - \Phi((x - H_n)/s_n) \rvert$ değerini hesaplayın ve @ex:lind-cycles-clt örneğindeki değerleri kontrol edin.
2. $d_n \sqrt{n}$ ve $d_n s_n$ değerlerini hesaplayın. Hangisi sınırlı kalır? Bu, yakınsama hızı hakkında ne söyler?
3. $d_n/\rho_n$ oranını hesaplayın ve @thm:lind-berry-esseen teoremindeki $3$ sabitiyle karşılaştırın.
:::

::: exercise exr:lind-lean {level=2 lean=true}
Mathlib, aynı dağılıma sahip bağımsız gerçek değişkenler için merkezî limit teoremini `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum` olarak ispatlar. Varsayımları şunlardır: limit için `HasLaw Y (gaussianReal 0 1)` dağılımı, ortalama $0$, ikinci moment $1$, bağımsızlık `iIndepFun X P` ve aynı dağılım `IdentDistrib (X i) (X 0) P P`. Bunu hilesiz işaretlerden oluşan bir dizi için kullanın. İkinci momentin $1$ olduğunu ispatlamanız gerekir.

```lean
open MeasureTheory ProbabilityTheory Filter
open scoped Real Topology

example {Ω Ω' : Type*} {mΩ : MeasurableSpace Ω} {mΩ' : MeasurableSpace Ω'}
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    {X : ℕ → Ω → ℝ} {Y : Ω' → ℝ} (hY : HasLaw Y (gaussianReal 0 1) P')
    (hsign : ∀ i ω, X i ω = 1 ∨ X i ω = -1) (h0 : P[X 0] = 0)
    (hindep : iIndepFun X P) (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun (n : ℕ) ω ↦ (√n)⁻¹ * ∑ k ∈ Finset.range n, X k ω) atTop Y
      (fun _ ↦ P) P' := by
  sorry
```
:::
