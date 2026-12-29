---
title: "Teorilerin haritası"
source: content/F8-model-theory/12-stability-forking/08-stbl-map.md
source_hash: "f219c340"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kararlı olmayan bir teorinin uzun merdivenleri vardır. Uzun bir merdivenin iki farklı nedeni vardır. Ya bir formül büyük sonlu kümelerin bütün alt kümelerini keser ya da tanımlanabilir kümelerin bir ailesi adım adım büyür. İki neden, dört bölgesi olan bir harita verir.

::: definition def:stbl-ip-sop (Bağımsızlık özelliği ve kesin sıralama özelliği)
$\varphi(x, y)$ bir formül ve $T$ tam bir teori olsun.

1. Her $n$ için aşağıdaki geçerliyse $\varphi$ formülü $T$ içinde **bağımsızlık özelliği** (independence property) taşır. $T$'nin bir modelinde öyle $a_1, \dots, a_n$ sıralıları ve her $S \subseteq \{1, \dots, n\}$ için öyle bir $b_S$ sıralısı vardır ki $\models \varphi(a_i, b_S)$ ancak ve ancak $i \in S$ ise geçerlidir.
2. Her $n$ için $T$'nin bir $\mathfrak{M}$ modelinde $\varphi(\mathfrak{M}, b_1) \subsetneq \varphi(\mathfrak{M}, b_2) \subsetneq \dots \subsetneq \varphi(\mathfrak{M}, b_n)$ olan $b_1, \dots, b_n$ sıralıları varsa $\varphi$ formülü $T$ içinde **kesin sıralama özelliği** (strict order property) taşır.

Bu özelliklerden birini $T$ içinde taşıyan bir formül varsa, $T$ teorisi o özelliği taşır.
:::

Her $n$ için iki koşul da cümledir, dolayısıyla modelin seçimi önemli değildir. “Bağımsızlık özelliği” adının Kısım 12.7'deki bağımsızlıkla bir ilgisi yoktur. Bu ad, $\varphi(a_i, b)$ olan $b$ sıralılarının oluşturduğu $n$ kümeden söz eder. Bir Venn şemasındaki gibi, içeride ve dışarıda olmanın her birleşimi ortaya çıkar.

::: lemma lem:stbl-two-reasons (Her özellik merdivenler verir)
Bağımsızlık özelliği taşıyan bir formül sıralama özelliği taşır; kesin sıralama özelliği taşıyan bir formül de sıralama özelliği taşır.
:::

::: proof
Birinci durumda $S = \{1, \dots, j - 1\}$ ile $b_j = b_S$ olsun. O zaman $\varphi(a_i, b_j)$ ancak ve ancak $i < j$ ise doğrudur. İkinci durumda $n \geq 1$ olsun, uzunluğu $n + 1$ olan bir zincir alın ve $i \leq n$ için $a_i$, $\varphi(\mathfrak{M}, b_{i+1})$ içinde olan ve $\varphi(\mathfrak{M}, b_i)$ içinde olmayan bir sıralı olsun. O zaman $\varphi(a_i, b_j)$ ancak ve ancak $j \geq i + 1$ ise doğrudur.
:::

Üçüncü bir neden yoktur.

::: theorem thm:stbl-dividing-line (İki neden)
$T$, sonsuz modelleri olan tam bir teori olsun. O zaman $T$, ancak ve ancak bağımsızlık özelliği ya da kesin sıralama özelliği taşıyorsa kararlı değildir.
:::

Bir yön lemmadır. @exr:stbl-dividing-line öbür yönün tam bir ispatı boyunca yol gösterir. Teorem Shelah'a aittir; bir ispatı [@chernikov2015, Teorem 2.46] içindedir. @fig:stbl-map dört bölgeyi gösterir.

::: figure fig:stbl-map {fig=f8-stbl-map width=0.95}
Her bölgede örnekleriyle harita. Kararlı teoriler iki özellikten hiçbirini taşımaz ve ω-kararlı teoriler bunların bir bölümüdür. Vektör uzayları sayılabilir bir cisim üzerindedir. Resim daha ince birçok bölgeyi dışarıda bırakır ve alanların bir anlamı yoktur.
:::

