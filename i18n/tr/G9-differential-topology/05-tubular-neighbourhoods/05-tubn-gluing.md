---
title: Yakalar ve yapıştırma
source: content/G9-differential-topology/05-tubular-neighbourhoods/05-tubn-gluing.md
source_hash: "71b87bcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki kumaş parçası kenarları boyunca birbirine dikilebilir. İki manifold da sınırları boyunca yapıştırılabilir ve dikiş yeri kaybolur. Bunun için sınır boyunca, bir çarpım gibi görünen bir şeride ihtiyacımız var.

## Yakalar

$X$, sınırı $\partial X$ olan, kompakt olan ya da olmayan bir manifold olsun. $\partial X \times [0, 1)$'den $\partial X$'in $X$ içindeki bir açık komşuluğu üzerine giden ve bütün $y \in \partial X$ için $\kappa(y, 0) = y$ olan bir $\kappa$ difeomorfizmasına **sınırın yakası** (collar of the boundary) denir. $y$'yi sabit tutunca $s \mapsto \kappa(y, s)$ eğrileri, @fig:tubn-collar içindeki gibi, sınırda başlar ve içeriye doğru gider.

::: figure fig:tubn-collar {fig=g9-tubn-collar width=0.35}
İki sınır çemberi olan bir yüzeyin bir yakası. $s \mapsto \kappa(y, s)$ eğrileri, sınır boyunca içeriyi gösteren bir vektör alanının akış çizgileridir. Kapalı eğriler, $s$'nin iki değeri için $\partial X \times \{s\}$ kümelerinin görüntüleridir.
:::

::: theorem thm:tubn-collar (Yaka teoremi) {lean="none: Mathlib has no collar of the boundary of a manifold"}
$X$, sınırı olan bir manifold olsun.

1. Sınırın bir yakası vardır. Yakanın görüntüsü, $\partial X$'in verilen bir açık komşuluğu içinde seçilebilir.
2. $\partial X$ kompakt olsun, $\kappa_0$ ve $\kappa_1$ yakalar olsun ve $U$, $\partial X$'in bir açık komşuluğu olsun. Öyle bir $\delta > 0$ ve öyle bir pürüzsüz $\Phi \colon X \times \mathbb{R} \to X$ dönüşümü vardır ki $\Phi_0 = \mathrm{id}$ olur ve $\partial X \times [0, \delta]$ üzerinde $\Phi_1 \circ \kappa_0 = \kappa_1$ olur. Her $\Phi_t$, $X$'in bir difeomorfizmasıdır ve $\partial X$'in noktalarını ve $U$'nun kompakt bir alt kümesinin dışındaki noktaları sabit bırakır.
:::

::: proof
*Madde 1.* $\partial X$ yakınında iki dönüşüme ihtiyacımız var: $\partial X$ üzerine bir izdüşüm ve $\partial X$'ten bir yükseklik.

*İzdüşüm.* $\partial X$ manifoldunun sınırı yoktur, bu yüzden @thm:msrd-whitney gereğince bir $\mathbb{R}^K$'nin kapalı bir altmanifoldudur. $\partial X$'in $\mathbb{R}^K$ içine kapsama dönüşümü, pürüzsüz bir $J \colon X \to \mathbb{R}^K$ dönüşümüne genişler. Bir yarı uzaya giden bir haritada onu son koordinata göre sabit olarak genişletin ve yerel genişlemeleri bir birimin ayrışımıyla toplayın. @sec:trnv-approximation kısmı, sınırıyla birlikte $X$'in neden bir birimin ayrışımına sahip olduğunu açıklar. @lem:trnv-retraction içindeki $\rho$ retraksiyonuyla $r = \rho \circ J$ olsun. Bu dönüşüm $\partial X$'in bir açık $O$ komşuluğunda tanımlı ve pürüzsüzdür, $\partial X$'e gider ve $\partial X$ üzerinde özdeşliktir.

