---
title: "Normal şemalar ve normalleştirme"
source: content/G13-schemes/05-properties-of-morphisms/08-mph-normal.md
source_hash: "c38ff18c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eksik olan bir fonksiyon

Bir $k$ cismi üzerindeki $y^2 = x^3$ sivri noktalı eğrisinde $t = y/x$ bölümü, $t^2 = x$ olan bir rasyonel fonksiyondur. Demek ki $t$, $k[x, y]/(y^2 - x^3)$ halkası üzerinde tamdır. Ama $t$, $k[t^2, t^3]$ olan bu halkada değildir. Aynısı sayılar kuramında da olur: $\varphi = (1 + \sqrt{5})/2$ sayısı $\varphi^2 = \varphi + 1$'i sağlar ve $\mathbb{Z}[\sqrt{5}]$'in elemanlarının bir kesridir, ama bir elemanı değildir. Bir $A$ tamlık bölgesine, kesirler cisminin $A$ üzerinde tam olan her elemanı $A$'da ise [[integrally-closed-domain|tam kapalı]] denir (@def:intx-normal).

::: definition def:mph-normal (Normal şema)
Her $x \in X$ için $\mathcal{O}_{X,x}$ yerel halkası tam kapalı bir tamlık bölgesi ise bir $X$ şemasına bir **normal şema** (normal scheme) denir.
:::

::: lean def:mph-normal
:::

::: proposition prop:mph-normal-affine (Afin parçalar üzerinde normal şemalar) {lean="none: the proof is long and is left to a later pass"}
1. Bir $A$ tamlık bölgesinin $\operatorname{Spec} A$ şeması, ancak ve ancak $A$ tam kapalı ise normaldir.
2. Bir $X$ tamlık şeması, ancak ve ancak boş olmayan afin açık kümelerle bir örtünün bütün $U$ üyeleri için $\mathcal{O}_X(U)$ tam kapalı ise normaldir. O zaman boş olmayan her $U$ açık kümesi için $\mathcal{O}_X(U)$ tam kapalıdır.
:::

