---
title: Alıştırmalar
source: content/P7-mathematical-statistics/10-contiguity/exercises.md
source_hash: "2dc0d25c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cgla-bounded-shift {level=1}
$P_n = N(0, 1)$ ve $Q_n = N(a_n, 1)$ olsun. $Q_n$'nin ancak ve ancak $a_n$ dizisi sınırlıysa $P_n$'ye bitişik olduğunu gösterin.
:::

::: exercise exr:cgla-total-variation {level=1}
$d_{TV}(P_n, Q_n) \to 0$ olsun. Dizilerin karşılıklı bitişik olduğunu gösterin. Karşıtı doğru mudur?
:::

::: exercise exr:cgla-mean-limit {level=1}
$P_n$ altında $dQ_n/dP_n \Rightarrow V$ olsun. Her $c \in [0, 1]$ için $E V = 1 - c$ olan diziler verin. $P(V = K) = 0$ olan her $K > 0$ için $Q_n(dQ_n/dP_n > K) \to 1 - E[V \, \mathbf{1}\{V \le K\}]$ olduğunu da gösterin. $p_n = 0$ olan yerde oran $K$'den büyük sayılır.
:::

::: exercise exr:cgla-poisson-zeros {level=1}
Veri, ortalaması $\lambda$ olan Poisson sayılarıdır. $\lambda = \lambda_0$'ı $\lambda > \lambda_0$'a karşı, verinin ortalamasıyla ya da sıfırların payıyla test ederiz. İki eğimi ve $\lambda_0 = 1$ için karelerinin oranını bulun.
:::

::: exercise exr:cgla-rare-heads {level=2}
$a, b \ge 0$ olmak üzere, bir paranın tura olasılığı $P_n$ altında $\frac an$, $Q_n$ altında $\frac bn$'dir. Parayı $n$ kez atarız. $dQ_n/dP_n$'nin $P_n$ altındaki limit dağılımını bulun. Hangi $a$ ve $b$ için $Q_n$ $P_n$'ye, hangileri için $P_n$ $Q_n$'ye bitişiktir?
:::

::: exercise exr:cgla-independent {level=2}
$Q_n$, $P_n$'ye bitişik olsun. $P_n$ altında $\mathbb{R}^m$'de $X_n \Rightarrow X$ olsun ve $X_n$, $dQ_n/dP_n$'den bağımsız olsun. $Q_n$ altında $X_n \Rightarrow X$ olduğunu gösterin. Bu, @ex:cgla-normal-shift içindeki örneklem varyansı hakkında ne söyler?
:::

::: exercise exr:cgla-location {level=2}
$\mathbb{R}$ üzerindeki $f$ yoğunluğu sınırlı aralıklar üzerinde mutlak sürekli olsun ve $\{f > 0\}$ üzerinden $I = \int f'^2/f \, dx < \infty$ olsun. $f(x - \theta)$ modelinin her $\theta$'da karesel ortalamada türevlenebilir olduğunu ve $\theta = 0$'daki skorunun $-f'/f$ olduğunu gösterin. İpucu: önce $\sqrt f$'nin $f'/(2 \sqrt f)$'nin integrali olduğunu gösterin.
:::

::: exercise exr:cgla-triangle {level=2}
$(-1, 1)$ üzerinde $f(x) = 1 - \lvert x \rvert$, başka yerde $0$ olsun ve $P_\theta$'nın yoğunluğu $f(x - \theta)$ olsun.

1. Modelin $\theta = 0$'da karesel ortalamada türevlenebilir olmadığını gösterin.
2. $0 < t < 1$ için $H^2(P_t, P_0) \ge \frac14 t^2 \ln \frac1t$ olduğunu gösterin. Bundan, $t = h/\sqrt n$ ile, $n$ büyüklüğündeki örneklemler için ne çıkar?
:::

::: exercise exr:cgla-logistic-median {level=2}
Lojistik veri için $\theta = 0$'ın bir testi, örneklem ortancasının büyük değerleri için reddediyor. @lem:cgla-sample-sizes içindeki $\mu'(0)/\tau(0)$'ı bulun. Test, küçük $\theta$ için Wilcoxon işaretli rank testinin kaç katı veriye ihtiyaç duyar?
:::

::: exercise exr:cgla-four-cells {level=2}
Dört hücrenin olasılıklarının eşit olduğunu, $\%5$ düzeyinde, Pearson istatistiğiyle test ederiz. Gerçek olasılıklar, $\sum_i d_i = 0$ olmak üzere, $\frac14 + d_i/\sqrt n$'dir. Gücün limitini, merkezî olmayan bir $\chi^2$ dağılımına ait bir olasılık olarak bulun. Onu $d = \frac12 (1, 1, -1, -1)$ için bilgisayarla hesaplayın.
:::

