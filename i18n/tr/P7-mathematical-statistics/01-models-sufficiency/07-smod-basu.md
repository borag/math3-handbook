---
title: Basu teoremi
source: content/P7-mathematical-statistics/01-models-sufficiency/07-smod-basu.md
source_hash: "7e64b864"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dağılımı $\theta$'ya bağlı olmayan bir istatistik, yeterli bir istatistikten bağımsız mıdır? Sınırlı tamlıkla bağımsızdır.

::: definition def:smod-ancillary (Yardımcı istatistik)
Değerleri herhangi bir ölçülebilir uzayda olan ve $P_\theta$ altındaki dağılımı bütün $\theta \in \Theta$ için aynı olan bir $V$ istatistiğine **yardımcı istatistik** (ancillary statistic) denir.
:::

::: theorem thm:smod-basu (Basu) {lean="none: Mathlib has no sufficient statistics"}
$T$ bir model için yeterli ve sınırlı tam olsun, $V$ de yardımcı istatistik olsun. O zaman $T$ ve $V$ her $P_\theta$ altında bağımsızdır.
:::

::: proof
$\kappa$, $T$'nin çekirdeği olsun, $D$, $V$'nin değerlerinin ölçülebilir bir kümesi olsun ve $q = P_\theta(V \in D)$ olsun; bu sayı bütün $\theta$ değerleri için aynıdır. $g(t) = \kappa(t, \{x : V(x) \in D\}) - q$ fonksiyonu sınırlı ve ölçülebilirdir ve $C = \mathcal{T}$ için @eq:smod-sufficient şunu verir:
$$ E_\theta \, g(T) = P_\theta(V \in D) - q = 0 \qquad \text{şu değerlerin hepsi için: } \theta . $$
Demek ki hemen hemen kesin olarak $g(T) = 0$ olur. Her ölçülebilir $C \subseteq \mathcal{T}$ için şunu elde ederiz:
$$ \begin{aligned} P_\theta(V \in D, \, T \in C) &= \int_C \kappa(t, \{V \in D\}) \, P_\theta^T(dt) \\ &= q \, P_\theta(T \in C) = P_\theta(V \in D) \, P_\theta(T \in C) . \end{aligned} $$
:::

