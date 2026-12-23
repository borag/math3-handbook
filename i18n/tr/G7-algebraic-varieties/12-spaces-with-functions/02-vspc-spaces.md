---
title: "Fonksiyonlu uzaylar"
source: content/G7-algebraic-varieties/12-spaces-with-functions/02-vspc-spaces.md
source_hash: "996584f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

Kuazi projektif bir varyete üzerinde regülerlik yerel bir özelliktir. Bir regüler fonksiyonun kısıtlaması regülerdir, küçük açık kümeler üzerindeki çakışan regüler fonksiyonlar yapıştırılabilir ve $f$'nin sıfırının olmadığı yerde $1/f$ regülerdir. Şimdi bu üç olguyu tanım olarak alıyoruz.

::: definition def:vspc-space (Fonksiyonlu uzay)
Bir **fonksiyonlu uzay** (space with functions), bir $X$ topolojik uzayı ile birlikte her $U \subseteq X$ açık kümesi için $U \to k$ fonksiyonlarından oluşan bir $\mathcal{O}_X(U)$ kümesidir. Her $\mathcal{O}_X(U)$, fonksiyonların toplamı ve çarpımıyla bir $k$-cebiridir, sabitleri içerir ve üç koşul sağlanır.

1. *Kısıtlama.* $f \in \mathcal{O}_X(U)$ ve $V \subseteq U$ açık ise $f|_V \in \mathcal{O}_X(V)$'dir.
2. *Yerel parçalar.* $U_i$ açık kümeleriyle $U = \bigcup_i U_i$ ise ve $f : U \to k$, bütün $i$'ler için $f|_{U_i} \in \mathcal{O}_X(U_i)$ olan bir fonksiyon ise $f \in \mathcal{O}_X(U)$'dur.
3. *Tersler.* $f \in \mathcal{O}_X(U)$ ise $D(f) = \{ p \in U : f(p) \ne 0 \}$ açıktır ve $1/f \in \mathcal{O}_X(D(f))$'dir.

$\mathcal{O}_X(U)$'nun elemanları $U$ üzerindeki *regüler fonksiyonlardır*.
:::

::: lean def:vspc-space
:::

*Fonksiyonlu uzayların bir morfizması* $\varphi : X \to Y$, bütün açık $V \subseteq Y$ ve bütün $f \in \mathcal{O}_Y(V)$ için $f \circ \varphi \in \mathcal{O}_X(\varphi^{-1}(V))$ olan sürekli bir dönüşümdür. Önceki gibi $\varphi^*f = f \circ \varphi$ yazarız. Birim dönüşümler ve morfizmaların bileşkeleri morfizmalardır. Bir izomorfizma, tersi de bir morfizma olan birebir ve örten bir morfizmadır. 2. koşul gereğince, $X$'in bir açık örtüsünün kümelerine kısıtlamaları morfizma olan bir dönüşüm bir morfizmadır.

@fig:vspc-restriction ilk iki koşulu gösterir.

::: figure fig:vspc-restriction {fig=g7-vspc-restriction width=0.8}
$a$'sı çıkarılmış doğru, $b$'si çıkarılmış doğru ve iki açık kümenin birleşimi üzerinde regüler fonksiyonlar. $f$'nin $U_i$'ye kısıtlaması $f_i$'dir. Tersine, $f_1$ ve $f_2$, $U_1 \cap U_2$ üzerinde çakışır, dolayısıyla tek bir $f$ fonksiyonunun parçalarıdır.
:::

İki tür örneğe gereksinimimiz vardır.

- *Kuazi projektif varyeteler.* $X$, regüler fonksiyonlarıyla birlikte kuazi projektif olsun (@def:mrat-regular). Tanım noktaların komşuluklarından söz ettiğinden 1. ve 2. koşullar sağlanır. Bir açık küme üzerinde $f = G/H$ ise $G \ne 0$ olan yerde $1/f = H/G$'dir ve @lem:mrat-continuous ile birlikte bu, 3. koşulu verir.
- *Alt kümeler.* $X$ bir fonksiyonlu uzay ve $Z \subseteq X$, alt uzay topolojisiyle, herhangi bir alt küme olsun. $\mathcal{O}_Z(W)$, $W$ üzerindeki, $W$'nin her noktasının yakınında $X$'in açık kümeleri üzerindeki regüler fonksiyonların kısıtlamaları olan fonksiyonların kümesi olsun. O zaman $Z$ bir fonksiyonlu uzaydır. Bir $T \to Z$ dönüşümü ancak ve ancak $X$'e bir morfizma ise bir morfizmadır, çünkü $Z$ üzerindeki fonksiyonlar yerel olarak kısıtlamalardır. Açık $Z$ için $\mathcal{O}_Z(W) = \mathcal{O}_X(W)$'dir. Her açık ve her kapalı alt küme üzerinde kullandığımız yapı budur.

::: proposition prop:vspc-same-morphisms (Eski morfizmalar) {lean="none: the Lean files define spaces with functions, but Mathlib has no structure of one on a quasi-projective variety to compare the two kinds of morphisms"}
$X$ ve $Y$ kuazi projektif varyeteler ve $\varphi : X \to Y$ bir dönüşüm olsun. Aşağıdakiler denktir.

