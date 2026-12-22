---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/09-gaussian-processes/exercises.md
source_hash: "021bedb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gpr-min {level=1}
$0 = t_0 < t_1 < \cdots < t_n$ olsun ve $M$, elemanları $\min(t_i, t_j)$, $i, j \ge 1$, olan matris olsun.

1. $\sum_{i, j} a_i a_j \min(t_i, t_j) = \sum_{k=1}^{n} (t_k - t_{k-1}) (a_k + \cdots + a_n)^2$ olduğunu gösterin. $\min(s, t)$'nin $[0, \infty)$ üzerinde bir kovaryans fonksiyonu olduğu ve $M$'nin pozitif tanımlı olduğu sonucunu çıkarın.
2. $\det M$'yi bulun.
3. $\max(s, t)$, $[0, \infty)$ üzerinde bir kovaryans fonksiyonu mudur?
:::

::: exercise exr:gpr-bridge-numbers {level=1}
$B$ bir Brown hareketi olmak üzere $X_t = B_t - t B_1$ olsun.

1. $X_t$'nin varyansını ve $X_{1/4}$ ile $X_{3/4}$'ün korelasyonunu bulun.
2. $\mathbb{P}(|X_{1/2}| > 1)$'i bulun ve $\mathbb{P}(|B_{1/2}| > 1)$ ile karşılaştırın.
:::

::: exercise exr:gpr-cosine {level=1}
1. $\mathbb{R}$ üzerinde, kovaryansı $r(t) = \cos t$ olan durağan bir Gauss süreci bulun.
2. $X$, kovaryansı bu olan herhangi bir merkezlenmiş Gauss süreci olsun. Her bir $t$ için hemen hemen kesin olarak $X_t = X_0 \cos t + X_{\pi/2} \sin t$ olduğunu gösterin.
3. Madde 1'deki süreç için, $x > 0$ olmak üzere, $\mathbb{P}(\sup_t X_t > x)$'i bulun.
:::

::: exercise exr:gpr-closure {level=2}
$K$, $T$ üzerinde bir kovaryans fonksiyonu olsun.

1. Bütün $t$'ler için $K(t, t) > 0$ olsun. $K(s, t) / \sqrt{K(s, s) K(t, t)}$'nin bir kovaryans fonksiyonu olduğunu gösterin.
2. Bütün $s, t$ için $|K(s, t)| < 1$ olsun. $1/(1 - K(s, t))$ ve $-\ln(1 - K(s, t))$'nin kovaryans fonksiyonları olduğunu gösterin.
3. $e^{-|s - t|} - \frac12$ fonksiyonu simetriktir ve köşegen üzerinde pozitiftir. Bunun $\mathbb{R}$ üzerinde bir kovaryans fonksiyonu olmadığını, dolayısıyla @prop:gpr-closure önermesinde farklar için bir kural bulunmadığını gösterin.
:::

::: exercise exr:gpr-stationary {level=2}
1. $U$, $[0, 2\pi)$ üzerinde düzgün ve $X_t = \sqrt2 \cos(t + U)$ olsun. $X$'in durağan olduğunu gösterin, kovaryansını bulun ve $X$'in bir Gauss süreci olmadığını gösterin.
2. $\xi_n$, $n \in \mathbb{Z}$, bağımsız ve aynı dağılımlı, ortalamaları $0$ ve varyansları $1$ olsun. $X_n = \xi_n + c \, \xi_{n-1}$ olsun. $X$'in durağan olduğunu gösterin ve $r$'yi bulun.
3. Madde 2'de $r(1)/r(0)$'ın hangi değerleri olanaklıdır? $|h| \ge 2$ için $r(h) = 0$ olan zayıf durağan bir dizi için hangileri olanaklıdır?
:::

::: exercise exr:gpr-ou-inverse {level=2}
$X$, $\mathbb{R}$ üzerinde, $\sigma = 1$, hızı $\lambda$ ve yolları sürekli olan bir Ornstein-Uhlenbeck süreci olsun. $W_0 = 0$ ve $t > 0$ için $W_t = \sqrt{t} \, X_{(\ln t)/(2 \lambda)}$ olsun. $W$'nin bir Brown hareketi olduğunu gösterin. $0$'daki süreklilik için rasyonel anlardaki değerleri bir Brown hareketininkilerle karşılaştırın.
:::

::: exercise exr:gpr-bridge-time {level=2}
$B$ bir Brown hareketi, $0 \le t < 1$ için $Y_t = (1 - t) B_{t/(1-t)}$ ve $Y_1 = 0$ olsun. $Y$'nin bir Brown köprüsü olduğunu gösterin. Bir $X$ köprüsü ve $a, b > 0$ için $\mathbb{P}(X_t \le a (1 - t) + bt \text{, bütün } t \in [0, 1] \text{ için}) = \mathbb{P}(B_u \le a + bu \text{, bütün } u \ge 0 \text{ için})$ olduğu sonucunu çıkarın.
:::

