---
title: "Bir taban üzerinde demetler"
source: content/G13-schemes/01-locally-ringed-spaces/02-lrs-basis.md
source_hash: "bc06a3cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değerleri halka olan demetler

Bir $X$ topolojik uzayı üzerindeki bir $\mathcal{F}$ ön demetinin, her $U$ açık kümesi için bir $\mathcal{F}(U)$ *kesitler* kümesi ve $V \subseteq U$ için $s \mapsto s|_V$ kısıtlama dönüşümleri vardır. Bir açık örtünün kümeleri üzerindeki, kesişimlerde uyuşan kesitler, birleşim üzerindeki yalnız bir kesitten geldiğinde bir demettir (@def:shv-sheaf). $\mathcal{F}(U)$ için $\Gamma(U, \mathcal{F})$ de yazarız.

Bir *değişmeli grup demetinde* her $\mathcal{F}(U)$ bir değişmeli gruptur, bir *halka demetinde* $1$'li bir değişmeli halkadır ve kısıtlama dönüşümleri ile morfizmalar homomorfizmalardan oluşur. Hangi değerleri kastettiğini söylemeyen bir önerme üçü için de geçerlidir.

Boş kümenin, hiçbir kümesi olmayan bir örtüsü vardır. Demek ki demet koşulu, $\mathcal{F}(\varnothing)$'nin yalnız bir elemanı olduğunu söyler. Bir halka demeti için bu, $0 = 1$ olan sıfır halkasıdır.

$\mathcal{F}_x$ sapı $x$'teki filizlerden oluşur (@def:shv-stalk) ve bir $s$ kesitinin filizi için $s_x$ yazarız. Bir halka demetinin sapları halkalardır. Bir kesit, bütün filizleri $0$ olduğunda $0$'dır (@prop:shv-germs-equal) ve demetlerin bir morfizması, ancak ve ancak her sap üzerinde birebir örten ise bir izomorfizmadır (@thm:shv-stalks-iso).

## Bir taban üzerinde tanım

Bölüm 2'de, bir $A$ halkasının spektrumunun bazı açık kümeleri üzerindeki fonksiyonları bileceğiz: $D(f)$ üzerinde bunlar $a/f^n$ kesirleridir. Başka açık kümeler için böyle bir formül yoktur. $D(f)$ kümeleri bir taban oluşturur ve $D(f) \cap D(g) = D(fg)$'dir.

::: definition def:lrs-basis-sheaf (Bir taban üzerinde demet) {lean="none: the definition uses sheaves on a basis together with their extension to all open sets, which this library has not stated yet"}
$\mathcal{B}$, $X$'in topolojisinin, sonlu kesişimler altında kapalı olan bir [[topological-space|tabanı]] olsun: $U, V \in \mathcal{B}$ ise $U \cap V \in \mathcal{B}$'dir. Bir $\mathcal{B}$ için **taban üzerinde demet** (sheaf on a basis), her $U \in \mathcal{B}$'ye bir $\mathcal{F}(U)$ kümesi ve $\mathcal{B}$'nin üyelerinin her $V \subseteq U$ kapsamasına bir $\mathcal{F}(U) \to \mathcal{F}(V)$ kısıtlama dönüşümü verir. $U$'nun kendisine kısıtlama birim dönüşümdür, kısıtlamaların bileşkesi kısıtlamadır ve şu sağlanır.

$U, U_i \in \mathcal{B}$ olan her $U = \bigcup_i U_i$ örtüsü ve bütün $i, j$ için $s_i|_{U_i \cap U_j} = s_j|_{U_i \cap U_j}$ olan her $s_i \in \mathcal{F}(U_i)$ ailesi için, bütün $i$'ler için $s|_{U_i} = s_i$ olan yalnız bir $s \in \mathcal{F}(U)$ vardır.

$\mathcal{F}(U)$ kümeleri değişmeli grup ya da halka ve kısıtlama dönüşümleri homomorfizma ise, taban üzerinde bir değişmeli grup demetinden ya da bir halka demetinden söz ederiz.
:::

$X$ uzayının kendisi $\mathcal{B}$'de olmak zorunda değildir. İki üye ayrık olur olmaz boş küme $\mathcal{B}$'dedir ve o zaman $\mathcal{F}(\varnothing)$'nin yalnız bir elemanı vardır.