Bu, **Basu teoremi**dir (Basu's theorem).

::: example ex:smod-basu-normal (Normal bir örneklemin ortalaması ve varyansı)
$\sigma$'yı sabitleyin. $m$'nin bilinmediği $N(m, \sigma^2)$ dağılımından alınan bir örneklem için $\bar X$ ortalaması @thm:smod-full-rank-complete gereğince yeterli ve tamdır. Bütün değerlere $m$ eklersek $\sum_i (X_i - \bar X)^2$ toplamı değişmez, dolayısıyla yardımcı istatistiktir. Basu teoremi gereğince $\bar X$'ten bağımsızdır. Bu her $\sigma$ için geçerlidir, dolayısıyla bütün normal dağılımlar için geçerlidir. P2 bunu ortogonal bir matrisle ispatlar (@thm:sdist-normal-sample).
:::

::: example ex:smod-basu-share (Bir değerin payı)
$X_1, \ldots, X_n$, $b$ hızı bilinmeyen üstel dağılımdan bir örneklem olsun. $S$ toplamı yeterli ve tamdır. $V = X_1/S$ payı, bütün değerler bir sabitle çarpılırsa değişmez, dolayısıyla yardımcı istatistiktir ve $S$'den bağımsızdır. $X_1 = V S$ eşitliğinden $E X_1^2 = E V^2 \cdot E S^2$ elde ederiz. Burada $E X_1^2 = 2/b^2$ ve $E S^2 = \operatorname{Var} S + (E S)^2 = n(n + 1)/b^2$'dir. Dolayısıyla şu geçerlidir:
$$ E \Big( \frac{X_1}{X_1 + \cdots + X_n} \Big)^2 = \frac{2}{n(n + 1)} . $$ {#eq:smod-share}
$n = 5$ için bu $\frac{1}{15}$'tir.
:::

@fig:smod-basu bu modeli, toplamın yeterli olmadığı bir modelle karşılaştırır.

::: figure fig:smod-basu {fig=p7-smod-basu width=0.9 panels=2}
Büyüklüğü $2$ olan $400$ örneklem için $s = x_1 + x_2$ toplamı ve $x_1/s$ payı. (a) Ortalaması $1$ olan üstel dağılım: payın yayılımı her toplamda aynıdır. Resim, $s < 6$ olan $396$ örneklemi gösterir. (b) $(0, \theta)$ üzerindeki düzgün dağılımlar ailesinden, $(0, 1)$ üzerindeki düzgün dağılım: $2$'ye yakın bir toplam, payı $\frac12$'ye yakın olmaya zorlar. Burada toplam yeterli değildir.
:::

## Tam bir istatistik bulunmadığında

$(\theta - \frac12, \theta + \frac12)$ üzerindeki düzgün dağılımlar ve $n \ge 2$ için $(X_{(1)}, X_{(n)})$ ikilisi minimaldir ama sınırlı tam değildir, çünkü $R$ açıklığı yardımcı istatistiktir.

::: example ex:smod-range (Açıklık, kestirimin ne kadar kesin olduğunu söyler)
$\theta$'yı $M = \frac12 (X_{(1)} + X_{(n)})$ açıklık ortası ile kestirin. $(X_{(1)}, X_{(n)})$ ikilisinin yoğunluğu, $\theta - \frac12 < x_{(1)} < x_{(n)} < \theta + \frac12$ üçgeni üzerinde $n(n - 1)(x_{(n)} - x_{(1)})^{n-2}$'dir. Yoğunluk yalnızca açıklığa bağlıdır. Bu yüzden $R = r$ verildiğinde açıklık ortası, $\theta \pm \frac{1 - r}{2}$ aralığı üzerinde düzgün dağılımlıdır. Buradan şunlar çıkar:
$$ \begin{aligned} P_\theta\big( \lvert M - \theta \rvert \le 0.475 (1 - r) \mid R = r \big) &= 0.95 , \\ P_\theta( \lvert M - \theta \rvert > w ) &= (1 - 2w)^n . \end{aligned} $$ {#eq:smod-range}
$0 \le w \le \frac12$ için geçerli olan ikinci formül açıklığı göz ardı eder. $n = 5$ için, $\%95$'lik bir aralığın $w = 0.225$ yarı genişliğini verir. Açıklık verildiğinde yarı genişlik $r = 0.8$ için $0.095$, $r = 0.3$ için $0.333$'tür. $R$'nin ortalaması $\frac{n-1}{n+1} = \frac23$'tür, dolayısıyla ortalama yarı genişlik $\frac{0.475}{3} = 0.158$'dir.

İki yöntem de bütün örneklemlerin $\%95$'inde doğrudur. Ama $M \pm 0.225$, $r = 0.8$ olan bütün örneklemlerde doğrudur, $r = 0.3$ olan örneklemlerin ise yalnızca $\%64$'ünde doğrudur. @fig:smod-range böyle iki örneklemi gösteriyor.
:::

::: figure fig:smod-range {fig=p7-smod-range width=0.85 panels=2}
Büyüklüğü $5$, açıklık ortası $0$ olan iki örneklem için düzgün ailenin olabilirlik fonksiyonu. Eksendeki çentikler örneklemdir. (a) $0.3$ açıklığı için $\lvert \theta \rvert < 0.35$ olan bütün $\theta$ değerleri olanaklıdır. (b) $0.8$ açıklığı için yalnızca $\lvert \theta \rvert < 0.1$ olanaklıdır.
:::

::: check chk:smod-basu
1. $\theta > 0$ olmak üzere $(0, \theta)$ üzerindeki düzgün dağılımdan alınan bir örneklem için $X_{(n)}$ ve $X_{(1)}/X_{(n)}$'nin bağımsız olduğunu Basu teoremiyle gösterin. Maksimumun tam olduğunu kullanın.
2. Bir sabit, yardımcı istatistiktir. Her istatistikten bağımsız olan başka bir gerçek değerli istatistik var mıdır?
3. $n = 5$ ve $r = 0.5$ için $M \pm 0.225$ ne sıklıkla $\theta$'yı içerir?
:::
