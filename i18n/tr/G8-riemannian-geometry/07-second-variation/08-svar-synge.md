---
title: "Pozitif kesit eğriliği"
source: content/G8-riemannian-geometry/07-second-variation/08-svar-synge.md
source_hash: "5d508577"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:svar-bonnet-myers içinde itme uçlarda $0$ olmalıdır ve bunun bir bedeli vardır. Bir kapalı jeodezik üzerinde paralel bir alanın hiçbir bedeli yoktur.

## Synge teoremi

::: lemma lem:svar-synge (Kapalı jeodezikler)
$M$'nin kesit eğriliği pozitif olsun ve $\gamma \colon [0, L] \to M$, $\gamma'(L) = \gamma'(0)$ olan birim hızlı bir kapalı jeodezik olsun. $E$, $\gamma$ boyunca $E \perp \gamma'$ ve $E(L) = E(0)$ olan paralel bir birim alan olsun. O zaman küçük $s \ne 0$ için $c_s(t) = \exp(sE(t))$ ilmekleri $\gamma$'dan kısadır. $\gamma$'ya serbest homotopturlar.
:::

::: proof
$f(s, t) = \exp(sE(t))$ dönüşümü ilmeklerin bir homotopisidir. $s \mapsto f(s, t)$ eğrileri jeodeziktir, dolayısıyla $Z = 0$'dır. $E' = 0$ olduğundan $L(c_s)$ uzunluğunun $s = 0$'daki birinci türevi $0$'dır. @eq:svar-length gereğince
$$ \frac{d^2}{ds^2} L(c_s) \Big|_{s=0} = I(E, E) = -\int_0^L K(E, \gamma') \, dt < 0 . $$ {#eq:svar-synge}
Demek ki küçük $s \ne 0$ için $L(c_s) < L$'dir.
:::

@fig:svar-synge böyle ilmekleri bir sferoit üzerinde gösterir.

::: figure fig:svar-synge {fig=g8-svar-synge width=1.0}
(a) Yarı eksenleri $1$, $1$, $0.6$ olan sferoidin ekvatoru ve $E$ kuzeyi göstermek üzere $s = \pm 0.2$ ve $\pm 0.4$ için $\exp(sE)$ ilmekleri. (b) İlmeklerin uzunluğu. $s = 0$ için $6.283$, $s = 0.2$ için $5.957$ ve $s = 0.4$ için $5.153$'tür. Kesikli parabolün ikinci türevi, ekvator üzerinde $K = \frac{1}{0.36}$ ile, $-2\pi K = -17.45$'tir.
:::

::: theorem thm:svar-synge (Synge)
$M$, boyutu $n$ ve kesit eğriliği pozitif olan kompakt ve bağlantılı bir Riemann manifoldu olsun.

1. $n$ çift sayı ve $M$ yönlendirilebilir ise $M$ basit bağlantılıdır.
2. $n$ tek sayı ise $M$ yönlendirilebilirdir.
:::

Bu, **Synge teoremi**dir (Synge's theorem).

::: proof
*Plan: iddia yanlışsa, bir en kısa ilmeği olan bir ilmek sınıfı vardır. $n$'nin paritesi kapanan bir paralel alan verir, dolayısıyla ilmek en kısa değildir.*

*Taşıma ve yönlendirme.* Bir $c$ ilmeği boyunca paralel taşıma, $T_{c(0)}M$'nin bir ortogonal dönüşümüdür. Determinantı $-1$ ise $c$'nin yönü ters çevirdiğini söyleriz. $c$ boyunca taşınan bir yönlendirme, $c$'nin yönlendirme çift örtüsüne bir yükseltmesidir (@prop:stk-double-cover) ve $c$ ancak ve ancak bu yükseltme kapanmıyorsa yönü ters çevirir. Homotopilerin yükseltilmesi gereğince bu yalnızca $c$'nin serbest homotopi sınıfına bağlıdır. Hiçbir ilmek yönü ters çevirmiyorsa, tek bir noktadan taşıma $M$'nin bir yönlendirmesini verir.

*Sınıf.* Teoremin yanlış olduğunu varsayalım. 1\. durumda, sabit bir ilmeğe serbest homotop olmayan bir ilmek vardır. 2\. durumda yönü ters çeviren bir ilmek vardır, dolayısıyla o da sabit bir ilmeğe serbest homotop değildir. $\mathcal{C}$ onun sınıfı olsun. @thm:hori-closed-geodesic gereğince $\mathcal{C}$ bir $\gamma$ en kısa ilmeği içerir ve bu bir kapalı jeodeziktir. Ona birim hız veriyoruz.

*Sabit kalan vektör.* $P$, $\gamma$'nın çevresinde paralel taşıma olsun. $\gamma'(0)$'ı sabit bırakır. $Q$, onun boyutu $n - 1$ olan $\gamma'(0)^\perp$'ye kısıtlaması olsun. 1\. durumda $\det P = 1$, 2\. durumda $\det P = -1$'dir. Dolayısıyla iki durumda da
$$ \det Q = \det P = (-1)^n . $$ {#eq:svar-parity}
$1$'in, $Q$ ortogonal dönüşümünün bir özdeğeri olmadığını varsayalım. O zaman özdeğerleri $-1$'ler ve çarpımı $1$ olan $e^{\pm i\theta}$ çiftleridir. Dolayısıyla $-1$ özdeğerlerinin sayısının paritesi $n - 1$'inkidir ve $\det Q = (-1)^{n-1}$'dir; bu, @eq:svar-parity ile çelişir. Demek ki $Qe = e$ olan bir $e \perp \gamma'(0)$ birim vektörü vardır. $E(0) = e$ olan $E$ paralel alanı kapanır. @lem:svar-synge gereğince $\mathcal{C}$'de daha kısa bir ilmek vardır. Bu bir çelişkidir.
:::

::: corollary cor:svar-even (Boyutun çift sayı olması)
$M$, kesit eğriliği pozitif olan kompakt ve bağlantılı bir manifold olsun ve $n$ çift sayı olsun. O zaman $\pi_1(M)$ ya aşikârdır ya da iki elemanlıdır.
:::

::: proof
$M$ yönlendirilebilir ise @thm:svar-synge gereğince basit bağlantılıdır. Değilse $\tilde{M} \to M$ yönlendirme çift örtüsü bağlantılı, kompakt ve yönlendirilebilirdir ve @prop:rmet-covering-metric içindeki metrikte $K > 0$'dır. @thm:svar-synge gereğince $\tilde{M}$ basit bağlantılıdır. Örtünün iki yaprağı vardır, dolayısıyla $\pi_1(M)$ iki elemanlıdır (@thm:covr-deck-group).
:::

::: example ex:svar-projective-product (Projektif uzaylar ve çarpımları)
$n$ çift sayı ise $\mathbb{R}P^n$ uzayının grubu iki elemanlıdır ve uzay yönlendirilebilir değildir. $n$ tek sayı ise, 2\. maddenin istediği gibi, yönlendirilebilirdir (@prop:stk-projective). 1\. madde boyutun çift sayı olmasını gerektirir: $\mathbb{R}P^3$ için $K = 1$'dir, yönlendirilebilirdir ve basit bağlantılı değildir.

$\mathbb{R}P^2 \times \mathbb{R}P^2$ manifoldunun temel grubu dört elemanlıdır (@cor:covr-rpn, @prop:fgrp-product). Demek ki, çarpım metriği için $\operatorname{Ric} > 0$ olduğu hâlde, @cor:svar-even gereğince kesit eğriliği pozitif olan bir metriği yoktur. $S^2 \times S^2$ hakkında Synge teoremi hiçbir şey söylemez. Hopf bu manifoldun kesit eğriliği pozitif olan bir metriği olup olmadığını sordu. Soru hâlâ çözülmemiştir [@ziller2014].
:::

## Frankel teoremi

$S^2$ üzerinde iki büyük çember her zaman kesişir. Bunun genel bir biçimi vardır.

::: theorem thm:svar-frankel (Frankel)
$M$, boyutu $n$ ve kesit eğriliği pozitif olan tam ve bağlantılı bir Riemann manifoldu olsun. $A, B \subseteq M$, boş olmayan, $\dim A + \dim B \ge n$ olan, kompakt ve gömülü [[totally-geodesic-submanifold|tamamen jeodezik altmanifoldlar]] olsun. O zaman $A \cap B \ne \emptyset$'dir.
:::

Bu, **Frankel teoremi**dir (Frankel's theorem).

::: proof
$A \cap B = \emptyset$ olduğunu varsayalım. Kompakt $A$ ve $B$ kümelerinin arasında bir $\ell > 0$ uzaklığı vardır ve $d(p, q) = \ell$ olan $p \in A$ ve $q \in B$ vardır. @thm:hori-hopf-rinow gereğince $p$'den $q$'ya birim hızlı bir $\gamma \colon [0, \ell] \to M$ en kısa jeodeziği vardır. $A$'dan $B$'ye hiçbir eğri daha kısa değildir, dolayısıyla $\gamma$, $A$'ya ve $B$'ye ortogonaldir (@cor:rgeo-perpendicular).

$P \colon T_pM \to T_qM$, $\gamma$ boyunca paralel taşıma olsun. $P(T_pA)$ ve $T_qB$'nin ikisi de, boyutu $n - 1$ olan $\gamma'(\ell)^\perp$'nin içindedir. Boyutlarının toplamı en az $n$'dir. Dolayısıyla ortak bir birim vektörleri vardır. Bu, $\gamma$ boyunca $E(0) \in T_pA$ ve $E(\ell) \in T_qB$ olan bir $E \perp \gamma'$ paralel birim alanının var olduğu anlamına gelir.

$c_s(t) = \exp(sE(t))$ olsun. $A$ ve $B$ tamamen jeodezik olduğundan küçük $s$ için $c_s(0) \in A$ ve $c_s(\ell) \in B$'dir. $s \mapsto c_s(t)$ eğrileri jeodeziktir, dolayısıyla $Z = 0$'dır. $E \perp \gamma'$ olduğundan birinci varyasyon $0$'dır. @eq:svar-length gereğince ikincisi $-\int_0^\ell K(E, \gamma') \, dt < 0$'dır. Demek ki küçük $s \ne 0$ için $c_s$, $\ell$'den kısadır; bu bir çelişkidir.
:::

::: example ex:svar-frankel (Projektif alt uzaylar)
$\mathbb{C}P^n$'de $\mathbb{C}P^a$ ve $\mathbb{C}P^b$ alt uzayları, izometrilerin sabit noktalar kümelerinin bağlantılı bileşenleridir, dolayısıyla tamamen jeodeziktir (@prop:rgeo-fixed-set). Doğrusal cebirin de gösterdiği gibi, $a + b \ge n$ ise kesişirler. Çarpım metriğiyle $S^2 \times S^2$'de $S^2 \times \{x\}$ ve $S^2 \times \{y\}$, $x \ne y$ için ayrıktır ve boyutlarının toplamı $4$'tür. Orada $K$'nin sıfırları vardır. Demek ki $S^2 \times S^2$ üzerinde $K > 0$ olan bir metrikte bu iki kürenin ikisi birden tamamen jeodezik olamaz.
:::

::: check chk:svar-synge
1. @lem:svar-synge lemmasının ispatı, bir düz simidin bir kapalı jeodeziği için nerede bozulur?
2. $S^n$'nin bir büyük çemberi için ve $\mathbb{R}P^n$'nin en kısa kapalı jeodeziği için $Q$ dönüşümü nedir?
3. Boyutu $4$ olan, $K > 0$ olan kompakt bir $M$, ayrık iki tamamen jeodezik yüzey içerebilir mi?
:::
