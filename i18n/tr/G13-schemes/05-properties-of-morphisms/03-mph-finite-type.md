---
title: "Sonlu tip"
source: content/G13-schemes/05-properties-of-morphisms/03-mph-finite-type.md
source_hash: "1999c3d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sonlu sayıda üreteç, sonlu sayıda bağıntı

$\mathbb{Z}[1/2]$ halkası $\mathbb{Z}$ üzerinde tek bir elemanla üretilir, $\mathbb{Q}$ ise sonlu sayıda elemanla üretilmez. $A$ bir halka olsun. Bir $B$ $A$-cebirine, $A$-cebirlerinin örten bir $A[x_1, \dots, x_n] \to B$ homomorfizması varsa *sonlu üreteçli* ya da *sonlu tipli* denir. Çekirdeği sonlu üreteçli bir ideal olan böyle örten bir homomorfizma varsa $B$'ye *sonlu sunumlu* denir. O zaman $B \cong A[x_1, \dots, x_n]/(f_1, \dots, f_r)$'dir; bu, sonlu sayıda sembolle yazabileceğiniz bir halkadır.

Bir $A$ Noether halkası için iki kavram uyuşur, çünkü $A[x_1, \dots, x_n]$ bir Noether halkasıdır. Genel olarak farklıdırlar. $A = k[x_1, x_2, \dots]$ ve $B = A/(x_1, x_2, \dots) = k$ olsun. O zaman $B$ hiç eleman gerekmeden üretilir, ama $A \to B$'nin çekirdeği sonlu üreteçli değildir. Üreteçlerin başka bir seçimi sonlu üreteçli bir çekirdek verebilir mi? Sıradaki önerme hayır der.

::: proposition prop:mph-presentation (Üreteçlerin seçimi önemli değildir) {lean="none: the proof is long and is left to a later pass"}
$B$ sonlu sunumlu bir $A$-cebiri ve $\varphi : A[y_1, \dots, y_m] \to B$, $A$-cebirlerinin herhangi bir örten homomorfizması olsun. O zaman $\ker\varphi$ sonlu üreteçli bir idealdir.
:::