## Dört bölge

::: example ex:stbl-map-order (Yoğun sıralamalar)
$(\mathbb{Q}, <)$ içinde $\{x : x < b\}$ kümeleri bir zincir oluşturur, dolayısıyla kesin sıralama özelliği geçerlidir. Bağımsızlık özelliği hiçbir $\varphi(x, y)$ formülü için geçerli değildir. $x$'in uzunluğu $n$, $y$'nin uzunluğu $m$ olsun ve $\mathbb{Q}$ içinde $a_1, \dots, a_N$ sıralılarını alın. Bunların bileşenleri, en çok $nN$ sayılı bir $F$ kümesi oluşturur. @thm:dfn-dlo-qe gereğince $\{i : \mathbb{Q} \models \varphi(a_i, b)\}$ kümesi yalnızca $b$'nin her bileşeninin $F$'nin sırasındaki yerine ve $b$'nin bileşenlerinin kendi aralarındaki sırasına bağlıdır. Demek ki, $c_m$, $m$ sayıyı eşitliklere izin vererek sıralama yollarının sayısı olmak üzere, böyle en çok $c_m (2nN + 1)^m$ küme vardır. Büyük $N$ için bu $2^N$'den küçüktür.
:::

::: example ex:stbl-map-random (Rastgele çizge)
$E$ rastgele çizgenin ayrıt bağıntısı olsun. Farklı $a_1, \dots, a_n$ köşeleri ve her $S$ için genişletme özelliği, $a_i$'lerden tam olarak $i \in S$ olanlara bağlı olan bir $b_S$ köşesi verir. Demek ki $E(x, y)$ bağımsızlık özelliği taşır.

*Hiçbir formül kesin sıralama özelliği taşımaz.* $x$'in uzunluğu $n$ ve $y$'nin uzunluğu $m$ olmak üzere $\varphi(x, y)$ onu taşısın. $D_0 \subsetneq D_1 \subsetneq \dots \subsetneq D_{2n+1}$ olmak üzere $D_i = \varphi(\mathfrak{R}, b_i)$ olsun. $2m$ köşenin sonlu sayıda niceleyicisiz tipi vardır. Demek ki @cor:cpct-finite-ramsey gereğince zinciri, $i < j$ olan bütün $(b_i, b_j)$ ikililerinin niceleyicisiz tipi aynı olacak biçimde seçebiliriz. En az dört terimi olduğunu kabul edebiliriz. O zaman $b_i$'lerin her koordinatı ya zincir boyunca sabittir ya da $b_i$ içindeki köşesi öbür $b_j$'lerin bütün bileşenlerinden farklıdır.

$c \in D_{n+1} \setminus D_n$ olsun. $c$ sıralısının $n$ bileşeni vardır ve her bileşen en çok bir $b_i$'nin sabit olmayan bir koordinatıdır. Demek ki $c$'nin hiçbir bileşeni $b_i$'nin ya da $b_j$'nin sabit olmayan bir koordinatı olmayacak biçimde $i \leq n$ ve $j \geq n + 1$ vardır. O zaman $c \in D_j$ ve $c \notin D_i$'dir. Genişletme özelliği, $b_i$ ile, $c$'nin $b_j$ ile olduğu gibi ve $b_j$ ile, $c$'nin $b_i$ ile olduğu gibi ilişkili olan bir $c'$ sıralısı verir. $c$'nin sabit koordinat olan bileşenlerini tutar ve öbürleri için birer birer yeni köşeler seçeriz. Rastgele çizge niceleyicileri eler (@thm:frai-random-graph), dolayısıyla $c' \in D_i$ ve $c' \notin D_j$'dir. Bu, $D_i \subseteq D_j$ ile çelişir.
:::

