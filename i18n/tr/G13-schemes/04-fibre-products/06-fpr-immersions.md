---
title: "Daldırmalar"
source: content/G13-schemes/04-fibre-products/06-fpr-immersions.md
source_hash: "dc3636be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Açık ve kapalı daldırmalar

Bir şemanın açık bir alt kümesi yalnız bir biçimde bir şemadır. Kapalı bir alt küme farklıdır: bir doğrunun $x = 0$ noktası üzerinde $k[x]/(x)$, $k[x]/(x^2)$, $k[x]/(x^3)$ ve benzeri halkalar vardır. Demek ki bir şemanın kapalı bir parçası, verinin bir kısmı olarak bir fonksiyon demeti gerektirir.

::: definition def:fpr-immersions (Daldırmalar)
$i : Z \to X$ şemaların bir morfizması olsun.

1. $i$, $Z$'den $X$'in bir açık alt şeması üzerine bir izomorfizma ise bir **şemaların açık daldırması**dır (open immersion of schemes).
2. $i(Z)$, $X$'te kapalıysa, $i : Z \to i(Z)$ dönüşümü bir homeomorfizma ise ve $\mathcal{O}_X \to i_*\mathcal{O}_Z$ demet homomorfizması örten ise $i$ bir **şemaların kapalı daldırması**dır (closed immersion of schemes).
3. $i$, bir $Z \to U$ kapalı daldırması ile onun ardından gelen bir $U \to X$ açık daldırmasının bileşkesi ise bir **şemaların daldırması**dır (immersion of schemes).

$X$'in bir **kapalı alt şema**sı (closed subscheme), bir $i : Z \to X$ kapalı daldırmasıdır. Bir $u$ izomorfizması için $i' = i \circ u$ ise $i$ ve $i'$ kapalı daldırmaları aynı kapalı alt şemayı verir.
:::

::: lean def:fpr-immersions
:::

Demetlerin bir homomorfizması, bütün saplar üzerinde örten olduğunda örtendir. $i : Z \to i(Z)$, kapalı bir küme üzerine bir homeomorfizma olsun. $i_*\mathcal{O}_Z$'nin $x = i(z)$'deki sapı $\mathcal{O}_{Z, z}$'dir ve $i(Z)$'nin dışındaki bir noktadaki sapı $0$'dır. Demek ki 2. koşulun üçüncü kısmı, her $z \in Z$ için $\mathcal{O}_{X, i(z)} \to \mathcal{O}_{Z, z}$'nin örten olduğunu söyler. Özel olarak $z$ ve $i(z)$'nin kalan sınıfı cismi aynıdır.

Bir açık ya da kapalı daldırmanın koşulları $X$'in bir açık örtüsünün üyeleri üzerinde test edilebilir. $X = \bigcup_j U_j$ ise ve her $i^{-1}(U_j) \to U_j$ bir kapalı daldırma ise $i$ de öyledir. Bu doğrudur, çünkü “kapalı”, “görüntü üzerine homeomorfizma” ve saplar üzerindeki koşul $X$ üzerinde yereldir.

::: pitfall pit:fpr-surjective-sheaf (Saplar üzerinde örten)
Bir kapalı daldırma global fonksiyonlar üzerinde örten olmak zorunda değildir. $Z$, $\mathcal{O}(Z) = k \times k$ ile, $\mathbb{P}^1_k$'nin $0$ ve $\infty$ kapalı noktalarının birleşimi olsun. $\mathbb{P}^1_k$ üzerindeki global fonksiyonlar yalnızca sabitlerdir, dolayısıyla $k \to k \times k$ örten değildir. Afin bir $X$ için sıradaki teorem bunu dışlar.
:::

## Bir afin şemanın kapalı alt şemaları

::: theorem thm:fpr-closed-affine (Bir afin şemanın kapalı alt şemaları) {lean="none: the proof is long and is left to a later pass"}
$X = \operatorname{Spec} A$ olsun.

