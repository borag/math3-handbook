---
title: "Ayrılmış morfizmalar"
source: content/G13-schemes/06-separated-and-proper/02-vlc-separated.md
source_hash: "af213d35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir doğrunun köşegeni

Afin doğrunun kendisiyle çarpımı $\operatorname{Spec} k[x, y]$ düzlemidir. $\{x = y\}$ köşegeni, $(x - y)$ idealiyle, onun içinde kapalıdır. Şimdi $X$, parçaları $U_1 = \operatorname{Spec} k[t]$ ve $U_2 = \operatorname{Spec} k[u]$ olan iki orijinli doğru olsun. $X \times_k X$ çarpımı dört $U_i \times_k U_j$ düzlemiyle örtülür. $U_1 \times_k U_2$'de köşegenin bir noktası, $X$'in hem $U_1$'de hem $U_2$'de bulunan bir noktasıdır. Demek ki orada köşegen, $(0, 0)$ noktası çıkarılmış $t = u$ doğrusudur (@fig:vlc-diagonal). Kapalı değildir. Eksik nokta, iki orijinin $(o_1, o_2)$ ikilisidir.

::: figure fig:vlc-diagonal {fig=g13-vlc-diagonal width=0.95}
İki orijinli doğrunun köşegeni, çarpımı örten dört düzlemde. $U_1 \times U_1$ ve $U_2 \times U_2$ düzlemlerinde kapalı bir doğrudur. $U_1 \times U_2$ ve $U_2 \times U_1$ düzlemlerinde $(o_1, o_2)$ ve $(o_2, o_1)$ ikilileri eksiktir. Bunlar iki içi boş çemberdir.
:::

Bir $X$ topolojik uzayı için köşegen, $X \times X$ çarpımında ancak ve ancak $X$ Hausdorff ise kapalıdır. Şemaların çarpımının çarpım topolojisinden daha çok kapalı kümesi vardır. Demek ki bu koşulu şemaların çarpımıyla tutabilir, iki noktayı ayıran açık kümeleri unutabiliriz.

## Köşegen bir daldırmadır

$f : X \to S$ bir morfizma, $p$ ve $q$ ise $X \times_S X$'in izdüşümleri olsun. @eq:fpr-diagonal ile verilen $\Delta_X = (\mathrm{id}_X, \mathrm{id}_X)$ morfizmasına $f$'nin **köşegen morfizma**sı (diagonal morphism) denir. $X$'in $U$ ve $V$ açık kümeleri için, $X \times_S X$'in $p^{-1}(U) \cap q^{-1}(V)$ açık alt şemasına $U \times_S V$ yazarız.

::: proposition prop:vlc-diagonal (Köşegen bir daldırmadır)
$f : X \to S$ şemaların bir morfizması olsun.

1. $X$'in $U$ ve $V$ açık kümeleri için $\Delta_X^{-1}(U \times_S V) = U \cap V$'dir.
2. $X \times_S X$'in öyle bir $O$ açık alt şeması vardır ki $\Delta_X$, bir $X \to O$ kapalı daldırması ile ardından $O$'nun kapsamasıdır. Demek ki $\Delta_X$ bir daldırmadır.
3. $\Delta_X$, ancak ve ancak $\Delta_X(X)$ kümesi $X \times_S X$'te kapalı ise bir kapalı daldırmadır.
:::

::: proof
1. Bir $x$ noktası, ancak ve ancak $p(\Delta_X(x)) = x$, $U$'da ve $q(\Delta_X(x)) = x$, $V$'de ise sol taraftadır.
2. $S$'nin bir $W = \operatorname{Spec} R$ afin açık kümesini ve $X$'in $f(U) \subseteq W$ olan bir $U = \operatorname{Spec} A$ afin açık kümesini alın. @thm:fpr-existence gereğince $U \times_S U = \operatorname{Spec}(A \otimes_R A)$'dır. 1\. madde gereğince bunun $\Delta_X$ altındaki ters görüntüsü $U$'dur. $U \to U \times_S U$ morfizması $A \otimes_R A \to A$, $a \otimes b \mapsto ab$ çarpmasından gelir. Bu örtendir, dolayısıyla $U \to U \times_S U$ bir kapalı daldırmadır. $O$, bütün bu $U \times_S U$ kümelerinin birleşimi olsun. $U$ kümeleri $X$'i örter, dolayısıyla $\Delta_X(X) \subseteq O$'dur. Bir morfizmanın kapalı daldırma olup olmadığı, hedefin bir açık örtüsü üzerinde test edilebilir. Demek ki $X \to O$ bir kapalı daldırmadır.
3. Bir kapalı daldırmanın görüntüsü kapalıdır. Tersine $\Delta_X(X)$ kapalı olsun. O zaman $O$ ile $\Delta_X(X)$'in tümleyeni $X \times_S X$'in bir açık örtüsünü oluşturur. 2\. madde gereğince morfizma $O$ üzerinde bir kapalı daldırmadır. Tümleyen üzerinde ise boş şemadan çıkan morfizmadır ve bu da bir kapalı daldırmadır.
:::