@ex:stbl-random-graph-order, hiçbir $\rho(x, x')$ formülünün sonsuz bir $X$ köşe kümesi üzerinde bir doğrusal sıralama tanımlamadığını da söz vermişti. Denklik farkıyla $\rho$, $x = x'$'nün, $E(x, x')$'nün ve yalnızca $x$'e ya da yalnızca $x'$'ne ilişkin sonlu sayıda formülün bir Boole birleşimidir. $X$'in sonsuz sayıda köşesi bu son formüllerin hepsinde uyuşur. Bunların ikisi, $u$ ve $v$ için, $E$ simetrik olduğundan $\rho(u, v)$ ve $\rho(v, u)$ formülleri denktir.

::: example ex:stbl-map-arithmetic (Aritmetik)
$(\mathbb{N}, +, \cdot)$ yapısı iki özelliği de taşır. $\exists z \, (x + z = y)$ formülü sıralamayı tanımlar. $\exists z \, (x \cdot z = y)$ formülü $x$'in $y$'yi böldüğünü söyler. Farklı $a_1, \dots, a_n$ asal sayıları için $b_S$, $i \in S$ olan $a_i$'lerin çarpımı olsun. O zaman $a_i$, $b_S$'yi ancak ve ancak $i \in S$ ise böler.
:::

Cisimler dört bölgenin hepsinde bulunur. Cebirsel kapalı cisimler ω-kararlıdır. Gerçek sayıların sıralı cismi kesin sıralama özelliği taşır. Bağımsızlık özelliği taşımaz; Kısım 13.8 bunu bir doğru üzerindeki kümeler için ispatlar. Bütün sonlu cisimlerde doğru olan bütün cümleleri sağlayan sonsuz cisimlere *sözde sonlu* denir. Bunlar bağımsızlık özelliği taşır [@chatzidakis2009, 6.7]. Julia Robinson'ın bir teoremi gereğince $\mathbb{N}$, $\mathbb{Q}$ cisminde tanımlanabilirdir [@robinson1949]. Demek ki bu cisim iki özelliği de taşır.

## Vapnik-Chervonenkis boyutu

Bağımsızlık özelliğinin bir sayısı vardır. Bir $X$ kümesinin alt kümelerinden oluşan bir $\mathcal{S}$ ailesi, sonlu bir $F \subseteq X$ kümesinin her alt kümesi $S \in \mathcal{S}$ ile $F \cap S$ biçimindeyse, $F$'yi *parçalar*. $\mathcal{S}$'nin *VC boyutu*, $\mathcal{S}$'nin parçaladığı sonlu bir kümenin en büyük büyüklüğüdür; en büyük bir büyüklük yoksa $\infty$'dur.

::: proposition prop:stbl-vc-dimension (Bağımsızlık özelliği ve VC boyutu)
$\varphi(x, y)$ bir formül, $\mathfrak{M} \models T$ olsun ve $d$, $b$, $M$ içinde olmak üzere $\varphi(\mathfrak{M}, b)$ kümelerinin ailesinin VC boyutu olsun.

1. $d$ sayısı $T$'nin bütün modelleri için aynıdır ve $d$ ancak ve ancak $\varphi$ bağımsızlık özelliği taşımıyorsa sonludur.
2. $\varphi$'nin en uzun bir merdiveni varsa $d$ en çok onun uzunluğudur.
3. $d$ sonluysa $\varphi^*$ karşıt formülünün $d^*$ VC boyutu $2^{d + 1}$'den küçüktür.
:::

::: proof
1. @def:stbl-ip-sop tanımındaki $a_1, \dots, a_n$ ve $b_S$ sıralıları $\{a_1, \dots, a_n\}$'nin parçalandığını söyler. Her $n$ için bu tek bir cümledir.

2. @lem:stbl-two-reasons lemmasının ispatı gereğince, $n$ elemanlı parçalanan bir küme, uzunluğu $n$ olan bir merdiven verir.