::: example ex:lrs-interval-basis (Aralıklar üzerinde sabitler)
$\mathcal{B}$, boş kümeden ve $X = \mathbb{R}$'nin sınırlı açık aralıklarından oluşsun ve $A$ bir küme olsun. Her $I \ne \varnothing$ aralığı için, kısıtlama dönüşümü olarak birim dönüşümle, $\mathcal{F}(I) = A$ koyun ve $\mathcal{F}(\varnothing)$ bir nokta olsun. Bu, $\mathcal{B}$ üzerinde bir demettir. Gerçekten, boş olmayan $I_i$ aralıkları $I$'yı örtsün ve $I_i$ ile $I_j$ kesişiyorsa $a_i = a_j$ olan $a_i \in A$ elemanları verilsin. Sabit tutulan bir $l$ indisi için, $a_i = a_l$ olan $I_i$'lerin birleşimi ile ötekilerin birleşimi açık ve ayrıktır. $I$ bağlantılı olduğundan ikincisi boştur.

$W = (0, 1) \cup (2, 3)$ üzerindeki bir kesit her aralık için bir eleman olmalıdır, dolayısıyla orada $A \times A$ değerini isteriz. $X$ üzerindeki, bu değerlere sahip demet $\underline{A}$ sabit demetidir (@def:shv-constant).
:::

## Bütün açık kümelere genişletme

$W$ üzerindeki bir kesit, @fig:lrs-basis içindeki gibi, $W$'nin içindeki temel kümeler üzerinde birbirine uyan kesitlerin bir ailesi olacaktır.

::: figure fig:lrs-basis {fig=g13-lrs-basis width=0.9}
Üç temel kümenin birleşimi olan bir $W$ açık kümesi. $W$ üzerindeki bir kesit, temel kümeler üzerindeki $s_i$ kesitlerinin bir ailesidir. Yine bir temel küme olan her kesişimde kısıtlamalar eşittir.
:::

::: theorem thm:lrs-basis (Bir taban üzerindeki bir demet yalnız bir demete genişler) {lean="none: the statement uses sheaves on a basis, which this library has not stated yet"}
$\mathcal{F}$, $X$'in sonlu kesişimler altında kapalı bir $\mathcal{B}$ tabanı üzerinde bir küme, değişmeli grup ya da halka demeti olsun.

