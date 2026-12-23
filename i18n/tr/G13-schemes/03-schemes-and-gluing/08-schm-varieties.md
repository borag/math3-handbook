---
title: "Varyeteler şemadır"
source: content/G13-schemes/03-schemes-and-gluing/08-schm-varieties.md
source_hash: "0ffe9702"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir cisim üzerinde şemalar

Bu kısımda $k$, G7'deki gibi, cebirsel kapalı bir cisimdir. Bir $Y \to \operatorname{Spec} k$ $k$-şemasının yapısı, bir $k \to \Gamma(Y, \mathcal{O}_Y)$ homomorfizmasıyla aynı şeydir (@thm:aff-adjunction). O zaman bütün $\mathcal{O}_Y(U)$ halkaları $k$-cebirleridir. Bir morfizma, ancak ve ancak fonksiyonların geri çekmesi $k$-doğrusal ise bir $k$-morfizmasıdır. $Y$, halkaları sonlu üreteçli $k$-cebirleri olan afin açık kümelerin sonlu bir birleşimi ise $Y$'ye *$k$ üzerinde sonlu tipli* deriz. O zaman @lem:schm-communication ve @lem:schm-examples lemmasının 3. maddesi gereğince her afin açık kümenin böyle bir halkası vardır. Bölüm 4, $k$'den başka tabanları, Bölüm 5 ise genel olarak sonlu tipi ele alır.

G7'nin bir ön varyetesi, sonlu sayıda afin açık alt kümenin birleşimi olan bir fonksiyonlu uzaydır (@def:vspc-prevariety). İndirgenebilir olabilir ve ayrılmış olmak zorunda değildir: iki orijinli doğru bunlardan biridir. G7'nin bir afin varyetesi, $k^n$'deki noktalarının kümesidir ve o da indirgenebilir olabilir. Şemasının, indirgenemez her kapalı alt küme için tek bir noktası vardır (@fig:schm-variety).

::: figure fig:schm-variety {fig=g13-schm-variety width=0.95}
G7'nin $y^2 = x^3 + x^2$ eğrisi ve şeması. Solda: koordinatları $k$'de olan noktalar. Sağda: şemanın kapalı noktaları aynı noktalardır ve kapanışı bütün eğri olan bir noktası, $\eta$, daha vardır.
:::

Bir $Y$ $k$-şeması için $Y_0 \subseteq Y$, alt küme topolojisiyle, kapalı noktaların kümesi olsun. Bir $U \subseteq Y$ açık kümesi için $U_0 = U \cap Y_0$ koyun.

::: lemma lem:schm-closed-points (Kapalı noktalar) {lean="none: the proof is long and is left to a later pass"}
$Y$, $k$ üzerinde sonlu tipli bir $k$-şeması olsun.

1. $y \in Y$ ve $y \in U$ olan bir $U$ afin açık kümesi için şunlar denktir: $y$, $Y$'de kapalıdır; $y$, $U$'da kapalıdır; $k \to \kappa(y)$ homomorfizması bir izomorfizmadır. Demek ki $Y_0$, $\operatorname{Spec} k \to Y$ $k$-morfizmalarının $Y(k)$ kümesidir.
2. $Y$'nin bir açık ve bir kapalı alt kümesinin boş olmayan her kesişiminin $Y_0$'da bir noktası vardır. Demek ki $U \mapsto U_0$, $Y$'nin açık kümelerinden $Y_0$'ın açık kümelerine bir birebir eşlemedir. Birleşimlere, kesişimlere ve kapsamalara uyar.
:::

::: proof
1. $y$, $Y$'de kapalı ise $U$'da kapalıdır. $y$, $U = \operatorname{Spec} A$'da kapalı ise $A$'nın bir maksimal idealidir ve @prop:nlst-residue-fields gereğince $\kappa(y) = k$'dir. Şimdi $k \to \kappa(y)$ bir izomorfizma ve $V = \operatorname{Spec} C$, $y$'yi içeren herhangi bir afin açık küme olsun. $y$'nin $\mathfrak{p}$ asalı için $k \subseteq C/\mathfrak{p} \subseteq \kappa(y) = k$'dir. Demek ki $C/\mathfrak{p}$ bir cisimdir ve $y$, $V$'de kapalıdır. Afin açık kümeler $Y$'yi örter, dolayısıyla $y$, $Y$'de kapalıdır. @prop:schm-points gereğince bir $\operatorname{Spec} k \to Y$ $k$-morfizması, $k$-doğrusal bir $\kappa(y) \to k$ homomorfizmasıyla birlikte bir $y$ noktasıdır. Böyle bir homomorfizma birebir örtendir, dolayısıyla $k \to \kappa(y)$'nin tersidir.
2. $U$ açık, $Z$ kapalı ve $U \cap Z \ne \varnothing$ olsun. $Z$ ile kesişen bir $V \subseteq U$ afin açık kümesi seçin. $V$'nin boş olmayan $Z \cap V$ kapalı kümesi $V$'nin bir kapalı noktasını içerir ve bu nokta 1. madde gereğince $Y$'de kapalıdır. $U$ ve $U'$ açık ve $U \not\subseteq U'$ ise $U \cap (Y \setminus U')$'nün $Y_0$'da bir noktası vardır, dolayısıyla $U_0 \not\subseteq U'_0$'dır. Demek ki dönüşüm birebirdir. $Y_0$'ın topolojisinin tanımı gereğince örtendir.
:::

