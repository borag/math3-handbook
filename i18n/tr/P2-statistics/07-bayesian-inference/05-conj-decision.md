---
title: "Kayıp ve Bayes kestiricileri"
source: content/P2-statistics/07-bayesian-inference/05-conj-decision.md
source_hash: "cceba06a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sonsal dağılımı hangi tek sayı özetlemelidir? Cevap, bir hatanın maliyetine bağlıdır. Bir kayıp fonksiyonu bu maliyeti belirtir ve en iyi kestirim, beklenen kaybı en küçük olan kestirimdir.

::: definition def:conj-loss (Kayıp ve risk)
Parametre $\theta$ iken $a$ kestiriminin maliyetini veren bir $L(\theta, a) \ge 0$ fonksiyonuna **kayıp fonksiyonu** (loss function) denir. Kare kayıp $(\theta - a)^2$, mutlak kayıp ise $|\theta - a|$ ile verilir. Bir $\delta$ kestiricisi için risk $R(\theta, \delta) = E_\theta L(\theta, \delta(X))$ olur. Veri verildiğinde $a$ kestiriminin sonsal beklenen kaybı $\rho(a \mid x) = E(L(\theta, a) \mid x)$ ile verilir.
:::

::: lean def:conj-loss
:::

Kare kayıp için risk, @def:pest-mse içindeki hata kareler ortalamasıdır. Risk, $\theta$'nın bir fonksiyonudur ve iki kestiricinin riskleri çoğunlukla kesişir. Bir önsel dağılım, riski tek bir sayıya dönüştürür.

::: definition def:conj-bayes-estimator (Bayes riski ve Bayes kestiricisi)
$\pi$ önseli altında bir $\delta$ kestiricisinin **Bayes riski** (Bayes risk) şudur:
$$ r(\pi, \delta) = \int_\Theta R(\theta, \delta) \, \pi(\theta) \, d\theta = E\, L(\theta, \delta(X)) , $$
burada ikinci beklenen değer $(\theta, X)$ ortak dağılımı üzerinden alınır. Bütün kestiriciler arasında $r(\pi, \delta)$'yı en küçük yapan kestiriciye, $\pi$ ve $L$ için **Bayes kestiricisi** (Bayes estimator) denir.
:::

::: lean def:conj-bayes-estimator
:::

::: theorem thm:conj-posterior-mean-optimal (Kare kayıp için Bayes kestiricisi sonsal ortalamadır)
$E(\theta^2) < \infty$ olsun.

1. Her $x$ için $\rho(a \mid x) = E((\theta - a)^2 \mid x)$, $a = E(\theta \mid x)$ noktasında en küçüktür ve en küçük değeri sonsal varyanstır.
2. $\delta^*(x) = E(\theta \mid x)$ kestiricisi kare kayıp için bir Bayes kestiricisidir: Bayes riski sonlu olan her $\delta$ kestiricisi için $r(\pi, \delta^*) \le r(\pi, \delta)$ olur.
:::

::: proof
1. $m = E(\theta \mid x)$ yazalım. O zaman $\theta - a = (\theta - m) + (m - a)$ ve $E(\theta - m \mid x) = 0$ olduğundan şunu buluruz:
$$ E((\theta - a)^2 \mid x) = \operatorname{Var}(\theta \mid x) + (m - a)^2 . $$
Sağ taraf $a = m$ noktasında en küçüktür.

2. Kule kuralından (@thm:tower-rule) $r(\pi, \delta) = E\big(E((\theta - \delta(X))^2 \mid X)\big) = E \rho(\delta(X) \mid X)$ olur. 1. maddeden her $x$ için $\rho(\delta(x) \mid x) \ge \rho(\delta^*(x) \mid x)$ olur. $X$ üzerinden beklenen değeri alın.
:::

::: lean thm:conj-posterior-mean-optimal
:::

İspat genel bir tarif verir. Bayes riskini en küçük yapmak için, sonsal beklenen kaybı her $x$ için ayrı ayrı en küçük yapın. Aynı tarif, başka kayıplar için başka kestiriciler verir.

::: proposition prop:conj-posterior-median (Mutlak kayıp için sonsal ortanca)
$E|\theta| < \infty$ ise $\rho(a \mid x) = E(|\theta - a| \mid x)$, $a$ sonsal dağılımın bir ortancası olduğunda en küçüktür. Yani bir sonsal ortanca, mutlak kayıp için bir Bayes kestiricisidir.
:::

