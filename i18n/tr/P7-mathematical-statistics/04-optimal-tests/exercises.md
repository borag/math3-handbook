---
title: Alıştırmalar
source: content/P7-mathematical-statistics/04-optimal-tests/exercises.md
source_hash: "1b8a2ea4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:umpt-four-points {level=1}
$P$ dağılımı $1, 2, 3, 4$ noktalarına $0.05, 0.15, 0.3, 0.5$ olasılıklarını, $Q$ ise $0.3, 0.3, 0.3, 0.1$ olasılıklarını verir. $P$'nin $Q$ karşısında $0.1$ büyüklüğündeki en iyi testini ve gücünü bulun.
:::

::: exercise exr:umpt-double-time {level=1}
İki makine $3$ ve $12$ kez arızalanıyor. İkincisi iki kat uzun çalıştı. “Birinci makine daha iyi değildir” hipotezinin “birinci makinenin hızı daha küçüktür” karşısındaki p-değerini hesaplayın.
:::

::: exercise exr:umpt-uniform-errors {level=1}
$P$, $(0, 1)$ üzerinde, $Q$ ise $0 < h < 1$ ile $(h, 1 + h)$ üzerinde düzgün dağılım olsun. Tek bir gözlem ve $n$ bağımsız gözlem için iki hatanın en küçük toplamını bulun.
:::

::: exercise exr:umpt-normal-affinity {level=1}
$N(0, 1)$ ve $N(h, 1)$'in afinitesinin $e^{-h^2/8}$ olduğunu gösterin. $h = 0.5$, $1$ ve $2$ için $H^2$'yi hesaplayın.
:::

::: exercise exr:umpt-ignore {level=2}
Veriyi yok sayan $\phi = \alpha$ testinin her test probleminde yansız olduğunu gösterin. Bir paranın tek bir atışı ve $0 < p < 1$ ile $p = \frac12$'nin $p \ne \frac12$ karşısında testi için, $\alpha$ büyüklüğündeki tek yansız testin bu olduğunu gösterin.
:::

::: exercise exr:umpt-exponential-cuts {level=2}
Tek bir $X$ gözleminin yoğunluğu $x > 0$ için $\lambda e^{-\lambda x}$'tir. $\lambda = 1$'in $\lambda \ne 1$ karşısındaki UMPU testinin kesim noktaları için denklemleri bulun. Bunları $\alpha = 0.05$ için bir bilgisayarla çözün ve iki kuyruğu karşılaştırın.
:::

::: exercise exr:umpt-cauchy {level=2}
$X$'in yoğunluğu $\frac{1}{\pi (1 + (x - \theta)^2)}$ olsun. $0 < \alpha < 1$ için $\theta = 0$'ın $\theta > 0$ karşısındaki hiçbir testinin UMP olmadığını gösterin.
:::

::: exercise exr:umpt-mcnemar {level=2}
$n$ çiftin her biri iki cevap verir; her cevap evet ya da hayırdır. Dört olasılık $p_{11}, p_{10}, p_{01}, p_{00}$ pozitiftir ve $X_{11}, X_{10}, X_{01}, X_{00}$ sayımlardır. $p_{10} = p_{01}$'in UMPU testinin, $X_{10} + X_{01}$ verildiğinde, yalnızca $X_{10}$'u kullandığını gösterin. Bu, kesin olasılıklarla McNemar testidir [@mcnemar1947]. $X_{10} = 5$, $X_{01} = 15$ ve $\alpha = 0.05$ için ne söyler?
:::

::: exercise exr:umpt-rate-ratio {level=2}
İki Poisson hızının $\lambda_1/\lambda_2$ oranı için, $0.025$ büyüklüğünde ve çekilişsiz iki tek yönlü testten $0.95$ düzeyinde bir güven aralığı verin. Bunu eşit sürelerde $10$ ve $22$ arıza için hesaplayın.
:::

::: exercise exr:umpt-t-length {level=2}
$N(m, \sigma^2)$'den alınan $n$ değer için $0.95$ düzeyindeki t aralığının ortalama uzunluğuna bir formül bulun. Bunu $n = 5$ ve $n = 20$ için hesaplayın ve bilinen bir $\sigma$ için olan aralıkla karşılaştırın.
:::

::: exercise exr:umpt-correlation {level=3}
$(X_i, Y_i)$, $i \le n$, $n \ge 3$, ortalamaları, varyansları ve $\varrho \in (-1, 1)$ korelasyonu bilinmeyen bağımsız normal çiftler olsun. $r$ örneklemin korelasyonu olmak üzere, büyük bir $\lvert r \rvert$ için reddeden testin $\varrho = 0$'ın $\varrho \ne 0$ karşısında UMPU testi olduğunu gösterin.
:::

