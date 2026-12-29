---
title: Alıştırmalar
source: content/P7-mathematical-statistics/11-bernstein-von-mises/exercises.md
source_hash: "2cca15ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:brvm-poisson {level=1}
Ortalaması $\theta$ olan on Poisson sayımının toplamı $30$'dur. Önsel yoğunluk $(0, \infty)$ üzerinde $\theta e^{-\theta}$'dır. Sonsal dağılımı, ortalaması ve standart sapmasıyla, ve @eq:brvm-main içindeki normal dağılımı bulun.
:::

::: exercise exr:brvm-three-of-twenty {level=1}
Bir para $20$ atışta $3$ tura gösteriyor ve önsel düzgündür. $0.025$ ve $0.975$ sonsal kantilleri arasındaki aralık $(0.054, 0.363)$'tür. @eq:brvm-main içindeki normal dağılımın aralığını hesaplayın. Hangisini bildirirdiniz?
:::

::: exercise exr:brvm-shrink {level=1}
$N(0, 1)$ önseliyle $P_\theta = N(\theta, 1)$, $n = 4$ ve $\bar X = 1$ olsun. Sonsal dağılımı ve teoremin $T_n = \bar X$ ile verdiği normal dağılımı bulun. Hangi $n$'ler için merkezler arasındaki fark sonsal standart sapmanın $\frac1{10}$'undan küçüktür?
:::

::: exercise exr:brvm-stirling {level=1}
$x = nu$ ile $n! = \int_0^\infty x^n e^{-x} \, dx$ yazın ve Laplace yöntemini $u = 1$'de kullanın. $n! = \sqrt{2 \pi n} \, (n/e)^n \, (1 + o(1))$ olduğunu ispatlayın.
:::

::: exercise exr:brvm-two-normals {level=2}
$\Sigma$ pozitif tanımlı olsun. $d_{TV} ( N(a, \Sigma), N(b, \Sigma) ) = 2 \Phi ( \frac12 \lvert \Sigma^{-1/2} (a - b) \rvert ) - 1$ olduğunu gösterin. Merkez, standart sapmanın onda biri kadar yanlışsa bu ne kadar büyüktür? @thm:brvm-main teoreminin 2. maddesindeki $T_n$ koşulu gerekli midir?
:::

::: exercise exr:brvm-no-mean {level=2}
Bir paranın tura olasılığı, $\theta \in \mathbb{R}$ olmak üzere, $g(\theta) = \frac12 + \frac{\theta}{4 (1 + \lvert \theta \rvert)}$'dır ve önsel Cauchy dağılımıdır.

1. Sonsal ortalamanın hiçbir veri için var olmadığını gösterin.
2. @thm:brvm-main teoreminin koşullarının her $\theta_0$'da sağlandığını gösterin.
3. $P_\theta = N(\theta, 1)$ ve aynı önsel için sonsal ortalamanın var olduğunu gösterin.
:::

::: exercise exr:brvm-point {level=2}
$P_\theta = N(\theta, 1)$ ve $Z = \sqrt n \, \bar X$ olsun. $M_0 \colon \theta = 0$ ile $M_1 \colon \theta \sim N(0, 1)$'i karşılaştırın.

1. $B_{01} = \sqrt{1 + n} \, \exp ( {-\frac{n Z^2}{2 (n + 1)}} )$ olduğunu gösterin. $Z = 1.96$, $\frac12$ önsel olasılıkları ve $n = 10$, $1000$ ve $10^6$ için $M_0$'ın sonsal olasılığını bulun.
2. Gerçek değer $\theta = h/\sqrt n$ olsun. Her $h$ için olasılıkta $B_{01} \to \infty$ olduğunu gösterin. $0.05$ düzeyindeki test $h = 5$ için ne yapar?
:::

::: exercise exr:brvm-price-one {level=2}
$\hat\ell_j - c_n k_j$'si en büyük olan modeli alın. $M_1$, $N(\theta, 1)$ ve $M_0$, onun $\theta = 0$ olan dağılımı olsun. $c_n = 1$ için kuralın, her $n$ için, $M_0$ altında $M_1$'i $0.157$ olasılıkla aldığını gösterin. Hangi $c_n$'ler için doğru modelin olasılığı $M_1$'in her dağılımı altında $1$'e gider?
:::

::: exercise exr:brvm-finite {level=2}
$\Theta = \{ \theta_0, \ldots, \theta_m \}$ olsun, $m + 1$ dağılım birbirinden farklı olsun ve her noktanın pozitif bir $\pi_j$ önsel olasılığı olsun. $j \ge 1$ için, $P_{\theta_0}$ altında $1$ olasılıkla $\frac1n \ln \Pi_n \{ \theta_j \} \to -D(P_{\theta_0} \Vert P_{\theta_j})$ olduğunu, bu sayı sonsuz olsa da, gösterin.
:::

::: exercise exr:brvm-jeffreys {level=2}
@thm:brvm-laplace teoreminin koşulları $\frac1C \sqrt{\det I(\theta)}$ önsel yoğunluğu ve sonlu bir $C$ sabitiyle sağlansın ve $I(\theta)$ sürekli ve tersinir olsun.

1. @eq:brvm-laplace marjinal olabilirlik için hangi formülü verir?
2. $100$ atışta $36$ tura için, bunun hilesiz bir paraya karşı $\ln B_{10}$ değerini kesin $1.4419$ değeriyle karşılaştırın.
3. Bu önsel @thm:brvm-main teoreminin limit dağılımını değiştirir mi?
:::

::: exercise exr:brvm-start {level=3}
$P_\theta$'nın yoğunluğu $x > \theta$ için $e^{\theta - x}$ olsun ve $m_n = \min(X_1, \ldots, X_n)$ olsun. $\mathbb{R}$ üzerindeki önselin $\theta_0$ yakınında, $\theta_0$'da sürekli ve pozitif olan bir yoğunluğu vardır.