*Yükseklik.* $(U_i, \varphi_i)$, $X$'i örten haritalar olsun ve $(\psi_i)$ bunlara bağlı bir birimin ayrışımı olsun. $U_i$, $\partial X$ ile kesişiyorsa $b_i$, $\varphi_i$'nin son koordinatı olsun, kesişmiyorsa $b_i = 1$ olsun. O zaman
$$ b = \sum_i \psi_i b_i \colon X \to [0, \infty) $$ {#eq:tubn-height}
pürüzsüzdür ve bir noktada ancak ve ancak o nokta $\partial X$ üzerinde ise $b = 0$ olur. $v$, $\partial X$'in bir noktasında içeriyi gösteren bir vektör ise $db(v) = \sum \psi_i \, db_i(v) > 0$ olur.

*Bir yerel difeomorfizma.* $G = (r, b) \colon O \to \partial X \times [0, \infty)$ olsun. $y \in \partial X$ noktasında $G$'nin diferansiyeli $T_y\partial X$ üzerinde özdeşliktir ve içeriyi gösteren bir vektörü, son bileşeni pozitif olan bir vektöre gönderir. Demek ki bir izomorfizmadır. Haritalarda $G$, $\mathbb{R}^n$'nin açık kümeleri arasında pürüzsüz bir dönüşüme genişler. $y$ yakınında genişletilmiş $b$ yalnızca yarı uzayın sınırında sıfırdır, bir tarafta pozitif, öbür tarafta negatiftir. Bu yüzden ters fonksiyon teoremi gereğince $y$'nin $X$ içinde öyle bir açık $W_y \subseteq O$ komşuluğu vardır ki $G$ onu $\partial X \times [0, \infty)$'un bir açık alt kümesi üzerine difeomorfik olarak gönderir.

*Sınır yakınında birebirlik.* $\partial X$'i örten kompakt $C_1, C_2, \dots$ kümelerini, her noktanın bunların sonlu tanesiyle kesişen bir komşuluğu olacak şekilde seçin. Bunları o kadar küçük seçin ki her $C_j$, $W_y$ kümelerinden birinin içinde kalsın ve bu kümeye $W_j$ deyin. Şöyle tanımlayalım:
$$ O' = \{ x \in O : x \in W_j \text{, şu koşulu sağlayan her } j \text{ için: } r(x) \in C_j \} . $$ {#eq:tubn-injective-near}
$O'$'nün $O$ içindeki tümleyeni, kapalı $r^{-1}(C_j) \setminus W_j$ kümelerinin birleşimidir ve her noktanın yakınında bunlardan yalnızca sonlu tane vardır. Bu yüzden $O'$ açıktır ve $\partial X$'i içerir. $x, x' \in O'$ için $G(x) = G(x')$ ise $y = r(x) = r(x')$ bir $C_j$ içindedir, bu yüzden her iki nokta da $W_j$ içindedir ve $G$ orada birebirdir. Dolayısıyla $x = x'$ olur ve $G$, $O'$'nden bir açık küme üzerine bir difeomorfizmadır.

*Yaka.* $\partial X$ üzerinde @lem:trnv-small-function gereğince öyle bir pürüzsüz $\varepsilon \colon \partial X \to (0, \infty)$ vardır ki $G(O')$, $0 \leq s < \varepsilon(y)$ olan bütün $(y, s)$ noktalarını içerir. $0 \leq s < 1$ için $\kappa(y, s) = (G|_{O'})^{-1}(y, \varepsilon(y) s)$ olsun. $\partial X$'in bir komşuluğu verilmişse $O$'nun yerine onunla kesişimini koyun.

