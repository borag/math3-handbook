---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/10-brownian-construction/exercises.md
source_hash: "7e3ae698"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bmc-moments {level=1}
$B$ bir Brown hareketi ve $\alpha > 0$ olsun.

1. $B_t - B_s$ artımının karakteristik fonksiyonu $e^{-\lvert t - s \rvert u^2/2}$'dir. Dördüncü ve altıncı momenti onun kuvvet serisinden okuyun.
2. $\mathbb{E} \lvert B_t - B_s \rvert^3 = 2 \sqrt{2/\pi} \; \lvert t - s \rvert^{3/2}$ olduğunu gösterin.
3. $\mathbb{E} \lvert B_t - B_s \rvert^\alpha$, hangi $\alpha$'lar için en az bir $\beta > 0$ ile @eq:bmc-moment koşulunu sağlar? Bu hangi Hölder mertebelerini verir?
:::

::: exercise exr:bmc-rational-shift {level=1}
$B$ her yolu sürekli olan bir Brown hareketi, $V$, $[0, 1]$ üzerinde düzgün ve $B$'den bağımsız olsun; $t - V$ rasyonelse $B'_t = B_t + 1$, değilse $B'_t = B_t$ olsun.

1. $B'$'nün $B$'nin bir modifikasyonu olduğunu gösterin.
2. $B'$'nün hiçbir yolunun hiçbir anda sürekli olmadığını gösterin.
:::

::: exercise exr:bmc-planar-angle {level=1}
$B$ düzlemsel bir Brown hareketi, $\theta$ bir açı ve
$$ W^1_t = B^1_t \cos \theta - B^2_t \sin \theta , \qquad W^2_t = B^1_t \sin \theta + B^2_t \cos \theta . $$

1. $W^1$ ve $W^2$'nin kovaryanslarını hesaplayın ve $W$'nin düzlemsel bir Brown hareketi olduğu sonucuna varın.
2. $W^1$ süreci hangi $\theta$'lar için $B^1$'den bağımsızdır?
3. $B_1$'in birim diskte bulunma olasılığını bulun.
:::

::: exercise exr:bmc-small-index {level=1}
$X$, indeksi $H = 0.1$ olan kesirli Brown hareketi olsun.

1. @thm:bmc-kolmogorov-chentsov teoreminin sürekli bir modifikasyon verdiği mertebesi çift sayı olan en küçük moment hangisidir? Bu hangi mertebeleri verir?
2. $0.05$ mertebesini elde etmek için mertebesi çift sayı olan hangi moment gerekir?
3. $[0, 1]^2$ üzerindeki merkezlenmiş bir Gauss alanı için $\mathbb{E}(X_t - X_s)^2 = \lvert t - s \rvert^{0.2}$'dir. Birinci soruyu onun için yanıtlayın.
:::

::: exercise exr:bmc-left-limits {level=2}
$N$, hızı $1$ olan ve yolları sonsuz sayıda sıçraması bulunan sağdan sürekli basamak fonksiyonları olan bir Poisson süreci olsun; $t > 0$ için $N_{t-} = \lim_{s \uparrow t} N_s$ ve $N_{0-} = N_0 = 0$ olsun.

1. $(N_{t-})$'nin $N$'nin bir modifikasyonu olduğunu ve iki sürecin ayırt edilemez olmadığını gösterin.
2. $X$ ve $Y$, $[0, \infty)$ üzerinde birbirinin modifikasyonu olsun ve ikisinin de hemen hemen bütün yolları $(0, \infty)$ üzerinde soldan sürekli olsun. Bunların ayırt edilemez olduğunu gösterin. Hangi adım $0$ anını kullanır?
:::

::: exercise exr:bmc-scaling {level=2}
$0 < \gamma < \frac12$ olsun, $B$'nin her yolu sürekli olsun ve $L_T$, $\lvert B_t - B_s \rvert / \lvert t - s \rvert^\gamma$'nın $0 \le s < t \le T$ üzerinden supremumu olsun.

1. $L_T$'nin dağılımının $T^{1/2 - \gamma} L_1$'inki olduğunu gösterin.
2. Hemen hemen kesin olarak $B$'nin bütün $[0, \infty)$ üzerinde $\gamma$ mertebesinden Hölder sürekli olmadığını gösterin.
:::

