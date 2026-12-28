---
title: Minimal yeterli istatistikler
source: content/P7-mathematical-statistics/01-models-sufficiency/04-smod-minimal.md
source_hash: "c77df2b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Poisson modelinde $S$ toplamı da $(S, X_1)$ ikilisi de yeterlidir ve ikili, kimsenin ihtiyaç duymadığı bir parça taşır. Öteki her yeterli istatistiğin bir fonksiyonu olan bir yeterli istatistik arıyoruz.

::: definition def:smod-minimal (Minimal yeterli istatistik)
$S$, değerleri $\mathbb{R}^k$'de ya da σ-cebiri koordinatlar tarafından üretilen $\mathbb{R}^\mathbb{N}$ diziler uzayında olan bir yeterli istatistik olsun. Her $T$ yeterli istatistiği için, model için sıfır kümesi olan bir kümenin dışında $S = H(T)$ eşitliğini sağlayan ölçülebilir bir $H$ dönüşümü varsa, $S$'ye **minimal yeterli istatistik** (minimal sufficient statistic) denir.
:::

İki minimal yeterli istatistik, bir sıfır kümesi farkıyla, birbirinin fonksiyonudur.

## Yoğunlukların oranları

::: theorem thm:smod-minimal-ratio (Oranlar minimaldir) {lean="none: Mathlib has no sufficient statistics"}
$\mathcal{X}$, $\mathbb{R}^m$'nin bir Borel alt kümesi olsun.

1. $P_1, P_2, \ldots$, $\mathcal{X}$ üzerinde olasılık ölçüleri olsun ve $P^* = \sum_j 2^{-j} P_j$ olsun. $S = \big( \frac{dP_1}{dP^*}, \frac{dP_2}{dP^*}, \ldots \big)$ dizisi, $\{P_1, P_2, \ldots\}$ modeli için minimal yeterli bir istatistiktir.
2. $\{P_\theta : \theta \in \Theta\}$, $\mathcal{X}$ üzerinde baskın ölçülü bir model olsun ve $\Theta_0 \subseteq \Theta$, $\{P_\theta : \theta \in \Theta_0\}$ ailesinin sıfır kümeleri bütün modelinkilerle aynı olacak şekilde alınsın. $T$ bütün model için yeterliyse ve $\Theta_0$'ın alt ailesi için minimal yeterliyse, $T$ bütün model için minimal yeterlidir.
:::

::: proof
1. $S$ istatistiği, koordinatları ölçülebilir olan ve $\mathbb{R}^\mathbb{N}$'ye giden bir dönüşümdür, dolayısıyla ölçülebilirdir. Her $\frac{dP_j}{dP^*}$, $S$'nin bir koordinatıdır, yani $S$'nin ölçülebilir bir fonksiyonudur; bu yüzden $S$, @lem:smod-star gereğince yeterlidir. $T$ yeterli olsun. Aynı lemma gereğince, bir $N_j$ $P^*$-sıfır kümesinin dışında $\frac{dP_j}{dP^*} = g_j(T)$ olacak şekilde ölçülebilir $g_j$ fonksiyonları vardır. $H = (g_1, g_2, \ldots)$ olsun. O zaman $\bigcup_j N_j$ kümesinin dışında $S = H(T)$ olur; bu küme $P^*$ için, dolayısıyla her $P_j$ için sıfır kümesidir.