1. $1$ olasılıkla, $n (m_n - \theta)$'nın $\Pi_n$ altındaki dağılımının toplam varyasyonda, ortalaması $1$ olan üstel dağılıma gittiğini gösterin.
2. Kesin kapsaması $1 - \alpha$ olan $[m_n - c/n, m_n]$ aralığını ve onun sonsal kütlesinin limitini bulun.
3. $\mathbb{R}$ üzerinde $1$ önsel yoğunluğu için $m_n$'nin, sonsal ortalamanın ve sonsal ortancanın hata kareler ortalamalarını karşılaştırın.
:::

::: exercise exr:brvm-boundary {level=3}
$P_\theta = N(\theta, 1)$, $\Theta = [0, \infty)$ ve $\theta_0 = 0$ olsun. Önselin $[0, \varrho]$ üzerinde sürekli ve pozitif bir yoğunluğu olsun. $Z = \sqrt n \, \bar X$ koyun ve $Q_z$, $[0, \infty)$'a kısıtlanıp normalleştirilmiş $N(z, 1)$ dağılımı olsun.

1. $\sqrt n \, \theta$'nın $\Pi_n$ altındaki dağılımının $Q_Z$'ye uzaklığının $P_{\theta_0}$ altında olasılıkta $0$'a gittiğini gösterin.
2. Düzeyleri $(0, 1)$'de olan iki sonsal kantil arasındaki bir aralığın $\theta_0$'ı hiçbir zaman içermediğini gösterin.
3. $[0, \infty)$ üzerinde $1$ önsel yoğunluğunu alın. Kütlesi $1 - \alpha$ olan en yüksek sonsal yoğunluk aralığının $\theta_0$'ı, her $n$ için, $\frac{1}{1 + \alpha}$ olasılıkla içerdiğini gösterin.
:::

::: exercise exr:brvm-regression {level=3}
Model, $e \sim N(0, 1)$ ile $Y = \theta x + e$'dir ve önsel yoğunluk $\mathbb{R}$ üzerinde $1$'dir. Gerçekte $Y = \theta_0 x + \sigma(x) e$'dir. Burada $x = 1$'in olasılığı $0.9$ ve $\sigma(1) = 1$'dir; $x = 3$'ün olasılığı $0.1$ ve $\sigma(3) = 2$'dir. $n$ bağımsız çiftten sonsal dağılımı ve onun $0.025$ ve $0.975$ kantilleri arasındaki aralığının limitteki kapsamasını bulun. Olabilirliğin hangi $\eta$ kuvveti bunu onarır?
:::

::: exercise exr:brvm-sequence {level=4 source=freedman1999}
$i \ge 1$ için, $e_i \sim N(0, 1)$ bağımsız olmak üzere, $X_i = \theta_i + n^{-1/2} e_i$ olsun. Önselde $\theta_i \sim N(0, i^{-2a - 1})$ değişkenleri bağımsızdır ve gerçek değer, $0 < b < a$ ile, $\theta_{0, i} = i^{-b - 1/2}$'dir. $\hat\theta$ sonsal ortalama olsun ve $r_n$, $\{ \sum_i (\theta_i - \hat\theta_i)^2 \le r_n^2 \}$ yuvarının sonsal kütlesini $0.95$ yapan yarıçap olsun.

1. Sonsal dağılımı bulun ve bir $C$ sabiti için $r_n^2 \le C n^{-2a/(2a + 1)}$ olduğunu gösterin.
2. $\sum_i (E \hat\theta_i - \theta_{0, i})^2$ yanlılık karesinin, bir $c > 0$ ile, en az $c \, n^{-2b/(2a + 1)}$ olduğunu gösterin.
3. Yuvarın gerçek değeri içerme olasılığının $0$'a gittiği sonucuna varın.
:::

::: exercise exr:brvm-rare {level=2 compute=true}
Bir $\theta$ oranı $0$'a yakındır ve $n = 50$'dir. $\operatorname{Beta}(1, 1)$, $\operatorname{Beta}(\frac12, \frac12)$ ve $\operatorname{Beta}(1, 19)$ önselleri için $0.025$ ve $0.975$ sonsal kantilleri arasındaki aralığın ve Kısım 11.1'deki Bob'un aralığının kapsamasını $\theta = 0.005, 0.01, 0.02, 0.03, 0.05$ için hesaplayın. Kapsama neden sıçrar?
:::

::: exercise exr:brvm-lean {level=2 lean=true}
Sonlu bir $\Theta$ kümesi için @eq:brvm-weights eşitsizliğini Lean'de ispatlayın. `Finset.abs_sum_le_sum_abs` ve `abs_add_le` işe yarayan adlardır.

```lean
example {Θ : Type*} [Fintype Θ] (w v : Θ → ℝ) (hw : ∀ t, 0 ≤ w t)
    (hW : 0 < ∑ t, w t) (hV : 0 < ∑ t, v t) :
    (∑ t, |w t / (∑ s, w s) - v t / (∑ s, v s)|) / 2 ≤
      (∑ t, |w t - v t|) / ∑ s, v s := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Büyük $n$ için önselin neden kaybolduğunu @fig:brvm-one-likelihood ile açıklayın.
- **Tartışın.** Ayşe ve Bob neredeyse aynı aralığı bildiriyor. Aynı şeyi mi söylüyorlar?
- **Proje.** Kendi yaşamınızdan bir oran alın ve saymadan önce önselinizi yazın. İki önsel neredeyse aynı aralığı verene kadar kaç veriye ihtiyacınız oldu?
