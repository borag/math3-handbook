---
title: "Has morfizmalar"
source: content/G13-schemes/06-separated-and-proper/06-vlc-proper.md
source_hash: "7f2f5245"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her taban için kapalı

$xy = 1$ hiperbolü düzlemin kapalı bir alt kümesidir. $y$ ekseni üzerindeki gölgesi orijini çıkarılmış doğrudur ve bu kapalı değildir (@fig:vlc-not-closed). $y$, $0$'a giderken hiperbolün $(1/y, y)$ noktası $x$ yönünde sonsuza gider. $x$ doğrusunun, onu yakalayabilecek bir sonsuzdaki noktası yoktur.

::: figure fig:vlc-not-closed {fig=g13-vlc-not-closed width=0.95}
$xy = 1$ hiperbolü ve $y$ eksenine izdüşümü. Solda: $\mathbb{A}^1 \times \mathbb{A}^1$'de gölgede $0$ noktası eksiktir. Sağda: yatay doğrunun yerinde projektif doğru varken hiperbolün kapanışının $y = 0$ üzerinde bir noktası daha, $\infty$ vardır. Gölge eksenin tamamıdır. Resim $\infty$ noktasını iki yanda da gösterir ve bu yalnız bir noktadır.
:::

$\mathbb{A}^1_k \to \operatorname{Spec} k$ morfizmasının kendisi kapalı bir dönüşümdür, çünkü hedefi yalnız bir noktadır. Kusur ancak $\operatorname{Spec} k$'den $y$ doğrusuna taban değişiminden sonra görünür. Demek ki tanım bütün taban değişimlerinden söz etmelidir.

::: definition def:vlc-proper (Has morfizma)
$f : X \to S$ şemaların bir morfizması olsun.

1. $X$'in her $Z$ kapalı alt kümesi için $f(Z)$, $S$'de kapalı ise $f$ *kapalıdır*. Her $S' \to S$ morfizması için $X \times_S S' \to S'$ taban değişimi kapalı ise $f$'ye **evrensel kapalı morfizma** (universally closed morphism) denir.
2. Ayrılmış, sonlu tipli ve evrensel kapalı ise $f$'ye **has morfizma** (proper morphism) denir. O zaman $X$, *$S$ üzerinde hastır* deriz.
:::

::: lean def:vlc-proper
:::

Topolojide sürekli bir dönüşüm, kompakt kümelerin ters görüntüleri kompakt ise [[proper-map|hastır]] (@def:tcpt-proper). Yerel kompakt bir Hausdorff uzayına giden has bir dönüşüm kapalıdır (@prop:tcpt-proper-closed) ve bir taban değişiminden sonra da öyle kalır. Şemalar için tanım bu sonucu tutar ve onu koşul yapar. G7'deki [[complete-variety|tam varyete]] tanımı $X \times Y \to Y$ izdüşümlerinin kapalı olmasını ister. Orada @def:mrat-complete kuazi projektif varyeteleri, @sec:vspc-complete ise bütün varyeteleri ele alır. Bu, taban değişimleri olarak varyetelerle, $S = \operatorname{Spec} k$ durumudur. @exr:vlc-g7 alıştırmasında, bir varyetenin, şeması $k$ üzerinde has ise tam olduğunu gösterirsiniz.

::: proposition prop:vlc-finite-proper (Sonlu morfizmalar ve afin doğru)
1. Sonlu morfizmalar hastır. Özellikle kapalı daldırmalar hastır.
2. $n \ge 1$ ve boş olmayan bir $S$ şeması için $\mathbb{A}^n_S \to S$ morfizması has değildir.
:::

::: proof
1. Sonlu bir morfizma afindir, dolayısıyla ayrılmıştır ve sonlu tiplidir. @prop:mph-finite-local gereğince her taban değişimi sonludur ve @prop:mph-finite-closed gereğince sonlu morfizmalar kapalıdır.
2. $s \in S$ ve $k = \kappa(s)$ olsun. $\mathbb{A}^n_S \to S$ has ise $\operatorname{Spec} k[y] \to \operatorname{Spec} k \to S$ boyunca taban değişimi kapalıdır. Bu, $\operatorname{Spec} k[x_1, \dots, x_n, y] \to \operatorname{Spec} k[y]$ izdüşümüdür. $V(x_1y - 1)$'in görüntüsü $D(y)$'dir ve bu kapalı değildir.
:::

