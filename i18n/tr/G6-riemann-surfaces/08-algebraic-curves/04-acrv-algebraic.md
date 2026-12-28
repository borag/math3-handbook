---
title: "Görüntü cebirseldir"
source: content/G6-riemann-surfaces/08-algebraic-curves/04-acrv-algebraic.md
source_hash: "36d14f96"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir gömme, $\mathbb{P}^n$'nin kompakt bir $\varphi_D(X)$ alt kümesini verir. Şimdi bunun, polinomların ortak sıfırlarının kümesi olduğunu gösteriyoruz. Önce $\mathbb{P}^n$'de bir eğrinin ne olduğunu söylüyoruz.

## Pürüzsüz projektif eğriler

$X_0, \dots, X_n$ değişkenli homojen bir $G$ polinomunun $\mathbb{P}^n$'de iyi tanımlı bir sıfır kümesi vardır. Bir $q$ noktasındaki $\nabla G = (\partial G/\partial X_0, \dots, \partial G/\partial X_n)$ gradyanı, $q$'nun koordinatlarının seçimiyle, sıfırdan farklı bir çarpan farkıyla belirlenir.

::: definition def:acrv-projective-curve (Pürüzsüz projektif cebirsel eğri)
$n \geq 1$ olsun. $\mathbb{P}^n$'de bir **pürüzsüz projektif cebirsel eğri** (smooth projective algebraic curve), birden fazla noktası olan ve şu koşulları sağlayan bağlantılı bir $C \subseteq \mathbb{P}^n$ alt kümesidir:

1. $C$, boş olabilen bir homojen polinomlar kümesinin ortak sıfırlarının kümesidir;
2. her $q \in C$ için, $C$ üzerinde sıfır olan ve $q$'daki gradyanları doğrusal bağımsız olan $n - 1$ homojen polinom vardır.
:::

::: lean def:acrv-projective-curve
:::

$n = 1$ için ikinci koşul boştur ve $C = \mathbb{P}^1$ biricik durumdur. @def:rsurf-projective-curve içindeki bir pürüzsüz projektif düzlem eğrisi, @prop:brc-plane-curve-genus gereğince bağlantılı olduğundan, $n = 2$ için bir örnektir.

::: lemma lem:acrv-curve-surface (Pürüzsüz bir eğri bir yüzeydir) {lean="none: the proof needs charts on a smooth projective curve by the implicit function theorem, and Mathlib has no complex manifold structure on projective space"}
Pürüzsüz bir $C$ projektif cebirsel eğrisi, üzerinde her noktanın yakınında koordinatların bir $X_j/X_k$ oranının bir harita olduğu kompakt bir Riemann yüzeyidir. $C \to \mathbb{P}^n$ içermesi bir gömmedir.
:::

::: proof
$q \in C$ olsun ve $X_k(q) \neq 0$ olan bir $k$ seçin. $j \neq k$ olan $x_j = X_j/X_k$ afin koordinatlarını kullanıyoruz. $G_1, \dots, G_{n - 1}$, 2. koşuldaki gibi olsun. @eq:rsurf-euler ile verilen Euler formülü gereğince her $\nabla G_i(q)$, $(X_0(q), \dots, X_n(q))$ koordinat vektörüne ortogonaldir, yani $q$'da $\sum_j X_j \, \partial G_i/\partial X_j = 0$'dır. Demek ki $X_k$'ye göre türevler, bütün $i$'ler için aynı katsayılarla, ötekilerin bileşimleridir. Buradan, $G_1, \dots, G_{n - 1}$'in $n$ afin koordinata göre Jacobi matrisinin $q$'daki rankının $n - 1$ olduğu çıkar.

@thm:rsurf-affine-curve teoreminin ispatındaki gibi kullanılan @thm:implicit-function gereğince, $G_1, \dots, G_{n - 1}$'in $q$ yakınındaki ortak sıfırları, bir diskin bir $\psi$ holomorf dönüşümü altındaki $Z$ görüntüsüdür. $x_j$ koordinatlarından biri diskin parametresidir. $q$ yakınında $C \subseteq Z$'dir ve $C$, 1. koşulun $H$ polinomları için $H \circ \psi$ fonksiyonlarının $0$ olduğu $\psi(t)$ noktalarından oluşur. Bu holomorf fonksiyonlardan biri $q$'nun parametresinin yakınında $0$ fonksiyonu değilse $q$, $C$'nin yalıtılmış bir noktasıdır. $C$ bağlantılı olduğundan ve birden fazla noktası bulunduğundan bu olanaksızdır. Demek ki $q$ yakınında $C = Z$'dir ve $x_j$ bir haritadır. Koordinatların her oranı $Z$ üzerinde parametrenin holomorf bir fonksiyonu olduğundan harita geçişleri holomorftur. $\mathbb{P}^n$'nin kapalı bir alt kümesi olarak $C$ kompakttır, Hausdorff'tur ve sayılabilir bir tabanı vardır. Koordinatlardan biri bir haritadır, dolayısıyla içerme bir daldırmadır.
:::