::: lean prop:conj-posterior-median
:::

İspat @exr:conj-median alıştırmasıdır. $|\theta - a| > \varepsilon$ olduğunda $L(\theta, a) = 1$, aksi hâlde 0 olan kayıp için, $\varepsilon \to 0$ iken Bayes kestirimi sonsal moda yakınsar. Böylece @sec:conj-summaries kısmındaki üç özet, üç kaybın cevaplarıdır.

::: example ex:conj-loss (Çarpık bir sonsal dağılım için iki kayıp)
Kenji'nin $\operatorname{Beta}(3, 11)$ sonsal dağılımı için beklenen kare kayıp, ortalama $0.214$ noktasında $0.01122$, ortanca $0.200$ noktasında $0.01142$ olur. Beklenen mutlak kayıp ise ortancada $0.08428$, ortalamada $0.08497$ olur. Her kestirim kendi kaybı altında kazanır (@fig:conj-loss).
:::

::: figure fig:conj-loss {fig=p2-conj-loss width=0.8}
$\operatorname{Beta}(3, 11)$ için sonsal beklenen kayıplar, $a$ tahmininin fonksiyonları olarak. (a) Kare kayıp, en küçük değerini sonsal ortalama 0.214 noktasında alan bir paraboldür. (b) Mutlak kayıp, en küçük değerini sonsal ortanca 0.200 noktasında alan pürüzsüz bir dışbükey eğridir. Öbür özet, her eğri üzerinde bir noktayla işaretlenmiştir.
:::

## Bayes kestiricileri yanlıdır

@thm:conj-beta-binomial teoremindeki sonsal ortalama $\delta(K) = \frac{a + K}{a + b + n}$ ile verilir. Bunun $p$ altındaki beklenen değeri $\frac{a + np}{a + b + n}$ olur, dolayısıyla yanlılığı (@def:pest-bias) $\frac{a - (a + b)p}{a + b + n}$ olur. Yanlılık yalnızca $p = \frac{a}{a+b}$ için 0'dır. Bu genel bir durumdur: Bayes riski sonlu olan, kare kayıp için bir Bayes kestiricisi, yalnızca Bayes riski 0 olduğunda yansızdır (@exr:conj-unbiased-bayes).

Yanlılık, daha küçük bir varyansın bedelidir. $a = b = 2$ ve $n = 20$ için $\delta$'nın hata kareler ortalaması $\frac{20p(1-p) + (2 - 4p)^2}{576}$ olur. Bunu $\hat p = \frac{K}{20}$ için $\frac{p(1-p)}{20}$ ile karşılaştırın:

| $p$ | 0.5 | 0.7 | 0.9 |
| --- | --- | --- | --- |
| Bayes kestiricisi | 0.0087 | 0.0084 | 0.0076 |
| $\hat p$ | 0.0125 | 0.0105 | 0.0045 |

Bayes kestiricisi, önsel ortalamaya yakın $p$ değerleri için daha iyi, uçlara yakın değerler için daha kötüdür. Bayes riski $\frac{20 \cdot 0.2 + 16 \cdot 0.05}{576} = 0.0083$ olur. Bu, @thm:conj-posterior-mean-optimal teoreminin söylediği gibi, $\hat p$'nin Bayes riski olan $\frac{0.2}{20} = 0.01$'den küçüktür. Burada $\operatorname{Beta}(2, 2)$ altında $0.2 = E\,p(1-p)$ ve $0.05 = \operatorname{Var} p$ olur.

::: pitfall pit:conj-bayes-risk-average (Bayes riski bir ortalamadır)
Bir Bayes kestiricisi, kendi önseli altında en küçük ortalama riske sahiptir. Her $\theta$ için en küçük riske sahip değildir. Önsel yanlışsa kestirici, yukarıdaki $p = 0.9$ örneğinde olduğu gibi, gerçek değerde $\hat p$'den daha kötü olabilir.
:::

::: check chk:conj-decision
1. Kare kayıp altında, Bayes kestiriminin sonsal beklenen kaybı nedir?
2. $\operatorname{Gamma}(124, 202)$ sonsal dağılımı için hangi kestirim beklenen kare kaybı en küçük yapar?
:::
