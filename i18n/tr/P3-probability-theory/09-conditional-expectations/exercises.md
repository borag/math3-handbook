---
title: Alıştırmalar
source: content/P3-probability-theory/09-conditional-expectations/exercises.md
source_hash: "705b0294"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cexp-die {level=1}
Hilesiz bir zar atın, $X$ gelen sayı olsun ve $\mathcal{G}$, $\{1, 2\}, \{3, 4, 5, 6\}$ bölüntüsünün ürettiği σ-cebir olsun.

1. $\mathbb{E}[X \mid \mathcal{G}]$ ve $\mathbb{E}[X^2 \mid \mathcal{G}]$ değerlerini bulun.
2. $\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}]\big] = 3.5$ olduğunu kontrol edin.
3. Her hücrede $\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}[X^2 \mid \mathcal{G}] - \mathbb{E}[X \mid \mathcal{G}]^2$ değerini bulun.
:::

::: exercise exr:cexp-extremes {level=1}
$X$ integrallenebilir olsun.

1. $\mathbb{E}[X \mid \{\emptyset, \Omega\}] = \mathbb{E}[X]$ eşitliğinin yalnızca hemen hemen kesin olarak değil, her yerde geçerli olduğunu gösterin.
2. $\mathbb{E}[X \mid \mathcal{F}] = X$ olduğunu gösterin.
3. $\mathcal{G}$, olasılığı $0$ ya da $1$ olan olaylardan oluşsun. $\mathbb{E}[X \mid \mathcal{G}]$ değerini bulun.
:::

::: exercise exr:cexp-tower-partitions {level=1}
$\mathcal{P}$ ve $\mathcal{Q}$, $\Omega$'nın olasılığı pozitif olaylara sonlu bölüntüleri olsun ve $\mathcal{P}$'nin her hücresi $\mathcal{Q}$'nun bir hücresinde yer alsın. @prop:cexp-partition önermesini kullanarak $\mathbb{E}\big[\mathbb{E}[X \mid \sigma(\mathcal{P})] \bigm| \sigma(\mathcal{Q})\big] = \mathbb{E}[X \mid \sigma(\mathcal{Q})]$ kule kuralını, ağırlıklı ortalamalarla yapılan bir hesap olarak doğrudan ispatlayın.
:::

::: exercise exr:cexp-triangle {level=2}
$(X, Y)$, $\{(x, y) : 0 < y < x < 1\}$ üçgeni üzerinde düzgün dağılsın.

1. $\mathbb{E}[X \mid Y]$ ve $\mathbb{E}[Y \mid X]$ değerlerini bulun.
2. @thm:cexp-properties teoreminin 3. maddesini ikisi için de kontrol edin.
3. $X$'in $Y$ verilince bir düzenli koşullu dağılımını yazın.
:::

::: exercise exr:cexp-total-variance {level=2}
$X \in L^2$ için $\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}\big[(X - \mathbb{E}[X \mid \mathcal{G}])^2 \bigm| \mathcal{G}\big]$ tanımlansın.

1. $\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}[X^2 \mid \mathcal{G}] - \mathbb{E}[X \mid \mathcal{G}]^2$ olduğunu gösterin.
2. $\operatorname{Var} X = \mathbb{E}\big[\operatorname{Var}(X \mid \mathcal{G})\big] + \operatorname{Var}\big(\mathbb{E}[X \mid \mathcal{G}]\big)$ eşitliğini ispatlayın.
3. 2\. maddeyi @exr:cexp-die alıştırmasında kontrol edin.
:::

::: exercise exr:cexp-exchangeable {level=2}
$X_1, X_2, \ldots$, @prop:cexp-random-bias önermesindeki, yanlılığı rastgele olan madenî paranın atışları olsun.

1. $\mathbb{P}(X_1 = 1, X_2 = 0)$ ve $\mathbb{P}(X_1 = 0, X_2 = 1)$ değerlerini bulun.
2. $\{1, \ldots, n\}$'nin her $\pi$ permütasyonu için $(X_{\pi(1)}, \ldots, X_{\pi(n)})$ vektörünün dağılımının $(X_1, \ldots, X_n)$ vektörünün dağılımıyla aynı olduğunu gösterin. Bu özelliği taşıyan dizilere değiştirilebilir dizi denir.
3. $\operatorname{Cov}(X_1, X_2)$ ve $\operatorname{Var}(S_n)$ değerlerini bulun. $\operatorname{Var}(S_n)$ değerini, hilesiz bir madenî paranın $n/4$ varyansıyla karşılaştırın.
:::

::: exercise exr:cexp-symmetric-sum {level=2}
$X$ ve $X'$ bağımsız, aynı dağılımlı ve integrallenebilir olsun.

