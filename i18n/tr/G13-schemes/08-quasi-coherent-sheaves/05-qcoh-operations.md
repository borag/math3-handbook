---
title: "Kuazi koherent kalanlar"
source: content/G13-schemes/08-quasi-coherent-sheaves/05-qcoh-operations.md
source_hash: "c07282bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir şema üzerindeki işlemler

::: proposition prop:qcoh-operations (Kuazi koherent demetlerle işlemler) {lean="none: the proof is long and is left to a later pass"}
$X$ bir şema olsun.

1. Kuazi koherent demetlerin bir morfizmasının çekirdeği, görüntüsü ve koçekirdeği kuazi koherenttir. Direkt toplamlar ve iki kuazi koherent demetin tensör çarpımı da öyledir.
2. Bir $\mathcal{F}$ kuazi koherent demetinin iki kuazi koherent alt modülünün toplamı ve kesişimi kuazi koherent alt modüllerdir.
3. $f : X \to Y$ şemaların bir morfizması ve $\mathcal{G}$, $Y$ üzerinde kuazi koherent ise $f^\ast\mathcal{G}$ kuazi koherenttir.
:::

::: proof
3\. madde için: $f^\ast$ koçekirdekleri, direkt toplamları ve yapı demetini korur (@prop:qcoh-pullback-rules). Demek ki @eq:qcoh-presentation dizisini $f^{-1}(U)$ üzerinde aynı türden bir diziye dönüştürür. 1\. madde için bir $U = \operatorname{Spec} A$ afin açık kümesine kısıtlayabiliriz. Orada demetler $A$-modüllerine eşlik eder ve bir morfizma bir $u : M \to N$ doğrusal dönüşümünden gelir (@prop:qcoh-tilde-functor). @prop:qcoh-tilde-rules gereğince çekirdek $\ker u$'nun demetidir ve öteki kuruluşlar için de benzerdir. 2\. madde için $\mathcal{F}' + \mathcal{F}''$, $\mathcal{F}' \oplus \mathcal{F}'' \to \mathcal{F}$'nin görüntüsüdür ve $\mathcal{F}' \cap \mathcal{F}''$, $\mathcal{F}' \to \mathcal{F}/\mathcal{F}''$'nün çekirdeğidir.
:::

$\mathcal{H}om(\mathcal{F}, \mathcal{G})$ demeti $\mathcal{F}$ üzerinde bir koşula ihtiyaç duyar (@exr:qcoh-hom).

## Direkt görüntüler

Direkt görüntü için, afin olmayan açık kümeler üzerinde kesitler hesaplamak zorundayız.

::: theorem thm:qcoh-direct-image (Direkt görüntüler) {lean="none: the proof is long and is left to a later pass"}
$f : X \to Y$ kuazi kompakt ve kuazi ayrılmış bir morfizma ve $\mathcal{F}$, $X$ üzerinde bir kuazi koherent demet olsun. O zaman $f_\ast\mathcal{F}$ kuazi koherenttir. $Y$'nin bir $V$ afin açık kümesi için $(f_\ast\mathcal{F})|_V$ demeti, $\Gamma(f^{-1}(V), \mathcal{F})$ $\mathcal{O}_Y(V)$-modülüne eşlik eder.
:::

