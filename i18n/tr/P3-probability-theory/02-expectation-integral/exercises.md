---
title: Alıştırmalar
source: content/P3-probability-theory/02-expectation-integral/exercises.md
source_hash: "d49d264d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pexp-two-ways-exp {level=1}
$X$, ortalaması $1$ olan üstel dağılımlı bir rastgele değişken olsun. Bu değişkeni $\Omega = (0, 1)$ üzerinde düzgün olasılıkla $X(\omega) = -\log(1 - \omega)$ olarak kuralım. $\mathbb{E}[e^{X/2}]$ değerini iki yolla hesaplayın: $\Omega$ üzerinde bir integral olarak ve $X$'in dağılımına göre bir integral olarak. $\mathbb{E}[e^{\theta X}]$ hangi $\theta$ değerleri için sonludur?
:::

::: exercise exr:pexp-markov-poisson {level=1}
$X$, ortalaması $2$ olan Poisson dağılımlı bir rastgele değişken olsun. $\mathbb{P}(X \ge 6)$ olasılığını Markov eşitsizliğiyle, Chebyshev eşitsizliğiyle ve en iyi $\theta > 0$ için $\mathbb{P}(X \ge a) \le e^{-\theta a} \mathbb{E}[e^{\theta X}]$ Chernoff sınırıyla sınırlayın. Üç sınırı kesin değerle karşılaştırın.
:::

::: exercise exr:pexp-geometric-tail {level=1}
$N$, $\{1, 2, \ldots\}$ üzerinde başarı olasılığı $p$ olan geometrik dağılımlı olsun, yani $\mathbb{P}(N > k) = (1 - p)^k$. Kuyruk formülünü kullanarak $\mathbb{E}[N]$ değerini bulun. Sonra $\mathbb{E}[N^2] = \sum_{k \ge 0} (2k + 1) \, \mathbb{P}(N > k)$ eşitliğini kullanarak $\mathbb{E}[N^2]$ değerini ve varyansı bulun. $\mathbb{E}[N^2]$ için bu formülü $\mathbb{E}[X^p] = \int_0^\infty p t^{p-1} \, \mathbb{P}(X > t) \, dt$ biçiminden ispatlayın.
:::

::: exercise exr:pexp-l2-l1 {level=2}
$L^2$'de $X_n \to X$ olsun.

1. $L^1$'de de $X_n \to X$ olduğunu ve $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olduğunu gösterin.
2. $\mathbb{E}[X_n^2] \to \mathbb{E}[X^2]$ ve $\operatorname{Var}(X_n) \to \operatorname{Var}(X)$ olduğunu gösterin. İpucu: $L^2$'deki üçgen eşitsizliğini kullanın.
3. $L^1$'de yakınsayan ama $L^2$'de yakınsamayan bir dizi verin.
:::

::: exercise exr:pexp-ui-sums {level=2}
1. $(X_i)_{i \in I}$ ve $(Y_i)_{i \in I}$ düzgün integrallenebilir olsun. $(X_i + Y_i)_{i \in I}$ ailesinin düzgün integrallenebilir olduğunu gösterin.
2. $X_1, X_2, \ldots$ integrallenebilir ve ortak bir dağılıma sahip olsun, $\bar X_n = (X_1 + \cdots + X_n)/n$ olsun. $(\bar X_n)$ ailesinin düzgün integrallenebilir olduğunu gösterin. İpucu: @prop:pexp-ui-forms önermesinin ikinci biçimini kullanın.
3. Vitali teoreminden, P1'deki zayıf yasanın $L^1$'de de geçerli olduğunu çıkarın: $\bar X_n$ olasılıkta $\mathbb{E}[X_1]$'e yakınsıyorsa $\mathbb{E}|\bar X_n - \mathbb{E}[X_1]| \to 0$ olur.
:::

::: exercise exr:pexp-typewriter {level=2}
@ex:pexp-four-sequences örneğindeki daktilo dizisi için:

1. Her $p \ge 1$ için $\mathbb{E}|X_n|^p$ değerini hesaplayın ve her $L^p$'de $X_n \to 0$ olduğunu gösterin.
2. Her noktada $\sup_n X_n = 1$ olduğunu gösterin. Yani daktilo dizisi $1$ sabitiyle baskındır. Baskın yakınsaklık teoremi neden hemen hemen kesin yakınsamayı vermez?
3. $n_k = 2^{k + 1} - 1$ alt dizisinin her $\omega \in [0, 1)$ noktasında $0$'a yakınsadığını gösterin.
:::

::: exercise exr:pexp-scheffe-normal {level=2}
$f_\mu$, ortalaması $\mu > 0$ ve varyansı $1$ olan normal dağılımın yoğunluğu olsun.

