---
title: Alıştırmalar
source: content/P7-mathematical-statistics/05-m-estimators/exercises.md
source_hash: "a1933776"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mzes-three-zeros {level=1}
$1, 2, 4, 5, 18$ verilerinin ortalamasını, ortancasını ve $\alpha = \frac15$ düzeyindeki kırpılmış ortalamasını bulun. Her birini bir $\sum_i w_i \, \psi(x_i - \theta)$ toplamının sıfırı olarak yazın. Hangi $w_i$ ağırlıkları veriye bağlıdır? $18$, $180$ olursa ne değişir?
:::

::: exercise exr:mzes-variance-influence {level=1}
Ortalaması $\mu$ ve varyansı $\sigma^2$ olan bir dağılımda varyansın etki fonksiyonunu bulun. Varyansın büyük hata duyarlılığı nedir?
:::

::: exercise exr:mzes-gamma-shape {level=1}
Şekil parametresi $a$ ve ortalaması $\mu$ olan bir gama dağılımının varyansı $\mu^2/a$'dır. $(\mu, a)$'nın moment kestiricisi $\psi = \big( x - \mu, \, a (x - \mu)^2 - \mu^2 \big)$ için olan denklemleri çözer. $\sqrt n \, (\hat a_n - a) \Rightarrow N(0, 2 a (a + 1))$ olduğunu gösterin. $\mu = a$ için üçüncü ve dördüncü merkezî momentler $2a$ ve $3a^2 + 6a$'dır.
:::

::: exercise exr:mzes-runaway {level=1}
$\Theta = [0, \infty)$ olsun, $X$, her biri $\frac12$ olasılıkla $1$ ya da $-1$ olsun ve $m_\theta(x) = -\frac{\theta}{1 + \theta^2} + \frac{x \theta}{1 + \theta}$ olsun. $P_n m_\theta$'nın, tam olarak bir maksimum noktası olan $P m_\theta$'ya düzgün yakınsadığını gösterin. $P_n m_{\hat\theta_n} \ge \sup_\theta P_n m_\theta - \frac1n \lvert \bar X \rvert$ olsun. $P(\hat\theta_n \ge n - 1) \to \frac12$ olduğunu gösterin.
:::

::: exercise exr:mzes-mean-variance {level=2}
$P$'nin dördüncü momenti sonlu ve varyansı $\sigma^2 > 0$ olsun. Örneklemin (ortalama, varyans) çiftinin limit dağılımını @thm:mzes-asymptotic-normal ile bulun. Bu, normal modelin verdiği $N(0, I^{-1})$ dağılımıyla ne zaman uyuşur?
:::

::: exercise exr:mzes-uniform {level=2}
$(0, \theta]$ üzerinde $p_\theta = \frac1\theta$ ve başka yerde $0$ olsun; burada $\Theta = [a, b]$ ve $0 < a < \theta_0 < b$'dir.

1. En çok olabilirlik kestiricisinin tutarlı olduğunu @thm:mzes-wald ile gösterin.
2. Hangi klasik koşullar sağlanmaz? $n (\theta_0 - \hat\theta_n)$'nin limit dağılımını bulun.
:::

::: exercise exr:mzes-expectile {level=2}
$0 < \tau < 1$ olsun. Bir dağılımın $\tau$-ekspektili, $\lvert \tau - \mathbf{1}\{x < \theta\} \rvert \, (x - \theta)^2$'nin ortalamasının $e$ en alçak noktasıdır. Dağılımın varyansı sonlu bir $\sigma^2 > 0$ olsun ve $e$'de kütlesi olmasın. Örneklemin ekspektilinin limit dağılımını bulun. $\tau = 0.9$ ve $N(0, 1)$ için $e$'yi ve varyansı hesaplayın.
:::

::: exercise exr:mzes-mom-breakdown {level=2}
Büyüklüğü $b$ olan $K$ blokla ortalamaların ortancasının kırılma noktasını bulun. $n = 1008$ ve $K = 56$ için bu nedir?
:::

::: exercise exr:mzes-overdispersion {level=2}
Bir Poisson regresyonunda ortalama doğru olsun, ama $\phi > 0$ sabitiyle $\operatorname{Var}(y \mid x) = \phi \, E(y \mid x)$ olsun. Klasik koşulları varsayın. Doğru kovaryans matrisinin, olağan matrisin $\phi$ katı olduğunu gösterin. @ex:mzes-breaks için $\phi$'yi kestirin ve yeni standart hatayı sandviçle karşılaştırın.
:::