::: exercise exr:bmc-linear-image {level=2}
$B$ bir $d$ boyutlu Brown hareketi ve $A$ bir $k \times d$ matris olsun.

1. $AB$'nin artımlarının bağımsız olduğunu ve $A B_t - A B_s \sim N(0, (t - s) A A^{\mathsf T})$ olduğunu gösterin. $AB$ ne zaman bir $k$ boyutlu Brown hareketidir?
2. $\rho \in [-1, 1]$ için, aynı uzay üzerinde, $\operatorname{Cov}(X_s, Y_t) = \rho \min(s, t)$ olan iki $X$ ve $Y$ Brown hareketi bulun.
3. $(\lvert x + B_t \rvert)_{t \ge 0}$ sürecinin dağılımının $x \in \mathbb{R}^d$'ye yalnızca $\lvert x \rvert$ yoluyla bağlı olduğunu gösterin.
:::

::: exercise exr:bmc-path-functions {level=2}
$C = C[0, \infty)$, @eq:bmc-path-metric metriğiyle olsun.

1. $m(w) = \max_{0 \le t \le 1} w(t)$'nin $C$ üzerinde sürekli olduğunu gösterin.
2. $a > 0$ için, $\inf \emptyset = \infty$ olmak üzere, $T_a(w) = \inf \{t \ge 0 : w(t) = a\}$ olsun. $T_a$'nın $\{w : w(0) = 0\}$ üzerinde $\mathcal{C}$-ölçülebilir olduğunu ve orada sürekli olmadığını gösterin.
3. $H_\gamma$, $[0, 1]$ üzerinde $\gamma$ mertebesinden Hölder sürekli olan $w \in C$'lerin kümesi olsun. $H_\gamma$'nın kapalı kümelerin sayılabilir bir birleşimi olduğunu gösterin. Farklı $\gamma > 0$'lar için $\mathbb{W}(H_\gamma)$ nedir?
:::

::: exercise exr:bmc-sheet-boxes {level=2}
$X$, $[0, 1]^2$ üzerinde yolları sürekli olan Brown örtüsü olsun.