::: lean prop:vlc-finite-proper
:::

Sonlu bir morfizmanın lifleri sonludur, $\mathbb{P}^1_k \to \operatorname{Spec} k$'nin ise sonsuz bir lifi vardır. @sec:vlc-valuative-proper kısmında has olduğunu göreceğiz. Öte yandan kaynağı ve hedefi afin olan has bir morfizma sonludur [@stacksproject2026, Etiket 01WN]. @exr:vlc-proper-affine alıştırmasında bunu bir cisim üzerinde ispatlarsınız. Demek ki bir cisim üzerinde, sonlu tipli ve pozitif boyutlu bir afin şemanın sonsuzda her zaman eksik noktaları vardır.

::: proposition prop:vlc-proper-rules (Has morfizmalar için kurallar)
1. Has morfizmalar hedefte yereldir. Has morfizmaların taban değişimleri ve bileşkeleri hastır.
2. $X$, $S$ üzerinde has ve $Y$, $S$ üzerinde ayrılmış olsun. O zaman her $u : X \to Y$ $S$-morfizması hastır.
:::

::: proof
1. 1\. madde ayrılmış morfizmalar ve sonlu tipli morfizmalar için geçerlidir (@prop:vlc-separated-rules, @prop:mph-finite-type-permanence). $S$'nin bir açık örtüsü için, $S$'nin bir alt kümesi, her üyedeki parçası orada kapalı ise kapalıdır. Demek ki “evrensel kapalı” hedefte yereldir. Bir taban değişiminin taban değişimi, ilk morfizmanın bir taban değişimidir. Kapalı morfizmaların bir bileşkesi kapalıdır. $g \circ f$'nin taban değişimi, $f$'nin ve $g$'nin taban değişimlerinin bileşkesidir.
2. @prop:vlc-graph gereğince $u$ morfizması, bir kapalı daldırma ile ardından $X \to S$'nin bir taban değişimidir. İkisi de hastır.
:::

::: lean prop:vlc-proper-rules
:::

::: proposition prop:vlc-image (Has şemaların görüntüleri) {lean="none: the proof is long and is left to a later pass"}
$X$, $S$ üzerinde has, $Y$, $S$ üzerinde ayrılmış ve $u : X \to Y$ bir $S$-morfizması olsun. O zaman $u(X)$, $Y$'de kapalıdır. $Y$, $S$ üzerinde sonlu tipli ise $u(X)$, indirgenmiş yapısıyla, $S$ üzerinde hastır.
:::