## Denklik

Bir $f \in \mathcal{O}_Y(U)$ fonksiyonunun her $y \in U_0$'da bir $f(y) \in \kappa(y) = k$ değeri vardır. Demek ki bir $f_0 : U_0 \to k$ fonksiyonu verir. $\mathcal{O}_{Y_0}(U_0)$, bütün bu fonksiyonların kümesi olsun.

::: theorem thm:schm-varieties (Ön varyeteler indirgenmiş şemalardır) {lean="none: the statement compares with the prevarieties of G7, a link that is left to a later pass"}
$k$ cebirsel kapalı bir cisim olsun.

1. $k$ üzerinde sonlu tipli, indirgenmiş her $Y$ $k$-şeması için, $f_0$ fonksiyonlarıyla $Y_0$ uzayı bir ön varyetedir ve her $U$ açık kümesi için $\mathcal{O}_Y(U) \to \mathcal{O}_{Y_0}(U_0)$ bir izomorfizmadır. $Y = \operatorname{Spec} A$ ise $Y_0$, halkası $A$ olan afin varyetedir.
2. $Y \mapsto Y_0$ funktörü, $k$ üzerinde sonlu tipli indirgenmiş $k$-şemalarının, $k$-morfizmalarıyla, kategorisinden $k$ üzerindeki ön varyetelerin kategorisine bir [[equivalence-of-categories|denkliktir]].
3. 1\. maddedeki gibi bir $Y$ için $Y$, ancak ve ancak $Y_0$ indirgenemez ise bir tamlık şemasıdır.
:::

::: proof
*Fonksiyonlar değerleriyle belirlenir.* $f \in \mathcal{O}_Y(U)$ ve $f_0 = 0$ olsun. $U_f$ açık kümesinin $Y_0$'da noktası yoktur, dolayısıyla @lem:schm-closed-points gereğince boştur. @prop:schm-integral ispatındaki gibi, $f$ her afin açık küme üzerinde nilpotenttir, dolayısıyla $Y$ indirgenmiş olduğundan $f = 0$'dır.

*Madde 1.* @def:vspc-space koşullarını kontrol ediyoruz. Kısıtlamalar açıktır ve sabitler $k$'den gelir. $U = \bigcup_i U_i$ olsun ve $h : U_0 \to k$, $(U_i)_0$ üzerinde $f_i \in \mathcal{O}_Y(U_i)$ ile verilen bir fonksiyon olsun. O zaman $f_i$ ve $f_j$'nin $U_i \cap U_j$ üzerindeki değerleri aynıdır, dolayısıyla orada eşittirler ve $f_0 = h$ olan bir $f \in \mathcal{O}_Y(U)$'ya yapışırlar. $f \in \mathcal{O}_Y(U)$ için $f_0 \ne 0$ olan küme $(U_f)_0$'dır. Bu küme açıktır ve $1/f \in \mathcal{O}_Y(U_f)$'dir.

$U = \operatorname{Spec} A$, $Y$'de afin ve açık olsun. O zaman $A$ indirgenmiş bir afin cebirdir. @thm:vspc-affine teoreminin 3. maddesi gereğince onun afin varyetesinin noktaları, $\operatorname{Spec} A$'nın topolojisiyle ve aynı $f(y)$ değerleriyle, $A$'nın maksimal idealleridir. Bir fonksiyon, ancak ve ancak her noktanın yakınında, $h$ orada sıfırdan farklı olmak üzere, bir $a/h$ oranı ise regülerdir ve bu, $f_0$ fonksiyonları için geçerlidir (@thm:aff-structure-sheaf). Demek ki $U_0$ bu afin varyetedir. Böyle sonlu sayıda küme $Y_0$'ı örter, dolayısıyla $Y_0$ bir ön varyetedir.

*Funktör.* $g : Y \to Z$ bir $k$-morfizması ve $y \in Y_0$ olsun. $k$-doğrusal $\kappa(g(y)) \to \kappa(y) = k$ homomorfizması birebirdir, dolayısıyla $\kappa(g(y)) = k$ ve $g(y) \in Z_0$'dır. $g(y)$'nin yakınındaki bir $f$ fonksiyonu için $g^\flat(f)$'nin $y$'deki değeri $f(g(y))$'dir (@prop:lrs-vanish). Demek ki $g_0 : Y_0 \to Z_0$ kısıtlaması fonksiyonlu uzayların bir morfizmasıdır.

*Tam sadık, afin hedef.* $Z = \operatorname{Spec} C$ olsun. @thm:aff-adjunction gereğince $Y \to Z$ $k$-morfizmaları, $k$-cebirlerinin $C \to \Gamma(Y, \mathcal{O}_Y)$ homomorfizmalarıdır. @prop:vspc-to-affine gereğince $Y_0 \to Z_0$ morfizmaları, $k$-cebirlerinin $C \to \mathcal{O}_{Y_0}(Y_0)$ homomorfizmalarıdır. Sağdaki iki halka eşittir ve iki birebir eşleme de fonksiyonların geri çekmesiyle verilir. Demek ki $g \mapsto g_0$ bir birebir eşlemedir.