*Madde 2.* Mikroskobu $s$ yönünde kullanırız. Küçük $s$ için $\kappa_1^{-1}(\kappa_0(y, s)) = (p(y, s), q(y, s))$ olsun. O zaman $p(y, 0) = y$ ve $q(y, 0) = 0$ olur ve $a(y) = \frac{\partial q}{\partial s}(y, 0)$ pozitiftir. @lem:tubn-microscope içindeki gibi,
$$ f_t(y, s) = \bigl( p(y, ts) , \ \tfrac1t \, q(y, ts) \bigr) \quad (0 < t \leq 1) , \qquad f_0(y, s) = (y, a(y)s) $$ {#eq:tubn-collar-microscope}
dönüşümleri $(y, s, t)$'ye göre pürüzsüzdür, $t = 0$'da da. Bir $\delta_1 > 0$ için $\partial X \times [0, \delta_1)$'den açık kümeler üzerine difeomorfizmalardır. $(y, s) \mapsto (y, ((1 - t) + t \, a(y)) s)$ dönüşümleri özdeşlikten $f_0$'a götürür. $\delta_1$'i, her iki yoldaki bütün yükseklikler $1$'den küçük olacak kadar küçük alın, böylece $\kappa_1$ orada tanımlı olur. Bu yollar boyunca, her parçada $h$ basamak fonksiyonunu kullanarak, $f_1$'den özdeşliğe gideriz. Bu, bütün değişkenlere göre pürüzsüz $g_t$, $t \in \mathbb{R}$, dönüşümlerini verir; $t \leq 0$ için $g_t = f_1$ ve $t \geq 1$ için $g_t(y, s) = (y, s)$ olur. Bütün $g_t$'ler $(y, 0)$ noktalarını sabit bırakır.

$\kappa_1(g_t(y, s))$ noktalarının hızı pürüzsüz bir $V_t$ alanıdır. Bu alan, kompakt $\partial X \times [0, 1]$ kümesinin $X \times \mathbb{R}$ içindeki bir açık komşuluğunda tanımlıdır, çünkü $(y, s, t) \mapsto (\kappa_1(g_t(y, s)), t)$ dönüşümü bir açık küme üzerine bir difeomorfizmadır. $\partial X$ üzerinde sıfırdır. $V_t$'yi, kompakt desteği bu komşuluğun içinde ve $U \times \mathbb{R}$'nin içinde olan ve $\partial X \times [0, 1]$ yakınında $1$ olan pürüzsüz bir fonksiyonla çarpın. @lem:tubn-time-flow gereğince yeni alanın bir $\Phi$ akışı vardır. Küçük $s$ ile bir $\kappa_0(y, s) = \kappa_1(g_0(y, s))$ noktasında başlayan bir eğri, $\partial X$'in kompaktlığı sayesinde, $0 \leq t \leq 1$ için çarpanın $1$ olduğu bölgede kalır. Orada bu eğri $t \mapsto \kappa_1(g_t(y, s))$ eğrisidir. Demek ki küçük $s$ için $\Phi_1(\kappa_0(y, s)) = \kappa_1(y, s)$ olur.
:::

İspat, tek bir şeyin iki resmini gösterir. @eq:tubn-height içindeki $b$ fonksiyonu bir yüksekliktir ve $0$ yakınındaki seviye kümeleri, $\partial X$'in yaka içindeki kopyalarıdır. @exr:tubn-collar-field alıştırması ikinci yolla, içeriyi gösteren bir alandan bir yaka kurar.

İlk kullanım: $X \setminus \partial X$'in $X$ içine kapsama dönüşümü bir homotopi denkliğidir, çünkü $X$ yaka boyunca kendi iç kısmına itilebilir.

## İki manifoldu yapıştırma

$X_1$ ve $X_2$ sınırı olan $n$-manifoldlar olsun, $B_1 \subseteq \partial X_1$ ve $B_2 \subseteq \partial X_2$ bileşenlerin birleşimleri olsun. $\varphi \colon B_1 \to B_2$ bir difeomorfizma olsun. $X_1$ ile $X_2$'nin ayrık birleşiminde her $y \in B_1$ noktasını $\varphi(y) \in B_2$ ile özdeşleştirin. Bölüm uzayı şudur:
$$ X = X_1 \cup_\varphi X_2 , $$ {#eq:tubn-glued}
bu, $\varphi$ ile **sınır boyunca yapıştırma** (gluing along the boundary) işleminin sonucudur. $B_1$ ve $B_2$'nin görüntüsü $B$ *dikişi*dir.

::: proposition prop:tubn-gluing (Bir sınır boyunca yapıştırma) {lean="none: Mathlib has no collar of the boundary of a manifold"}
$\kappa_1$ ve $\kappa_2$, $\partial X_1$ ve $\partial X_2$'nin yakaları olsun.

1. $X$ uzayı Hausdorff ve ikinci sayılabilirdir, $X_1$ ve $X_2$ de kapalı alt uzaylardır.
2. $X$ üzerinde şu özellikleri taşıyan tek bir pürüzsüz yapı vardır: $X_1 \setminus B_1$ ve $X_2 \setminus B_2$ açık altmanifoldlardır ve
$$ \kappa(y, s) = \kappa_1(y, -s) \text{ eğer } s \leq 0 , \qquad \kappa(y, s) = \kappa_2(\varphi(y), s) \text{ eğer } s \geq 0 $$ {#eq:tubn-bicollar}
dönüşümü $B_1 \times (-1, 1)$'den bir açık alt küme üzerine bir difeomorfizmadır. $X$'in sınırı $(\partial X_1 \setminus B_1) \sqcup (\partial X_2 \setminus B_2)$'dir, $X_1$ ve $X_2$ de sınırı olan pürüzsüz altmanifoldlardır.
3. $B_1$ kompakt olsun ve $U$ dikişin bir komşuluğu olsun. Yakaların iki seçimi için öyle bir $\Theta \colon X \to X$ homeomorfizması vardır ki birinci pürüzsüz yapıdan ikincisine bir difeomorfizmadır. $X_1$'i $X_1$'e, $X_2$'yi $X_2$'ye gönderir ve dikiş üzerinde ve $U$'nun dışında özdeşliktir. $X$'in bir yönlendirmesi varsa $\Theta$ onu korur.
4. $X_1$ ve $X_2$ yönlendirilmiş olsun. $X$'in, verilen yönlendirmelere kısıtlanan bir yönlendirmesi ancak ve ancak $\varphi$ sınır yönlendirmelerini ters çeviriyorsa vardır.
:::

::: proof
*Madde 1.* $X$'in bir alt kümesi, $X_1$ ve $X_2$ ile kesişimleri açıksa açıktır. @eq:tubn-bicollar içindeki $\kappa$ dönüşümü, $B$'nin bir komşuluğu üzerine birebir örtendir ve bu açık küme üzerine bir homeomorfizmadır, çünkü $s \leq 0$ ve $s \geq 0$ kısımlarına kısıtlamaları öyledir. Bu yüzden $X$, $B$ boyunca yerel olarak Öklidyendir. $B$'nin dışındaki iki noktanın ayrık komşulukları vardır. Bir $\kappa(y, 0)$ noktası ve bir $x \notin B$ noktası için, kapanışı $x$'i içermeyecek kadar küçük olan bir $\kappa(N \times (-\varepsilon, \varepsilon))$ kümesi alın. Dikişin iki noktası $\kappa(N \times (-1, 1))$ kümeleriyle ayrılır. $X_1$ kümesi kapalıdır, çünkü tümleyeni $X_2 \setminus B_2$ açıktır; aynı şekilde $X_2$ de kapalıdır. Üç açık küme $X_1 \setminus B_1$, $X_2 \setminus B_2$ ve $\kappa(B_1 \times (-1, 1))$'in sayılabilir tabanları, $X$'in sayılabilir bir tabanını verir.

*Madde 2.* Bu üç açık küme $X$'i örter ve her birinin bir pürüzsüz yapısı vardır. Üçüncünün birinciyle kesişimi $\kappa(B_1 \times (-1, 0))$'dır ve $\kappa_1$ bir difeomorfizma olduğu için orada her iki yapı uyuşur. Aynısı ikinci için de geçerlidir. Demek ki birlikte bir pürüzsüz yapı verirler ve başka seçim yoktur. Bu yapıda $X_1$, dikiş yakınında, bir çarpımın $s \leq 0$ kısmıdır.

*Madde 3.* $\kappa_i'$ ikinci seçim olsun. @thm:tubn-collar gereğince $X_i$'nin, $B_i$ yakınında $\Theta_i \circ \kappa_i = \kappa_i'$ olan $\Theta_i$ difeomorfizmaları vardır. Bunlar $\partial X_i$'nin noktalarını ve $U$'nun dışındaki noktaları sabit bırakır. Bunun için teoremi, $X_i$'nin diğer sınır bileşenleri çıkarılmış açık altmanifolduna uygulayın; bunun sınırı kompakt $B_i$'dir. O zaman $\Theta_1$ ve $\Theta_2$ birleşerek bir $\Theta$ homeomorfizması oluşturur. Dikiş yakınında $\kappa(y, s)$'yi $\kappa'(y, s)$'ye gönderir, bu yüzden orada bir difeomorfizmadır. Her $\Theta_i$, özdeşlikte başlayan bir akışın sonudur, bu yüzden yönlendirmeleri korur.

*Madde 4.* $u$, dikişin bir $y$ noktasında $s$'nin arttığı yön olsun ve $w = (w_1, \dots, w_{n-1})$, $T_yB_1$'in bir tabanı olsun. $X_1$'de $u$ yönü dışarıyı gösterir, bu yüzden @def:stk-boundary-orientation gereğince $(u, w)$, ancak ve ancak $w$ $\partial X_1$'de pozitif ise $X_1$'de pozitiftir. $X_2$'de dışarı yönü $-u$'dur. Bu yüzden $(u, w)$, ancak ve ancak $d\varphi(w)$ $\partial X_2$'de negatif ise $X_2$'de pozitiftir. İki yönlendirme, ancak ve ancak $\varphi$ pozitif tabanları negatif tabanlara gönderiyorsa dikişin iki yanında uyuşur. $n = 1$ için aynısı, tabanların yerine noktaların işaretleriyle geçerlidir.
:::

$B_1$ ve $B_2$, bir manifoldun sınırının bileşenlerinin ayrık birleşimleri olduğunda da aynı yapı ve aynı ispat işler.

Pürüzsüz yapının kendisi yakalara bağlıdır, yalnızca difeomorfizma farkıyla sınıfı bağlı değildir. Örneğin iki yarım silindir $S^1 \times [0, \infty)$'u çemberin özdeşliğiyle yapıştırın ve bir tarafta, $y$ açısıyla, $\kappa_2(y, s) = (y + s, s)$ yakasını kullanın. O zaman üzerinde $y$'nin sabit olduğu bir düz çizgi, dikişte pürüzsüz bir eğri değildir. $\Theta$ dönüşümü resmi düzeltir.

Bir manifoldu iki parçaya kesersek yapıştırma onu geri verir.

::: corollary cor:tubn-cut (Kesme ve geri yapıştırma) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$M$, sınırı olmayan ve iki kapalı alt kümenin, $X_1$ ile $X_2$'nin birleşimi olan bir $n$-manifold olsun. Her ikisi de aynı $B = X_1 \cap X_2$ sınırına sahip $n$ boyutlu altmanifoldlar olsun ve $B$ kompakt olsun. O zaman $M$, $X_1 \cup_{\mathrm{id}} X_2$'ye difeomorftur; bunu veren dönüşüm her parçayı kendisine gönderir ve $B$'nin verilen bir komşuluğunun dışında özdeşliktir. $M$ yönlendirilmiş ise dönüşüm yönlendirmeyi korur; burada $X_1$ ve $X_2$, $M$'den gelen yönlendirmeleri taşır.
:::

::: proof
$B$'nin her noktasında $X_2$'nin içini gösteren vektörler dışbükey bir küme oluşturur. Bu yüzden bir birimin ayrışımı, $B$ boyunca her yerde $X_2$'nin içini gösteren bir vektör alanı verir ve bu alan $B$'nin normal demetini aşikârlaştırır. @thm:tubn-tubular gereğince, $s \mapsto e(y, s)$ eğrileri $s = 0$'da $X_2$'ye giren bir $e \colon B \times (-1, 1) \to M$ tüpü vardır. Bu eğriler $B$ ile bir daha kesişmez, bu yüzden $e(y, s)$, ancak ve ancak $s \geq 0$ ise $X_2$'dedir ve ancak ve ancak $s \leq 0$ ise $X_1$'dedir. Dolayısıyla $\kappa_1(y, s) = e(y, -s)$ ve $\kappa_2(y, s) = e(y, s)$ yakalardır. Bu yakalar için @eq:tubn-bicollar içinde $\kappa = e$ olur ve özdeşlik $M$'den $X_1 \cup_{\mathrm{id}} X_2$'ye bir difeomorfizmadır. Başka yakalar için @prop:tubn-gluing içindeki $\Theta$ dönüşümünü ekleyin. Özdeşlik ve $\Theta$ yönlendirmeyi korur.
:::

$M$'nin $B$ ile kesişmeyen bir sınırı varsa aynı ispat $M \setminus \partial M$ içinde işler.

## Farklı yapıştırma dönüşümleri

::: proposition prop:tubn-isotopic-gluing (İzotop yapıştırma dönüşümleri) {lean="none: Mathlib has no collar of the boundary of a manifold"}
$X_1$, $X_2$, $B_1$ ve $B_2$ yukarıdaki gibi, $B_1$ kompakt olsun ve $\varphi_0, \varphi_1 \colon B_1 \to B_2$ difeomorfizmalar olsun.

1. $\varphi_0$ ve $\varphi_1$ difeomorfizmalar üzerinden izotop ise $X_1 \cup_{\varphi_0} X_2$'den $X_1 \cup_{\varphi_1} X_2$'ye, $X_1$ üzerinde ve $X_2$ içinde $B_2$'nin verilen bir komşuluğunun dışında özdeşlik olan bir difeomorfizma vardır.
2. $X_1'$, $X_2'$, $B_1'$ ve $B_2'$ bu türden ikinci bir veri takımı olsun ve $\varphi \colon B_1 \to B_2$ ile $\varphi' \colon B_1' \to B_2'$ difeomorfizmalar olsun. $\alpha \colon X_1 \to X_1'$ ve $\beta \colon X_2 \to X_2'$, $\alpha(B_1) = B_1'$ ve $\beta(B_2) = B_2'$ olan difeomorfizmalar olsun. $B_1$ üzerinde $\varphi' \circ \alpha = \beta \circ \varphi$ ise $X_1 \cup_\varphi X_2$ ve $X_1' \cup_{\varphi'} X_2'$ difeomorftur. Bu manifoldların her ikisi de yönlendirilmiş ise ve $\alpha$ ile $\beta$ yönlendirmeleri koruyorsa difeomorfizma da korur.
:::

::: proof
*Madde 1.* $\varphi_t$, $t \leq 0$ için ve $t \geq 1$ için $t$'ye göre sabit olan izotopi olsun. O zaman $\psi_t = \varphi_t \circ \varphi_0^{-1}$, $B_2$'nin özdeşlikten $\varphi_1 \circ \varphi_0^{-1}$'e bir izotopisidir. $0 < \delta < 1$ olsun. $\Psi \colon X_2 \to X_2$ dönüşümünü yaka üzerinde
$$ \Psi(\kappa_2(y, s)) = \kappa_2\bigl( \psi_{2 - 3s/\delta}(y), \ s \bigr) \qquad \text{şunlar için: } y \in B_2 , $$ {#eq:tubn-collar-twist}
ile, başka yerlerde ise özdeşlik olarak tanımlayın. Bu dönüşüm, $B_2$'nin $s \leq \delta/3$ olan her kopyası üzerinde $\varphi_1 \circ \varphi_0^{-1}$'dir ve $s \geq 2\delta/3$ için özdeşliktir. Bu yüzden $\Psi$, $X_2$'nin bir difeomorfizmasıdır. $X_1$'in özdeşliği ile $\Psi$ birbirine uyar: bir $y \in B_1$ noktası solda $\varphi_0(y)$ ile özdeşleştirilir ve $\Psi(\varphi_0(y)) = \varphi_1(y)$ sağda $y$ ile özdeşleştirilir. Dikiş yakınında bu dönüşüm $\kappa_2(\varphi_0(y), s)$'yi $\kappa_2(\varphi_1(y), s)$'ye gönderir. Bu yüzden @eq:tubn-bicollar dönüşümlerine uyar ve pürüzsüzdür.

*Madde 2.* $y \in B_1$, $\varphi(y)$ ile özdeşleştirilmişse $\alpha(y)$, $\varphi'(\alpha(y)) = \beta(\varphi(y))$ ile özdeşleştirilir. Bu yüzden $\alpha$ ve $\beta$ birleşerek bir homeomorfizma oluşturur. $X_1' \cup_{\varphi'} X_2'$, $B_1'$ ve $B_2'$'nün $\alpha \circ \kappa_1 \circ (\alpha^{-1} \times \mathrm{id})$ ve $\beta \circ \kappa_2 \circ (\beta^{-1} \times \mathrm{id})$ yakalarının pürüzsüz yapısını taşıyorsa bu bir difeomorfizmadır. @prop:tubn-gluing içindeki madde 3 gereğince bu yapı, yönlendirmeyi koruyan bir dönüşümle, başka herhangi bir yapıya difeomorftur.
:::

::: example ex:tubn-solid-tori (İki dolu simit)
$V = D^2 \times S^1$ olsun, noktaları $(z, w) \in \mathbb{C}^2$, $|z| \leq 1$, $|w| = 1$ olsun. Sınırı, $z$'nin $\alpha$ açısı ve $w$'nin $\beta$ açısıyla simittir. $\beta = 0$ eğrisi, yani bir *meridyen*, $V$ içinde bir diski sınırlar. Determinantı $\pm 1$ olan bir $A$ tam sayı matrisi, simidin bir difeomorfizmasını verir:
$$ \varphi_A(\alpha, \beta) = (a\alpha + b\beta, \ c\alpha + d\beta) , \qquad A = \begin{pmatrix} a & b \\ c & d \end{pmatrix} . $$ {#eq:tubn-torus-matrix}
$V$'nin iki kopyası $V_1$ ve $V_2$'yi $\varphi_A \colon \partial V_1 \to \partial V_2$ ile yapıştırarak kapalı bir $M_A$ 3-manifoldu elde edin. $V_1$'in meridyeni, açıları $(a\alpha, c\alpha)$ olan bir eğriye gider.

*$a$'nın işareti farkıyla, yalnızca $c$ modülüne göre $a$ ve $|c|$ önemlidir.* $(z, w) \mapsto (zw^m, w)$, $(\bar{z}, w)$ ve $(z, \bar{w})$ dönüşümleri $V$'nin difeomorfizmalarıdır. Sınır üzerinde bunlar $\begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$, $\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ matrisleridir. @prop:tubn-isotopic-gluing içindeki madde 2 gereğince $A$'yı her iki taraftan bunlarla çarpabiliriz. Sağdan çarpınca ikinci sütunu, $(a, c)$'yi determinantı $\pm 1$ olacak şekilde tamamlayan başka herhangi bir sütuna, ayrıca birinci sütunun işaretini değiştirirler. Soldan çarpınca $a$'yı $a + mc$'ye ve $a$ ile $c$'nin işaretlerini değiştirirler. Bu yüzden $c \geq 0$ alabiliriz.

*$c = 0$.* O zaman $a = \pm 1$ olur ve $A = I$ alabiliriz. $D^2 \times S^1$'in özdeşlikle yapıştırılmış iki kopyası $S^2 \times S^1$'i verir, çünkü çemberin özdeşliğiyle yapıştırılmış iki disk $S^2$'yi verir.

*$c = 1$.* $a = 0$ ve $\varphi_A(\alpha, \beta) = (\beta, \alpha)$ alabiliriz. $|z_1|^2 + |z_2|^2 = 1$ olan ikililerin $S^3$ küresi, $|z_1| \leq |z_2|$ ve $|z_2| \leq |z_1|$ dolu simitlerinin birleşimidir. Birincisinin koordinatları $z = z_1/|z_2|$ ve $w = z_2/|z_2|$, ikincisininkiler $z = z_2/|z_1|$ ve $w = z_1/|z_1|$'dir. Ortak simit üzerinde koordinat değişimi iki açının yerlerini değiştirir. Bu yüzden @cor:tubn-cut ve @prop:tubn-isotopic-gluing içindeki madde 2 gereğince $M_A \cong S^3$ olur.

*$c = m \geq 2$.* $\zeta = e^{2\pi i/m}$ olsun, $r$, $m$ ile aralarında asal olsun ve $m$ modülüne göre $rs \equiv 1$ olsun. $L(m, r)$ mercek uzayı, $S^3$'ün $(z_1, z_2) \mapsto (\zeta^k z_1, \zeta^{kr} z_2)$ dönüşümlerine göre bölümüdür (@prop:covr-lens). Bu dönüşümler iki dolu simide uyar. Birincisinde $(z, w) \mapsto (zw^{-s}, w^m)$ dönüşümü iki noktada ancak ve ancak bu noktalar aynı yörüngede ise aynı değeri alır, bu yüzden dolu simidin bölümünden $V$'ye bir difeomorfizma verir. İkincisinde grup $(z, w) \mapsto (\zeta^{kr}z, \zeta^k w)$ ile etki eder ve $(z, w) \mapsto (zw^{-r}, w^m)$ dönüşümünü kullanırız. $z_1$ ve $z_2$'nin $\theta_1$ ve $\theta_2$ açılarıyla yeni koordinatlar $(\alpha, \beta) = (\theta_1 - s\theta_2, m\theta_2)$ ve $(\alpha', \beta') = (\theta_2 - r\theta_1, m\theta_1)$'dir. Demek ki
$$ \begin{pmatrix} \alpha' \\ \beta' \end{pmatrix} = \begin{pmatrix} -r & (1 - rs)/m \\ m & s \end{pmatrix} \begin{pmatrix} \alpha \\ \beta \end{pmatrix} . $$ {#eq:tubn-lens-matrix}
Dolayısıyla, aynı nedenle, $c = \pm m$ ve $m$ modülüne göre $a \equiv \pm r$ olan her $A$ için $M_A \cong L(m, r)$ olur.

Temel grup bunu doğrular. Seifert-van Kampen teoremi gereğince $\pi_1(M_A)$, $V_2$'nin $\mathbb{Z}$ grubunun bir bağıntı eklenmiş hâlidir; bağıntı, $V_1$'in $c$ sınıfından bir eğri boyunca yapıştırılan diskinden gelir. Bu yüzden $\mathbb{Z}/c$'dir: aşikâr grup, $\mathbb{Z}$ ya da $\mathbb{Z}/m$. Örneğin $A = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$, $L(2, 1) = \mathbb{R}P^3$'ü verir.
:::

Determinantın anlamı şudur. $V$'nin her iki kopyası aynı yönlendirmeye sahipse determinantı $-1$ olan bir matris sınır yönlendirmesini ters çevirir ve @prop:tubn-gluing içindeki madde 4, $M_A$'nın bir yönlendirmesini verir. Son matriste olduğu gibi determinant $1$ ise iki kopyadan birine ters yönlendirmeyi verin.

## Çiftlenmiş manifold

::: definition def:tubn-double (Çiftlenmiş manifold) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sınırı olan bir $X$ manifoldu için, $X$'in $\partial X$'in özdeşliğiyle yapıştırılmış iki kopyasından oluşan $D(X) = X \cup_{\mathrm{id}} X$'e **manifoldun çiftlenmişi** (double of a manifold) denir.
:::

$X$'in çiftlenmişi, sınırı olmayan bir manifolddur ve $X$ kompakt ise kompakttır. Her iki kopya aynı yakayı kullanıyorsa iki kopyanın yer değiştirmesi, $D(X)$'in sabit noktaları dikişi oluşturan bir difeomorfizmasıdır. $X$'in bir yönlendirmesi ile ikinci kopya üzerindeki ters yönlendirme, $D(X)$'in bir yönlendirmesini verir. Örneğin $D(D^n) = S^n$'dir ve $S^1 \times [0, 1]$ dairesel halkasının çiftlenmişi simittir. Möbius şeridinin çiftlenmişi Klein şişesidir (@exr:tubn-double-mobius). Çiftlenmiş manifold, sınırı olan her manifoldu aynı boyutta, sınırı olmayan bir manifoldun içine gömer.

::: check chk:tubn-gluing
1. Kapalı $D^n$ yuvarının bir yakasını ve @eq:tubn-height içindeki gibi bir $b$ yükseklik fonksiyonu bulun.
2. $[0, 1] \times S^1$'in iki ucunu birbirine $(1, w) \mapsto (0, w)$ ile ve $(1, w) \mapsto (0, \bar{w})$ ile yapıştırın. Hangi yüzeyleri elde edersiniz? Hangi yapıştırma dönüşümü yönlendirme kuralına uyar?
3. @ex:tubn-solid-tori içinde $A = \begin{pmatrix} 7 & 3 \\ 2 & 1 \end{pmatrix}$ için $M_A$ hangi manifolddur?
4. @prop:tubn-gluing içindeki madde 3'ün ispatı, $B_1$'in kompakt olduğunu nerede kullanır?
:::
