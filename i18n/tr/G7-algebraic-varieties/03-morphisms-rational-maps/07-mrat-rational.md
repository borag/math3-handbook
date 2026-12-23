---
title: "Rasyonel dönüşümler"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/07-mrat-rational.md
source_hash: "43879bd3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hemen hemen her yerde tanımlı dönüşümler

$[x : y : z] \mapsto [x : y]$ izdüşümü $[0 : 0 : 1]$'de tanımlı değildir ve orada başka hiçbir formül yardım etmez. Yine de onunla çalışmak isteriz. İndirgenemez bir varyete üzerinde bunun zararı yoktur: boş olmayan iki açık küme her zaman kesişir ve bir morfizma, boş olmayan bir açık küme üzerindeki değerleriyle belirlenir.

::: definition def:mrat-rational-map (Rasyonel dönüşüm) {lean="none: Mathlib has no rational maps of quasi-projective varieties as classes of morphisms on open sets"}
$X$ indirgenemez bir kuazi projektif varyete ve $Y$ herhangi bir kuazi projektif varyete olsun. Boş olmayan bir $U \subseteq X$ açık kümesi ile bir $\varphi : U \to Y$ morfizmasından oluşan $(U, \varphi)$ ikililerini ele alın. $U \cap V$ üzerinde $\varphi = \psi$ ise iki $(U, \varphi)$ ve $(V, \psi)$ ikilisi denktir. Böyle ikililerin bir denklik sınıfına $X \dashrightarrow Y$ **rasyonel dönüşüm**ü (rational map) denir. $X$ üzerinde bir *rasyonel fonksiyon*, bir $X \dashrightarrow \mathbb{A}^1$ rasyonel dönüşümüdür.
:::

Bağıntı geçişkendir. $U \cap V$ üzerinde $\varphi = \psi$ ve $V \cap W$ üzerinde $\psi = \chi$ ise $U \cap V \cap W$ üzerinde $\varphi = \chi$ olur. Bu küme $U \cap W$ içinde yoğundur, dolayısıyla @prop:mrat-graph gereğince $U \cap W$ üzerinde $\varphi = \chi$ olur.

::: definition def:mrat-domain (Tanım bölgesi) {lean="none: Mathlib has no rational maps of quasi-projective varieties, so their domains of definition have no statement there"}
Bir $\varphi : X \dashrightarrow Y$ rasyonel dönüşümünün sınıfındaki *bütün* $(U, \varphi_U)$ ikililerinin $U$ açık kümelerinin birleşimine bu dönüşümün **tanım bölgesi** (domain of definition) denir. $\operatorname{dom} \varphi$ yazarız.
:::

$\varphi_U$ morfizmaları örtüştükleri yerde çakışır, dolayısıyla birlikte tek bir $\operatorname{dom} \varphi \to Y$ morfizması oluştururlar. Bu, en büyük temsilcidir. Tanım bölgesini bulmak için tek bir formül yetmez. @sec:mrat-opening kısmındaki, çemberden $\mathbb{P}^1$'e giden dönüşümün gösterdiği gibi, bütün temsilciler hesaba katılır. Onun tanım bölgesi çemberin tamamıdır.