3. $\varphi^*$'ın $2^{d+1}$ sıralıdan oluşan bir kümeyi parçaladığını varsayalım. Bunları $S \subseteq \{0, \dots, d\}$ ile $b_S$ olarak numaralarız. Her $i \leq d$ için, $\varphi(a_i, b_S)$'nin tam olarak $i$'yi içeren $S$'ler için doğru olduğu bir $a_i$ sıralısı vardır. Demek ki $\varphi(\mathfrak{M}, b_S)$ kümeleri $\{a_0, \dots, a_d\}$'nin bütün alt kümelerini keser. $S = \{i\}$, $a_i$'yi öbürlerinden ayırdığından $a_i$'ler farklıdır. Demek ki $d + 1$ eleman parçalanır; bu bir çelişkidir.
:::

Demek ki $\varphi$, ancak ve ancak $\varphi^*$ bağımsızlık özelliği taşıyorsa bağımsızlık özelliği taşır. İki kavram arasındaki bağı Laskowski buldu [@laskowski1992].

## Kararlılık olmadan bağımsızlık

Rastgele çizge kararlı değildir, ama kuralların çoğunu sağlayan bir bağımsızlık kavramı vardır. Her $p \in S_n(A)$ tipi, $\lvert A_0 \rvert \leq \lvert \mathcal{L} \rvert$ olan en az bir $A_0 \subseteq A$ üzerinde bölünmüyorsa $T$ teorisine *basit* denir. @thm:stbl-general-base teoreminin 4. maddesi gereğince kararlı teoriler basittir. Rastgele çizgenin ve sözde sonlu cisimlerin teorileri basittir ([@chernikov2015, Kısım 3], [@chatzidakis2009, 6.12]). Basit teoriler kesin sıralama özelliği taşımaz [@casanovas2007, Kısım 2].

Basit bir teoride bir model üzerindeki bir tipin çatallanmayan birçok genişlemesi olabilir. Geçerli kalan, bunların ikisini bir araya getirmenin bir kuralıdır. Küçük $C$ kümeleri üzerinde, sıralılar arasında bir $a \mathrel{\perp\!\!\!\perp}_C b$ bağıntısını ele alın. Aşağıdaki geçerliyse bu bağıntı *modeller üzerinde bağımsızlık teoremi*ni sağlar. $a$ ve $a'$'nün bir $\mathfrak{M}$ modeli üzerindeki tipi aynı olsun ve $a \mathrel{\perp\!\!\!\perp}_M b$, $a' \mathrel{\perp\!\!\!\perp}_M b'$ ve $b \mathrel{\perp\!\!\!\perp}_M b'$ olsun. O zaman $a'' \mathrel{\perp\!\!\!\perp}_M b b'$ olan öyle bir $a''$ vardır ki $Mb$ üzerindeki tipi $a$'nınki, $Mb'$ üzerindeki tipi $a'$'nünküdür.

::: theorem thm:stbl-kim-pillay (Kim ve Pillay)
$T$ tam ve sonsuz modelli olsun. O zaman $T$, ancak ve ancak $\mathbb{U}$ içinde bir bağımsızlık bağıntısının aksiyomlarını [@casanovas2007, Tanım 12.2] ve modeller üzerinde bağımsızlık teoremini sağlayan bir $\mathrel{\perp\!\!\!\perp}$ bağıntısı varsa basittir. Böyle bir bağıntı varsa o, “çatallanmaz” bağıntısıdır.
:::

Aksiyomlar şunlardır: otomorfizmalar altında değişmezlik, monotonluk (tabanda da), normallik, geçişlilik, genişleme, sonlu karakter ve yerel karakter. Bu teoremi ispatlamıyoruz; bkz. [@casanovas2007, Teorem 12.21] ve özgün makale [@kimpillay1997].

::: check chk:stbl-map

1. Sonsuz sayıda sonsuz sınıfı olan bir denklik bağıntısının teorisi hangi bölgededir?
2. Sonsuz bir kümede $x = y$'nin VC boyutunun $1$ olduğunu gösterin.
3. $\varphi(x, y)$ kesin sıralama özelliği taşısın. $\neg \varphi(x, y)$ formülünün de onu taşıdığını gösterin.
:::
