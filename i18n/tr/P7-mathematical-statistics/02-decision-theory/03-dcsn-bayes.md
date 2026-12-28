---
title: Bayes kuralları
source: content/P7-mathematical-statistics/02-decision-theory/03-dcsn-bayes.md
source_hash: "b4407224"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kural seçmenin ikinci yolu, riskin ağırlıklı bir ortalamasıdır. $\Theta$ bir Öklid uzayının bir Borel alt kümesi olsun, $L$ kaybı $\Theta \times A$ üzerinde ölçülebilir olsun ve $P_\theta(B)$, her ölçülebilir $B \subseteq \mathcal{X}$ için $\theta$'ya göre ölçülebilir olsun. Bir $\pi$ [[prior-distribution|önsel]]i, yani $\Theta$ üzerinde bir olasılık ölçüsü için, bir $\delta$ kuralının [[bayes-risk|Bayes riski]] ve $r(\pi)$ şunlardır:
$$ r(\pi, \delta) = \int_\Theta R(\theta, \delta) \, \pi(d\theta) , \qquad r(\pi) = \inf_\delta r(\pi, \delta) , $$ {#eq:dcsn-bayes-risk}
burada infimum, rastgeleleştirilmiş olsun ya da olmasın bütün kurallar üzerinden alınır. $r(\pi, \delta) = r(\pi) < \infty$ koşulunu sağlayan bir $\delta$ kuralına $\pi$ için **Bayes kuralı** (Bayes rule) denir.

## Sonsal kaybı en küçük yapan kural

$\vartheta$, dağılımı $\pi$ olan rastgele bir parametre olsun ve $X$'in $\vartheta = \theta$ verildiğinde dağılımı $P_\theta$ olsun. $X$'in bu deneydeki dağılımını $M$ ile yazın: $M(B) = \int P_\theta(B) \, \pi(d\theta)$. @lem:smod-regular-vector gereğince $\vartheta$'nın $X$ verildiğinde düzenli bir koşullu dağılımı, yani her $x$ için $\Theta$ üzerinde bir $\Pi(d\theta \mid x)$ olasılığı vardır. Bu, [[posterior-distribution|sonsal dağılım]]dır. $P_\theta$ dağılımlarının σ-sonlu bir $\mu$ ölçüsüne göre $p_\theta$ yoğunlukları varsa ve $(\theta, x) \mapsto p_\theta(x)$ ölçülebilirse, $M$'ye göre hemen her $x$ için şu geçerlidir:
$$ \Pi(d\theta \mid x) = \frac{p_\theta(x) \, \pi(d\theta)}{m(x)} , \qquad m(x) = \int_\Theta p_\theta(x) \, \pi(d\theta) , $$ {#eq:dcsn-posterior}
Gerçekten, $m$, $M$'nin bir yoğunluğudur, dolayısıyla hemen hemen kesin olarak $0 < m(X) < \infty$ olur ve Tonelli teoremi $\mathbb{P}(\vartheta \in D, X \in B) = \int_B \Pi(D \mid x) \, M(dx)$ verir. $a$ eyleminin *sonsal kaybı* şudur:
$$ \rho(a \mid x) = \int_\Theta L(\theta, a) \, \Pi(d\theta \mid x) . $$ {#eq:dcsn-posterior-loss}

::: theorem thm:dcsn-bayes (Bayes kuralları sonsal kaybı en küçük yapar) {lean="none: Mathlib has ProbabilityTheory.IsBayesEstimator for nonrandomized estimators, but not the converse"}
$\pi$ için Bayes riski sonlu olan bir kural bulunsun. $\delta_\pi$ bir karar kuralı, yani $\mathcal{X}$'ten $A$'ya ölçülebilir bir dönüşüm olsun ve şunu sağlasın:
$$ \rho(\delta_\pi(x) \mid x) = \inf_{a \in A} \rho(a \mid x) \qquad \text{şu noktalar için: } M\text{-hemen her } x . $$ {#eq:dcsn-minimizer}
O zaman $\delta_\pi$, $\pi$ için bir Bayes kuralıdır. Bir $\delta$ kuralı ancak ve ancak $M$'ye göre hemen her $x$ için $\delta(x, \cdot)$'nin bütün kütlesi $\rho(\cdot \mid x)$'in en küçük olduğu $a$ noktalarında ise $\pi$ için bir Bayes kuralıdır.
:::

::: proof
$\delta$ herhangi bir kural olsun. Her şey negatif olmadığından Tonelli teoremi ve @thm:cexp-disintegration şunu verir:
$$ \begin{aligned} r(\pi, \delta) &= \mathbb{E} \int_A L(\vartheta, a) \, \delta(X, da) \\ &= \int_{\mathcal{X}} \int_A \rho(a \mid x) \, \delta(x, da) \, M(dx) . \end{aligned} $$ {#eq:dcsn-bayes-exchange}
$\rho^*(x) = \rho(\delta_\pi(x) \mid x)$ olsun. İçteki integral hemen her $x$ için en az $\rho^*(x)$'tir ve $\delta_\pi$ kuralı için $\rho^*(x)$'tir. Demek ki $r(\pi, \delta) \ge r(\pi, \delta_\pi)$ olur ve varsayım gereğince sağ taraf sonludur. Bu, $\delta_\pi$'nin bir Bayes kuralı olduğunu gösterir.

$r(\pi, \delta) - r(\pi, \delta_\pi)$ farkı, $\int_A (\rho(a \mid x) - \rho^*(x)) \, \delta(x, da) \ge 0$'ın integralidir. Fark ancak ve ancak bu fonksiyon $M$'ye göre hemen her $x$ için $0$ ise $0$'dır. Bu, son ifadedeki koşuldur.
:::

Teorem, ölçülebilir bir minimum noktasının var olduğunu varsayar. Sonlu bir $A$ kümesi için vardır: bir listede $\rho(a \mid x)$'in en küçük olduğu ilk eylemi alın.

::: example ex:dcsn-three-losses (Ortalama, ortanca, kesim noktası)
*Kare kayıp.* $A = \mathbb{R}^k \supseteq \Theta$ ve $L(\theta, a) = \lvert a - \theta \rvert^2$ olsun. Bir kuralın Bayes riski sonluysa @eq:dcsn-bayes-exchange gereğince hemen her $x$ için, bir $a$ için $\rho(a \mid x) < \infty$ olur. Demek ki sonsal dağılımın ikinci momenti sonludur, bir $\bar\theta(x)$ ortalaması vardır ve şu geçerlidir:
$$ \rho(a \mid x) = \lvert a - \bar\theta(x) \rvert^2 + \rho(\bar\theta(x) \mid x) . $$ {#eq:dcsn-posterior-mean}
Sonsal ortalama tek minimum noktasıdır. Bütün Bayes kuralları $M$'ye göre hemen her $x$ için onunla aynıdır.

*Mutlak kayıp.* $A = \mathbb{R}$ ve $L(\theta, a) = \lvert a - \theta \rvert$ için sonsal dağılımın her ortancası bir minimum noktasıdır (@prop:conj-posterior-median). En küçük ortanca $x$'in ölçülebilir bir fonksiyonudur.

*Bir test.* $c_0, c_1 > 0$ olsun. Kayıp, $\theta \in \Theta_0$ iken $\Theta_0$'ın reddedilmesi için $c_0$, öteki yanlış karar için $c_1$ olsun. O zaman $\rho(1 \mid x) = c_0 \, \Pi(\Theta_0 \mid x)$ ve $\rho(0 \mid x) = c_1 (1 - \Pi(\Theta_0 \mid x))$ olur. Bir Bayes kuralı, $\Pi(\Theta_0 \mid x) < \frac{c_1}{c_0 + c_1}$ ise reddeder, ters yöndeki kesin eşitsizlik geçerliyse reddetmez. Eşitlikte ne isterse yapabilir.
:::

@fig:dcsn-posterior-loss, $10$ atışta $2$ tura gösteren bir madenî para ve $p$'nin düzgün önseli için bu üç kararı gösteriyor. Sonsal dağılım, ortalaması $0.25$, ortancası $0.236$ olan $\operatorname{Beta}(3, 9)$'dur.

::: figure fig:dcsn-posterior-loss {fig=p7-dcsn-posterior-loss width=1.0 panels=2}
(a) $10$ atışta $2$ turadan sonra, düzgün önsel için $p$'nin sonsal yoğunluğu. Düz düşey çizgi ortalama, kesikli çizgi ortancadır. $\frac12$'nin sağındaki boyalı alan, $p \ge \frac12$ hipotezinin $0.033$ olan sonsal olasılığıdır. Maliyetleri eşit bir test bu hipotezi reddeder. (b) $a$ kestiriminin sonsal kaybı: ortalamada en küçük olan kare kayıp (düz) ve ortancada en küçük olan mutlak kayıp (kesikli).
:::

## Bir Bayes kuralı ne zaman kabul edilebilirdir?

Bir Bayes kuralından daha iyi olan bir kuralın Bayes riski daha büyük değildir, dolayısıyla o da bir Bayes kuralıdır. İki varsayım bu durumu dışlar.

::: proposition prop:dcsn-bayes-admissible (Kabul edilebilir Bayes kuralları) {lean="none: Mathlib has no admissible rules"}
$\delta_\pi$, $\pi$ önseli için bir Bayes kuralı olsun.

1. $\pi$ için her $\delta$ Bayes kuralının, $\theta \in \Theta$ olmak üzere her $P_\theta$ altında sıfır kümesi olan bir kümenin dışındaki bütün $x$'ler için $\delta(x, \cdot) = \delta_\pi(x, \cdot)$ eşitliğini sağladığını varsayın. O zaman $\delta_\pi$ kabul edilebilirdir.
2. $\delta_\pi$'nin risk fonksiyonunun sonlu olduğunu, risk fonksiyonu sonlu olan her kuralın risk fonksiyonunun sürekli olduğunu ve $\Theta$'nın boş olmayan her $U$ açık alt kümesi için $\pi(U) > 0$ olduğunu varsayın. O zaman $\delta_\pi$ kabul edilebilirdir.
:::

::: proof
$\delta$, $\delta_\pi$'den daha iyi olsun. O zaman $r(\pi, \delta) \le r(\pi, \delta_\pi) = r(\pi)$ olur, dolayısıyla $\delta$ bir Bayes kuralıdır. 1. maddede iki kural, her $P_\theta$ altında sıfır kümesi olan bir kümenin dışında aynıdır. Demek ki risk fonksiyonları aynıdır ve $\delta$ daha iyi değildir. 2. maddede iki risk fonksiyonu da sonlu, dolayısıyla süreklidir. Bir $\theta_0$ noktasında $R(\theta_0, \delta_\pi) - R(\theta_0, \delta)$ farkı $2\varepsilon > 0$'dır, dolayısıyla $\theta_0$'ın $\Theta$ içindeki bir $U$ açık komşuluğunda en az $\varepsilon$'dur. Fark hiçbir yerde negatif değildir. Demek ki $r(\pi, \delta_\pi) - r(\pi, \delta) \ge \varepsilon \, \pi(U) > 0$ olur; bu, $\delta_\pi$'nin bir Bayes kuralı olmasıyla çelişir.
:::

Madde 1 için Bayes kuralının $M$-sıfır kümeleri farkıyla tek olması yetmez. Bir madenî paranın önselinin kütlesi yalnızca $p = 0$ noktasında olsun. $M$ altında turanın olasılığı $0$'dır, dolayısıyla turadan sonraki sonsal dağılım belirlenmiş değildir. $M$'nin sıfır kümeleri her $P_\theta$ için sıfır kümesiyse iki koşul aynıdır. Bu, normal dağılımlar ve her önsel için geçerlidir. Binom verileri için, $(0, 1)$ içinde kütlesi olan her önsel için geçerlidir. Demek ki kare kayıp için, $\operatorname{Beta}(a, b)$ önsellerinin $\frac{a + X}{a + b + n}$ sonsal ortalamalarının hepsi kabul edilebilirdir.

## Kütlesi sonsuz olan ölçüler

@eq:dcsn-posterior formülü, olasılık olmayan bazı ölçüler için de anlamlıdır. $\pi$, $\Theta$ üzerinde $\pi(\Theta) = \infty$ olan σ-sonlu bir ölçü olsun ve her $P_\theta$ için sıfır kümesi olan bir kümenin dışındaki bütün $x$'ler için $0 < m(x) < \infty$ olsun. O zaman @eq:dcsn-posterior bu $x$'ler için bir olasılık tanımlar. Bu dağılım için @eq:dcsn-posterior-loss içindeki sonsal kaybı, yine modelin bir sıfır kümesinin dışında, en küçük yapan bir kurala $\pi$ için **genelleştirilmiş Bayes kuralı** (generalized Bayes rule) denir. $N(\theta, 1)$ dağılımlı $X$ ve $\mathbb{R}$ üzerindeki $\pi$ Lebesgue ölçüsü için $m(x) = 1$ elde ederiz ve sonsal dağılım $N(x, 1)$'dir. Demek ki $X$, kare kayıp için genelleştirilmiş bir Bayes kuralıdır.

Böyle bir kuralın Bayes riski sonsuz olabilir, dolayısıyla @prop:dcsn-bayes-admissible uygulanmaz. Gerçekte $X$, $1$ boyutta kabul edilebilirdir (@sec:dcsn-admissibility), $3$ boyutta ise değildir (@sec:dcsn-stein).

::: check chk:dcsn-bayes
1. Bir madenî paranın tura olasılığı $\frac13$ ya da $\frac23$'tür ve her birinin önsel kütlesi $\frac12$'dir. Bir atış tura gösteriyor. Sonsal dağılımı, kare kayıp için ve $c_0 = c_1$ olan test için birer Bayes kuralı bulun.
2. $\Theta = \{0, 1\}$ olsun ve önselin $0$ noktasındaki kütlesi $1$ olsun. $P_0$ ve $P_1$'in sıfır kümeleri aynıysa kare kayıp için bütün Bayes kurallarını betimleyin. Bunlar kabul edilebilir midir?
3. Sonsal dağılım $N(\bar\theta, v)$ ise mutlak kayıp için hangi Bayes kuralını elde ederiz? $\lvert a - \theta \rvert^2 + 5$ kaybı için hangisini elde ederiz?
:::
