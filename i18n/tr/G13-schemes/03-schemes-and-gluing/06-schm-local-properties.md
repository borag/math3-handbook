---
title: "Afin parçalar üzerindeki özellikler"
source: content/G13-schemes/03-schemes-and-gluing/06-schm-local-properties.md
source_hash: "c7b3c5c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İletişim lemması

Bir şemanın, halkaları Noether ya da indirgenmiş ise Noether ya da indirgenmiş olduğunu söylemek istiyoruz. Bir şemanın birçok afin açık kümesi vardır. Bir özelliği bir örtünün halkaları için bilirsek, bütün afin açık kümelerin halkaları için de geçerli midir? **Afin iletişim lemması** (affine communication lemma) gereğince özellik üzerine iki koşul yeter: daha küçük kümelere inmek için bir koşul ve geri gelmek için bir koşul.

::: lemma lem:schm-communication (Afin iletişim)
$P$, halkaların yalnızca izomorfizma sınıfına bağlı olan ve iki koşulu sağlayan bir özelliği olsun.

1. *Aşağı.* $A$ halkası $P$'yi sağlarsa, her $f \in A$ için $A_f$ de $P$'yi sağlar.
2. *Yukarı.* $f_1, \dots, f_n \in A$, $A$ idealini üretirse ve bütün $A_{f_i}$'ler $P$'yi sağlarsa, $A$ da $P$'yi sağlar. $n = 0$ durumu, sıfır halkasının $P$'yi sağladığını söyler.

$X$, bütün $\mathcal{O}_X(U_i)$ halkaları $P$'yi sağlayan bir $X = \bigcup_i U_i$ afin açık örtüsü olan bir şema olsun. O zaman her $V \subseteq X$ afin açık kümesi için $\mathcal{O}_X(V)$, $P$'yi sağlar.
:::

::: proof
$V$, halkası $A$ olan bir afin açık küme olsun. Her $x \in V$ için $x \in U_i$ olan bir $i$ seçin. @prop:schm-basis önermesinin 3. maddesi gereğince, $x \in W \subseteq U_i \cap V$ olan ve $U_i$'de ve $V$'de temel olan bir $W$ açık kümesi vardır. Demek ki bir $f \in A$ için $W = V_f$ ve $\mathcal{O}_X(W) = A_f$'dir. Aynı halka, $\mathcal{O}_X(U_i)$'nin tek bir elemandaki yerelleştirmesidir. Koşul 1 gereğince $P$'yi sağlar.

Bu $V_f$ kümeleri $V$'yi örter ve $V$ kuazi kompakttır (@prop:prsp-quasi-compact). Demek ki bunların sonlu sayıda olanı için $V = V_{f_1} \cup \dots \cup V_{f_n}$'dir. $A$'nın hiçbir asalı bütün $f_i$'leri içermez, dolayısıyla bunlar $A$ idealini üretir. Koşul 2 gereğince $A$ halkası $P$'yi sağlar.
:::

::: lean lem:schm-communication
:::

İspat önce parçaları küçültür, sonra bunların sonlu sayıda olanını bir araya getirir (@fig:schm-communication).

::: figure fig:schm-communication {fig=g13-schm-communication width=0.95}
İki adım. Solda: özellik $U_i$ kümelerinden, bir $U_i$'de ve $V$'de temel olan küçük kümelere iner. Sağda: sonlu sayıda küçük küme $V$'yi örter ve özellik $V$'ye çıkar.
:::

::: lemma lem:schm-examples (Üç özellik) {lean="none: the proof is long and is left to a later pass"}
@lem:schm-communication koşulları bir $A$ halkasının şu özellikleri için sağlanır:

1. $A$ bir Noether halkasıdır;
2. $A$ indirgenmiştir;
3. $B$'den bir homomorfizması olan halkalar ve $B$-doğrusal izomorfizmalar için, $A$, sabit tutulan bir $B$ halkası üzerinde sonlu üreteçli bir cebirdir.
:::

