---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/03-second-moment/exercises.md
source_hash: "b66e00be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:smm-triangle-variance {level=1}
$T$, $G(n, p)$ içindeki üçgenlerin sayısı olsun.

1. $n = 4$ için, $K_4$'ün 4 üçgeninden herhangi ikisinin ortak bir ayrıtı olduğunu gösterin. $p = 1/2$ için $\mu$, $\Delta$ ve $\operatorname{Var} T$'yi “ortak bir ayrıtı vardır” bağıntısıyla hesaplayın.
2. Aynısını $n = 5$ ve $p = 1/2$ için yapın.
3. Her iki durumda da $\operatorname{Var} T$'yi @prop:smm-variance-indicators önermesinin $\mu + \Delta$ sınırıyla karşılaştırın. @thm:smm-second-moment teoreminin sınırı burada işe yarar mı?
:::

::: exercise exr:smm-fixed-points-small {level=1}
$\{1, 2, 3\}$ kümesinin 6 permütasyonunu sabit noktalarının sayılarıyla birlikte listeleyin. $\mathbb{E} F$, $\mathbb{E}[F^2]$ ve $\mathbb{P}(F \ge 1)$'i hesaplayın ve bunları @prop:smm-fixed-points ile ve $1 - D_3/3!$ değeriyle karşılaştırarak kontrol edin.
:::

::: exercise exr:smm-clique-f100 {level=1}
$n = 100$ olsun. $k = 8$, 9 ve 10 için $f(k) = \binom{100}{k} 2^{-\binom{k}{2}}$ değerlerini hesaplayın ve $k_0$'ı bulun. $f(9)$ ile $f(10)$ arasında @eq:smm-clique-ratio oranını kontrol edin. Birinci moment $\mathbb{P}(\omega(G(100, 1/2)) \ge 10)$ hakkında ne söyler?
:::

::: exercise exr:smm-binomial-zero {level=1}
$X$'in dağılımı $B(100, 0.05)$ binom dağılımı olsun. @eq:smm-second-moment ve @eq:smm-pz-zero eşitsizliklerinin $\mathbb{P}(X = 0)$ için verdiği sınırları hesaplayın ve bunları gerçek değer $0.95^{100}$ ile karşılaştırın.
:::

::: exercise exr:smm-zero-bound {level=2}
$X \ge 0$ ve $0 < \mathbb{E}[X^2] < \infty$ olsun.

1. $X = X \mathbf{1}[X > 0]$ yazın ve Cauchy ve Schwarz eşitsizliğini kullanarak $\mathbb{P}(X > 0) \ge (\mathbb{E} X)^2 / \mathbb{E}[X^2]$ eşitsizliğini doğrudan ispatlayın.
2. $X$ yalnızca 0 ve $a > 0$ değerlerini aldığında bu sınırın bir eşitlik olduğunu gösterin.
3. $\mathbb{P}(X = 0) \le \operatorname{Var} X / (\operatorname{Var} X + (\mathbb{E} X)^2)$ olduğunu çıkarın ve bunu @eq:smm-second-moment ile karşılaştırın.
:::

::: exercise exr:smm-pz-fourth {level=2}
$a_1, \dots, a_m$ en az biri 0'dan farklı olan gerçek sayılar olsun ve $\varepsilon_1, \dots, \varepsilon_m$, her biri $1/2$ olasılıkla $+1$, $1/2$ olasılıkla $-1$ olan bağımsız işaretler olsun. $S = \sum_i \varepsilon_i a_i$ ve $s^2 = \sum_i a_i^2$ olsun.

1. $\mathbb{E}[S^2] = s^2$ ve $\mathbb{E}[S^4] \le 3 s^4$ olduğunu gösterin.
2. @thm:smm-paley-zygmund teoremini $S^2$'ye uygulayın ve $\mathbb{P}(\lvert S \rvert > s/2) \ge 3/16$ olduğunu gösterin.
:::

::: exercise exr:smm-two-cycles {level=2}
$C$, $n \ge 4$ olmak üzere, $[n]$'nin düzgün dağılımlı rastgele bir permütasyonunun 2 uzunluğundaki döngülerinin sayısı olsun.

1. $\mathbb{E} C = 1/2$ ve $\mathbb{E}[C (C - 1)] = 1/4$ olduğunu gösterin.
2. @thm:smm-paley-zygmund ile $\mathbb{P}(C \ge 1) \ge 1/3$ olduğunu gösterin. @thm:smm-second-moment ne verir?
:::

::: exercise exr:smm-triangle-threshold {level=2}
$T$, $G(n, p)$ içindeki üçgenlerin sayısı olsun. $np \to 0$ olduğunda yüksek olasılıkla $T = 0$, $np \to \infty$ olduğunda ise yüksek olasılıkla $T > 0$ olduğunu ispatlayın. $\Delta / \mu^2$'yi @thm:smm-k4-threshold teoreminin ispatındaki gibi sınırlayın.
:::

::: exercise exr:smm-lambda-best {level=2}
@thm:smm-subset-sums teoreminin ispatında $\lambda > 1$'i serbest bırakın.

1. $n \ge \bigl( 2^k (1 - 1/\lambda^2) - 1 \bigr) / (\lambda \sqrt{k})$ olduğunu gösterin.
2. $(1 - 1/\lambda^2)/\lambda$ fonksiyonunun en büyük değerini $\lambda = \sqrt{3}$'te aldığını, dolayısıyla ispattaki seçimin büyük $k$ için en iyi seçim olduğunu gösterin.
:::

