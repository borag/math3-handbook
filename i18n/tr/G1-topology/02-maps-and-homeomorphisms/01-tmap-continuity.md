---
title: Süreklilik
source: content/G1-topology/02-maps-and-homeomorphisms/01-tmap-continuity.md
source_hash: "23acac89"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölüm boyunca $X$, $Y$ ve $Z$ topolojik uzaylardır (@def:tsp-topology) ve $f \colon X \to Y$ dönüşümü herhangi bir fonksiyondur. $V \subseteq Y$ için ters görüntü $f^{-1}(V) = \{ x \in X : f(x) \in V \}$ kümesidir. Ters görüntüler birleşimleri, kesişimleri ve tümleyenleri korur: $f^{-1}(\bigcup_i V_i) = \bigcup_i f^{-1}(V_i)$, $f^{-1}(\bigcap_i V_i) = \bigcap_i f^{-1}(V_i)$ ve $f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$.

::: definition def:tmap-continuous (Sürekli dönüşüm)
$Y$'nin her $V$ açık kümesi için $f^{-1}(V)$ kümesi $X$'te açık olduğunda, bir $f \colon X \to Y$ dönüşümüne **sürekli** (continuous) denir.
:::

::: lean def:tmap-continuous
:::

$X$ ve $Y$ metrik topolojileriyle birer metrik uzay olduğunda bu, açık kümelerle süreklilik üzerine olan @thm:mcont-open-preimage gereğince N3'ün sürekliliğidir. Yani N3'ün sürekli olduğunu ispatladığı her dönüşüm, örneğin $\mathbb{R}^n$ üzerinde koordinatların bir polinomu, burada da süreklidir.

::: example ex:tmap-sierpinski (Sierpiński uzayında dönüşümler)
$S = \{ 0, 1 \}$ kümesi, açık kümeleri $\varnothing$, $\{ 1 \}$ ve $S$ olan [[sierpinski-space]] olsun. $S \to S$ biçimindeki dört dönüşümden birim dönüşüm ve iki sabit dönüşüm süreklidir. $0$ ile $1$'in yerini değiştiren dönüşüm sürekli değildir: $\{ 1 \}$ açık kümesinin ters görüntüsü $\{ 0 \}$'dır ve bu küme açık değildir.
:::

İki durum daha hiç iş gerektirmez. $X$ ayrık topolojiye sahipse her $X \to Y$ dönüşümü süreklidir, çünkü $X$'in her kümesi açıktır. $Y$ aşikâr topolojiye sahipse her $X \to Y$ dönüşümü süreklidir, çünkü $\varnothing$ ve $Y$'nin ters görüntüleri $\varnothing$ ve $X$'tir. $(X, \mathcal{T})$'den $(X, \mathcal{T}')$'ye birim dönüşüm, ancak ve ancak her $\mathcal{T}'$-açık küme $\mathcal{T}$-açık olduğunda, yani $\mathcal{T}$, $\mathcal{T}'$'den daha ince olduğunda (@def:tsp-finer) süreklidir.

N3 sürekliliği tek bir noktada da tanımlar. Yuvarların yerine komşuluklar (@def:tsp-neighbourhood) koyarsak tanım aynen geçer.

::: definition def:tmap-continuous-at (Bir noktada süreklilik)
$f(x)$'in her $V$ komşuluğu için $x$'in $f(U) \subseteq V$ koşulunu sağlayan bir $U$ komşuluğu varsa, bir $f \colon X \to Y$ dönüşümü $x \in X$ noktasında süreklidir.
:::

::: lean def:tmap-continuous-at
:::

::: theorem thm:tmap-equivalent-forms (Süreklilik biçimleri)
$f \colon X \to Y$ dönüşümü için şu önermeler denktir.

1. $f$ dönüşümü süreklidir.
2. $Y$'nin her kapalı kümesinin ters görüntüsü $X$'te kapalıdır.
3. $f$ dönüşümü $X$'in her noktasında süreklidir.
4. $Y$'nin topolojisinin bir $\mathcal{B}$ tabanı (@def:tsp-basis) için, $B \in \mathcal{B}$ olmak üzere her $f^{-1}(B)$ kümesi açıktır.
:::

::: proof
(1) ve (2) denktir, çünkü $f^{-1}(Y \setminus F) = X \setminus f^{-1}(F)$ ve bir küme ancak ve ancak tümleyeni açık olduğunda kapalıdır.

(1)'den (3) çıkar. $V$, $f(x)$'in bir komşuluğu olsun. $V$, $f(x) \in W$ olan bir açık $W$ kümesi içerir. O zaman $U = f^{-1}(W)$ açıktır ve $x$'i içerir, yani $x$'in bir komşuluğudur ve $f(U) \subseteq W \subseteq V$ olur.

(3)'ten (1) çıkar. $V$, $Y$'de açık olsun ve $x \in f^{-1}(V)$ alalım. O zaman $V$, $f(x)$'in bir komşuluğudur, dolayısıyla $x$'in bir $U$ komşuluğu için $f(U) \subseteq V$ olur. $x \in O_x \subseteq U$ koşulunu sağlayan açık bir $O_x$ seçin. O zaman $O_x \subseteq f^{-1}(V)$ olur ve $f^{-1}(V)$, açık $O_x$ kümelerinin birleşimidir, dolayısıyla açıktır.

(1)'den (4) çıkar, çünkü bir tabanın her üyesi açıktır. (4)'ten (1) çıkar: her açık $V$ kümesi, $\mathcal{B}$'nin üyelerinin bir birleşimidir, $V = \bigcup_i B_i$. Bu yüzden $f^{-1}(V) = \bigcup_i f^{-1}(B_i)$ açıktır.
:::

::: lean thm:tmap-equivalent-forms
:::

\(4) biçimi, yalnızca birkaç açık kümeyi test etmemizin yeteceğini söyler. $f \colon X \to \mathbb{R}$ dönüşümü için açık aralıklar bir taban oluşturur, bu yüzden her $f^{-1}((a, b))$ açık olduğunda $f$ süreklidir. @exr:tmap-closure-image alıştırması bir biçim daha verir: $f$, ancak ve ancak her $A \subseteq X$ için $f(\overline{A}) \subseteq \overline{f(A)}$ olduğunda süreklidir (@def:tsp-closure).

::: check chk:tmap-continuity
1. $X = \{ a, b \}$ kümesinin açık kümeleri $\varnothing$, $\{ a \}$ ve $X$ olsun. $X \to \mathbb{R}$ dönüşümlerinden hangileri süreklidir?
2. Sonlu tümleyenler topolojisiyle $\mathbb{R}$'den kendisine giden her birebir dönüşümün sürekli olduğunu gösterin.
3. $f \colon X \to Y$ dönüşümünün, ancak ve ancak $f(x)$'in her $V$ komşuluğu için $f^{-1}(V)$ kümesi $x$'in bir komşuluğu ise $x$ noktasında sürekli olduğunu gösterin.
:::