::: proof
*Aşağı.* Bir Noether halkasının bir yerelleştirmesi bir Noether halkasıdır (@prop:lclz-noetherian). $r \ge 1$ olmak üzere $A_f$'de $(a/f^m)^r = 0$ ise, bir $s \ge 1$ için $A$'da $f^sa^r = 0$'dır, dolayısıyla $(f^sa)^r = 0$'dır. $A$ indirgenmiş ise $f^sa = 0$ ve $a/f^m = 0$'dır. $A$, $B$ üzerinde $a_1, \dots, a_r$ ile üretiliyorsa $A_f$ bunlarla ve $1/f$ ile üretilir.

*Yukarı.* $f_1, \dots, f_n$, $A$ idealini üretsin. Bütün $M_{f_i}$'ler $0$ ise bir $M$ $A$-modülünün $0$ olduğunu kullanıyoruz. Her asal bir $D(f_i)$'dedir, dolayısıyla $M$'nin asallardaki bütün yerelleştirmeleri $0$'dır ve @prop:lclz-exact-local önermesinin 1. maddesi $M = 0$ verir. Bir $a$ elemanı için bunu $Aa$ modülüne uygularız: bütün $A_{f_i}$'lerde $a = 0$ ise $a = 0$'dır.

1. $I \subseteq A$ bir ideal olsun. Her $I_{f_i}$ sonlu sayıda elemanla üretilir ve bunları $I$'da alabiliriz. $J \subseteq I$, bütün $i$'ler için bütün bu elemanların ürettiği ideal olsun. O zaman bütün $i$'ler için $J_{f_i} = I_{f_i}$'dir, dolayısıyla bütün $i$'ler için $(I/J)_{f_i} = 0$'dır ve $I = J$'dir.
2. $A$'da $a^r = 0$ ise her $A_{f_i}$'de $a = 0$'dır. Demek ki $a = 0$'dır.
3. $A_{f_i}$, $B$ üzerinde, payları $a_{ij} \in A$ ve paydaları $f_i$'nin kuvvetleri olan sonlu sayıda kesirle üretilsin. $1 = \sum_i c_if_i$ yazın. $A' \subseteq A$, bütün $a_{ij}$'lerle, bütün $f_i$'lerle ve bütün $c_i$'lerle üretilen $B$-alt cebiri olsun. O zaman $A'_{f_i} = A_{f_i}$'dir. $f_i$'ler $A'$'nün $A'$ idealini üretir ve $A/A'$ $A'$-modülü her yerelleştirmede $0$'dır. Demek ki $A = A'$'dür.
:::

## İndirgenmiş şemalar ve Noether şemaları

::: definition def:schm-reduced (İndirgenmiş şemalar ve Noether şemaları)
$X$ bir şema olsun.

- Her $U$ afin açık kümesi için $\mathcal{O}_X(U)$ indirgenmiş bir halka ise $X$ bir **indirgenmiş şema**dır (reduced scheme).
- Her $U$ afin açık kümesi için $\mathcal{O}_X(U)$ bir Noether halkası ise $X$ *yerel Noether'dir*. Ayrıca kuazi kompakt ise bir **Noether şeması**dır (Noetherian scheme).
:::

::: lean def:schm-reduced
:::

İki lemma gereğince bir afin açık örtünün halkalarını kontrol etmek yeter. $X$ indirgenmiş ise bütün $U$ açık kümeleri için $\mathcal{O}_X(U)$ indirgenmiştir, çünkü her afin parça üzerinde $0$ olan bir fonksiyon $0$'dır. Noether halkaları için böyle bir önerme yanlıştır: $\Gamma(X, \mathcal{O}_X)$ halkası Noether halkası olmayan $X$ Noether şemaları vardır. $(x, y, \varepsilon)$ noktası çıkarılmış $\operatorname{Spec} k[x, y, \varepsilon]/(\varepsilon^2, y\varepsilon)$'u alın; bu, $D(x) \cup D(y)$'dir. $D(y)$ üzerinde $\varepsilon = 0$'dır. Demek ki global fonksiyonların halkası $k[x, y] \oplus \varepsilon k[x, 1/x]$'tir. Bunun $\varepsilon k[x, 1/x]$ ideali sonlu üreteçli değildir, çünkü $y$ ve $\varepsilon$ onun üzerinde $0$ olarak etki eder ve $k[x, 1/x]$ sonlu üreteçli bir $k[x]$-modülü değildir.

