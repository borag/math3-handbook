---
title: "Yalnız bir biçimde"
source: content/N16-ergodic-theory/10-ergodic-decomposition/05-edc-unique.md
source_hash: "387a8a28"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aynı $\mu$, başka bir biçimde de ergodik ölçülerin bir ortalaması olabilir mi? Bunu sonsuz çoklukta ölçü için sormak üzere, ölçülerden oluşan bir küme üzerinde bir ölçüye ihtiyacımız var.

$\mathcal{M}(X)$, $\mathcal{B}$ üzerindeki olasılık ölçülerinin kümesi olsun; üzerindeki σ-cebir, $A \in \mathcal{B}$ olmak üzere bütün $\nu \mapsto \nu(A)$ dönüşümlerini ölçülebilir yapan en küçük σ-cebir olsun. O zaman her sınırlı ölçülebilir $f$ için $\nu \mapsto \int f \, d\nu$ ölçülebilirdir. $\mathcal{E}(X, T)$, $T$'nin koruduğu ve $T$'yi ergodik yapan $\nu \in \mathcal{M}(X)$ ölçülerinin kümesi olsun. $\mathcal{M}(X)$ üzerindeki bir $P$ olasılık ölçüsü için $P$'nin *ortalaması* $\mu(A) = \int \nu(A) \, dP(\nu)$ ölçüsüdür. O zaman sınırlı ölçülebilir $f$ için $\int f \, d\mu = \int \big( \int f \, d\nu \big) dP(\nu)$ de geçerlidir.

::: proposition prop:edc-unique (Ayrışım biriciktir)
$X$ standart bir uzay ve $T : X \to X$ ölçülebilir olsun.

1. $\mathcal{E}(X, T)$ kümesi $\mathcal{M}(X)$ içinde ölçülebilirdir.
2. $T$, $\mu$'yü korusun ve $\mu_x$, $\mathcal{I}$'nin koşullu ölçüleri olsun. $\mu$'nün $x \mapsto \mu_x$ dönüşümü altındaki görüntüsü, $\mathcal{M}(X)$ üzerinde $P(\mathcal{E}(X, T)) = 1$ olan ve ortalaması $\mu$ olan bir $P$ olasılık ölçüsüdür.
3. Bu iki özelliği taşıyan yalnızca bu $P$'dir.
:::

::: proof
$D \subseteq C(K)$ önceki gibi sayılabilir ve yoğun olsun.

*1. madde.* $\nu$ ölçüsü ancak ve ancak bütün $f \in D$ için $\int f \circ T \, d\nu = \int f \, d\nu$ ise değişmezdir. Bunlar sayılabilir çoklukta ölçülebilir koşuldur. Değişmez bir $\nu$ için @thm:edc-ergodic-decomposition ispatının sonu şunu gösterir: bütün $f \in D$ için $L^2(\nu)$ içinde $A_N f \to \int f \, d\nu$ ise $\nu$ ergodiktir. Karşıtı @thm:bkh-von-neumann teoremidir. Demek ki değişmez $\nu$ için ergodiklik, bütün $f \in D$ için, $N \to \infty$ iken $\int \lvert A_N f \rvert^2 \, d\nu - ( \int f \, d\nu )^2 \to 0$ olması demektir. Her terim $\nu$'nün ölçülebilir bir fonksiyonudur, dolayısıyla $\mathcal{E}(X, T)$ ölçülebilirdir.

*2. madde.* Her $x \mapsto \mu_x(A)$ ölçülebilir olduğundan $x \mapsto \mu_x$ dönüşümü ölçülebilirdir. Gerisi @thm:edc-ergodic-decomposition teoremidir.

