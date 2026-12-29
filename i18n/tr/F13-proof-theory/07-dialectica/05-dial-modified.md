---
title: Delil olarak fonksiyoneller
source: content/F13-proof-theory/07-dialectica/05-dial-modified.md
source_hash: "6867030d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kleene anlamında bir gerçekleyici bir sayıdır ve herhangi bir sayı herhangi bir programa verilebilir. “$A$ ise $B$” için program, $A$ için delil olmayan bir girdi görebilir ve o zaman sonsuza kadar çalışabilir. Biçimi gereği güvenli olan bir delilimiz olabilir mi? F7'de bunun aracı vardır: tipler. $\mathbb{N} \to \mathbb{N}$ tipinde bir terim yalnızca sayılara uygulanabilir ve T sistemindeki her hesaplama sona erer (@thm:indt-system-t-sn). Bu yüzden delilin T sisteminin terimleri olmasını isteriz ve fonksiyonlardan söz eden bir teoriye ihtiyacımız vardır.

## Bütün sonlu tiplerde aritmetik

Tipler ve terimler T sistemininkilerdir (@def:indt-system-t). Bir tip $\mathbb{N}$ ya da $\sigma \to \tau$'dur ve terimler, değişkenlerden $0$, $S$, $R_\sigma$ özyineleyicileri, uygulama ve $\lambda$ ile kurulur. $\mathbb{N}$'nin *düzeyi* 0'dır; $\sigma \to \tau$'nun düzeyi ise $\tau$'nun düzeyi ile $\sigma$'nın düzeyinin bir fazlasından büyük olanıdır. Demek ki sayılar üzerindeki fonksiyonların düzeyi 1'dir ve böyle bir fonksiyonu argüman olarak alan bir nesnenin düzeyi 2 ya da daha fazladır (@fig:dial-types).

::: figure fig:dial-types {fig=f13-dial-types width=0.95}
Ağaç olarak tipler. Sağ dal değere, sol dal argümana götürür. Bir tipin düzeyi, kökten bir yaprağa giden bir yoldaki sol dalların en büyük sayısıdır. Her ağacın altında, bu bölümün o tipte olan bir nesnesi durur.
:::

