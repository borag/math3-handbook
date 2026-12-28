---
title: Modeller ve yoğunluklar
source: content/P7-mathematical-statistics/01-models-sufficiency/02-smod-models.md
source_hash: "7367782a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir [[statistical-model|istatistiksel model]], aynı ölçülebilir $(\mathcal{X}, \mathcal{A})$ uzayı üzerindeki olasılık ölçülerinden oluşan bir $\{P_\theta : \theta \in \Theta\}$ ailesidir. Her $\theta \in \Theta$ için $P_\theta(N) = 0$ ise $N \in \mathcal{A}$ kümesine *model için sıfır kümesi* deriz. Bir [[statistic|istatistik]], $\mathcal{X}$'ten ölçülebilir bir uzaya giden ölçülebilir bir $T$ dönüşümüdür.

## Bütün dağılımlar için bir ölçü

::: definition def:smod-dominated (Baskın ölçülü model)
$\mathcal{A}$ üzerinde, her $\theta \in \Theta$ için $P_\theta \ll \mu$ koşulunu sağlayan σ-sonlu bir $\mu$ ölçüsü varsa, $\{P_\theta : \theta \in \Theta\}$ modeline **baskın ölçülü model** (dominated model) denir. $P_\theta$'nın değerleri $[0, \infty)$ içinde olan bir yoğunluğunu $p_\theta = \frac{dP_\theta}{d\mu}$ ile yazarız.
:::

Yoğunluklar @thm:radn-radon-nikodym gereğince vardır. Sayılabilir bir uzayda sayma ölçüsünü alın; bu durumda $p_\theta(x) = P_\theta(\{x\})$ olur. $X = (X_1, \ldots, X_n)$, $\mu$'ye göre yoğunluğu $p_\theta$ olan bir dağılımdan alınmış bir örneklemse, $X$'in $\mu^{\otimes n}$ çarpım ölçüsüne göre yoğunluğu $p_\theta(x_1) \cdots p_\theta(x_n)$'dir.

Bir yoğunluk yalnızca bir $\mu$-sıfır kümesi farkıyla belirlidir ve bu küme her $\theta$ için başka bir küme olabilir. Sayılamaz bir $\Theta$ için bu sıfır kümelerinin birleşimi bütün uzay olabilir.

::: pitfall pit:smod-versions (Bir olabilirlik için bir sürüm gerekir)
$P_\theta$, $\mathbb{R}$ üzerindeki $N(\theta, 1)$ normal dağılımı olsun ve $x \ne \theta$ için $\tilde p_\theta(x) = \frac{1}{\sqrt{2\pi}} e^{-(x - \theta)^2/2}$, ayrıca $\tilde p_\theta(\theta) = 0$ olsun. Her $\tilde p_\theta$, $P_\theta$'nın bir yoğunluğudur, çünkü yalnızca bir noktada değiştirilmiştir. Ama her $x$ gözlemi için $\theta \mapsto \tilde p_\theta(x)$ fonksiyonunun maksimumu yoktur: $\theta \to x$ iken supremumuna yaklaşır, $\theta = x$ noktasında ise $0$'dır. Bu yüzden bir olabilirlik fonksiyonu hakkındaki bir ifade, yoğunluğun hangi sürümünün alındığını belirtir.
:::

::: example ex:smod-not-dominated (Baskın ölçülü olmayan bir model)
Her $\theta$ gerçek sayısı için $X = \theta + \varepsilon$ olsun; burada $\varepsilon$, $0$ ya da $1$'dir ve her birinin olasılığı $\frac12$'dir. O zaman $P_\theta(\{\theta\}) = \frac12$ olur. σ-sonlu bir $\mu$ ölçüsünün bu dağılımların hepsi için baskın ölçü olduğunu varsayın. O zaman her $\theta$ gerçek sayısı için $\mu(\{\theta\}) > 0$ olur. Gerçek sayı doğrusu, $\mu(B_i) < \infty$ olan sayılabilir çoklukta $B_i$ kümesinin birleşimidir ve $B_i$ içinde $\mu(\{\theta\}) \ge \frac1m$ olan en çok $m \, \mu(B_i)$ tane $\theta$ noktası vardır. Demek ki yalnızca sayılabilir çoklukta noktanın ölçüsü pozitiftir; bu bir çelişkidir.
:::

## Sayılabilir bir alt aile yeter

Sıradaki lemma, modelin kendisinden bir baskın ölçü kurar. @fig:smod-null-sets fikri gösteriyor.

::: figure fig:smod-null-sets {fig=p7-smod-null-sets width=0.95 panels=2}
$0 \le \theta \le 4$ için $(\theta - \frac12, \theta + \frac12)$ üzerindeki düzgün dağılımlar. (a) Her yatay doğru parçası, parametresi $\theta$ olan dağılımın desteğidir. $\theta = 0, 1, 2, 3, 4$ için çizilen beş kalın parça, dört uç nokta farkıyla, doğrunun bütün parçaların birlikte örttüğü kısmını örter. (b) Bu beş dağılımın eşit ağırlıklı karışımının yoğunluğu. Karışım için sıfır kümesi olan bir küme, modelin her dağılımı için sıfır kümesidir.
:::

