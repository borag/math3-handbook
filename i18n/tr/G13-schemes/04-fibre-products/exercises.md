---
title: "Alıştırmalar"
source: content/G13-schemes/04-fibre-products/exercises.md
source_hash: "5d32b3ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fpr-quadratic-fibres {level=1}
$\operatorname{Spec}\mathbb{Z}[x]/(x^2 - 3)$'ün $2$, $3$, $5$, $11$ ve $13$ üzerindeki liflerini bulun. Noktaları, kalan sınıfı cisimlerini ve katlılıklarını verin.
:::

::: exercise exr:fpr-characteristics {level=1}
$\operatorname{Spec}\mathbb{Q} \times_{\mathbb{Z}} \operatorname{Spec}\mathbb{F}_p = \varnothing$ olduğunu bir kez noktalarla, bir kez de halkalarla gösterin.
:::

::: exercise exr:fpr-basic-intersection {level=1}
$X = \operatorname{Spec} A$ ve $f, g \in A$ olsun. $D(f) \times_X D(g)$'yi tensör çarpımından bulun ve onu $D(f) \cap D(g)$ ile karşılaştırın.
:::

::: exercise exr:fpr-gaussian-field {level=1}
$\operatorname{Spec}\mathbb{C} \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{Q}(i)$'nin kaç noktası vardır? Kalan sınıfı cisimlerini bulun.
:::

::: exercise exr:fpr-sum-ideals {level=2}
1. $X = \operatorname{Spec} A$'da $Z = \operatorname{Spec} A/I$ ve $Z' = \operatorname{Spec} A/J$ olsun. $Z \times_X Z' = \operatorname{Spec} A/(I + J)$ olduğunu gösterin.
2. $I \cap J$ ideali bir kapalı alt şemayı, $Z$ ve $Z'$'nün *birleşimini* tanımlar. Bunun, ayrık birleşimden çıkan $Z \sqcup Z' \to X$'in şema anlamında görüntüsü olduğunu gösterin.
3. $\mathbb{A}^2_k$'de $L_1$, $L_2$ ve $D$, $x = 0$, $y = 0$ ve $x = y$ doğruları olsun. $D$'nin, $L_1$ ve $L_2$'nin birleşimiyle kesişimini, $D \cap L_1$ ve $D \cap L_2$'nin birleşimiyle karşılaştırın.
:::

::: exercise exr:fpr-graph {level=2}
$u, v : X \to Y$ $S$-morfizmaları olsun.

1. $u$'nun grafiğinin, $\Delta_Y : Y \to Y \times_S Y$ köşegeninin $u \times \mathrm{id}_Y : X \times_S Y \to Y \times_S Y$ boyunca taban değişimi olduğunu gösterin.
2. $E$, $\Delta_Y$'nin $(u, v) : X \to Y \times_S Y$ boyunca taban değişimi olsun. Bir $h : T \to X$ morfizmasının, ancak ve ancak $u \circ h = v \circ h$ ise $E$ üzerinden çarpanlandığını gösterin.
3. $Y$ ve $S$ afin olsun. $E$'nin $X$'in bir kapalı alt şeması olduğunu gösterin. $Y$ iki orijinli doğru olmak üzere, $E$'nin kapalı olmadığı bir örnek verin.
:::

::: exercise exr:fpr-pasting {level=2}
@prop:lim-pasting önermesini kullanın.