2. $T'$ bütün model için yeterli olsun. Çekirdeği alt aile için de iş görür, dolayısıyla $T'$ orada yeterlidir. Demek ki alt aile için sıfır kümesi olan bir $N$ kümesinin dışında $T = H(T')$ olur. Varsayım gereğince $N$, bütün model için sıfır kümesidir.
:::

Sonlu bir aile, dizinin terimlerinin yinelendiği durumdur.

::: corollary cor:smod-ratio-test (Minimallik için bir test) {lean="none: Mathlib has no sufficient statistics"}
$T$, $\mathbb{R}^m$'nin bir Borel alt kümesi üzerindeki baskın ölçülü bir model için yeterli olsun ve değerleri $\mathbb{R}^k$'de olsun. $\theta_1, \theta_2, \ldots$, dağılımlarının ortak sıfır kümeleri modelin sıfır kümeleri olan parametreler olsun. $P^* = \sum_j 2^{-j} P_{\theta_j}$ alın. $T$, bir sıfır kümesi farkıyla, $\big( \frac{dP_{\theta_j}}{dP^*} \big)_j$ dizisinin ölçülebilir bir fonksiyonuysa $T$ minimal yeterlidir. Modelin bütün dağılımlarının sıfır kümeleri aynıysa, $T$'nin sonlu sayıda $p_{\theta_1}/p_{\theta_0}, \ldots, p_{\theta_J}/p_{\theta_0}$ oranının ölçülebilir bir fonksiyonu olması yeter.
:::

::: proof
$S$ bu dizi olsun. Yeterli bir $T'$ için @thm:smod-minimal-ratio gereğince $S = H(T')$ olur, dolayısıyla sıfır kümeleri farkıyla $T = G(S) = G(H(T'))$'dir. İkinci kısım için $P_{\theta_0}, \ldots, P_{\theta_J}$ ailesini kullanın. $p_{\theta_j}/p_{\theta_0}$ oranı, $P_{\theta_j}$ ve $P_{\theta_0}$'ın $P^*$'a göre yoğunluklarının oranıdır ve ikinci yoğunluk bir sıfır kümesinin dışında pozitiftir.
:::

::: example ex:smod-normal-curve ($N(\theta, \theta^2)$ ailesi)
$X_1, \ldots, X_n$, $\theta > 0$ ve $n \ge 2$ olmak üzere $N(\theta, \theta^2)$'den bir örneklem olsun. O zaman şu geçerlidir:
$$ \ln \frac{p_\theta(x)}{p_1(x)} = \Big( \frac1\theta - 1 \Big) \sum_i x_i - \frac12 \Big( \frac{1}{\theta^2} - 1 \Big) \sum_i x_i^2 - n \ln \theta . $$ {#eq:smod-normal-curve}
Demek ki $T = \big( \sum_i X_i, \sum_i X_i^2 \big)$ yeterlidir. $\theta = \frac12$ ve $\theta = \frac13$ için oranlar $\sum_i x_i - \frac32 \sum_i x_i^2$ ve $2 \sum_i x_i - 4 \sum_i x_i^2$ sayılarını verir. Bu doğrusal denklemlerin determinantı $-4 + 3 = -1$'dir, dolayısıyla $T$'yi belirlerler. @cor:smod-ratio-test gereğince $T$ minimaldir: tek parametreli bu ailenin minimal istatistiğinin iki bileşeni vardır.
:::

::: example ex:smod-interval-minimal (En küçük ve en büyük değer)
@ex:smod-uniform-interval içinde $\theta_1, \theta_2, \ldots$ rasyonel sayıların bir listesi olsun. $p_\theta(x) = 1$ olan her $x$ için $(x_{(n)} - \frac12, x_{(1)} + \frac12)$ açık aralığı $\theta$'yı içerir, dolayısıyla bir $\theta_j$ rasyonel sayısını da içerir ve $p_{\theta_j}(x) = 1$ olur. Demek ki bütün $P_{\theta_j}$'ler için sıfır kümesi olan bir küme, model için sıfır kümesidir. $\frac{dP_{\theta_j}}{dP^*}(x)$ yoğunluğu pozitif olan $\theta_j$ sayıları, bir sıfır kümesinin dışında, bu aralığın rasyonel noktalarıdır. Bunların supremumu $x_{(1)} + \frac12$, infimumu $x_{(n)} - \frac12$'dir. Dolayısıyla $(X_{(1)}, X_{(n)})$, yoğunluklar dizisinin ölçülebilir bir fonksiyonudur ve minimal yeterlidir.
:::

## Sıralanmış örneklem kısaltılamadığında

Bazı ailelerde yalnızca sıra atılabilir. İspat ölçülebilir bir ters ister.

::: lemma lem:smod-inverse (Ölçülebilir bir ters) {lean="none: Mathlib has the stronger MeasurableEmbedding of a continuous injective map on a standard Borel space"}
$F \subseteq \mathbb{R}^n$ kapalı, $e \colon F \to \mathbb{R}^d$ sürekli ve birebir olsun. O zaman $e(F)$ bir Borel kümesidir ve $e^{-1} \colon e(F) \to F$ tersi Borel ölçülebilirdir.
:::

::: proof
$C \subseteq F$ kapalı olsun. O zaman $C$, $C_i = \{x \in C : \lVert x \rVert \le i\}$ kompakt kümelerinin birleşimidir ve $e(C) = \bigcup_i e(C_i)$, kompakt kümelerin sayılabilir bir birleşimidir, yani Borel kümesidir. $C = F$ için bu birinci iddiadır. $C$'nin $e^{-1}$ altındaki ters görüntüsü $e(C)$'dir ve kapalı kümeler $F$'nin Borel kümelerini üretir.
:::

::: example ex:smod-cauchy (Cauchy dağılımı)
Örneklem, $\mathbb{R}$ üzerindeki $\frac{1}{\pi (1 + (x - \theta)^2)}$ yoğunluğundan gelsin. Sıralanmış örneklem @ex:smod-ordered gereğince yeterlidir. Şunları alın:
$$ q_x(\theta) = \prod_{i=1}^n \big( 1 + (x_i - \theta)^2 \big) , \qquad \frac{p_\theta(x)}{p_0(x)} = \frac{q_x(0)}{q_x(\theta)} . $$ {#eq:smod-cauchy}
Hepsi $0$'dan farklı olan $2n$ farklı $\theta_1, \ldots, \theta_{2n}$ değeri alın. $r(\theta) = q_x(\theta)/q_x(0)$ fonksiyonu, $\theta$'ya göre derecesi $2n$ olan ve $r(0) = 1$ koşulunu sağlayan bir polinomdur. $2n$ oran, onun başka $2n$ noktadaki değerlerini verir, dolayısıyla $r$'yi belirler. $r$'nin karmaşık sıfırları, katlarıyla birlikte, $i = 1, \ldots, n$ için $x_i + \mathrm{i}$ ve $x_i - \mathrm{i}$'dir. Bunların gerçek kısımları sıralanmış örneklemi verir.

Demek ki $\{x_1 \le \cdots \le x_n\}$ kapalı kümesi üzerinde, sıralanmış örneklemden $2n$ orana giden dönüşüm birebirdir ve süreklidir. @lem:smod-inverse gereğince sıralanmış örneklem oranların ölçülebilir bir fonksiyonudur ve @cor:smod-ratio-test gereğince minimal yeterlidir.
:::

::: example ex:smod-logistic (Lojistik dağılım)
Yoğunluk $e^{-(x - \theta)} / (1 + e^{-(x - \theta)})^2$'dir. $y_i = e^{-x_i}$ ve $s = e^\theta$ ile $p_\theta(x)/p_0(x)$ oranı $s^n \prod_i (1 + y_i)^2 / (1 + s y_i)^2$ olur. Demek ki $n$ farklı $\theta \ne 0$ değeri için oranlar, derecesi $n$ olan ve $r(1) = 1$ koşulunu sağlayan $r(s) = \prod_i \frac{1 + s y_i}{1 + y_i}$ polinomunu ve onun $-1/y_i$ sıfırlarını belirler. Önceki gibi, sıralanmış örneklem minimal yeterlidir.
:::

@fig:smod-ratio-shapes Cauchy dağılımını normal dağılımla karşılaştırır.

::: figure fig:smod-ratio-shapes {fig=p7-smod-ratio-shapes width=0.95 panels=2}
Büyüklüğü $3$ olan dört örneklemin olabilirlik fonksiyonları; her biri kendi maksimumuna bölünmüştür. Örneklemler $(-2, 1, 4)$, $(4, -2, 1)$, $(0, 1, 2)$ ve $(-1, 0, 4)$'tür ve hepsinin ortalaması $1$'dir. (a) $N(\theta, 1)$ dağılımları için dört eğrinin hepsi aynıdır. (b) Cauchy dağılımları için yalnızca ilk ikisi aynıdır ve bu iki örneklem aynı değerleri başka bir sırayla içerir. Kalın eğri ilk iki örnekleme, ince düz eğri $(0, 1, 2)$'ye, kesikli eğri ise $(-1, 0, 4)$'e aittir.
:::

::: pitfall pit:smod-one-number (Kısa, az bileşenli demek değildir)
@lem:smod-one-number ile elde edilen $J(X_{(1)}, \ldots, X_{(n)})$ sayısı tek bir gerçek sayıdır ve Cauchy ailesi için minimal yeterlidir. Demek ki minimal olmak, bileşenlerin sayısı hakkında hiçbir şey söylemez.
:::

## Minimal bir istatistik vardır

::: proposition prop:smod-minimal-exists (Varlık) {lean="none: Mathlib has no sufficient statistics"}
$\mathbb{R}^m$'nin bir $\mathcal{X}$ Borel alt kümesi üzerindeki baskın ölçülü her modelin minimal yeterli bir istatistiği vardır.
:::

::: proof
$P^*$, @lem:smod-halmos-savage içindeki gibi olsun ve $f_\theta = \frac{dP_\theta}{dP^*}$ olsun. Önce, $L^1(P^*)$'ın sayılabilir yoğun bir kümesi vardır. $\mathcal{C}$, köşeleri rasyonel olan kutuların $\mathcal{X}$ içinde ürettiği sayılabilir cebir olsun. $P^*(A \mathbin{\triangle} C)$ istediğimiz kadar küçük olacak şekilde $C \in \mathcal{C}$ kümeleriyle yaklaşılabilen $A$ kümeleri bir σ-cebir oluşturur, dolayısıyla bütün Borel kümeleri bu türdendir. @thm:lsp-dense gereğince basit fonksiyonlar yoğundur; o zaman $C \in \mathcal{C}$ için $\mathbf{1}_C$ gösterge fonksiyonlarının rasyonel katsayılı doğrusal bileşimleri de yoğundur.

Sayılabilir yoğun bir kümesi olan bir metrik uzayın her alt kümesinin de sayılabilir yoğun bir kümesi vardır. Demek ki $\Theta$ içinde öyle bir $\theta_1, \theta_2, \ldots$ dizisi vardır ki her $f_\theta$, $(f_{\theta_j})$ dizisinin terimlerinin $L^1(P^*)$ içindeki bir limitidir. Her $N$ ve $j$ için şu geçerlidir:
$$ P_\theta(N) \le P_{\theta_j}(N) + \int \lvert f_\theta - f_{\theta_j} \rvert \, dP^* . $$ {#eq:smod-l1-null}
$N$ bütün $P_{\theta_j}$'ler için sıfır kümesiyse sağ taraf istediğimiz kadar küçük olur, dolayısıyla $P_\theta(N) = 0$'dır. Alt ailenin sıfır kümeleri modelinkilerle aynıdır.

$Q^* = \sum_j 2^{-j} P_{\theta_j}$ olsun ve $S$, $s_j = \frac{dP_{\theta_j}}{dQ^*}$ yoğunluklarının dizisi olsun. @thm:smod-minimal-ratio teoreminin 1. maddesi gereğince $S$, alt aile için minimal yeterlidir. $\theta \in \Theta$ için, $L^1(P^*)$ içinde $f_{\theta_{j_i}} \to f_\theta$ olacak şekilde indisler seçin. Zincir kuralı gereğince $\int \lvert s_{j_i} - \frac{dP_\theta}{dQ^*} \rvert \, dQ^*$, @eq:smod-l1-null içindeki integralle aynıdır, dolayısıyla $0$'a yakınsar. Markov eşitsizliği gereğince bu, ölçüde yakınsamadır ve @prop:lsp-riesz-subsequence gereğince bir alt dizi $Q^*$'a göre hemen hemen kesin olarak yakınsar. Limiti, $S$'nin koordinatlarının ölçülebilir bir fonksiyonudur. Demek ki $Q^*$'a göre hemen hemen kesin olarak $\frac{dP_\theta}{dQ^*} = g_\theta(S)$ olur ve $S$, $P^*$ yerine $Q^*$ alınarak @lem:smod-star gereğince bütün model için yeterlidir. @thm:smod-minimal-ratio teoreminin 2. maddesi gereğince minimaldir.
:::

::: check chk:smod-minimal
1. Ortalaması $\lambda > 0$ olan on Poisson sayımı için toplamın minimal yeterli olduğunu $\lambda = 1$ ve $\lambda = 2$ değerleriyle gösterin.
2. Poisson modelinde $S$ toplamı ve $(S, X_1)$ ikilisi yeterlidir. $S$, ikilinin bir fonksiyonu mudur? İkili, $S$'nin bir fonksiyonu mudur?
3. @prop:smod-minimal-exists önermesinin ispatının hangi adımı @ex:smod-not-dominated içindeki model için geçersizdir?
:::