::: proof
$B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ olsun ve $x_i$'nin sınıfı için $\bar{x}_i$ yazın. $\varphi(P_i) = \bar{x}_i$ olan $P_i \in A[y_1, \dots, y_m]$ ve $Q_j(\bar{x}) = \varphi(y_j)$ olan $Q_j \in A[x_1, \dots, x_n]$ polinomlarını seçin. $J'$, $A[y_1, \dots, y_m]$'nin, sonlu sayıda olan şu elemanlarla üretilen ideali olsun:
$$ f_l(P_1, \dots, P_n) , \qquad y_j - Q_j(P_1, \dots, P_n) . $$ {#eq:mph-presentation}
O zaman $\varphi$ onları $f_l(\bar{x}) = 0$'a ve $\varphi(y_j) - Q_j(\bar{x}) = 0$'a götürür. Demek ki $J' \subseteq \ker\varphi$'dir.

Birinci türden bağıntılar gereğince $\bar{x}_i \mapsto P_i$ bir $\psi : B \to A[y_1, \dots, y_m]/J'$ homomorfizması tanımlar. $\psi \circ \varphi$ bileşkesi $y_j$'yi $Q_j(P_1, \dots, P_n)$'ye götürür ve bu, ikinci türden bağıntılar gereğince $y_j$'nin sınıfıdır. Demek ki $\psi \circ \varphi$ bölüm dönüşümüdür. Bu yüzden $\ker\varphi$'nin her elemanı $J'$'dedir.
:::

::: lemma lem:mph-algebra-pieces (Parçalar üzerinde sonlu tip) {lean="none: the proof is long and is left to a later pass"}
$A \to B$ halkaların bir homomorfizması olsun.

1. $B$, $A$ üzerinde sonlu tipli ve $C$, $B$ üzerinde sonlu tipli ise $C$, $A$ üzerinde sonlu tiplidir. Her $A \to A'$ için $B \otimes_A A'$ halkası $A'$ üzerinde sonlu tiplidir. $A_a$ halkası $A$ üzerinde sonlu tiplidir.
2. $b_1, \dots, b_n$, $B$ idealini üretsin. Bütün $B_{b_i}$'ler $A$ üzerinde sonlu tipli ise $B$ de öyledir.

İki madde de “sonlu tipli” yerine “sonlu sunumlu” ile geçerlidir.
:::

::: proof
1. $B$'nin ve $C$'nin üreteçlerini, bağıntılarını da, bir araya koyun. Bir taban değişiminin üreteçleri aynıdır ve bağıntıları, bağıntıların görüntüleridir. Ve @prop:lclz-away-quotient gereğince $A_a = A[x]/(ax - 1)$'dir.
2. *Sonlu tip.* $1 = \sum_i c_i b_i$ yazın. $B_{b_i}$ halkasının sonlu sayıda üreteci vardır ve bunları $x \in B$ olmak üzere $x/b_i^N$ biçiminde alabiliriz. $B'$, $B$'nin bütün bu $x$'ler, $b_i$'ler ve $c_i$'ler ile üretilen alt cebiri olsun. O zaman her $i$ için $B'_{b_i} \to B_{b_i}$ bir izomorfizmadır ve $b_i$'ler $B'$ idealini üretir. Demek ki $B/B'$ $B'$-modülü her $b_i$ tersinir yapıldıktan sonra $0$ olur ve $B/B' = 0$'dır.

   *Sonlu sunum.* Birinci kısım gereğince örten bir $\varphi : P = A[y_1, \dots, y_m] \to B$ homomorfizması vardır. $J$ çekirdeği olsun ve $\varphi(\beta_i) = b_i$ ve $\varphi(\gamma_i) = c_i$ olan $\beta_i, \gamma_i \in P$ seçin. O zaman $h = 1 - \sum_i \gamma_i\beta_i$, $J$'dedir. $P_{\beta_i}$ halkası, $m + 1$ değişkenli bir polinom halkasının bir bölüm halkasıdır. Demek ki @prop:mph-presentation gereğince $P_{\beta_i} \to B_{b_i}$'nin $J_{\beta_i}$ çekirdeği sonlu üreteçlidir. $J' \subseteq J$, $h$ ile ve $J$'nin, bütün $J_{\beta_i}$'leri üreten sonlu sayıda elemanıyla üretilsin. $P/J'$'de $\sum_i \gamma_i\beta_i = 1$'dir. $J/J'$ $P/J'$-modülü her $\beta_i$ tersinir yapıldıktan sonra $0$ olur. Demek ki $J = J'$'dür.
:::

## Tanım

::: definition def:mph-finite-type (Sonlu tipli ve sonlu sunumlu morfizma)
$f : X \to Y$ şemaların bir morfizması olsun. Bütün $V \subseteq Y$ ve $U \subseteq f^{-1}(V)$ afin açık kümeleri için $\mathcal{O}_X(U)$ sonlu tipli bir $\mathcal{O}_Y(V)$-cebiri ise $f$ *yerel olarak sonlu tiplidir*. Ayrıca kuazi kompakt ise bir **sonlu tipli morfizma**dır (morphism of finite type).

Bu cebirler sonlu sunumlu ise $f$ *yerel olarak sonlu sunumludur*. Ayrıca kuazi kompakt ve kuazi ayrılmış ise bir **sonlu sunumlu morfizma**dır (morphism of finite presentation).
:::

::: lean def:mph-finite-type
:::

::: proposition prop:mph-finite-type-test (Bir örtü çifti yeter) {lean="none: the proof is long and is left to a later pass"}
$Y = \bigcup_i V_i$ bir afin açık örtü ve her $i$ için $f^{-1}(V_i) = \bigcup_j U_{ij}$ bir afin açık örtü olsun. Her $\mathcal{O}_X(U_{ij})$, $\mathcal{O}_Y(V_i)$ üzerinde sonlu tipli ise $f$ yerel olarak sonlu tiplidir. Aynısı sonlu sunum için de geçerlidir.
:::

::: proof
$V \subseteq Y$ ve $U \subseteq f^{-1}(V)$ afin ve açık, $x \in U$ olsun. $x \in U_{ij}$ olan $i$ ve $j$'yi seçin. @prop:schm-basis önermesinin 3. maddesi gereğince $f(x)$ çevresinde, $V$'nin ve $V_i$'nin temel açık kümesi olan bir $V'$ kümesi vardır. Aynı önerme gereğince $x$ çevresinde, $U$'nun ve $U_{ij}$'nin temel açık kümesi olan bir $W$ kümesi vardır. $U' = W \cap f^{-1}(V')$ olsun. $V'$'nün $U$'daki ve $U_{ij}$'deki ters görüntüsü bir temel açık kümedir, dolayısıyla $U'$ ikisinin de temel açık kümesidir. @lem:mph-algebra-pieces lemmasının 1. maddesi gereğince $\mathcal{O}_X(U')$, $\mathcal{O}_Y(V_i)$ üzerinde sonlu tiplidir. $\mathcal{O}_Y(V_i) \to \mathcal{O}_Y(V')$ boyunca bir taban değişimi $\mathcal{O}_X(U')$'nü değiştirmez, çünkü $V'$, $V_i$'nin bir temel açık kümesidir. Demek ki $\mathcal{O}_X(U')$, $\mathcal{O}_Y(V')$ üzerinde, sonra da $\mathcal{O}_Y(V)$ üzerinde sonlu tiplidir. $U'$ kümelerinin sonlu sayıda olanı $U$'yu örter. Şimdi @lem:mph-algebra-pieces lemmasının 2. maddesini kullanın.
:::

Demek ki bir $\operatorname{Spec} B \to \operatorname{Spec} A$ morfizması, ancak ve ancak $B$ sonlu üreteçli bir $A$-cebiri ise sonlu tiplidir. $Y = \operatorname{Spec} k$ için önerme şunu verir: bir $k$-şeması, ancak ve ancak $k$-cebirleri sonlu üreteçli olan afin açık kümelerin sonlu bir birleşimi ise $k$ üzerinde sonlu tiplidir. Sözcüklerin @sec:schm-varieties kısmındaki anlamı buydu.

::: proposition prop:mph-finite-type-permanence (Sonlu tip için kurallar)
1. “Yerel olarak sonlu tipli”, “sonlu tipli” ve aynıları “sunumlu” ile, hedef üzerinde yereldir. Bileşke altında ve taban değişimi altında korunurlar.
2. Açık daldırmalar yerel olarak sonlu sunumludur. Kapalı daldırmalar sonlu tiplidir.
3. $f : X \to Y$ ve $g : Y \to S$ morfizmalar olsun. $g \circ f$ yerel olarak sonlu tipli ise $f$ yerel olarak sonlu tiplidir.
4. $Y$ yerel Noether ve $f : X \to Y$ yerel olarak sonlu tipli olsun. O zaman $X$ yerel Noether'dir ve $f$ yerel olarak sonlu sunumludur. $Y$ Noether ve $f$ sonlu tipli ise $X$ Noether'dir.
:::

::: proof
1. Afin örtüler alın ve @prop:mph-finite-type-test önermesini, @lem:mph-algebra-pieces lemmasının 1. maddesini ve @prop:mph-permanence önermesini kullanın. $S'$'ye taban değişimi için @thm:fpr-existence teoreminin $U \times_V T$ afin açık kümelerini alın.
2. Bir açık daldırma için, bir $V$ afin açık kümesinin ters görüntüsü $V$'nin $V_a$ temel açık kümeleriyle örtülür ve $\mathcal{O}_Y(V)_a = \mathcal{O}_Y(V)[x]/(ax - 1)$ sonlu sunumludur. Bir kapalı daldırma, afin parçalar üzerinde $\operatorname{Spec} A/I \to \operatorname{Spec} A$'dır ve afindir.
3. $W \subseteq S$, $V \subseteq g^{-1}(W)$ ve $U \subseteq f^{-1}(V)$ afin açık kümelerini alın. Sonlu sayıda eleman $\mathcal{O}_X(U)$'yu $\mathcal{O}_S(W)$ üzerinde üretiyorsa onu $\mathcal{O}_Y(V)$ üzerinde de üretir.
4. Bir Noether halkası üzerindeki sonlu üreteçli bir cebir Noether'dir ve sonlu sunumludur. $Y$ Noether ise $V_i$ afin açık kümelerinin sonlu bir birleşimidir ve $f^{-1}(V_i)$ kuazi kompakttır. Demek ki $X$, Noether halkalarının spektrumlarının sonlu bir birleşimidir.
:::

::: lean prop:mph-finite-type-permanence
:::

3\. ve 4. maddeler gereğince, bir $S$ Noether şeması üzerindeki sonlu tipli şemalar arasındaki her $S$-morfizması sonlu tiplidir.

::: example ex:mph-finite-type (Sonlu tipli olan ve olmayan)
1. $\mathbb{A}^n_S \to S$ ve $\mathbb{P}^n_S \to S$ sonlu tiplidir. Demek ki $\mathbb{P}^n_S$'nin her $Z$ kapalı alt şeması için $Z \to S$ sonlu tiplidir.
2. $\operatorname{Spec}\mathbb{Z}[x]/(2x - 1) \to \operatorname{Spec}\mathbb{Z}$ sonlu tiplidir, $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ ise değildir. Demek ki $\mathbb{Z}$ üzerinde sonlu tipli bir $X$ şemasının jenerik lifi $\mathbb{Q}$ üzerinde sonlu tiplidir, ama yalnızca boş olduğunda $\mathbb{Z}$ üzerinde sonlu tiplidir. Jenerik lifin kapalı bir noktasının kalan sınıfı cismi $\mathbb{Q}$'yu içerir ve bir halka olarak sonlu üreteçli olan bir cisim sonludur (@prop:nlst-z-residue).
3. $\operatorname{Spec} k$'nin sonsuz sayıda kopyasının ayrık birleşimi $k$ üzerinde yerel olarak sonlu tiplidir, ama sonlu tipli değildir.
:::

## Chevalley teoremi

Görüntülere geri dönüyoruz. Bir $X$ Noether uzayında bir [[constructible-set|inşa edilebilir küme]], $U \cap Z$ yerel kapalı kümelerinin sonlu bir birleşimidir. Bu, G7'nin bir varyetenin uzayı için ifade ettiği @def:vdim-constructible tanımıdır. Böyle kümelerin sonlu birleşimleri, sonlu kesişimleri ve tümleyenleri inşa edilebilirdir: $U \cap Z$'nin tümleyeni $(X \setminus U) \cup (X \setminus Z)$'dir.

Noether şemaları arasındaki sonlu tipli morfizmalar inşa edilebilir kümeleri inşa edilebilir kümelere gönderir. Bu, **görüntüler üzerine Chevalley teoremi**dir (Chevalley's theorem on images). Ana araç, cebirler üzerine bir lemmadır. Tabanın küçük bir açık kümesi üzerinde, sonlu tipli bir cebir bir polinom halkasının sonlu bir genişlemesidir.

::: lemma lem:mph-generic-structure (Küçük bir açık küme üzerindeki yapı) {lean="none: the proof is long and is left to a later pass"}
$A$, kesirler cismi $K$ olan bir tamlık bölgesi ve $B$ sonlu tipli bir $A$-cebiri olsun.

1. $B \otimes_A K = 0$ ise $B_a = 0$ olan sıfırdan farklı bir $a \in A$ vardır.
2. $B \otimes_A K \ne 0$ ise, $B_a$, $A_a[t_1, \dots, t_e]$ üzerinde sonlu bir cebir olacak biçimde, sıfırdan farklı bir $a \in A$ ve $A_a$ üzerinde cebirsel bağımsız olan $t_1, \dots, t_e \in B_a$ elemanları vardır. Özel olarak $\operatorname{Spec} B_a \to \operatorname{Spec} A_a$ örtendir.
:::

::: proof
$B$'nin bir elemanı, ancak ve ancak $A$'nın sıfırdan farklı bir elemanı onu sıfırlıyorsa $B_K = B \otimes_A K$'de $0$'a gider. $B_K = 0$ ise bir $a \ne 0$, $1 \in B$'yi sıfırlar ve $B_a = 0$'dır. Bu, 1. maddedir.

$B_K \ne 0$ olsun. @prop:nlst-finite-field-normalization gereğince, $B_K$, $K[t_1, \dots, t_e]$ üzerinde sonlu olacak biçimde, $K$ üzerinde cebirsel bağımsız $t_1, \dots, t_e \in B_K$ vardır. Her $t_i$'yi $A$'nın sıfırdan farklı bir elemanıyla çarpabiliriz. Demek ki $t_i$'nin, $B$'nin yine $t_i$ dediğimiz bir elemanının görüntüsü olduğunu varsayıyoruz. $b_1, \dots, b_m$, $B$'yi $A$ üzerinde üretsin. Her $b_j$, $B_K$'de $K[t_1, \dots, t_e]$ üzerinde monik bir denklemi sağlar. $K$'de sonlu sayıda katsayı ortaya çıkar. Demek ki sıfırdan farklı bir $a \in A$ için bunların hepsi $A_a$'dadır. $a$'yı sıfırdan farklı başka bir elemanla çarptıktan sonra denklemler yalnızca $B_K$'de değil, $B_a$'da da geçerlidir. Demek ki $B_a$, $A_a[t_1, \dots, t_e]$ üzerinde tam olan sonlu sayıda elemanla üretilir ve sonludur. $t_i$'ler $A_a$ üzerinde cebirsel bağımsızdır, çünkü $B_K$'de $K$ üzerinde öyledirler.

*Örten.* $A_a$'nın bir $\mathfrak{p}$ asalı, polinom halkasının $\mathfrak{p}A_a[t_1, \dots, t_e]$ asalının daraltılmışıdır. Bu asal, @thm:intx-lying-over gereğince $B_a$'nın bir asalının daraltılmışıdır.
:::

::: theorem thm:mph-chevalley (Görüntüler üzerine Chevalley teoremi)
$Y$ bir Noether şeması ve $f : X \to Y$ sonlu tipli bir morfizma olsun. $C \subseteq X$ inşa edilebilir ise $f(C)$, $Y$'de inşa edilebilirdir. Özel olarak $f(X)$ inşa edilebilirdir.
:::

::: proof
*Adım 1. Afin şemalar için $f(X)$'i ele almak yeter.* $C$ kümesi $U \cap Z$ kümelerinin sonlu bir birleşimidir. Her $U \cap Z$'ye $U$'nun indirgenmiş bir kapalı alt şemasının yapısını verin (@prop:fpr-reduced). $X$ şeması Noether'dir, dolayısıyla $U \cap Z \to X$ sonlu tipli bir morfizmadır. Demek ki $X$'in yerine $U \cap Z$'yi koyabilir ve $C = X$ olduğunu varsayabiliriz. $Y$'yi sonlu sayıda $V$ afin açık kümesiyle ve her $f^{-1}(V)$'yi sonlu sayıda $U$ afin açık kümesiyle örtün. $V$'nin, $V$'de inşa edilebilir olan bir alt kümesi $Y$'de inşa edilebilirdir. Demek ki $Y = \operatorname{Spec} A$ ve $X = \operatorname{Spec} B$ olsun.

*Adım 2. Bir adım aşağı.* $Z$, $Y$'nin indirgenemez kapalı bir alt kümesi olsun. $Z$'nin, $W \subseteq f(X)$ ya da $W \cap f(X) = \varnothing$ olan boş olmayan bir $W$ açık alt kümesi olduğunu gösteriyoruz. $Z = V(\mathfrak{p})$ olsun; demek ki $A/\mathfrak{p}$ bir tamlık bölgesidir ve $f^{-1}(Z)$, $B/\mathfrak{p}B$'nin asallarının kümesidir. @lem:mph-generic-structure lemmasını $A/\mathfrak{p}$ üzerindeki $B/\mathfrak{p}B$ cebirine uygulayın. Sıfırdan farklı bir $a \in A/\mathfrak{p}$ elde ederiz. $W = D(a) \subseteq Z$ için ya $W$'nin hiçbir noktası görüntüde değildir ya da hepsi görüntüdedir.

*Adım 3. Noether tümevarımı.* $f(X)$'in inşa edilebilir olmadığını varsayın. $Y$'nin, $f(X) \cap Z$'nin inşa edilebilir olmadığı $Z$ kapalı alt kümeleri arasında minimal bir tane vardır, çünkü $Y$ bir Noether uzayıdır. Boş küme inşa edilebilirdir, dolayısıyla $Z \ne \varnothing$'dir. Daha küçük kapalı kümelerle $Z = Z_1 \cup Z_2$ ise $f(X) \cap Z$ inşa edilebilir iki kümenin birleşimidir. Demek ki $Z$ indirgenemezdir. Adım 2'den $W$'yi alın. O zaman
$$ f(X) \cap Z = \big( f(X) \cap W \big) \cup \big( f(X) \cap (Z \setminus W) \big) . $$ {#eq:mph-chevalley}
Birinci küme $W$ ya da $\varnothing$'dir. İkincisi inşa edilebilirdir, çünkü $Z \setminus W$ daha küçük bir kapalı kümedir. Demek ki $f(X) \cap Z$ inşa edilebilirdir; bu bir çelişkidir.
:::

::: lean thm:mph-chevalley
:::

@fig:mph-chevalley ispatı @sec:mph-opening kısmının dönüşümü için izler.

::: figure fig:mph-chevalley {fig=g13-mph-chevalley width=0.95}
$(x, y) \mapsto (x, xy)$ için ispat. Her adım, geriye kalan $Z$ kapalı kümesine bakar ve $Z$'nin açık bir $W$ parçası üzerinde karar verir. Adım 1: $Z$ düzlemdir ve $W = D(u)$ görüntüdedir. Adım 2: $Z$, $u = 0$ doğrusudur ve orijini çıkarılmış doğru olan $W$ görüntüde değildir. Adım 3: $Z$ orijindir ve görüntüdedir.
:::

Kararlar @lem:mph-generic-structure lemmasından gelir. Önce, $e = 0$ ile $k[x, y]_u = k[u, v]_u$'dur. Sonra $v$, $k[v]$ üzerindeki $k[x, y]/(x) = k[y]$ cebirini sıfırlar, çünkü $xy = 0$'a gider. Son olarak $k$ üzerindeki $k[y]$ için $e = 1$'dir.

İspat, minimal bir $Z$'nin seçimi dışında, yapıcıdır. @sec:mph-computing kısmında bir algoritma olur.

::: corollary cor:mph-generic-image (Jenerik noktanın yakınında görüntü) {lean="none: the proof is long and is left to a later pass"}
$Y$, jenerik noktası $\eta$ olan indirgenemez bir Noether şeması ve $f : X \to Y$ sonlu tipli olsun.

1. $X_\eta$ jenerik lifi boş değilse $f(X)$, $Y$'nin boş olmayan bir açık kümesini içerir.
2. $X_\eta = \varnothing$ ise $Y$'nin, $f^{-1}(V) = \varnothing$ olan boş olmayan bir $V$ açık kümesi vardır.
:::

::: proof
$C$, $Y$'nin $\eta$'yı içeren inşa edilebilir bir kümesi olsun. O zaman bir $U$ açık ve bir $Z$ kapalı kümesi için $\eta \in U \cap Z \subseteq C$'dir. Demek ki $Z = Y$'dir ve $C$, boş olmayan $U$ açık kümesini içerir. 1\. madde için $C = f(X)$'i, 2. madde için $f(X)$'in tümleyenini alın.
:::

Jenerik lif tek bir cisim üzerinde bir şemadır, ama bir açık küme üzerinde ne olduğunu belirler. $Y = \operatorname{Spec}\mathbb{Z}$ için bu şunu söyler: karakteristiği $0$ olan bir cisimde çözümü olan, tam sayı katsayılı bir polinom denklemleri sisteminin, hemen hemen bütün $p$ için, karakteristiği $p$ olan cisimlerde çözümleri vardır. Karakteristik $0$'da çözümü yoksa yalnızca sonlu sayıda $p$ için çözümleri vardır.

::: pitfall pit:mph-not-finite-type (Sonlu tip gerekir)
$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ için jenerik lif boş değildir, ama görüntü boş olmayan hiçbir açık küme içermez. @cor:mph-generic-image sonucunun bütün öteki koşulları sağlanır. İspatın hangi adımı geçersiz olur? @lem:mph-generic-structure lemmasında tek bir $a$ elemanı bütün üreteçlerin paydalarını yok etmelidir, burada ise sonsuz sayıda üreteç vardır.
:::

Teoremin, Noether sözcüğünün geçmediği bir biçimi vardır. İnşa edilebilir kümelerin uygun bir tanımıyla, inşa edilebilir bir kümenin sonlu sunumlu bir morfizma altındaki görüntüsü inşa edilebilirdir [@grothendieck1964, Teorem 1.8.4].

::: check chk:mph-finite-type
1. Şu $\mathbb{Z}$-cebirlerinin hangileri sonlu tiplidir: $\mathbb{Z}[1/10]$, $\mathbb{Z}_{(5)}$, $\mathbb{Z}[\sqrt{2}]$, $\mathbb{F}_2(t)$?
2. @ex:mph-quasi-compact örneğinin 2. maddesindeki $U \to Y$ içermesi yerel olarak sonlu sunumlu mudur? Sonlu tipli midir?
3. $\operatorname{Spec}\mathbb{Z}[x]/(6x - 3) \to \operatorname{Spec}\mathbb{Z}$ morfizması için @thm:mph-chevalley ispatının adımlarını izleyin.
4. $\mathbb{A}^1_k$'nin ne açık ne de kapalı olan inşa edilebilir bir kümesini verin ya da böyle bir küme olmadığını gösterin.
:::