1. $A$'nın her $I$ ideali için $\operatorname{Spec} A/I \to X$ morfizması, görüntüsü $V(I)$ olan bir kapalı daldırmadır.
2. $i : Z \to X$ bir kapalı daldırma olsun. O zaman $Z$ afindir ve $A \to \Gamma(Z, \mathcal{O}_Z)$ örtendir. Çekirdeği $I$ olmak üzere, kapalı alt şema olarak $Z = \operatorname{Spec} A/I$'dır.
3. Demek ki $I \mapsto \operatorname{Spec} A/I$, $A$'nın ideallerinden $X$'in kapalı alt şemalarına bir birebir eşlemedir. $\operatorname{Spec} A/J \to X$ morfizması, ancak ve ancak $I \subseteq J$ ise $\operatorname{Spec} A/I$ üzerinden çarpanlanır.
:::

$I = A$ ideali boş şemaya, $I = (0)$ ise $X$'e aittir.

::: proof
1. @prop:aff-closed önermesinin 1. maddesi gereğince dönüşüm $V(I)$ kapalı kümesi üzerine bir homeomorfizmadır. Bir $\mathfrak{p} \in V(I)$ asalındaki saplar üzerindeki homomorfizma, örten olan $A_{\mathfrak{p}} \to A_{\mathfrak{p}}/IA_{\mathfrak{p}}$'dir.
2. $B = \Gamma(Z, \mathcal{O}_Z)$ ve $\varphi : A \to B$, $i$'nin homomorfizması olsun. @eq:aff-preimage gereğince $g \in A$ için $i^{-1}(D(g)) = Z_{\varphi(g)}$'dir.

   *$Z_{\varphi(g)}$ biçiminde afin parçalar.* $x \in X$ olsun. $x \in D(g)$ ve $Z_{\varphi(g)}$ afin olan bir $g \in A$ arıyoruz. $x \notin i(Z)$ ise $x$ çevresinde, $i(Z)$ kapalı kümesiyle kesişmeyen bir $D(g)$ temel açık kümesi vardır. O zaman $Z_{\varphi(g)} = \varnothing$'dir; bu, sıfır halkasının afin şemasıdır. $x = i(z)$ ise $z$'nin $Z$'de bir $W$ afin açık komşuluğunu alın. $i$, görüntüsü üzerine bir homeomorfizma olduğundan, $X$'in bir $O$ açık kümesi için $i(W) = i(Z) \cap O$'dur. $x \in D(g) \subseteq O$ olan bir $g$ alın. O zaman $Z_{\varphi(g)} = i^{-1}(D(g)) \subseteq W$'dir. Demek ki $Z_{\varphi(g)}$, $\varphi(g)|_W$ fonksiyonunun $W$ afin şemasındaki temel açık kümesidir ve afindir.

   *$Z$ şeması afindir.* Birinci adımın $D(g)$ kümeleri $X$'i örter ve $X$ kuazi kompakttır (@prop:prsp-quasi-compact). Demek ki bunların sonlu sayıda olanı, $D(g_1), \dots, D(g_n)$, $X$'i örter. O zaman $g_1, \dots, g_n$, $A$ idealini üretir. $\varphi(g_1), \dots, \varphi(g_n)$ elemanları $B$ idealini üretir, çünkü $\varphi$ bir $1 = \sum_j c_jg_j$ eşitliğini $B$'de böyle bir eşitliğe gönderir. $Z_{\varphi(g_j)}$ kümeleri afindir. @thm:schm-affine-criterion gereğince $Z$ afindir, dolayısıyla $Z = \operatorname{Spec} B$'dir.

   *$\varphi$ homomorfizması örtendir.* @prop:lclz-exact-local gereğince, $A$'nın her $\mathfrak{p}$ asalı için $A_{\mathfrak{p}} \to B_{\mathfrak{p}} = B \otimes_A A_{\mathfrak{p}}$'nin örten olması yeter. $B_{\mathfrak{p}}$'nin asalları, $B$'nin $\varphi^{-1}(\mathfrak{q}') \subseteq \mathfrak{p}$ olan $\mathfrak{q}'$ asallarıdır. Bu koşul, $\mathfrak{p}$'nin $i(\mathfrak{q}')$ noktasının kapanışında olduğunu söyler. $\mathfrak{p} \notin i(Z)$ ise böyle bir $\mathfrak{q}'$ yoktur, çünkü $i(Z)$ kapalıdır. Demek ki $B_{\mathfrak{p}} = 0$'dır. $\mathfrak{p} = i(\mathfrak{q})$ ise $\mathfrak{q}$, $\mathfrak{q}'$'nün kapanışındadır, çünkü $i$, $i(Z)$ üzerine bir homeomorfizmadır. Demek ki $\mathfrak{q}' \subseteq \mathfrak{q}$'dur. Buradan $B_{\mathfrak{p}}$'nin, içinde $B \setminus \mathfrak{q}$'nun elemanlarının tersinir olduğu bir yerel halka olduğu ve $B_{\mathfrak{p}} = B_{\mathfrak{q}}$ olduğu çıkar. $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ homomorfizması, $i$'nin saplar üzerindeki, örten olan homomorfizmasıdır.

   Demek ki $\varphi$ bir $A/I \to B$ izomorfizması verir ve $\operatorname{Spec} B \to \operatorname{Spec} A/I$, $X$ üzerinde bir izomorfizmadır.