Bir Noether şeması, Noether halkalarının spektrumlarının sonlu bir birleşimidir, dolayısıyla uzayı bir [[noetherian-space|Noether uzayıdır]] (@prop:prsp-noetherian-space). Özel olarak bütün açık kümeleri kuazi kompakttır ve sonlu sayıda indirgenemez bileşeni vardır (@thm:prsp-components).

::: example ex:schm-nonreduced (Bazı şemaların özellikleri)
1. $\mathbb{P}^n_A$, $A$ bir Noether halkası ise bir Noether şemasıdır ve $A$ indirgenmiş ise indirgenmiştir. $n + 1$ parçasının halkaları $A$ üzerinde polinom halkalarıdır.
2. $\operatorname{Spec} k[x, y]/(y^2)$ bir Noether şemasıdır ve indirgenmiş değildir. Uzayı doğrunun kendisidir ve her noktadaki değeri $0$ olan $y$ fonksiyonu vardır.
3. $\operatorname{Spec} k$'nin sonsuz sayıda kopyasının ayrık birleşimi yerel Noether'dir ve bir Noether şeması değildir.
:::

## Tamlık şemaları

::: definition def:schm-integral (Tamlık şeması)
Bir $X$ şemasına, boş değilse ve boş olmayan her $U \subseteq X$ açık kümesi için $\mathcal{O}_X(U)$ bir tamlık bölgesi ise bir **tamlık şeması** (integral scheme) denir.
:::

::: lean def:schm-integral
:::

Bu koşul @lem:schm-communication türünden değildir. $\operatorname{Spec}(k \times k)$ şeması, $\operatorname{Spec} k$'nin iki kopyasının birleşimidir ve $k \times k$ bir tamlık bölgesi değildir. Sıradaki sonuç neyin eksik olduğunu gösterir (@fig:schm-integral).

::: proposition prop:schm-integral (Tamlık şeması, indirgenmiş ve indirgenemez demektir)
Bir $X$ şeması, ancak ve ancak indirgenmiş ise ve uzayı indirgenemez ise bir tamlık şemasıdır. Özel olarak $\operatorname{Spec} A$, ancak ve ancak $A$ bir tamlık bölgesi ise bir tamlık şemasıdır.
:::

::: proof
$X$ bir tamlık şeması olsun. Bir tamlık bölgesi indirgenmiş bir halkadır, dolayısıyla $X$ indirgenmiştir. $X$ indirgenemez değilse, $X \ne \varnothing$ olduğundan, boş olmayan ayrık iki $U$ ve $V$ açık kümesi vardır. Demet koşulları gereğince $\mathcal{O}_X(U \cup V) = \mathcal{O}_X(U) \times \mathcal{O}_X(V)$'dir. Bu, sıfırdan farklı iki halkanın bir çarpımıdır, dolayısıyla bir tamlık bölgesi değildir; çelişki.

Tersine, $X$ indirgenmiş ve indirgenemez, $U \ne \varnothing$ da açık olsun. O zaman $U$'nun bir noktası vardır ve $\mathcal{O}_X(U) \ne 0$'dır. $f, g \in \mathcal{O}_X(U)$ ve $fg = 0$ olsun. O zaman $U_f \cap U_g = U_{fg} = \varnothing$'dir (@prop:lrs-invertible). İndirgenemez $X$ uzayının $U_f$ ve $U_g$ açık kümeleri ayrıktır, dolayısıyla biri, diyelim $U_f$, boştur. Her $W \subseteq U$ afin açık kümesi üzerinde $f$ fonksiyonu $\mathcal{O}_X(W)$'nin bütün asal ideallerindedir. Demek ki orada nilpotenttir (@thm:prsp-nilradical) ve $X$ indirgenmiş olduğundan $0$'dır. Buradan $f = 0$ çıkar.

$\operatorname{Spec} A$ uzayı, ancak ve ancak $A$'nın yalnız bir minimal asalı varsa indirgenemezdir (@cor:prsp-minimal-components). $A$ ayrıca indirgenmiş ise bütün asalların kesişimi $0$'dır, dolayısıyla bu asal $0$'dır ve $A$ bir tamlık bölgesidir. Tersine, bir tamlık bölgesi indirgenmiştir ve biricik minimal asalı $0$'dır.
:::

::: lean prop:schm-integral
:::