1. $\varphi$, @def:mrat-morphism anlamında varyetelerin bir morfizmasıdır.
2. $\varphi$, $X$ ve $Y$ fonksiyonlu uzaylarının bir morfizmasıdır.
3. Her $p \in X$'in, $\varphi$'nin bir $V \subseteq Y$ afin açık alt kümesinin içine gönderdiği bir $U$ açık komşuluğu vardır ve $\varphi : U \to V \subseteq \mathbb{A}^m$'nin koordinatları $U$ üzerinde regüler fonksiyonlardır.
:::

İspat @exr:vspc-same-morphisms alıştırmasıdır. Özel olarak kuazi projektif bir varyete, izomorfizma farkıyla, regüler fonksiyonlarıyla belirlenir.

## Bir afin varyeteye morfizmalar

Bu kısımda bir $Y$ afin varyetesi, regüler fonksiyonlarıyla birlikte bir $\mathbb{A}^n$'nin kapalı bir alt kümesidir. Sonraki önerme, @prop:mrat-to-affine önermesinin bütün fonksiyonlu uzaylara genişletilmesidir. 3. koşulun nedeni budur.

::: proposition prop:vspc-to-affine (Bir afin varyeteye dönüşümler) {lean="none: the Lean files define spaces with functions, but Mathlib has no morphisms of them to affine varieties as sets of points, so this bijection has no statement there"}
$X$ bir fonksiyonlu uzay ve $Y \subseteq \mathbb{A}^n$ bir afin varyete olsun.

1. Bir $\varphi = (\varphi_1, \dots, \varphi_n) : X \to Y$ dönüşümü ancak ve ancak $\varphi_1, \dots, \varphi_n \in \mathcal{O}_X(X)$ ise bir morfizmadır.
2. $\varphi \mapsto \varphi^*$ dönüşümü, $X \to Y$ morfizmalarından $k[Y] \to \mathcal{O}_X(X)$ $k$-cebiri homomorfizmalarına bir birebir eşlemedir.
:::

::: proof
1. $\varphi_i$'ler $y_i$ koordinatlarının geri çekmeleridir. Demek ki $\varphi$ bir morfizma ise regülerdirler. Tersine, bütün $\varphi_i$'ler regüler olsun. $g \in k[Y]$ için $g \circ \varphi$ fonksiyonu $\varphi_i$'lerin bir polinomudur, dolayısıyla $\mathcal{O}_X(X)$ içindedir. $\varphi^{-1}(D(g)) = D(g \circ \varphi)$ kümesi 3. koşul gereğince açıktır. $D(g)$ kümeleri $Y$'nin topolojisinin bir tabanıdır, dolayısıyla $\varphi$ süreklidir. Şimdi $f \in \mathcal{O}_Y(V)$ olsun. @thm:mrat-affine-regular gereğince $V$, $h \in k[Y]$ olmak üzere, üzerlerinde bir $g \in k[Y]$ için $f = g/h^m$ olan $D(h)$ kümeleriyle örtülür. $\varphi^{-1}(D(h)) = D(h \circ \varphi)$ üzerinde $f \circ \varphi$ fonksiyonu, $g \circ \varphi$ ile $1/(h \circ \varphi)$'nin bir kuvvetinin çarpımıdır. 3. koşul gereğince orada regülerdir ve 2. koşul gereğince $\varphi^{-1}(V)$ üzerinde regülerdir.
2. $\varphi$'nin koordinatları $\varphi^*(y_i)$'dir, dolayısıyla $\varphi$, $\varphi^*$ ile belirlenir. $\alpha : k[Y] \to \mathcal{O}_X(X)$ bir homomorfizma olsun ve $\varphi = (\alpha(y_1), \dots, \alpha(y_n))$ koyalım. $n$ değişkenli bir $g$ polinomu için $g \circ \varphi = \alpha(g|_Y)$ elde ederiz. $g$, $Y$ üzerinde sıfır oluyorsa $g \circ \varphi = 0$'dır. Demek ki $\varphi$, $X$'i $Y$'nin içine gönderir. 1. madde gereğince bir morfizmadır ve $\varphi^* = \alpha$'dır.
:::

::: pitfall pit:vspc-inverses (Üçüncü koşul gereklidir)
$X$, Zariski topolojisiyle doğru olsun ve boş olmayan her açık küme üzerinde yalnızca polinomlara regüler diyelim. 1. ve 2. koşullar sağlanır, çünkü boş olmayan bir açık küme üzerinde çakışan iki polinom eşittir. $k[t]$'nin birim dönüşümü bir $k[\mathbb{A}^1] \to \mathcal{O}_X(X)$ homomorfizmasıdır. Ama $X \to \mathbb{A}^1$ birim dönüşümü bir morfizma değildir, çünkü $D(t)$ üzerindeki $1/t$ fonksiyonu $X$ üzerinde regüler değildir. 3. koşul bu $X$'i dışarıda bırakır.
:::

::: check chk:vspc-spaces
1. $X$, ayrık topolojiyle bir küme olsun ve her fonksiyon regüler olsun. Üç koşul doğru mudur? Böyle iki uzay arasındaki hangi dönüşümler morfizmadır?
2. $X$ bir fonksiyonlu uzay olsun. $X$ üzerindeki bir regüler fonksiyonun bir $X \to \mathbb{A}^1$ morfizmasıyla aynı şey olduğunu gösterin.
3. $S = V(x^2 + y^2 - 1) \subseteq \mathbb{A}^2$ çemberi içinde $Z$, üç noktadan oluşan bir küme olsun. $Z$ üzerindeki regüler fonksiyonlar nelerdir?
:::