1. $\mathbb{E}[X \mid X + X'] = \mathbb{E}[X' \mid X + X']$ olduğunu gösterin.
2. $\mathbb{E}[X \mid X + X'] = \frac12 (X + X')$ sonucunu çıkarın.
3. Toplamı $S_n$ olan, bağımsız ve aynı dağılımlı integrallenebilir $X_1, \ldots, X_n$ için $\mathbb{E}[X_1 \mid S_n]$ değerini bulun.
:::

::: exercise exr:cexp-ci-examples {level=2}
$X$ ve $Z$, değerleri $0$ ve $1$ olan bağımsız, hilesiz madenî para atışları olsun.

1. $X$ ve $Z$'nin $X + Z$ verilince koşullu bağımsız olmadığını gösterin.
2. $U$, $(0, 1)$ üzerinde düzgün dağılsın ve $U$ verilince $X_1, X_2$, yanlılığı $U$ olan madenî paranın atışları olsun. $X_1$ ve $X_2$'nin neden $U$ verilince koşullu bağımsız olduğunu ama bağımsız olmadığını açıklayın.
3. Bağımsızlığın koşullu bağımsızlığı, koşullu bağımsızlığın da bağımsızlığı gerektirmediği sonucuna varın.
:::

::: exercise exr:cexp-poisson-mixture {level=2}
$Y$, hızı $1$ olan üstel dağılımlı olsun ve $Y = y$ verilince $N$, ortalaması $y$ olan Poisson dağılımlı olsun.

1. Çekirdeği yazın ve @thm:cexp-disintegration teoremini kullanarak $\mathbb{P}(N = k)$ değerini bulun.
2. $\mathbb{E}[N \mid Y]$, $\mathbb{E}[N]$ ve $\operatorname{Var} N$ değerlerini bulun.
3. $Y$'nin $N = k$ verilince düzenli koşullu dağılımını bulun.
:::

::: exercise exr:cexp-self-adjoint {level=3}
$X, Z \in L^2$ olsun ve $P X = \mathbb{E}[X \mid \mathcal{G}]$ olsun.

1. $\mathbb{E}[Z \, P X] = \mathbb{E}[P Z \, P X] = \mathbb{E}[P Z \, X]$ olduğunu gösterin.
2. $P$'nin doğrusal olduğunu, $P^2 = P$ ve $\lVert P X \rVert_2 \le \lVert X \rVert_2$ olduğunu gösterin.
3. $\mathcal{H} \subseteq \mathcal{G}$ olsun ve $R X = \mathbb{E}[X \mid \mathcal{H}]$ olsun. $L^2$ üzerinde $P R = R P = R$ olduğunu gösterin ve kule kuralını $L^2$'nin iç içe iki alt uzayıyla açıklayın.
:::

::: exercise exr:cexp-gaussian-vector {level=3}
@prop:cexp-gaussian önermesini değerleri $\mathbb{R}^d$'de olan $X$ için genişletin. $(X, Y)$, $\mathbb{R}^{d + m}$'de bir Gauss vektörü olsun; kovaryans blokları $\Sigma_{XX}$, $\Sigma_{XY}$ ve $\Sigma_{YY}$ olsun ve $\Sigma_{YY}$ tersinir olsun.

1. $X - \mu_X - \Sigma_{XY} \Sigma_{YY}^{-1}(Y - \mu_Y)$ vektörünün $Y$'den bağımsız olduğunu gösterin ve kovaryans matrisini bulun.
2. $\mathbb{E}[X \mid Y]$ değerini ve $X$'in $Y$ verilince bir düzenli koşullu dağılımını bulun.
:::

::: exercise exr:cexp-kalman-steady {level=3}
Kalman filtresinde $f(p) = (p + q) r/(p + q + r)$ olsun, böylece $p_k = f(p_{k-1})$ olur.

1. $f$'nin artan olduğunu ve $p \ge 0$ için $0 < f'(p) < 1$ olduğunu gösterin.
2. Her $p_0 \ge 0$ için $p_k$'nin $p^2 + qp - qr = 0$ denkleminin pozitif kökü $p_\infty$'a yakınsadığını ve yakınsamanın monoton olduğunu gösterin.
3. $q = 1$ ve $r = 4$ için $p_\infty$ değerini ve kazancın limitini hesaplayın.
:::

::: exercise exr:cexp-markov-ci {level=3}
$(X_n)$, sayılabilir bir $S$ kümesi üzerinde geçiş matrisi $P$ olan bir Markov zinciri olsun ve $\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$ olsun.

1. Sınırlı $f$ için $\mathbb{E}[f(X_{n+1}) \mid \mathcal{F}_n] = \sum_j P(X_n, j) f(j)$ olduğunu gösterin.
2. $\mathbb{P}(X_{n+1} = j, X_{n+2} = l \mid \mathcal{F}_n) = P(X_n, j) P(j, l)$ olduğunu gösterin.
3. $n \ge 1$ için $\sigma(X_{n+1}, X_{n+2})$ ve $\mathcal{F}_{n-1}$'in $\sigma(X_n)$ verilince koşullu bağımsız olduğu sonucunu çıkarın.
:::

::: exercise exr:cexp-borel-limits {level=3}
$(X, Y)$'nin $[0, 1]^2$ üzerinde yoğunluğu $f(x, y) = x + y$ olsun.

1. $X$'in $Y$ verilince $y$'ye göre sürekli olan bir düzenli koşullu dağılımını bulun.
2. @prop:cexp-borel-kolmogorov önermesini kullanarak $\lim_{\varepsilon \to 0} \mathbb{P}(X \le \frac12 \mid \lvert Y - \frac12 \rvert < \varepsilon)$ değerini bulun.
3. $Z = (Y - \frac12)/X$ olsun. $\{Z = 0\} = \{Y = \frac12\}$ eşitliğinin sıfır ölçülü bir küme farkıyla geçerli olduğunu gösterin ve $\lim_{\varepsilon \to 0} \mathbb{P}(X \le \frac12 \mid \lvert Z \rvert < \varepsilon)$ değerini bulun. Cevabın neden 2. maddeden farklı olduğunu açıklayın.
:::

::: exercise exr:cexp-kolmogorov1933 {level=4 source=kolmogorov1933}
Kolmogorov'un Grundbegriffe kitabındaki Bölüm V, bir olayın bir fonksiyonun $u$ değeri verilince koşullu olasılığı $\mathbf{P}_u(A)$ ifadesini Nikodym teoremiyle tanımlar.

1. Tanımı okuyun ve bu bölümün gösterimiyle, $\mathbb{P}(A \mid Y)$ ve $\mathbb{P}_Y$ dağılımıyla yazın.
2. Kolmogorov, sabit her olay dizisi için $\mathbf{P}_u$'nun hemen hemen her $u$ için sayılabilir toplamsal olduğunu ispatlar. Bunu @ex:cexp-bad-versions örneğiyle karşılaştırın.
3. Kolmogorov'un küre üzerine tartışmasını bulun ve @prop:cexp-borel-kolmogorov önermesiyle karşılaştırın.
:::

::: exercise exr:cexp-doob1953 {level=4 source=doob1953}
Doob'un 1953 tarihli Stochastic Processes kitabının ilk bölümü koşullu beklenen değerleri ve koşullu dağılımları ortaya koyar.

1. Doob, σ-cebir için “Borel field” der. Bir Borel cismine göre koşullu beklenen değer tanımını bulun ve N6, @def:radn-conditional tanımıyla eşleştirin.
2. Doob ayrıca “geniş anlamda” bir koşullu beklenen değer kullanır; bu, bir doğrusal germe üzerine izdüşümdür. Onu betimleyin ve bir $(X, Y)$ Gauss vektörü için neden $\mathbb{E}[X \mid Y]$ ile uyuştuğunu söyleyin.
3. Doob'un, gerçek bir rastgele değişkenin koşullu dağılımı olduğuna ilişkin ispatını bulun ve @thm:cexp-regular-exists teoreminin ispatıyla karşılaştırın.
:::

::: exercise exr:cexp-binned {level=2 compute=true}
`examples/P3/condexp` içindeki `BinnedRegression` fonksiyonunu kullanın.

1. $100\,000$ çift, $\rho = 0.8$ ve tohum $2$ ile @sec:cexp-gaussian kısmındaki tabloyu on kutunun hepsi için yeniden üretin.
2. Her kutuya $X$'in örneklem varyansını ekleyin. $Y$ bir $J$ kutusunda olduğunda $X$'in varyansının $1 - \rho^2 + \rho^2 \operatorname{Var}(Y \mid Y \in J)$ olduğunu gösterin ve bunu kullanarak örneklem varyanslarının neden $1 - \rho^2 = 0.36$ değerinin biraz üstünde olduğunu açıklayın.
3. $\rho = -0.5$ alın ve kutu genişliği $0.1$ olsun. $[-1, 1]$ içindeki kutular için $X$'in her kutu ortalamasının standart hatasının en çok $0.005$ olması için kaç çifte ihtiyacınız var? Cevabınızı bir çalıştırmayla kontrol edin.
:::

::: exercise exr:cexp-lean-independent {level=2 lean=true}
Mathlib'de `μ[X | m]`, `X`'in `m` σ-cebirine göre koşullu beklenen değeridir ve `MeasureTheory.condExp` ile tanımlanır. `MeasureTheory.condExp_indep_eq` teoremi, σ-cebirler bağımsız olduğunda bunun `μ[X]` sabiti olduğunu söyler. Ölçülebilir gerçek bir `X` değişkeni için @prop:cexp-independent önermesinin 1. maddesini ispatlayın. `X`'in σ-cebiri `MeasurableSpace.comap X inferInstance` ile verilir.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} {𝒢 : MeasurableSpace Ω} [mΩ : MeasurableSpace Ω] {μ : Measure Ω}
    [IsProbabilityMeasure μ] {X : Ω → ℝ} (hX : Measurable X) (h𝒢 : 𝒢 ≤ mΩ)
    (hind : Indep (MeasurableSpace.comap X inferInstance) 𝒢 μ) :
    μ[X | 𝒢] =ᵐ[μ] fun _ => μ[X] := by
  sorry
```
:::
