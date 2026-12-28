---
title: "Sözlük"
source: content/G7-algebraic-varieties/01-affine-varieties/03-avar-dictionary.md
source_hash: "23dc220d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde üç tür indirgenemez kapalı küme tanıyoruz: düzlem, indirgenemez eğriler ve noktalar. $k[x, y]$ polinom halkasının da üç tür asal ideali vardır: $(0)$, $f$ indirgenemez olmak üzere $(f)$ idealleri ve $(x - a, y - b)$ maksimal idealleri (A7, @ex:nlst-plane-primes). @fig:avar-dictionary iki listeyi yan yana koyar. Bu kısım, listelerin her afin varyete için her zaman eşleştiğini ispatlar.

::: figure fig:avar-dictionary {fig=g7-avar-dictionary width=0.95}
Gerçek noktalarla çizilen düzlem, $y^2 = x^3 + x^2$ eğrisi ve onun üzerindeki $(3, 6)$ noktası, $k[x, y]$'deki ideallerinin yanında. Yukarıdan aşağıya doğru kümeler küçülür, idealler büyür.
:::

## Cebirden iki olgu

Bir noktalar kümesinin ideali, yola çıktığımız idealden büyük olabilir: $\mathbb{A}^1$'de $V(x^2) = V(x)$'tir. Farkı [[radical-of-ideal|radikal]] betimler. $k$ cebirsel kapalı olduğundan, güçlü [[hilbert-nullstellensatz|Nullstellensatz]] (A7, @thm:nlst-strong) $k[x_1, \dots, x_n]$'nin her $J$ ideali için şunu söyler:
$$ I(V(J)) = \operatorname{rad}(J) = \{ f : f^N \in J \text{, şu tam sayılardan biri için: } N \geq 1 \} . $$ {#eq:avar-nullstellensatz}
Demek ki $f$, $J$'nin her ortak sıfırında sıfır oluyorsa $f$'nin bir kuvveti $J$'dedir. Özel olarak $V(J) = \emptyset$ olması $1 \in J$ olmasını zorunlu kılar.

Bir $X \subseteq \mathbb{A}^n$ varyetesinin [[coordinate-ring|koordinat halkası]] şudur
$$ k[X] = k[x_1, \dots, x_n]/I(X) $$ {#eq:avar-coordinate-ring}
(A7, @def:nlst-coordinate-ring). İki polinomun sınıfı ancak ve ancak $X$ üzerindeki değerleri aynıysa aynıdır. Demek ki $k[X]$, polinomlarla verilen $X \to k$ fonksiyonlarının halkasıdır ve onun bir $f$ elemanının her $p \in X$'te bir $f(p)$ değeri vardır. Elemanlarına $X$ üzerindeki polinom fonksiyonları deriz. $x_1, \dots, x_n$'nin sınıfları koordinat fonksiyonlarıdır ve onları yine $x_1, \dots, x_n$ ile yazarız. $f^N$, $X$ üzerinde $0$ ise $f$ de $X$ üzerinde $0$'dır, dolayısıyla $k[X]$ indirgenmiştir.

@sec:avar-opening kısmındaki $C$ düğümlü kübiği için, @prop:avar-node-ring gereğince $k[C] = k[x, y]/(y^2 - x^3 - x^2) \cong k[t^2 - 1, t^3 - t]$'dir.

## Teorem

Polinom halkasının yerine $k[X]$'i koyarak $X$'in içindeki sıfır kümelerinden ve ideallerden söz edebiliriz. $k[X]$'in bir $J$ ideali ve $X$'in bir $Y$ alt kümesi için şunları koyun:
$$ V(J) = \{ p \in X : f(p) = 0 \text{, şu elemanların her biri için: } f \in J \} , \qquad I_X(Y) = \{ f \in k[X] : f(q) = 0 \text{, şu noktaların her biri için: } q \in Y \} . $$ {#eq:avar-relative}
Bir $p \in X$ noktası için $\mathfrak{m}_p = I_X(\{p\})$ olsun; bu, $k[X] \to k$, $f \mapsto f(p)$ değerlendirmesinin çekirdeğidir. $k[X]/\mathfrak{m}_p \cong k$ bir cisim olduğundan $\mathfrak{m}_p$ bir maksimal idealdir.

::: theorem thm:avar-dictionary (Bir afin varyetenin sözlüğü) {lean="none: this library has only the radical and the maximal ideals for the whole affine space, not the dictionary of a general affine variety"}
$X \subseteq \mathbb{A}^n$ bir afin varyete olsun.

1. $k[X]$'in her $J$ ideali için $I_X(V(J)) = \operatorname{rad}(J)$'dir. $J \mapsto V(J)$ ve $Y \mapsto I_X(Y)$ dönüşümleri, $k[X]$'in radikal idealleri ile $X$'in kapalı alt varyeteleri arasında birbirinin tersi olan birebir eşlemelerdir. İkisi de kapsamaları ters çevirir.
2. Kapalı bir $Y$ alt varyetesi ancak ve ancak $I_X(Y)$ bir asal ideal ise indirgenemezdir.
3. $p \mapsto \mathfrak{m}_p$ dönüşümü, $X$'in noktalarından $k[X]$'in maksimal ideallerine bir birebir eşlemedir.
4. $X$'in kapalı bir $Y$ alt varyetesi için, fonksiyonların kısıtlaması $k[X]/I_X(Y) \cong k[Y]$ izomorfizmasını verir.
:::

::: proof
$P = k[x_1, \dots, x_n]$ ve $\pi : P \to k[X]$ bölüm dönüşümü olsun. $X = \mathbb{A}^n$ için 1-3. maddeler A7, @thm:nlst-strong ve @prop:nlst-varieties ifadeleridir. Bunları $X$'e taşırız.

1. $J$, $k[X]$'in bir ideali olsun. $\pi^{-1}(J)$ ideali $I(X)$'i içerir ve sıfırları $J$'ninkilerle aynıdır. Demek ki $V(J)$ kapalıdır. @eq:avar-nullstellensatz gereğince bir $F$ polinomu ancak ve ancak bir $N \geq 1$ için $F^N \in \pi^{-1}(J)$ ise, yani $\pi(F)^N \in J$ ise, $V(J)$ üzerinde sıfır olur. Bu, $I_X(V(J)) = \operatorname{rad}(J)$ eşitliğini ispatlar. Radikal bir $J$ için bu $J$'dir. Her $I_X(Y)$ radikaldir, çünkü $Y$ üzerinde $f^N = 0$ olması $Y$ üzerinde $f = 0$ olmasını verir. Şimdi $Y$, $X$'in kapalı bir alt kümesi olsun. O zaman $I_X(Y) = \pi(I(Y))$'nin $X$'teki sıfırları $I(Y)$'ninkilerle aynıdır, dolayısıyla $V(I_X(Y)) = V(I(Y)) = Y$'dir. Demek ki dönüşümler birbirinin tersidir. Daha büyük bir idealin daha az sıfırı vardır ve daha büyük bir küme üzerinde daha az fonksiyon sıfır olur.

2. $\pi^{-1}(I_X(Y)) = I(Y)$ olduğundan $\pi$ dönüşümü bir $P/I(Y) \cong k[X]/I_X(Y)$ izomorfizması indükler. Demek ki $I_X(Y)$ ancak ve ancak $I(Y)$ asal ise asaldır. A7, @prop:nlst-varieties gereğince bu, ancak ve ancak $Y$ indirgenemez ise geçerlidir.

3. $\pi$ altında ters görüntü almak, $k[X]$'in maksimal ideallerinden $P$'nin $I(X)$'i içeren maksimal ideallerine bir birebir eşleme verir. $P$'nin maksimal idealleri, $p \in \mathbb{A}^n$ olmak üzere $I(\{p\})$ idealleridir; her nokta için yalnız bir tane vardır. Böyle bir ideal ancak ve ancak $p \in V(I(X)) = X$ ise $I(X)$'i içerir ve o zaman $\pi^{-1}(\mathfrak{m}_p)$'dir.

4. 2\. maddedeki $P/I(Y)$ halkası $k[Y]$'dir ve izomorfizmanın tersi fonksiyonların kısıtlamasıdır.
:::

Teoremin kısa bir biçimi vardır:

| $X$'in geometrisi | $k[X]$'in cebiri |
| --- | --- |
| bir $p$ noktası | bir $\mathfrak{m}_p$ maksimal ideali |
| kapalı bir $Y$ alt varyetesi | bir $I_X(Y)$ radikal ideali |
| indirgenemez kapalı bir alt varyete | bir asal ideal |
| $Y \cap Z$ | $\operatorname{rad}(I_X(Y) + I_X(Z))$ |
| $Y \cup Z$ | $I_X(Y) \cap I_X(Z)$ |
| $X$ indirgenemezdir | $k[X]$ bir tamlık bölgesidir |

$Y \cap Z$ satırı, $V(I_X(Y) + I_X(Z)) = Y \cap Z$ olduğundan geçerlidir. Sıradaki örneğin gösterdiği gibi, orada radikal gereklidir.

::: example ex:avar-tangent-lost (Sözlüğün unuttuğu)
$Y = V(y - x^2)$ bir parabol, $Z = V(y)$ ise onun orijindeki teğet doğrusu olsun. O zaman $Y \cap Z = \{(0, 0)\}$'dır. $I(Y) + I(Z) = (y - x^2, y) = (x^2, y)$ ideali radikal değildir ve radikali $(x, y)$'dir. $V(y - x)$ doğrusu parabolü $(0, 0)$ ve $(1, 1)$ noktalarında keser. Orada $(y - x^2, y - x) = (x^2 - x, y - x)$ bir radikal idealdir (@exr:avar-two-points).

Her iki durumda da $k[x, y]/(I(Y) + I(Z))$'nin $k$ üzerindeki boyutu $2$'dir. Demek ki ideal hâlâ iki ortak nokta sayar, noktalar kümesi ise saymaz. Bölüm 7 bu sayımı kesin hâle getirir.
:::

## Düzlemdeki eğriler

$X = \mathbb{A}^2$ için teorem, $k[x, y]$'nin asallarının listesini bir kümeler listesine dönüştürür. $\mathbb{A}^2$'nin her indirgenemez kapalı alt kümesi ya düzlemdir, ya $f$ indirgenemez olmak üzere bir $V(f)$ eğrisidir ya da bir noktadır.

$Z \neq V(f)$, indirgenemez bir $V(f)$ eğrisinin kapalı bir alt kümesi olsun. $f$'nin bölmediği bir $g \in I(Z)$ vardır, dolayısıyla $Z \subseteq V(f, g)$, @prop:avar-plane-closed gereğince sonludur. Demek ki indirgenemez bir düzlem eğrisinin topolojisi, afin doğrununki gibi, sonlu tümleyenler topolojisidir.

## Spektrum

A7 her $A$ halkasına, asal ideallerinin $\operatorname{Spec} A$ uzayını bağladı. Bu uzayın kapalı noktaları maksimal ideallerdir (A7, @sec:prsp-correspondence). Demek ki $A = k[X]$ için kapalı noktalar $X$'in noktalarıdır. Topolojiler de eşleşir.

::: proposition prop:avar-closed-points (Bir spektrumun kapalı noktaları olarak bir varyete) {lean="none: Mathlib has the closed points of PrimeSpectrum, but not the homeomorphism from an affine variety as a set of points onto them"}
$X$ bir afin varyete olsun. $\mu : X \to \operatorname{Spec} k[X]$, $p \mapsto \mathfrak{m}_p$ dönüşümü, $X$'ten $\operatorname{Spec} k[X]$'in kapalı noktalarının alt uzayı üzerine bir homeomorfizmadır. $Z \mapsto \mu^{-1}(Z)$ dönüşümü, $\operatorname{Spec} k[X]$'in kapalı alt kümelerinden $X$'in kapalı alt kümelerine bir birebir eşlemedir.
:::

::: proof
@thm:avar-dictionary gereğince $\mu$, $X$'ten maksimal ideallerin $M$ kümesine bir birebir eşlemedir; maksimal idealler kapalı noktalardır. $\operatorname{Spec} k[X]$'in kapalı bir alt kümesi, bir $J$ idealini içeren asalların $\mathcal{V}(J)$ kümesidir. $p \in X$ için
$$ \mu(p) \in \mathcal{V}(J) \iff J \subseteq \mathfrak{m}_p \iff f(p) = 0 \text{, şu elemanların her biri için: } f \in J \iff p \in V(J) . $$ {#eq:avar-closed-match}
Demek ki $\mu^{-1}(\mathcal{V}(J)) = V(J)$'dir ve $\mu$ süreklidir. $X$'in kapalı $V(J)$ kümesinin görüntüsü $\mathcal{V}(J) \cap M$'dir ve bu, $M$'de kapalıdır. Demek ki $\mu : X \to M$ bir homeomorfizmadır.

$J$ radikal idealleri, A7, @thm:prsp-correspondence gereğince $\mathcal{V}(J)$ kümelerine, @thm:avar-dictionary gereğince de $V(J)$ kümelerine karşılık gelir. Demek ki $\mathcal{V}(J) \mapsto V(J)$ bir birebir eşlemedir.
:::

Spektrumun $X$'ten daha çok noktası vardır: birden çok noktası olan her indirgenemez kapalı $Y$ alt varyetesi için bir $I_X(Y)$ noktası daha. $k[C]$'nin spektrumu, $C$ eğrisi ve tek bir jenerik noktadır. Bu kitapta bir varyetenin noktaları, onun kapalı noktalarıdır.

::: check chk:avar-dictionary
1. $X = V(y - x^2) \subseteq \mathbb{A}^2$ ve $p = (1, 1)$ olsun. $\mathfrak{m}_p \subseteq k[X]$'in tek bir eleman tarafından üretildiğini gösterin.
2. $\mathbb{C}[x, y]$'nin $(x^2 + y^2)$ ideali asal mıdır? Hem cebirle hem varyeteyle cevaplayın.
3. $\mathbb{A}^1$ doğrusunun hangi kapalı alt kümeleri $k[x]$'in $(x^3 - x^2)$, $(0)$ ve $(1)$ ideallerine aittir? İdeallerin hangileri radikaldir?
:::