::: proof
@thm:qcoh-affine teoreminin 3. maddesi gereğince, her $V = \operatorname{Spec} A$ afin açık kümesi ve her $a \in A$ için şu dönüşümün
$$ \Gamma(f^{-1}(V), \mathcal{F})_a \to \Gamma(f^{-1}(V_a), \mathcal{F}) $$ {#eq:qcoh-direct-image}
birebir örten olduğunu göstermeliyiz. $Y$'nin yerine $V$'yi, $X$'in yerine $f^{-1}(V)$'yi koyarız. O zaman $X$ kuazi kompakt ve kuazi ayrılmış bir şemadır (@def:mph-quasi-compact) ve $b = f^\flat(a)$ ile $f^{-1}(V_a) = X_b$'dir.

$X$'i sonlu sayıda $U_i$ afin açık kümesiyle örtün. Her $U_i \cap U_j$ kuazi kompakt bir açık kümedir, dolayısıyla $U_{ijl}$ afin açık kümelerinin sonlu bir birleşimidir. $\mathcal{F}$'nin $X$ üzerindeki bir kesiti, bütün $U_{ijl}$'ler üzerinde uyuşan, $U_i$'ler üzerindeki bir kesitler ailesidir. Demek ki, son dönüşüm farkları almak üzere, şu dizi
$$ 0 \to \Gamma(X, \mathcal{F}) \to \prod_i \Gamma(U_i, \mathcal{F}) \to \prod_{i, j, l} \Gamma(U_{ijl}, \mathcal{F}) $$ {#eq:qcoh-cover-sequence}
tamdır. $a$'da yerelleştirme dizinin tamlığını korur ve sonlu olduklarından bu çarpımlarla değişmelidir. $X_b$, $X_b \cap U_i = (U_i)_b$ ve $X_b \cap U_{ijl} = (U_{ijl})_b$ kümeleri aynı türden ikinci bir tam dizi verir. Kanonik dönüşümler birinci diziden ikinciye gider. $U_i$ üzerinde ve $U_{ijl}$ üzerinde, bu kümeler afin olduğundan, @thm:qcoh-affine gereğince birebir örtendirler. Demek ki çekirdekler üzerindeki $\Gamma(X, \mathcal{F})_a \to \Gamma(X_b, \mathcal{F})$ dönüşümü birebir örtendir.
:::

Kuazi kompaktlık birinci sonlu çarpımı, kuazi ayrılmışlık ise ikincisini verir. Sonsuz bir çarpım yerelleştirmeyle değişmeli değildir ve @exr:qcoh-infinite-union bunu bir karşı örneğe dönüştürür. $\mathcal{F} = \mathcal{O}_X$ için teorem @lem:schm-qcqs lemmasını içerir.

::: example ex:qcoh-gaussian (Rankı 2 olan bir direkt görüntü)
$f : \operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$ olsun. @prop:qcoh-tilde-rules önermesinin 3. maddesi gereğince $f_\ast\mathcal{O}$ direkt görüntüsü $\mathbb{Z}[i] = \mathbb{Z} \oplus \mathbb{Z}i$'nin demetidir. $\mathcal{O}$'nun rankı $1$ olduğu hâlde bu, rankı $2$ olan bir serbest demettir. Bir $p$ asalındaki iki boyut, $p$ üzerindeki noktalara aittir: $\mathbb{Z}[i] \otimes \mathbb{F}_p$ halkası $p = 5$ için $\mathbb{F}_5 \times \mathbb{F}_5$, $p = 3$ için $\mathbb{F}_9$ cismi ve $p = 2$ için $\mathbb{F}_2[\varepsilon]$'dur. @fig:qcoh-direct-image bir doğrunun bir çift örtüsü için aynısını gösterir.

Şimdi $x$, $\operatorname{Spec}\mathbb{Z}[i]$'nin, ideali $(2 + i)$ olan noktası olsun. $\kappa(x)$ gökdelen demetinin direkt görüntüsü, $(5)$'teki $\mathbb{F}_5$ gökdelen demetidir.
:::

::: figure fig:qcoh-direct-image {fig=g13-qcoh-direct-image width=0.95}
Bir doğrunun bir $X$ çift örtüsü üzerinde rankı $1$ olan bir demet ve onun direkt görüntüsü. Kısa doğru parçaları demetin, $y$ üzerindeki iki $x_1$ ve $x_2$ noktasındaki lifleridir. Direkt görüntünün $y$'deki lifi, bunların direkt toplamı, bir düzlemdir. Dallanma noktasında, $b$ üzerinde, $X$'in yalnız bir noktası vardır ve lif yine bir düzlemdir.
:::

## Koherent demetler

::: definition def:qcoh-finite-type (Sonlu tipli demet) {lean="none: the definition is left to a later pass, with the results that use it"}
Bir $\mathcal{F}$ $\mathcal{O}_X$-modülü, her noktanın, sonlu bir $n$ için örten bir $\mathcal{O}_U^n \to \mathcal{F}|_U$ morfizması olan bir $U$ açık komşuluğu varsa *sonlu tiplidir*. Her noktanın, sonlu $m$ ve $n$ ile bir $\mathcal{O}_U^m \to \mathcal{O}_U^n \to \mathcal{F}|_U \to 0$ tam dizisi olan bir $U$'su varsa *sonlu sunumludur*.
:::

::: proposition prop:qcoh-finite-type (Afin kümeler üzerinde sonlu tip) {lean="none: the statement uses sheaves of finite type, which this library has not stated yet"}
Bir $X$ şeması üzerindeki bir $\mathcal{F}$ kuazi koherent demeti, ancak ve ancak her $U$ afin açık kümesi için $\Gamma(U, \mathcal{F})$ $\mathcal{O}_X(U)$-modülü sonlu üreteçli ise sonlu tiplidir.
:::

::: proof
Modüller sonlu üreteçli ise $\mathcal{F}$, @prop:qcoh-tilde-rules gereğince sonlu tiplidir. Karşıtı için @lem:mph-communication lemmasını “$\Gamma(U, \mathcal{F})$ sonlu üreteçlidir” koşuluyla kullanırız. *Aşağı*: $M$, $A$ üzerinde sonlu üreteçli ise $M_f$, $A_f$ üzerinde sonlu üreteçlidir. *Yukarı*: $f_1, \dots, f_n$, $A$'nın birim idealini üretsin ve $M_{f_i}$'ler sonlu üreteçli olsun. Bütün $M_{f_i}$'lerin sonlu sayıda üretecinin payları, $M$'nin, bütün $i$'ler için $(M/N)_{f_i} = 0$ olan bir $N$ alt modülünü üretir. @thm:aff-exact gereğince $M/N$ bu modüllerin çarpımına gömülür, dolayısıyla $M = N$'dir.

Şimdi $\mathcal{F}$ sonlu tipli olsun. Her noktanın, örten bir $\mathcal{O}_U^n \to \mathcal{F}|_U$ morfizması olan bir $U$ afin komşuluğu vardır. @cor:qcoh-sections-exact gereğince bunun $U$ üzerindeki kesitleri örtendir. Demek ki $U$ kümeleri koşulu sağlar ve $X$'i örter.
:::

::: definition def:qcoh-coherent (Koherent demet) {lean="none: the definition is left to a later pass, with the results that use it"}
$X$ bir yerel Noether şeması olsun. $X$ üzerinde bir **koherent demet** (coherent sheaf), sonlu tipli bir kuazi koherent demettir.
:::

Demek ki bir yerel Noether şeması üzerinde koherent demetler, afin açık kümeler üzerinde sonlu üreteçli modüllerle verilir. Bir Noether halkası üzerinde sonlu üreteçli modüllerin alt modülleri sonlu üreteçlidir. Bu yüzden koherent demetlerin kuazi koherent alt modülleri, bölüm demetleri, çekirdekleri, koçekirdekleri ve sonlu direkt toplamları koherenttir. Tensör çarpımları da öyledir ve koherent demetler sonlu sunumludur. Bir koherent demetin bir yerel Noether şemasına geri çekmesi koherenttir, çünkü üreteçler üreteçlere gider.

::: pitfall pit:qcoh-coherent
Koherent sözcüğünü yalnızca yerel Noether şemaları üzerinde kullanırız. Başka halkalı uzaylar üzerinde bir demete, sonlu tipli olduğunda ve her $U$ açık kümesi üzerinde her $\mathcal{O}_U^n \to \mathcal{F}|_U$ morfizmasının sonlu tipli bir çekirdeği olduğunda koherent denir. Yerel Noether olmayan bir şema üzerinde iki koşul farklıdır ve $\mathcal{O}_X$'in kendisi ikincisini sağlamayabilir.

Bir koherent demetin direkt görüntüsü koherent olmak zorunda değildir. $\mathbb{A}^1_k \to \operatorname{Spec} k$ için $\mathcal{O}$'nun direkt görüntüsü $k[t]$ vektör uzayıdır. Bir sonlu morfizma için, sonlunun tanımı gereğince, koherenttir. Yerel Noether şemalarının her has morfizması için koherenttir [@grothendieck1961, Teorem 3.2.1]. Bunu ispatlamıyoruz.
:::

## Kutuplu kesitler

@lem:qcoh-affine-extension lemmasının, afin olmayan şemalar için bir biçimi vardır. $\mathbb{P}^n$ üzerinde yeterince fonksiyon yoktur, dolayısıyla $f$ fonksiyonunun yerine bir yerel serbest demetin bir kesitini alırız.

$\mathcal{L}$, bir $X$ şeması üzerinde rankı $1$ olan yerel serbest demet ve $f \in \Gamma(X, \mathcal{L})$ olsun. $X_f$, $f_x$ filizinin $\mathcal{L}_x$'i ürettiği $x$ noktalarının kümesi olsun. $\mathcal{L}|_U = \mathcal{O}_U e$ ve $f = f_0 e$ ise $X_f \cap U = U_{f_0}$'dır. Demek ki $X_f$ açıktır. $\mathcal{L}$'nin $n$ kopyasının tensör çarpımı için $\mathcal{L}^n$, $n$ tane $f$ çarpanının çarpımı için ise $f^n \in \Gamma(X, \mathcal{L}^n)$ yazarız.

::: lemma lem:qcoh-extend (Kesitlerin genişletilmesi) {lean="none: the proof is long and is left to a later pass"}
$X$ bir şema, $\mathcal{L}$, $X$ üzerinde rankı $1$ olan yerel serbest demet, $f \in \Gamma(X, \mathcal{L})$ ve $\mathcal{F}$, $X$ üzerinde kuazi koherent olsun.

1. $X$ kuazi kompakt olsun ve $s \in \Gamma(X, \mathcal{F})$ için $s|_{X_f} = 0$ olsun. O zaman bir $n$ için $\Gamma(X, \mathcal{F} \otimes \mathcal{L}^n)$ içinde $s \otimes f^n = 0$'dır.
2. $X$ kuazi kompakt ve kuazi ayrılmış ve $t \in \Gamma(X_f, \mathcal{F})$ olsun. O zaman bir $n$ için $t \otimes f^n$ kesiti, $\mathcal{F} \otimes \mathcal{L}^n$'nin $X$ üzerindeki bir kesitinin kısıtlamasıdır.
:::

::: proof
$X$'i, $\mathcal{L}|_{U_i}$'nin bir $e_i$ tabanı olacak biçimde, sonlu sayıda $U_i$ afin açık kümesiyle örtün. $U_i$ üzerinde $f = f_i e_i$ yazın. O zaman $X_f \cap U_i = (U_i)_{f_i}$'dir ve $\mathcal{F} \otimes \mathcal{L}^n$'nin $U_i$ üzerindeki her kesiti, bir $m \in \Gamma(U_i, \mathcal{F})$ için $m \otimes e_i^n$'dir.

1. @lem:qcoh-affine-extension gereğince bütün $i$'ler için $f_i^n s|_{U_i} = 0$ olan bir $n$ vardır. Demek ki her $U_i$ üzerinde $s \otimes f^n = f_i^n s \otimes e_i^n = 0$'dır.
2. Aynı lemma gereğince bir $n$ ve $X_f \cap U_i$ üzerinde $m_i = f_i^n t$ olan $m_i \in \Gamma(U_i, \mathcal{F})$'ler vardır. $s_i = m_i \otimes e_i^n$ kesiti $X_f \cap U_i$ üzerinde $t \otimes f^n$'ye eşittir. Demek ki $s_i - s_j$, $\mathcal{F} \otimes \mathcal{L}^n$'nin $U_i \cap U_j$ üzerinde, $X_f \cap U_i \cap U_j$ üzerinde $0$ olan bir kesitidir. $U_i \cap U_j$ açık kümesi kuazi kompakttır. Bu şema için 1. madde gereğince bir $r$ için $(s_i - s_j) \otimes f^r = 0$'dır ve bütün ikililer için ortak bir $r$ alırız. Demek ki $s_i \otimes f^r$'ler, $\mathcal{F} \otimes \mathcal{L}^{n + r}$'nin $t \otimes f^{n + r}$'yi genişleten bir kesitine yapışır.
:::

## Daha büyük bir şema üzerinde koherent demetler

Bir afin şema üzerinde her modül, sonlu üreteçli alt modüllerinin birleşimidir. Şemalar için Noether koşulunu varsayarız.

::: proposition prop:qcoh-extend-coherent (Koherent demetlerin genişletilmesi) {lean="none: the statement uses coherent sheaves, which this library has not stated yet"}
$X$ bir Noether şeması ve $U$ bir açık alt şema olsun.

1. $\mathcal{G}$, $X$ üzerinde kuazi koherent ve $\mathcal{E} \subseteq \mathcal{G}|_U$ bir koherent alt modül olsun. O zaman $\mathcal{F}|_U = \mathcal{E}$ olan bir $\mathcal{F} \subseteq \mathcal{G}$ koherent alt modülü vardır.
2. $X$ üzerindeki her kuazi koherent demet, koherent alt modüllerinin birleşimidir.
3. $U$ üzerindeki her $\mathcal{E}$ koherent demeti için $X$ üzerinde, $\mathcal{F}|_U \cong \mathcal{E}$ olan bir $\mathcal{F}$ koherent demeti vardır.
:::

::: proof
$j : U \to X$ kapsama olsun. $X$'in bütün açık alt kümeleri kuazi kompakttır, dolayısıyla $j$ kuazi kompakt ve kuazi ayrılmıştır. @thm:qcoh-direct-image gereğince bir kuazi koherent demetin $j_\ast$'ı kuazi koherenttir.

1. *$X$ afin.* $\mathcal{H}$, $\mathcal{G} \to j_\ast(\mathcal{G}|_U)/j_\ast\mathcal{E}$'nin çekirdeği olsun. Kuazi koherenttir ve $\mathcal{H}|_U = \mathcal{E}$'dir. Demek ki $\mathcal{H}$, $A = \mathcal{O}_X(X)$ üzerindeki bir $H$ modülünün demetidir. $U$'yu sonlu sayıda $D(g_i)$ kümesiyle örtün. $\Gamma(D(g_i), \mathcal{E}) = H_{g_i}$ modülü $A_{g_i}$ üzerinde sonlu üreteçlidir. Bütün $i$'ler için birlikte, sonlu sayıda üretecin payları, bütün $i$'ler için $H'_{g_i} = H_{g_i}$ olan bir $H' \subseteq H$ alt modülünü üretir. $H'$'nün $\mathcal{F}$ demeti koherenttir ve $\mathcal{F}|_U = \mathcal{E}$'dir.

   *Genel durum.* $U_i$'ler afin olmak üzere $X = U_1 \cup \dots \cup U_m$ olsun. $\mathcal{E}$'yi $m$ adımda $W_0 = U$'dan $W_i = W_{i - 1} \cup U_i$'ye genişletiriz. $\mathcal{E}_{i - 1} \subseteq \mathcal{G}|_{W_{i - 1}}$ bulunmuş olsun. Afin durum gereğince $\mathcal{G}|_{U_i}$'nin, $U_i \cap W_{i - 1}$ üzerinde $\mathcal{E}_{i - 1}$ ile uyuşan bir koherent alt modülü vardır. İki alt modül, $\mathcal{G}|_{W_i}$'nin bir $\mathcal{E}_i$ koherent alt modülüne yapışır.
2. $s$, $\mathcal{G}$'nin bir $U$ afin açık kümesi üzerindeki bir kesiti olsun. $\mathcal{G}|_U$'nun $\mathcal{O}_U s$ alt modülü koherenttir. 1\. madde gereğince $\mathcal{G}$'nin bir koherent alt modülünün kısıtlamasıdır. Demek ki $s$, bir koherent alt modülün bir kesitidir.
3. 1\. maddeyi, $\mathcal{G}|_U = \mathcal{E}$ ile, $\mathcal{G} = j_\ast\mathcal{E}$'ye uygulayın.
:::

::: check chk:qcoh-operations
1. $X$ kuazi kompakt ve kuazi ayrılmış ve $f \in \Gamma(X, \mathcal{O}_X)$ olsun. $\Gamma(X, \mathcal{F})_f \cong \Gamma(X_f, \mathcal{F})$ olduğunu @thm:qcoh-direct-image teoreminden ve bir kez daha @lem:qcoh-extend lemmasından çıkarın.
2. $\mathbb{Q}$, $\operatorname{Spec}\mathbb{Z}$ üzerinde bir koherent demet midir? $\operatorname{Spec}\mathbb{Q}$ üzerinde bir koherent demet midir?
3. $f : \operatorname{Spec} k \to \mathbb{A}^1_k$ orijin olsun. $f_\ast\mathcal{O}$'yu ve orijinin ideal demetinin $f^\ast$'ını betimleyin.
4. $\operatorname{Spec}\mathbb{Z}$ üzerinde $\mathbb{Q}$'nun demetinin hangi koherent alt modülleri vardır? $\mathbb{Q}$'nun bunların birleşimi olduğunu gösterin.
:::
