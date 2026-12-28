---
title: Pürüzsüzlüğü bilmeyen bir kural
source: content/P7-mathematical-statistics/08-minimax-bounds/08-mnlb-adaptation.md
source_hash: "168646ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 8.7'deki izdüşüm $\beta$'ya ve $Q$'ya ihtiyaç duyar ve bunları kimse bilmez. Bir sınıflar ailesi için bir **uyarlanır kestirici** (adaptive estimator) sınıfı kullanmaz ve her birinin üzerindeki en kötü riskinin hızı minimaks hızdır.

## Yumuşak eşikler

Bağımsız $\xi_j \sim N(0, 1)$ ile $j = 1, \ldots, d$ için $y_j = \theta_j + \xi_j$ olsun. Bir *yumuşak eşik* her sayıyı $0$'a doğru $\lambda$ kadar taşır ve orada durur:
$$ s_\lambda(y) = \operatorname{sgn}(y) \, (\lvert y \rvert - \lambda)_+ . $$ {#eq:mnlb-soft}

Birinin, bir *kâhinin*, bize her $j$ için $y_j$'yi tutmayı mı yoksa $0$ koymayı mı seçeceğimizi söylediğini varsayın. İki seçimin hataları $1$ ve $\theta_j^2$'dir. Demek ki bu yardımla risk $\sum_j \min(\theta_j^2, 1)$'dir. Bir **kâhin eşitsizliği** (oracle inequality) gerçek bir kuralın riskini, böyle bir yardımı olan riskle karşılaştırır.

::: theorem thm:mnlb-oracle (Yumuşak eşikler için kâhin eşitsizliği) {lean="none: Mathlib has the normal law, but not this risk"}
$d \ge 2$ ve $\lambda = \sqrt{2 \ln d}$ olsun. O zaman her $\theta \in \mathbb{R}^d$ için şu sağlanır:
$$ E \sum_{j=1}^d \big( s_\lambda(y_j) - \theta_j \big)^2 \le (2 \ln d + 1) \Big( 1 + \sum_{j=1}^d \min(\theta_j^2, 1) \Big) . $$ {#eq:mnlb-oracle}
:::

::: proof
Tek bir koordinat için $\rho(\theta) = E(s_\lambda(\theta + \xi) - \theta)^2$ olsun. Simetri gereğince $\theta \ge 0$ olsun. $\rho(\theta) \le (\lambda^2 + 1) \big( \frac1d + \min(\theta^2, 1) \big)$ olduğunu gösteriyoruz ve $j$ üzerinden toplam iddiayı verir.

*Risk artar, ama $\theta^2$'den hızlı artmaz.* $N(0, 1)$'in $\varphi$ yoğunluğuyla şu sağlanır:
$$ \begin{aligned} \rho(\theta) = {} & \int_{\lambda - \theta}^\infty (\xi - \lambda)^2 \varphi(\xi) \, d\xi + \int_{-\infty}^{-\lambda - \theta} (\xi + \lambda)^2 \varphi(\xi) \, d\xi \\ & + \theta^2 P(\lvert \theta + \xi \rvert \le \lambda) . \end{aligned} $$ {#eq:mnlb-soft-risk}
İki uçta da integrallenen fonksiyonlar $\theta^2 \varphi$'ye eşittir. Demek ki türevde hareketli uçlardan gelen bütün terimler birbirini götürür ve şu elde edilir:
$$ \rho'(\theta) = 2 \theta \, P(\lvert \theta + \xi \rvert \le \lambda) \in [0, 2\theta] . $$
Demek ki $\rho(\theta) \le \rho(0) + \theta^2$'dir. Ayrıca $\rho(\theta)$ en çok $\theta \to \infty$ için limitidir ve bu limit $E(\xi - \lambda)^2 = 1 + \lambda^2$'dir.

*$0$'daki risk.* $\xi = \lambda + t$ ve $t \ge 0$ için $\varphi(\lambda + t) \le e^{-\lambda^2/2} \varphi(t)$ ile şu sağlanır:
$$ \rho(0) = 2 \int_0^\infty t^2 \varphi(\lambda + t) \, dt \le 2 e^{-\lambda^2/2} \int_0^\infty t^2 \varphi(t) \, dt = e^{-\lambda^2/2} = \frac1d . $$
Demek ki $\theta^2 \le 1$ için $\rho(\theta) \le \frac1d + \theta^2$, $\theta^2 > 1$ için $\rho(\theta) \le 1 + \lambda^2$ olur. İkisi de en çok $(\lambda^2 + 1) \big( \frac1d + \min(\theta^2, 1) \big)$'dir.
:::

$d = 1024$ için eşik $\lambda = 3.723$'tür (@fig:mnlb-threshold). $0.18$ olasılıkla, saf gürültünün $1024$ değerinden en az biri mutlak değerce onu aşar.

::: figure fig:mnlb-threshold {fig=p7-mnlb-threshold width=0.95 panels=2}
$d = 1024$ için, $\lambda = 3.723$ ile yumuşak eşik. (a) $s_\lambda(y)$ fonksiyonu (düz çizgi) ve $y$ doğrusu (noktalı). (b) Tek bir koordinat için kesin $\rho(\theta)$ riski (düz çizgi) ve kâhinin $\min(\theta^2, 1)$ riski (kesikli). Risk $1 + \lambda^2 = 14.86$ limitine (noktalı) gider.
:::

## Her elipsoit için neredeyse minimaks hız

::: corollary cor:mnlb-adaptive (Bütün elipsoitler için ortak bir kural) {lean="none: Mathlib has no sequence model"}
@eq:mnlb-sequence modelinde $0 < \varepsilon < 1$ olsun ve $d$, $d \ge \varepsilon^{-2}$ olan en küçük tam sayı olsun. $j \le d$ için $\lambda = \sqrt{2 \ln d}$ ile $\hat\theta_j = \varepsilon s_\lambda(y_j/\varepsilon)$ ve $j > d$ için $\hat\theta_j = 0$ olsun. O zaman bütün $\beta > 0$ ve bütün $Q \ge \varepsilon^2$ için şu sağlanır:
$$ \sup_{\theta \in \Theta(\beta, Q)} E \sum_{j=1}^\infty (\hat\theta_j - \theta_j)^2 \le 3 (2 \ln d + 1) \, r + Q \varepsilon^{4\beta} , $$ {#eq:mnlb-adaptive}
burada $r = Q^{1/(2\beta + 1)} \varepsilon^{4\beta/(2\beta + 1)}$, @thm:mnlb-projection teoremindekidir.
:::

::: proof
$j > d$ için kayıp $\sum_{j > d} \theta_j^2 \le d^{-2\beta} Q \le Q \varepsilon^{4\beta}$'dır. $j \le d$ için $\varepsilon$'a bölün ve @thm:mnlb-oracle teoremini kullanın. Riskin bu kısmı en çok $(2 \ln d + 1) \big( \varepsilon^2 + \sum_{j \le d} \min(\theta_j^2, \varepsilon^2) \big)$'dir. @thm:mnlb-projection teoremindeki $N$ ile toplam en çok $N \varepsilon^2 + \sum_{j > N} \theta_j^2$'dir ve oradaki ispat bunun için $2r$ üst sınırını verir. Son olarak $\varepsilon^2 \le N \varepsilon^2 \le r$'dir.
:::

Kural ne $\beta$'yı ne $Q$'yu kullanır. Sabit $\beta$ ve $Q$ için son terim $r$'nin yanında küçüktür. Demek ki kuralın hızı, yaklaşık $4 \ln \frac1\varepsilon$ olan $2 \ln d + 1$ çarpanı farkıyla, minimaks hızdır. Buradaki “neredeyse” bu demektir. Veriden gelen rastgele bir $N$ ile izdüşüm, bu sınıflar için logaritmadan kaçınır (@exr:mnlb-unbiased-risk).

::: example ex:mnlb-two-signals (İki sinyal)
$\varepsilon = 0.001$ ve $d = 10^6$ olsun; demek ki $\lambda = 5.257$'dir. İki sinyal de $j > d$ için $0$'dır. Pürüzsüz olanı $\theta_j = j^{-3/2}$'dir. Ötekinde $j$, $2$'nin bir kuvvetiyse $\theta_j = j^{-1/2}$, öteki durumda $\theta_j = 0$'dır. Tablo, $\varepsilon^2$'ye bölünmüş kesin riskleri verir. İzdüşüm, sinyal için en iyi $N$'yi kullanır.

| Sinyal | En iyi izdüşüm | Yumuşak eşik | Kâhin |
| --- | --- | --- | --- |
| $j^{-3/2}$ | $149.5$, $N = 99$ | $1367.8$ | $149.5$ |
| $2$'nin kuvvetleri | $1998.7$, $N = 1024$ | $483.0$ | $20.0$ |

Pürüzsüz sinyal için eşik, bilgisizliğinin bedelini öder. Yalnızca $20$ katsayısı $0$ olmayan ikinci sinyal için ise her izdüşümden iyidir.
:::

Bir fonksiyonun bir noktadaki değeri için bedel gerçektir. Üsleri farklı iki Hölder sınıfı alın. Her kestirici için bir noktadaki en kötü risk, bunların en az birinin minimaks hızını en az $\ln n$'nin bir kuvveti kadar kaçırır. Bunu Lepskii [@lepskii1991] ile Brown ve Low [@brownlow1996] ispatladı. İspatsız ifade ediyoruz.

::: check chk:mnlb-adaptation
1. @thm:mnlb-oracle $\theta = 0$ için hangi sınırı verir, ispatı hangisini verir?
2. İspat neden yalnızca $\rho(0) \le 1$'e değil de $\rho(0) \le \frac1d$'ye ihtiyaç duyar?
3. $\lambda = 2$ ve $y = -3.5$, $1$, $2.5$ için $s_\lambda(y)$'yi hesaplayın.
:::