::: exercise exr:cgla-regression {level=3}
$i \le n$ için, bilinen $x_i$ sayıları ve yoğunluğu $f$ olan bağımsız $e_i$ hatalarıyla $Y_i = \beta x_i + e_i$ olsun. $f(x - t)$ modeli $t = 0$'da, $s$ skoru ve $I$ bilgisiyle, karesel ortalamada türevlenebilir olsun. $\frac1n \sum_i x_i^2 \to v > 0$ ve $\frac1n \max_i x_i^2 \to 0$ olsun. $P_n$ ve $Q_n$, verinin $\beta_0$ ve $\beta_0 + h/\sqrt n$ için dağılımları olsun. $P_n$ altında şunun sağlandığını gösterin:
$$ \ln \frac{dQ_n}{dP_n} = h \Delta_n - \tfrac12 h^2 v I + o_P(1) , \qquad \Delta_n = \frac{1}{\sqrt n} \sum_{i=1}^n x_i \, s(e_i) \Rightarrow N(0, v I) . $$
:::

::: exercise exr:cgla-jump {level=3}
$x < 0$ için $f(x) = 0$ ve $x \ge 0$ için $f(x) = e^{g(x)}$ olsun; burada $g$'nin $[0, \infty)$ üzerinde sınırlı ve sürekli bir türevi vardır. $a = f(0)$ olsun. Verinin yoğunluğu $f(x - \theta)$'dır. $(P^n_{h/n} : h \in \mathbb{R})$ deneylerinin, tek bir $h + Z$ gözleminin deneyine yakınsadığını gösterin; burada $Z$, ortalaması $\frac1a$ olan üstel dağılımlı bir değişkendir.
:::

::: exercise exr:cgla-best-scores {level=3}
$N$ veriden $m$ tanesinin yoğunluğu $f(x)$, $n$ tanesinin yoğunluğu $f(x - h/\sqrt N)$'dir ve $\frac mN \to \nu \in (0, 1)$ olur. $f$, @exr:cgla-location alıştırmasının koşullarını sağlasın. Bir test, @thm:dlth-rank içindeki gibi $a(i) = E \varphi(U_{(i)})$ olmak üzere, $a(R)$ skorlarının ikinci örneklem üzerindeki toplamının büyük değerleri için reddediyor. Gücünün limitini bulun. Bu limit hangi $\varphi$ için en büyüktür? Bu skorları normal, lojistik ve Laplace verisi için adlandırın.
:::

::: exercise exr:cgla-exponential-kernel {level=4}
@prop:cgla-uniform içinde $T_n$, $\theta_0 - \frac hn$ altında $T_n \Rightarrow L_h$ olan gerçek değerli istatistikler olsun.

1. Bu her $h \ge 0$ için geçerli olsun. Bütün $h \ge 0$ için $L_h(B) = E \kappa(h + Z, B)$ olan ortak bir $\kappa$ çekirdeği bulunduğunu gösterin.
2. Bu her $h \in \mathbb{R}$ için geçerli olsun. Bütün $h \in \mathbb{R}$ için ortak bir çekirdek bulunduğunu gösterin. $h < 0$ için dağılımlar $h = 0$ için olanlara bitişik değildir.
:::

::: exercise exr:cgla-weights {level=2 compute=true}
$h = 1$ ve $h = 2$ ile $N(h/\sqrt n, 1)$'den gelen $n = 10$, $20$, $40$ değer için Wilcoxon işaretli rank testinin gücünü bulun. Büyüklüğü en çok $\%5$ olan en küçük kritik değeri alın. $N(0, 1)$'den ağırlıklı $100\,000$ örneklem kullanın ve kestirilen standart hataları verin. Limitle karşılaştırın.
:::

::: exercise exr:cgla-lean {level=2 lean=true}
@thm:cgla-first-lemma teoreminin $1 \Leftrightarrow 4$ denkliğini gerçek değerli istatistikler için Lean'de ispatlayın.

```lean
open MeasureTheory Filter Topology

example {Ω : ℕ → Type*} [∀ n, MeasurableSpace (Ω n)] (P Q : ∀ n, Measure (Ω n)) :
    (∀ A : ∀ n, Set (Ω n), (∀ n, MeasurableSet (A n)) →
      Tendsto (fun n => P n (A n)) atTop (𝓝 0) →
      Tendsto (fun n => Q n (A n)) atTop (𝓝 0)) ↔
    (∀ T : ∀ n, Ω n → ℝ, (∀ n, Measurable (T n)) →
      (∀ ε > 0, Tendsto (fun n => P n {ω | ε < |T n ω|}) atTop (𝓝 0)) →
      ∀ ε > 0, Tendsto (fun n => Q n {ω | ε < |T n ω|}) atTop (𝓝 0)) := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Testleri neden $\frac12 + h/\sqrt n$'de karşılaştırdığımızı @fig:cgla-coin ile açıklayın.
- **Tartışın.** Bir testin asimptotik gücü $1$'dir. Ne sorardınız?
- **Proje.** Bir yoğunluk seçin ve @thm:cgla-wilcoxon içindeki testlerin eğimlerini hesaplayın. Hangisi $\sqrt I$'ya en çok yaklaşır?