::: exercise exr:gpr-eigenvalues {level=2}
$[0, 1]$ üzerinde $K(s, t) = \min(s, t)$ için @eq:gpr-brownian-eigen eşitliklerini ispatlayın. @ex:gpr-bridge-expansion örneğindeki sınır koşullarının yerini hangi sınır koşulları alır? @eq:gpr-trace ne söyler?
:::

::: exercise exr:gpr-hurst {level=2}
@eq:gpr-fbm içindeki $K_H$'yi $H \ge 1$ için ele alın.

1. $H = 1$ için kovaryansı bu olan bir Gauss süreci bulun. Yolları neye benzer?
2. $H > 1$ için $K_H$'nin bir kovaryans fonksiyonu olmadığını gösterin. $1$ ve $2$ anlarını kullanın.
3. @prop:gpr-fbm ispatı $H \ge 1$ için nerede başarısız olur?
:::

::: exercise exr:gpr-existence {level=3}
@thm:gpr-existence teoreminin 2. maddesini $m = 0$ ile, iki durumda, Kolmogorov genişleme teoremi olmadan ispatlayın. $Z_1, Z_2, \ldots$ bağımsız ve standart normal olsun.

1. $T = \{t_1, t_2, \ldots\}$ sayılabilir olsun. $X_{t_n} = \sum_{j \le n} L_{nj} Z_j$'nin kovaryansı $K$ olacak biçimde $L_{nj}$ sayıları bulun. Matrisler tekil olabilir.
2. $T = \mathbb{R}$ olsun ve $K$ sürekli olsun. Madde 1'in sürecini, kareler ortalamasında limitlerle, rasyonel anlardan $\mathbb{R}$'ye genişletin.
:::

::: exercise exr:gpr-herglotz {level=3}
@thm:gpr-spectral teoreminin diziler için biçimini ispatlayın. Çift fonksiyon olan bir $r \colon \mathbb{Z} \to \mathbb{R}$, ancak ve ancak $[-\pi, \pi]$ üzerindeki sonlu bir $\mu$ ölçüsü için $r(n) = \int \cos(nx) \, \mu(dx)$ ise zayıf durağan bir dizinin kovaryansıdır. Daha zor olan yön için şunu ele alın:
$$ f_N(x) = \frac{1}{2 \pi N} \sum_{j=1}^{N} \sum_{k=1}^{N} r(j - k) e^{-i(j - k)x} . $$
$f_N \ge 0$ olduğunu gösterin, $\int_{-\pi}^{\pi} e^{inx} f_N(x) \, dx$'i hesaplayın ve @thm:wconv-prokhorov teoremini kullanın.
:::

::: exercise exr:gpr-markov {level=3}
$(X_t)_{t \in T}$, bir $T$ aralığı üzerinde, kovaryansı $K$ olan merkezlenmiş bir Gauss süreci olsun ve bütün $t \in T$ için $K(t, t) > 0$ olsun.

1. $X$'in, ancak ve ancak $T$'deki bütün $s < t < u$ için $K(s, u) K(t, t) = K(s, t) K(t, u)$ ise Markov özelliğine sahip olduğunu gösterin.
2. Bunu $(0, \infty)$ üzerindeki Brown hareketi ve $(0, 1)$ üzerindeki köprü için kontrol edin. Sürekli olan bir kovaryans için @prop:gpr-doob önermesini yeniden çıkarın.
3. $(0, \infty)$ üzerindeki kesirli Brown hareketinin yalnızca $H = \frac12$ için Markov olduğunu gösterin. $1$, $2$, $3$ anlarını kullanın.
:::

::: exercise exr:gpr-posterior {level=3}
@thm:gpr-posterior teoremini tekil bir $A$ matrisine, dolayısıyla $\sigma^2 = 0$ durumuna genişletin.

1. Her bir $s$ için $A w = k(s)$ sisteminin bir $w(s)$ çözümü olduğunu gösterin.
2. $\hat m(s) = m(s) + \langle w(s), Y - m_n \rangle$'nin hemen hemen kesin olarak çözüme bağlı olmadığını ve teoremin 1. maddesinin $\hat K(s, t) = K(s, t) - \langle w(s), k(t) \rangle$ ile geçerli olduğunu gösterin.
3. Bunu $K(s, t) = \cos(s - t)$'ye ve $0$, $\frac{\pi}{2}$, $\pi$ anlarına uygulayın.
:::