Bir terimden öbürüne β-adımlarıyla, $\lambda x . \, t x \to t$ η-adımlarıyla ($x$, $t$'de serbest olmamak üzere) ve özyineleyicinin adımlarıyla, ileriye ya da geriye doğru, terimin içindeki herhangi bir yerde gidilebiliyorsa iki terim birbirine *çevrilebilir*.

::: definition def:dial-ha-omega (Bütün sonlu tiplerde Heyting aritmetiği) {lean="none: Mathlib has no intuitionistic arithmetic"}
$\mathsf{HA}^\omega$ teorisinde her tip için bir değişken listesi ve T sisteminin terimleri vardır. Atomik formülleri $\bot$ ve $\mathbb{N}$ tipindeki terimler arasındaki $s = t$ eşitlikleridir. Formüller $\wedge$, $\vee$, $\rightarrow$ ile ve her $\sigma$ tipi için $\forall x^\sigma$ ve $\exists x^\sigma$ niceleyicileriyle kurulur. Kurallar ve aksiyomlar, şu değişikliklerle @def:dial-heyting-arithmetic tanımındakilerdir.

1. Niceleyici kuralları her tip için geçerlidir. $\forall$E ve $\exists$I'de terimin tipi değişkenin tipi olmalıdır.
2. Eşitlik ve tümevarım kuralları $\mathbb{N}$ tipindeki terimlerle ve değişkenlerle ilgilidir.
3. Yalnızca birbirine çevrilebilir terimlerle ayrılan formüller aynı formül sayılır. Bu, tanımlayıcı eşitliklerin yerini alır.
:::

Her ilkel özyinelemeli fonksiyon T sisteminin, $R_{\mathbb{N}}$ özyineleyicisi olan bir terimiyle verilir ve tanımlayıcı eşitlikleri o zaman çevirmeyle geçerlidir. Demek ki $\mathsf{HA}$'nın her formülünü $\mathsf{HA}^\omega$'nın bir formülü olarak okuyabiliriz ve $\mathsf{HA}$'nın her teoremi $\mathsf{HA}^\omega$'nın da bir teoremidir. Terimler için de $s + t$, $s \le t$ gibi yazılışlar kullanırız. $\mathsf{HA}^\omega$'nın bütün cümlelerinin *standart modelde* bir anlamı vardır; orada $\sigma \to \tau$, $\sigma$'dan $\tau$'ya bütün fonksiyonların kümesidir. Teoremler orada doğrudur.

Fonksiyonlar arasında bir eşitlik bir formül değildir. Onun yerine $\forall x^{\mathbb{N}} \, (f x = g x)$ yazabiliriz. Ama $\mathsf{HA}^\omega$, eşit fonksiyonların eşit sonuçlar verdiğini söylemez: şu *genişleme aksiyomu*
$$ \forall F^{(\mathbb{N} \to \mathbb{N}) \to \mathbb{N}} \; \forall f, g \; \bigl( \forall x^{\mathbb{N}} \, (f x = g x) \rightarrow F f = F g \bigr) $$ {#eq:dial-extensionality}
aksiyomlar arasında değildir. Nedenini @sec:dial-soundness kısmında göreceğiz.

## Terim listeleri ve durumlarla tanımlar

Bundan sonra $u$ gibi bir harf, herhangi tiplerdeki değişkenlerin sonlu bir $u_1, \dots, u_k$ listesinin, boş listenin de, yerini tutabilir. O zaman $\forall u$ bir niceleyici listesidir. $t$ bir $t_1, \dots, t_m$ listesiyse $t u$, $t_i u_1 \cdots u_k$ terimlerinin listesidir. Her $\sigma$ tipi için kapalı bir $0^\sigma$ terimi, yani değeri sabit 0 olan fonksiyon vardır. Onu bir değerin önemli olmadığı yerlerde kullanırız.

::: lemma lem:dial-lists (Listeler için durumlar ve özyineleme) {lean="none: Mathlib has no System T"}

1. Her tip listesi için, $z$ $\mathbb{N}$ tipinde, $a$, $b$ de bu tiplerin listeleri olmak üzere, bir $\operatorname{if}(z, a, b)$ terimi vardır; öyle ki $\operatorname{if}(0, a, b)$ $a$'ya, $\operatorname{if}(S z, a, b)$ de $b$'ye çevrilebilir.
2. Uygun tiplerdeki $a$ ve $g$ listeleri için bir $r(z)$ terim listesi vardır; öyle ki $r(0)$ $a$'ya, $r(S z)$ de $g z \, r(z)$'ye çevrilebilir.
:::

::: proof
*Madde 1.* Bir tek $\sigma$ tipi için $R_\sigma \, a \, (\lambda k . \lambda r . \, b) \, z$'yi alın. Bir liste için bunu her elemanda yapın.

*Madde 2.* Listenin yalnızca bir elemanı varsa $R_\sigma \, a \, g \, z$'yi alın. Genel olarak $r_i(S z)$ elemanı, $r(z)$'nin bütün elemanlarını gerektirebilir. Listeyi bir tek fonksiyonun içine paketleriz. Her $\sigma_i$ tipi, $\rho_i$ argüman tiplerinin bir listesi olmak üzere $\rho_{i} \to \mathbb{N}$ biçimindedir. Bu tiplerdeki bir $b_1, \dots, b_k$ listesi şu fonksiyon olarak paketlenir:
$$ \lambda j \, w_1 \cdots w_k . \, (b_1 w_1 \text{, eğer } j = 1, \ b_2 w_2 \text{, eğer } j = 2, \ \dots) , $$
burada her $w_i$, tipleri $\rho_i$ olan bir değişken listesidir. Değeri bir sayıdır, dolayısıyla $\mathbb{N}$ tipi için madde 1 durumları sağlar. Paketlenmiş bir $h$ listesinden $i$ numaralı elemanı $\lambda w_i . \, h \, \underline{i} \, 0 \cdots w_i \cdots 0$ olarak geri alırız. $h$, paketlenmiş $b$ listesiyse bu, $\lambda w_i . \, b_i w_i$'ye, η-adımlarıyla da $b_i$'ye çevrilebilir. Şimdi özyineleyiciyi, paketlenmiş listelerin bir tek tipi için kullanın. Her adımda elemanları çıkarın, $g$'yi uygulayın ve sonuçları yeniden paketleyin.
:::

Niceleyicisiz ve $\vee$ içermeyen bir $P$ formülünün, @lem:hilp-indicator lemmasındaki gibi, $\mathbb{N}$ tipinde bir $\chi_P$ *karakteristik terimi* vardır: değeri $P$ sağlanıyorsa 1, sağlanmıyorsa 0'dır. Demek ki $\operatorname{if}(\chi_P, a, b)$, $P$ yanlışsa $a$, $P$ doğruysa $b$'dir. $\mathsf{HA}^\omega$'da “niceleyicisiz” sözünü yalnızca $\vee$ de içermeyen formüller için kullanacağız. Bununla bir şey yitirmeyiz, çünkü böyle $P$ ve $Q$ için $P \vee Q$, $\neg P \rightarrow Q$'ya denktir.

## Değiştirilmiş gerçeklenebilirlik

::: definition def:dial-modified-realizability (Değiştirilmiş gerçeklenebilirlik) {lean="none: Mathlib has no intuitionistic arithmetic"}
$\mathsf{HA}^\omega$'nın her $A$ formülü ve tipleri yalnızca $A$'ya bağlı olan bir $t$ terim listesi için, “$t$, $A$'yı *değiştirilmiş anlamda gerçekler*” formülü, sembollerle $t \mathrel{\mathbf{mr}} A$, aşağıdaki gibi verilir. Bu kavrama **değiştirilmiş gerçeklenebilirlik** (modified realizability) denir.

1. Atomik bir $A$ formülü için liste boştur ve formül $A$'nın kendisidir.
2. $s, t \mathrel{\mathbf{mr}} (A \wedge B)$, $(s \mathrel{\mathbf{mr}} A) \wedge (t \mathrel{\mathbf{mr}} B)$'dir.
3. $z, s, t \mathrel{\mathbf{mr}} (A \vee B)$, $(z = 0 \rightarrow s \mathrel{\mathbf{mr}} A) \wedge (\neg \, z = 0 \rightarrow t \mathrel{\mathbf{mr}} B)$'dir.
4. $t \mathrel{\mathbf{mr}} (A \rightarrow B)$, $\forall u \, (u \mathrel{\mathbf{mr}} A \rightarrow t u \mathrel{\mathbf{mr}} B)$'dir.
5. $t \mathrel{\mathbf{mr}} \forall x \, A(x)$, $\forall x \, (t x \mathrel{\mathbf{mr}} A(x))$'tir.
6. $s, t \mathrel{\mathbf{mr}} \exists x \, A(x)$, $t \mathrel{\mathbf{mr}} A(s)$'dir.
:::

Madde 4'ü Kleene'nin maddesiyle karşılaştırın. Burada bir $u$ girdisinin tipi doğrudur ve $t u$'nun her zaman bir değeri vardır. Ama bu değerin $B$ için delil olduğu, yalnızca $u$ $A$ için delilse kesindir. $t \mathrel{\mathbf{mr}} A$ formülünde ne $\vee$ ne $\exists$ vardır. Böyle formüllere *$\exists$ içermeyen* formüller deriz. $\exists$ içermeyen bir $A$ formülü için liste boştur ve maddelerden görüldüğü gibi $\mathrel{\mathbf{mr}} A$, $A$'nın kendisidir.

::: example ex:dial-even-modified (Tiplerle çift ya da tek)
@eq:dial-even içindeki $E$'nin değiştirilmiş bir gerçekleyicisi, $\mathbb{N} \to \mathbb{N}$ tipinde ve şunu sağlayan üç fonksiyonun bir $z, h, k$ listesidir:
$$ \forall x \, \bigl( (z x = 0 \rightarrow x = 2 \cdot h x) \wedge (\neg \, z x = 0 \rightarrow x = 2 \cdot k x + 1) \bigr) . $$
$\operatorname{rem}$, $\operatorname{half}$ ve $\operatorname{half}$ için olan terimleri alın. $x = 7$ için değerleri 1, 3 ve 3'tür. $x$ tek sayıysa $h$'nin değeri kullanılmaz, ama bulunması gerekir, çünkü her terimin bir değeri vardır.
:::

$\mathsf{HA}^\omega$'nın ötesine geçen iki ilke gerçekleyicilerini bedavaya elde eder. *Seçim aksiyomu* ve *$\exists$ içermeyen öncüllerden bağımsızlık* şu şemalardır:
$$ \mathsf{AC}: \ \forall x \, \exists y \, A(x, y) \rightarrow \exists Y \, \forall x \, A(x, Y x) , \qquad \mathsf{IP}_{\mathrm{ef}}: \ (B \rightarrow \exists y \, A(y)) \rightarrow \exists y \, (B \rightarrow A(y)) , $$ {#eq:dial-choice}
burada $x$ ve $y$ herhangi tiplerdedir, $B$'de $\exists$ ve $\vee$ yoktur ve $y$, $B$'de serbest değildir.

::: theorem thm:dial-modified (Değiştirilmiş gerçeklenebilirlik sağlamdır) {lean="none: Mathlib has no intuitionistic arithmetic"}
$\mathsf{AC}$ ve $\mathsf{IP}_{\mathrm{ef}}$ ile birlikte $\mathsf{HA}^\omega$, $A$'yı ispatlıyorsa T sisteminin, serbest değişkenleri yalnızca $A$'nınkiler olan terimlerinden bir $t$ listesi vardır; öyle ki $\mathsf{HA}^\omega$, $t \mathrel{\mathbf{mr}} A$'yı ispatlar.
:::

::: proof
Daha fazlasını gösteririz. *Büyük teoride $A_1, \dots, A_m \vdash B$ olsun. O zaman öyle $t(\vec{u})$ terimleri vardır ki $\mathsf{HA}^\omega$, $u_i \mathrel{\mathbf{mr}} A_i$ varsayımlarından $t(\vec{u}) \mathrel{\mathbf{mr}} B$'yi ispatlar.* Bir öncülün terimlerinde sonuçta geçmeyen serbest değişkenler varsa onların yerine $0^\sigma$ koyarız.

Terimler, @thm:dial-realizability ispatındakilerin tiplerle yazılmış biçimidir. $A_i$ varsayımı için $u_i$'yi alın. $\wedge$ için iki listeyi birleştirin ya da bir parçayı alın. $\vee$'nin girişi için $0, t, 0^\sigma$ ya da $\underline{1}, 0^\sigma, t$'yi alın. $\vee$'nin elemesi için $z, a, b$ $A \vee B$'ye, $t_1(v)$ ve $t_2(w)$ de $C$'nin iki türetimine ait olsun. $\operatorname{if}(z, t_1(a), t_2(b))$'yi alın. $\mathsf{HA}^\omega$'da $z = 0$ ya da bir $z'$ için $z = S(z')$'dür. İki durumda da @lem:dial-lists ve $\vee$ maddesi bu listenin $C$'yi gerçeklediğini gösterir. $\rightarrow$ için $\lambda v . \, t_1(v)$'yi ve $t_1 t_2$ uygulamasını alın. $\forall$ için $\lambda x . \, t$'yi ve $t s$ uygulamasını alın. $\exists$'in girişi için $s, t$'yi alın; $\exists$'in elemesi için iki parçayı $t_1$'e koyun. $\bot$ kuralı için iddianın varsayımları $\mathsf{HA}^\omega$'da $\bot$'ye götürür, dolayısıyla $0^\sigma$ sonucu gerçekler. Eşitlik kuralları için boş listeyi ve $t_2$'yi alın. Burada $\mathsf{HA}^\omega$'nın eşitlik kuralı $t_2 \mathrel{\mathbf{mr}} A(s)$'den $t_2 \mathrel{\mathbf{mr}} A(s')$'ye götürür. Bir formüldeki birbirine çevrilebilir terimler, iddiada da birbirine çevrilebilir terimlere götürür. $S$ ile ilgili aksiyomlar $\exists$ içermez, bu yüzden boş listeyle kendilerini gerçeklerler.

*Tümevarım.* $a$ $A(0)$'a, $t_2(x, v)$ de $A(S(x))$'in $A(x)$'ten türetimine ait olsun. @lem:dial-lists lemmasının 2. maddesi gereğince $r(0) = a$ ve $r(S x) = t_2(x, r(x))$ olan bir $r(x)$ listesi vardır. $r(x) \mathrel{\mathbf{mr}} A(x)$ formülü için tümevarım kuralı $r(s) \mathrel{\mathbf{mr}} A(s)$'yi verir.

*İki ilke.* $\forall x \, \exists y \, A(x, y)$'nin bir gerçekleyicisi, $\forall x \, (T x \mathrel{\mathbf{mr}} A(x, Y x))$ olan bir $Y, T$ listesidir. Bu, sembolü sembolüne, $Y, T$'nin $\exists Y \, \forall x \, A(x, Y x)$'i gerçeklemesinin anlamıdır. Demek ki özdeşlik $\mathsf{AC}$'yi gerçekler. $\mathsf{IP}_{\mathrm{ef}}$ için $B$'nin listesi boştur. Öncülün bir gerçekleyicisi, $B \rightarrow t \mathrel{\mathbf{mr}} A(s)$ olan bir $s, t$ listesidir ve bu aynı zamanda $s, t$'nin sonucu gerçeklediğini söyler.
:::

Küme teorisinde seçim aksiyomu bir fonksiyonun var olduğunu iddia eder ve onun için bir kural vermez. Burada ise “her $x$ için bir $y$ vardır” için delil zaten bir fonksiyon*dur*, bu yüzden seçilecek bir şey kalmaz.

Peki klasik ispatlar? $\mathsf{PA}$ için, $\neg \neg \exists y \, P(y)$'nin tanığı koruyan bir okumasına ihtiyacımız vardır. Değiştirilmiş gerçeklenebilirlik bunu yapamaz. $\neg A$ formülünün delili her zaman boş listedir, dolayısıyla içerideki bir tanık kaybolur. Markov ilkesinin de değiştirilmiş bir gerçekleyicisi yoktur (@exr:dial-markov-modified). Bir sonraki kısım bunu ikinci bir terim listesiyle onarır.

::: check chk:dial-modified

1. $A$ ve $B$ eşitlikse $\forall x^{\mathbb{N}} \, \exists y^{\mathbb{N}} \, A(x, y) \rightarrow \exists z^{\mathbb{N}} \, B(z)$'nin değiştirilmiş bir gerçekleyicisindeki terimlerin tipleri nelerdir?
2. $((\mathbb{N} \to \mathbb{N}) \to \mathbb{N}) \to \mathbb{N}$ tipinin düzeyi nedir? Ağacını çizin.
3. Bir formülü değiştirilmiş anlamda gerçekleyen bir terimin neden her zaman bir değeri vardır, oysa Kleene'nin bir gerçekleyicisi bazı girdilerde sonsuza kadar çalışabilir?
:::
