---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/07-renewal-theory/exercises.md
source_hash: "bcb60aa3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:renw-exponential {level=1}
Boşluklar, hızı $\lambda$ olan üstel boşluklar olsun.

1. $U(t) = \lambda t$ olduğunu göstermek için @eq:renw-series eşitliğini ve $S_n$'lerin gama yoğunluklarını kullanın.
2. $U$'nun @eq:renw-function-equation denklemini çözdüğünü kontrol edin.
3. @eq:renw-count-residual eşitliğinden $\mathbb{E}[R_t]$'yi bulun.
:::

::: exercise exr:renw-cost {level=1}
Bir ampul 3 birime mal olur ve bakıcı her ziyaret için 12 birim ister. Ampuller ortalama 2 bin saat yaşar ve bozulunca değiştirilir.

1. $8.76$ bin saatlik yıl başına uzun vadeli maliyeti bulun.
2. Daha iyi bir ampul 8 birime mal olur ve ortalama ömrü 3 bin saattir. Uzun vadede hangi ampul daha ucuzdur?
:::

::: exercise exr:renw-uniform {level=1}
Ömürler $[0, 2]$ üzerinde düzgün dağılımlıdır. $R_t$ ve $L_t$'nin yoğunluklarının, $\mathbb{P}(L_t \le 1)$'in, $R_t$ ve $L_t$'nin ortalamalarının ve $U(t) - t$'nin $t \to \infty$ iken limitlerini bulun.
:::

::: exercise exr:renw-stock {level=1}
$t = 87.6$ ile lamba için @cor:renw-clt-counts sonucunu kullanın. $N_t$ bir doğal sayı olduğundan $\{N_t \le n\}$ olayının yerine $\{N_t < n + \frac12\}$ koyun.

1. 52 yeni ampullük bir stok on yıla hangi olasılıkla yeter?
2. Hangi stok $0.99$ olasılıkla yeter?
:::

::: exercise exr:renw-finite-zero {level=2}
Boşluklar $X \ge 0$ ve $r = \mathbb{P}(X = 0) < 1$'i sağlasın; böylece aynı anda birkaç yenileme olabilir. $q = \mathbb{E}[e^{-X}]$ olsun.

1. @prop:renw-finite önermesinin $\mathbb{P}(N_t \ge n)$ ve $U(t)$ için sınırlarının yine geçerli olduğunu gösterin.
2. $N_0$'ın dağılımını bulun ve $U(0) = \frac{r}{1 - r}$ olduğunu gösterin.
:::

::: exercise exr:renw-replace-exponential {level=2}
@ex:renw-replacement örneğindeki gibi planlı bir değiştirme $1$'e, bir bozulma $5$'e mal olur ve ampuller en geç $c$ yaşında değiştirilir.

1. Ortalaması $2$ olan üstel ömürler için zaman başına uzun vadeli maliyeti bulun. $c$'ye göre azaldığını, dolayısıyla planlı bir değiştirmenin hiçbir zaman kazandırmadığını gösterin.
2. $[0, 2]$ üzerinde düzgün dağılımlı ömürler için en iyi $c$ yaşını ve $c = 2$'ye göre tasarrufu bulun.
:::

::: exercise exr:renw-pk-wait {level=2}
M/G/1 kuyruğunda $W_q = W - \mathbb{E}[B]$, bir müşterinin hizmet başlamadan önce beklediği ortalama süre olsun.

1. Şunu gösterin:
$$ W_q = \frac{\lambda \, \mathbb{E}[B^2]}{2 (1 - \rho)} = \frac{\rho}{1 - \rho} \cdot \frac{\mathbb{E}[B^2]}{2 \, \mathbb{E}[B]} . $$
2. Uzunluğu sabit olan hizmetler için sistemdeki ortalama sayının $\rho + \frac{\rho^2}{2 (1 - \rho)}$ olduğunu ve müşterilerin, ortalaması aynı olan üstel hizmetlerdekinin yarısı kadar beklediğini gösterin.
3. Bir sunucunun yükü $0.8$'dir ve hizmetleri üsteldir. $W_q$ için bütün hizmetleri eşit uzunlukta yapmak mı, yoksa her hizmeti yüzde 10 kısaltmak mı daha iyidir?
:::

::: exercise exr:renw-last-first {level=2}
$\rho < 1$ ve $\mathbb{E}[B^2] < \infty$ olan M/G/1 kuyruğunda sunucu şimdi her zaman en son gelen müşteriyi alır. Başlamış bir hizmet kesilmez.

1. $W$'nin varış sırasındakiyle aynı olduğunu gösterin.
2. Bir döngüde müşteriler $0$, $1$ ve $2$ anlarında gelir ve hizmetler, verildikleri sırayla, $3$, $1$ ve $2$ sürer. Her iki kural için sistemde geçirilen süreleri bulun.
:::

::: exercise exr:renw-on-off {level=2}
$n = 1, 2, \ldots$ için bir makine $Y_n$ süresince çalışır ve sonra $Z_n$ süresince onarılır. $(Y_n, Z_n)$ çiftleri bağımsız ve aynı dağılımlıdır ve $X_n = Y_n + Z_n > 0$'ın ortalaması $\mu < \infty$'dur. $p(t)$, makinenin $t$ anında çalışıyor olma olasılığı olsun.