::: exercise exr:smm-subset-sums-search {level=2 compute=true}
$k = 1, \dots, 7$ için, $[n]$'nin alt küme toplamları farklı, $k$ elemanlı bir alt kümesinin bulunduğu en küçük $n$'yi @alg:smm-subset-sums içindeki gibi bulan bir arama yazın. Her $k$ için bir küme yazdırın ve en büyük elemanların 1, 2, 4, 7, 13, 24 ve 44 olduğunu kontrol edin. 5 elemanlı ve en büyük elemanı 13 olan böyle kaç küme vardır?
:::

::: exercise exr:smm-lean-chebyshev {level=2 lean=true}
@thm:smm-second-moment teoreminin ilk iddiasını ispatlamak için Mathlib'in Chebyshev eşitsizliğini, `ProbabilityTheory.meas_ge_le_variance_div_sq`, kullanın.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} [IsFiniteMeasure μ]
    {X : Ω → ℝ} (hX : MemLp X 2 μ) (hpos : 0 < μ[X]) :
    μ {ω | X ω = 0} ≤ ENNReal.ofReal (variance X μ / (μ[X]) ^ 2) := by
  sorry
```
:::

::: exercise exr:smm-prime-set {level=3}
$P$, $S(x) = \sum_{p \in P, \, p \le x} 1/p$ toplamı sonsuza ıraksayan bir asallar kümesi olsun; örneğin $p \equiv 1 \pmod 4$ asalları. $\omega_P(n)$, $P$'nin $n$'yi bölen asallarının sayısı olsun. Her $g(N) \to \infty$ için, $n \le N$ sayılarının $o(N)$ tanesi dışında hepsinin $\lvert \omega_P(n) - S(N) \rvert \le g(N) \sqrt{S(N)}$ eşitsizliğini sağladığını ispatlayın. $S(N) - S(N^{1/10})$'un sınırlı olduğunu kullanın; bu, @eq:smm-mertens eşitliğinden çıkar.
:::

::: exercise exr:smm-subset-vectors {level=3}
$v_1, \dots, v_k$, $\{0, 1, \dots, n\}^d$ içinde, $2^k$ alt küme toplamının hepsi birbirinden farklı olan vektörler olsun. @thm:smm-subset-sums teoreminin ispatını uyarlayın: Chebyshev eşitsizliğini rastgele bir alt küme toplamının her koordinatına uygulayın, kapalı bir kutu kullanın ve birleşim sınırını kullanın. $2^{k - 1} \le (\sqrt{2d k} \, n + 1)^d$ olduğunu ispatlayın.
:::

::: exercise exr:smm-c4-threshold {level=3}
$Y$, $G(n, p)$ içindeki 4 uzunluğundaki döngülerin sayısı olsun. $n^{-1}$'in $Y > 0$ için eşik olduğunu ispatlayın. İki farklı 4-döngünün ayrıtları hangi biçimlerde ortak kullanabileceğini listeleyin ve her birinin $\Delta$'ya katkısını sınırlayın.
:::

::: exercise exr:smm-clique-p {level=3}
$0 < p < 1$ sabit olsun ve $f_p(k) = \binom{n}{k} p^{\binom{k}{2}}$, $G(n, p)$ içindeki $k$ büyüklüğündeki kliklerin beklenen sayısı olsun. $k_0$, $f_p(k) \ge 1$ olan en büyük $k$ olsun. @prop:smm-clique-k0, @lem:smm-clique-variance ve @thm:smm-clique-two-point sonuçlarını uyarlayarak $\omega(G(n, p))$'nin yüksek olasılıkla iki değerden birini aldığını ve olasılıkta $\omega(G(n, p)) / (2 \log_{1/p} n) \to 1$ olduğunu ispatlayın.
:::

::: exercise exr:smm-longest-run {level=3}
Hilesiz bir parayı $n$ kez atın ve $R_n$, art arda gelen turalardan oluşan en uzun dizinin uzunluğu olsun. $\varepsilon > 0$ olsun.

1. Birinci momentle, yüksek olasılıkla $R_n \le (1 + \varepsilon) \log_2 n$ olduğunu gösterin.
2. $k = \lfloor (1 - \varepsilon) \log_2 n \rfloor$ olsun. $i$'deki bir yazının ardından $k$ turanın geldiği $i$ yerlerini sayın. İkinci momentle, yüksek olasılıkla $R_n \ge k$ olduğunu gösterin.
:::

::: exercise exr:smm-normal-order {level=4 source=turan1934}
Turán'ın
$$ \sum_{n \le N} \bigl( \omega(n) - \ln \ln N \bigr)^2 = O(N \ln \ln N) $$
sınırını, toplam bütün $p \le N$ asalları üzerinden alınarak ve $N^{1/10}$'da kesilmeden, her $N \ge 3$ için ispatlayın. Kareyi açın. $\sum_{n \le N} \omega(n)^2$'yi asallar üzerinden bir çift toplamla üstten, $\sum_{n \le N} \omega(n)$'yi de alttan sınırlayın ve @eq:smm-mertens eşitliğini zayıf biçimiyle kullanın.
:::

::: exercise exr:smm-clique-k0 {level=4 source=bollobaserdos1976}
$d(n) = 2 \log_2 n - 2 \log_2 \log_2 n + 2 \log_2 (e/2) + 1$ olsun. $f$, Gama fonksiyonuyla gerçek değişkenlere genişletilmiş olsun. Her sabit $\varepsilon > 0$ için $f(d(n) + \varepsilon) \to 0$ ve $f(d(n) - \varepsilon) \to \infty$ olduğunu ispatlayın. $k_0 = \lfloor d(n) + o(1) \rfloor$ olduğunu çıkarın ve bunu $n = 100$, 200, 1000 ve $10^6$ için kontrol edin.
:::