::: exercise exr:gpr-bridge-square {level=3}
$X$ bir Brown köprüsü ve $U = \int_0^1 X_t^2 \, dt$ olsun.

1. @eq:gpr-coefficients içindeki $Z_k$'lerle, hemen hemen kesin olarak $U = \sum_{k \ge 1} Z_k^2 / (k^2 \pi^2)$ olduğunu gösterin.
2. $U$'nun ortalamasını ve varyansını bulun. $\sum 1/k^4 = \pi^4/90$ eşitliğini kullanabilirsiniz.
3. $u \ge 0$ için $\mathbb{E}[e^{-uU}] = \prod_{k \ge 1} \big( 1 + 2u/(k^2 \pi^2) \big)^{-1/2}$ olduğunu gösterin.
:::

::: exercise exr:gpr-displacement {level=4 source=uhlenbeckornstein1930}
Bir parçacığın $V$ hızı, yolları sürekli olan bir Ornstein-Uhlenbeck süreci ve $D_t = \int_0^t V_s \, ds$ yer değiştirmesi olsun.

1. $D_t$'nin ortalaması $0$ ve varyansı $\frac{2 \sigma^2}{\lambda^2} (\lambda t - 1 + e^{-\lambda t})$ olan bir normal değişken olduğunu gösterin. Bu, küçük ve büyük $t$ için nedir?
2. $2 \sigma^2 / \lambda = c$ sabit tutularak $\lambda \to \infty$ olsun. $D$'nin sonlu boyutlu dağılımlarının $\sqrt{c} \, B$'ninkilere yakınsadığını gösterin.
3. Makaleyi okuyun. Ortalama karesel yer değiştirme için formülünü bulun ve orada hızın başlangıcının sabit mi yoksa rastgele mi olduğuna karar verin.
:::

::: exercise exr:gpr-mercer {level=4 source=mercer1909}
@prop:gpr-mercer önermesini ispatlayın. $\mathcal{K} f(s) = \int_0^1 K(s, t) f(t) \, dt$ olsun. $\mathcal{K}$'nin $L^2$ üzerinde kompakt özeşlenik bir operatör olduğunu kullanabilirsiniz. Dolayısıyla $\lambda_k \ne 0$ olan özfonksiyonlardan oluşan bir $(e_k)$ ortonormal dizisi için $L^2$'de $\mathcal{K} f = \sum_k \lambda_k \langle f, e_k \rangle e_k$'dir.

1. Sürekli $f$ için $\langle \mathcal{K} f, f \rangle \ge 0$ olduğunu, $\lambda_k > 0$ olduğunu ve her $e_k$'nin sürekli alınabileceğini gösterin.
2. $K - \sum_{k \le n} \lambda_k e_k(s) e_k(t)$'nin köşegeninin negatif olmadığını gösterin. $\sum_k \lambda_k e_k(t)^2 \le K(t, t)$ olduğu sonucunu çıkarın.
3. Sabit tutulan bir $s$ için $\sum_k \lambda_k e_k(s) e_k(t)$'nin $t$'ye göre düzgün olarak $K(s, t)$'ye yakınsadığını gösterin.
4. Köşegen üzerinde Dini teoremiyle bitirin.
5. Makaleyi okuyun. Bu adımlardan hangileri onda vardır ve $K$ üzerine hangi varsayım altında?
:::

::: exercise exr:gpr-fit {level=3 compute=true}
`co2_mm_mlo.txt` dosyasının Aralık 2015'e kadarki aylarına, @eq:gpr-mauna-loa kovaryansı ve $\theta_8 = 1$ ile, bir Gauss süreci uydurun. En az $30$ başlangıç kullanın.

1. En iyi iki yerel maksimumun parametrelerini ve log-olabilirliğini bildirin.
2. İkisi için de 2016-2025 üzerindeki ortalama hatayı ve $\%95$'lik banttaki ayların sayısını bildirin.
3. Testi, Aralık 2005'e kadarki veri ve ondan sonraki on yılla tekrarlayın. Sonraki aylara bakmadan önce maksimumun seçimi için kuralı sabitleyin.
:::

::: exercise exr:gpr-lean-min {level=2 lean=true}
Mathlib'de, Brown hareketinin sonlu bir an kümesi üzerindeki kovaryanslarının matrisi `ProbabilityTheory.BrownianReal.covMatrix` olarak vardır. Bunun bütün kuadratik formlarının negatif olmadığını ispatlayın.

```lean
open ProbabilityTheory

example (I : Finset NNReal) (a : I → ℝ) :
    0 ≤ a ⬝ᵥ (BrownianReal.covMatrix I).mulVec a := by
  sorry
```
:::