## Bir doğruya izdüşüm

$\varphi \colon X \to \mathbb{P}^n$ holomorf olsun ve sabit olmasın, $C = \varphi(X)$ olsun ve $L_0, L_1$, $X_j$'lerin iki doğrusal formu olsun. $L_0$, $C$'nin tamamı üzerinde sıfır değilse $L_1/L_0$ oranı $X$ üzerinde bir $f = (L_1/L_0) \circ \varphi$ meromorf fonksiyonu verir. Bu, $C$'nin $L_0 = L_1 = 0$ alt uzayından $\mathbb{P}^1$'e izdüşümüdür. $C$ bu alt uzayla karşılaşmıyorsa izdüşüm, derecesi mümkün olanın en iyisi olan bir denklemi sağlar.

::: lemma lem:acrv-projection (Bir izdüşümün denklemi) {lean="none: the proof uses the degree of a holomorphic map and the symmetric functions of a fibre, which Mathlib does not have"}
$\varphi$, $C$, $L_0$, $L_1$ yukarıdaki gibi olsun ve $L_0$'ın $C$'nin tamamı üzerinde $0$ olmadığını, $L_0$ ile $L_1$'in $C$ üzerinde ortak sıfırının bulunmadığını varsayın. O zaman $f$ sabit değildir. $d$ onun derecesi olsun. Her $M$ doğrusal formu için, $c_j$'ler iki değişkenli ve $j$. dereceden homojen olmak üzere, $C$ üzerinde sıfır olan homojen bir
$$ G = M^d + c_1(L_0, L_1) \, M^{d - 1} + \dots + c_d(L_0, L_1) , $$ {#eq:acrv-projection}
polinomu vardır. Bir $q \in \mathbb{P}^n$ noktası için $L_0(q) \neq 0$ ise ve $p_1, \dots, p_d$, $t = (L_1/L_0)(q)$'nun üzerindeki $f^{-1}(t)$ lifinin, katlılıklarıyla tekrarlanan noktalarıysa
$$ \frac{G}{L_0^d}(q) = \prod_{i = 1}^d \Big( \frac{M}{L_0}(q) - \frac{M}{L_0}(\varphi(p_i)) \Big) . $$ {#eq:acrv-projection-product}
:::

::: proof
$f$'nin bir $c$ sabiti olduğunu varsayın. O zaman $C$ üzerinde $L_1 = c L_0$'dır, dolayısıyla $L_0$'ın $C$ üzerinde sıfırı yoktur. O hâlde bütün $(X_j/L_0) \circ \varphi$ fonksiyonları $X$ üzerinde holomorftur, dolayısıyla sabittir ve $\varphi$ sabittir. Bu dışarıda bırakılmıştır.

$h = (M/L_0) \circ \varphi$ olsun. $h$'nin bir $p$ kutbu, $L_0$'ın $C$ üzerindeki bir sıfırıdır. Orada $L_1 \neq 0$'dır, dolayısıyla $p$, $f$'nin bir kutbudur ve $h/f = (M/L_1) \circ \varphi$, $f$'nin her kutbunun yakınında sınırlıdır. @lem:acrv-symmetric lemmasının 2. maddesi gereğince $h$'nin $f$'nin lifleri üzerindeki değerlerinin simetrik fonksiyonları, $t$'nin, dereceleri en çok $j$ olan polinomlarıdır. $j$. olanı $(-1)^j$ ile çarpın ve ona $\tilde{c}_j(t)$ deyin. O zaman $c_j(L_0, L_1) = L_0^j \, \tilde{c}_j(L_1/L_0)$, $j$. dereceden homojen bir polinomdur. Sonlu bir küme dışındaki $t$ için @eq:acrv-projection-product, $\tilde{c}_j$'lerin tanımıdır. $t$, geriye kalan $t_0 \in \mathbb{C}$ noktalarından birine yaklaşırken, @thm:rsurf-local-normal-form gereğince, $t$'nin üzerindeki lifin noktaları $t_0$'ın üzerindekilere, katlılıklarıyla, yaklaşır. İki taraf da süreklidir, dolayısıyla @eq:acrv-projection-product her $t \in \mathbb{C}$ için geçerlidir. Bu, $L_0(q) \neq 0$ olan $q \in C$ noktalarında $G = 0$ olduğunu gösterir, çünkü o zaman bir $i$ için $q = \varphi(p_i)$'dir. $C$'nin öteki noktaları $L_0$'ın sıfırlarının sonlu sayıdaki görüntüsüdür ve $G$ orada süreklilik gereği sıfırdır.
:::

Bir $\varphi(p_i)$'nin izdüşümü $q$'nunkiyle aynı ve $M/L_0$ değeri de aynı olduğunda çarpım $0$'dır. Bir sonraki ispat $M$'yi bu olmayacak biçimde seçer (@fig:acrv-projection).

::: figure fig:acrv-projection {fig=g6-acrv-projection width=0.95}
Bir izdüşüm tekil noktalar yaratabilir. (a) $|s| \leq 1.35$ için $(s, s^2, s^3)$ burulmuş kübiği ve iki $s = \pm 1$ noktasından geçen kesikli doğru. Gri eğri, onun alt düzleme izdüşümüdür. (b) Bu doğrunun yönü boyunca izdüşüm. İki noktanın görüntüsü aynıdır ve $x = s^2 - 1$, $y = s^3 - s$ olan $y^2 = x^3 + x^2$ görüntüsünün orada iki dalı vardır.
:::

## Teorem

::: theorem thm:acrv-algebraic (Kompakt Riemann yüzeyleri cebirsel eğrilerdir) {lean="none: the proof uses embeddings into projective space by very ample divisors, which rest on the Riemann-Roch theorem that Mathlib does not have"}
$X$ kompakt bir Riemann yüzeyi olsun.

1. Sabit olmayan her $\varphi \colon X \to \mathbb{P}^n$ holomorf dönüşümü için $\varphi(X)$, üzerinde sıfır olan homojen polinomların ortak sıfırlarının kümesidir.
2. $\varphi$ bir gömmeyse $C = \varphi(X)$ pürüzsüz bir projektif cebirsel eğridir ve $\varphi \colon X \to C$ biholomorftur.
3. $X$'in cinsi $g$ ise $X$, $\mathbb{P}^{g + 1}$'deki pürüzsüz bir projektif cebirsel eğriye biholomorftur.
:::

::: proof
*Madde 1.* $C = \varphi(X)$ ve $q \notin C$ olsun. $C$ üzerinde sıfır olan ve $q$'da sıfır olmayan homojen bir $G$ polinomuna ihtiyacımız var. Üç doğrusal form seçiyoruz. Aşağıdaki her koşul, doğrusal formların uzayı üzerindeki, sonlu sayıda sıfırdan farklı doğrusal formun sıfırlarını dışarıda bırakır, dolayısıyla sağlanabilir.

- $L_0(q) \neq 0$ olan ve $C$'nin bir noktasında $L_0 \neq 0$ olan bir $L_0$ seçin. O zaman $L_0$'ın $C$ üzerinde sonlu sayıda sıfırı vardır.
- Bu sıfırların hiçbirinde $0$ olmayan bir $L_1$ seçin. Bu, @lem:acrv-projection içindeki gibi $f$, $d$ ve $t = (L_1/L_0)(q)$'yu ve $t$'nin üzerindeki $p_1, \dots, p_d$ lifini verir.
- $\varphi(p_i)$ noktaları $q$'dan farklıdır. Her $i$ için $(M/L_0)(\varphi(p_i)) \neq (M/L_0)(q)$ olan bir $M$ seçin.

Bu $M$ için @eq:acrv-projection-product eşitliğinin sağ tarafı $0$ değildir. Demek ki $G(q) \neq 0$'dır.

*Madde 2.* $X$'in bir görüntüsü olarak $C$ bağlantılıdır ve birden fazla noktası vardır. @def:acrv-projective-curve tanımının 1. koşulu 1. maddedir. $q = \varphi(p)$ olsun. $L_0(q) \neq 0$ olan bir $L_0$ seçin. $\varphi$ bir daldırma olduğundan bir $(X_j/L_0) \circ \varphi$ fonksiyonunun $p$'deki türevi sıfırdan farklıdır. Demek ki, $C$ üzerinde $L_0$ ile ortak sıfırı olmayan ve $f$'nin $p$'deki türevi sıfırdan farklı olacak bir $L_1$ seçebiliriz. $f$'nin $f(p)$ üzerindeki lifi, katlılığı $1$ olan $p_1 = p$ ile $p$'den farklı $p_2, \dots, p_d$ noktalarıdır. $\varphi$ birebir olduğundan $i \geq 2$ için $\varphi(p_i) \neq q$'dur. $M$, şunu sağlayan bir doğrusal form olsun:
$$ (M/L_0)(\varphi(p_i)) \neq (M/L_0)(q) , \qquad i = 2, \dots, d . $$ {#eq:acrv-good-form}
@eq:acrv-projection içinde $G$'nin, $L_0, L_1, M$'nin bir polinomu olarak türevini alıyoruz. @eq:acrv-projection-product gereğince $q$'da $M$'ye göre türev, $\prod_i (T - (M/L_0)(\varphi(p_i)))$'nin $T = (M/L_0)(q)$'daki türevinin $L_0(q)^{d - 1}$ katıdır. Bu basit bir köktür, dolayısıyla türev bir $e \neq 0$ sayısıdır. Zincir kuralı gereğince $\nabla G(q)$, $e \nabla M$ artı $\nabla L_0$ ve $\nabla L_1$'in bir bileşimidir.

$f$ sabit olmadığından $L_0, L_1$ formları bağımsızdır. @eq:acrv-good-form koşulunu sağlayan $M$ formları, sonlu sayıda öz alt uzayın dışında olanlardır. Demek ki $M_1, \dots, M_{n - 1}$'i birbiri ardına, her biri @eq:acrv-good-form koşulunu sağlayacak ve $L_0, L_1$ ile kendinden önceki formların gerdiği uzayın dışında olacak biçimde seçebiliriz. Bunlara ait $n - 1$ polinomun $q$'daki gradyanları bağımsızdır. Bu, 2. koşuldur.

@lem:acrv-curve-surface gereğince $C$, haritaları koordinatların oranları olan bir Riemann yüzeyidir, dolayısıyla $\varphi \colon X \to C$ holomorftur. Birebir ve örtendir, dolayısıyla @thm:rsurf-local-normal-form gereğince biholomorftur.

*Madde 3.* Bu, @thm:acrv-very-ample teoreminin verdiği $\mathbb{P}^{g + 1}$'e gömme için 2. maddedir.
:::

İspat, afin bir sıfır kümesinin kapanışını hiç almaz. $C$ bir hiperdüzlemde bulunduğunda da geçerlidir. $n = 1$ için 2. maddede seçilecek bir şey yoktur.

::: corollary cor:acrv-rational-functions (Eğri üzerindeki fonksiyonlar) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve, which Mathlib does not have"}
$X$, $\mathbb{P}^n$'ye $C$ olarak gömülmüş olsun. $C$ üzerindeki her meromorf fonksiyon, $S$, $C$'nin tamamı üzerinde $0$ olmamak üzere, aynı dereceden iki homojen polinomun bir $R/S$ oranının kısıtlamasıdır.
:::

::: proof
$L_0$, $L_1$, $f$ ve $d$, bir nokta için 2. maddenin ispatındaki gibi olsun. $f$'nin, $\mathbb{C}$'nin bir noktasının üzerinde, $d$ farklı noktası olan bir lifini seçin. Bu noktaların $\mathbb{P}^n$'deki görüntüleri farklıdır, dolayısıyla $w = (M/L_0) \circ \varphi$'nin orada $d$ farklı değer aldığı bir $M$ doğrusal formu vardır. @thm:acrv-primitive gereğince her meromorf fonksiyon $L_1/L_0$ ve $M/L_0$'ın rasyonel bir ifadesidir. Paydaları $L_0$'ın bir kuvvetiyle yok edin.
:::

$n = 2$ için denklem açık olarak yazılabilir.

::: lemma lem:acrv-plane-image (Düzleme gömmeler) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve and the equation of a projection, which Mathlib does not have"}
$\varphi \colon X \to \mathbb{P}^2$, kompakt bir Riemann yüzeyinin bir gömmesi olsun ve $L_0, L_1$ ile $d$, @lem:acrv-projection lemmasındaki gibi olsun. O zaman $\varphi(X)$, derecesi $d$ olan pürüzsüz bir projektif düzlem eğrisidir.
:::

::: proof
$M$, $L_0, L_1$'den bağımsız bir doğrusal form ve $G$, @eq:acrv-projection ile verilen, derecesi $d$ olan polinom olsun.

*$G$'nin sıfır kümesi $C$'dir.* $G(q) = 0$ olsun. $L_0(q) \neq 0$ ise @eq:acrv-projection-product gereğince bir $\varphi(p_i)$'nin $L_1/L_0$ ve $M/L_0$ değerleri $q$'nunkilerle aynıdır, dolayısıyla $q = \varphi(p_i)$'dir. $L_1(q) \neq 0$ ise $L_0$ ile $L_1$'in rollerini değiştirin. Bu, aynı $G$'yi verir: $L_1^d$'ye bölünen iki polinom da, $L_0$ ve $L_1$'in ikisinin de $0$ olmadığı yerde, $(M/L_1)(q) - (M/L_1)(\varphi(p_i))$'lerin lif üzerinden çarpımıdır. $L_0(q) = L_1(q) = 0$ ise $M(q) \neq 0$ ve $G(q) = M(q)^d \neq 0$'dır.

*İki seçim aynı eğriyi ve aynı polinomu verir.* $P(x, y)$, $L_0 = 1$, $L_1 = x$, $M = y$ ile $G$ olsun. $f$'nin $d$ farklı noktası olan bir lifi üzerinde $w = (M/L_0) \circ \varphi$ fonksiyonunun $d$ farklı değeri vardır, çünkü $L_1/L_0$ ve $M/L_0$ bir noktayı belirler. @thm:acrv-primitive teoreminin $f$ ve $w$ için verdiği polinomun $y$'ye göre derecesi $d$'dir ve bu polinom $P$'yi böler; $P$'nin baş terimi ise $y^d$'dir. Demek ki $P$, bir sabit farkıyla, bu polinomdur. $G'$, başka bir $L_0', L_1', M'$ seçimine ait olsun. $G'$'nin derecesi, $L_0'$'ın $C$ üzerindeki sıfırlarının, katlılıklarıyla, sayısıdır. Bu, $L_0'/L_0$'ın böleninin derecesi artı $L_0$ için olan aynı sayıdır, dolayısıyla $d$'dir. $G'$ polinomu $C$ üzerinde sıfırdır, dolayısıyla $L_0 = 1$ ile $P$'nin, derecesi en çok $d$ olan bir katıdır. Demek ki $G'$, $G$'nin sabit bir katıdır.

*Gradyan.* $q = \varphi(p)$ olsun. @thm:acrv-algebraic teoreminin 2. maddesindeki gibi, $f'$'nin $p$'deki türevinin sıfırdan farklı olduğu bir $L_0', L_1'$ seçimi vardır. Bunlardan bağımsız olan herhangi bir $M'$, @eq:acrv-good-form koşulunu sağlar, çünkü lifin öteki noktalarının $L_1'/L_0'$ değeri aynıdır ve bu noktalar $q$'dan farklıdır. Demek ki $\nabla G'(q) \neq 0$ ve $\nabla G(q) \neq 0$'dır.
:::

## İki genel teorem

@thm:acrv-algebraic, herhangi bir boyuttaki karmaşık uzaylar hakkındaki iki teoremin bir özel durumudur. Bunları ispatsız ifade ediyoruz ve bu bölümdeki hiçbir ispat bunları kullanmaz. Chow teoremi, $\mathbb{P}^n$'nin, yerel olarak holomorf fonksiyonların sıfır kümesi olan her kapalı alt kümesinin, homojen polinomların sıfır kümesi olduğunu söyler [@chow1949]. Makalenin başlığından dolayı GAGA adı verilen Serre teoremi, bir projektif varyete üzerindeki koherent demetleri, onun üzerindeki koherent analitik demetlerle karşılaştırır. İki kuram uyuşur [@serre1956].

::: check chk:acrv-algebraic
1. $X = \mathbb{P}^1$ ve $\varphi = (1 : z : z^2)$ için $L_0 = X_0$, $L_1 = X_2$ ve $M = X_1$ alın. $d$'yi ve $G$ polinomunu bulun.
2. Bu örnekte $L_0 = X_0$, $L_1 = X_1$ seçimi neden kullanılamaz?
3. $(1 : z : z^2 : z^3)$ burulmuş kübiği üzerinde sıfır olan ve $(1 : 0 : 0 : 0)$'daki gradyanları bağımsız olan iki homojen polinom bulun.
:::
