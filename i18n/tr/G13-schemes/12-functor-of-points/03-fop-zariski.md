---
title: "Zariski demetleri"
source: content/G13-schemes/12-functor-of-points/03-fop-zariski.md
source_hash: "88ddfe3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Noktalar yapışır

$F$, $S$-şemalarından kümelere giden bir kontravaryant funktör olsun. Bir $g : T' \to T$ morfizması ve $\xi \in F(T)$ için, $\xi$'nin görüntüsüne $g^\ast\xi \in F(T')$ yazarız; $g$ bir açık alt şemanın içermesi ise $\xi|_{T'}$ yazarız. Hangi $F$'ler $h_X$ biçimindedir? Koşullardan biri kolayca görülür. Morfizmalar yapışır, dolayısıyla $F(T)$'nin elemanları da yapışmalıdır (@fig:fop-sheaf).

::: definition def:fop-sheaf (Zariski demeti)
Her $T$ $S$-şeması ve her $T = \bigcup_i T_i$ açık örtüsü için aşağıdaki geçerliyse $F$ funktörüne **Zariski demeti** (Zariski sheaf) denir. Bütün $i, j$ için $\xi_i|_{T_i \cap T_j} = \xi_j|_{T_i \cap T_j}$ olan her $\xi_i \in F(T_i)$ ailesi için, bütün $i$'ler için $\xi|_{T_i} = \xi_i$ olan yalnız bir $\xi \in F(T)$ vardır.

$k$-cebirleri üzerindeki bir $G$ kovaryant funktörü, bir $A$ $k$-cebirinin birim idealini üreten bütün $a_1, \dots, a_r$'ler için aşağıdaki geçerliyse bir *Zariski demetidir*. $G(A) \to \prod_i G(A_{a_i})$ dönüşümü birebirdir. Görüntüsü, bütün $i, j$ için $G(A_{a_ia_j})$'de $\xi_i = \xi_j$ olan ailelerin kümesidir.
:::

::: lean def:fop-sheaf
:::

Demek ki $F$, her $T$ şeması üzerinde bir demettir ve bu demetler uyumludur. Boş şema ve boş örtü için koşul, $F(\varnothing)$'nin yalnız bir elemanı olduğunu söyler. Sıfır halkası için $r = 0$ alırız.

::: figure fig:fop-sheaf {fig=g13-fop-sheaf width=0.95}
$F$'nin, $T$'nin üç açık kümesi üzerindeki, ortak kısımlarda uyuşan elemanları. Parçalar birbirinden ayrı görünsün diye farklı yüksekliklerde çizilmiştir. $F$ bir Zariski demeti ise bunlar, $T$ üzerindeki yalnız bir elemanın kısıtlamalarıdır.
:::

::: proposition prop:fop-sheaf (Noktalar yapışır) {lean="none: this library has part 1 only for schemes over the integers, and not part 2"}
1. Bir $X$ $S$-şeması için $h_X$ funktörü bir Zariski demetidir. $S = \operatorname{Spec} k$ ise $A \mapsto X(A)$, $k$-cebirleri üzerinde bir Zariski demetidir.
2. $u : F \to G$, $S$-şemaları üzerindeki Zariski demetlerinin bir doğal dönüşümü olsun. $u$, bütün $T$ afin şemaları için $T$ üzerinde birebir örten ise bütün $T$'ler için birebir örtendir.
:::

