---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/12-continuous-martingales/exercises.md
source_hash: "26a2e8aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ctm-max-numbers {level=1}
$M_t = \max_{s \le t} B_s$ için $\mathbb{P}(M_1 > 1)$, $\mathbb{P}(M_4 > 1)$ ve $\mathbb{P}(M_1 > 1 \mid B_1 = 0)$ olasılıklarını hesaplayın.
:::

::: exercise exr:ctm-exit-numbers {level=1}
$X_t = B_t + t$ olsun. $0$ başlangıcı için $X$'in $(-1, 2)$'den ortalama çıkış zamanını bulun ve sürüklenme olmadan elde edilen ortalamayla karşılaştırın.
:::

::: exercise exr:ctm-one-martingale {level=1}
$\mu \ne 0$ ile $B_t + \mu t$'nin $-b$'den önce $a$'ya ulaşma olasılığını tek bir martingalden türetin. Martingal sabit hâle geldiği hâlde $\mu \to 0$ sonuçta neden zararlı değildir? $\mu$'nün iki işareti için de $b \to \infty$ limitlerini bulun.
:::

::: exercise exr:ctm-hitting {level=2}
$X$, $\mathbb{R}^d$'de sürekli yolları olan uyarlanmış bir süreç olsun.

1. $G$, $\emptyset \ne G \ne \mathbb{R}^d$ olan açık bir küme olsun ve $F_n$, $G$'nin tümleyenine uzaklığı en az $\frac1n$ olan noktaların kümesi olsun. $T_{F_n} \downarrow T_G$ olduğunu gösterin. @prop:ctm-hitting-times önermesinin 2. maddesini 1. maddesinden türetin.
2. $\Omega$, $0$ anındaki değeri $0$ olan sürekli yolların uzayı olsun ve $X_t(w) = w(t)$, $\mathcal{F}_t = \sigma(X_u : u \le t)$ olsun. $T_{(1, \infty)}$'un $(\mathcal{F}_t)$ için bir durma zamanı olmadığını gösterin.
:::

::: exercise exr:ctm-drift-passage {level=2}
$\mu > 0$, $X_t = B_t + \mu t$ ve, $a > 0$ olmak üzere, $T = \inf\{t : X_t = a\}$ olsun.

1. $\mathbb{E}[T] = a/\mu$ olduğunu gösterin.
2. $\lambda \ge 0$ için $\mathbb{E}[e^{-\lambda T}] = e^{-a(\sqrt{\mu^2 + 2 \lambda} - \mu)}$ olduğunu gösterin.
3. $\operatorname{Var}(T)$'yi bulun.
:::

::: exercise exr:ctm-maximum-process {level=2}
1. $\mathbb{E}[M_t]$ ve $\operatorname{Var}(M_t)$ değerlerini bulun.
2. Yola $t$'den geriye doğru bakarak, sabit tutulan her bir $t$ için $M_t - B_t$'nin dağılımının $\lvert B_t \rvert$'nin dağılımı olduğunu gösterin.
3. $\mathbb{E}[M_t (M_t - B_t)]$ değerini hesaplayın. $M_t$ ile $M_t - B_t$ bağımsız mıdır?
:::

