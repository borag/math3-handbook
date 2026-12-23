---
title: "Üstel dönüşümün türevi"
source: content/G12-lie-groups/02-exponential-map/03-gexp-derivative.md
source_hash: "1df36bff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Matrislerden oluşan bir eğri için zincir kuralı $\frac{d}{dt} e^{X(t)} = e^{X(t)} X'(t)$ olduğunu düşündürür. Bu genel olarak yanlıştır, çünkü $X(t)$ ile $X'(t)$'nin değişmeli olması gerekmez. Doğru formül $X$ ile $X'$'nün parantezlerini içerir.

## Sol hız

$G$ içindeki bir eğrinin $g'(t)$ hızı $g(t)$'deki teğet uzayındadır. Onu bir sol ötelemeyle $e$'ye geri taşırız. $g$'nin [sol hız]{.idx}ı, $\mathfrak{g}$ içindeki $g^{-1} g' = d(L_{g(t)^{-1}}) \, g'(t)$ eğrisidir. Bir matris grubu için bu, $g(t)^{-1}$ ve $g'(t)$ matrislerinin çarpımıdır.

::: lemma lem:gexp-left-velocity (Sol hız için kurallar) {lean="none: the statement uses the left velocity of a curve in a Lie group, which this library has not defined yet"}
$g$ ve $h$, $G$ içinde aynı aralıkta tanımlı pürüzsüz eğriler olsun.

1. $gh$'nin sol hızı $\operatorname{Ad}(h^{-1})(g^{-1} g') + h^{-1} h'$'dür.
2. $g^{-1}$'in sol hızı $-\operatorname{Ad}(g)(g^{-1} g')$'dür.
3. $g$ ve $h$'nin sol hızları aynı ise ve bir $t_0$ için $g(t_0) = h(t_0)$ ise $g = h$'dir.
:::

