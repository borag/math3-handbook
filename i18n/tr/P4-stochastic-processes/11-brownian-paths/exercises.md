---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/11-brownian-paths/exercises.md
source_hash: "3b01a880"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bpth-time-change {level=1}
$B$ bir Brown hareketi olsun.

1. $W_0 = 0$ ve $t > 0$ için $W_t = t B_{1/t}$ olsun. $\operatorname{Cov}(W_s, W_t)$'yi hesaplayın. $W$'nin $[0, 1]$ üzerindeki yolunu $B$'nin hangi değerleri belirler?
2. $0 \le t < 1$ için $X_t = (1 - t) \, B_{t/(1 - t)}$ olsun. $\operatorname{Cov}(X_s, X_t)$'yi hesaplayın ve $t \uparrow 1$ iken hemen hemen kesin olarak $X_t \to 0$ olduğunu gösterin.
3. $U_s = e^{-s/2} B_{e^s}$, $s \in \mathbb{R}$, sürecinin kovaryansının $e^{-\lvert s - t \rvert/2}$ olduğunu gösterin.
:::

::: exercise exr:bpth-level-sets {level=1}
1. $a$ bir gerçek sayı olsun. $\{t \ge 0 : B_t = a\}$ kümesinin Lebesgue ölçüsünün hemen hemen kesin olarak $0$ olduğunu gösterin.
2. $\varepsilon > 0$ olsun. $\{t \le 1 : \lvert B_t \rvert \le \varepsilon\}$'un beklenen Lebesgue ölçüsünün en çok $4 \varepsilon / \sqrt{2 \pi}$ olduğunu gösterin.
:::

::: exercise exr:bpth-absolute-increments {level=1}
$[0, t]$'yi uzunlukları $h_1, \ldots, h_n$ olan $n$ aralığa kesin ve $V$, bu $[u, v]$ aralıkları üzerinden $\lvert B_v - B_u \rvert$'lerin toplamı olsun.

1. $\mathbb{E}[V] = \sqrt{2/\pi} \, \sum_k \sqrt{h_k}$ ve $\operatorname{Var}(V) = (1 - \frac2\pi) \, t$ olduğunu gösterin.
2. $n$ sabit tutulursa ortalama hangi uzunluklar için en büyüktür?
3. $t = 1$ ve $n = 2^{20}$ eşit aralık için ortalamayı ve standart sapmayı hesaplayın.
:::

