---
title: Alıştırmalar
source: content/P3-probability-theory/12-markov-processes/exercises.md
source_hash: "cccc3ca6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mkv-ar1-square {level=1}
$P$, @ex:mkv-ar1 içindeki AR(1) zincirinin çekirdeği olsun ve $f(y) = y^2$, $g(y) = y^4$ olsun.

1. $Pf(x) = a^2 x^2 + 1$ eşitliğini $n$ kez uygulayarak $P^n f$ değerini bulun ve sonucu $P^n(x, \cdot)$ dağılımıyla kontrol edin.
2. $Pg$ değerini bulun.
:::

::: exercise exr:mkv-no-arrival {level=1}
$(N_t)$, oranı $\lambda$ olan bir Poisson süreci olsun ve $s, t > 0$ sabit olsun.

1. $[s, s + t]$ aralığında hiç varış olmaması olasılığını bulun.
2. $t \to 0$ iken $\mathbb{P}(N_t \ge 2) / t \to 0$ olduğunu gösterin.
:::

::: exercise exr:mkv-order-mean {level=1}
$N_t = n$ verildiğinde, $k = 1, \ldots, n$ için $\mathbb{E}[T_k]$ değerini bulun.
:::

::: exercise exr:mkv-two-state-q {level=1}
Bir makine $\operatorname{Exp}(\alpha)$ dağılımlı bir süre çalışır, sonra $\operatorname{Exp}(\beta)$ dağılımlı bir sürede onarılır ve bu böyle sürer. Çalışma durumu $0$ olmak üzere, $\{0, 1\}$ üzerindeki Q-matrisini yazın. Sıçrama matrisini ve durağan dağılımı bulun.
:::

::: exercise exr:mkv-ar1-stationary {level=2}
@ex:mkv-ar1 içindeki AR(1) zincirinde, $\lvert a \rvert < 1$ için $\pi = \mathcal{N}(0, 1/(1 - a^2))$ olsun.

1. @thm:chf-levy-continuity yardımıyla, her $x$ için $P^n(x, \cdot)$ dağılımının $\pi$'ye zayıf yakınsadığını gösterin.
2. $\pi$'nin tek durağan dağılım olduğunu çıkarın.
3. $a = 1$ için durağan dağılım olmadığını gösterin.
:::

::: exercise exr:mkv-superposition-race {level=2}
$N^1$ ve $N^2$, oranları $\lambda_1$ ve $\lambda_2$ olan bağımsız Poisson süreçleri olsun. $N^2$'nin ilk varışından önce $N^1$'in varış sayısı $K$ için $r = \lambda_1 / (\lambda_1 + \lambda_2)$ olmak üzere $\mathbb{P}(K = k) = r^k (1 - r)$, $k \ge 0$ olduğunu gösterin.
:::

::: exercise exr:mkv-two-state-exp {level=2}
@exr:mkv-two-state-q içindeki Q-matrisi için $Q^2 = -(\alpha + \beta) Q$ olduğunu gösterin. Buradan
$$ e^{tQ} = I + \frac{1 - e^{-(\alpha + \beta) t}}{\alpha + \beta} Q , $$
eşitliğini çıkarın ve $P_{00}(t)$ ile limitini bulun.
:::

::: exercise exr:mkv-mm1-line {level=2}
$\rho < 1$ olan M/M/1 kuyruğunda, $L_q$ hizmet alan müşteri hariç, bekleyen müşterilerin durağan ortalama sayısı olsun. $L_q$ değerini ve hizmet başlamadan önceki ortalama bekleme süresi $W_q$ değerini bulun. $L_q = \lambda W_q$ olduğunu kontrol edin ve ikisini de $\lambda = 2$ ve $\mu = 3$ için hesaplayın.
:::

::: exercise exr:mkv-expected-exit {level=2}
Yukarı adım olasılığı $p = 0.4$ olan, $\{0, \ldots, 6\}$ üzerindeki yürüyüş için $A = \{0, 6\}$ olmak üzere $g(i) = \mathbb{E}_i[H_A]$ olsun. @prop:mkv-chain-martingale önermesini kullanarak, $g(0) = g(6) = 0$ olan ve $\{1, \ldots, 5\}$ üzerinde $g - Pg = 1$ koşulunu sağlayan sınırlı bir $g$ fonksiyonunun bu ortalamaya eşit olduğunu gösterin. $g$ fonksiyonunu ve $g(3)$ değerini bulun.
:::

::: exercise exr:mkv-inspection-limit {level=2}
@prop:mkv-inspection içindeki gibi $L_t$, $t$ anını kapsayan boşluk olsun ve $g(x) = \lambda e^{-\lambda x}$ tipik bir boşluğun yoğunluğu olsun.

1. $t \to \infty$ iken $L_t$'nin, yoğunluğu $\lambda^2 x e^{-\lambda x}$ olan dağılıma dağılımda yakınsadığını gösterin.
2. Bu limit yoğunluğunun $x g(x) / \int_0^\infty y g(y) \, dy$ ifadesine eşit olduğunu gösterin ve $x$ çarpanını açıklayın.
:::

::: exercise exr:mkv-restart-route {level=3}
$S$ sayılabilir olsun ve $\tau$, bir $B$ kümesinin ilk ulaşma zamanı $H_B$ gibi bir durma zamanı olsun. $\tau$ için güçlü Markov özelliğini, kanonik uzay kullanmadan, P1, @prop:markov-restart önermesinden ispatlayın: $A \in \mathcal{F}_\tau$ ve $y, z_1, \ldots, z_m$ durumları için şunu gösterin:
$$ \mathbb{P}(A, \tau < \infty, X_\tau = y, X_{\tau + i} = z_i \text{ şu değerler için: } 1 \le i \le m) = \mathbb{P}(A, \tau < \infty, X_\tau = y) \, \mathbb{P}_y(X_i = z_i \text{ şu değerler için: } 1 \le i \le m) . $$
:::