::: proof
Madde 1, @prop:intx-normal-local önermesinin 2. maddesidir, çünkü yerel halkalar $A_{\mathfrak{p}}$'lerdir. 2. maddenin birinci cümlesi çıkar, çünkü $\mathcal{O}_X(U)$ halkaları tamlık bölgeleridir. Son cümle için $U$ boş olmayan bir açık küme ve $c \in K(X)$, $\mathcal{O}_X(U)$ üzerinde tam olsun. $U' \ne \varnothing$ olan her $U' \subseteq U$ afin açık kümesi için $c$ elemanı $\mathcal{O}_X(U')$ üzerinde tamdır, dolayısıyla $\mathcal{O}_X(U')$'dedir. Bu fonksiyonlar $K(X)$'te uyuşur, dolayısıyla $U$ üzerinde bir fonksiyona yapışırlar.
:::

Bir tek türlü çarpanlama bölgesi tam kapalıdır (@prop:intx-ufd-normal). Demek ki $\operatorname{Spec}\mathbb{Z}$, $\mathbb{A}^n_k$, $\mathbb{A}^n_{\mathbb{Z}}$, $\mathbb{P}^n_k$ ve $\mathbb{P}^n_{\mathbb{Z}}$ normaldir. Normal şemaların bir ayrık birleşimi normaldir, dolayısıyla normal bir şema indirgenemez olmak zorunda değildir. $k[x, y]/(y^2 - g(x))$ için $g$'nin kare çarpanlarıyla bir test vardır (@exr:mph-normal-double-cover).

## Normalleştirme

Eksik fonksiyonları eklemek istiyoruz. Bir afin açık küme üzerinde tam kapanışı alırız. Parçalar birbirine uyar mı ve yeni halka ne kadar büyüktür?

İkinci soruyla başlıyoruz. Sonlu tam kapanışlar üzerine @thm:intx-finite-closure ayrılabilir bir genişleme ister ve mükemmel olmayan bir cisim üzerinde bu sağlanmayabilir. Polinom halkaları için bunun çevresinden dolaşan bir yol vardır.

::: lemma lem:mph-finite-closure (Bir polinom halkasının sonlu kapanışı) {lean="none: the proof is long and is left to a later pass"}
$k$ bir cisim, $P = k[y_1, \dots, y_d]$, kesirler cismi $F$ olan bir polinom halkası ve $L$, $F$'nin sonlu bir genişlemesi olsun. $P$'nin $L$'deki tam kapanışı sonlu bir $P$-modülüdür.
:::

::: proof
$k$'nin karakteristiği $0$ ise $L$, $F$ üzerinde ayrılabilirdir. $P$ halkası Noether'dir ve tam kapalıdır, dolayısıyla @thm:intx-finite-closure iddiayı verir. $k$'nin karakteristiği $p > 0$ ve $\Omega$, $L$'nin bir cebirsel kapanışı olsun. $L = F(a_1, \dots, a_r)$ yazın.

*Daha büyük bir taban.* @prop:sepn-inseparable-form önermesinin tekrar tekrar kullanılmasıyla $a_i$'nin $F$ üzerindeki minimal polinomu $g_i(z^q)$ biçimindedir; burada $g_i \in F[z]$ ayrılabilirdir ve $q$, $p$'nin bir kuvvetidir. Yalnızca $a_i$'nin $g_i(z^q)$'nun bir sıfırı olmasını istersek bütün $i$'ler için tek bir $q$ alabiliriz. $q'$'den daha büyük bir $q$ kuvvetine geçmek için $g_i$'nin katsayılarının yerine onların $q/q'$ üslü kuvvetlerini koyun. Yeni polinomun sıfırları eski sıfırların kuvvetleridir ve bunlar hâlâ farklıdır. $g_i$'lerin katsayıları $P$'deki polinomların bölümleridir. $k' \subseteq \Omega$, $k$'nin, bu polinomlarda ortaya çıkan sonlu sayıda $k$ elemanının $q$'uncu kökleriyle üretilen genişlemesi olsun. $k$ üzerinde sonludur. Şu halkayı alın:
$$ P' = k'[y_1^{1/q}, \dots, y_d^{1/q}] \subseteq \Omega , $$ {#eq:mph-purely-inseparable}
ve $E$ onun kesirler cismi olsun. $y_i^{1/q}$ elemanları cebirsel bağımsızdır, dolayısıyla $P'$, $k'$ üzerinde bir polinom halkasıdır. Sonlu bir $P$-modülüdür: $k'$'nün $k$ üzerindeki bir tabanı ile $y_i^{1/q}$'larda üsleri $q$'dan küçük olan tek terimlilerin çarpımları onu üretir.

*Daha büyük taban üzerinde ayrılabilir.* $g_i$'nin her katsayısı $E$'de bir $q$'uncu kuvvettir. Demek ki derecesi $g_i$'nin derecesi olan $h_i \in E[z]$ ile $g_i(z^q) = h_i(z)^q$'dur. $h_i$'nin sıfırlarının $q$'uncu kuvvetleri $g_i$'nin sıfırlarıdır ve bunlar farklıdır. Demek ki $h_i$'nin farklı sıfırlarının sayısı derecesine eşittir ve $h_i$ ayrılabilirdir. $h_i(a_i) = 0$ olduğundan $L' = E(a_1, \dots, a_r)$ cismi $E$'nin sonlu ayrılabilir bir genişlemesidir.

*Sonuç.* $P'$ halkası Noether'dir ve tam kapalıdır. @thm:intx-finite-closure gereğince $P'$'nün $L'$'deki $C'$ tam kapanışı sonlu bir $P'$-modülüdür, dolayısıyla sonlu bir $P$-modülüdür. $P$'nin $L$'deki tam kapanışı $C'$'nün bir $P$-alt modülüdür. $P$ halkası Noether'dir, dolayısıyla alt modül sonlu üreteçlidir.
:::

::: theorem thm:mph-normalization (Normalleştirme) {lean="none: the proof is long and is left to a later pass"}
$X$, fonksiyon cismi $K$ olan bir tamlık şeması ve $L$, $K$'nin bir cebirsel genişleme cismi olsun.

1. Fonksiyon cismi $L$ olan bir $X'$ tamlık şeması ve şu özelliği taşıyan bir $\nu : X' \to X$ tam morfizması vardır. $X$'in boş olmayan her $U$ afin açık kümesi için $\nu^{-1}(U)$ şeması, $\mathcal{O}_X(U)$'nun $L$'deki tam kapanışının spektrumudur. $X'$ şeması normaldir ve $\nu$ örtendir.
2. $T$ normal bir tamlık şeması, $g : T \to X$ görüntüsü yoğun olan bir morfizma ve $\sigma : L \to K(T)$, $K$ üzerinde bir homomorfizma olsun. $\nu \circ h = g$ olan ve fonksiyon cisimleri üzerinde $\sigma$'yı veren tam olarak bir $h : T \to X'$ morfizması vardır.
3. $X$ bir $k$ cismi üzerinde sonlu tipli ve $L$, $K$ üzerinde sonlu olsun. O zaman $\nu$ sonlu bir morfizmadır.
4. $R$, bir $K$ sayı cisminde bir düzen olmak üzere $X = \operatorname{Spec} R$ olsun. Bu, $K$'nin, sonlu bir $\mathbb{Z}$-modülü olan ve kesirler cismi $K$ olan bir alt halkasıdır. $L$, $K$ üzerinde sonlu olsun. O zaman $\mathcal{O}_L$, $L$'nin tam sayılar halkası olmak üzere $X' = \operatorname{Spec}\mathcal{O}_L$'dir ve $\nu$ sonludur.
:::

::: proof
1. Boş olmayan bir $U = \operatorname{Spec} A$ afin açık kümesi için $A'$, $A$'nın $L$'deki tam kapanışı ve $U$'ya giden $\nu_U$ morfizmasıyla $X'_U = \operatorname{Spec} A'$ olsun. @lem:intx-denominators gereğince $A'$'nün kesirler cismi $L$'dir. $L$'nin, $A'$ üzerinde tam olan bir elemanı $A$ üzerinde tamdır, dolayısıyla $A'$ tam kapalıdır. Sıfırdan farklı bir $a \in A$ için, @prop:intx-normal-local önermesinin 1. maddesi gereğince, $A_a$'nın $L$'deki tam kapanışı $A'_a$'dır. Demek ki $\nu_U^{-1}(U_a) = X'_{U_a}$'dır.

   $U$ ve $V$ boş olmayan afin açık kümeler olsun. @prop:schm-basis önermesinin 3. maddesi gereğince $U \cap V$, ikisinin de temel açık kümesi olan boş olmayan $W$ açık kümeleriyle örtülür. $W$ üzerinde hem $X'_U$ hem de $X'_V$, $L$'nin aynı alt halkasının, $\mathcal{O}_X(W)$'nin tam kapanışının, spektrumudur. Bu halkanın birim dönüşümü $W$ üzerinde bir izomorfizma verir. Bu izomorfizmalar daha küçük kümeler üzerinde uyuşur, dolayısıyla $U \cap V$ üzerinde bir izomorfizmaya yapışırlar. Koçevrim koşulu sağlanır, çünkü bütün dönüşümler $L$'nin alt halkalarının birim dönüşümleridir. @thm:schm-glue gereğince bir $X'$ şeması ve $\nu^{-1}(U) = X'_U$ olan bir $\nu$ morfizması elde ederiz.

   $\nu$ morfizması tamdır. $A \subseteq A'$ olduğundan @thm:intx-lying-over gereğince örtendir. $X'$ şemasının, jenerik noktaları aynı $\operatorname{Spec} L$ olan tamlık şemalarıyla bir örtüsü vardır. Demek ki indirgenemez ve indirgenmiştir ve @prop:schm-integral gereğince bir tamlık şemasıdır. @prop:mph-normal-affine gereğince normaldir.
2. *Afin şemalar.* $T = \operatorname{Spec} C$ ve $X = \operatorname{Spec} A$ olsun. $g$'nin görüntüsü yoğundur, dolayısıyla $A \to C$ birebirdir ve jenerik nokta jenerik noktaya gider. $b \in A'$ için $\sigma(b) \in K(T)$ elemanı $A$ üzerinde, bu yüzden $C$ üzerinde tamdır. $C$ tamlık bölgesi tam kapalıdır, dolayısıyla $\sigma(b) \in C$'dir. Demek ki $\sigma$, $A$ üzerinde bir $A' \to C$ homomorfizmasına kısıtlanır ve bu $h$'yi verir. Biriciktir, çünkü $C \to K(T)$ birebirdir.

   *Genel durum.* $T$'yi, görüntüleri $X$'in afin açık kümelerinde olan boş olmayan afin açık kümelerle örtün. Bu parçalar üzerindeki $h$ morfizmaları biriciklik gereğince ortak kısımlarda uyuşur ve yapışırlar.
3. $U = \operatorname{Spec} A$ boş olmayan bir afin açık küme olsun. @prop:nlst-finite-field-normalization gereğince $A$, bir $P = k[y_1, \dots, y_d]$ polinom halkası üzerinde sonludur. Demek ki $K$ ve $L$, $P$'nin kesirler cisminin sonlu genişlemeleridir. $A$'nın $L$'deki $A'$ tam kapanışı, $P$'nin $L$'deki tam kapanışıdır (@prop:intx-tower). @lem:mph-finite-closure gereğince sonlu bir $P$-modülüdür, dolayısıyla sonlu bir $A$-modülüdür.
4. $R$ düzeni, kesirler cismi $K$ olan sonlu bir $\mathbb{Z}$-modülüdür. Demek ki $L$'deki tam kapanışı $\mathbb{Z}$'nin tam kapanışıdır ve bu $\mathcal{O}_L$'dir. $L/\mathbb{Q}$ genişlemesi ayrılabilirdir, dolayısıyla @thm:intx-finite-closure gereğince $\mathcal{O}_L$ sonlu bir $\mathbb{Z}$-modülü, sonra da sonlu bir $R$-modülüdür.
:::

$\nu$ ile birlikte $X'$ şeması, *$X$'in $L$'deki normalleştirmesidir*. $L = K$ için bu, $X$ için **tamlık şemasının normalleştirmesi**dir (normalization of an integral scheme). Bu durumda 2. madde şunu söyler: normal bir tamlık şemasından $X$'e giden, görüntüsü yoğun olan her morfizma normalleştirme üzerinden tam olarak bir biçimde çarpanlanır. G7'de bu, varyeteler için @thm:vspc-normalization teoremidir.

Normalleştirme daha çok durumda sonludur. $\mathbb{Z}$ üzerinde sonlu tipli her $X$ tamlık şeması için normalleştirme, Nagata halkaları kuramı gereğince, sonlu bir morfizmadır [@stacksproject2026, Tag 0335 ve 035S]. Bunu ispatlamıyoruz. Keyfî bir Noether tamlık şeması için $\nu$ tamdır, ama sonlu olmak zorunda değildir. Bir örnek, [@stacksproject2026, Tag 09E1] içindeki $R$ halkasıdır.

## Üç normalleştirme

Sıradaki iki örnek @fig:mph-normalization içindeki normalleştirmeleri hesaplar.

::: figure fig:mph-normalization {fig=g13-mph-normalization width=0.95}
Üç normalleştirme. Solda: doğru sivri noktalı eğriye gider, tekil nokta üzerinde tek bir nokta vardır. Ortada: doğru düğümlü eğriye gider, tekil nokta üzerinde iki nokta vardır. Sağda: $\operatorname{Spec}\mathbb{Z}[\varphi]$, $\operatorname{Spec}\mathbb{Z}[\sqrt{5}]$'e gider; $2$, $3$, $5$ ve $7$ üzerindeki kalan sınıfı cisimleri de gösterilmiştir. $2$'deki çift katlı noktanın üzerinde, kalan sınıfı cisminin $4$ elemanı olan tek bir nokta bulunur.
:::

::: example ex:mph-cusp-node (Sivri noktalı eğri ve düğümlü eğri)
1. *Sivri noktalı eğri.* $A = k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$ halkasının kesirler cismi, $t = y/x$ ile, $k(t)$'dir. Tam kapanış $t$'yi içerir ve $k[t]$ tam kapalıdır. Demek ki $A' = k[t]$'dir ve normalleştirme $\mathbb{A}^1_k \to \operatorname{Spec} A$, $t \mapsto (t^2, t^3)$'tür. Orijin üzerindeki lif $\operatorname{Spec} k[t]/(t^2, t^3)$, yani tek bir çift katlı noktadır. Morfizma birebir örtendir, sonludur ve bir izomorfizma değildir (@exr:mph-bijective).
2. *Düğümlü eğri.* $k$'de $2 \ne 0$ ve $A = k[x, y]/(y^2 - x^2(x + 1))$ olsun. $t = y/x$ için $t^2 = x + 1$'dir. Demek ki $x = t^2 - 1$ ve $y = t^3 - t$, $k[t]$'dedir ve $A' = k[t]$'dir. Orijin üzerindeki lif $t^2 - 1 = 0$ ile verilir. $t = 1$ ve $t = -1$ noktalarının ikisinden, iki dalın eğimlerinden oluşur.
:::

::: example ex:mph-normal-root-five (Tam sayılar üzerinde iki çift katlı nokta)
$R = \mathbb{Z}[\sqrt{5}]$ olsun. @prop:intx-quadratic gereğince tam kapanış, $\varphi = (1 + \sqrt{5})/2$ ile $\mathcal{O} = \mathbb{Z}[\varphi]$'dir. $2\varphi = 1 + \sqrt{5}$ olduğundan $2\mathcal{O} \subseteq R$'dir. Demek ki $R[1/2] = \mathcal{O}[1/2]$'dir ve $\nu$, $2$ asalının dışında bir izomorfizmadır. Özel olarak $\operatorname{Spec} R$'nin, @ex:mph-root-five örneğindeki $5$ üzerindeki çift katlı noktası normal bir noktadır.

$2$ üzerinde $\operatorname{Spec} R$ şemasının, kalan sınıfı cismi $\mathbb{F}_2$ olan tek bir noktası, $\mathfrak{p} = (2, 1 + \sqrt{5})$, vardır. $\mathcal{O}$'da bu ideal $2\mathcal{O}$'yu üretir. Demek ki $\nu$'nün lifi $\mathcal{O}/2\mathcal{O} = \mathbb{F}_2[z]/(z^2 - z - 1) = \mathbb{F}_4$'ün spektrumudur. Derecesi $2$ olan tek bir noktadır. Üç örneğin hepsinde $\nu$'nün kötü nokta üzerindeki lifi, onun kalan sınıfı cismi üzerindeki boyutu $2$ olan bir cebirin spektrumudur.
:::

::: pitfall pit:mph-normal-base-change (Cisim büyüdüğünde normal olma korunmaz)
$k$, karakteristiği $p$ olan ve mükemmel olmayan bir cisim olsun. $k$ üzerinde, $k$'nin sonlu bir genişlemesine taban değişimi normal olmayan normal şemalar vardır ve bunlar, taban değişimi yine bir tamlık şeması olacak biçimde seçilebilir (@exr:mph-normal-not-geometric). Demek ki “normal”, bir ailenin değil, bir şemanın bir özelliğidir. Mükemmel bir cisim üzerinde bu olmaz, ama bunu burada ispatlamıyoruz.
:::

::: check chk:mph-normal
1. $\operatorname{Spec}\mathbb{Z}[\sqrt{-3}]$ normal midir? $\operatorname{Spec}\mathbb{Z}[\sqrt{-5}]$ normal midir?
2. $\operatorname{Spec} k[x, y]/(y^2 - x^5)$'in normalleştirmesini ve onun orijin üzerindeki lifini bulun.
3. $\operatorname{Spec} k[x, y]/(xy)$ neden normal değildir? Bu kısmın anlamında neden normalleştirmesi yoktur ve doğal bir aday nedir?
4. $X = \operatorname{Spec}\mathbb{Z}$ ve $L = \mathbb{Q}(i)$ olsun. $X$'in $L$'deki normalleştirmesi nedir? $2$, $3$ ve $5$ üzerinde kaçar nokta bulunur?
:::
