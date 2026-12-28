---
title: Minimaks kurallar
source: content/P7-mathematical-statistics/02-decision-theory/04-dcsn-minimax.md
source_hash: "1f062ab1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üçüncü yol en büyük riske, $\sup_\theta R(\theta, \delta)$'ya bakar ve bir önsele ihtiyaç duymaz. En büyük riski olabildiğince küçük olan, yani rastgeleleştirilmiş olsun ya da olmasın her $\delta'$ kuralı için $\sup_\theta R(\theta, \delta) \le \sup_\theta R(\theta, \delta')$ koşulunu sağlayan bir $\delta$ kuralına **minimaks kural** (minimax rule) denir. Önseller her kuralın en büyük riski için bir alt sınır verir, çünkü bir ortalama en büyük değeri aşamaz:
$$ \begin{aligned} \sup_{\theta \in \Theta} R(\theta, \delta') &\ge \int_\Theta R(\theta, \delta') \, \pi(d\theta) = r(\pi, \delta') \ge r(\pi) \\ &\qquad \text{şu kuralların her biri için: } \delta' \text{ ve şu önsellerin her biri için: } \pi . \end{aligned} $$ {#eq:dcsn-prior-bound}
$\Theta$ ve $L$ üzerindeki varsayımları @sec:dcsn-bayes kısmından alıyoruz.

## Tek bir önsel

En iyi alt sınır, $r(\pi)$'si en büyük olan bir önselden gelir. Her $\pi'$ önseli için $r(\pi') \le r(\pi)$ ise $\pi$ önseline **en elverişsiz önsel** (least favorable prior) denir.

::: theorem thm:dcsn-minimax (Minimaks olan bir Bayes kuralı) {lean="none: Mathlib has the inequality ProbabilityTheory.iSup_bayesRisk_le_minimaxRisk, but no minimax rules"}
$\delta_\pi$, $\pi$ önseli için bir Bayes kuralı olsun ve bütün $\theta \in \Theta$ için $R(\theta, \delta_\pi) \le r(\pi, \delta_\pi)$ olsun.

1. $\delta_\pi$ kuralı minimakstır ve $\pi$ en elverişsizdir.
2. $\pi$ için her Bayes kuralı, her $P_\theta$ altında sıfır kümesi olan bir kümenin dışında $\delta_\pi$ ile aynıysa, $\delta_\pi$ böyle kümeler farkıyla tek minimaks kuraldır.
:::

::: proof
Varsayım gereğince $\sup_\theta R(\theta, \delta_\pi) \le r(\pi)$ olur ve @eq:dcsn-prior-bound gereğince her kuralın en büyük riski en az $r(\pi)$'dir. Demek ki $\delta_\pi$ minimakstır. Başka bir $\pi'$ önseli için $r(\pi') \le r(\pi', \delta_\pi) \le \sup_\theta R(\theta, \delta_\pi) \le r(\pi)$ olur.

$\delta'$ de minimaks olsun. O zaman $r(\pi, \delta') \le \sup_\theta R(\theta, \delta') \le r(\pi)$ olur, dolayısıyla $\delta'$, $\pi$ için bir Bayes kuralıdır ve 2. madde bundan çıkar.
:::

Varsayım, özellikle $\delta_\pi$'nin riski sabit olduğunda sağlanır.

::: proposition prop:dcsn-binomial-minimax (Bir oranın minimaks kestirimi) {lean="none: Mathlib has no minimax estimators for binomial data"}
$X$, deneme sayısı $n \ge 1$ ve olasılığı $p \in [0, 1]$ olan binom dağılımlı olsun. Kare kayıp için, $A = \mathbb{R}$ ya da $A = [0, 1]$ ile,
$$ \delta_n(X) = \frac{X + \frac12 \sqrt n}{n + \sqrt n} $$ {#eq:dcsn-binomial-rule}
kuralının riski sabit ve $\frac{1}{4(\sqrt n + 1)^2}$'dir. Bu kural tek minimaks kuraldır ve $\operatorname{Beta}(\frac12 \sqrt n, \frac12 \sqrt n)$ en elverişsiz önseldir.
:::

::: proof
@thm:conj-beta-binomial gereğince $a = \frac12 \sqrt n$ ile $\operatorname{Beta}(a, a)$ önseli için sonsal dağılım $\operatorname{Beta}(a + X, a + n - X)$'tir ve ortalaması $\frac{a + X}{2a + n} = \delta_n(X)$'tir. Demek ki $\delta_n$, kare kayıp için Bayes kuralıdır. $\delta_n - p$'nin payı $(X - np) + \sqrt n (\frac12 - p)$'dir. Dolayısıyla şu geçerlidir:
$$ R(p, \delta_n) = \frac{n \, p(1 - p) + n \, (\frac12 - p)^2}{(n + \sqrt n)^2} = \frac{\frac14 n}{n (\sqrt n + 1)^2} = \frac{1}{4 (\sqrt n + 1)^2} . $$
Bayes riski aynı sayıdır ve @thm:dcsn-minimax uygulanır. Her $x \in \{0, \ldots, n\}$ değerinin $M$ altındaki olasılığı pozitiftir, dolayısıyla Bayes kuralı her $x$ için tektir ve $\delta_n$ tek minimaks kuraldır.
:::

Bu, P2'nin $n = 10$ için ifade ettiği sonucu ispatlar. @fig:dcsn-beta-priors en elverişsiz önselleri gösteriyor. $n$ büyüdükçe $p = \frac12$'ye yaklaşırlar.

::: figure fig:dcsn-beta-priors {fig=p7-dcsn-beta-priors width=0.75}
$n = 4$, $16$ ve $100$ atıştan sonra bir oran için en elverişsiz $\operatorname{Beta}(\frac12 \sqrt n, \frac12 \sqrt n)$ önsellerinin yoğunlukları. $n = 4$ için önsel düzgündür. $n = 100$ için $\operatorname{Beta}(5, 5)$'tir.
:::

Minimaks bir kural uygulamada kötü bir seçim olabilir. $n = 100$ için sabit risk $0.002066$'dır; bu, $X/n$'nin en büyük riski olan $0.0025$'in yalnızca biraz altındadır. Bunun bedeli, $(0.29, 0.71)$ aralığının dışındaki bütün $p$'ler için $\delta_n$'nin riskinin daha büyük olmasıdır.

Kural, $[0, 1]$ içindeki bütün veriler için iş görür.

::: corollary cor:dcsn-bounded-laws (Birim aralıkta bilinmeyen bir dağılımın ortalaması) {lean="none: Mathlib has no minimax estimators for binomial data"}
$Y_1, \ldots, Y_n$, $[0, 1]$ üzerindeki bilinmeyen bir $Q$ dağılımından bir örneklem olsun ve $S = Y_1 + \cdots + Y_n$ olsun. Kare kayıp için, $A = \mathbb{R}$ ya da $A = [0, 1]$ ile, $\delta_n(S)$ kuralı $[0, 1]$ üzerindeki bütün $Q$ dağılımlarının sınıfında $Q$'nun ortalaması için minimakstır.
:::

::: proof
Burada parametre $Q$ dağılımıdır. İspat yalnızca $\{0, 1\}$ üzerindeki dağılımlar üzerinde önsellere ihtiyaç duyar. $p$, $Q$'nun ortalaması olsun. $0 \le Y_1 \le 1$ olduğundan $Y_1^2 \le Y_1$'dir, dolayısıyla $\operatorname{Var} Y_1 \le p - p^2$ olur ve eşitlik ancak ve ancak $Q$, $\{0, 1\}$ üzerinde ortalaması $p$ olan dağılım ise sağlanır. $\delta_n(S) - p$'nin payı $(S - np) + \sqrt n (\frac12 - p)$'dir ve şu geçerlidir:
$$ E \, (\delta_n(S) - p)^2 = \frac{n \operatorname{Var} Y_1 + n (\frac12 - p)^2}{(n + \sqrt n)^2} \le \frac{1}{4 (\sqrt n + 1)^2} . $$
Öte yandan $\{0, 1\}$ üzerindeki dağılımlar sınıfa aittir. Onlar için veri $n$ tek atıştır, $S$ yeterlidir ve @prop:dcsn-sufficient-rules gereğince her kuralın risk fonksiyonu, yalnızca $S$'yi kullanan bir kuralın risk fonksiyonudur. @prop:dcsn-binomial-minimax gereğince en büyük riski, daha bu dağılımlar üzerinde bile en az $\frac{1}{4(\sqrt n + 1)^2}$'dir.
:::

## Bir önseller dizisi

$\mathbb{R}$ içindeki bir parametre için sık sık en elverişsiz bir önsel yoktur, ama bir önseller dizisi bu işi görebilir.

::: theorem thm:dcsn-minimax-limit (Bir önseller dizisinden minimaks kurallar) {lean="none: Mathlib has the inequality ProbabilityTheory.iSup_bayesRisk_le_minimaxRisk, but no minimax rules"}
$\delta$ bir kural olsun ve $\pi_1, \pi_2, \ldots$, $\lim_j r(\pi_j) = \sup_\theta R(\theta, \delta)$ koşulunu sağlayan önseller olsun. O zaman $\delta$ minimakstır.
:::

::: proof
Her $\delta'$ kuralı ve her $j$ için @eq:dcsn-prior-bound, $\sup_\theta R(\theta, \delta') \ge r(\pi_j)$ verir. $j \to \infty$ alın.
:::

::: proposition prop:dcsn-mean-minimax (Normal verilerin ortalaması) {lean="none: Mathlib has no minimax estimators for the normal mean"}
$X_1, \ldots, X_n$, $\theta \in \mathbb{R}^d$ ve bilinen bir $\sigma^2 > 0$ ile $N(\theta, \sigma^2 \mathbf{1}_d)$'den bir örneklem olsun. $\lvert a - \theta \rvert^2$ kaybı için $\bar X$ ortalaması her $d$ boyutunda minimakstır. Riski bütün $\theta$ değerleri için $d \sigma^2/n$'dir.
:::

::: proof
$\bar X - \theta$'nın her koordinatının varyansı $\sigma^2/n$'dir; bu, riski verir. $\tau > 0$ için $\pi_\tau$, $N(0, \tau^2 \mathbf{1}_d)$ önseli olsun. O zaman ($\vartheta$'nın $i$ numaralı koordinatı, verinin $i$ numaralı koordinatı) ikilileri $i = 1, \ldots, d$ için bağımsızdır. @thm:conj-normal-normal gereğince $i$ numaralı koordinatın sonsal dağılımının varyansı, bütün veriler için $\big( \frac{1}{\tau^2} + \frac{n}{\sigma^2} \big)^{-1}$'dir. Sonsal ortalama Bayes kuralıdır ve Bayes riski sonsal varyansların toplamıdır:
$$ r(\pi_\tau) = d \, \Big( \frac{1}{\tau^2} + \frac{n}{\sigma^2} \Big)^{-1} . $$ {#eq:dcsn-normal-bayes-risk}
$\tau \to \infty$ iken bu, $\bar X$'in riski olan $d \sigma^2/n$'ye yakınsar. Şimdi @thm:dcsn-minimax-limit teoremini kullanın.
:::

$d \ge 3$ ve bu kayıp için ortalama tek minimaks kural değildir ve kabul edilebilir değildir (@sec:dcsn-stein).

::: check chk:dcsn-minimax
1. $p$'nin $[0, \frac14]$ içinde olduğu bilinsin. $X/n$'nin en büyük riski hâlâ $\frac{1}{4n}$ midir? Bizim ispatımıza göre $\delta_n$ hâlâ bir minimaks kural mıdır?
2. $\pi$ için bir Bayes kuralının riski, önselin bütün kütlesini taşıyan iki noktada $0.3$, başka yerlerde en çok $0.3$'tür. Bundan ne çıkar?
3. @prop:dcsn-mean-minimax içinde, bir $c$ gerçek sayısı için $c \bar X$'in riskini hesaplayın. Bu kural hangi $c$ için minimakstır?
:::