::: figure fig:schm-integral {fig=g13-schm-integral width=0.95}
Bir $k$ cismi üzerinde dört şema. Parabol bir tamlık şemasıdır. $xy = 0$ olan iki eksen indirgenmiştir ve indirgenebilirdir. $y^2 = 0$ ile verilen doğru indirgenemezdir ve nilpotent bir fonksiyonu vardır. $xy^2 = 0$ şeması ne biridir ne öteki: iki bileşeni vardır ve bunlardan biri kalındır.
:::

## Fonksiyon cismi

Bir $X$ tamlık şemasının, kapanışı $X$ olan yalnız bir $\eta$ jenerik noktası vardır (@prop:schm-generic) ve $\eta$ boş olmayan her açık kümededir.

::: proposition prop:schm-function-field (Fonksiyon cismi) {lean="none: this library has not stated that the stalk is a field and the field of fractions of each affine open set"}
$X$, jenerik noktası $\eta$ olan bir tamlık şeması olsun. $K(X) = \mathcal{O}_{X,\eta}$ sapı bir cisimdir. Boş olmayan her $U$ afin açık kümesi için $\mathcal{O}_X(U)$'nun kesirler cismidir. Boş olmayan her $U$ açık kümesi için $\mathcal{O}_X(U) \to K(X)$ homomorfizması birebirdir. Boş olmayan $V \subseteq U$ açık kümeleri için $\mathcal{O}_X(U) \to \mathcal{O}_X(V)$ kısıtlaması birebirdir.
:::

::: proof
$U$, halkası $A = \mathcal{O}_X(U)$ tamlık bölgesi olan bir afin küme ise $\eta$, $U$'nun $(0)$ jenerik noktasıdır ve sap, kesirler cismi olan $A_{(0)}$'dır. Demek ki $A \to K(X)$ birebirdir. $U$ açık olsun ve $f \in \mathcal{O}_X(U)$, $K(X)$'te $0$'a gitsin. O zaman $f$, $U$'nun içindeki boş olmayan her afin açık küme üzerinde $0$'dır, dolayısıyla $f = 0$'dır. $K(X)$'e giden homomorfizma $\mathcal{O}_X(V)$ üzerinden çarpanlanır, dolayısıyla kısıtlama birebirdir.
:::

$K(X)$ cismine **tamlık şemasının fonksiyon cismi** (function field of an integral scheme) denir. Önerme, $X$'in bütün açık kümeleri üzerindeki bütün fonksiyonların tek bir cismin içinde olduğunu ve kısıtlamanın tanım kümesinin adından başka bir şeyi değiştirmediğini söyler. $k$ üzerinde indirgenemez bir varyetenin şeması için bu, G7'nin fonksiyon cismidir, çünkü ikisi de bir afin parçanın halkasının kesirler cismidir.

::: example ex:schm-function-field (Aritmetik düzlem)
$\operatorname{Spec}\mathbb{Z}[t]$ şeması bir tamlık şemasıdır ve fonksiyon cismi $\mathbb{Q}(t)$ kesirler cismidir. $\mathbb{P}^1_{\mathbb{Z}}$'nin $U_0$ açık alt şeması bu şemadır, dolayısıyla $K(\mathbb{P}^1_{\mathbb{Z}}) = \mathbb{Q}(t)$ de geçerlidir. $\operatorname{Spec}\mathbb{Z}$'nin fonksiyon cismi $\mathbb{Q}$'dur. Bir rasyonel sayı, $\operatorname{Spec}\mathbb{Z}$'nin bir açık parçası üzerinde bir fonksiyondur: $3/5$ sayısı $D(5)$ üzerinde bir fonksiyondur.
:::

::: check chk:schm-local-properties
1. “$A$ bir tamlık bölgesidir” özelliği için @lem:schm-communication koşullarından hangileri geçersizdir?
2. “$A$'nın en çok $10$ asal ideali vardır”, iki koşulun da sağlandığı bir özellik midir?
3. İki orijinli doğru bir tamlık şeması mıdır? Fonksiyon cismi nedir?
4. $\operatorname{Spec}\mathbb{Z}/12$ ve $\operatorname{Spec}\mathbb{Z}/8$ için, indirgenmiş mi, indirgenemez mi ya da birer tamlık şeması mı olduklarına karar verin.
:::
