---
title: "Morfizmaların özellikleri"
source: content/G13-schemes/05-properties-of-morphisms/02-mph-permanence.md
source_hash: "84f61445"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir özellik için üç soru

$f : X \to S$ bir morfizma olsun. Bir $V \subseteq S$ açık kümesi için $f$'nin kısıtlamasını $f^{-1}(V) \to V$ ile yazarız. Bu, $f$'nin $V$'ye taban değişimidir (@lem:fpr-open). $\mathbf{P}$, morfizmaların bir özelliği olsun. Üç soru sorarız.

1. $\mathbf{P}$ *hedef üzerinde yerel* midir? Bu şu demektir: her $S = \bigcup_i V_i$ açık örtüsü için $f$ morfizması, ancak ve ancak bütün $f^{-1}(V_i) \to V_i$'ler $\mathbf{P}$'yi taşıyorsa $\mathbf{P}$'yi taşır.
2. $\mathbf{P}$ *bileşke altında korunur* mu? $f : X \to Y$ ve $g : Y \to S$, $\mathbf{P}$'yi taşıyorsa $g \circ f$ de $\mathbf{P}$'yi taşımalıdır.
3. $\mathbf{P}$, @sec:fpr-base-change kısmındaki gibi, taban değişimi altında korunur mu?

@fig:mph-permanence son iki soruyu gösterir.

::: figure fig:mph-permanence {fig=g13-mph-permanence width=0.95}
Diyagram olarak 2. ve 3. sorular. Solda: $\mathbf{P}$ özelliğini taşıyan iki morfizma ve bileşke. Sağda: $\mathbf{P}$ özelliğini taşıyan bir morfizma ve $S'$'ye taban değişimi. Kesikli oklar, $\mathbf{P}$'yi yine taşıması gereken oklardır.
:::

“Örten” özelliği için üç cevap da evettir (üçüncüsü için @exr:fpr-surjective). “Birebir” özelliği hedef üzerinde yereldir ve bileşke altında korunur, ama taban değişimi altında korunmaz (@exr:fpr-universally-injective).

Bir özellik bileşke ve taban değişimi altında korunuyorsa çarpımlar altında korunur: $X \to X'$ ve $Y \to Y'$ onu taşıdığında $X \times_S Y \to X' \times_S Y'$ de taşır (@exr:fpr-pasting).

## Bir afin örtüden bütün afin açık kümelere

$f : X \to Y$'nin birçok özelliği, $Y$'nin bütün $V$ afin açık kümeleri için $f^{-1}(V)$ kümeleri üzerinde koşullardır. Bunları bir afin örtü üzerinde test etmek istiyoruz. Halkalar için bu, @lem:schm-communication lemmasıdır. Aynı akıl yürütme, açık kümeler üzerindeki bir koşul için de işler.

::: lemma lem:mph-communication (Hedef üzerinde iletişim) {lean="none: the proof is long and is left to a later pass"}
$Y$ bir şema ve $\mathbf{Q}$, $Y$'nin afin açık kümeleri üzerinde, iki özelliği olan bir koşul olsun.

1. *Aşağı.* $V$, $\mathbf{Q}$'yu sağlıyorsa her $a \in \mathcal{O}_Y(V)$ için $V_a$, $\mathbf{Q}$'yu sağlar.
2. *Yukarı.* $a_1, \dots, a_n$, $\mathcal{O}_Y(V)$ idealini üretsin. Bütün $V_{a_i}$'ler $\mathbf{Q}$'yu sağlıyorsa $V$, $\mathbf{Q}$'yu sağlar.

$Y$'nin, $\mathbf{Q}$'yu sağlayan $V_i$ afin açık kümeleriyle bir örtüsü varsa $Y$'nin her afin açık kümesi $\mathbf{Q}$'yu sağlar.
:::

::: proof
$V$ afin ve $y \in V$ olsun. $y \in V_i$ olan bir $i$ seçin. @prop:schm-basis önermesinin 3. maddesi gereğince $y$ çevresinde, hem $V$'nin hem de $V_i$'nin temel açık kümesi olan bir $W$ açık kümesi vardır. $V_i$ için *Aşağı* gereğince $W$ kümesi $\mathbf{Q}$'yu sağlar. Demek ki $V$, $\mathbf{Q}$'yu sağlayan $V_a$ temel açık kümeleriyle örtülür. Bunların sonlu sayıda olanı $V$'yi örter ve o zaman bunların $a$ fonksiyonları $\mathcal{O}_Y(V)$ idealini üretir. Şimdi *Yukarı*'yı kullanın.
:::

## Kuazi kompakt ve kuazi ayrılmış morfizmalar