1. $S' \to S$, $s'$'yü $s$'ye gönderen bir morfizma ve $X$ bir $S$-şeması olsun. $(X_{S'})_{s'} = X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(s')$ olduğunu gösterin.
2. $X \times_S Y \to Y$'nin $y \in Y$ üzerindeki lifini betimleyin.
3. Morfizmaların bir özelliği taban değişimi altında ve bileşke altında korunsun. Bu özelliği taşıyan $u : X \to X'$ ve $v : Y \to Y'$ $S$-morfizmaları için $u \times v$'nin de onu taşıdığını gösterin.
:::

::: exercise exr:fpr-chart-of-blowup {level=2}
$k$ bir cisim ve $f : \mathbb{A}^2_k \to \mathbb{A}^2_k$, $(x, y) \mapsto (x, xy)$ morfizması olsun. $P$, hedefin, kapalı olan ya da olmayan, koordinatları $a, b \in \kappa(P)$ olan bir noktası olsun. $P$ üzerindeki lifi bulun. $f$'nin görüntüsü nedir? Açık mıdır, kapalı mıdır, yoksa hiçbiri değil midir?
:::

::: exercise exr:fpr-surjective {level=2}
1. Örten bir morfizmanın bir taban değişiminin örten olduğunu gösterin.
2. $S' \to S$ örten ve $X_{S'} \to S'$ örten olsun. $X \to S$'nin örten olduğunu gösterin.
3. Noktalar üzerinde birebir örten olan ve boş olmayan bir şemaya, bütün lifleri iki noktalı olan bir taban değişimi bulunan bir morfizma bulun.
:::

::: exercise exr:fpr-universally-injective {level=3}
Bir $f : X \to S$ morfizması, $f$'nin her taban değişimi birebir ise *evrensel olarak birebirdir*.

1. $\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}$'nin birebir olduğunu, ama evrensel olarak birebir olmadığını gösterin.
2. Şu koşulların denk olduğunu gösterin. (a) $f$ evrensel olarak birebirdir. (b) Her $K$ cismi için $X(K) \to S(K)$ dönüşümü birebirdir. (c) $f$ birebirdir ve her $x \in X$ ve $a \in \kappa(x)$ için $a^{q^n} \in \kappa(f(x))$ olan bir $n \ge 0$ vardır. Burada $q$, $\kappa(x)$'in karakteristiği pozitifse bu karakteristiktir, aksi hâlde $q = 1$'dir.
:::

::: exercise exr:fpr-dvr-ideal {level=3}
$R$, kesirler cismi $K$ olan bir ayrık değerleme halkası olsun. $X = \operatorname{Spec} R$ olsun; jenerik noktası $\eta$, kapalı noktası $x$'tir.

1. $\mathcal{I}(X) = 0$, $\mathcal{I}(\{\eta\}) = K$ ve $\mathcal{I}(\varnothing) = 0$'ın $\mathcal{O}_X$'te bir ideal demeti tanımladığını gösterin.
2. $\mathcal{O}_X/\mathcal{I}$'nın saplarını ve bunların $0$ olmadığı noktaların $Z$ kümesini bulun. $Z$'nin, bu demetin kısıtlamasıyla, bir şema olmadığını gösterin.
3. $X$ üzerindeki ideal demetlerinden, bir $i : Z \to X$ kapalı daldırması için $\mathcal{O}_X \to i_*\mathcal{O}_Z$'nin çekirdeği olanların hepsini bulun.
:::

::: exercise exr:fpr-separable {level=3}
$K$, $k$'nin sonlu bir genişleme cismi olsun. $K \otimes_k \overline{k}$'nin, ancak ve ancak $K$, $k$ üzerinde ayrılabilir ise indirgenmiş olduğunu gösterin. $\operatorname{Spec}(K \otimes_k \overline{k})$'nin noktalarının sayısının $[K : k]_s$ ayrılabilir derecesi olduğunu gösterin. $k = \mathbb{F}_p(t)$ ve $K = k(t^{1/p})$ için halka nedir?
:::

::: exercise exr:fpr-rational-connected {level=3}
$X$, bir $k$ cismi üzerinde, $k$-rasyonel bir $x_0$ noktası olan bağlantılı bir şema olsun. $X$'in geometrik olarak bağlantılı olduğunu gösterin. Önce $X_K \to X$'in, $k$'nin her $K$ genişleme cismi için bir açık dönüşüm, $K$, $k$ üzerinde cebirsel ise bir kapalı dönüşüm olduğunu gösterin.
:::

