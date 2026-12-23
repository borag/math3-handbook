---
title: "Ayrılmışlığın verdikleri"
source: content/G13-schemes/06-separated-and-proper/03-vlc-consequences.md
source_hash: "41c61630"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Afin açık kümelerin kesişimleri

İki orijinli düzlemde iki afin açık küme delinmiş düzlemde kesişir ve bu afin değildir. Ayrılmış bir şemada bu olamaz.

::: proposition prop:vlc-affine-intersection (Afin açık kümeler afin açık kümelerde kesişir) {lean="none: the proof is long and is left to a later pass"}
$S = \operatorname{Spec} R$ ve $X$, $S$ üzerinde ayrılmış olsun. $U$ ve $V$, $X$'in afin açık kümeleri ise $U \cap V$ afindir. $\mathcal{O}_X(U \cap V)$ halkası, $\mathcal{O}_X(U)$ ve $\mathcal{O}_X(V)$'nin görüntüleriyle üretilir.
:::

::: proof
$X$'in, üyeleri arasında $U$ ve $V$ bulunan, afin açık kümelerle bir örtüsünü seçin. O zaman iddia @prop:vlc-cover önermesinin bir yönüdür.
:::

Demek ki kuazi kompakt ayrılmış bir $X$ şemasının, kesişimleri afin olan $U_i$ afin açık kümeleriyle sonlu bir örtüsü vardır. O zaman $X$ üzerindeki fonksiyonlar, bildiğimiz halkalar üzerindeki sonlu sayıda modülün
$$ 0 \to \Gamma(X, \mathcal{O}_X) \to \prod_i \mathcal{O}_X(U_i) \to \prod_{i < j} \mathcal{O}_X(U_i \cap U_j) , \qquad (a_i) \mapsto (a_i - a_j) $$ {#eq:vlc-sections}
tam dizisindeki çekirdektir. Bunu @sec:vlc-proper kısmında kullanırız. Sağda daha çok terim, demetlerin kohomolojisine götürür (A10).

Taban afin olmak zorundadır. İki orijinli düzlem, birim dönüşümle kendisi üzerinde ayrılmıştır ve iki afin düzlemi afin olmayan bir şemada kesişir.

## Grafikler ve eşitlik

$X$ ve $Y$, $S$ üzerinde şemalar olsun. Bir $u : X \to Y$ $S$-morfizmasının grafiği $\Gamma_u = (\mathrm{id}_X, u) : X \to X \times_S Y$ morfizmasıdır. Analizde sürekli bir fonksiyonun grafiği kapalı bir kümedir. Şemalar için bu hedefe bağlıdır (@fig:vlc-graph).

::: figure fig:vlc-graph {fig=g13-vlc-graph width=0.95}
$X = \mathbb{A}^1$ doğrusu üzerinde iki grafik. Solda: $x \mapsto x^2$'nin doğruyla çarpımdaki grafiği kapalıdır. Sağda: $X$'in iki orijinli doğruya kapsamasının grafiği. Çarpımın, sıfırların ikilisi üzerinde iki noktası vardır ve grafik yalnızca alttakini içerir. İçi boş çember grafiğin kapanışındadır.
:::

::: proposition prop:vlc-graph (Grafikler ve eşitleyiciler kapalıdır) {lean="none: the proof is long and is left to a later pass"}
$X$ ve $Y$, $S$ üzerinde şemalar, $Y$ ise $S$ üzerinde ayrılmış olsun ve $u, v : X \to Y$ $S$-morfizmaları olsun.

1. $\Gamma_u : X \to X \times_S Y$ grafiği bir kapalı daldırmadır.
2. $X$'in şu özelliği taşıyan bir $E$ kapalı alt şeması vardır. Bir $h : T \to X$ morfizması, ancak ve ancak $u \circ h = v \circ h$ ise $E$ üzerinden çarpanlanır.
3. $u$ morfizması, bir kapalı daldırma ile $X \to S$'nin $q$ taban değişiminin
$$ X \xrightarrow{\ \Gamma_u\ } X \times_S Y \xrightarrow{\ q\ } Y $$ {#eq:vlc-graph}
bileşkesidir.
:::

::: proof
@exr:fpr-graph gereğince $\Gamma_u$ grafiği, $\Delta_Y$'nin $u \times \mathrm{id}_Y : X \times_S Y \to Y \times_S Y$ boyunca taban değişimidir. $\Delta_Y$'nin $(u, v) : X \to Y \times_S Y$ boyunca $E$ taban değişimi 2. maddedeki özelliği taşır. Kapalı daldırmalar taban değişimi altında korunur. $\Gamma_u$'nun ikinci bileşeni $u$ olduğundan 3. madde geçerlidir.
:::

3\. madde bir yöntemdir. $\mathbf{P}$, morfizmaların, kapalı daldırmaların taşıdığı ve bileşke ve taban değişimi altında korunan bir özelliği olsun. $X \to S$, $\mathbf{P}$'yi taşıyorsa ve $Y$, $S$ üzerinde ayrılmışsa her $X \to Y$ $S$-morfizması $\mathbf{P}$'yi taşır. Örneğin sonlu bir $S$-şemasından ayrılmış bir $S$-şemasına giden her $S$-morfizması sonludur. Bunu @sec:vlc-proper kısmında has morfizmalar için kullanırız.

1\. madde kesitleri de verir. $f : X \to S$ ayrılmışsa ve $s : S \to X$, $f \circ s = \mathrm{id}_S$ eşitliğini sağlıyorsa, $s$, $S$'den $X$'e giden bir $S$-morfizmasının grafiğidir. Demek ki $s$ bir kapalı daldırmadır.

## Yoğun bir kümede uyuşan iki morfizma

Bir Hausdorff uzayına giden ve yoğun bir kümede uyuşan iki sürekli dönüşüm eşittir. Şemalar için biçimi şudur.

::: proposition prop:vlc-agree (Yoğun bir kümede eşit) {lean="none: the proof is long and is left to a later pass"}
$T$, $S$ üzerinde bir indirgenmiş şema, $Y$, $S$ üzerinde ayrılmış ve $u, v : T \to Y$ $S$-morfizmaları olsun.

1. $u$ ve $v$, $T$'nin yoğun bir açık alt şeması üzerinde uyuşuyorsa $u = v$'dir.
2. $T$, jenerik noktası $\eta$ olan bir tamlık şeması olsun. $u$ ve $v$, $\operatorname{Spec}\kappa(\eta) \to T$ ile bileşkeden sonra uyuşuyorsa $u = v$'dir.
:::

::: proof
$E$, $T$'nin @prop:vlc-graph ile verilen kapalı alt şeması olsun. 1\. maddede yoğun açık alt şemanın kapsaması $E$ üzerinden çarpanlanır. 2\. maddede $\operatorname{Spec}\kappa(\eta) \to T$ morfizması $E$ üzerinden çarpanlanır. İki durumda da $E$ kapalı kümesi $T$'nin yoğun bir alt kümesini içerir, dolayısıyla $T$'nin tamamıdır. $T$'nin bir $\operatorname{Spec} A$ afin açık kümesi üzerinde $E$ alt şeması, $A$'nın bütün asallarının içinde bulunan bir $I$ ideali için $\operatorname{Spec} A/I$'dır. Demek ki $I$'nın elemanları nilpotenttir. $A$ indirgenmiş olduğundan $I = 0$'dır. Demek ki $E = T$ ve $u = v$'dir.
:::

::: example ex:vlc-agree-fails (İki varsayım da gereklidir)
1. *Hedef.* $Y$ iki orijinli doğru olsun. İki parçanın $\mathbb{A}^1_k \to Y$ kapsamaları orijinin dışında uyuşur ve farklıdır. Burada $\mathbb{A}^1_k$ indirgenmiştir.
2. *Kaynak.* $T = \operatorname{Spec} k[x, \varepsilon]/(\varepsilon^2, x\varepsilon)$, orijininde bir gömülü noktası olan doğru olsun. $0$ ve $\varepsilon$ fonksiyonları iki farklı $T \to \mathbb{A}^1_k$ morfizması verir. $D(x)$ üzerinde $\varepsilon = x^{-1}(x\varepsilon) = 0$'dır, dolayısıyla bu yoğun açık küme üzerinde uyuşurlar. Hedef ayrılmıştır.
:::

Önerme, rasyonel dönüşümler hakkında bir soruyu cevaplar. Bir $T$ tamlık şemasından $Y$'ye giden bir rasyonel dönüşüm, $T$'nin boş olmayan bir $U$ açık kümesi üzerinde bir morfizmayla verilir. $Y$ ayrılmışsa, daha küçük bir açık küme üzerinde uyuşan böyle iki morfizma, ikisinin de tanımlı olduğu her yerde uyuşur. Demek ki, G7'nin varyeteleri için olduğu gibi (@def:mrat-domain), rasyonel dönüşümün bir morfizma olduğu bir en büyük açık küme vardır.

::: check chk:vlc-consequences
1. $X$ ayrılmış ve $U_1, \dots, U_n$ afin açık kümeler olsun. $U_1 \cap \dots \cap U_n$ afin midir?
2. $u : \mathbb{A}^1_k \to \mathbb{A}^1_k$, $x \mapsto x^2$ olsun. $\Gamma_u$'nun $k[x, y]$'deki idealini ve $u$ ile $v = \mathrm{id}$ için $E$ alt şemasının idealini bulun.
3. İki $\operatorname{Spec}\mathbb{Z} \to X$ $\mathbb{Z}$-morfizması $\operatorname{Spec}\mathbb{Q}$ üzerinde uyuşuyor ve $X$ ayrılmıştır. Neden eşittirler?
4. @prop:vlc-agree ispatı $Y$'nin ayrılmış olduğunu nerede kullanır?
:::