1. $x \le x'$ ve $y \le y'$ için $\Delta = X_{(x', y')} - X_{(x, y')} - X_{(x', y)} + X_{(x, y)}$ olsun. $\Delta$'nın dağılımının $N(0, (x' - x)(y' - y))$ olduğunu gösterin. Ortak iç noktası olmayan kutular için bu değişkenlerin bağımsız olduğunu gösterin.
2. $u \mapsto X_{(u, u)}$'nun dağılımının, bir $B$ Brown hareketi için, $[0, 1]$ üzerinde $u \mapsto B_{u^2}$'ninki olduğunu gösterin.
:::

::: exercise exr:bmc-coefficients {level=2}
$B$, $[0, 1]$ üzerinde her yolu sürekli olan bir Brown hareketi olsun. $\xi_0 = B_1$ ve $k \ge 1$ için $\xi_k = \sqrt2 \, k \pi \int_0^1 (B_t - t B_1) \sin(k \pi t) \, dt$ olsun.

1. $\xi_0, \xi_1, \ldots$'in bağımsız $N(0, 1)$ değişkenleri olduğunu gösterin. Gauss vektörlerinin dağılımda limitlerinin Gauss vektörü olduğunu kullanabilirsiniz.
2. Katsayıları bunlar olan Wiener serisinin toplamının hemen hemen kesin olarak $B$ olduğunu gösterin.
:::

::: exercise exr:bmc-holder-moments {level=3}
$X$, $[0, 1]$ üzerinde $C$ sabitiyle @eq:bmc-moment koşulunu sağlasın, $0 < \gamma < \beta/\alpha$ olsun ve $L$, $\tilde X$'in $[0, 1]$ üzerinde $\gamma$ mertebesinden en küçük Hölder sabiti olsun.

1. $A$ yalnızca $\alpha$, $\beta$ ve $\gamma$'ya bağlı olmak üzere, $\mathbb{E}[L^\alpha] \le A \, C$ olduğunu gösterin.
2. $X = B$ ve $\gamma < \frac12$ olsun. Her $p > 0$ için $\mathbb{E}[L^p] < \infty$ olduğunu gösterin ve $\max_{0 \le t \le 1} \lvert B_t \rvert$'nin bütün momentlerinin var olduğu sonucunu çıkarın.
:::

::: exercise exr:bmc-fbm-rough {level=3}
$X$, indeksi $H \in (0, 1)$ olan, yolları sürekli kesirli Brown hareketi olsun.

1. $a \ge 0$, $\gamma > H$ ve $L > 0$'ı sabitleyin. $\lvert X_{a+h} - X_a \rvert \le L h^\gamma$ olasılığının $h \downarrow 0$ iken $0$'a yakınsadığını gösterin.
2. Hemen hemen kesin olarak yolun, uzunluğu pozitif olan hiçbir aralık üzerinde $H$'nin üstündeki bir mertebeden Hölder sürekli olmadığını gösterin. $H = \frac12$ için @prop:bmc-not-holder ispatıyla karşılaştırın.
3. $Q_n$, $[0, 1]$'deki $D_n$ ızgarası üzerinde adımların karelerinin toplamı olsun. $\mathbb{E}[Q_n]$'yi bulun. $n \to \infty$ iken ona ne olur?
:::

::: exercise exr:bmc-series-speed {level=3}
$S_m(t)$, Wiener serisinin $m$ sinüslü kısmi toplamı ve $\lVert \cdot \rVert$, $[0, 1]$ üzerinden supremum olsun.

1. $\gamma < \frac12$ olsun. Hemen hemen kesin olarak, bütün büyük $m$'ler için $\lVert B - S_m \rVert \le m^{-\gamma}$ olduğunu gösterin. İpucu: ispatın 2. ve 3. adımlarında $\gamma < \delta < \frac12$ ile $2^{-n \delta}$ düzeyini kullanın.
2. $\gamma > \frac12$ olsun. Bu sınırın hemen hemen kesin olarak sonsuz sayıda $m$ için bozulduğunu gösterin. $t = \frac12$'ye bakın.
:::

::: exercise exr:bmc-log-field {level=3}
$d \ge 2$ olsun, $U$, $[0, 1]^d$ üzerinde düzgün olsun ve $0 < r \le \sqrt d$ için $\varphi(r) = \ln(1 + \ln(\sqrt d / r))$ olsun. $t \ne U$ için $X_t = \varphi(\lvert t - U \rvert)$ ve $X_U = 0$ koyun. Bu alan, @thm:bmc-chentsov-fields teoreminde $\beta > 0$'ın atılamayacağını gösterir.

1. $h = \lvert t - s \rvert > 0$ olsun. $\{\lvert s - U \rvert \ge 2h\}$ üzerinde, $R = \lvert s - U \rvert$ ile, $\lvert X_t - X_s \rvert \le 2h / \big(R \, (1 + \ln(\sqrt d / R))\big)$ olduğunu gösterin.
2. $r = \min(3h, \sqrt d)$ olsun. Hemen hemen kesin olarak, $\{\lvert s - U \rvert < 2h\}$ üzerinde hem $X_s$'nin hem $X_t$'nin $\varphi(r)$ ile $\varphi(r) + \ln(r / r')$ arasında bulunduğunu gösterin; burada $r'$, $\lvert s - U \rvert$ ve $\lvert t - U \rvert$'nin küçüğüdür.
3. Bütün $s, t$ için $\mathbb{E} \lvert X_t - X_s \rvert^d \le C \lvert t - s \rvert^d$ olduğu ve $X$'in hiçbir modifikasyonunun yollarının sürekli olmadığı sonucuna varın.
:::

::: exercise exr:bmc-chentsov1956 {level=4 source=chentsov1956}
Bu, bir bütün olarak alınan yolların dağılımda yakınsaması için bir moment ölçütüdür. $X, X^1, X^2, \ldots$, $[0, 1]$ üzerinde yolları sürekli olan süreçler olsun. $X^n$'nin sonlu boyutlu dağılımlarının $X$'inkilere zayıf yakınsadığını ve bütün $s, t$ ve $n$ için $\mathbb{E} \lvert X^n_t - X^n_s \rvert^\alpha \le C \lvert t - s \rvert^{1 + \beta}$ olan $\alpha, \beta, C > 0$ olduğunu varsayın.

1. @exr:bmc-holder-moments alıştırmasını kullanarak her $\varepsilon > 0$ için, $\mathbb{P}(X^n \in F) \ge 1 - \varepsilon$ eşitsizliğini bütün $n$'ler için sağlayan kompakt bir $F \subseteq C[0, 1]$ kümesi bulun.
2. $X^n$'nin $C[0, 1]$ üzerindeki dağılımlarının $X$'in dağılımına zayıf yakınsadığını gösterin.
3. $\zeta_1, \zeta_2, \ldots$ bağımsız ve aynı dağılımlı, ortalamaları $0$, varyansları $1$ ve $\kappa = \mathbb{E}[\zeta_1^4] < \infty$ olsun. $X^n_{k/n} = n^{-1/2} (\zeta_1 + \cdots + \zeta_k)$ olsun ve bu noktaları doğru parçalarıyla birleştirin. $X^n$'nin $C[0, 1]$'de Brown hareketine zayıf yakınsadığını gösterin.
:::

::: exercise exr:bmc-paley1933 {level=4 source=paley1933b}
Paley, Wiener ve Zygmund, hemen hemen hiçbir Brown yolunun hiçbir anda türevi olmadığını ispatladı. Bu alıştırma $\frac12$'nin üstündeki her mertebeyi ele alır. $\gamma > \frac12$ olsun ve $m (\gamma - \frac12) > 1$ olan bir $m$ doğal sayısı seçin.

1. $L, \delta > 0$ olsun. Bir yolun, en az bir $t \in [0, 1]$'de, bütün $s \in [t, t + \delta]$ için $\lvert B_s - B_t \rvert \le L \lvert s - t \rvert^\gamma$ koşulunu sağladığını varsayın. Her büyük $n$ için, inceliği $\frac1n$ olan ızgaranın, mutlak değerce hepsi en çok $2L ((m+1)/n)^\gamma$ olan ve ilki $[0, 1]$'de başlayan art arda $m$ adımı olduğunu gösterin.
2. Madde 1'deki olayın olasılığını sabit tutulan bir $n$ için sınırlayın. Bunun $0$'a yakınsadığını gösterin.
3. Hemen hemen kesin olarak, bütün $s \in [t, t + \delta]$ için $\lvert B_s - B_t \rvert \le L \lvert s - t \rvert^\gamma$ olan hiçbir $t \ge 0$ anının ve hiçbir $\gamma > \frac12$, $L$, $\delta > 0$'ın bulunmadığı sonucuna varın. Bu, türevler üzerine teoremi neden içerir?
:::

::: exercise exr:bmc-compute {level=2 compute=true}
$[0, 1]$ üzerinde $2^{20}$ adımlı üç Brown yolu simüle edin.

1. $\gamma = 0.3, 0.4, 0.5, 0.6, 0.7$ ve $n = 4, 8, 12, 16, 20$ için @eq:bmc-dyadic-quotient içindeki $K_n(\gamma)$'yı hesaplayın.
2. Hangi $\gamma$'lar için büyümesi durur? $\gamma \ge \frac12$ için $n = 20$'deki değerleri $2^{n(\gamma - 1/2)} \sqrt{2 n \ln 2}$ ile karşılaştırın.
:::

::: exercise exr:bmc-lean {level=2 lean=true}
Mathlib, sonlu boyutlu dağılımları Brown hareketininkiler olan bir sürece ön Brown hareketi der. Onun anları, `ℝ≥0` tipinin $t \ge 0$ sayılarıdır. Ortalaması $0$ ve kovaryansı $\min(s, t)$ olan bir Gauss sürecinin böyle olduğunu ve artımlarının varyansının, Lean'de `nndist s t` olan $\lvert s - t \rvert$ olduğunu ispatlayın.

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (X : ℝ≥0 → Ω → ℝ) (hX : IsGaussianProcess X P)
    (hmean : ∀ t, ∫ ω, X t ω ∂P = 0) (hcov : ∀ s t, cov[X s, X t; P] = min s t) :
    IsPreBrownianReal X P := by
  sorry

example (X : ℝ≥0 → Ω → ℝ) (hX : IsPreBrownianReal X P) (s t : ℝ≥0) :
    HasLaw (X s - X t) (gaussianReal 0 (nndist s t)) P := by
  sorry
```
:::