::: exercise exr:fpr-circle-line {level=3}
$C$, $\mathbb{Q}$ üzerinde $x^2 + y^2 = 1$ çemberi olsun.

1. @eq:fpr-circle-lines formülünü kullanarak $C$'nin, $\mathbb{P}^1_{\mathbb{Q}}$'dan, kalan sınıfı cismi $\mathbb{Q}(i)$ olan tek bir kapalı noktanın çıkarılmışına izomorf olduğunu gösterin.
2. $C$'nin $\mathbb{A}^1_{\mathbb{Q}}$'nun bir açık alt şemasına izomorf olmadığını, ama $C_{\mathbb{Q}(i)}$'nin $\mathbb{A}^1_{\mathbb{Q}(i)}$'nin bir açık alt şemasına izomorf olduğunu gösterin.
:::

::: exercise exr:fpr-thickenings {level=3}
$k$ bir cisim, $T = \bigsqcup_{n \ge 1}\operatorname{Spec} k[x]/(x^n)$ ve $g : T \to \mathbb{A}^1_k$, her parça üzerinde kapalı daldırma olan morfizma olsun. $\mathbb{A}^1_k$'nin, $g$'nin üzerinden çarpanlandığı biricik kapalı alt şemasının $\mathbb{A}^1_k$ olduğunu gösterin. $g(T)$'nin kapanışı nedir? @prop:fpr-image ispatı nerede geçersiz olur?
:::

::: exercise exr:fpr-field-dimension {level=4 source=sharp1977}
$K$ ve $L$, $k$'nin, aşkınlık dereceleri sonlu ya da sonsuz $m$ ve $n$ olan genişleme cisimleri olsun. $\dim(K \otimes_k L) = \min(m, n)$ olduğunu gösterin; burada $m$ ve $n$ sonsuz ise boyut $\infty$'dur. $\mathbb{A}^1_k \times_k \mathbb{A}^1_k$'nin boyutuyla ve jenerik noktaların ikilisi üzerindeki noktalarıyla karşılaştırın.
:::

::: exercise exr:fpr-frequencies {level=2 compute=true}
@alg:fpr-fibre algoritmasını $f = x^3 - x - 1$ ve $23$'ten başka bütün $p < 1000$ asal sayıları için kullanın. Lifin üç biçiminin her biri ne sıklıkta ortaya çıkar? Sıklıkları $S_3$ grubundaki üç döngü tipinin sayılarıyla karşılaştırın.
:::

::: exercise exr:fpr-lean {level=2 lean=true}
@lem:fpr-affine lemmasını Lean'de ifade edin ve ispatlayın. Mathlib, tensör çarpımının değişmeli halkaların bir ileri itmesi olduğunu bilir.
:::

::: lean exr:fpr-lean
:::

## Konuşalım

1. İki doğrunun bir çarpımının neden ikili olmayan noktaları olduğunu bir arkadaşınıza açıklayın. Bir aşkın sayı ikilisi kullanın.
2. “$4$ modülündeki çözümlerin sayısı” ve “$2$ üzerindeki lif”in ikisi de $C$ çemberinden gelir. Bunların her biri, ötekinin bilmediği neyi bilir?
3. $\mathbb{R}$ üzerindeki düzlemde merkezleri farklı iki çember iki noktada kesişebilir, birbirine değebilir ya da birbirini ıskalayabilir. Şema olarak kesişimler nasıl farklıdır ve ortak yanları nedir?

Proje: derecesi $4$ olan üç polinom için $\operatorname{Spec}\mathbb{Z}[x]/(f)$'nin $100$'den küçük asallar üzerindeki liflerini çizin. Lifi indirgenmiş olmayan asalları bulun ve onları diskriminantla karşılaştırın.
