---
title: "Denklemsiz afin varyeteler"
source: content/G7-algebraic-varieties/12-spaces-with-functions/03-vspc-affine.md
source_hash: "b1ef0033"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{A}^n$'nin kapalı bir alt kümesi ile bir koordinat değişikliği altındaki görüntüsü farklı kümelerdir, ama aynı fonksiyonlu uzaydır. Bundan sonra bir *afin varyete*, bir $\mathbb{A}^n$'nin, regüler fonksiyonlarıyla birlikte, kapalı bir alt kümesine izomorf olan bir fonksiyonlu uzaydır. Halkası $k[X] = \mathcal{O}_X(X)$'tir. Artık halkadan başlayabiliriz.

::: theorem thm:vspc-affine (Afin varyeteler ve halkaları) {lean="none: Mathlib has no affine variety of a reduced affine algebra as a set of points with its coordinate ring, so this theorem has no statement there"}
$A$, $k$ üzerinde $0$ dışında nilpotent elemanı olmayan bir [[affine-algebra|afin cebir]] olsun.

1. $k$-cebirlerinin bir $\alpha : A \to k[X]$ izomorfizması olan bir $X$ afin varyetesi vardır.
2. $\alpha' : A \to k[X']$ bu türden başka bir izomorfizma olsun. O zaman $\theta^* \circ \alpha = \alpha'$ olan tam olarak bir $\theta : X' \to X$ izomorfizması vardır.
3. $X$ varyetesi, $A = k[X]$ halkasından yeniden bulunur. $p \mapsto \mathfrak{m}_p = \{ f \in A : f(p) = 0 \}$ dönüşümü, $X$'ten $A$'nın maksimal ideallerinin kümesine bir birebir eşlemedir. Kapalı kümeler, $A$'nın $J$ idealleri için $\{ \mathfrak{m} : \mathfrak{m} \supseteq J \}$ kümelerine karşılık gelir. $f(p)$ değeri, $f - c \in \mathfrak{m}_p$ olan biricik $c \in k$'dir. Bir $U$ açık kümesi üzerindeki bir fonksiyon ancak ve ancak, $U$'nun her noktasının yakınında, $a, h \in A$ olmak ve $h$'nin orada sıfırı olmamak üzere bir $a/h$ oranı ise regülerdir.
:::

::: proof
1. $A$'nın $a_1, \dots, a_n$ üreteçlerini seçelim ve $I$, $k[x_1, \dots, x_n] \to A$, $x_i \mapsto a_i$ homomorfizmasının çekirdeği olsun. O zaman $k[x_1, \dots, x_n]/I \cong A$'dır. $A$'nın $0$ dışında nilpotent elemanı olmadığından $I$ ideali bir radikal idealdir. $X = V(I) \subseteq \mathbb{A}^n$ olsun. Nullstellensatz gereğince $X$ üzerinde sıfır olan polinomlar $I$'nın elemanlarıdır, dolayısıyla $k[X] = k[x_1, \dots, x_n]/I \cong A$'dır.
2. $X$ ve $X'$'nü afin uzayların kapalı alt kümeleri olarak alabiliriz. @prop:vspc-to-affine gereğince $\theta^* = \alpha' \circ \alpha^{-1}$ olan tam olarak bir $\theta : X' \to X$ morfizması ve $\eta^* = \alpha \circ \alpha'^{-1}$ olan tam olarak bir $\eta : X \to X'$ morfizması vardır. O zaman $(\theta \circ \eta)^* = \eta^* \circ \theta^*$, $k[X]$'in birim dönüşümüdür. Biriciklik gereğince $\theta \circ \eta$, $X$'in birim dönüşümüdür ve aynı biçimde $\eta \circ \theta$, $X'$'nün birim dönüşümüdür.
3. Birebir eşleme, @thm:avar-dictionary teoreminin 3. maddesidir. Kapalı bir küme, $A$'nın bir $J$ ideali için $V(J)$'dir ve $p \in V(J)$, $J \subseteq \mathfrak{m}_p$ demektir. $f - f(p)$ fonksiyonu $p$'de sıfır olur. $f - c$ de $p$'de sıfır oluyorsa $c = f(p)$'dir. Son ifade, esas açık kümeler üzerinde @thm:mrat-affine-regular teoremidir.
:::

Demek ki “halkası $A$ olan afin varyete” diyebiliriz. Noktaları $A$'nın maksimal idealleridir ve üreteç seçmeyiz. Bir $A \to B$ homomorfizması, $B$'nin varyetesinden $A$'nın varyetesine bir morfizma verir ve bileşke korunur.

## Bir açık küme ne zaman afindir?

Bir afin varyetenin açık bir alt kümesi bir fonksiyonlu uzaydır ve yine afin olabilir. $f \in k[X]$ için $D(f)$ kümesi, halkası $k[X]_f$ olan bir afin varyetedir (@prop:mrat-affine-basis). Herhangi bir uzay için bir test vardır.

::: proposition prop:vspc-affine-test (Afin uzaylar için bir test) {lean="none: the Lean files define spaces with functions, but Mathlib has no affine variety of an affine algebra with its morphism epsilon, so this test has no statement there"}
$U$, $A = \mathcal{O}_U(U)$ bir afin cebir olan bir fonksiyonlu uzay olsun. $Y$, halkası $A$ olan afin varyete ve $\varepsilon : U \to Y$, @prop:vspc-to-affine gereğince $A \to \mathcal{O}_U(U)$ birim dönüşümüne ait morfizma olsun. O zaman $U$ ancak ve ancak $\varepsilon$ bir izomorfizma ise afindir.
:::

::: proof
Değerleri bir cisimde olan fonksiyonların bir halkasının $0$ dışında nilpotent elemanı yoktur, dolayısıyla $Y$ vardır. $\varepsilon$ bir izomorfizma ise $U$ afindir. $U$ afin ise $U$ ve $Y$ afin varyetelerdir ve $\varepsilon^*$, halkalarının bir izomorfizmasıdır. Demek ki @thm:vspc-affine teoreminin 2. maddesi gereğince $\varepsilon$ bir izomorfizmadır.
:::

Orijini çıkarılmış düzlem için @prop:mrat-punctured gereğince $\mathcal{O}_U(U) = k[x, y]$'dir. Demek ki $Y = \mathbb{A}^2$'dir ve $\varepsilon$, orijini atlayan kapsama dönüşümüdür. $\mathbb{P}^1$ için halka $k$'dir ve $Y$ yalnız bir noktadır. Fonksiyonu çok az olan bir uzay afin değildir ve onu daha küçük sayfalar üzerinde betimlememiz gerekir.

::: check chk:vspc-affine
1. Halkası $k \times k$ olan afin varyete nedir? Maksimal idealleri nelerdir?
2. Hangi afin varyetenin halkası $k[x, y]/(xy - 1)$'dir ve bu, $\mathbb{A}^1$'in hangi açık alt kümesine izomorftur?
3. Halkası $k[x]/(x^2)$ olan bir afin varyete neden yoktur?
:::
