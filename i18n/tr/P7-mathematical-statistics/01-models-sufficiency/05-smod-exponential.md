---
title: Üstel aileler
source: content/P7-mathematical-statistics/01-models-sufficiency/05-smod-exponential.md
source_hash: "b9416835"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burada bir [[exponential-family|üstel aile]]nin parametresi, doğal biçimindeki bir vektördür.

::: definition def:smod-exponential (Doğal biçimde üstel aile)
$\mu$, $\mathcal{X}$ üzerinde σ-sonlu bir ölçü olsun, $T \colon \mathcal{X} \to \mathbb{R}^k$ ve $h \colon \mathcal{X} \to [0, \infty)$ ölçülebilir olsun ve $\int h \, d\mu > 0$ olsun. Bu durumda **doğal parametre uzayı** (natural parameter space) ve $A$ fonksiyonu şunlardır:
$$ \begin{aligned} \Xi &= \Big\{ \eta \in \mathbb{R}^k : \int e^{\langle \eta, T \rangle} h \, d\mu < \infty \Big\} , \\ A(\eta) &= \ln \int e^{\langle \eta, T \rangle} h \, d\mu . \end{aligned} $$ {#eq:smod-natural}
$\eta \in \Xi$ için $P_\eta$, yoğunluğu $p_\eta(x) = \exp(\langle \eta, T(x) \rangle - A(\eta)) \, h(x)$ olan dağılım olsun. Bir üstel aile, $\emptyset \ne \Xi_0 \subseteq \Xi$ olmak üzere bir $\{P_\eta : \eta \in \Xi_0\}$ modelidir.

1. $\Xi_0$'ın bir iç noktası varsa ve $a \ne 0$ olan hiçbir $\langle a, T \rangle$ hemen hemen kesin olarak sabit değilse, aileye **tam ranklı üstel aile** (exponential family of full rank) denir.
2. $\Xi_0$, boyutu $k$'den küçük olan ve hiçbir afin hiperdüzlemde kalmayan pürüzsüz bir eğri ya da yüzeyse, aileye **eğri üstel aile** (curved exponential family) denir.
:::

@thm:smod-factorization gereğince $T$ yeterlidir. Bütün $P_\eta$'ların sıfır kümeleri aynıdır: $N$ ancak ve ancak $\int_N h \, d\mu = 0$ ise sıfır kümesidir. Bu yüzden “hemen hemen kesin olarak” ifadesi $\eta$'ya bağlı değildir. Büyüklüğü $n$ olan bir örneklemde yoğunluklar çarpılır ve örneklemin yoğunluğu $\exp\big( \langle \eta, \sum_i T(x_i) \rangle - n A(\eta) \big) \prod_i h(x_i)$ olur. Bu yine bir üstel ailedir; $\Xi$ aynıdır, istatistiği $\sum_i T(x_i)$, log-normalleştiricisi $n A$'dır.

| Aile | $\eta$ | $T(x)$ | $A(\eta)$ | $\Xi$ |
|---|---|---|---|---|
| binom, $n$ biliniyor | $\ln \frac{p}{1 - p}$ | $x$ | $n \ln(1 + e^\eta)$ | $\mathbb{R}$ |
| Poisson | $\ln \lambda$ | $x$ | $e^\eta$ | $\mathbb{R}$ |
| üstel, hız $b$ | $-b$ | $x$ | $-\ln(-\eta)$ | $(-\infty, 0)$ |
| $N(m, \sigma^2)$ | $\big( \frac{m}{\sigma^2}, -\frac{1}{2\sigma^2} \big)$ | $(x, x^2)$ | $-\frac{\eta_1^2}{4\eta_2} - \frac12 \ln(-2\eta_2)$ | $\mathbb{R} \times (-\infty, 0)$ |
| $N_k(m, \Sigma)$, $\Sigma$ biliniyor | $\Sigma^{-1} m$ | $x$ | $\frac12 \langle \eta, \Sigma \eta \rangle$ | $\mathbb{R}^k$ |
| olasılıkları $p_j$ olan $k + 1$ hücre | $\big( \ln \frac{p_j}{p_0} \big)_{j \le k}$ | $(\mathbf{1}\{x = j\})_{j \le k}$ | $\ln\big( 1 + \sum_j e^{\eta_j} \big)$ | $\mathbb{R}^k$ |
| gama, şekil $a$, hız $b$ | $(a, -b)$ | $(\ln x, x)$ | $\ln \Gamma(\eta_1) - \eta_1 \ln(-\eta_2)$ | $(0, \infty) \times (-\infty, 0)$ |

$h(x)$ çarpanı binom dağılımı için $\binom nx$, Poisson dağılımı için $1/x!$, $N(m, \sigma^2)$ için $1/\sqrt{2\pi}$, $N_k(m, \Sigma)$ için $N_k(0, \Sigma)$'nın yoğunluğu, gama dağılımı için $1/x$, öteki ikisi için $1$'dir.

## Doğal parametre uzayı dışbükeydir

::: proposition prop:smod-natural-space (Dışbükeylik) {lean="none: Mathlib has ProbabilityTheory.convex_integrableExpSet only for one real parameter"}
$\Xi$ kümesi ve üzerindeki $A$ fonksiyonu dışbükeydir. $\eta \ne \eta'$, $\Xi$ içinde olsun ve $0 < s < 1$ olsun. O zaman $A(s \eta + (1 - s) \eta') = s A(\eta) + (1 - s) A(\eta')$ eşitliği ancak ve ancak $\langle \eta - \eta', T \rangle$ hemen hemen kesin olarak sabitse sağlanır; bu da ancak ve ancak $P_\eta = P_{\eta'}$ ise geçerlidir.
:::

::: proof
$u = e^{\langle \eta, T \rangle} h$ ve $v = e^{\langle \eta', T \rangle} h$ olsun. $\frac1s$ ve $\frac{1}{1 - s}$ üsleriyle Hölder eşitsizliği (@thm:lsp-holder) şunu verir:
$$ \begin{aligned} \int e^{\langle s\eta + (1 - s)\eta', T \rangle} h \, d\mu &= \int u^s v^{1 - s} \, d\mu \\ &\le \Big( \int u \, d\mu \Big)^s \Big( \int v \, d\mu \Big)^{1 - s} < \infty . \end{aligned} $$ {#eq:smod-holder}
Logaritma alın. Eşitlik ancak ve ancak bir $c > 0$ sabiti için hemen her yerde $u = c v$ ise sağlanır. $h > 0$ olan yerde bu, $\langle \eta - \eta', T \rangle = \ln c$ demektir ve aynı zamanda normalleştirilmiş $p_\eta$ ve $p_{\eta'}$ yoğunluklarının aynı olması demektir.
:::

@fig:smod-natural-space böyle iki uzayı gösteriyor. @ex:smod-normal-curve içindeki $N(\theta, \theta^2)$ ailesi için $\eta = \big( \frac1\theta, -\frac{1}{2\theta^2} \big)$'dir, dolayısıyla parametreleri $\eta_1 > 0$ olan $\eta_2 = -\frac12 \eta_1^2$ eğrisini doldurur. Bu, eğri bir ailedir.

::: figure fig:smod-natural-space {fig=p7-smod-natural-space width=0.9 panels=2}
(a) Gama ailesinin $\Xi$ uzayı açık bir çeyrek düzlemdir. Noktalar, $\eta = (1, -1)$ olan $1$ hızlı üstel dağılım ile şekli $3$, hızı $2$ olan gama dağılımıdır. (b) Normal ailenin $\Xi$ uzayı açık alt yarı düzlemdir. Eğri $N(\theta, \theta^2)$ dağılımlarını içerir; $\theta = 1$ ve $\theta = \frac12$ noktaları işaretlidir.
:::

## Log-normalleştiriciden ortalamalar ve kovaryanslar

::: theorem thm:smod-cumulants (Log-normalleştirici) {lean="none: Mathlib has ProbabilityTheory.analyticAt_cgf only for one real parameter"}
$\Xi$'nin $\Xi^\circ$ içi boş olmasın.

1. $\Xi^\circ$ üzerinde $A$ fonksiyonunun her mertebeden sürekli kısmi türevleri vardır. $\eta \in \Xi^\circ$ olan $P_\eta$ altında $T$'nin bütün momentleri sonludur ve şunlar geçerlidir:
$$ \nabla A(\eta) = E_\eta T , \qquad \nabla^2 A(\eta) = \operatorname{Cov}_\eta T . $$ {#eq:smod-cumulants}
2. $A$ fonksiyonu ancak ve ancak $a \ne 0$ olan hiçbir $\langle a, T \rangle$ hemen hemen kesin olarak sabit değilse $\Xi$ üzerinde kesin dışbükeydir.
3. Bu durumda **ortalama dönüşümü** (mean map) $\eta \mapsto E_\eta T$, $\Xi^\circ$ üzerinde birebirdir, görüntüsü açıktır ve tersi sürekli türevlenebilirdir.
:::

::: proof
1. $F(\eta) = \int e^{\langle \eta, T \rangle} h \, d\mu$ olsun. $\eta_0 \in \Xi^\circ$ noktasını ve işaretlerden oluşan $2^k$ $\sigma$ vektörünün her biri için $\eta_0 + 2\varepsilon\sigma \in \Xi$ olacak şekilde bir $\varepsilon > 0$ sayısını sabitleyin. $T^\beta = T_1^{\beta_1} \cdots T_k^{\beta_k}$ ve $\lVert t \rVert_1 = \sum_i \lvert t_i \rvert$ olsun ve $\eta - \eta_0$'ın hiçbir koordinatı mutlak değerce $\varepsilon$'dan büyük olmasın. O zaman $\langle \eta - \eta_0, T \rangle \le \varepsilon \lVert T \rVert_1$ olur. Bir $C_\beta$ sabitiyle şu geçerlidir:
$$ \lvert T^\beta \rvert \, e^{\langle \eta, T \rangle} \le C_\beta \, e^{\langle \eta_0, T \rangle + 2\varepsilon \lVert T \rVert_1} \le C_\beta \sum_\sigma e^{\langle \eta_0 + 2\varepsilon\sigma, T \rangle} . $$ {#eq:smod-envelope}
Sağ tarafın $h$ ile çarpımı integrallenebilirdir ve $\eta$'ya bağlı değildir. @thm:mct-parameter-derivative teoremini kısmi türevlere birer birer uygularsak $\eta_0$ yakınında $\partial^\beta F(\eta) = \int T^\beta e^{\langle \eta, T \rangle} h \, d\mu$ olur. Baskın yakınsaklık gereğince bu, $\eta$'ya göre süreklidir. Şimdi $A = \ln F$ ve $F > 0$'dır. Dolayısıyla $\partial_i A = \partial_i F / F = E_\eta T_i$ ve şu geçerlidir:
$$ \partial_i \partial_j A = \frac{\partial_i \partial_j F}{F} - \frac{\partial_i F}{F} \cdot \frac{\partial_j F}{F} = E_\eta (T_i T_j) - E_\eta T_i \, E_\eta T_j . $$

2. Hiçbir $\langle a, T \rangle$ sabit değilse @prop:smod-natural-space, $\Xi$'nin herhangi iki noktası için eşitliği dışlar. $\langle a, T \rangle$ sabitse $\eta \in \Xi^\circ$ ve $\eta' = \eta + \varepsilon a \in \Xi$ alın. O zaman $A$, $\eta$'dan $\eta'$'ye giden doğru parçası üzerinde afindir.

3. $\eta \ne \eta'$, $\Xi^\circ$ içinde olsun. $g(s) = A(\eta' + s(\eta - \eta'))$ fonksiyonu $[0, 1]$ üzerinde türevlenebilir ve kesin dışbükeydir, dolayısıyla $g'(1) > g'(0)$ olur. Bu şu demektir:
$$ \langle \eta - \eta', \, \nabla A(\eta) - \nabla A(\eta') \rangle > 0 , $$
Demek ki ortalama dönüşümü birebirdir. Türevi $\operatorname{Cov}_\eta T$'dir. $a \ne 0$ için $\langle a, (\operatorname{Cov}_\eta T) a \rangle = \operatorname{Var}_\eta \langle a, T \rangle > 0$ olur, dolayısıyla matris tersinirdir. @thm:inverse-function gereğince görüntü, noktalarının her birinin çevresinde bir yuvar içerir ve ters $C^1$ sınıfındandır.
:::

::: example ex:smod-gamma (Gama ailesi)
Tablodan $A(\eta) = \ln \Gamma(\eta_1) - \eta_1 \ln(-\eta_2)$'dir. Dolayısıyla şunlar geçerlidir:
$$ \begin{aligned} E X &= \partial_2 A = -\frac{\eta_1}{\eta_2} = \frac{a}{b} , \\ \operatorname{Var} X &= \partial_2^2 A = \frac{\eta_1}{\eta_2^2} = \frac{a}{b^2} , \\ \operatorname{Cov}(\ln X, X) &= \partial_1 \partial_2 A = -\frac{1}{\eta_2} = \frac1b . \end{aligned} $$
:::

::: example ex:smod-truncated ($0$ değeri olmayan Poisson)
Yalnızca en az bir parçacık gelen saniyeleri kaydeden bir detektörün verdiği sayımlar için $x \ge 1$ olmak üzere $P(x) = \frac{1}{e^\lambda - 1} \frac{\lambda^x}{x!}$ olur. $\eta = \ln \lambda$ ile bu, $T(x) = x$ ve $\Xi = \mathbb{R}$ olan bir üstel ailedir ve şunlar geçerlidir:
$$ \begin{aligned} A(\eta) &= \ln\big( e^{e^\eta} - 1 \big) , \\ A'(\eta) &= \frac{\lambda}{1 - e^{-\lambda}} , \\ A''(\eta) &= A'(\eta) \, \big( 1 + \lambda - A'(\eta) \big) . \end{aligned} $$ {#eq:smod-truncated}
@fig:smod-mean-map $A$'yı ve ortalama dönüşümünü gösteriyor. Ortalama dönüşümünün görüntüsü $(1, \infty)$'dur.
:::

::: figure fig:smod-mean-map {fig=p7-smod-mean-map width=0.9 panels=2}
$0$ değeri olmayan Poisson ailesi. (a) $A$ fonksiyonu ve $\eta = 0.8027$ noktasındaki teğeti. Teğetin eğimi $2.5$'tir. (b) $A'$ ortalama dönüşümü $1$'den $\infty$'a artar, dolayısıyla $1$'in üstündeki her ortalama tam olarak bir $\eta$'ya aittir. $2.5$ ortalamasına karşılık gelen $\eta$ değeri kesikli çizgilerle okunur.
:::

::: check chk:smod-exponential
1. Binom dağılımı için $\operatorname{Var} X$'i tablodan bulun.
2. $\theta \in \mathbb{R}$ olan $N(\theta, 1)$ dağılımlarını $T(x) = (x, 2x)$ ile yazın. Bu biçim tam ranklı mıdır? $\eta \mapsto P_\eta$ dönüşümüne ne olur?
3. @thm:smod-cumulants teoreminin 3. maddesi neden $\Xi$'den değil de $\Xi^\circ$'den söz eder?
:::
