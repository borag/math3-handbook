---
title: Alıştırmalar
source: content/P3-probability-theory/10-martingales/exercises.md
source_hash: "3fa0db06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mart-which {level=1}
$S_n$ adil yürüyüş olsun. Bu süreçlerden hangilerinin martingal, alt martingal ya da üst martingal olduğuna karar verin.

1. $S_n^2$ ve $S_n - n$.
2. $S_n^4 - 6n S_n^2 + 3n^2 + 2n$.
3. $\max_{k \le n} S_k$.
4. $e^{S_n}$ ve $e^{S_n} / \cosh(1)^n$.
:::

::: exercise exr:mart-hit-time {level=1}
1. $\tau$ ve $\sigma$ durma zamanı ise $\tau + \sigma$'nın da durma zamanı olduğunu gösterin.
2. Adil yürüyüş için $\lambda = \max\{n \le 10 : S_n = 0\}$ olsun. $\lambda$'nın doğal filtrasyon için durma zamanı olmadığını gösterin.
:::

::: exercise exr:mart-ruin-numbers {level=1}
Bir oyuncu ruletin kırmızısına oynuyor ve $p = \frac{18}{37}$ olasılıkla kazanıyor.

1. $i = 10$, $N = 20$ ve bahis $1$ iken @prop:mart-gambler-ruin ile $r_{10}$ ve $k_{10}$ değerlerini bulun.
2. $N = 100$ için $r_{50}$ ve $k_{50}$ değerlerini bulun.
3. Oyuncu bunun yerine her turda $10$ oynuyor, $10$ ile başlıyor ve hedefi $20$. İflas olasılığını bulun ve sonucu açıklayın.
:::

::: exercise exr:mart-likelihood {level=2}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun, yoğunlukları $f > 0$ olsun. $g$ başka bir yoğunluk olsun ve $L_n = \prod_{k \le n} g(X_k)/f(X_k)$ olsun.

1. $(L_n)$ dizisinin $\mathbb{E}[L_n] = 1$ olan bir martingal olduğunu gösterin.
2. $f$ standart normal yoğunluk, $g$ ise ortalaması $\theta \ne 0$ ve varyansı $1$ olan normal yoğunluk olsun. $L_n$ değerini $S_n = X_1 + \cdots + X_n$ ile yazın.
3. 2\. maddede hemen hemen kesin olarak $L_n \to 0$ olduğunu gösterin.
:::

::: exercise exr:mart-transform-l2 {level=2}
$(X_n)$ bir martingal, $(H_n)$ öngörülebilir olsun ve her $n$ için $H_n$ ile $X_n$ değerleri $L^2$ içinde olsun. $H \cdot X$ sürecinin bir martingal olduğunu gösterin.
:::

::: exercise exr:mart-polya {level=2}
@ex:mart-polya içindeki Pólya torbasında $k = 1, \ldots, n + 1$ için $\mathbb{P}(R_n = k) = \frac{1}{n + 1}$ olduğunu gösterin. Buradan $\mathbb{E}[M_n] = \frac12$ ve $\operatorname{Var}(M_n) = \frac{n}{12(n + 2)}$ sonuçlarını çıkarın ve $7$ tohumlu çalıştırmayla karşılaştırın.
:::

::: exercise exr:mart-ruin-drift {level=2}
$S_n$, $0$'dan başlayan bir yürüyüş olsun. Adımları $p < \frac12$ olasılıkla $+1$, $q = 1 - p$ olasılıkla $-1$ olsun.

1. $(q/p)^{S_n}$ martingalini kullanarak yürüyüşün $b \ge 1$ noktasına herhangi bir zamanda ulaşma olasılığının $(p/q)^b$ olduğunu gösterin.
2. @thm:mart-wald teoremini kullanarak $-1$ noktasına ilk varış zamanının ortalamasının $\frac{1}{q - p}$ olduğunu gösterin. Önce bu ortalamanın sonlu olduğunu gösterin.
:::

::: exercise exr:mart-lundberg {level=2}
$Z_1, Z_2, \ldots$ bağımsız ve aynı dağılımlı olsun ve bir $R > 0$ için $\mathbb{E}[e^{R Z_1}] = 1$ olsun. $W_k = Z_1 + \cdots + Z_k$ olsun. @prop:ldev-lundberg içindeki Lundberg sınırını, yani $\mathbb{P}(W_k > u \text{ şu değerlerin biri için: } k) \le e^{-Ru}$ eşitsizliğini, $e^{R W_k}$ martingali ve sınırlı zamanlarda @thm:mart-optional-stopping ile ispatlayın.
:::

::: exercise exr:mart-azuma-lcs {level=2}
$L_n$, her biri $n$ bağımsız harften oluşan iki kelimenin en uzun ortak alt dizisinin uzunluğu olsun. $\mathbb{P}(\lvert L_n - \mathbb{E}[L_n] \rvert \ge s) \le 2 e^{-s^2/(4n)}$ olduğunu gösterin.
:::

::: exercise exr:mart-doob-l1 {level=3}
$S_n$, $1$'den başlayan adil yürüyüş olsun, $\tau$ onun $0$'a ilk varış zamanı olsun ve $M_n = S_{\tau \wedge n}$ olsun.