::: exercise exr:bpth-germ-past {level=2}
$s \ge 0$ ve $A \in \mathcal{F}_{s+}$ olsun. $\mathbb{P}(A \mathbin{\triangle} A') = 0$ olan bir $A' \in \mathcal{F}_s$ olayı bulunduğunu gösterin. @ex:bpth-instant örneğindeki olay için $A'$'yü bulun. *İpucu:* $\mathbf{1}_A - \mathbb{P}(A \mid \mathcal{F}_s)$'yi, $G$ yolun $s$'ye kadarki kısmına ve $H$ $s$'den sonraki artımlara bağlı olmak üzere, $G H$ çarpımlarına karşı sınayın.
:::

::: exercise exr:bpth-sqrt-crossings {level=2}
1. Hemen hemen kesin olarak, bütün gerçek $c$'ler ve bütün $\varepsilon > 0$ için birden, $B_t = c \sqrt t$ denkleminin $(0, \varepsilon)$'da bir çözümü olduğunu gösterin.
2. $\alpha > 0$ olsun. Aynı soruyu $B_t = c \, t^\alpha$ için yanıtlayın.
:::

::: exercise exr:bpth-add-function {level=2}
1. $f \colon [0, \infty) \to \mathbb{R}$ her $[0, T]$ üzerinde sınırlı değişimli olsun. Hemen hemen kesin olarak $B + f$'nin, uzunluğu pozitif olan hiçbir aralık üzerinde monoton olmadığını gösterin.
2. Aynısını her $f \colon [0, \infty) \to \mathbb{R}$ fonksiyonu için gösterin. *İpucu:* $B'$, $B$'nin bağımsız bir kopyası olsun ve $B - B'$'ye bakın.
:::

::: exercise exr:bpth-exceptional-set {level=2}
$E$, @cor:bpth-local-lil içindeki birinci üst limitin $1$ olmadığı $s > 0$ anlarının rastgele kümesi olsun.

1. Hemen hemen kesin olarak $E$'nin Lebesgue ölçüsünün $0$ olduğunu ve $(0, \infty)$'da yoğun olduğunu gösterin.
2. $s > 0$ sabit tutulsun. $h \downarrow 0$ iken $(B_s - B_{s-h}) / \sqrt{2 h \log \log (1/h)}$'nin üst limitini bulun.
:::

::: exercise exr:bpth-p-variation {level=2}
$p > 0$ olsun ve $V^p_n(t)$, $\lvert B_{k 2^{-n}} - B_{(k-1) 2^{-n}} \rvert^p$'nin $1 \le k \le 2^n t$ üzerinden toplamı olsun. Hemen hemen kesin olarak, $Z \sim N(0, 1)$ ile, bütün $t \ge 0$ için $2^{n(p/2 - 1)} V^p_n(t) \to t \, \mathbb{E} \lvert Z \rvert^p$ olduğunu gösterin. $p < 2$, $p = 2$ ve $p > 2$ için $V^p_n(1)$'e ne olur?
:::

::: exercise exr:bpth-tail {level=3}
$\mathcal{T} = \bigcap_{t > 0} \sigma(B_u : u \ge t)$ olsun.

1. $\mathcal{T}$'deki her olayın olasılığının $0$ ya da $1$ olduğunu gösterin.
2. @thm:bpth-lil teoremini kullanmadan, hemen hemen kesin olarak $\limsup_{t \to \infty} B_t / \sqrt t = \infty$ olduğunu ve $B$'nin istenildiği kadar büyük sıfırları olduğunu çıkarın.
3. $\{B_n > 0 \text{, sonsuz sayıda } n \text{ doğal sayısı için}\}$ olayı $\mathcal{T}$'de midir? Olasılığını bulun.
:::

::: exercise exr:bpth-modulus-intervals {level=3}
$0 \le a < b$ için $\omega_{a,b}(h)$, $\lvert t - s \rvert \le h$ olan $s, t \in [a, b]$ üzerinden en büyük $\lvert B_t - B_s \rvert$ olsun.

1. Sabit tutulan $a < b$ için hemen hemen kesin olarak $\omega_{a,b}(h) / g(h) \to 1$ olduğunu gösterin.
2. Hemen hemen kesin olarak bunun bütün gerçek $0 \le a < b$ için birden geçerli olduğunu gösterin.
3. $\sup_{t \ge 0} \lvert B_{t+h} - B_t \rvert / g(h)$, $1$'e yakınsar mı?
:::

::: exercise exr:bpth-lil-plane {level=3}
$B = (B^1, \ldots, B^d)$'nin koordinatları bağımsız Brown hareketleri olsun ve $\psi$, @eq:bpth-psi içindeki gibi olsun.

1. Hemen hemen kesin olarak, Öklid normuyla, $\limsup_{t \to \infty} \lvert B_t \rvert / \psi(t) = 1$ olduğunu gösterin.
2. Hemen hemen kesin olarak, bütün $v$ birim vektörleri için birden, $\limsup_{t \to \infty} \langle v, B_t \rangle / \psi(t) = 1$ olduğunu gösterin.
:::

::: exercise exr:bpth-distinct-maxima {level=3}
Hemen hemen kesin olarak şunları gösterin:

1. yolun farklı iki yerel maksimumunun değerleri farklıdır;
2. hiçbir yerel maksimumun ve hiçbir yerel minimumun değeri $0$ değildir;
3. her $t > 0$ sıfırında yol, $t$'nin her komşuluğunda iki işaretten de değerler alır.
:::

::: exercise exr:bpth-dvoretzky1961 {level=4 source=dvoretzky1961}
$S$ basit rastgele yürüyüş olsun ve bütün $i \le k \le j$ için $S_i \le S_k \le S_j$ ise $k$'ye $S_0, \ldots, S_N$'nin bir artış noktası deyin. $u_n = \mathbb{P}(S_1 \ge 0, \ldots, S_n \ge 0)$ olsun.

1. $1 / \sqrt{2(n+1)} \le u_n \le 1 / \sqrt{n + 1}$ olduğunu gösterin.
2. $f$ ve $g$, $n$ bağımsız hilesiz işaretin artan fonksiyonları olsun. $\mathbb{E}[fg] \ge \mathbb{E}[f] \, \mathbb{E}[g]$ olduğunu gösterin ve $\mathbb{P}(0 \le S_j \le S_l \text{, } 0 \le j \le l \text{ için}) \ge u_l^2$ olduğunu çıkarın.
3. $p_n$, $S_0, \ldots, S_{2n}$'nin bir $k \le n$ artış noktası olması olasılığı olsun. $n \ge 2$ için $p_n \le 8 / \log n$ olduğunu gösterin. *İpucu:* bunların ilkine bakın.
4. $T_0 = 0$ olsun ve $T_{m+1}$, $\lvert B_t - B_{T_m} \rvert = r$ olan ilk $t > T_m$ olsun. Güçlü Markov özelliğinin (Bölüm 12) şu sonucunu ispatsız kabul edin: $B_{T_m}/r$ değerleri basit bir rastgele yürüyüş oluşturur ve $T_{m+1} - T_m$ farkları bağımsızdır ve hepsinin dağılımı aynıdır. @prop:bpth-no-increase önermesini ispatlayın.
:::

::: exercise exr:bpth-levy1948 {level=4 source=levy1948}
$0 < \lambda < 1$ olsun, $J \subseteq [0, 1]$ dyadik bir aralık olsun ve $N_n$, $\lvert B_{(k+1) 2^{-n}} - B_{k 2^{-n}} \rvert \ge \lambda \, g(2^{-n})$ olan $[k 2^{-n}, (k+1) 2^{-n}] \subseteq J$ adımlarının sayısı olsun.

1. Hemen hemen kesin olarak $\frac1n \log_2 N_n \to 1 - \lambda^2$ olduğunu gösterin.
2. Hemen hemen kesin olarak, $\limsup_{h \downarrow 0} \lvert B_{t+h} - B_t \rvert / g(h) = 1$ olan $t \in [0, 1]$ anlarından oluşan yoğun bir küme bulunduğunu gösterin. *İpucu:* iç içe geçmiş bir aralık dizisi bulun.
3. Yerel yinelenmiş logaritma yasası bu anlarda ne söyler?
:::

::: exercise exr:bpth-compute {level=2 compute=true}
$[0, 1]$ üzerinde $2^{20}$ adımlı beş Brown yolu simüle edin.

1. $k = 4, \ldots, 20$ olmak üzere $h = 2^{-k}$ için ızgara anları üzerinden $M(h) / g(h)$'yi hesaplayın.
2. $k = 20$ için oranın $1$'den büyük olmasının kesin olasılığını bulun. Bunu yollarınızla karşılaştırın.
:::

::: exercise exr:bpth-lean {level=2 lean=true}
Mathlib'de `IsBrownianReal B P`, anları `ℝ≥0`'da olan `B` sürecinin, yolları hemen hemen kesin olarak sürekli olan bir Brown hareketi olduğunu söyler. $c > 0$ için $c^{-1/2} B_{ct}$'nin bir Brown hareketi olduğunu ve $3 B_{t/9}$'un da bir Brown hareketi olduğunu ispatlayın.

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) (c : ℝ≥0) (hc : c ≠ 0) :
    IsBrownianReal (fun t ω ↦ (√c)⁻¹ * B (c * t) ω) P := by
  sorry

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) :
    IsBrownianReal (fun t ω ↦ 3 * B (t / 9) ω) P := by
  sorry
```
:::

::: exercise exr:bpth-median {level=2}
$m_n$, $Z_k \sim N(0, 1)$ olmak üzere $n$ bağımsız $\lvert Z_k \rvert$ değişkeninin en büyüğünün medyanı olsun.

1. $n \, \mathbb{P}(\lvert Z_1 \rvert > m_n) \to \log 2$ olduğunu gösterin.
2. $m_n^2 = 2 \log n - \log \log n + O(1)$ olduğunu gösterin ve $m_n / \sqrt{2 \log n} = 1 - \frac{\log \log n}{4 \log n} + O(\frac{1}{\log n})$ olduğunu çıkarın.
3. Bunu $n = 2^{20}$ için @ex:bpth-disjoint örneğinin sayılarıyla karşılaştırın.
:::

::: exercise exr:bpth-sparse-lil {level=3}
$t_n = 2^{2^n}$ olsun.

1. Hemen hemen kesin olarak $\limsup_{n \to \infty} B_{t_n} / \sqrt{2 t_n \log n} = 1$ olduğunu gösterin.
2. Hemen hemen kesin olarak $B_{t_n} / \psi(t_n) \to 0$ olduğunu çıkarın. Bu neden @thm:bpth-lil ile çelişmez?
:::