*Tam sadık, genel hedef.* $Z$, $W_j$ afin açık kümeleriyle örtülsün ve $\gamma : Y_0 \to Z_0$ bir morfizma olsun. $V_j \subseteq Y$, $(V_j)_0 = \gamma^{-1}((W_j)_0)$ olan açık küme olsun. $V_j$ kümeleri @lem:schm-closed-points gereğince $Y$'yi örter. $Y$ bir Noether şemasıdır, dolayısıyla açık alt şemaları da indirgenmiş ve sonlu tiplidir. $g_0 = \gamma$ ise $g^{-1}(W_j) = V_j$'dir, çünkü ikisinin kapalı noktaları aynıdır. Afin durum gereğince, $(V_j)_0$ üzerinde $(g_j)_0 = \gamma$ olan yalnız bir $g_j : V_j \to W_j$ $k$-morfizması vardır. Demek ki $g$ biriciktir ve $g_j$'ler ortak kısımlarda uyuşuyorsa vardır. $W \subseteq W_i \cap W_j$ afin ve açık olsun. $W$'nin $g_i$ ve $g_j$ altındaki ters görüntülerinin $V_i \cap V_j$'deki kapalı noktaları aynıdır, dolayısıyla orada eşittirler ve afin durum gereğince üzerlerinde $g_i = g_j$'dir. Böyle kümeler $V_i \cap V_j$'yi örter. @prop:lrs-glue-morphisms gereğince $g_j$'ler $g_0 = \gamma$ olan $g$'ye yapışır.

*Her ön varyete ortaya çıkar.* $P = P_1 \cup \dots \cup P_r$, $P_i$ afin açık kümeleriyle bir ön varyete ve $Y_i = \operatorname{Spec} k[P_i]$ olsun. 1. madde gereğince $(Y_i)_0 = P_i$'dir. $U_{ij} \subseteq Y_i$, $(U_{ij})_0 = P_i \cap P_j$ olan açık küme olsun. $P_i \cap P_j$'nin birim dönüşümü yalnız bir $\varphi_{ij} : U_{ij} \to U_{ji}$ izomorfizmasından gelir. Koçevrim koşulu kapalı noktalar üzerinde sağlanır, dolayısıyla @lem:schm-closed-points ve morfizmaların biricikliği gereğince sağlanır. @thm:schm-glue gereğince bir $Y$ $k$-şeması elde ederiz. İndirgenmiştir ve sonlu tiplidir. $P_i \to P$ içermeleri bir $Y_0 \to P$ izomorfizmasına yapışır. Demek ki funktör @thm:eqv-criterion gereğince bir denkliktir.

*Madde 3.* Bir uzay, boş değilse ve boş olmayan iki açık alt kümesi her zaman kesişiyorsa indirgenemezdir. @lem:schm-closed-points gereğince bu, $Y$ için ancak ve ancak $Y_0$ için geçerliyse geçerlidir. Şimdi @prop:schm-integral önermesini kullanın.
:::

Demek ki bir ön varyetenin yerine şemasını koyduğumuzda hiçbir şey kaybetmeyiz. Şemada, G7'nin dışladığı iki şey için yer vardır: nilpotent fonksiyonlar ve cebirsel kapalı olmayan cisimler. Kesişimler birincisini gösterir. G7'de $y = x^2$ parabolü ile $y = 0$ doğrusu tek bir noktada kesişir. Şema olarak $\operatorname{Spec} k[x]/(x^2)$'de kesişirler; bu, onların teğet olduğunu hatırlar. Bölüm 4 böyle kesişimleri lif çarpımları olarak kurar.

::: pitfall pit:schm-k-structure (Cisim etki etmelidir)
Teorem $k$-morfizmalarından söz eder. Karmaşık eşlenik alma, şemaların, bir $\mathbb{C}$-morfizması olmayan bir $\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{C}$ izomorfizmasını verir ve bu, varyetelerin bir morfizması değildir (@rem:lrs-linear). İki varyetenin şemaları izomorf olup kendileri yine de $k$ üzerinde izomorf olmayabilir; bunu ispatlamıyoruz.
:::

::: check chk:schm-varieties
1. $\operatorname{Spec} k[x, y]$'nin hangi noktaları $\mathbb{A}^2$'de eksiktir?
2. $Y$, $k$ üzerindeki $\mathbb{P}^1$'in şeması olsun. Noktaları nelerdir?
3. $\mathcal{O}_Y(U) \to \mathcal{O}_{Y_0}(U_0)$'ın birebirliği için $Y$'nin indirgenmiş olması neden gerekir? Bir örnek verin.
4. $\operatorname{Spec} k[x, y]/(xy)$'ye hangi ön varyete aittir? Şeması bir tamlık şeması mıdır?
:::