1. $p$'nin yenileme denklemini bulun.
2. $X$'in dağılımı aritmetik olmasın. $p(t)$'nin limitini bulun.
3. $Y_n = Z_n = 1$ için ne olur?
:::

::: exercise exr:renw-two-state-check {level=2}
@ex:renw-two-state örneğinin iki durumlu zincirini düşünün.

1. $\sigma^2$'yi $1$ durumundan gezintilerle yeniden hesaplayın.
2. Zincir durağan olsun ve $C_n$, $0, \ldots, n - 1$ zamanlarında $1$'e ziyaretlerin sayısı olsun. $f(X_0)$ ile $f(X_k)$'nin kovaryansının $\pi_0 \pi_1 \lambda^k$ olduğunu ve şunu gösterin:
$$ \operatorname{Var}(C_n) = n \, \pi_0 \pi_1 \frac{1 + \lambda}{1 - \lambda} - 2 \pi_0 \pi_1 \frac{\lambda (1 - \lambda^n)}{(1 - \lambda)^2} . $$
3. İkinci terim, 90 gündeki yağışlı günlerin $5.63$ standart sapmasını ne kadar değiştirir?
:::

::: exercise exr:renw-clt-infinite {level=2}
$X$, $\{1, 2, \ldots\}$ üzerinde, ortalaması $\mu < \infty$ ve her $k$ için $\mathbb{P}(X = k) > 0$ olan bir rastgele değişken olsun. $\mathbb{N}$ üzerinde bir zincir $0$'dan $k - 1$'e $\mathbb{P}(X = k)$ olasılıkla, $j \ge 1$'den $j - 1$'e gider. Pozitif kalıcı olduğunu gösterin ve $f = \mathbf{1}_{\{0\}}$ için $s^2$ ve $\sigma^2$'yi bulun. Ne zaman sonsuzdurlar? @cor:renw-clt-counts ile karşılaştırın.
:::

::: exercise exr:renw-stationary {level=3}
$\mu < \infty$ olsun ve $S'_0$, boşluklardan bağımsız ve yoğunluğu $\mathbb{P}(X > s) / \mu$ olsun. $n \ge 1$ için $S'_n = S'_0 + S_n$ olsun ve $N'_t$, $S'_n \le t$ olan $n \ge 0$'ların sayısı olsun. Bu, bir kalan ömürle başlayan bir yenileme sürecidir.

1. $V(t) = \mathbb{E}[N'_t]$'nin, $S'_0$'ın dağılım fonksiyonu $G$ olmak üzere, $z = G$ ile yenileme denklemini sağladığını gösterin.
2. Bütün $t \ge 0$ için tam olarak $V(t) = t / \mu$ olduğunu gösterin.
3. $R'_t$, $t$'den ilk $S'_n > t$'ye kadar geçen süre olsun. Her $t$ için $R'_t$'nin dağılımının $S'_0$'ın dağılımı olduğunu gösterin. Demek ki süreç her andan bakınca aynı görünür.
:::

::: exercise exr:renw-blackwell-infinite {level=3}
@thm:renw-blackwell teoreminin 1. maddesini $\mu = \infty$ için ispatlayın. Dağılımın adımı $1$ olsun, $u_n$ oradaki ispattaki gibi olsun, $\alpha = \limsup u_n$ olsun ve $u_{n_i} \to \alpha$ olan $n_1 < n_2 < \cdots$ seçin.

1. $p_k > 0$ olan her $k$ için $u_{n_i - k} \to \alpha$ olduğunu göstermek için $u_n = \sum_{k=1}^n p_k u_{n-k}$'yi kullanın.
2. Her $j \ge j_0$ için $u_{n_i - j} \to \alpha$ olacak biçimde bir $j_0$ sayısının var olduğunu gösterin.
3. Her $n$ için $\sum_{j=0}^{n} \mathbb{P}(X > j) \, u_{n-j} = 1$ olduğunu gösterin ve bundan $\alpha = 0$ olduğunu çıkarın.
:::

::: exercise exr:renw-uniform-split {level=3}
$X$'in dağılımı aritmetik olmasın ve $\mu < \infty$ olsun.

1. $0 < u < 1$ ve $x > 0$ için aşağıdakini göstermek üzere anahtar yenileme teoremini kullanın:
$$ \mathbb{P}(A_t \le u L_t, \ L_t \le x) \to u \, \frac{\mathbb{E}[X \mathbf{1}_{\{X \le x\}}]}{\mu} . $$
Demek ki limitte $t$ noktası, boşluğunun içinde, boşluğun uzunluğundan bağımsız olarak düzgün dağılımlıdır.
2. Bu önermeden @eq:renw-joint yakınsamasını yeniden elde edin.
:::

::: exercise exr:renw-blackwell-coupling {level=4 source=blackwell1948}
@thm:renw-blackwell teoreminin 2. maddesini, yoğunluğu olan ve $\mu < \infty$ olan bir $X$ boşluğu için, bir bağlaşımla ispatlayın. $(S'_n)$, $(S_n)$'den bağımsız kendi $X'_1, X'_2, \ldots$ boşluklarıyla, @exr:renw-stationary alıştırmasının süreci olsun. Durrett'ten iki olgu alın [@durrett2019, Teorem 5.4.8 ve 5.4.1]. $\mathbb{R}$ üzerinde, adımları integrallenebilir ve ortalamaları $0$ olan bir rastgele yürüyüş kalıcıdır. O zaman, adımlarını taşıyan en küçük kapalı grubun her noktasına sonsuz kez yaklaşır.

1. $\varepsilon > 0$'ı sabitleyin. $K = \min\{n \ge 0 : |S_n - S'_n| < \varepsilon\}$ indisinin hemen hemen kesin olarak sonlu olduğunu gösterin.
2. $n \le K$ için $S''_n = S'_n$ ve $n > K$ için $S''_n = S'_K + (S_n - S_K)$ olsun. $(S''_n)$'nin dağılımının $(S'_n)$'nin dağılımı olduğunu gösterin.
3. $J$ bir $(t, t + h]$ penceresi olsun. $S_n \in J$ olan $n < K$ indislerinin ortalama sayısının $t \to \infty$ iken $0$'a yakınsadığını ve $S''_n$ için de aynısını gösterin. İpucu: $J$'deki ilk yenilemeden sonra @eq:renw-window eşitsizliğini kullanın.
4. $(t, t + h]$ ve $(t - \varepsilon, t + h + \varepsilon]$ pencerelerini karşılaştırarak ispatı bitirin.
:::