::: exercise exr:mkv-grid-route {level=3}
Bu alıştırma @thm:mkv-poisson-increments teoremini, P1, Bölüm 5'teki Bernoulli ızgarasından ikinci bir yolla ispatlar. $m \ge 1$ için her $((j-1)/m, j/m]$ diliminde başarı olasılığı $\lambda / m$ olan bir madenî para atın. $N^{(m)}_t$, $[0, t]$ içindeki dilimlerdeki başarıları saysın ve $T^{(m)}_n$, $n$. başarının diliminin sağ ucu olsun.

1. $0 = t_0 < t_1 < \cdots < t_k$ için $N^{(m)}$ artımlarının, bağımsız $\operatorname{Poisson}(\lambda (t_i - t_{i-1}))$ değişkenlerine dağılımda yakınsadığını gösterin (P1, @thm:poisson-limit).
2. Her $K$ için $(T^{(m)}_1, \ldots, T^{(m)}_K)$ vektörünün, @eq:mkv-gaps içindeki $(T_1, \ldots, T_K)$ varış zamanlarına dağılımda yakınsadığını gösterin.
3. @thm:wconv-portmanteau teoremiyle, @eq:mkv-gaps ile kurulan süreç için @def:mkv-poisson-process tanımının 2. ve 3. maddelerini çıkarın.
:::

::: exercise exr:mkv-colouring {level=3}
Boyama teoremini ispatlayın. Oranı $\lambda$ olan bir Poisson sürecinin her noktası, $p_1, \ldots, p_m$ olasılıklarıyla ve bağımsız olarak $m$ renkten birini alır. $m$ rengin noktalarının, oranları $p_1 \lambda, \ldots, p_m \lambda$ olan bağımsız Poisson süreçleri oluşturduğunu gösterin.
:::

::: exercise exr:mkv-finite-queue {level=3}
1. $Q$, sonlu bir $S$ kümesi üzerinde bir Q-matrisi olsun ve $\pi Q = 0$ olsun. Her $C \subseteq S$ için $C$'den çıkan akışın içeri giren akışa eşit olduğunu gösterin: $\sum_{x \in C, \, y \notin C} \pi(x) q(x, y) = \sum_{x \notin C, \, y \in C} \pi(x) q(x, y)$. Buradan $C = \{0, \ldots, k\}$ alarak @prop:mkv-birth-death-stationary önermesini $\{0, \ldots, N\}$ üzerinde çıkarın.
2. M/M/1/N kuyruğu, sistemde $N$ müşteri bulan müşterileri geri çevirir. Durağan dağılımı $\pi_N$'yi, bir varışı geri çevirmesinin durağan olasılığını ve $\rho < 1$ için $N \to \infty$ iken $\pi_N$'nin limitini bulun. $\lambda = \mu$ olduğunda dağılım nedir?
:::

::: exercise exr:mkv-erlang1909 {level=4 source=erlang1909}
Erlang'ın 1909 tarihli telefon görüşmeleri makalesini okuyun. Görüşme zamanları hakkında neyi varsayıyor ve bir aralıktaki görüşme sayısı hakkında neyi ispatlıyor? Sonucunu @def:mkv-poisson-process ve @thm:mkv-poisson-increments ile yeniden ifade edin.
:::

::: exercise exr:mkv-kolmogorov1931 {level=4 source=kolmogorov1931b}
Kolmogorov'un 1931 tarihli makalesi sürekli zamanlı süreçleri geçiş fonksiyonlarıyla kurar. Makaledeki ileri ve geri denklemleri bulun ve onları @prop:mkv-forward-backward ile karşılaştırın. Geçiş fonksiyonlarına hangi koşulları koyuyor?
:::

::: exercise exr:mkv-gillespie-compute {level=2 compute=true}
`examples/P3/markov` içindeki `Gillespie`, `TimeFractions` ve `Stationary` fonksiyonlarını @eq:mkv-q3 Q-matrisiyle kullanın.

1. Zinciri $1$ durumundan (Go'da indeks $0$) $T = 10^4$ anına kadar $1$ ile $5$ arasındaki tohumlarla çalıştırın ve zaman oranlarını $\pi$ ile karşılaştırın.
2. Birim zamandaki sıçrama sayısını sayın ve $\sum_x \pi(x) q(x)$ ile karşılaştırın.
3. Birinci maddeyi $T = 10^2$, $10^3$ ve $10^5$ ile tekrarlayın. En büyük hata $T$ ile nasıl değişiyor?
:::

::: exercise exr:mkv-lean-poisson-sum {level=2 lean=true}
Mathlib, iki bağımsız Poisson değişkeninin toplamının Poisson olduğunu `ProbabilityTheory.IndepFun.hasLaw_add_poissonMeasure` ile ispatlar. @prop:mkv-superposition gereğince bu, birleştirilmiş iki sürecin $1$ anındaki sayımıdır. Oranları $2$ ve $3$ olan durumu ispatlayın.

```lean
open MeasureTheory ProbabilityTheory Real
open scoped NNReal Nat

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {X Y : Ω → ℕ}
    (hXY : IndepFun X Y P) (hX : HasLaw X Po(2) P) (hY : HasLaw Y Po(3) P) (k : ℕ) :
    P.real {ω | X ω + Y ω = k} = exp (-5) * 5 ^ k / k ! := by
  sorry
```
:::