::: exercise exr:mzes-two-starts {level=2}
1. İki başlangıcın hataları $O_P(1/\sqrt n)$'dir. Klasik koşullar altında bunların tek adımlı kestiricileri arasındaki farkın $o_P(1/\sqrt n)$ olduğunu gösterin.
2. Ayrıca $\theta_0$ yakınında, $P L < \infty$ olmak üzere, $\lvert \dot\psi_\theta(x) - \dot\psi_{\theta'}(x) \rvert \le L(x) \lvert \theta - \theta' \rvert$ olsun. Hatası $o_P(n^{-1/4})$ olan bir başlangıcın yeterince iyi olduğunu gösterin.
:::

::: exercise exr:mzes-random-design {level=3}
$(z_i, e_i)$ çiftleri bağımsız ve aynı dağılımlı olsun ve $y_i = z_i^{\mathsf T} \beta_0 + e_i$ olsun. $z$ verildiğinde $e$'nin, $u = 0$'da sürekli olan bir $f(u \mid z) \le C$ yoğunluğu olsun ve ortancası $0$ olsun. $Q = E z z^{\mathsf T}$ sonlu ve $J = E f(0 \mid z) \, z z^{\mathsf T}$ tersinir olsun. Mutlak hatalarının toplamı en küçük olan kestiricinin limit dağılımını bulun.
:::

::: exercise exr:mzes-median-bias {level=3}
Sabit bir $\varepsilon \in (0, \frac12)$ için $\mathcal{Q}$, herhangi bir $G$ dağılımıyla $(1 - \varepsilon) \Phi + \varepsilon G$ biçimindeki dağılımların kümesi olsun. $b = \Phi^{-1} \big( \frac{1}{2(1 - \varepsilon)} \big)$ olsun.

1. $\mathcal{Q}$'daki her dağılımın her ortancasının $[-b, b]$'de olduğunu ve $b$'ye ulaşıldığını gösterin.
2. $T$, dağılımlardan sayılara, veriyle birlikte kayan bir dönüşüm olsun: $X$'in dağılımı $F$ ve $X + s$'nin dağılımı $F_s$ ise $T(F_s) = T(F) + s$'dir. $\sup_{F \in \mathcal{Q}} \lvert T(F) \rvert \ge b$ olduğunu gösterin. İpucu: hem $(1 - \varepsilon) N(b, 1) + \varepsilon G_1$ hem de $(1 - \varepsilon) N(-b, 1) + \varepsilon G_2$ olan bir dağılım bulun.
:::

::: exercise exr:mzes-huber-scale {level=3}
Bağımsız $Y_i$'lerin dağılımı aynı ve $0$ etrafında simetrik olmak üzere $X_i = \theta_0 + Y_i$ olsun. $\psi(u) = \max(-k, \min(k, u))$ olsun ve $\hat\sigma_n > 0$, bir $\sigma_0 > 0$ sayısı için $\hat\sigma_n - \sigma_0 = O_P(1/\sqrt n)$ olan herhangi bir kestirici olsun. $P(\lvert Y_1 \rvert = k \sigma_0) = 0$ ve $p = P(\lvert Y_1 \rvert < k \sigma_0) > 0$ olsun. $\sum_i \psi \big( (X_i - \theta)/\hat\sigma_n \big)$'nin $\hat\theta_n$ sıfırlarının limit dağılımının, bilinen $\sigma_0$ ölçeği için olanla aynı ve varyansının $E \min(Y_1^2, k^2 \sigma_0^2) / p^2$ olduğunu gösterin. Simetriyi nerede kullanıyorsunuz?
:::

::: exercise exr:mzes-mean-tail {level=4 source=catoni2012}
$n \ge 1$, $\sigma > 0$ ve $0 < \delta \le \frac12 \ln 2$ olsun.

1. Ortalaması $0$ ve varyansı $\sigma^2$ olan, en az $\delta$ olasılıkla $\lvert \bar X \rvert \ge \sigma / \sqrt{2 n \delta}$'yı sağlayan bir dağılım bulun.
2. $\delta \to 0$ için $2$ çarpanının yerine, $1$'e giden ve $n$'ye bağlı olmayan bir çarpan konabileceğini gösterin.
3. Varyansı sonlu olan bütün dağılımlar, bütün $n$ ve bütün küçük $\delta$ için $P \big( \lvert \bar X - \mu \rvert \le C \sigma \sqrt{\ln(1/\delta)/n} \big) \ge 1 - \delta$'yı sağlayan bir $C$ sabiti olmadığı sonucuna varın.
:::

::: exercise exr:mzes-coverage {level=2 compute=true}
@ex:mzes-gamma içindeki verileri $\theta_0 = 1$ ile $n = 20$, $50$ ve $200$ için simüle edin. Olağan $\bar X \pm 1.96 \, \bar X / \sqrt n$ aralığı $\theta_0$'ı hangi sıklıkta içerir, sandviçli aralık hangi sıklıkta içerir?
:::

::: exercise exr:mzes-lean {level=2 lean=true}
@thm:mzes-argmax teoremini kesin en yüksek noktalar için Lean'de ispatlayın. `tendstoInMeasure_iff_dist` ve `measure_mono` işe yarayan adlardır.

```lean
open MeasureTheory Filter

example {Ω Θ : Type*} [MeasurableSpace Ω] [PseudoMetricSpace Θ] {μ : Measure Ω}
    (M : Θ → ℝ) (Mn : ℕ → Ω → Θ → ℝ) (θ₀ : Θ) (est : ℕ → Ω → Θ) (Δ : ℕ → Ω → ℝ)
    (hΔ : ∀ n ω θ, |Mn n ω θ - M θ| ≤ Δ n ω)
    (hlim : TendstoInMeasure μ Δ atTop (fun _ => 0))
    (hsep : ∀ ε > 0, ∃ η > 0, ∀ θ, ε ≤ dist θ θ₀ → M θ ≤ M θ₀ - η)
    (hest : ∀ n ω, Mn n ω θ₀ ≤ Mn n ω (est n ω)) :
    TendstoInMeasure μ est atTop (fun _ => θ₀) := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Ayrılmış bir maksimumun neden yeterli olduğunu @fig:mzes-argmax ile açıklayın.
- **Tartışın.** Ötekilerden uzakta olan iki değeri ne zaman dışarıda bırakabilirsiniz ve okuyucuya ne söylemelisiniz?
- **Proje.** Çarpık veriler alın, örneğin gelirler. Ortalamayı, ortancayı ve Huber'in kestirimini standart hatalarıyla hesaplayın. Her biri neyi kestirir?