::: definition def:mph-quasi-compact (Kuazi kompakt morfizma)
Bir $f : X \to Y$ morfizması, $Y$'nin her $V$ afin açık kümesi için $f^{-1}(V)$ kuazi kompakt ise bir **kuazi kompakt morfizma**dır (quasi-compact morphism). Her $f^{-1}(V)$ kuazi ayrılmış bir şema ise bir *kuazi ayrılmış morfizmadır* (@def:schm-qcqs).
:::

::: lean def:mph-quasi-compact
:::

Bu, @prop:fpr-image önermesinin gerektirdiği koşuldur. $X$ bir Noether şeması ise $X$'in her alt kümesi kuazi kompakttır, dolayısıyla $X$'ten çıkan her morfizma kuazi kompakt ve kuazi ayrılmıştır. Demek ki koşullar yalnızca Noether dünyasının dışında ya da sonsuz birleşimler için sağlanmayabilir.

::: example ex:mph-quasi-compact (Kuazi kompakt olmayan iki morfizma)
1. $X$, $\operatorname{Spec} k$'nin sonsuz sayıda kopyasının ayrık birleşimi olsun. O zaman $X \to \operatorname{Spec} k$ kuazi kompakt değildir. Kuazi ayrılmıştır, çünkü $X$'in kuazi kompakt bir açık alt kümesi sonludur.
2. Sonsuz sayıda değişkenle $Y = \operatorname{Spec} k[x_1, x_2, \dots]$ olsun ve $U$, bir $x_i$'nin sıfır olmadığı noktaların açık kümesi olsun. $U \to Y$ içermesi kuazi kompakt değildir. $Y$'nin ters görüntüsü $U$'dur ve sonlu sayıda $D(x_i)$ kümesi hiçbir zaman $U$'yu örtmez: $x_{n + 1} = 1$ ve bütün öteki koordinatları $0$ olan nokta $D(x_1) \cup \dots \cup D(x_n)$'de değildir.
:::

## Afin morfizmalar

::: definition def:mph-affine (Afin morfizma)
Bir $f : X \to Y$ morfizması, $Y$'nin her $V$ afin açık kümesi için $f^{-1}(V)$ afin ise bir **afin morfizma**dır (affine morphism).
:::

::: lean def:mph-affine
:::

Her $\operatorname{Spec} B \to \operatorname{Spec} A$ morfizması afindir, çünkü bir $V$ afin açık kümesinin ters görüntüsü $\operatorname{Spec} B \times_{\operatorname{Spec} A} V$ afin şemasıdır (@lem:fpr-affine). Kapalı daldırmalar @cor:fpr-closed-pieces gereğince afindir. $\mathbb{A}^n_S \to S$ izdüşümü afindir.

Orijini çıkarılmış düzlemin düzleme içermesi afin değildir. Bütün düzlemin ters görüntüsü orijini çıkarılmış düzlemdir ve bu afin değildir (@prop:aff-punctured).

::: theorem thm:mph-affine-local (Bir afin örtü yeter) {lean="none: the proof is long and is left to a later pass"}
$f : X \to Y$ bir morfizma ve $Y = \bigcup_i V_i$ afin açık kümelerle bir örtü olsun.

1. Bütün $f^{-1}(V_i)$'ler kuazi kompakt ise $f$ kuazi kompakttır. Bütün $f^{-1}(V_i)$'ler kuazi ayrılmış ise $f$ kuazi ayrılmıştır.
2. Bütün $f^{-1}(V_i)$'ler afin ise $f$ afindir.
:::

::: proof
@lem:mph-communication lemmasının iki koşulunu kontrol ediyoruz. $V = \operatorname{Spec} A$, $Y$'nin bir afin açık kümesi, $W = f^{-1}(V)$ ve $a \in A$ için $a' = f^\flat(a) \in \Gamma(W, \mathcal{O}_X)$ olsun. O zaman @eq:aff-preimage gereğince $f^{-1}(V_a) = W_{a'}$'dür. $U$, $W$'nin bir afin açık kümesi ise $U \cap W_{a'}$, $U$'nun bir temel açık kümesidir. Demek ki afindir ve özel olarak kuazi kompakttır.