::: lean prop:vlc-diagonal
:::

::: definition def:vlc-separated (Ayrılmış morfizma)
Bir $f : X \to S$ morfizmasına, $\Delta_X : X \to X \times_S X$ köşegeni bir kapalı daldırma ise **ayrılmış morfizma** (separated morphism) denir. O zaman $X$'in *$S$ üzerinde ayrılmış* olduğunu da söyleriz. Bir şema, $\operatorname{Spec}\mathbb{Z}$ üzerinde ayrılmış ise *ayrılmıştır*.
:::

::: lean def:vlc-separated
:::

3\. madde gereğince bu, bir alt küme üzerinde bir koşuldur. $A \otimes_R A \to A$'nın çekirdeği $a \otimes 1 - 1 \otimes a$ elemanlarıyla üretilir. Gerçekten $\sum_i a_ib_i = 0$ ise $\sum_i a_i \otimes b_i = \sum_i (a_i \otimes 1)(1 \otimes b_i - b_i \otimes 1)$'dir. $x - y$ doğru için ne idiyse, bu elemanlar da köşegen için odur: köşegenin denklemleri.

## Afin parçalar üzerinde bir test

::: proposition prop:vlc-cover (Bir örtü üzerinde ayrılmışlık) {lean="none: the proof is long and is left to a later pass"}
$S = \operatorname{Spec} R$ ve $X = \bigcup_i U_i$, afin açık kümelerle bir örtü olsun. $X$, ancak ve ancak bütün $i$ ve $j$ için $U_i \cap U_j$ kesişimi afin ve
$$ \mathcal{O}_X(U_i) \otimes_R \mathcal{O}_X(U_j) \to \mathcal{O}_X(U_i \cap U_j) , \qquad a \otimes b \mapsto a|_{U_i \cap U_j} \, b|_{U_i \cap U_j} $$ {#eq:vlc-cover}
homomorfizması örten ise $S$ üzerinde ayrılmıştır.
:::

::: proof
$U_i \times_S U_j = \operatorname{Spec}(\mathcal{O}_X(U_i) \otimes_R \mathcal{O}_X(U_j))$ afin açık kümeleri $X \times_S X$'i örter ve $U_i \times_S U_j$'nin $\Delta_X$ altındaki ters görüntüsü $U_i \cap U_j$'dir. Demek ki $\Delta_X$, ancak ve ancak bütün $U_i \cap U_j \to U_i \times_S U_j$ morfizmaları kapalı daldırma ise bir kapalı daldırmadır. @thm:fpr-closed-affine gereğince bir afin şemaya giden bir morfizma, ancak ve ancak kaynağı afin ve halka homomorfizması örten ise bir kapalı daldırmadır.
:::

::: example ex:vlc-two-gluings (Aynı parçalar, iki sonuç)
$U_1 = \operatorname{Spec} k[t]$ ve $U_2 = \operatorname{Spec} k[u]$'yu $D(t)$ ve $D(u)$ boyunca yapıştırın.

1. $u = t$ ile iki orijinli doğruyu elde ederiz. $U_1$ ve $U_2$ için @eq:vlc-cover homomorfizması, $t \mapsto t$ ve $u \mapsto t$ olan $k[t] \otimes_k k[u] \to k[t, t^{-1}]$'dir. Görüntüsü $k[t]$'dir, dolayısıyla $X$, $k$ üzerinde ayrılmış değildir. Köşegenin $U_1 \times_k U_2$'deki kapanışını hesaplayalım. Köşegen üzerinde sıfır olan bir $g(t, u)$ polinomu $g(t, t) = 0$'ı sağlar, dolayısıyla $t - u$'nun bir katıdır. Demek ki kapanış $t = u$ doğrusunun tamamıdır ve $(o_1, o_2)$ ikilisini içerir.
2. $u = t^{-1}$ ile $\mathbb{P}^1_k$'yi elde ederiz. Şimdi $u \mapsto t^{-1}$'dir ve homomorfizma örtendir. Demek ki $\mathbb{P}^1_k$, $k$ üzerinde ayrılmıştır.
3. İki orijinli düzlem başka bir nedenle ayrılmış değildir. İki düzlemi delinmiş düzlemde kesişir ve bu afin değildir (@ex:schm-two-origins).
:::

::: proposition prop:vlc-examples (İlk ayrılmış morfizmalar)
1. Afin morfizmalar ayrılmıştır. Demek ki kapalı daldırmalar ve sonlu morfizmalar ayrılmıştır.
2. Daldırmalar ayrılmıştır.
3. Her $S$ şeması ve her $n \ge 0$ için $\mathbb{P}^n_S \to S$ morfizması ayrılmıştır.
:::

::: proof
$S = \bigcup_i S_i$ bir açık örtü ve $X_i$, $S_i$'nin $X$'teki ters görüntüsü olsun. $X_i \times_{S_i} X_i$ açık kümeleri $X \times_S X$'i örter ve $\Delta_X$, $\Delta_{X_i}$'ye kısıtlanır. Demek ki bir morfizma, $X_i \to S_i$ kısıtlamaları ayrılmış ise ayrılmıştır. $S = \operatorname{Spec} R$ olduğunu varsayabiliriz.

1. O zaman $X = \operatorname{Spec} A$ afindir ve @prop:vlc-cover yalnız bir üyesi olan örtüye uygulanır.
2. $X \to S$ bir daldırma ise, $S$'ye bileşkeleri aynı olan iki $T \to X$ morfizması eşittir. Demek ki $X \times_S X$'in özelliğini $X$'in kendisi taşır ve $\Delta_X$ bir izomorfizmadır.
3. $\mathbb{P}^n_R$'nin, @eq:schm-pieces içindeki $A_i = R[x_0/x_i, \dots, x_n/x_i]$ halkalarıyla $U_i$ afin açık kümelerinden oluşan örtüsünü alın. $i$ ve $j$ için kümelerin kesişimi afindir ve halkası, $x_j/x_i$'nin tersi eklenmiş $A_i$'dir (@eq:schm-overlap). Bu ters $x_i/x_j \in A_j$'dir. Demek ki halka, $A_i$ ve $A_j$'nin görüntüleriyle üretilir.
:::

::: lean prop:vlc-examples
:::

::: proposition prop:vlc-separated-rules (Ayrılmış morfizmalar için kurallar)
1. Ayrılmış morfizmalar hedefte yereldir. Taban değişimi altında ve bileşke altında korunurlar.
2. $f : X \to Y$ ve $g : Y \to S$ morfizmalar olsun. $g \circ f$ ayrılmış ise $f$ ayrılmıştır.
:::

::: proof
1. @prop:vlc-examples ispatı özelliğin hedefte yerel olduğunu gösterir. Bir $S' \to S$ morfizması ve $X' = X \times_S S'$ için $X' \times_{S'} X'$ şeması, değerleri $T$'de olan noktalardan gördüğünüz gibi, $(X \times_S X) \times_S S'$'dür. Demek ki $\Delta_{X'}$, $\Delta_X$'in taban değişimidir ve kapalı daldırmalar taban değişimi altında korunur (@prop:fpr-immersions). Bileşke @exr:vlc-composition alıştırmasıdır.
2. $X \times_Y X$'in $T$ değerli noktaları, $X \times_S X$'in $f \circ a = f \circ b$ olan $T$ değerli $(a, b)$ noktalarıdır. Demek ki $m : X \times_Y X \to X \times_S X$ morfizması, $\Delta_Y : Y \to Y \times_S Y$ daldırmasının taban değişimidir. Öyleyse bir daldırmadır ve birebirdir. $\Delta$, $f$'nin köşegeni olmak üzere, $g \circ f$'nin köşegeni $m \circ \Delta$'dır. Demek ki $\Delta(X)$, bir kapalı kümenin $m$ altındaki ters görüntüsüdür ve kapalıdır.
:::

::: lean prop:vlc-separated-rules
:::

Bu kurallar gereğince, bir $S$ afin şeması üzerindeki bir şema, ancak ve ancak $\operatorname{Spec}\mathbb{Z}$ üzerinde ayrılmış ise $S$ üzerinde ayrılmıştır. Demek ki afin bir taban için “ayrılmış” sözcüğünün tabanı anması gerekmez.

## Kuazi ayrılmış daha zayıf koşuldur

Bölüm 5, afin açık kümelerin ters görüntüleri kuazi ayrılmış şemalar ise $f$'ye kuazi ayrılmış der (@def:mph-quasi-compact). Köşegen bu adı açıklar.

::: proposition prop:vlc-quasi-separated (Kuazi ayrılmışlık ve köşegen)
Bir $f : X \to S$ morfizması, ancak ve ancak $\Delta_X : X \to X \times_S X$ kuazi kompakt ise kuazi ayrılmıştır. Demek ki ayrılmış morfizmalar kuazi ayrılmıştır.
:::

::: proof
$W \subseteq S$ ve $U, V \subseteq f^{-1}(W)$ afin açık kümeleriyle $U \times_S V$ kümeleri afindir ve $X \times_S X$'i örter. $U \times_S V$'nin $\Delta_X$ altındaki ters görüntüsü $U \cap V$'dir. $f$ kuazi ayrılmış ise bütün bu $U \cap V$'ler kuazi kompakttır ve @thm:mph-affine-local gereğince $\Delta_X$ kuazi kompakttır. Tersine $\Delta_X$ kuazi kompakt, $W \subseteq S$ afin ve açık, $P$ ve $Q$ ise $f^{-1}(W)$'nin kuazi kompakt açık alt kümeleri olsun. Bunlar $U_i$ ve $V_j$ afin açık kümelerinin sonlu birleşimleridir. Her $U_i \cap V_j$ bir afin açık kümenin ters görüntüsüdür, dolayısıyla kuazi kompakttır. Demek ki $P \cap Q$ kuazi kompakttır.

Bir kapalı daldırma @cor:fpr-closed-pieces gereğince afindir, dolayısıyla kuazi kompakttır. Bu, son iddiayı verir.
:::

::: lean prop:vlc-quasi-separated
:::

## G7'nin varyeteleri

$k$ cebirsel kapalı olsun. @thm:schm-varieties gereğince $k$ üzerinde sonlu tipli bir $Y$ indirgenmiş şeması, kapalı noktalarının kümesi olan bir $Y_0$ ön varyetesiyle aynı şeydir. G7'nin [[separated-prevariety|ayrılmış ön varyeteleri]], $Y_0 \times Y_0$'da köşegeni kapalı olanlardır (@def:vspc-variety).

::: proposition prop:vlc-g7 (İki tanım aynıdır) {lean="none: the statement compares with the definition of G7, a link that is left to a later pass"}
$k$ cebirsel kapalı bir cisim ve $Y$, $k$ üzerinde sonlu tipli bir indirgenmiş şema olsun. $Y$, ancak ve ancak $Y_0$ bir ayrılmış ön varyete ise $k$ üzerinde ayrılmıştır.
:::

Demek ki $Y \mapsto Y_0$ funktörü, $k$ üzerinde sonlu tipli indirgenmiş ayrılmış şemalar ile G7'nin varyeteleri arasında bir denklik verir. İspat @exr:vlc-g7 alıştırmasıdır. Ön varyetelerin @prop:vspc-products içindeki çarpımını $Y \times_k Y$ ile karşılaştırır. $Y \times_k Y$'nin kapalı noktaları, kapalı noktaların ikilileridir. $Y \times_k Y$'nin bir kapalı kümesi, kapalı noktalarıyla belirlenir (@lem:schm-closed-points).

::: check chk:vlc-separated
1. Afin şemalar arasındaki her morfizma neden ayrılmıştır?
2. $\mathbb{A}^1_k$'nin üç kopyasını orijinlerin tümleyenleri boyunca birim dönüşümle yapıştırın. Kaç nokta köşegenin kapanışında olup köşegenin üzerinde değildir?
3. $X \to S$, $X \to X \times_S X$ görüntüsü kapalı bir açık daldırma olacak biçimde bir morfizma olsun. $X \to S$ ayrılmış mıdır?
4. $S$ iki orijinli doğru olsun. $S \to S$ birim dönüşümü ayrılmış mıdır? $S \to \operatorname{Spec} k$ ayrılmış mıdır?
:::