::: exercise exr:renw-smith {level=4 source=smith1958}
Bu alıştırma anahtar yenileme teoremini monoton olmayan $z$ fonksiyonlarına ve kendini yenileyen süreçlere taşır.

1. $z$ hemen hemen her noktada sürekli olsun ve $g(0) < \infty$ ve $\int_0^\infty g(s) \, ds < \infty$ olan azalan bir $g \ge 0$ fonksiyonu için $|z| \le g$ olsun. $z$'nin doğrudan Riemann integrallenebilir olduğunu gösterin. $[0, b]$ üzerinde sınırlı ve hemen hemen her noktada sürekli olan bir fonksiyonun Riemann integrallenebilir olduğunu kullanın.
2. $(Q_t)$, değerleri sayılabilir bir kümede olan kendini yenileyen bir süreç olsun ve yollarının, sağdan sürekli olan ve her sınırlı sürede sonlu sayıda sıçraması olan basamak fonksiyonları olduğunu varsayın. $X$'in dağılımı aritmetik olmasın ve $\mu < \infty$ olsun. Her $y$ durumu için şunu gösterin:
$$ \mathbb{P}(Q_t = y) \to \frac1\mu \, \mathbb{E}\Big[\int_0^{X_1} \mathbf{1}_{\{Q_s = y\}} \, ds\Big] \quad \text{şu limitte: } t \to \infty . $$
3. $\rho < 1$ olan M/G/1 kuyruğunda, sistemin $t$ anında boş olma olasılığının $1 - \rho$'ya yakınsadığını gösterin.
:::

::: exercise exr:renw-compute {level=2 compute=true}
Ömürlerin dağılımı, şekli $3$ ve hızı $\frac32$ olan, ortalaması $2$ olan gama dağılımı olsun.

1. $U$ için yenileme denklemini $[0, 10]$ üzerinde @alg:renw-equation ve $0.01$ adımıyla çözün. $U(1)$, $U(2)$ ve $U(10)$'u verin.
2. $N_1$, $N_2$ ve $N_{10}$'un, her biri için simüle edilmiş $10^6$ yol üzerinden ortalamalarıyla karşılaştırın. Farklar beklediğiniz büyüklükte midir?
3. $U(10)$'u @eq:renw-mean-residual içindeki limitle karşılaştırın.
:::

::: exercise exr:renw-lean-slln {level=2 lean=true}
Bir yenileme sürecinin $1/\mu$ hızı $S_n / n \to \mu$ güçlü yasasına dayanır. Mathlib'de bu yasa, ikişerli bağımsız değişkenler için, `ProbabilityTheory.strong_law_ae_real` adıyla vardır. Onu bağımsız ve aynı dağılımlı boşlukların toplamları için ispatlayın. Sonra ortalaması pozitif olan boşlukların yenileme zamanlarının sonsuza gittiğini ispatlayın.

```lean
import Mathlib.Probability.StrongLaw
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} (X : ℕ → Ω → ℝ)
    (hint : Integrable (X 0) P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ Finset.range n, X i ω) / n) atTop
      (𝓝 (∫ ω, X 0 ω ∂P)) := by
  sorry

example (S : ℕ → ℝ) (μ : ℝ) (hμ : 0 < μ)
    (h : Tendsto (fun n : ℕ => S n / n) atTop (𝓝 μ)) : Tendsto S atTop atTop := by
  sorry
```
:::