*3. madde.* $Q$ iki özelliği taşısın. $G$, bütün $f \in D$ için $A_N f(x) \to \int f \, d\mu_x$ olan $x$'lerin kümesi olsun. O zaman @thm:bkh-birkhoff gereğince $\mu(G) = 1$'dir. $\mu$, $Q$'nun ortalaması olduğundan $Q$'ya göre hemen hemen her $\nu$ için $\nu(G) = 1$'dir. Ayrıca ergodik olan böyle bir $\nu$ alın. $\nu$'ye göre hemen hemen her $x$ için, $f \in D$ olmak üzere $A_N f(x)$ ortalamaları, $\nu$ için @thm:bkh-birkhoff gereğince $\int f \, d\nu$'ye, ayrıca $\int f \, d\mu_x$'e yakınsar. Demek ki $\nu$'ye göre hemen hemen her $x$ için $\mu_x = \nu$'dür. $\mathcal{M}(X)$ üzerindeki her sınırlı ölçülebilir $F$ için bu şunu verir:
$$ \int F(\mu_x) \, d\mu(x) = \int \Big( \int F(\mu_x) \, d\nu(x) \Big) dQ(\nu) = \int F(\nu) \, dQ(\nu) . $$ {#eq:edc-law}
Sol taraf $\int F \, dP$'dir. Demek ki $Q = P$'dir.
:::

@fig:edc-simplex üç ergodik ölçünün bulunduğu durumu gösterir.

::: figure fig:edc-simplex {fig=n16-edc-simplex width=0.95 panels=2}
Sol: $\nu_1, \nu_2, \nu_3$ olmak üzere üç ergodik ölçüsü olan bir sistem. $\mu$ ölçüsü, ağırlıkların yalnız bir seçimi için bunların kütle merkezidir. Sağ: bir karede merkezin köşelerle iki gösterimi vardır. Demek ki bir kare, bir dönüşümün değişmez ölçülerinin kümesi değildir.
:::

Kompakt bir metrik uzayın sürekli bir dönüşümü için @thm:uqe-extreme gereğince ergodik ölçüler $M(X, T)$'nin [[extreme-point-convex|uç noktalarıdır]]. Choquet teoremi, metriklenebilir kompakt dışbükey bir kümede her noktanın, uç noktalar üzerindeki bir olasılık ölçüsünün ortalaması olduğunu söyler [@phelps2001, Bölüm 3]. Değişmez ölçüler için bu ölçü biriciktir.

::: example ex:edc-coins (İki paranın bir karışımı)
Biri $0.3$, öbürü $0.6$ olasılıkla tura gelen iki paradan birini, her birini $\frac12$ olasılıkla alın. Sonra bu parayı sonsuza kadar atın. $\{0, 1\}^{\mathbb{N}}$ üzerindeki $\mu$ dağılımı $\frac12 (\nu_{0.3} + \nu_{0.6})$'dır; burada $\nu_p$, $\nu_p(x_0 = 1) = p$ olan Bernoulli ölçüsüdür. Kaydırma $\mu$'yü korur ve her $\nu_p$ ergodiktir (@prop:mps-bernoulli-ergodic), dolayısıyla $\nu_{0.3}$ ve $\nu_{0.6}$ ergodik parçalardır. İlk atış $0.45$ olasılıkla turadır. İlk iki atışın ikisi de $\frac12 (0.09 + 0.36) = 0.225$ olasılıkla turadır ve bu, $0.45^2 = 0.2025$'ten büyüktür. Demek ki atışlar bağımsız değildir. @fig:edc-coins içinde turaların oranı hangi paranın alındığını gösterir.
:::

::: figure fig:edc-coins {fig=n16-edc-coins width=0.85}
@ex:edc-coins karışımının 200 dizisi ve $n$ atıştan sonra turaların oranı. Eğriler $0.3$ ve $0.6$'ya gider, hiçbiri ortalama olan $0.45$'e gitmez.
:::

$\mu$, $\{0, 1\}^{\mathbb{N}}$ üzerinde, yerlerin sonlu permütasyonları altında değişmeyen bir ölçü olsun. De Finetti teoremi (@prop:mconv-de-finetti) gereğince $\mu$, $0 \le \theta \le 1$ olmak üzere $\nu_\theta$'ların bir ortalamasıdır. Bütün $\nu_\theta$'lar kaydırma için ergodiktir, dolayısıyla @prop:edc-unique gereğince $\mu$'nün ergodik parçaları bunlardır.

Entropi de ayrışıma saygı gösterir. İki parça durumu @exr:kse-affine alıştırmasıdır.

::: proposition prop:edc-entropy (Entropi parçalar üzerinden ortalamadır)
Ergodik parçaları $\mu_x$ olan standart bir sistem için $h_\mu(T) = \int h_{\mu_x}(T) \, d\mu(x)$ olur.
:::

Bu, @exr:edc-entropy içinde ispatlanır.

::: check chk:edc-unique
1. @ex:edc-coins içindeki gibi $\mu = \frac12(\nu_{0.3} + \nu_{0.6})$ olsun. @prop:edc-unique önermesinin $P$'si nedir ve $\mu$'nün bit cinsinden entropisi nedir?
2. İki $\nu \ne \nu'$ ergodik ölçüsü için, ergodik $\rho$ ve $\rho'$ ile $\frac12(\nu + \nu') = \frac12(\rho + \rho')$'dür. Ne çıkar?
3. İki paranın karışımı, bir $p$ için bir Bernoulli ölçüsü müdür?
:::