::: exercise exr:ctm-cauchy {level=2}
1. $T, T'$ bağımsız olsun ve dağılımları $T_1$'in dağılımı olsun. $\frac14 (T + T')$'nün dağılımının $T_1$'in dağılımı olduğunu gösterin. $n$ bağımsız kopyanın ortalaması $n \to \infty$ iken ne yapar?
2. $(X, Y)$, başlangıcı $0$ olan bir düzlemsel Brown hareketi ve $T_a = \inf\{t : X_t = a\}$ olsun. $Y_{T_a}$'nın yoğunluğunun $\frac{a}{\pi (a^2 + y^2)}$ olduğunu gösterin.
:::

::: exercise exr:ctm-next-zero {level=2}
1. $0 < s < t$ için $\mathbb{P}(B \text{'nin } [s, t] \text{ üzerinde sıfırı yoktur}) = \frac2\pi \arcsin \sqrt{s/t}$ olduğunu gösterin.
2. $d_1 = \inf\{t \ge 1 : B_t = 0\}$ olsun. $1/d_1$'in dağılımını ve $\mathbb{E}[d_1]$'i bulun. $d_1$ bir durma zamanı mıdır?
:::

::: exercise exr:ctm-optional-ui {level=3}
Bütün süreçlerin yolları sağdan süreklidir.

1. $M$, limiti $M_\infty$ olan düzgün integrallenebilir bir martingal olsun ve $\sigma \le \tau$, $(\mathcal{F}_{t+})$ için, değerleri $[0, \infty]$'da olan durma zamanları olsun. Hemen hemen kesin olarak $\mathbb{E}[M_\tau \mid \mathcal{F}_{\sigma+}] = M_\sigma$ olduğunu gösterin.
2. $X$ uyarlanmış ve integrallenebilir olsun ve $(\mathcal{F}_t)$ için, en çok iki değer alan her $\tau$ durma zamanı için $\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$ olsun. $X$'in bir martingal olduğunu gösterin.
:::

::: exercise exr:ctm-not-strong {level=3}
$\xi$, hızı $1$ olan üstel bir değişken olsun ve $X_t = \max(t - \xi, 0)$, doğal filtrasyonuyla birlikte alınsın.

1. $s < t$ için, $\mathcal{F}_s$ verildiğinde $X_t$'nin koşullu dağılımının yalnızca $X_s$'ye bağlı olduğunu gösterin ve bu dağılımı bulun.
2. $\xi$'nin $(\mathcal{F}_{t+})$ için bir durma zamanı olduğunu ve $X$'in $\xi$ anında $X_\xi$ durumundan yeniden başlamadığını gösterin.
3. @thm:ctm-strong-markov ispatının hangi adımı $X$ için geçersizdir?
:::

::: exercise exr:ctm-two-levels {level=3}
$a, b > 0$ olsun ve $T$, $T_a$'dan sonra $B$'nin $-b$ olduğu ilk zaman olsun.

1. $T$'nin dağılımının $T_{2a+b}$'nin dağılımı olduğunu güçlü Markov özelliğiyle ve bir yansıtmayla gösterin.
2. $2 \, \mathbb{P}(M_t \ge a) - 2 \, \mathbb{P}(M_t \ge 3a) \le \mathbb{P}(\max_{s \le t} \lvert B_s \rvert \ge a) \le 2 \, \mathbb{P}(M_t \ge a)$ olduğunu gösterin.
3. $a = t = 1$ için iki sınırı da verin.
:::

::: exercise exr:ctm-closest {level=3}
$B$, $\mathbb{R}^d$'de başlangıcı $x \ne 0$ olan bir Brown hareketi olsun.

1. $d = 3$ olsun. $\inf_t \lvert B_t \rvert / \lvert x \rvert$'in $(0, 1)$ üzerinde düzgün dağılımlı olduğunu gösterin.
2. $d = 2$ ve $0 < r < \lvert x \rvert$ olsun. O zaman hemen hemen kesin olarak $S_r < \infty$'dur. $\mathbb{E}_x[S_r] = \infty$ olduğunu gösterin.
3. $d = 2$ olsun. Hemen hemen kesin olarak $\liminf_t \lvert B_t \rvert = 0$ ve $\limsup_t \lvert B_t \rvert = \infty$ olduğunu gösterin.
:::

::: exercise exr:ctm-hunt {level=4 source=hunt1956}
1. Hunt'ın, makalesinde [@hunt1956] rastgele bir zamandaki Markov özelliğini nasıl ifade ettiğine bakın. Hangi zamanlara izin verir ve hangi σ-cebir geçmiştir?
2. $X$, bütün yolları càdlàg olan bir Lévy süreci olsun ve $\tau < \infty$, $X$'in $(\mathcal{F}_{t+})$ filtrasyonu için bir durma zamanı olsun. $(X_{\tau + t} - X_\tau)_{t \ge 0}$'ın dağılımının $X$'in dağılımı olduğunu ve $\mathcal{F}_{\tau+}$'dan bağımsız olduğunu gösterin.
3. Hızı $1$ olan bir $(N_t)$ Poisson sürecinin ilk sıçraması $J$'dedir. 2. madde $\tau = J$'de ne söyler? $1$ anından önceki son sıçramada neden hiçbir şey söylemez?
:::

::: exercise exr:ctm-kakutani {level=4 source=kakutani1944}
$U$ düzlemde sınırlı bir bölge, $\tau$ çıkış zamanı ve $A \subseteq \partial U$ bir Borel kümesi olsun. $z \in U$ için $\omega(z) = \mathbb{P}_z(B_\tau \in A)$ alın.

1. $\omega$'nın, $U$'nun içindeki, merkezi $z$ olan her kapalı diskten $\sigma$ çıkış zamanı için $\omega(z) = \mathbb{E}_z[\omega(B_\sigma)]$ eşitliğini sağladığını ve $\omega$'nın sürekli olduğunu gösterin.
2. $\omega$'nın ya $U$'nun tamamında $0$ ya da $U$'nun tamamında pozitif olduğunu gösterin.
3. $r < \lvert z \rvert < R$ dairesel halkası ve $A$ iç çemberi için $\omega$'yı bulun. $r \to 0$ iken ne olur?
4. Kakutani'nin makalesine [@kakutani1944] bakın. Bölge hakkında ne varsayar?
:::

::: exercise exr:ctm-compute {level=2 compute=true}
@alg:ctm-last-zero ile $100$ adımlı $10^5$ yol simüle edin. Son sıfırın on sınıftaki histogramını arksinüs yasasıyla karşılaştırın. Sonra `Crosses` çağrısını kaldırın ve yalnızca ızgara anları arasındaki işaret değişimlerini sayın. Sınıflar hangi yönde değişir ve neden?
:::

::: exercise exr:ctm-lean {level=2 lean=true}
$B$ bir Brown hareketi ise $-B$'nin de bir Brown hareketi olduğunu Lean'de ispatlayın. Mathlib'de `IsBrownianReal` yüklemi ve bunun için bir lemma vardır.

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) :
    IsBrownianReal (-B) P := by
  sorry
```
:::

::: exercise exr:ctm-enlarge {level=2}
$M$, $(\mathcal{F}_t)$ için bir martingal olsun ve bütün yolları sağdan sürekli olsun. $M$'nin $(\mathcal{F}_{t+})$ için ve @sec:ctm-filtrations kısmındaki genişletilmiş $(\bar{\mathcal{F}}_t)$ filtrasyonu için de bir martingal olduğunu gösterin. Demek ki böyle bir martingal için olağan koşulların hiçbir maliyeti yoktur.
:::

::: exercise exr:ctm-second-moment {level=2}
$d = 1$, $a, b > 0$ ve $\tau = \inf\{t : B_t \notin (-b, a)\}$ olsun.

1. $B_t^4 - 6 t B_t^2 + 3 t^2$'nin bir martingal olduğunu, üstel martingalle ya da momentlerle gösterin.
2. $a = b$ için $\mathbb{E}[\tau^2] = \frac53 a^4$ eşitliğini türetin ve $\operatorname{Var}(\tau)$'yu bulun.
:::