1. $f_\mu(x) > f_0(x)$ eşitsizliğinin ancak ve ancak $x > \mu/2$ ise sağlandığını gösterin.
2. $\int |f_\mu - f_0| \, dx = 2\big(2\Phi(\mu/2) - 1\big)$ olduğunu çıkarın ve $|P_\mu(A) - P_0(A)|$ değerinin en büyük olduğu $A$ olayını bulun.
3. @ex:pexp-scheffe-normal örneği $\mu = \frac1n$ alır. Değerlerini $n = 1$ ve $n = 16$ için bir $\Phi$ tablosundan ya da bir programla kontrol edin.
:::

::: exercise exr:pexp-wald-stopping {level=2}
$X_1, X_2, \ldots$ bağımsız ve $[0, 1]$ üzerinde düzgün dağılımlı olsun. $N$, $X_1 + \cdots + X_n > 1$ olan ilk $n$ olsun.

1. $n \ge 0$ için $\mathbb{P}(N > n) = 1/n!$ olduğunu gösterin ve $\mathbb{E}[N] = e$ olduğunu çıkarın.
2. $X_i$'nin $\{N \ge i\}$ olayından bağımsız olduğunu gösterin ve @prop:pexp-random-sum ile $\mathbb{E}[X_1 + \cdots + X_N]$ değerini bulun.
3. $X_1 + \cdots + X_n$ toplamının $[0, 1]$ üzerindeki $s^{n-1}/(n-1)!$ yoğunluğunu kullanarak $\mathbb{E}[X_1 + \cdots + X_{N - 1}] = e - 2$ olduğunu gösterin. $\mathbb{E}[X_N]$ değerini çıkarın. Son terim $X_N$, $[0, 1]$ üzerinde düzgün dağılımlı mıdır?
:::

::: exercise exr:pexp-tilt-laws {level=2}
Her durumda eğilmiş dağılımı bulmak için @eq:pexp-tilt kullanın.

1. $X$, ortalaması $0$ ve varyansı $\sigma^2$ olan normal dağılımlıdır ve $\theta$ ile eğilmiştir.
2. $X$, hızı $\lambda$ olan üstel dağılımlıdır ve $\theta < \lambda$ ile eğilmiştir.
3. $X$, ortalaması $\lambda$ olan Poisson dağılımlıdır ve $\theta$ ile eğilmiştir.

Her durumda eğilmiş dağılımın ortalamasının $M'(\theta)/M(\theta)$ olduğunu kontrol edin.
:::

::: exercise exr:pexp-vitali-converse {level=3}
@thm:pexp-vitali teoreminin karşıt yönünü ispatlayın: $X_n$ ve $X$ integrallenebilir ve $\mathbb{E}|X_n - X| \to 0$ ise $(X_n)$ düzgün integrallenebilirdir. İpucu: $\varepsilon > 0$ için, $n > n_0$ olduğunda $\mathbb{E}|X_n - X| < \varepsilon$ olacak biçimde $n_0$ seçin. $X_1, \ldots, X_{n_0}, X$ sonlu ailesi için @prop:pexp-bounded-lp-ui önermesinin madde 1'ini, ayrıca @prop:pexp-ui-forms önermesinin ikinci biçimini kullanın.
:::

::: exercise exr:pexp-vallee-poussin-converse {level=3}
@thm:pexp-vallee-poussin teoreminde koşulun gerekli olduğunu ispatlayın. $(X_i)$ düzgün integrallenebilir olsun.

1. $\sup_i \mathbb{E}\big[(|X_i| - K_j)^+\big] \le 2^{-j}$ olacak biçimde $K_1 < K_2 < \cdots$ seçin. $(x - K)^+ \le x \mathbf{1}\{x > K\}$ olduğundan bu mümkündür.
2. $G(x) = \sum_j (x - K_j)^+$ olsun. $G$'nin dışbükey, azalmayan ve sonlu olduğunu ve $G(x)/x \to \infty$ olduğunu gösterin.
3. $\sup_i \mathbb{E}[G(|X_i|)] \le 1$ olduğunu gösterin.
:::

::: exercise exr:pexp-density-machine {level=3}
$X$ bir $f$ yoğunluğuna sahip olsun, yani her Borel kümesi $B$ için $\mu_X(B) = \int_B f \, dx$ olsun. Standart makineyle, her Borel $g \ge 0$ için ve $\int |g| f \, dx < \infty$ olan her $g$ için $\mathbb{E}[g(X)] = \int g f \, dx$ olduğunu ispatlayın. Her adımda N6'nın hangi teoremlerini kullanıyorsunuz? P1'deki $\mathbb{E}[X]$ ve $\operatorname{Var}(X)$ formüllerini çıkarın.
:::

::: exercise exr:pexp-metric-probability {level=3}
$d$, @prop:pexp-metric-probability önermesindeki uzaklık olsun.