3. Madde 2 gereğince her kapalı alt şema bir idealden gelir. @prop:aff-closed önermesinin 4. maddesi, çarpanlanma üzerine olan iddiadır. $I$ ve $J$ aynı kapalı alt şemayı verirse $I \subseteq J$ ve $J \subseteq I$'dır.
:::

@fig:fpr-closed, tek bir doğrunun kapalı alt şemalarını gösterir. Bir $k$ cismi üzerindeki bir doğru için $(0)$'dan başka idealler, monik bir $F$ ile $(F)$ idealleridir. Demek ki doğrunun tamamı olmayan kapalı alt şemalar, her noktada bir katlılıkla birlikte, kapalı noktaların sonlu kümeleridir. Birden çok değişkende daha fazlası vardır: $k[x, y]$'nin $(x, y^2)$ ve $(x^2, xy, y^2)$ ideallerinin sıfır kümesi $(x, y)$'ninkiyle aynıdır.

::: figure fig:fpr-closed {fig=g13-fpr-closed width=0.95}
$\operatorname{Spec} k[x]$ doğrusunun kapalı alt şemaları ve idealleri. Daha büyük bir ideal daha küçük bir alt şema verir. Bir noktanın çevresindeki bir disk bir katlılığı gösterir.
:::

::: corollary cor:fpr-closed-pieces (Afin parçalar üzerinde kapalı alt şemalar) {lean="none: the proof is long and is left to a later pass"}
$i : Z \to X$ bir kapalı daldırma ve $U = \operatorname{Spec} A$, $X$'in bir afin açık kümesi olsun. O zaman $A$'nın bir $I$ ideali için $i^{-1}(U) = \operatorname{Spec} A/I$'dır. Özel olarak $i^{-1}(U)$ afindir. Bir $g : T \to X$ morfizması $i$ üzerinden en çok bir biçimde çarpanlanır.
:::

::: proof
$i^{-1}(U) \to U$ kısıtlaması bir kapalı daldırmadır ve @thm:fpr-closed-affine uygulanır. Son cümle için $h, h' : T \to Z$, $i \circ h = i \circ h' = g$ olan morfizmalar olsun. @prop:aff-closed önermesinin 3. maddesi gereğince $g^{-1}(U)$ üzerinde eşittirler ve $g^{-1}(U)$ kümeleri $T$'yi örter.
:::