::: example ex:mrat-domain (xw = yz konisi üzerinde x/y'nin tanım bölgesi)
$X = V(xw - yz) \subseteq \mathbb{A}^4$ olsun; bu, indirgenemezdir: $xw - yz$ polinomu $x$'e göre doğrusaldır ve $w$ ile $-yz$ katsayıları aralarında asaldır, dolayısıyla indirgenemezdir. $f$, @ex:mrat-two-formulas içindeki $x/y = z/w$ rasyonel fonksiyonu olsun. Tanım bölgesi $U = D(y) \cup D(w)$'yi içerir. Başka hiçbir noktayı içermez. Önce $a \ne 0$ ya da $b \ne 0$ olmak üzere $p = (a, 0, b, 0)$ olsun. $g = y/x = w/z$ rasyonel fonksiyonu $p$'nin yakınında regülerdir ve $g(p) = 0$'dır. $f$, $p$'de regüler olsaydı $p$'nin yakınında $fg = 1$ olurdu, ama $f(p)g(p) = 0$'dır. Bu türden $p$ noktalarının kapanışında orijin vardır ve tanım bölgesinin tümleyeni kapalıdır. Demek ki orijin de tanım bölgesinin içinde değildir ve $\operatorname{dom} f = U$ olur.
:::

## Fonksiyon cismi

::: definition def:mrat-function-field (Fonksiyon cismi) {lean="none: Mathlib has no rational functions on a quasi-projective variety, so the function field as a set of classes of functions is not there"}
$X$ indirgenemez bir kuazi projektif varyete olsun. $X$ üzerindeki rasyonel fonksiyonların, fonksiyonların toplamı ve çarpımıyla alınan $k(X)$ kümesine $X$ **varyetenin fonksiyon cismi** (function field of a variety) denir.
:::

Bu bir cisimdir: $f \ne 0$ ise $1/f$, $f$'nin regüler olduğu ve $0$ olmadığı, boş olmayan açık küme üzerinde regülerdir. Sonraki önermenin 3. maddesi gereğince $k(X)$'i afin bir açık küme üzerinde hesaplayabiliriz.

::: proposition prop:mrat-function-field (Fonksiyon cismini hesaplamak) {lean="none: Mathlib has no function field of a quasi-projective variety, so its identification with the field of fractions of k[X] has no statement there"}
1. $X$ afin ve indirgenemez ise $k(X)$, $k[X]$'in kesirler cismidir.
2. $X \subseteq \mathbb{P}^n$ indirgenemez ve projektif ise $k(X)$, $H \notin I(X)$ olmak üzere aynı dereceden formların $G/H$ oranlarının kümesidir; burada $GH' - G'H \in I(X)$ ise $G/H = G'/H'$'dür.
3. $X$ indirgenemez ve kuazi projektif, $U \subseteq X$ açık ve boş değil ise $k(U) = k(X)$ olur.
:::

::: proof
1. $X$ indirgenemez olduğundan $k[X]$ bir tamlık bölgesidir. $h \ne 0$ olan bir $g/h$ kesri, $D(h) \ne \emptyset$ üzerinde bir regüler fonksiyondur. @lem:mrat-continuous gereğince, bir rasyonel fonksiyon olarak yalnızca $g = 0$ ise $0$'dır. @def:mrat-regular gereğince her rasyonel fonksiyon, boş olmayan bir açık küme üzerinde bir $g/h$ oranıdır.
2. @def:mrat-regular gereğince her rasyonel fonksiyon, boş olmayan bir açık küme üzerinde böyle bir orandır. İki oran, ancak ve ancak $GH' - G'H$, $X$'in yoğun bir alt kümesi üzerinde sıfır ise yoğun bir küme üzerinde eşittir ve o zaman bu form $X$ üzerinde sıfırdır.
3. @def:mrat-rational-map gereğince bir rasyonel fonksiyon, onu boş olmayan daha küçük bir açık kümeye kısıtladığımızda değişmez. $U$'nun boş olmayan açık bir alt kümesi $X$'in de böyle bir alt kümesidir, dolayısıyla iki cisim de aynı sınıflardan oluşur.
:::

Demek ki $k(\mathbb{A}^n) = k(\mathbb{P}^n) = k(x_1, \dots, x_n)$ olur; $\mathbb{P}^n$ için $x_i$'nin yerinde $x_i/x_0$ vardır. Her durumda $k(X)$, $k$'nin sonlu üreteçli bir genişlemesidir. $\mathcal{O}_{X,p}$ yerel halkaları $k(X)$'in alt halkalarıdır: tanım bölgesi $p$'yi içeren fonksiyonları içerirler.

## Baskın dönüşümler ve cisim genişlemeleri

Rasyonel dönüşümlerin bileşkesi her zaman alınamaz, çünkü birincinin görüntüsü ikincinin tanım bölgesinin dışında kalabilir. Görüntüsü yoğun olan bir dönüşümde böyle bir sorun yoktur.

::: definition def:mrat-dominant (Baskın rasyonel dönüşüm) {lean="none: Mathlib has no rational maps of quasi-projective varieties, so dominant rational maps have no statement there"}
$\operatorname{dom} \varphi$'nin görüntüsü $Y$ içinde yoğun ise $\varphi : X \dashrightarrow Y$ rasyonel dönüşümüne **baskın rasyonel dönüşüm** (dominant rational map) denir.
:::

$X$ indirgenemez ve $\varphi$ baskın ise $Y$, indirgenemez bir kümenin kapanışı olarak indirgenemezdir. Bir $\psi : Y \dashrightarrow Z$ rasyonel dönüşümü için $\varphi$'nin görüntüsü $\operatorname{dom} \psi$ ile kesişir. Demek ki $\psi \circ \varphi$ bileşkesi, $X$'in boş olmayan bir açık alt kümesi üzerinde tanımlıdır. $\psi$ de baskınsa $\psi \circ \varphi$ de baskındır. Bunun nedeni, $\varphi$'nin görüntüsünün $\operatorname{dom} \psi$ açık kümesiyle yoğun bir alt kümede kesişmesi ve sürekli $\psi$ dönüşümünün bunu $Z$'nin yoğun bir alt kümesine götürmesidir. Özel olarak $Y$ üzerindeki bir $g$ rasyonel fonksiyonunun $k(X)$ içinde bir $\varphi^*g = g \circ \varphi$ geri çekmesi vardır. Bu, $k$-cebirlerinin bir $\varphi^* : k(Y) \to k(X)$ homomorfizmasını verir. $k(Y)$ bir cisim olduğundan bu homomorfizma birebirdir.

::: theorem thm:mrat-function-fields (Rasyonel dönüşümler ve fonksiyon cisimleri) {lean="none: Mathlib has no rational maps and no function fields of quasi-projective varieties, so the bijection with homomorphisms of fields has no statement there"}
$X$ ve $Y$ indirgenemez kuazi projektif varyeteler olsun. $\varphi \mapsto \varphi^*$ eşlemesi, $X \dashrightarrow Y$ baskın rasyonel dönüşümlerinden $k$-cebirlerinin $k(Y) \to k(X)$ homomorfizmalarına bir birebir eşlemedir. $(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$ eşitliğini sağlar.
:::

::: proof
Son formül $h \circ (\psi \circ \varphi) = (h \circ \psi) \circ \varphi$'dir. $Y$'nin yerine boş olmayan bir açık alt kümesini koyduğumuzda ne fonksiyon cisimleri ne de baskın rasyonel dönüşümler değişir. Demek ki $Y$'nin bir $\mathbb{A}^m$'nin kapalı bir alt kümesi olduğunu varsayabiliriz (@prop:mrat-affine-basis). $y_1, \dots, y_m \in k[Y]$ koordinatlar olsun.

*Birebir.* $\varphi$'nin tanım bölgesi üzerindeki koordinatları $\varphi^*y_1, \dots, \varphi^*y_m$ rasyonel fonksiyonlarıdır. Demek ki $\varphi^*$, $\varphi$'yi belirler.

*Örten.* $\alpha : k(Y) \to k(X)$, $k$-cebirlerinin bir homomorfizması olsun. Sonlu sayıdaki $\alpha(y_1), \dots, \alpha(y_m)$ rasyonel fonksiyonlarının her biri $X$'in boş olmayan bir açık alt kümesi üzerinde regülerdir. $U$ bu kümelerin kesişimi olsun. $X$ indirgenemez olduğundan $U$ boş değildir. $k[Y]$ cebiri $y_i$'lerle üretilir, dolayısıyla $\alpha$ onu $\mathcal{O}_X(U)$'ya gönderir. @prop:mrat-to-affine gereğince, $\varphi^*g = \alpha(g)$ eşitliğini bütün $g \in k[Y]$ için sağlayan bir $\varphi : U \to Y$ morfizması vardır.

$\varphi$'nin baskın olduğunu gösterelim. Bir $g \in k[Y]$ fonksiyonu $\varphi(U)$ üzerinde sıfır ise $\alpha(g) = \varphi^*g = 0$ olur. $k(Y)$ bir cisim olduğundan $\alpha$ homomorfizması birebirdir. Demek ki $g = 0$'dır. Bu nedenle $Y$ dışında hiçbir kapalı küme $\varphi(U)$'yu içermez. Son olarak $\varphi^*$ ile $\alpha$, $k[Y]$ üzerinde, o zaman kesirler üzerinde de çakışır.
:::

Örneğin $\mathbb{A}^1$'den kendisine giden $t \mapsto t^2$ dönüşümü baskındır ve geri çekmesi $k(t)$'yi $k(t^2)$'nin üzerine gönderir. Bu, $k(t)$'nin tamamı değildir, dolayısıyla dönüşümün rasyonel bir tersi yoktur.

@thm:avar-pullback teoremindeki gibi, oklar yön değiştirir (@fig:mrat-triangle). $k[Y] \to k[X]$ halka homomorfizmaları polinom dönüşümlerine, $k(Y) \to k(X)$ cisim homomorfizmaları ise baskın rasyonel dönüşümlere aittir.

::: figure fig:mrat-triangle {fig=g7-mrat-triangle width=0.8}
$X \dashrightarrow Y \dashrightarrow Z$ baskın rasyonel dönüşümleri ve fonksiyon cisimlerinin homomorfizmaları. Dönüşümler üstte, geri çekmeleri alttadır. Uzun oklar bileşkelerdir.
:::

## Birasyonel varyeteler

::: definition def:mrat-birational (Birasyonel denklik) {lean="none: Mathlib has no rational maps of quasi-projective varieties and no composition of them, so birational equivalences have no statement there"}
$X$ ve $Y$ indirgenemez kuazi projektif varyeteler olsun. Rasyonel dönüşümler olarak $\psi \circ \varphi = \mathrm{id}_X$ ve $\varphi \circ \psi = \mathrm{id}_Y$ olacak biçimde bir $\psi : Y \dashrightarrow X$ baskın rasyonel dönüşümü bulunan bir $\varphi : X \dashrightarrow Y$ baskın rasyonel dönüşümüne **birasyonel denklik** (birational equivalence) denir. Böyle bir dönüşüm varsa $X$ ile $Y$ *birasyoneldir*.
:::

::: corollary cor:mrat-birational (Birasyonel olmanın üç yolu) {lean="none: Mathlib has no rational maps and no function fields of quasi-projective varieties, so the three conditions have no statement there"}
İndirgenemez kuazi projektif $X$ ve $Y$ varyeteleri için aşağıdakiler denktir.

1. $X$ ile $Y$ birasyoneldir.
2. $k(X)$ ve $k(Y)$ cisimleri $k$-cebiri olarak izomorftur.
3. İzomorf olan, boş olmayan $U \subseteq X$ ve $V \subseteq Y$ açık kümeleri vardır.
:::

::: proof
@thm:mrat-function-fields gereğince 1 ile 2 denktir ve $k(U) = k(X)$ ile $k(V) = k(Y)$ olduğundan 3, 2'yi gerektirir (@prop:mrat-function-field). 1'i varsayın ve $\varphi : X_1 \to Y$ ile $\psi : Y_1 \to X$, tanım bölgeleri üzerindeki dönüşümler olsun. Şunları koyun:
$$ U = \{ p \in X_1 : \varphi(p) \in Y_1 \} , \qquad V = \{ q \in Y_1 : \psi(q) \in X_1 \} . $$
Bu kümeler açıktır ve boş değildir. $U$ üzerinde $\psi \circ \varphi$ morfizması yoğun bir küme üzerinde birim dönüşümle çakışır, dolayısıyla bütün $p \in U$ için $\psi(\varphi(p)) = p$ olur. O zaman $\psi(\varphi(p)) \in X_1$, dolayısıyla $\varphi(p) \in V$ olur. Bu nedenle $\varphi(U) \subseteq V$ ve aynı biçimde $\psi(V) \subseteq U$ ve $\varphi \circ \psi = \mathrm{id}_V$ olur. Demek ki $\varphi : U \to V$ bir izomorfizmadır.
:::

::: pitfall pit:mrat-open-sets (Birasyonel olmak, izomorf olmak değildir)
Birasyonel varyetelerin noktaları farklı ve topolojileri farklı olabilir. Örneğin $\mathbb{A}^2$ ile $\mathbb{P}^2$ birasyoneldir, $\mathbb{A}^1$ ile sivri noktalı kübik de öyledir. Bir birasyonel denklik, sonraki kısımdaki gibi, bütün bir eğriyi tek bir noktaya da gönderebilir.
:::

::: check chk:mrat-rational
1. $\mathbb{A}^2$ üzerindeki $x/y$ rasyonel fonksiyonunun tanım bölgesi nedir? $[x : y] : \mathbb{A}^2 \dashrightarrow \mathbb{P}^1$'in tanım bölgesi nedir?
2. $x \mapsto t + 1/t$ olan $k(x) \to k(t)$ homomorfizmasına hangi $\mathbb{A}^1 \dashrightarrow \mathbb{A}^1$ baskın rasyonel dönüşümü aittir?
3. $\mathbb{A}^1 \to \mathbb{A}^2$, $t \mapsto (t, 0)$ içerme dönüşümü bir rasyonel dönüşümdür. $x/y$ fonksiyonunun bu dönüşüm altında neden geri çekmesi yoktur?
:::