::: lemma lem:smod-halmos-savage (Halmos-Savage) {lean="none: Mathlib has no dominated families of laws"}
$\{P_\theta : \theta \in \Theta\}$, σ-sonlu bir $\mu$ baskın ölçüsü olan ve boş olmayan bir model olsun. O zaman $\Theta$ içinde, terimleri yinelenebilen öyle bir $\theta_1, \theta_2, \ldots$ dizisi vardır ki her $N \in \mathcal{A}$ için şu geçerlidir:
$$ P_{\theta_j}(N) = 0 \text{ şu değerlerin hepsi için: } j \quad \text{ancak ve ancak şu geçerliyse:} \quad P_\theta(N) = 0 \text{ şu değerlerin hepsi için: } \theta \in \Theta . $$
Dolayısıyla
$$ P^* = \sum_{j=1}^\infty 2^{-j} P_{\theta_j} $$ {#eq:smod-pstar}
olasılık ölçüsü her $\theta$ için $P_\theta \ll P^*$ koşulunu ve $P^* \ll \mu$ koşulunu sağlar. $P^*$ ölçüsünün sıfır kümeleri modelin sıfır kümeleridir.
:::

::: proof
$\mu$'nün yerine, sıfır kümeleri aynı olan sonlu bir ölçü koyabiliriz. Gerçekten, $\mathcal{X}$'i ölçüleri sonlu olan ayrık $B_1, B_2, \ldots$ kümelerine ayırın ve $\sum_i 2^{-i} \mu(A \cap B_i)/(1 + \mu(B_i))$ ölçüsünü alın. Bu yüzden $\mu(\mathcal{X}) < \infty$ olsun.

Her $\theta$ için bir $p_\theta$ yoğunluğu seçin ve $S_\theta = \{x : p_\theta(x) > 0\}$ alın. Sayılabilir bir $C \subseteq \Theta$ kümesi için $S_C = \bigcup_{\theta \in C} S_\theta$ olsun; bu küme ölçülebilirdir. $s$, $\mu(S_C)$'nin bütün sayılabilir $C$ kümeleri üzerinden supremumu olsun. O zaman $s \le \mu(\mathcal{X}) < \infty$ olur. $\mu(S_{C_n}) \to s$ olacak şekilde sayılabilir $C_n$ kümeleri seçin ve $C$ bunların birleşimi olsun. $C$ sayılabilirdir ve $\mu(S_C) = s$'dir. Her $\theta \in \Theta$ için şu geçerlidir:
$$ \mu(S_\theta \setminus S_C) = \mu(S_{C \cup \{\theta\}}) - \mu(S_C) \le s - s = 0 . $$ {#eq:smod-largest}

Şimdi her $c \in C$ için $P_c(N) = 0$ olsun. O zaman $\int_N p_c \, d\mu = 0$'dır ve $S_c$ üzerinde $p_c > 0$'dır, dolayısıyla $\mu(N \cap S_c) = 0$ olur. Sayılabilir $C$ kümesi üzerinden birleşim $\mu(N \cap S_C) = 0$ verir. Herhangi bir $\theta \in \Theta$ için $N \cap S_\theta$ kümesi $(N \cap S_C) \cup (S_\theta \setminus S_C)$ içinde kalır, dolayısıyla @eq:smod-largest gereğince bir $\mu$-sıfır kümesidir. Buradan $P_\theta(N) = P_\theta(N \cap S_\theta) = 0$ çıkar. Öteki yön, $C \subseteq \Theta$ olduğu için geçerlidir. $\theta_1, \theta_2, \ldots$, $C$'nin bir listesi olsun; $C$ sonluysa listede yinelemeler olur. Bir $N$ kümesi ancak ve ancak her $P_{\theta_j}$ için sıfır kümesi ise $P^*$ için sıfır kümesidir, dolayısıyla $P^*$'ın sıfır kümeleri modelinkilerdir. $\mu(N) = 0$ ise bütün $P_{\theta_j}(N)$ değerleri $0$'dır, dolayısıyla $P^* \ll \mu$ olur.
:::

Bu, **Halmos-Savage lemması**dır (Halmos-Savage lemma) [@halmossavage1949]. $P^*$'a göre hemen hemen kesin olarak geçerli olan bir ifade, her $\theta$ için $P_\theta$'ya göre hemen hemen kesin olarak geçerlidir.

$N(\theta, 1)$ normal dağılımlarında olduğu gibi bütün dağılımların sıfır kümeleri aynıysa bir dağılım yeter: herhangi bir $\theta_1$ için $P^* = P_{\theta_1}$ alınır.

::: check chk:smod-models
1. $\theta > 0$ için $(0, \theta)$ üzerindeki düzgün dağılımlar için @lem:smod-halmos-savage içindeki gibi bir $\theta_1, \theta_2, \ldots$ dizisi bulun. Bir değer yeter mi?
2. $\mathbb{R}$ üzerindeki bütün olasılık ölçülerinin ailesi baskın ölçülü müdür? Ya doğal sayılar kümesi üzerindeki bütün olasılık ölçülerinin ailesi?
3. Lemmanın ispatı $\mu$'nün σ-sonlu olmasını nerede kullanır?
:::