1. Genel olarak $d(cX, 0) \ne |c| \, d(X, 0)$ olduğunu gösterin. Yani $d$ bir normdan gelmez.
2. $d$ için bir Cauchy dizisinin olasılıkta yakınsadığını gösterin. İpucu: $d(X_{n_{k+1}}, X_{n_k}) < 4^{-k}$ olan bir alt dizi alın ve Borel ile Cantelli lemmasını kullanın.
3. Rastgele değişkenler üzerinde, $\rho(X_n, X) \to 0$ olması ile $X_n \to X$ hemen hemen kesin yakınsaması denk olacak biçimde hiçbir $\rho$ uzaklığının bulunmadığını ispatlayın. Daktilo dizisini ve @prop:pexp-subsequence önermesinin madde 2'sini kullanın.
:::

::: exercise exr:pexp-escape-ui {level=3}
$X_n \ge 0$ olsun, hemen hemen kesin olarak $X_n \to X$ olsun ve $\mathbb{E}[X] < \infty$ olsun. Vitali teoremini değil, @prop:pexp-escape önermesini kullanarak şunu ispatlayın: ancak ve ancak bir $n_0$ için $(X_n)_{n \ge n_0}$ ailesi düzgün integrallenebilirse $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur. Bu ifadede $n_0$ indisi neden gereklidir ve her $X_n$ integrallenebilirse neden atılabilir?
:::

::: exercise exr:pexp-vallee-poussin-1915 {level=4 source=vallee1915}
Charles de la Vallée Poussin, Lebesgue integrali üzerine 1915 tarihli makalesinde, integrallerin limitinin ne zaman limitin integrali olduğunu inceledi. Makalenin integral işareti altında limite geçiş kısmını okuyun. Koşulunu bu bölümün diliyle ifade edin ve @thm:pexp-vallee-poussin teoremiyle karşılaştırın. Sonra Orlicz anlamında sınırlı olan bir ailenin, yani $\sup_i \mathbb{E}[|X_i| \log^+ |X_i|] < \infty$ koşulunu sağlayan bir ailenin, düzgün integrallenebilir olduğunu ispatlayın. Düzgün integrallenebilir olup bu sınırı sağlamayan bir aile verin.
:::

::: exercise exr:pexp-scheffe-1947 {level=4 source=scheffe1947}
Henry Scheffé, lemmasını 1947'de “A useful convergence theorem for probability distributions” başlığıyla yayımladı. Makaleyi okuyun ve teoremini yazın. Sonra şu sonuçları ispatlayın.

1. $f_n$ yoğunlukları hemen hemen her yerde $f$'ye yakınsıyorsa dağılımlar dağılımda yakınsar.
2. Karşıtı yanlıştır: $[0, 1]$ üzerinde $f_n(x) = 1 + \sin(2\pi n x)$ yoğunluklarının dağılımları düzgün dağılıma dağılımda yakınsar ve her $n$ için $\int_0^1 |f_n - 1| \, dx = 2/\pi$ olur.
3. Madde 2'yi kullanarak, dağılımda yakınsamanın neden bütün $A$ olayları için $|P_n(A) - P(A)|$ değerini aynı anda kontrol etmediğini açıklayın.
:::

::: exercise exr:pexp-ui-compute {level=2 compute=true}
`examples/P3/integrability` içindeki `SupTailMean` ile, @ex:pexp-ui-three-families örneğindeki üç aile için $n = 1, 2, 4, \ldots, 1024$ üzerinde $\sup_n \mathbb{E}[|X_n| \mathbf{1}\{|X_n| > K\}]$ değerini $K = 1, 4, 16, 64$ için kestirin. Kesin değerlerle karşılaştırın. Sonra Pareto ailesi için çekiliş sayısını $2 \times 10^5$'ten $2 \times 10^6$'ya çıkarın ve kestirimin neden neredeyse değişmediğini açıklayın.
:::

::: exercise exr:pexp-lean {level=2 lean=true}
Mathlib'de $X$'in bir `P` ölçüsü altındaki dağılımı `P.map X`, `P.real s` ise `s` kümesinin gerçek sayı olarak olasılığıdır. Gerçek değerli $X$ ve $g$ için @thm:pexp-change-variables teoremindeki değişken değiştirme formülünü ve Markov eşitsizliğini $a \, \mathbb{P}(X \ge a) \le \mathbb{E}[X]$ biçiminde ispatlayın.

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {X : Ω → ℝ} (hX : Measurable X)
    {g : ℝ → ℝ} (hg : Measurable g) :
    ∫ x, g x ∂(P.map X) = ∫ ω, g (X ω) ∂P := by
  sorry

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {X : Ω → ℝ}
    (hX0 : 0 ≤ᵐ[P] X) (hXi : Integrable X P) (a : ℝ) :
    a * P.real {ω | a ≤ X ω} ≤ ∫ ω, X ω ∂P := by
  sorry
```
:::