*Kuazi kompakt.* $W$, $U_j$ afin açık kümelerinin sonlu bir birleşimi ise $W_{a'}$, $U_j \cap W_{a'}$ afin kümelerinin sonlu birleşimidir. Bu, *Aşağı*'dır. $V$, $V_{a_1}, \dots, V_{a_n}$'nin birleşimi ise $W$, $W_{a_i'}$ kümelerinin sonlu birleşimidir. Bu, *Yukarı*'dır.

*Kuazi ayrılmış.* Kuazi ayrılmış bir şemanın bir açık alt şeması kuazi ayrılmıştır. Bu, *Aşağı*'dır. *Yukarı* için $W$, $i = 1, \dots, n$ için $W_i = W_{a_i'}$ kuazi ayrılmış kümelerinin birleşimi olsun. $U$ ve $U'$, $W$'nin kuazi kompakt açık kümeleri olsun. Her biri afin açık kümelerin sonlu bir birleşimidir, dolayısıyla $U$ ve $U'$'nü afin alabiliriz. O zaman $U \cap W_i$ ve $U' \cap W_i$, $W_i$'nin kuazi kompakt açık kümeleridir, dolayısıyla $U \cap U' \cap W_i$ kuazi kompakttır. $U \cap U'$ kümesi bu $n$ kümenin birleşimidir.

*Afin.* $W = \operatorname{Spec} B$ ise $W_{a'} = \operatorname{Spec} B_{a'}$'dür. Bu, *Aşağı*'dır. *Yukarı* için $a_1, \dots, a_n$, $A$ idealini üretsin ve bütün $W_{a_i'}$'ler afin olsun. $A$'daki $1 = \sum_i c_i a_i$'den $\Gamma(W, \mathcal{O}_X)$'te $1 = \sum_i c_i' a_i'$ elde ederiz. Demek ki $a_i'$ fonksiyonları $\Gamma(W, \mathcal{O}_X)$ idealini üretir ve $W_{a_i'}$ kümeleri afindir. @thm:schm-affine-criterion gereğince $W$ şeması afindir.
:::

Demek ki üç özelliğin hepsi hedef üzerinde yereldir. Bunu görmek için $Y = \bigcup_i V_i$, bütün $f^{-1}(V_i) \to V_i$'lerin özelliği taşıdığı herhangi bir açık örtü olsun. Bir $V_i$'nin içinde olan afin açık kümeler $Y$'yi örter ve teorem uygulanır.

::: proposition prop:mph-permanence (Bileşke ve taban değişimi)
Kuazi kompakt, kuazi ayrılmış ve afin özellikleri bileşke altında ve taban değişimi altında korunur.
:::

::: proof
*Bileşke.* $f : X \to Y$ ve $g : Y \to S$ morfizmalar, $V \subseteq S$ de afin ve açık olsun. $f$ ve $g$ afin ise $g^{-1}(V)$ afindir, $f^{-1}(g^{-1}(V))$ da öyledir. $f$ ve $g$ kuazi kompakt ise $g^{-1}(V)$, $V_j$ afin açık kümelerinin sonlu bir birleşimidir. Demek ki $f^{-1}(g^{-1}(V))$, $f^{-1}(V_j)$ kuazi kompakt kümelerinin sonlu birleşimidir. Kuazi ayrılmış morfizmalar için @exr:mph-quasi-compact-base-change alıştırmasının 2. maddesi bileşkeyi ve taban değişimini ele alır.

*Taban değişimi.* $X \to S$ özelliği taşısın ve $S' \to S$ bir morfizma olsun. $S'$'yü, görüntüleri $S$'nin $V_i$ afin açık kümelerinde olan $T_i$ afin açık kümeleriyle örtün. $T_i$'nin $X_{S'}$'deki ters görüntüsü $X_i \times_{V_i} T_i$'dir; burada $X_i$, $V_i$'nin $X$'teki ters görüntüsüdür. @thm:mph-affine-local gereğince tek bir $i$'ye bakmak yeter. Demek ki $S = \operatorname{Spec} A$ ve $S' = \operatorname{Spec} A'$ olsun. $X = \operatorname{Spec} B$ ise $X_{S'} = \operatorname{Spec}(B \otimes_A A')$ afindir. Kuazi kompakt durum @exr:mph-quasi-compact-base-change alıştırmasının 1. maddesidir.
:::

::: lean prop:mph-permanence
:::

::: check chk:mph-permanence
1. “Birebir”in bileşke altında korunduğunu ve hedef üzerinde yerel olduğunu gösterin. “Lifler sonlu kümelerdir” bileşke altında korunur mu?
2. $\mathbb{P}^1_{\mathbb{Z}} \to \operatorname{Spec}\mathbb{Z}$ izdüşümü bir afin morfizma mıdır? Kuazi kompakt mıdır?
3. $f : X \to Y$ bir afin morfizma olsun. $Y$ kuazi kompakt ise $X$'in kuazi kompakt olduğunu gösterin.
4. İki orijinli doğrunun, doğruya giden ve iki parça üzerinde de birim dönüşüm olan bir morfizması vardır. Bu morfizma afin midir? @thm:mph-affine-local teoremini kullanın.
:::