1. $X$ üzerinde bir $\mathcal{F}'$ demeti ve $U \in \mathcal{B}$ için kısıtlama dönüşümleriyle değişmeli olan $\iota_U : \mathcal{F}(U) \to \mathcal{F}'(U)$ izomorfizmaları vardır.
2. $\mathcal{F}'_x$ sapı, $\mathcal{F}(U)$'ların $x \in U$ olan $U \in \mathcal{B}$'ler üzerinden kolimitidir.
3. $\mathcal{G}$, $X$ üzerinde bir demet ve $U \in \mathcal{B}$ için $\alpha_U : \mathcal{F}(U) \to \mathcal{G}(U)$, kısıtlama dönüşümleriyle değişmeli olan dönüşümler (gruplar ya da halkalar için homomorfizmalar) olsun. Her $U \in \mathcal{B}$ için $\varphi_U \circ \iota_U = \alpha_U$ olan yalnız bir $\varphi : \mathcal{F}' \to \mathcal{G}$ morfizması vardır.
4. $(\mathcal{F}', \iota)$ ikilisi, biricik bir izomorfizma farkıyla biriciktir.
:::

::: proof
*Kuruluş.* Bir $W$ açık kümesi için $\mathcal{F}'(W)$; $U \subseteq W$ olan her $U \in \mathcal{B}$ için bir $s_U \in \mathcal{F}(U)$ içeren ve $V \subseteq U$ olduğunda $s_U|_V = s_V$ olan bütün $(s_U)$ ailelerinin kümesi olsun. $W' \subseteq W$ için kısıtlama dönüşümü, $U \subseteq W'$ olan bileşenleri tutar. Değişmeli gruplar ya da halkalar için $\mathcal{F}'(W)$, bir çarpımın bir alt grubu ya da bir alt halkasıdır.

*Taban üzerindeki değerler.* $W \in \mathcal{B}$ ve $\iota_W(s) = (s|_U)_{U \subseteq W}$ olsun. Uyumlu bir aile, $\mathcal{F}(W)$'nin herhangi bir elemanı olabilen, $U = W$'deki bileşeniyle belirlenir. Demek ki $\iota_W$ birebir örtendir ve kısıtlamalarla değişmelidir.

*Demet koşulu.* $W = \bigcup_i W_i$ bir açık örtü ve $\sigma_i \in \mathcal{F}'(W_i)$, bütün $W_i \cap W_j$'ler üzerinde uyuşan aileler olsun. Bir $i$ için $V \subseteq W_i$ ise $V \in \mathcal{B}$'ye *küçük* diyelim. Küçük bir $V$ için $t_V$, $\sigma_i$'nin $V$'deki bileşeni olsun. $V \subseteq W_j$ de doğruysa $\sigma_j$'nin $V$'deki bileşeni aynıdır, çünkü $V \subseteq W_i \cap W_j$'dir. Demek ki $t_V$, $i$'ye bağlı değildir ve $V' \subseteq V$ için $t_V|_{V'} = t_{V'}$'dir.

$U \in \mathcal{B}$ ve $U \subseteq W$ olsun. Her $x \in U$, $\mathcal{B}$'nin, bir $U \cap W_i$ açık kümesinin içindeki bir üyesindedir. Dolayısıyla $V \subseteq U$ küçük kümeleri $U$'yu örter. Bunların ikisi için $V \cap V'$, $\mathcal{B}$'de bir küçük kümedir ve $t_V$ ile $t_{V'}$'nün ikisi de $t_{V \cap V'}$'ye kısıtlanır. $\mathcal{F}$, $\mathcal{B}$ üzerinde bir demet olduğundan, bütün küçük $V \subseteq U$'lar için $s_U|_V = t_V$ olan yalnız bir $s_U \in \mathcal{F}(U)$ vardır.

$\mathcal{B}$'de $U' \subseteq U$ için $s_U|_{U'}$ kesiti, her küçük $V \subseteq U'$ için $t_V$'ye kısıtlanır, dolayısıyla $s_{U'}$'dür. Bu yüzden $s = (s_U)$, $\mathcal{F}'(W)$'dedir. $U \subseteq W_i$ ise $U$ küçüktür ve $s_U = t_U$'dur, dolayısıyla $s|_{W_i} = \sigma_i$'dir. Bu kısıtlamalara sahip başka herhangi bir kesitin bileşenleri $t_V$'lere kısıtlanır, dolayısıyla $s$'ye eşittir. $\varnothing \in \mathcal{B}$ ise $\mathcal{F}(\varnothing)$'nin yalnız bir elemanı olduğundan, bu akıl yürütme boş örtüsüyle $W = \varnothing$'yi de kapsar.

*Saplar.* $x$ çevresindeki her açık küme, $x$ çevresinde bir $U \in \mathcal{B}$ içerir. Demek ki $x$'teki her filiz böyle bir $U$ üzerindeki bir kesitten gelir. $\mathcal{B}$'deki $U$ ve $V$ üzerindeki iki kesitin filizi aynıysa, $\mathcal{B}$'nin, $x$ çevresindeki ve $U \cap V$'nin içindeki bir üyesi üzerinde uyuşurlar. Bu, kolimitin @prop:lim-filtered-set içindeki betimlemesidir.

*Morfizmalar.* $s \in \mathcal{F}'(W)$'nin bileşenleri $s_U$ olsun. $U \in \mathcal{B}$, $U \subseteq W$ için $\alpha_U(s_U) \in \mathcal{G}(U)$ kesitleri kesişimler üzerinde uyuşur, çünkü bunlar $\mathcal{B}$'dedir. $U$ kümeleri $W$'yi örter. Demek ki bunlara kısıtlanan yalnız bir $\varphi_W(s) \in \mathcal{G}(W)$ vardır ve istenen özelliği taşıyan bir morfizmanın değeri bu olmalıdır. $W \in \mathcal{B}$ için $\alpha_W(s_W)$ kesitinin kısıtlamaları bunlardır, dolayısıyla $\varphi_W \circ \iota_W = \alpha_W$'dir. $\mathcal{G}$'nin temel kümelere aynı kısıtlamalara sahip kesitleri eşittir. Demek ki $\varphi_W$ dönüşümleri kısıtlamalarla değişmelidir ve $\alpha_U$'lar homomorfizma olduğunda onlar da homomorfizmadır.

*Biriciklik.* $(\mathcal{F}'', \iota'')$, 1. maddedeki gibi başka bir ikili olsun. Son paragraf yalnızca $\mathcal{F}'$'nün, taban üzerindeki değerleri $\mathcal{F}(U)$ olan bir demet olduğunu kullandı. Demek ki 3. madde, $\iota$ izomorfizmalarına uyan $\mathcal{F}' \to \mathcal{F}''$ ve $\mathcal{F}'' \to \mathcal{F}'$ morfizmalarını verir. İki bileşke de onlara uyar, dolayısıyla 3. maddedeki biriciklik gereğince birim dönüşümlerdir.
:::

Bundan sonra genişletilmiş demet için de $\mathcal{F}$ yazarız. @exr:lrs-basis-morphisms, kesişimler altında kapalı olması gerekmeyen bir tabanı ele alır, @exr:lrs-basis-stalks ise genişletmeyi demetleştirmeyle karşılaştırır.

::: example ex:lrs-two-point (İki noktası olan ve bunlardan yalnız biri açık olan uzay)
$X = \{s, \eta\}$, açık kümeleri $\varnothing$, $\{\eta\}$ ve $X$ olan uzay olsun. $\eta$ noktası açıktır. $s$ noktası kapalıdır ve biricik açık komşuluğu $X$'tir. $X$ ve $\{\eta\}$ kümeleri kesişimler altında kapalı bir taban oluşturur. Bunlardan birinin, tabanın üyeleriyle her örtüsü kümenin kendisini içerir, dolayısıyla @def:lrs-basis-sheaf koşulu her zaman doğrudur. Bu yüzden $X$ üzerindeki bir halka demeti, şöyle bir halka homomorfizmasıyla aynı şeydir:
$$ \mathcal{F}(X) = R \longrightarrow K = \mathcal{F}(\{\eta\}) . $$
Saplar $\mathcal{F}_s = R$ ve $\mathcal{F}_\eta = K$'dir. (F6 bunu kümeler için @prop:shv-sierpinski önermesinde yapar.)

Kesirler cismi $K$ olan bir $R$ [[discrete-valuation-ring|ayrık değerleme halkası]] alın; örneğin $\mathbb{Q}$'daki $\mathbb{Z}_{(p)}$'yi ya da $K = k(t)$'deki, $h(0) \ne 0$ olan bütün $g/h$ kesirlerinin halkasını. İkinci durumda $s$'yi $0$ noktası, $\eta$'yı ise $0$'ın, $0$'ı çıkarılmış minicik bir komşuluğu olarak düşünün. Bir rasyonel fonksiyon $\{\eta\}$ üzerinde bir kesittir ve $0$'da kutbu olmadığında $s$ üzerine genişler.
:::

## Sonlu sayıda kümeyle örtüler

Bölüm 2'de bir $D(f)$ temel kümesinin her örtüsünün sonlu bir alt örtüsü vardır (@exr:prsp-basic-open).

::: proposition prop:lrs-finite-covers (Sonlu örtüler yeter) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{B}$, sonlu kesişimler altında kapalı bir taban olsun. $\mathcal{B}$'nin bir üyesinin $\mathcal{B}$'nin üyeleriyle her örtüsünün sonlu bir alt örtüsü olduğunu varsayın. Kısıtlama dönüşümleri olan bir $\mathcal{F}$ kuralı @def:lrs-basis-sheaf koşulunu bütün sonlu örtüler için sağlıyorsa $\mathcal{B}$ üzerinde bir demettir.
:::

::: proof
$U = \bigcup_{i \in I} U_i$, $\mathcal{B}$'de bir örtü olsun ve ortak kısımlarda uyuşan $s_i$ kesitleri verilsin. $j \in J$ olan $U_j$'ler $U$'yu örtecek biçimde sonlu bir $J \subseteq I$ kümesi seçin. Bütün $j \in J$ için $s|_{U_j} = s_j$ olan yalnız bir $s \in \mathcal{F}(U)$ vardır. Her $i \in I$ için $s|_{U_i} = s_i$ olduğunu göstermeliyiz. $j \in J$ olan $U_i \cap U_j$ kümeleri, $U_i$'nin $\mathcal{B}$'de sonlu bir örtüsüdür ve bunlar üzerinde $s$, $s_j|_{U_i \cap U_j} = s_i|_{U_i \cap U_j}$'ye kısıtlanır. Demek ki $s|_{U_i}$ ile $s_i$'nin sonlu bir örtüye kısıtlamaları aynıdır ve bunlar eşittir.
:::

::: check chk:lrs-basis
1. @thm:lrs-basis ispatında, $\mathcal{B}$'nin kesişimler altında kapalı olduğunu kullanan iki yer bulun.
2. $\mathcal{F}$, @ex:lrs-interval-basis örneğinin $A = \mathbb{Z}$ ile demeti ve $W$, tam sayı olmayan gerçek sayıların kümesi olsun. $\mathcal{F}(W)$ nedir?
3. @ex:lrs-two-point uzayı üzerinde, hangi $R \to K$ halka homomorfizmaları için demet bir $\underline{A}$ sabit demetidir?
4. $X \ne \varnothing$ iken bir halka demetinin $\mathcal{F}(X)$ halkası sıfır halkası olabilir mi? O zaman saplar nelerdir?
:::