1. $m \ge 1$ için $\mathbb{P}(\sup_n M_n \ge m) = \frac1m$ olduğunu ve $\mathbb{E}[\sup_n M_n] = \infty$ olduğunu gösterin.
2. Buradan, bütün martingaller ve bütün $n$ değerleri için $\mathbb{E}[\max_{k \le n} \lvert M_k \rvert] \le C \, \mathbb{E}\lvert M_n \rvert$ eşitsizliğini sağlayan bir $C$ sabiti olmadığını çıkarın.
:::

::: exercise exr:mart-mcdiarmid {level=3}
1. $(M_n)$ bir martingal olsun ve $D_k = M_k - M_{k-1}$ değeri $[A_k, A_k + c_k]$ aralığında olsun. Burada $A_k$, $\mathcal{F}_{k-1}$-ölçülebilirdir. Hoeffding lemmasının ispatını (P1, @lem:lln-hoeffding-lemma) kullanarak $\mathbb{P}(M_n - M_0 \ge s) \le \exp(-2s^2 / \sum_k c_k^2)$ olduğunu gösterin.
2. Aynı sınırı @prop:mart-azuma önermesinin 2. maddesindeki $Z - \mathbb{E}[Z]$ için çıkarın. Her $E_k$ kümesini sonlu alabilirsiniz.
:::

::: exercise exr:mart-exponential-hitting {level=3}
$\tau$, $0$'dan başlayan adil yürüyüşün $1$'e ilk varış zamanı olsun.

1. $\theta > 0$ için $e^{\theta S_n} / \cosh(\theta)^n$ üzerine isteğe bağlı durdurmayı uygulayın ve $0 < s < 1$ için $\mathbb{E}[s^\tau] = \frac{1 - \sqrt{1 - s^2}}{s}$ olduğunu gösterin.
2. Buradan, hemen hemen kesin olarak $\tau < \infty$ olduğunu ve $\mathbb{E}[\tau] = \infty$ olduğunu bir kez daha çıkarın.
:::

::: exercise exr:mart-ville1939 {level=4 source=ville1939}
Jean Ville, 1939 tarihli tezinde martingale adını verdi ve onu von Mises'in kolektiflerine karşı kullandı.

1. Ville'in, martingali bir bahis sistemi olarak veren tanımını bulun ve @def:mart-martingale diliyle yazın.
2. Ville, negatif olmayan bir $(M_n)$ üst martingalinin $\mathbb{P}(\sup_n M_n \ge \lambda) \le \mathbb{E}[M_0] / \lambda$ eşitsizliğini sağladığını ispatladı. Bunu @thm:mart-optional-stopping ile ispatlayın.
3. Sayılabilir her seçim kuralları ailesini geçen ama bir kumarbazın yine de yenebildiği Ville dizisini anlatın.
:::

::: exercise exr:mart-doob1953 {level=4 source=doob1953}
Doob'un 1953 tarihli Stochastic Processes kitabındaki Bölüm VII martingalleri ele alır.

1. Doob “semi-martingale” ve “lower semi-martingale” terimlerini kullanır. Bu terimleri @def:mart-martingale içindeki terimlerle eşleştirin.
2. Doob'un isteğe bağlı örnekleme teoremini bulun ve koşullarını @thm:mart-optional-stopping koşullarıyla karşılaştırın.
3. Bölümdeki maksimal eşitsizliği bulun ve @thm:mart-doob-maximal ile karşılaştırın.
:::

::: exercise exr:mart-waiting-compute {level=2 compute=true}
`examples/P3/martingale` içindeki `WaitingTime` ve `Overlaps` fonksiyonlarını kullanın.

1. $\{H, T\}$ üzerindeki uzunluğu $3$ olan sekiz kelime için $\mathbb{E}[\tau]$ değerini bulun.
2. $\{A, C, G, T\}$ alfabesi üzerinde GATTACA için ortalama bekleme süresini bulun.
3. $\{H, T\}$ üzerindeki uzunluğu $5$ olan kelimelerden hangisinin ortalama bekleme süresi en uzun, hangisinin en kısadır?
:::

::: exercise exr:mart-lean-optional {level=2 lean=true}
Mathlib, @thm:mart-optional-stopping teoreminin 1. maddesini alt martingaller için `MeasureTheory.Submartingale.expected_stoppedValue_mono` olarak ispatlar. Orada bir durma zamanı `WithTop ℕ` içinde değer alır ve `stoppedValue X τ` değeri $X_\tau$'dur. Eşitliği bir martingal için, `Martingale.submartingale` ve `Martingale.neg` ile ispatlayın.

```lean
open MeasureTheory

example {Ω : Type*} [mΩ : MeasurableSpace Ω] {μ : Measure Ω} [IsProbabilityMeasure μ]
    {𝒢 : Filtration ℕ mΩ} {X : ℕ → Ω → ℝ} {τ σ : Ω → WithTop ℕ}
    (hX : Martingale X 𝒢 μ) (hτ : IsStoppingTime 𝒢 τ) (hσ : IsStoppingTime 𝒢 σ)
    (hle : τ ≤ σ) {N : ℕ} (hbdd : ∀ ω, σ ω ≤ N) :
    ∫ ω, stoppedValue X τ ω ∂μ = ∫ ω, stoppedValue X σ ω ∂μ := by
  sorry
```
:::
