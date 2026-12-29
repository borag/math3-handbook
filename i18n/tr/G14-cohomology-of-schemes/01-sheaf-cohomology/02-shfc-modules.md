---
title: "Bir halkalı uzay üzerinde injektif modüller"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/02-shfc-modules.md
source_hash: "b8666360"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A10 değişmeli grup demetleriyle çalışır. Bir $X$ şeması üzerinde demetlerimiz $\mathcal{O}_X$ üzerinde modüllerdir ve $H^i(X, \mathcal{F})$'nin, $X$ üzerindeki fonksiyonlar üzerinde bir modül olmasını isteriz. Bu kısımda $(X, \mathcal{O}_X)$, değişmeli halkaların bir demetiyle birlikte herhangi bir [[ringed-space|halkalı uzaydır]]. Değişmeli grup demetleri, $\mathcal{O}_X$'in $\underline{\mathbb{Z}}$ sabit demeti olduğu durumdur. Bir $U$ açık kümesi için $\mathcal{O}_U = \mathcal{O}_X|_U$ yazarız.

## Sıfırla genişletme

Bir demetin bir $U$ açık kümesi üzerindeki bir kesiti $X$'e genişlemek zorunda değildir. Ama yalnızca $U$'nun hesaba katıldığı yeni bir demet kurabiliriz.