::: proof
@prop:vlc-proper-rules gereğince $u$ hastır, dolayısıyla $u(X)$ kapalıdır. $Z = u(X)$, indirgenmiş yapısıyla alınsın ve $Y$, $S$ üzerinde sonlu tipli olsun. O zaman $Z \to Y \to S$ ayrılmıştır ve sonlu tiplidir. $S' \to S$ bir morfizma ve $C$, $Z' = Z \times_S S'$'nün kapalı bir alt kümesi olsun. $Z$'nin $u$ altındaki ters görüntüsü $X$'tir, dolayısıyla $X' = X \times_S S' \to Y \times_S S'$'nün görüntüsü $Z'$ kapalı kümesinin içindedir. $Z'$'nün üzerine gider: $Z'$'nün bir $z'$ noktası bir $z \in Z$ ve bir $s' \in S'$ üzerindedir ve $z = u(x)$'tir. $X' = X \times_Y (Y \times_S S')$'ye uygulanan @prop:fpr-points gereğince $X'$'nün, $x$ ve $z'$ üzerinde bir noktası vardır. Demek ki $C$'nin ve $X'$'deki ters görüntüsünün $S'$'deki görüntüsü aynıdır. $X$, $S$ üzerinde has olduğundan bu kapalı bir kümedir.
:::

Demek ki $k$ üzerinde has bir şema, onu içeren her ayrılmış şemada kapalıdır. $k$ üzerindeki bağlantılı ayrılmış bir şemanın bir açık alt şeması, ancak boş ya da şemanın tamamı ise $k$ üzerinde hastır. Bunu bağlantılı bir Hausdorff uzayının kompakt bir alt kümesiyle karşılaştırın.

## Has bir şema üzerinde fonksiyonlar

Kompakt bağlantılı bir Riemann yüzeyi üzerinde her holomorf fonksiyon sabittir. Neden, $|f|$'nin bir en büyük değeri olmasıdır. Şemalar için projektif doğrunun $\infty$ noktası en büyük değerin yerini alır.

::: proposition prop:vlc-constants (Regüler fonksiyonlar sabittir) {lean="none: the proof is long and is left to a later pass"}
$k$ bir cisim, $X$ ise $k$ üzerinde has, geometrik olarak bağlantılı ve geometrik olarak indirgenmiş, boş olmayan bir şema olsun. O zaman $k \to \Gamma(X, \mathcal{O}_X)$ bir izomorfizmadır.
:::

::: proof
*Cebirsel kapalı bir $k$ cismi durumu.* Burada $X$ bağlantılı ve indirgenmiştir. $f \in \Gamma(X, \mathcal{O}_X)$ olsun. Bu, bir $X \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$ $k$-morfizması verir. $\mathbb{P}^1_k$, $k$ üzerinde ayrılmış olduğundan, @prop:vlc-image gereğince $C$ görüntüsü kapalıdır. $\infty$'u içermez. Demek ki doğrunun tamamı değildir ve sonlu bir kapalı noktalar kümesidir. $X$ bağlantılı olduğundan ve boş olmadığından $C$, $\mathbb{A}^1_k$'nin yalnız bir $c$ kapalı noktasıdır. Kalan sınıfı cismi $k$'dir, dolayısıyla $c \in k$'dir. $f - c$ fonksiyonunun $X$'in her noktasındaki değeri $0$'dır. Her afin açık küme üzerinde nilpotenttir ve $X$ indirgenmiştir, dolayısıyla $f = c$'dir.

*Fonksiyonlar ve cisim genişlemeleri.* $k$ herhangi bir cisim, $K$, $k$'nin bir cebirsel kapanışı ve $X_K = X \times_k \operatorname{Spec} K$ olsun. $X$ şeması ayrılmış ve kuazi kompakttır. Demek ki kesişimleri afin olan $U_i$ afin açık kümeleriyle sonlu bir örtüsü vardır ve @eq:vlc-sections dizisi tamdır. Bu, $k$ üzerindeki vektör uzaylarının bir dizisidir ve $K \otimes_k {-}$ onun tamlığını korur. Tensör çarpımı sonlu çarpımlarla değişmelidir. Demek ki sonuç, $X_K$'nin $(U_i)_K$'lerle örtüsü için @eq:vlc-sections dizisidir ve
$$ K \otimes_k \Gamma(X, \mathcal{O}_X) = \Gamma(X_K, \mathcal{O}_{X_K}) . $$ {#eq:vlc-functions-base-change}

*Genel durum.* $X_K$ şeması $K$ üzerinde has, bağlantılı ve indirgenmiştir. İspatın ilk parçası gereğince @eq:vlc-functions-base-change eşitliğinin sağ tarafı $K$'dir. Demek ki $\Gamma(X, \mathcal{O}_X)$'in $k$ üzerindeki boyutu $1$'dir. $k$'nin $0$ olmayan görüntüsünü içerir. Demek ki $k$'ye eşittir.
:::

::: example ex:vlc-constants-fail (Her varsayım gereklidir)
1. $\operatorname{Spec}\mathbb{C}$, $\mathbb{R}$ üzerinde has, bağlantılı ve indirgenmiştir. Geometrik olarak bağlantılı değildir ve fonksiyonları $\mathbb{C}$'dir.
2. $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$ has ve geometrik olarak bağlantılıdır. İndirgenmiş değildir ve $\varepsilon$, $k$'de değildir.
3. $\mathbb{A}^1_k$ geometrik olarak bağlantılı ve geometrik olarak indirgenmiştir. Has değildir ve fonksiyonları $k[x]$'tir.
:::

::: check chk:vlc-proper
1. $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$ has mıdır? $\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$ has mıdır?
2. İki orijinli doğru $t$ ile $\mathbb{A}^1_k$'ye gider. Bu morfizmanın evrensel kapalı ve sonlu tipli olduğunu gösterin. @def:vlc-proper tanımının hangi koşulu bozulur?
3. $X$, $k$ üzerinde has ve bağlantılı olsun ve birden çok noktası olsun. $X$'in afin olmadığını gösterin.
4. @prop:vlc-constants ispatında, $X$'in $k$ üzerinde sonlu tipli olduğunu nerede kullanırız?
:::