::: exercise exr:umpt-two-samples {level=3}
$X_1, \ldots, X_m$ ve $Y_1, \ldots, Y_n$, parametreleri $(\mu, \sigma^2)$ ve $(\nu, \tau^2)$ olan bağımsız normal örneklemler olsun, $m, n \ge 2$. Grup, $c > 0$ olan bütün $x_i \mapsto c x_i + a$, $y_j \mapsto c y_j + b$ dönüşümlerinden oluşur.

1. Bütün $x_i$'lerin eşit olduğu sıfır kümesinin dışında, veri için bir maksimal değişmez bulun.
2. İki kareler toplamıyla $(\bar X, \bar Y, S_X, S_Y)$ yeterli istatistiği için bir maksimal değişmez bulun; bu istatistiğe dayanan değişmez testler arasında $\sigma \le \tau$'nun $\sigma > \tau$ karşısındaki UMP testini bulun.
:::

::: exercise exr:umpt-stein-slow {level=3}
$0 < D(P \Vert Q) < \infty$ olsun, $\ln \frac pq$, $P$ altında hemen hemen kesin olarak sabit olmasın ve $\alpha_n \to 0$ ile $0 < \alpha_n < 1$ olsun. $-\frac1n \ln \beta_n(\alpha_n) \to D(P \Vert Q)$'nun ancak ve ancak $\frac1n \ln \alpha_n \to 0$ ise geçerli olduğunu gösterin. İpucu: bir yön için $\int p^{1 - s} q^s \, d\mu$'yü $s = 0$ yakınında inceleyin. Öteki yön için yoğunluğu $p^{1 - s} q^s$ ile orantılı olan dağılımı kullanın.
:::

::: exercise exr:umpt-hunt-stein {level=4 source=orbanz2024}
$G = \mathbb{R}$, $\mathbb{R}^n$ üzerinde $x \mapsto x + h \mathbf{1}$ ile etki etsin, $n \ge 2$. Bütün $P_\theta$, $\theta \in \Theta_0 \cup \Theta_1$ dağılımlarının Lebesgue ölçüsüne göre yoğunlukları olsun ve ötelemeler $\{P_\theta : \theta \in \Theta_i\}$ kümelerinin her birini kendi üzerine göndersin. Bir $\phi$ testi için $\phi_N(x) = \frac{1}{2N} \int_{-N}^N \phi(x + s \mathbf{1}) \, ds$ olsun.

1. $\phi_N$'nin bir alt dizisinin, integrallenebilir her $f$ için $\int \phi_N f \, dx \to \int \phi' f \, dx$ anlamında bir $\phi'$ testine yakınsadığını gösterin.
2. $\phi'$'nün, bütün $x$ ve $h$ için $\phi'(x + h \mathbf{1}) = \phi'(x)$ olacak biçimde bir sıfır kümesi üzerinde değiştirilebileceğini gösterin.
3. $\phi'$'nün $\Theta_0$ üzerindeki büyüklüğünün en çok $\phi$'ninki kadar, $\Theta_1$ üzerindeki en küçük gücünün en az $\phi$'ninki kadar olduğunu gösterin.
:::

::: exercise exr:umpt-fisher-size {level=2 compute=true}
İki grubun her birinde $20$ hasta vardır ve başarı olasılıkları aynı $p$'dir. `examples/P7/umptest` paketiyle, çekilişsiz Fisher testinin, birinci grupta daha büyük bir olasılık karşısında $\alpha = 0.05$ ile reddetme olasılığını hesaplayın. $p$'nin bir fonksiyonu olarak bu olasılık en çok ne kadardır?
:::

::: exercise exr:umpt-lean {level=2 lean=true}
@thm:umpt-generalized teoreminin 1. maddesini sonlu bir örnek uzay için Lean'de ispatlayın. Yararlı adlar `Finset.sum_nonneg` ve `Finset.sum_comm` adlarıdır.

```lean
example {X ι : Type*} [Fintype X] [Fintype ι] (f₀ : X → ℝ) (f : ι → X → ℝ) (k : ι → ℝ)
    (φ ψ : X → ℝ) (hψ : ∀ x, 0 ≤ ψ x ∧ ψ x ≤ 1)
    (h1 : ∀ x, ∑ i, k i * f i x < f₀ x → φ x = 1)
    (h0 : ∀ x, f₀ x < ∑ i, k i * f i x → φ x = 0)
    (hc : ∀ i, ∑ x, φ x * f i x = ∑ x, ψ x * f i x) :
    ∑ x, ψ x * f₀ x ≤ ∑ x, φ x * f₀ x := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** @fig:umpt-slices yardımıyla, bir testin iki sayımın toplamını neden sabit sayabileceğini açıklayın.
- **Tartışın.** Yeni bir ilaç eski bir ilaçtan anlamlı biçimde farklı değildir. Bu, ikisinin eşit olduğunu gösterir mi?
- **Proje.** Bir haberden ya da bir makaleden dört hücreli bir tablo alın. İki yönlü p-değerlerinin üçünü de hesaplayın. Hangisi kullanılmış?