::: definition def:shfc-extension-zero (Sıfırla genişletme) {lean="none: the definition is left to a later pass, with the results that use it"}
$j : U \to X$ bir açık kümenin içermesi ve $\mathcal{F}$ bir $\mathcal{O}_U$-modülü olsun. $j_!\mathcal{F}$ **sıfırla genişletme**si (extension by zero), $X$ üzerindeki şu $P$ ön demetine eşlik eden demettir:
$$ P(V) = \mathcal{F}(V) \ \text{ eğer } V \subseteq U, \qquad P(V) = 0 \ \text{ eğer } V \not\subseteq U . $$ {#eq:shfc-extension-zero}
Kısıtlama dönüşümleri $U$'nun içinde $\mathcal{F}$'ninkilerdir, öteki durumlarda $0$'dır.
:::

Her $P(V)$, $\mathcal{O}_X(V)$ üzerinde bir modüldür, dolayısıyla $j_!\mathcal{F}$ bir $\mathcal{O}_X$-modülüdür. Boş küme $U$'nun içindedir ve $P(\varnothing) = \mathcal{F}(\varnothing) = 0$'dır. $U = \varnothing$ için $j_!\mathcal{F} = 0$ elde ederiz. Bir $s \in \mathcal{F}(W)$ *kesitinin desteği*, $s_x \neq 0$ olan $x \in W$ noktalarının $\operatorname{Supp} s$ kümesidir. $W$'de kapalıdır.

::: proposition prop:shfc-extension-zero (Sıfırla genişletmenin kuralları) {lean="none: the statement uses the extension by zero, which this library has not stated yet"}
$j : U \to X$ bir açık kümenin içermesi, $\mathcal{F}$ bir $\mathcal{O}_U$-modülü ve $\mathcal{G}$ bir $\mathcal{O}_X$-modülü olsun.

1. $j_!\mathcal{F}$'nin $x$'teki sapı, $x \in U$ için $\mathcal{F}_x$'tir, $x \notin U$ için $0$'dır. Ayrıca $(j_!\mathcal{F})|_U = \mathcal{F}$'dir.
2. Her $V$ açık kümesi için $(j_!\mathcal{F})(V)$ grubu, desteği $V$'de kapalı olan $s \in \mathcal{F}(U \cap V)$ kesitlerinin grubudur.
3. $\operatorname{Hom}_{\mathcal{O}_X}(j_!\mathcal{O}_U, \mathcal{G}) \to \mathcal{G}(U)$, $\varphi \mapsto \varphi(1)$ dönüşümü birebir örtendir. Burada $1$, $1 \in \mathcal{O}_U(U) = (j_!\mathcal{O}_U)(U)$ kesitidir.
4. $i : Z \to X$, $U$'nun tümleyeninin içermesi ve $\mathcal{G}|_Z = i^{-1}\mathcal{G}$ olsun. Demetlerin
$$ 0 \to j_!(\mathcal{G}|_U) \to \mathcal{G} \to i_\ast(\mathcal{G}|_Z) \to 0 $$ {#eq:shfc-open-closed}
dizisi tamdır.
:::

::: proof

1. Demetleştirme sapları değiştirmez. $x \in U$ için, $P$'nin sapını hesaplamaya $x \in V$ olan $V \subseteq U$ açık kümeleri yeter ve sap $\mathcal{F}_x$'tir. $x \notin U$ ise $x$'i içeren hiçbir açık küme $U$'nun içinde değildir ve $P_x = 0$'dır. $U$'nun açık alt kümeleri üzerinde $P$ ön demeti zaten $\mathcal{F}$ demetidir.
2. $Q(V)$, ifadedeki grup olsun. Destek üzerindeki koşul $V$'nin bir açık örtüsü üzerinde test edilebilir. Demek ki $Q$, $V \mapsto \mathcal{F}(U \cap V)$'nin bir alt demetidir. $V \subseteq U$ için $Q(V) = \mathcal{F}(V)$'dir. Demek ki bir $P \to Q$ morfizması vardır ve bu, $U$'nun noktalarındaki saplar üzerinde bir izomorfizmadır. $x \notin U$, $x \in V$ ve $s \in Q(V)$ olsun. $S = \operatorname{Supp} s$ kümesi $V$'de kapalıdır ve $x$'i içermez. $s$'nin $V \setminus S$'ye kısıtlaması $0$'dır, dolayısıyla $s$'nin $x$'teki filizi $0$'dır. Buradan $Q_x = 0 = P_x$ çıkar. $j_!\mathcal{F} \to Q$ morfizması bütün saplar üzerinde bir izomorfizmadır, dolayısıyla bir izomorfizmadır (@thm:shv-stalks-iso).
3. $j_!\mathcal{O}_U$'dan $\mathcal{G}$ demetine bir morfizma, $P$'den $\mathcal{G}$'ye ön demetlerin bir morfizmasıdır. $P(U) = \mathcal{O}_U(U)$ üzerinde doğrusaldır, dolayısıyla her $V \subseteq U$ üzerinde $1$'in $s$ görüntüsüyle, $a \mapsto a\,s|_V$ olarak belirlenir. $V \not\subseteq U$ için seçim yoktur. Tersine her $s \in \mathcal{G}(U)$ bu formülle bir morfizma verir.
4. Birinci dönüşüm, desteği kapalı olan bir kesiti $0$ ile genişlemesine gönderir. Sapları kontrol ediyoruz. $x \in U$'da dizi $0 \to \mathcal{G}_x \to \mathcal{G}_x \to 0 \to 0$, $x \in Z$'de ise $0 \to 0 \to \mathcal{G}_x \to \mathcal{G}_x \to 0$'dır.
:::

@fig:shfc-flasque içindeki resim 2. maddeyi gösterir. Solda $V$, $U \cap V$ ile $V \setminus \operatorname{Supp} s$ açık kümesi tarafından örtülür, dolayısıyla kesit $0$ ile sürdürülebilir.

::: figure fig:shfc-flasque {fig=g14-shfc-flasque width=0.95}
$U$ ve $V$ adlı iki açık küme ve bir demetin $U \cap V$ üzerindeki bir $s$ kesiti. Koyu küme $s$'nin desteğidir. Solda: destek $V$'de kapalıdır ve $s$, $j_!\mathcal{F}$'nin $V$ üzerindeki bir kesitidir. Sağda: destek, $V$'nin içinde $U$'nun sınırına ulaşır. $V$'de kapalı değildir ve $s$ böyle bir kesit değildir.
:::

3\. madde gereğince bir $s \in \mathcal{G}(U)$ kesiti ile bir $j_!\mathcal{O}_U \to \mathcal{G}$ morfizması aynı şeydir. Demek ki bütün $U$'lar için $j_!\mathcal{O}_U$ demetleri, $R$-modülleri için $R$ serbest modülünün yaptığı işi yapar. Her $\mathcal{G}$ için, $s \in \mathcal{G}(U)$ olan bütün $(U, s)$ ikilileri üzerinden bu morfizmaların toplamı bir $\bigoplus j_!\mathcal{O}_U \to \mathcal{G}$ epimorfizmasıdır.

::: example ex:shfc-two-point (İki noktalı bir uzay)
$X = \{\eta, s\}$, açık kümeleri $\varnothing$, $\{\eta\}$ ve $X$ olan uzay olsun. Bu, bir ayrık değerleme halkasının $\operatorname{Spec}$'inin uzayıdır. $X$ üzerindeki bir değişmeli grup demeti, $A_s = \mathcal{F}(X)$ ve $A_\eta = \mathcal{F}(\{\eta\})$ olmak üzere bir $A_s \to A_\eta$ homomorfizmasıdır. $U = \{\eta\}$ ve $U$ üzerindeki bir $A$ grubu için $j_!A$ demeti $0 \to A$'dır.

Global kesitler $s$'deki saptır. Demek ki $\Gamma(X, -)$ iki yandan tamdır ve her $\mathcal{F}$ ve her $i > 0$ için $H^i(X, \mathcal{F}) = 0$'dır (@ex:drvf-one-point). Bir demet, ancak ve ancak $A_s \to A_\eta$ örten ise [[flasque-sheaf|gevşektir]]. Demek ki $A \neq 0$ olan $j_!A$, $\Gamma(X, -)$ için asikliktir, ama gevşek değildir. Bir gevşek çözülümü şudur:
$$ 0 \to (0 \to A) \to (A \xrightarrow{1} A) \to (A \to 0) \to 0 . $$ {#eq:shfc-two-point-resolution}
Global kesitleri olan $A \xrightarrow{1} A$'nın ne $0$ derecesinde ne de $1$ derecesinde kohomolojisi vardır.
:::

## İnjektif $\mathcal{O}_X$-modülleri

$X$ üzerinde bir **injektif $\mathcal{O}_X$-modülü** (injective sheaf of modules), bütün $\mathcal{O}_X$-modüllerinin $\mathsf{Mod}(\mathcal{O}_X)$ kategorisinin bir [[injective-object|injektif nesnesidir]]. Bunlardan çok sayıda bulmak için injektif modülleri noktalara koyarız. $x \in X$ ve bir $E$ $\mathcal{O}_{X, x}$-modülü için $x_\ast E$, $x \in V$ için $(x_\ast E)(V) = E$, $x \notin V$ için $0$ olan [[skyscraper-sheaf|gökdelen demeti]] olsun. Bir $a \in \mathcal{O}_X(V)$ fonksiyonu $x$'teki filiziyle etki eder. @eq:resl-skyscraper-adjoint içindeki gibi, $x$'teki filizler şu birebir örten dönüşümü verir:
$$ \operatorname{Hom}_{\mathcal{O}_X}(\mathcal{F}, x_\ast E) \to \operatorname{Hom}_{\mathcal{O}_{X, x}}(\mathcal{F}_x, E) . $$ {#eq:shfc-skyscraper-adjoint}
Tersi, $u : \mathcal{F}_x \to E$'yi, $x \in V$ olan $V$ açık kümeleri üzerindeki $s \mapsto u(s_x)$ morfizmasına gönderir.

::: theorem thm:shfc-injectives (Yeterince injektif modül) {lean="none: Mathlib has it for sheaves of modules on a site as the class EnoughInjectives of a Grothendieck abelian category, in another form"}
$(X, \mathcal{O}_X)$ bir halkalı uzay olsun. Her $\mathcal{F}$ $\mathcal{O}_X$-modülünün, her $E_x$ injektif bir $\mathcal{O}_{X, x}$-modülü olmak üzere, bir $\prod_{x \in X} x_\ast E_x$ injektif $\mathcal{O}_X$-modülüne bir monomorfizması vardır.
:::

::: proof
$E$ injektif bir $\mathcal{O}_{X, x}$-modülü olsun. $x$'teki sapa geçiş iki yandan tamdır. @eq:shfc-skyscraper-adjoint gereğince $E \mapsto x_\ast E$ funktörü bu iki yandan tam funktörün sağ eşleniğidir. Demek ki $x_\ast E$, $\mathsf{Mod}(\mathcal{O}_X)$'te injektiftir (@prop:resl-adjoint). Modüllerin bir çarpımı her açık küme üzerinde alınır ve injektif nesnelerin bir çarpımı injektiftir (@exr:resl-product).

Her $x$ için, $\mathcal{F}_x$'i içeren injektif bir $E_x$ $\mathcal{O}_{X, x}$-modülü seçin. Bu, her halka üzerinde vardır (@thm:injf-enough-injectives). $\mathcal{F}_x \to E_x$ içermeleri bir $\mathcal{F} \to \prod_x x_\ast E_x$ morfizması verir. Bu morfizma bir $s$ kesitini filizlerinin ailesine gönderir. Bütün filizleri $0$ olan bir kesit $0$'dır, dolayısıyla morfizma bir monomorfizmadır.
:::

Demek ki $\mathsf{Mod}(\mathcal{O}_X)$'in yeterince injektif nesnesi vardır ve üzerindeki soldan tam funktörlerin sağ türetilmiş funktörleri vardır. Şimdi kohomolojiyi tanımlamanın iki yolu vardır: injektif modüllerle ya da injektif değişmeli grup demetleriyle. Bunlar farklı demetlerdir. $X$, halkası $\mathbb{F}_p$ olan tek bir nokta olsun. O zaman $\mathbb{F}_p$ kendi üzerinde modül olarak injektiftir, ama bölünebilir olmadığından injektif bir değişmeli grup değildir. İki türün ortak yanı bir sonraki lemmadır.

::: lemma lem:shfc-injective-flasque (İnjektif modüller gevşektir) {lean="none: Mathlib has no statement that connects injective sheaves of modules with flasque sheaves"}
$X$ üzerindeki her $\mathcal{I}$ injektif $\mathcal{O}_X$-modülü gevşektir.
:::

::: proof
$j : U \to X$ bir açık kümenin içermesi olsun. @prop:shfc-extension-zero önermesinin 4. maddesi gereğince $j_!\mathcal{O}_U \to \mathcal{O}_X$ morfizması bir monomorfizmadır. Demek ki
$$ \operatorname{Hom}_{\mathcal{O}_X}(\mathcal{O}_X, \mathcal{I}) \to \operatorname{Hom}_{\mathcal{O}_X}(j_!\mathcal{O}_U, \mathcal{I}) $$
dönüşümü örtendir. $X$'e ve $U$'ya uygulanan 3. madde gereğince bu, $\mathcal{I}(X) \to \mathcal{I}(U)$ kısıtlama dönüşümüdür.
:::

::: theorem thm:shfc-compare (Kohomolojiyi hesaplamanın iki yolu) {lean="none: the statement compares derived functors on sheaves of modules with those on sheaves of abelian groups, which Mathlib does not have"}
$(X, \mathcal{O}_X)$ bir halkalı uzay ve $R = \Gamma(X, \mathcal{O}_X)$ olsun. $\mathcal{F}$ $\mathcal{O}_X$-modülleri için $H^i_{\mathrm{mod}}(X, \mathcal{F})$, $\Gamma(X, -) : \mathsf{Mod}(\mathcal{O}_X) \to \mathsf{Mod}_R$'nin sağ türetilmiş funktörleri olsun.

1. $H^i_{\mathrm{mod}}(X, \mathcal{F})$ $R$-modülünün değişmeli grubu, $H^i(X, \mathcal{F})$ [[sheaf-cohomology|demet kohomolojisine]] doğal olarak izomorftur. Bu izomorfizmalar bağlantı dönüşümleriyle değişmelidir ve $i = 0$ için birim dönüşümdür.
2. 1\. maddeden gelen $R$-modülü yapısıyla, $\mathcal{O}_X$-modüllerinin bir morfizmasına ait $H^i(X, \mathcal{F}) \to H^i(X, \mathcal{G})$ dönüşümleri $R$-doğrusaldır. $\mathcal{O}_X$-modüllerinin bir kısa tam dizisinin bağlantı dönüşümleri de öyledir. Bir $a \in R$ elemanı $H^i(X, \mathcal{F})$ üzerinde, $a : \mathcal{F} \to \mathcal{F}$'nin indüklediği dönüşüm olarak etki eder.
3. $\mathcal{F} \to \mathcal{G}^\bullet$, gevşek olan $\mathcal{O}_X$-modülleriyle bir çözülüm olsun. O zaman $H^i(X, \mathcal{F})$, $H^i(\Gamma(X, \mathcal{G}^\bullet))$ $R$-modülüdür.
:::

::: proof

1. $\varphi : \mathsf{Mod}(\mathcal{O}_X) \to \mathsf{Sh}(X, \mathsf{Ab})$ ve $\psi : \mathsf{Mod}_R \to \mathsf{Ab}$, modül yapısını unutan funktörler olsun. İkisi de iki yandan tamdır; birincisi @prop:qcoh-abelian gereğince böyledir. @prop:drvf-exact-composite önermesini iki kez kullanırız. Birincisi, $\psi$ iki yandan tamdır, dolayısıyla $\psi H^i_{\mathrm{mod}}(X, -)$, $\mathcal{F} \mapsto \psi\Gamma(X, \mathcal{F}) = \Gamma(X, \varphi\mathcal{F})$'nin türetilmiş funktörüdür. İkincisi, $\varphi$ iki yandan tamdır ve injektif modülleri gevşek demetlere gönderir (@lem:shfc-injective-flasque). Bunlar asikliktir (@thm:drvf-flasque). Demek ki $\mathcal{F} \mapsto \Gamma(X, \varphi\mathcal{F})$'nin türetilmiş funktörü $H^i(X, \varphi\mathcal{F})$'dir.
2. $H^i_{\mathrm{mod}}$ funktörleri ve bağlantı dönüşümleri, $R$-modüllerinde ve $R$-doğrusal dönüşümlerde değer alır. Son iddia için $\mathcal{F} \to \mathcal{I}^\bullet$, $\mathsf{Mod}(\mathcal{O}_X)$'te bir injektif çözülüm olsun. Bütün $\mathcal{I}^n$'ler üzerinde $a$ ile çarpma, $a : \mathcal{F} \to \mathcal{F}$'yi genişleten bir kompleks morfizmasıdır. $\Gamma(X, \mathcal{I}^\bullet)$ üzerinde bu, $a$'nın etkisidir.
3. 1\. madde gereğince $\mathcal{G}^n$ demetleri $\Gamma(X, -) : \mathsf{Mod}(\mathcal{O}_X) \to \mathsf{Mod}_R$ için asikliktir. Demek ki @thm:drvf-acyclic bu funktöre uygulanır.
:::

Bundan sonra ikisi için de $H^i(X, \mathcal{F})$ yazarız. Bir $U$ açık kümesi için $H^i(U, \mathcal{F})$ grubu, $\Gamma(U, \mathcal{O}_X)$ üzerinde bir modüldür. $V \subseteq U$ için $H^i(U, \mathcal{F}) \to H^i(V, \mathcal{F})$ kısıtlaması $\Gamma(U, \mathcal{O}_X)$ üzerinde doğrusaldır. Bunu, gevşek modüllerle bir çözülüm üzerinde görürsünüz; orada bu, kesitlerin kısıtlamasıdır. Özel olarak, bir $k$ cismi üzerindeki bir $X$ şeması için bütün bu gruplar $k$ üzerinde vektör uzaylarıdır ve uzun tam dizilerin bütün dönüşümleri $k$-doğrusaldır.

Bunun bir sonucu tekrar tekrar kullanılır. $a \in \Gamma(X, \mathcal{O}_X)$, $a\mathcal{F} = 0$'ı sağlıyorsa her $i$ için $aH^i(X, \mathcal{F}) = 0$'dır. @eq:shfc-two-long dizisinde bütün dönüşümler $k$-doğrusaldır, dolayısıyla orada boyutları saymak anlamlıdır.

::: check chk:shfc-modules

1. $X = \operatorname{Spec} R$, kesirler cismi $K$ olan bir $R$ ayrık değerleme halkası için olsun ve $U = \{\eta\}$ olsun. $\mathcal{O}_X$, $j_!\mathcal{O}_U$ ve $j_\ast\mathcal{O}_U$ demetlerini $A_s \to A_\eta$ homomorfizmaları olarak yazın. Bunların hangileri gevşektir?
2. $U$ ve $V$, $U \cap V = \varnothing$ olan açık kümeler olsun. $U$'nun $j$ ve $V$'nin $i$ içermesi için $\operatorname{Hom}(j_!\mathcal{O}_U, i_!\mathcal{O}_V)$'yi hesaplayın.
3. $n \geq 1$ bir tam sayı ve $\mathcal{F}$, $n\mathcal{F} = 0$ olan bir değişmeli grup demeti olsun. $n$'nin her $H^i(X, \mathcal{F})$'yi sıfırladığını iki yolla gösterin.
4. @lem:shfc-injective-flasque lemmasının ispatı, kuazi koherent olması gerekmeyen $j_!\mathcal{O}_U$ biçimindeki $\mathcal{O}_X$-modüllerini nerede kullanır?
:::