::: proof
1. Birinci ifade @prop:lrs-glue-morphisms önermesidir: $T_i \to X$ morfizmaları yalnız bir $T \to X$ morfizmasına yapışır ve bu, $S$'ye giden morfizmalara uyar. İkincisi için $T = \operatorname{Spec} A$ ve $T_i = D(a_i)$ alın. Bu kümeler $T$'yi ancak ve ancak $a_i$'ler birim ideali üretiyorsa örter ve $D(a_i) \cap D(a_j) = D(a_ia_j)$'dir.
2. *Birebir.* $\xi, \xi' \in F(T)$'nin görüntüleri aynı olsun. $T$'nin her afin açık kümesi üzerinde eşittirler ve bu kümeler $T$'yi örter. Demek ki $\xi = \xi'$'dür. *Örten.* $\eta \in G(T)$ olsun. Her $V \subseteq T$ afin açık kümesi için $u(\xi_V) = \eta|_V$ olan yalnız bir $\xi_V \in F(V)$ vardır. Biriciklik gereğince, afin $W \subseteq V$ için $\xi_V|_W = \xi_W$'dir. $W \subseteq V \cap V'$ afin açık kümeleri $V \cap V'$'yü örter, dolayısıyla $\xi_V$ ve $\xi_{V'}$ orada uyuşur. Demek ki $\xi_V$'ler bir $\xi \in F(T)$'ye yapışır. $u(\xi)$ ve $\eta$ elemanları her $V$ üzerinde uyuşur, dolayısıyla eşittir.
:::

2\. maddedeki akıl yürütme gereğince, Zariski demetlerinin afin şemalar üzerindeki bir izomorfizması bütün $S$-şemalarına genişler. Demek ki böyle bir demet, afin şemalar üzerindeki değerleriyle ve bunların dönüşümleriyle belirlenir. Bir funktörü bütün şemalar üzerinde tanımlayıp halkalarla hesap yapabiliriz.

::: example ex:fop-not-sheaf (Tersinir eleman çarpanı farkıyla vektörler yapışmaz)
Bir $T$ şeması için $P(T)$, $\Gamma(T, \mathcal{O}_T)^2$'deki, $T$'nin her noktasında $a, b$'den biri tersinir olan $(a, b)$ ikililerinin, $\Gamma(T, \mathcal{O}_T)$'nin tersinir elemanlarıyla çarpma farkıyla alınan kümesi olsun. Bu, projektif doğruya benzer. $B = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ ve $\bar{w} = 1 - \sqrt{-5}$ olsun. @exr:schm-class-group gereğince $(2, w)$'nin $D(2)$ üzerindeki sınıfı ile $(\bar{w}, 3)$'ün $D(3)$ üzerindeki sınıfı $D(6)$ üzerinde uyuşur ve $P(\operatorname{Spec} B)$'nin hiçbir elemanının kısıtlamaları bu ikisi değildir. Demek ki $P$ bir Zariski demeti değildir ve bir şemanın funktörü değildir.
:::

## Açık parçalar

İkinci koşul, $F$'nin şemaların funktörleriyle örtüldüğünü söyler. Bunun için, bir uzay bilmeden, açık alt funktörlere ihtiyacımız vardır.

::: definition def:fop-open-subfunctor (Açık alt funktör) {lean="none: the definition is left to a later pass, with the results that use it"}
Bir $F' \subseteq F$ *alt funktörü* her $T$ için bir $F'(T) \subseteq F(T)$ alt kümesi verir; burada her $g : T' \to T$ için $g^\ast$, $F'(T)$'yi $F'(T')$'nün içine gönderir. Her $T$ ve her $\xi \in F(T)$ için şu özelliği taşıyan bir $T_\xi \subseteq T$ açık kümesi varsa $F'$'ye **açık alt funktör** (open subfunctor) denir: her $g : T' \to T$ $S$-morfizması için
$$ g^\ast\xi \in F'(T') \iff g(T') \subseteq T_\xi . $$ {#eq:fop-open-subfunctor}
Her $T$ ve $\xi \in F(T)$ için $F_i$'lere ait olan açık kümeler $T$'yi örtüyorsa, $F_i$ açık alt funktörleri $F$'yi *örter*.
:::

Demek ki $T_\xi$, üzerinde $\xi$'nin $F'$'de olduğu en büyük açık kümedir ve $T$'ye giden bütün morfizmaları da test eder. $F = h_X$ ve bir $U \subseteq X$ açık alt şeması için $h_U$ funktörü bir açık alt funktördür. Burada $\xi$ bir $T \to X$ morfizmasıdır ve $T_\xi = \xi^{-1}(U)$'dur.

::: lemma lem:fop-field-test (Cisimler bir örtüyü test eder) {lean="none: the proof is long and is left to a later pass"}
$F_i$'ler $F$'nin açık alt funktörleri olsun. Bunlar $F$'yi, ancak ve ancak bir $\operatorname{Spec} K \to S$ morfizması olan her $K$ cismi için $F(K) = \bigcup_i F_i(K)$ ise örter.
:::

::: proof
Cisimler üzerindeki koşul geçerli olsun. $\xi \in F(T)$ ve $t \in T$ olsun. $\xi$'nin $\operatorname{Spec}\kappa(t) \to T$ (@prop:schm-points) boyunca geri çekmesi bir $i$ için $F_i(\kappa(t))$'dedir. @eq:fop-open-subfunctor gereğince $t$ noktası $F_i$'nin açık kümesindedir. Tersine, $F_i$'ler $F$'yi örtüyorsa $T = \operatorname{Spec} K$ alın. Bunun yalnız bir noktası vardır, dolayısıyla açık kümelerden biri $T$'dir.
:::

Bu, @pit:fop-fields ile çelişmez. $F_i$'ler açıktır ve cisimler ancak o zaman karar verir.

## Teorem

F6'daki gibi, bir $X$ $S$-şeması için $h_X$'e izomorf ise $F$'ye [[representable-functor|temsil edilebilir]] deriz. Buna denk olarak bir $\xi \in F(X)$ evrensel elemanı vardır: her $T$ ve $\eta \in F(T)$ için $g^\ast\xi = \eta$ olan yalnız bir $g : T \to X$ vardır (@prop:yon-universal). @fig:fop-open-cover sıradaki teoremin ispatını gösterir.

::: theorem thm:fop-representable (Şemalarla bir örtüsü olan funktörler) {lean="none: this library has it only for schemes over the integers, not over a general base"}
$F$, $S$-şemaları üzerinde bir Zariski demeti ve $F_i$'ler ($i \in I$), $F$'yi örten açık alt funktörler olsun. Her $F_i$ bir $X_i$ $S$-şemasıyla temsil ediliyorsa $F$ bir $X$ $S$-şemasıyla temsil edilir. $X_i$'ler $X$'in, $X$'i örten açık alt şemalarıdır ve $X_i \cap X_j$, $F_i \cap F_j$ alt funktörünü temsil eder.
:::

::: figure fig:fop-open-cover {fig=g13-fop-open-cover width=0.95}
İspatın iki yarısı. Solda: $X_i$ parçaları, $F_i \cap F_j$'yi temsil eden $U_{ij}$ açık kümeleri boyunca yapıştırılır. Sağda: $T$ üzerindeki bir $\eta$ elemanı $T$'yi $T_i$ açık kümelerine ayırır ve bunların her birinin $X_i$'ye bir morfizması vardır.
:::

::: proof
*Yapıştırma verisi.* $\xi_i \in F_i(X_i)$ evrensel ve $U_{ij} \subseteq X_i$, $\xi_i$'ye ve $F_j$ açık alt funktörüne ait açık küme olsun. $g : T \to X_i$ morfizmaları $F_i(T)$'nin $g^\ast\xi_i$ elemanlarına karşılık gelir ve @eq:fop-open-subfunctor gereğince $g(T) \subseteq U_{ij}$ olanlar $F_i(T) \cap F_j(T)$'ye karşılık gelir. Demek ki $U_{ij}$, $\xi_i|_{U_{ij}}$ ile birlikte, $F_i \cap F_j$'yi temsil eder; $U_{ji}$ de $\xi_j|_{U_{ji}}$ ile birlikte onu temsil eder. Biriciklik (@thm:yon-unique) gereğince şu koşulu sağlayan yalnız bir izomorfizma vardır:
$$ \varphi_{ij} : U_{ij} \to U_{ji} \quad\text{öyle ki}\quad \varphi_{ij}^\ast\xi_j = \xi_i|_{U_{ij}} . $$ {#eq:fop-transition}
Bir $g : T \to U_{ij}$ morfizması, ancak ve ancak $g^\ast\xi_i = (\varphi_{ij} \circ g)^\ast\xi_j$, $F_l(T)$'de ise, dolayısıyla ancak ve ancak $\varphi_{ij} \circ g$, $U_{jl}$'nin içine düşüyorsa $U_{il}$'nin içine düşer. Demek ki $\varphi_{ij}$, $U_{ij} \cap U_{il}$'yi $U_{ji} \cap U_{jl}$'nin üzerine gönderir. Bu küme üzerinde $\varphi_{jl} \circ \varphi_{ij}$ ve $\varphi_{il}$'nin ikisi de $\xi_l$'yi $\xi_i$'ye geri çeker ve $X_l$'ye giden bir morfizma bununla belirlenir. Demek ki bunlar eşittir. Ayrıca $\varphi_{ii}$, $U_{ii} = X_i$'nin birim dönüşümüdür. @thm:schm-glue gereğince $X_i$'ler, $X$'te $X_i \cap X_j = U_{ij}$ olan bir $X$ şemasına yapışır ve $X_i \to S$ morfizmaları da yapışır.

*Elemanlardan morfizmalara.* $\eta \in F(T)$ ve $T_i \subseteq T$, $\eta$'ya ve $F_i$'ye ait açık küme olsun. $T_i$'ler $T$'yi örter. $g_i^\ast\xi_i = \eta|_{T_i}$ olan yalnız bir $g_i : T_i \to X_i$ vardır. $T_i \cap T_j$ üzerinde $g_i$ morfizması $U_{ij}$'nin içine düşer ve $\varphi_{ij} \circ g_i$ ile $g_j$'nin ikisi de $\xi_j$'yi $\eta$'ya geri çeker. Demek ki bunlar eşittir ve $g_i$ ile $g_j$, $X$'e giden morfizmalar olarak uyuşur. Bir $\Psi(\eta) : T \to X$ morfizmasına yapışırlar. $T' \to T$ için $T_i$'lerin ters görüntüleri, $\eta$'nın geri çekmesinin açık kümeleridir, dolayısıyla $\Psi$, $T$'de doğaldır.

*$X_i$'nin ters görüntüsü.* $g = \Psi(\eta)$, $g(t) \in X_i$ olan $t \in T$ ve $t \in T_j$ olsun. O zaman $g_j(t) \in U_{ji}$'dir, dolayısıyla $\xi_j$'nin $\operatorname{Spec}\kappa(t)$'ye geri çekmesi $F_i$'dedir. Bu aynı zamanda $\eta$'nın geri çekmesidir. Demek ki $t \in T_i$ ve $g^{-1}(X_i) = T_i$'dir.

*$\Psi$ birebir örtendir.* $g : T \to X$ herhangi bir morfizma, $T_i = g^{-1}(X_i)$ ve $g_i : T_i \to X_i$ kısıtlama olsun. İddiamız şudur:
$$ \Psi(\eta) = g \iff \eta|_{T_i} = g_i^\ast\xi_i \ \text{ bütün değerler için: } i . $$ {#eq:fop-glue-element}
$\Psi(\eta) = g$ ise, son adım gereğince $\eta$'nın açık kümeleri $T_i$'lerdir ve sağ taraf $\Psi(\eta)$'nın tanımıdır. Sağ taraf geçerliyse $\eta|_{T_i} \in F_i(T_i)$'dir. Demek ki $T_i$, $\eta$'nın ve $F_i$'nin açık kümesinin içindedir ve $\Psi(\eta)$ orada $X_i$'ye giden, $\xi_i$'yi $\eta$'ya geri çeken morfizmadır. Bu, $g_i$'dir.

$g_i^\ast\xi_i$ elemanları ortak kısımlarda uyuşur. Orada $g_j = \varphi_{ij} \circ g_i$'dir, dolayısıyla @eq:fop-transition gereğince $g_j^\ast\xi_j = g_i^\ast\varphi_{ij}^\ast\xi_j = g_i^\ast\xi_i$'dir. $F$ bir Zariski demeti olduğundan, @eq:fop-glue-element içindeki gibi yalnız bir $\eta$ vardır. Demek ki $\Psi : F \to h_X$ bir izomorfizmadır.
:::

Demet özelliği yalnızca son satırlarda geçer. O olmadan da bir $X$ şeması ve bir $\Psi$ dönüşümü elde ederiz. @ex:fop-not-sheaf örneğinin $P$ funktörü için “$a$ tersinirdir” ve “$b$ tersinirdir” koşulları, $P$'yi örten iki açık alt funktör verir. Bunların her biri, $b/a$ ya da $a/b$ koordinatıyla, $\mathbb{A}^1$ ile temsil edilir. Yapıştırılan şema $\mathbb{P}^1$'dir, ama $\Psi : P(\operatorname{Spec} B) \to \mathbb{P}^1(B)$ örten değildir.

::: corollary cor:fop-local-base (Tabanın parçaları üzerinde temsil edilebilir) {lean="none: the proof is long and is left to a later pass"}
$F$, $S$-şemaları üzerinde bir Zariski demeti ve $S = \bigcup_i S_i$ bir açık örtü olsun. Her $i$ için $F$'nin $S_i$-şemalarına kısıtlaması temsil edilebilir ise $F$ temsil edilebilirdir.
:::

::: proof
$T \to S$, $S_i$'nin içine düşüyorsa $F_i(T) = F(T)$, düşmüyorsa $F_i(T) = \varnothing$ olsun. $\xi \in F(T)$ için $F_i$'nin açık kümesi $S_i$'nin $T$'deki ters görüntüsüdür. Demek ki $F_i$'ler $F$'yi örten açık alt funktörlerdir. $F$'nin kısıtlamasını temsil eden bir $S_i$-şeması, bir $S$-şeması olarak $F_i$'yi temsil eder. Şimdi @thm:fop-representable teoremini kullanın.
:::

::: check chk:fop-zariski
1. $F(T)$, $T$ uzayından $\{ 0, 1 \}$'e giden sabit dönüşümlerin kümesi olsun. $F$'nin bir Zariski demeti olmadığını hangi örtü gösterir?
2. $F = \mathbb{A}^1$ ve $F'(T)$, $\Gamma(T, \mathcal{O}_T)$'nin tersinir elemanlarının kümesi olsun. $\xi \in \Gamma(T, \mathcal{O}_T)$ için $T_\xi$ nedir?
3. $F'' \subseteq \mathbb{A}^1$, $F''(T) = \{ 0 \}$ olan alt funktör olsun. Her $K$ cismi için $F'(K) \cup F''(K) = F(K)$ olduğunu gösterin. $F'$ ve $F''$ neden $F$'yi örtmez?
:::