::: proof
1. Çarpmanın türevi $(gh)' = d(R_h) g' + d(L_g) h'$ verir. $d(L_{(gh)^{-1}}) = d(L_{h^{-1}}) \, d(L_{g^{-1}})$'i uygulayın. İkinci terim $h^{-1} h'$ olur. Sol ve sağ ötelemeler birbiriyle değişmelidir, dolayısıyla birinci terim $d(L_{h^{-1}}) \, d(R_h) (g^{-1} g')$ olur. Bu, $\operatorname{Ad}(h^{-1})(g^{-1} g')$'dür.
2. $g g^{-1}$ eğrisi sabittir. 1. madde gereğince, $u$, $g^{-1}$'in sol hızı olmak üzere $0 = \operatorname{Ad}(g)(g^{-1} g') + u$'dur.
3. 1\. ve 2. maddeler gereğince $g h^{-1}$'in sol hızı $\operatorname{Ad}(h)(g^{-1} g') - \operatorname{Ad}(h)(h^{-1} h') = 0$'dır. Demek ki $g h^{-1}$ sabittir. $t_0$'daki değeri $e$'dir.
:::

## Formül

$\beta$ şu kuvvet serisi olsun:
$$ \beta(z) = \frac{1 - e^{-z}}{z} = \sum_{k \ge 0} \frac{(-1)^k z^k}{(k + 1)!} = 1 - \frac{z}{2} + \frac{z^2}{6} - \frac{z^3}{24} + \cdots . $$ {#eq:gexp-beta}
Bu seri bütün $z \in \mathbb{C}$ için yakınsar ve $\beta(0) = 1$'dir. Bir $A \colon \mathfrak{g} \to \mathfrak{g}$ doğrusal dönüşümü için serinin $A$'daki toplamını $\beta(A)$ ile gösteririz. $(1 - e^{-A})/A$ oranı onun bir adıdır ve $A$'nın tersinir olması gerekmez.

::: theorem thm:gexp-derivative (Üstel dönüşümün türevi) {lean="none: Mathlib has no exponential map of a Lie group"}
$X(t)$, $\mathfrak{g}$ içinde pürüzsüz bir eğri olsun. $\exp X(t)$'nin sol hızı şudur:
$$ \beta(\operatorname{ad} X) \, X' = X' - \tfrac{1}{2} [X, X'] + \tfrac{1}{6} [X, [X, X']] - \cdots . $$ {#eq:gexp-derivative}
Demek ki $X \in \mathfrak{g}$'deki **üstel dönüşümün türevi** (derivative of the exponential map) $d\exp_X = d(L_{\exp X}) \circ \beta(\operatorname{ad} X)$'tir.
:::

::: proof
$Z \in \mathfrak{g}$ için $\Lambda(Z) = d(L_{\exp(-Z)}) \circ d\exp_Z$ olsun; bu, $\mathfrak{g}$'den $\mathfrak{g}$'ye bir doğrusal dönüşümdür. $Z$'ye sürekli biçimde bağlıdır ve @prop:lgp-exp-local gereğince $\Lambda(0) = 1$'dir. $\exp Z(t)$'nin sol hızı $\Lambda(Z) Z'$'dür. $\Lambda(X) = \beta(\operatorname{ad} X)$ olduğunu göstermeliyiz.

$t$'yi ve bir $m \ge 1$ tam sayısını sabit tutun ve $h = \exp(X/m)$ olsun. Bunun sol hızı $u = \Lambda(X/m) X'/m$'dir. Şimdi $\exp X = h^m$'dir. @lem:gexp-left-velocity lemmasının 1. maddesi $m - 1$ kez kullanıldığında $h^m$'nin sol hızını verir:
$$ \Lambda(X) X' = \sum_{i = 0}^{m - 1} \operatorname{Ad}(h^{-i}) u = \frac{1}{m} \sum_{i = 0}^{m - 1} e^{-(i/m) \operatorname{ad} X} \, \Lambda(X/m) X' , $$
çünkü @eq:gexp-ad gereğince $\operatorname{Ad}(h^{-i}) = e^{-(i/m) \operatorname{ad} X}$'tir. $m \to \infty$ olsun. O zaman $\Lambda(X/m) X' \to X'$'dür ve toplam, terimleri sınırlı olan bir Riemann toplamıdır. Demek ki
$$ \Lambda(X) X' = \int_0^1 e^{-s \operatorname{ad} X} X' \, ds = \sum_{k \ge 0} \frac{(-1)^k}{(k + 1)!} (\operatorname{ad} X)^k X' = \beta(\operatorname{ad} X) X' . $$
:::

$X$'teki bir değişim $h^m$'nin $m$ çarpanının her birine etki eder, onun sağındaki çarpanlar onu eşler ve integral bu eşleniklerin ortalamasıdır. Hızı $e$'ye bir sağ ötelemeyle geri taşırsak @eq:gexp-derivative içindeki ifadeye $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$'i uygulamamız gerekir. Sonuç şudur:
$$ \frac{e^{\operatorname{ad} X} - 1}{\operatorname{ad} X} \, X' = X' + \tfrac{1}{2} [X, X'] + \tfrac{1}{6} [X, [X, X']] + \cdots . $$ {#eq:gexp-right-derivative}

::: pitfall pit:gexp-chain-rule (Üstel dönüşüm için zincir kuralı)
$[X(t), X'(t)] = 0$ ise, örneğin $X(t) = tA$ için, $\frac{d}{dt} e^{X(t)} = e^{X(t)} X'(t)$ formülü geçerlidir. Genel olarak bir düzeltme vardır (@fig:gexp-derivative) ve işareti, hızın hangi yana taşındığına bağlıdır.
:::

::: figure fig:gexp-derivative {fig=g12-gexp-derivative width=1.0}
$x \mapsto ax + b$ dönüşümlerinin Lie cebirinde bir eğri (solda) ve $\exp$ altındaki görüntüsü (sağda). $x$ ve $a$ koordinatları yukarıyı gösterir. İşaretli noktada, sağdaki düz ok $\exp X(t)$'nin hızıdır. Kesikli ok, yanlış zincir kuralının vereceği $d(L_{\exp X}) X'$'dür.
:::

## Üstel dönüşümün yerel difeomorfizma olmadığı yerler

::: corollary cor:gexp-regular (Üstel dönüşümün regüler noktaları) {lean="none: Mathlib has no exponential map of a Lie group"}
$X \in \mathfrak{g}$ olsun. $\exp$ dönüşümü, ancak ve ancak $\operatorname{ad} X$'in $\mathfrak{g} \otimes \mathbb{C}$ üzerindeki hiçbir özdeğeri, $k \ne 0$ bir tam sayı olmak üzere $2\pi i k$ değilse $X$'te yerel difeomorfizmadır.
:::

::: proof
Teorem ve ters fonksiyon teoremi (@thm:tgt-inverse-function) gereğince $\exp$, ancak ve ancak $\beta(\operatorname{ad} X)$ tersinir ise $X$'te yerel difeomorfizmadır. $\mathbb{C}$ üzerinde, $\operatorname{ad} X$'in üst üçgen olduğu ve $\lambda_1, \dots, \lambda_n$ özdeğerlerinin köşegende bulunduğu bir taban vardır. O zaman $\beta(\operatorname{ad} X)$ üst üçgendir ve köşegeni $\beta(\lambda_1), \dots, \beta(\lambda_n)$'dir. Burada $\beta(0) = 1$'dir ve $\lambda \ne 0$ için, ancak ve ancak $e^{-\lambda} = 1$ ise $\beta(\lambda) = 0$'dır.
:::

::: example ex:gexp-axb ($ax + b$ dönüşümleri)
$G$, $a > 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubu olsun ve $\mathfrak{g} = T_{(1, 0)} G$'nin $x \, \partial/\partial a + y \, \partial/\partial b$ elemanı için $(x, y)$ yazın. @eq:lgp-affine gereğince $(x, y)$'nin $(a(t), b(t))$ tek parametreli alt grubu $a' = ax$ ve $b' = ay$ denklemlerini çözer. Demek ki $a = e^{tx}$ ve
$$ \exp(x, y) = \Big( e^x, \; y \, \frac{e^x - 1}{x} \Big) , $$ {#eq:gexp-axb}
burada oran $x = 0$'da $1$'dir. Parantez $[(x, y), (x', y')] = (0, xy' - yx')$'dür (@ex:gliea-ad-affine), dolayısıyla $\operatorname{ad}(x, y)$'nin özdeğerleri $0$ ve $x$'tir. Bunlar gerçektir, dolayısıyla $\exp$ her yerde yerel difeomorfizmadır.
:::

::: example ex:gexp-su2 ($\mathfrak{su}(2)$ içinde küreler)
$\mathfrak{su}(2)$'nin, parantezleri @eq:lgp-so3-brackets ile verilen $X_1, X_2, X_3$ tabanını alın ve $\theta = |\mathbf{a}| > 0$ olmak üzere $X = \sum a_i X_i$ olsun. O zaman $\operatorname{ad} X$, özdeğerleri $0$ ve $\pm i\theta$ olan $\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$ dönüşümüdür. Demek ki $\exp$'in yerel difeomorfizma olmadığı noktalar tam olarak $k = 1, 2, \dots$ için $\theta = 2\pi k$ kürelerinin noktalarıdır. Matris $X^2 = -\frac{\theta^2}{4} I$ eşitliğini sağlar ve $e^X$'in serisi şunu verir:
$$ \exp X = \cos\tfrac{\theta}{2} \, I + \tfrac{2}{\theta} \sin\tfrac{\theta}{2} \, X . $$ {#eq:gexp-su2}
$\theta = 2\pi$ küresinin tümü $-I$ noktasına gider (@fig:gexp-singular). Küre boyunca vektörler $d\exp_X$'in çekirdeğindedir. $X$'ten geçen yarıçap, hızı $0$'dan farklı olan bir tek parametreli alt grubun parçasıdır. Demek ki $d\exp_X$'in rankı orada $1$'dir. Açık $\theta < 2\pi$ yuvarı üzerinde dönüşüm, $SU(2) \setminus \{-I\}$ üzerine birebir örtendir. $g = \exp X$'in izi $\theta$'yı verir. $g - \cos\tfrac{\theta}{2} \, I$ matrisi, izi $0$ olan çarpık Hermitsel bir matristir ve @eq:gexp-su2 gereğince $X$'i verir. Dönüşüm yuvarın her noktasında yerel difeomorfizma olduğundan bir difeomorfizmadır.
:::

::: figure fig:gexp-singular {fig=g12-gexp-singular width=1.0}
(a) $\mathfrak{su}(2)$'nin $0$'dan geçen bir kesiti ve üzerlerinde $\exp$'in rankının $1$ olduğu, yarıçapları $2\pi$ ve $4\pi$ olan küreler. (b) $\exp X$'in, $0$'dan çıkan bir ışın üzerindeki izi. Birinci küre $-I$'ya, ikincisi $I$'ya gider.
:::

$SO(3)$ grubunun Lie cebiri aynıdır, dolayısıyla üstel dönüşümünün kötü küreleri de aynıdır. Orada $\theta = 2\pi$ küresi $I$'ya gider. $\hat{\mathbf{a}}$ ile $-\hat{\mathbf{a}}$'nın görüntüsü aynı olduğu hâlde, $\theta = \pi$ küresi üzerinde $\exp \colon \mathfrak{so}(3) \to SO(3)$ dönüşümü yerel difeomorfizmadır.

::: check chk:gexp-derivative
1. $[X_0, Y] = 0$ olmak üzere $X(t) = X_0 + tY$ olsun. $\exp X(t)$'nin sol hızı nedir?
2. $\mathfrak{sl}(2, \mathbb{R})$ içindeki $H = \operatorname{diag}(1, -1)$ için $\operatorname{ad} H$'nin özdeğerlerini bulun. $\exp$, $\pi(E - F)$'de yerel difeomorfizma mıdır?
3. Hangi $\theta > 0$ için $\mathfrak{su}(2)$ içindeki $\theta$ yarıçaplı kürenin görüntüsü tek bir noktadır?
:::