## Bileşke ve taban değişimi

::: proposition prop:fpr-immersions (Bileşke ve taban değişimi altında daldırmalar)
1. İki kapalı daldırmanın bileşkesi bir kapalı daldırmadır. Bir kapalı daldırmanın taban değişimi bir kapalı daldırmadır.
2. Aynısı açık daldırmalar için ve daldırmalar için de geçerlidir.
3. Bir açık daldırma ile onun ardından gelen bir kapalı daldırmanın bileşkesi bir daldırmadır.
:::

::: proof
1. *Bileşke.* $Z \to Y \to X$ ve $X$'in bir $\operatorname{Spec} A$ afin açık kümesi için $Y$'deki ve $Z$'deki ters görüntüler, $I \subseteq J$ ile $\operatorname{Spec} A/I$ ve $\operatorname{Spec} A/J$'dir. Demek ki bileşke, $X$'in bir afin örtüsünün üyeleri üzerinde bir kapalı daldırmadır.

   *Taban değişimi.* $i : Z \to X$ bir kapalı daldırma ve $g : X' \to X$ olsun. $X$'in $U = \operatorname{Spec} A$ ve $X'$'nün $U' = \operatorname{Spec} A'$ afin açık kümelerini $g(U') \subseteq U$ olacak biçimde alın. $i^{-1}(U) = \operatorname{Spec} A/I$ olsun. @lem:fpr-open ve @lem:fpr-affine gereğince $U'$'nün $Z \times_X X'$'deki ters görüntüsü $A/I \otimes_A A' = A'/IA'$'nün spektrumudur. Demek ki $U'$'nün bir kapalı alt şemasıdır. $U'$ kümeleri $X'$'yü örter.
2. Açık daldırmalar için bileşke tanımdan açıktır, taban değişimi ise @ex:fpr-open-intersection örneğindedir. Bir $Z \to U \to X$ daldırmasının taban değişimi $Z' \to g^{-1}(U) \to X'$'dür; bu, bir kapalı daldırma ve onun ardından gelen bir açık daldırmadır. Daldırmaların bileşkesi için 3. madde gerekir.
3. $V \to Z$ bir açık daldırma ve $Z \to X$ bir kapalı daldırma olsun. $Z$'nin topolojisi $X$'in bir alt kümesinin topolojisi olduğundan, $V = Z \cap O$ olan bir $O \subseteq X$ açık kümesi vardır. O zaman $V \to O$, $Z \to X$'in $O$'ya taban değişimidir, dolayısıyla bir kapalı daldırmadır. Ardından $O \to X$ açık daldırması gelir.

*Madde 2, daldırmaların bileşkesi.* $Y \to V \to Z \to U \to X$ sırasıyla kapalı, açık, kapalı ve açık olsun. 3. madde gereğince $V \to Z \to U$'nun yerine, önce kapalı sonra açık olan $V \to O \to U$'yu koyabiliriz. Şimdi $Y \to V \to O$ bir kapalı daldırma ve $O \to U \to X$ bir açık daldırmadır.
:::

::: lean prop:fpr-immersions
:::

Bir daldırmanın tanımındaki sıra önemlidir. 3. madde gereğince öteki sıra da daldırmalar verir. Ama bazı daldırmalar, bir açık daldırma ve onun ardından gelen bir kapalı daldırma biçiminde değildir. Stacks Project'te, Noether olmayan bir $X$ şemasında indirgenmiş olmayan bir $Z$ ile bir karşı örnek vardır [@stacksproject2026, Tag 01QW]. @sec:fpr-reduced kısmında, $Z$ indirgenmiş olduğunda iki sıranın uyuştuğunu görürüz.

## Kesişimler

::: definition def:fpr-intersection (Kapalı alt şemaların kesişimi) {lean="none: the definition is left to a later pass, with the results that use it"}
$Z$ ve $Z'$, $X$'in kapalı alt şemaları olsun. Bunların **şema anlamında kesişim**i (scheme-theoretic intersection) $Z \cap Z' = Z \times_X Z'$'dür.
:::

@prop:fpr-immersions gereğince $Z \times_X Z' \to Z' \to X$ morfizmaları onu $X$'in bir kapalı alt şeması yapar. $X$'e giden bir morfizma, ancak ve ancak $Z$ üzerinden ve $Z'$ üzerinden çarpanlanıyorsa $Z \cap Z'$ üzerinden çarpanlanır. @prop:fpr-points gereğince altta yatan kümesi iki kümenin kesişimidir. Afin parçalar üzerinde iki idealin toplamıyla verilir (@exr:fpr-sum-ideals).

::: example ex:fpr-conic-lines (Bir konik ve bir noktadan geçen doğrular)
$k$ bir cisim olsun. Denklemi $x^2 = yz$ olan $Q$ koniği ve $c \in k$ için denklemi $y = cz$ olan $L_c$ doğrusu, $\mathbb{P}^2_k$'nin kapalı alt şemalarıdır. Üç afin parçanın her birinde bir koordinat $1$'dir ve denklem bir ideal üretir. Bir ortak kısımda böyle iki denklem bir tersinir eleman çarpanı farkıyla aynıdır, dolayısıyla idealler orada uyuşur. Parçalar, sonraki kısımdaki @lem:fpr-ideals ispatındaki gibi, tek bir kapalı alt şemaya yapışır. $z = 1$ parçası üzerinde idealleri $(y - x^2)$ ve $(y - c)$'dir. İkisinin de üzerinde olan ve $z = 0$ olan bir nokta için $x^2 = 0$ ve $y = 0$'dır, dolayısıyla böyle bir nokta yoktur. Buradan şu çıkar:
$$ Q \cap L_c = \operatorname{Spec} k[x]/(x^2 - c) . $$ {#eq:fpr-conic-line}
Bütün $L_c$ doğruları, $Q$ üzerinde olmayan $(1 : 0 : 0)$ noktasından geçer. $k = \mathbb{R}$ ve $c > 0$ için kesişimin iki noktası vardır, $c < 0$ için ise kesişim, kalan sınıfı cismi $\mathbb{C}$ olan tek bir noktadır. $L_0$ doğrusu bir teğet doğrudur ve $Q \cap L_0 = \operatorname{Spec} k[x]/(x^2)$ bunu hatırlar (@fig:fpr-nonreduced-intersection). @eq:fpr-conic-line içindeki halkanın boyutu bütün durumlarda $2$'dir. Bu, teğetler için özel bir kural olmadan, Bézout teoreminin $2 \cdot 1$ sayısıdır.
:::

::: figure fig:fpr-nonreduced-intersection {fig=g13-fpr-nonreduced-intersection width=0.95}
$z = 1$ parçasındaki $y = x^2$ koniği ve $y = 1$, $y = 0$ ve $y = -1$ doğruları. Kesişimler iki nokta, tek bir çift katlı nokta ve kalan sınıfı cismi $\mathbb{C}$ olan, gerçek resmin göstermediği tek bir noktadır.
:::

::: check chk:fpr-immersions
1. $\operatorname{Spec}\mathbb{Z}$'nin hangi kapalı alt şemalarının altta yatan kümesi $\{(2), (3)\}$'tür?
2. $\operatorname{Spec} k[x, 1/x] \to \operatorname{Spec} k[x]$ bir kapalı daldırma mı, bir açık daldırma mı, yoksa hiçbiri mi?
3. $i$ hem bir kapalı daldırma hem de bir açık daldırma olsun. Görüntüsü hakkında ne söyleyebilirsiniz?
4. $\mathbb{A}^2_k$'de $y = x^3$ ve $y = 0$ eğrilerinin kesişimini bulun. Kaç noktası vardır ve halkasının $k$ üzerindeki boyutu nedir?
:::
