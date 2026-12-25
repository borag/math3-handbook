---
title: "Yapı demeti"
source: content/G13-schemes/02-spectrum-of-a-ring/03-aff-structure-sheaf.md
source_hash: "6b75ba0c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir temel açık küme üzerindeki fonksiyonlar

$D(f)$ üzerinde $f$ elemanının sıfırı yoktur, dolayısıyla $D(f)$ üzerindeki iyi bir fonksiyonlar halkası $1/f$'yi içerir. En küçük aday $A_f$, yani $a/f^n$ kesirlerinin halkasıdır (@def:lclz-away). Ama aynı açık küme birçok $f$ için $D(f)$ olabilir.

::: example ex:aff-half-quarter (Bir halkanın iki adı)
$\operatorname{Spec}\mathbb{Z}$'de $D(2) = D(4)$'tür; bu, $(2)$ dışındaki bütün noktaların kümesidir. $f = 2$ için fonksiyonlar $a/2^n$ kesirleri, $f = 4$ için $a/4^n$ kesirleridir. Birinci türden $1/2$ fonksiyonu, ikinci türde $2/4$'tür ve genel olarak $a/2^n = 2^n a/4^n$'dir. Demek ki iki halka da $\mathbb{Q}$'nun aynı $\mathbb{Z}[1/2]$ alt halkasıdır ve $D(2)$ üzerindeki $1/2 = 2/4$ fonksiyonunun $(3)$'teki değeri $1/2 = 2 \in \mathbb{F}_3$'tür.
:::

Genel bir halka için bütün kesirleri içeren bir cisim yoktur, dolayısıyla $A_f$ ve $A_g$'yi bir homomorfizmayla karşılaştırmalıyız.

::: lemma lem:aff-basic-inclusion (Temel açık kümelerin kapsanması)
$f, g \in A$ olsun. Aşağıdakiler denktir.

1. $D(f) \subseteq D(g)$'dir.
2. Bir $n \ge 1$ ve bir $b \in A$ için $f^n = bg$'dir.
3. $g$'nin $A_f$'deki görüntüsü tersinirdir.
:::

::: proof
İlk iki koşulun denkliği @exr:prsp-basic-open alıştırmasıdır. $f^n = bg$ ise $A_f$'de $g \cdot b/f^n = 1$'dir. Tersine, $A_f$'de $g \cdot b/f^m = 1$ olsun. O zaman bir $r \ge 0$ için $A$'da $f^r(gb - f^m) = 0$'dır, dolayısıyla $f^{r + m} = f^r b \cdot g$'dir. $r + m = 0$ ise $f$ ile çarpın. Bu, 2. koşuldur.
:::

::: lean lem:aff-basic-inclusion
:::

Demek ki bir fonksiyonun $D(f)$ üzerinde, ancak ve ancak orada sıfırı yoksa bir çarpmaya göre tersi vardır. Bu, $f$ harfini hiç kullanmayan bir tanım düşündürür. Bir $U$ temel açık kümesi için
$$ S(U) = \{ g \in A : U \subseteq D(g) \} $$
$U$ üzerinde sıfırı olmayan elemanların kümesi olsun. $1$'i içerir ve $D(gh) = D(g) \cap D(h)$ olduğundan çarpımlar altında kapalıdır. $U' \subseteq U$ için $S(U) \subseteq S(U')$'dür. Bir $M$ $A$-modülü için şunu koyarız:
$$ \mathcal{O}(U) = S(U)^{-1}A , \qquad M(U) = S(U)^{-1}M . $$ {#eq:aff-values}
$U' \subseteq U$ için $g \in S(U)$ olan bir $m/g$ kesri, $g \in S(U')$ olan bir kesirdir de. Bu, kısıtlama dönüşümleri verir ve kısıtlamaların bileşkesi kısıtlamadır. Bu tanımda hiçbir seçim yapılmaz.

::: lemma lem:aff-canonical (Değerler kesirler halkalarıdır) {lean="none: the proof is long and is left to a later pass"}
$U = D(f)$ olsun. O zaman $a/f^n \mapsto a/f^n$ halkaların bir $A_f \to \mathcal{O}(U)$ izomorfizmasıdır ve her $M$ $A$-modülü için $m/f^n \mapsto m/f^n$ grupların bir $M_f \to M(U)$ izomorfizmasıdır. Demek ki $D(f) = D(g)$ ise bir $A_f \to A_g$ izomorfizması vardır. Bu, $A$'dan gelen homomorfizmalara uyan biricik izomorfizmadır.
:::

::: proof
$f$'nin kuvvetleri $S(U)$'dadır, dolayısıyla $M_f \to M(U)$ dönüşümü tanımlıdır ve $M = A$ için bir halka homomorfizmasıdır. $g \in S(U)$ olsun. @lem:aff-basic-inclusion gereğince $f^n = bg$ olan $n$ ve $b$ vardır. $M(U)$'da $m/f^r = 0$ ise bir $g \in S(U)$ için $gm = 0$'dır. Demek ki $f^n m = bgm = 0$ ve $M_f$'de $m/f^r = 0$'dır. Bu yüzden dönüşüm birebirdir. $M(U)$'daki bir $m/g$ kesri $bm/bg = bm/f^n$'ye eşittir, dolayısıyla dönüşüm örtendir.

$D(f) = D(g) = U$ ise $A_f$ ve $A_g$'nin ikisi de $\mathcal{O}(U)$'ya izomorftur. $A_g$'de $f$'nin görüntüsü tersinirdir, dolayısıyla @thm:lclz-universal gereğince $A$'dan gelen homomorfizmalara uyan yalnız bir $A_f \to A_g$ homomorfizması vardır.
:::

Bundan sonra $\mathcal{O}(D(f))$ için $A_f$ yazarız. $f$ nilpotent ise, bir demetin gerektirdiği gibi, $D(f) = \varnothing$ ve $A_f = 0$'dır. $D(1) = \operatorname{Spec} A$ için $A$'nın kendisini elde ederiz.

::: example ex:aff-circle (İki formülü olan bir fonksiyon)
$k$ bir cisim ve $A = k[x, y]/(x^2 + y^2 - 1)$, çemberin halkası olsun. $A$'da
$$ x^2 = (1 - y)(1 + y) . $$ {#eq:aff-circle}
$1 - y$ nerede sıfırdır? $1 - y$'yi içeren bir asal $x^2$'yi, dolayısıyla $x$'i içerir. $A/(x, 1 - y) = k$ olduğundan böyle yalnız bir asal vardır: $q = (0, 1)$ noktası. Demek ki $D(1 - y)$, $q$'su çıkarılmış çemberdir. Bu küme üzerinde $s = x/(1 - y)$ fonksiyonu vardır. Daha küçük $D(x)$ kümesi üzerinde $(1 + y)/x$ de vardır ve @eq:aff-circle gereğince ikisi orada eşittir:
$$ \frac{x}{1 - y} = \frac{1 + y}{x} \in A_{x(1 - y)} . $$
İkinci formülün $(0, -1)$ noktasında bir kutbu varmış gibi görünür. Ama orada $1 - y$'nin değeri $2$'dir. $k$'de $1 + 1 \ne 0$ ise birinci formül, $s$'nin $(0, -1)$'de tanımlı olduğunu ve değerinin $0$ olduğunu gösterir.
:::

## Uyuşan kesirler yapışır

Kısmın ana teoremine geliyoruz. Önce sayılarla bir durum. $6$, $10$ ve $15$ tam sayılarının ortak asal çarpanı yoktur, dolayısıyla $D(6)$, $D(10)$ ve $D(15)$ kümeleri $\operatorname{Spec}\mathbb{Z}$'yi örter.
$$ 1 = 6 + 10 - 15 $$ {#eq:aff-partition}
bağıntısı bu örtü için, bir [[partition-of-unity|birimin ayrışımının]] bir manifold üzerinde yaptığını yapar: $1$ fonksiyonunu, her biri kümelerden birinin dışında sıfır olan üç fonksiyonun bir toplamı olarak yazar (@fig:aff-basis). Şimdi $a_1/6$, $a_2/10$ ve $a_3/15$ kesirleri rasyonel sayılar olarak eşit olsun. Ortak değer $b$ ise $a_1 = 6b$, $a_2 = 10b$ ve $a_3 = 15b$'dir, dolayısıyla
$$ a_1 + a_2 - a_3 = (6 + 10 - 15) b = b . $$
Demek ki $b$ bir tam sayıdır ve bağıntı onu paylardan hesaplar. $42/6$, $70/10$ ve $105/15$ için $b = 42 + 70 - 105 = 7$ verir.

::: figure fig:aff-basis {fig=g13-aff-basis width=0.95}
$\operatorname{Spec}\mathbb{Z}$ üzerinde birimin bir ayrışımı. Her satır, $1 = 6 + 10 - 15$'in bir teriminin ilk asallardaki değerlerini gösterir. Bir terim, kendi temel açık kümesinin dışındaki asallarda sıfırdır. Her asalda en az bir terim sıfır değildir ve bir sütundaki değerlerin toplamı $1$'dir.
:::

::: theorem thm:aff-exact (Ortak kısımlarda uyuşan kesirler yapışır) {lean="none: the proof is long and is left to a later pass"}
$A$ bir halka olsun, $f_1, \dots, f_n \in A$ birim ideali üretsin ve $M$ bir $A$-modülü olsun. O zaman
$$ 0 \to M \xrightarrow{\ \alpha\ } \prod_{i = 1}^n M_{f_i} \xrightarrow{\ \beta\ } \prod_{i, j = 1}^n M_{f_i f_j} $$ {#eq:aff-exact}
dizisi tamdır. Burada $\alpha(m) = (m/1)_i$'dir ve $\beta$, $(m_i)_i$'yi $M_{f_i f_j}$'deki $m_i - m_j$ farklarının ailesine gönderir.
:::

::: proof
*Kuvvetler.* Her $N \ge 1$ için $f_1^N, \dots, f_n^N$ kuvvetleri de birim ideali üretir. Aksi hâlde bir maksimal ideal bütün $f_i^N$'leri içerir. Bu ideal asaldır, dolayısıyla bütün $f_i$'leri içerir ve bu imkânsızdır. Demek ki şu bağıntı vardır:
$$ 1 = c_1 f_1^N + \dots + c_n f_n^N , \qquad c_i \in A . $$ {#eq:aff-relation}

*Birebirlik.* $m \in M$ olsun ve bütün $i$'ler için $M_{f_i}$'de $m/1 = 0$ olsun. Her $i$ için $f_i^{N_i} m = 0$ olan bir $N_i$ üssü vardır. $N \ge 1$, bütün $N_i$'lerden büyük ya da onlara eşit olsun. O zaman @eq:aff-relation, $m = \sum_i c_i f_i^N m = 0$ verir.

*Bileşke sıfırdır.* $m/1$'in $M_{f_i f_j}$'de, $M_{f_i}$'den ve $M_{f_j}$'den gelen görüntülerinin ikisi de $m/1$'dir.

*Yapıştırma.* $(m_i)_i$, $\beta$'nın çekirdeğinde olsun. $a_i \in M$ ve bütün $i$'ler için ortak bir $r \ge 1$ üssüyle $m_i = a_i/f_i^r$ yazarız. Bu mümkündür, çünkü $r \ge s$ için $a/f^s = f^{r - s}a/f^r$'dir. $M_{f_i f_j}$'deki $a_i/f_i^r = a_j/f_j^r$ eşitliği, $f_i f_j$'nin bir kuvvetinin $f_j^r a_i - f_i^r a_j$'yi sıfırladığını söyler. Sonlu sayıda ikili vardır, dolayısıyla ortak bir $N$ üssü hepsi için yeter:
$$ (f_i f_j)^N (f_j^r a_i - f_i^r a_j) = 0 \quad \text{şu indislerin hepsi için: } i, j . $$ {#eq:aff-agree}
$g_i = f_i^{N + r}$ ve $b_i = f_i^N a_i$ koyun. O zaman $m_i = b_i/g_i$'dir ve @eq:aff-agree şunu söyler:
$$ g_j b_i = g_i b_j \quad \text{şu indislerin hepsi için: } i, j . $$
@eq:aff-relation içinden bir $1 = \sum_j c_j g_j$ bağıntısı alın ve şunu koyun:
$$ m = \sum_j c_j b_j . $$ {#eq:aff-glued}
Her $i$ için $g_i m = \sum_j c_j g_i b_j = \sum_j c_j g_j b_i = b_i$ elde ederiz. Demek ki $M_{f_i}$'de $m/1 = b_i/g_i = m_i$ ve $\alpha(m) = (m_i)_i$'dir.
:::

İspat, sonlu sayıda $f_i$ olduğunu üç kez kullanır. Birinci parçanın $N$ üssü ve son parçanın ortak üsleri bunu gerektirir ve @eq:aff-glued içindeki toplam sonlu olmalıdır. @exr:aff-infinite-cover alıştırmasında teoremi sonsuz aileler için ispatlarsınız.

## Demet

::: theorem thm:aff-structure-sheaf (Bir spektrumun yapı demeti) {lean="none: this library has not stated the sections over the basic open sets yet"}
$A$ bir halka ve $X = \operatorname{Spec} A$ olsun.

1. $X$ üzerinde, bütün $f \in A$ için $\mathcal{O}_X(D(f)) = A_f$ olan ve bu halkalar arasındaki kısıtlama dönüşümleri $A$'dan gelen homomorfizmalara uyan bir $\mathcal{O}_X$ halka demeti vardır. Biricik bir izomorfizma farkıyla biriciktir. Özel olarak $\Gamma(X, \mathcal{O}_X) = A$'dır.
2. $x \in X$, $\mathfrak{p}$ asal idealinin noktası olsun. $\mathcal{O}_{X,x}$ sapı $A_{\mathfrak{p}}$'dir. Demek ki $(X, \mathcal{O}_X)$ bir yerel halkalı uzaydır ve kalan sınıfı cisimleri ve değerleri @def:aff-residue-field tanımındakilerdir.
:::

::: proof
1. Temel açık kümeler, sonlu kesişimler altında kapalı bir $\mathcal{B}$ tabanı oluşturur. $\mathcal{B}$ üzerinde, kısıtlama dönüşümleriyle birlikte, @eq:aff-values içindeki $\mathcal{O}(U)$ halkaları vardır. @thm:lrs-basis gereğince bunun, @def:lrs-basis-sheaf anlamında $\mathcal{B}$ üzerinde bir halka demeti olduğunu göstermek yeter.

*Sonlu örtülere indirgeme.* Her $D(f)$ kuazi kompakttır. Demek ki $\mathcal{B}$'nin bir üyesinin $\mathcal{B}$'nin üyeleriyle her örtüsünün sonlu bir alt örtüsü vardır ve @prop:lrs-finite-covers gereğince yalnızca sonlu örtüleri test edebiliriz.

*Sonlu örtüler.* $D(f) = D(f_1) \cup \dots \cup D(f_n)$ olsun. Bütün $f_i$'leri içeren bir asal $f$'yi içerir. Demek ki $f$, $(f_1, \dots, f_n)$'nin radikalindedir (@cor:prsp-radical-primes) ve $r \ge 1$ ve $d_i \in A$ olmak üzere $f^r = \sum_i d_i f_i$'dir. Bu, $A_f$'de $1 = \sum_i (d_i/f^r) f_i$ verir, dolayısıyla $f_i$'lerin görüntüleri $A_f$'nin birim idealini üretir. @thm:aff-exact teoremini $A_f$ halkasına, onun $A_f$ modülüne ve bu görüntülere uygularız. $A_f$'nin $f_i$'deki yerelleştirmesi $A_{f f_i}$'dir ve bu, $D(f_i) \subseteq D(f)$ olduğundan $\mathcal{O}(D(f f_i)) = \mathcal{O}(D(f_i))$'dir. Aynı yolla $f_i f_j$'deki yerelleştirme $\mathcal{O}(D(f_i) \cap D(f_j))$'dir. Bu özdeşleştirmeler $A$'dan gelen homomorfizmalara uyar, dolayısıyla dizideki dönüşümler kısıtlama dönüşümlerinden gelir. Demek ki @eq:aff-exact tam dizisi şunu söyler: ortak kısımlara kısıtlamaları eşit olan $s_i \in \mathcal{O}(D(f_i))$ fonksiyonlarının bir ailesi, $\mathcal{O}(D(f))$'deki yalnız bir fonksiyondan gelir. Bu, $\mathcal{B}$ üzerinde bir demet için koşuldur. $n = 0$ durumu, $f$'nin nilpotent olduğu ve $A_f = 0$'ın tek bir elemanı olduğu $D(f) = \varnothing$'nin boş örtüsüdür.

2. @thm:lrs-basis gereğince $x$'teki sap, $f \notin \mathfrak{p}$ olan $A_f$ halkalarının kolimitidir. Böyle her $f$, $A_{\mathfrak{p}}$'de tersinirdir, dolayısıyla kısıtlamalarla uyumlu $A_f \to A_{\mathfrak{p}}$ homomorfizmaları vardır ve bunlar bir $\mathcal{O}_{X,x} \to A_{\mathfrak{p}}$ homomorfizması verir. Örtendir, çünkü $s \notin \mathfrak{p}$ olan $a/s$, $A_s$'den gelir. Birebirdir: $a/f^n$, $0$'a giderse bir $s \notin \mathfrak{p}$ için $sa = 0$'dır. Demek ki $a/f^n$, $A_{sf}$'de $0$'dır ve $D(sf)$, $x$'i içerir. Böylece $x$'teki filiz $0$'dır.

$A_{\mathfrak{p}}$ halkası, maksimal ideali $\mathfrak{p}A_{\mathfrak{p}}$ olan bir yerel halkadır (@prop:lclz-local). Kalan sınıfı cismi $\kappa(x)$'tir ve $f \in A$'nın filizinin oradaki sınıfı $f(x)$'tir.
:::

Aynı ispat bir modül için de çalışır. $\mathcal{O}(U)$'nun yerine $M(U)$ ile, $X$ üzerinde, $D(f)$ kümeleri üzerindeki değerleri $M_f$ ve sapları $M_{\mathfrak{p}}$ olan bir değişmeli grup demeti verir. Bir afin varyetenin halkası için $\Gamma(X, \mathcal{O}_X) = A$ eşitliği, G7'nin @thm:mrat-affine-regular teoremidir: her noktada regüler olan bir fonksiyon bir polinomdur.

::: definition def:aff-affine-scheme (Yapı demeti ve afin şema)
@thm:aff-structure-sheaf teoreminin $\mathcal{O}_X$ demetine, $X = \operatorname{Spec} A$ için **spektrumun yapı demeti** (structure sheaf of a spectrum) denir. Bundan sonra $\operatorname{Spec} A$, $(\operatorname{Spec} A, \mathcal{O}_{\operatorname{Spec} A})$ yerel halkalı uzayı demektir. Bir **afin şema** (affine scheme), bir $A$ halkası için $\operatorname{Spec} A$'ya izomorf olan bir yerel halkalı uzaydır. *Afin şemaların bir morfizması*, yerel halkalı uzayların bir morfizmasıdır.
:::

::: lean def:aff-affine-scheme
:::

Sıfır halkası, biricik fonksiyonlar halkası sıfır halkası olan boş uzayı verir. Demek ki bu halkayla birlikte boş uzay bir afin şemadır: $\operatorname{Spec} 0 = \varnothing$. Bir $k$ cismi, halkası $k$ olan tek bir nokta verir. İzomorf cisimler izomorf şemalar verir, ama $\operatorname{Spec}\mathbb{Q}$ ile $\operatorname{Spec}\mathbb{R}$, her biri tek bir nokta olduğu hâlde, farklıdır.

::: proposition prop:aff-basic-affine (Temel açık kümeler afindir)
$X = \operatorname{Spec} A$ ve $f \in A$ olsun. $(D(f), \mathcal{O}_X|_{D(f)})$ açık alt uzayı $\operatorname{Spec} A_f$'ye izomorftur.
:::

::: proof
$A \to A_f$ boyunca daraltma, $\operatorname{Spec} A_f$'den $f$'yi içermeyen asalların kümesine, yani $D(f)$'ye bir birebir eşlemedir (@thm:lclz-prime-correspondence). Süreklidir (@prop:prsp-functorial). $f$ tersinir olduğundan $a/f^n$'nin $\operatorname{Spec} A_f$'deki temel açık kümesi $a/1$'inkidir ve görüntüsü $D(a) \cap D(f) = D(af)$'dir; bu bir açık kümedir. Demek ki birebir eşleme bir homeomorfizmadır.

$D(g) \subseteq D(f)$ olan $D(g)$ kümeleri, $D(f)$'nin, kesişimler altında kapalı bir tabanını oluşturur. İki demetin bunun üzerindeki değerleri $\mathcal{O}_X(D(g)) = A_g$ ve $(A_f)_g = A_{fg}$'dir. $D(fg) = D(g)$ olduğundan bunlar @lem:aff-canonical gereğince kanonik olarak izomorftur ve izomorfizmalar kısıtlamalara uyar. @thm:lrs-basis gereğince demetler izomorftur.
:::

::: lean prop:aff-basic-affine
:::

::: pitfall pit:aff-section-formula (Bir açık küme üzerindeki bir fonksiyon bir kesir olmak zorunda değildir)
$D(f)$ üzerinde her fonksiyon tek bir $a/f^n$ kesridir. Başka bir $U$ açık kümesi üzerinde bir fonksiyon, $U$'nun temel açık kümelerle bir örtüsü üzerinde, ortak kısımlarda eşit olan bir kesirler ailesidir. Bu yüzden $\mathcal{O}_X(U)$'yu kesirlerle betimlemeden önce bir örtü bulun. @prop:aff-punctured bir örnektir.
:::

::: check chk:aff-structure-sheaf
1. $\operatorname{Spec}\mathbb{Z}$'de hangi $n$'ler için $D(n) = D(12)$'dir? $5/18$'i, paydası $12$'nin bir kuvveti olan bir kesir olarak yazın.
2. $X = \operatorname{Spec}\mathbb{Z}/12$ için $\mathcal{O}_X(D(2))$ ve $\mathcal{O}_X(D(3))$ halkalarını bulun. $\mathbb{Z}/12$'nin onların çarpımı olduğunu kontrol edin.
3. $a_1/4$ ve $a_2/9$ kesirleri rasyonel sayılar olarak eşittir. İkisinin de temsil ettiği tam sayı için bir formül bulun.
4. @thm:aff-exact ispatının hangi parçası, $\mathbb{Z}$'de $n = 1$ ile $f_1 = 2$ için geçersizdir?
:::
