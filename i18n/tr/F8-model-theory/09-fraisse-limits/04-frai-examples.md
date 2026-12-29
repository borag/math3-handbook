---
title: "Örnekler"
source: content/F8-model-theory/09-fraisse-limits/04-frai-examples.md
source_hash: "386cc50b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:frai-fraisse teoremini kullanmak için bir sınıfta üç özelliği kontrol ederiz, sonra limiti adı olan bir özellikle tanırız. Bu kısım bunu altı sınıf için yapar. Yedinci bir sınıfta amalgamlama başarısız olur.

## Sıralamalar ve çizgeler

::: example ex:frai-orders (Sonlu doğrusal sıralamalar)
Sonlu doğrusal sıralamaların kalıtsallık özelliği vardır ve bunlardan ikisinin, ortak bir $A$ alt sıralaması üzerinde bir amalgamı vardır. İki yandan herhangi birinin her yeni elemanı ya $A$'nın komşu elemanları arasındaki bir aralıktadır ya da hepsinin altında veya üstündedir. Her aralıkta birinci yanın yeni elemanlarını ikincininkilerin altına koyun. Ortak gömme, ortak eleman olmadan, aynıdır. $\mathfrak{M}$ limit olsun. $M$ içinde $a < b$ için, $a < c < b$ olmak üzere $\{a, b\} \subseteq \{a, c, b\}$'ye uygulanan genişletme özelliği, $a$ ile $b$ arasında bir eleman verir. Aynı biçimde $\mathfrak{M}$'nin en küçük elemanı da en büyük elemanı da yoktur. Demek ki $\mathfrak{M}$ uç noktasız, sayılabilir ve yoğun bir sıralamadır ve @thm:dfn-cantor gereğince $(\mathbb{Q}, <)$'ya izomorftur. Öbür yönde, @lem:dfn-extension $\mathbb{Q}$'nun genişletme özelliğini taşıdığını söyler.
:::

Bir çizgede alt yapılar üretilmiş alt çizgelerdir. Demek ki çizgelerin bir gömmesi ayrıtları korur ve *ayrıt olmayan çiftleri* de korur: bağlı olmayan iki köşe bağlı olmayan iki köşeye gider. Bu, aşağıdaki bütün örneklerde önemlidir.

$\mathfrak{A} \subseteq \mathfrak{B}_1$ ve $\mathfrak{A} \subseteq \mathfrak{B}_2$, $B_1 \cap B_2 = A$ olan çizgeler olsun. *Serbest amalgam*ın köşe kümesi $B_1 \cup B_2$'dir ve ayrıtları $\mathfrak{B}_1$'in ve $\mathfrak{B}_2$'nin ayrıtlarıdır. $A$ içindeki iki köşe, ancak ve ancak $\mathfrak{B}_2$ içinde bağlıysa $\mathfrak{B}_1$ içinde bağlıdır, dolayısıyla iki çizge de serbest amalgamın üretilmiş alt çizgeleridir. $B_1 \setminus A$ ile $B_2 \setminus A$ arasında hiçbir ayrıt yoktur.

::: example ex:frai-graphs (Sonlu çizgeler)
Sonlu çizgeler bir Fraïssé sınıfı oluşturur. Sonlu bir çizgenin üretilmiş bir alt çizgesi sonlu bir çizgedir ve sayılabilir sayıda izomorfizma tipi vardır. Serbest amalgam bir amalgam verir, ayrık birleşim de iki çizgeyi ortak bir çizgeye gömer. $\mathfrak{A}$ bir $ab$ ayrıtı, $\mathfrak{B}_1$ bir $abc$ üçgeni, $\mathfrak{B}_2$ de $d$'nin yalnızca $b$'ye bağlı olduğu $a b d$ yolu olsun. @fig:frai-amalgam serbest amalgamı gösterir. Başka amalgamlar $cd$ ayrıtını ekler. Hiçbir amalgam $c$ ile $d$'yi özdeşleştirmez: o zaman bu köşe $c$ olarak $a$'ya bağlı, $d$ olarak $a$'ya bağlı olmayan bir köşe olurdu. Limit, Kısım 9.6'nın ispatladığı gibi, rastgele çizgedir.
:::

::: figure fig:frai-amalgam {fig=f8-frai-amalgam width=0.9}
Solda: ortak parça olan bir $ab$ ayrıtı ve onun üzerindeki iki çizge, bir $abc$ üçgeni ve bir $abd$ yolu. Sağda: bunların serbest amalgamı; $a$, $b$, $c$, $d$ olmak üzere dört köşesi vardır ve $c$ ile $d$ arasında ayrıt yoktur. Resim, $cd$ ayrıtı olan amalgamı göstermez.
:::

::: proposition prop:frai-henson (Tam parçası olmayan çizgeler)
$n \geq 3$ olsun. $n$ köşeli hiçbir tam alt çizge içermeyen sonlu çizgeler bir Fraïssé sınıfı oluşturur.
:::

::: proof
Böyle bir çizgenin üretilmiş bir alt çizgesinin de $n$ köşeli tam alt çizgesi yoktur; ayrık bir birleşimin de yoktur, çünkü tam bir alt çizge bağlantılıdır. Amalgamlama için $\mathfrak{B}_1$ ile $\mathfrak{B}_2$'nin $\mathfrak{A}$ üzerindeki $\mathfrak{C}$ serbest amalgamını alın. $Q$, $\mathfrak{C}$'nin herhangi ikisi bağlı olan köşelerinden oluşan bir küme olsun. $Q$'nun bir $x \in B_1 \setminus A$ köşesi ve bir $y \in B_2 \setminus A$ köşesi olsaydı $x$ ile $y$ bağlı olurdu, ama serbest amalgamda böyle bir ayrıt yoktur. Demek ki $Q \subseteq B_1$ ya da $Q \subseteq B_2$ olur ve $Q$'nun $n$'den az köşesi vardır.
:::

Bu sınıfın limiti $\mathfrak{H}_n$ **Henson çizgesi**dir (Henson graph). $n = 3$ için bu, içinde üçgensiz her sonlu çizgenin bulunduğu, sayılabilir ve ultrahomojen üçgensiz çizgedir.

## Kısmi sıralamalar

İki kısmi sıralamanın serbest amalgamı geçişken olmayabilir: $a \in A$ olmak üzere $x <_1 a$ ve $a <_2 y$'den $x < y$ gerekir. Bu yüzden bu ikilileri ekleriz, başka hiçbir şey eklemeyiz.

::: example ex:frai-partial-orders (Sonlu kısmi sıralamalar)
$\mathfrak{A} \subseteq \mathfrak{B}_1$ ve $\mathfrak{A} \subseteq \mathfrak{B}_2$, $B_1 \cap B_2 = A$ olan sonlu kısmi sıralamalar olsun. $C = B_1 \cup B_2$ üzerinde $\leq$, $\leq_1$ ile $\leq_2$'nin birleşiminin geçişken kapanışı olsun. Bu bağıntı yansımalı ve geçişkendir.

*Kısa zincirler yeter.* Her adımı $\leq_1$'in ya da $\leq_2$'nin bir adımı olan bir $x = c_0, c_1, \dots, c_m = y$ zinciri alın. Aynı sıralamadaki komşu iki adım tek bir adımda birleşir. $B_1$ içindeki bir adım $B_2$ içindeki bir adımla karşılaştığında ortak eleman $B_1 \cap B_2 = A$ içindedir. Bir $a \leq_2 a'$ adımının iki ucu da $A$ içindeyse $a \leq_1 a'$ olur, çünkü iki sıralama da $\mathfrak{A}$'nın sıralamasıyla uyuşur. Demek ki $x \leq_i y$ ya da $a \in A$ ve $i \neq j$ ile $x \leq_i a \leq_j y$ oluncaya kadar birleştirebiliriz.

*Parçalarda yeni bir şey yoktur.* $x, y \in B_1$ ve $x \leq y$ olsun. $x \leq_2 y$ ise $x, y \in A$ ve $x \leq_1 y$ olur. $x \leq_1 a \leq_2 y$ ise $y \in B_1 \cap B_2 = A$, dolayısıyla $a \leq_1 y$ ve $x \leq_1 y$ olur. $x \leq_2 a \leq_1 y$ ise $x \in A$, dolayısıyla $x \leq_1 a$ ve yine $x \leq_1 y$ olur. Aynısı $B_2$ için de geçerlidir.

*Ters simetri.* $x \leq y \leq x$ olsun. $x$ ve $y$ aynı parçadaysa son adım gereğince $x = y$ olur. Değilse $x \in B_1 \setminus A$ ve $y \in B_2 \setminus A$ olsun. O zaman $a, a' \in A$ ile $x \leq_1 a \leq_2 y$ ve $y \leq_2 a' \leq_1 x$ olur. $a \leq_2 y \leq_2 a'$'den $a \leq_1 a'$ elde ederiz, dolayısıyla $x \leq_1 a \leq_1 a' \leq_1 x$ ve $x = a \in A$ olur; bu bir çelişkidir.

Demek ki $(C, \leq)$ bir kısmi sıralamadır ve iki parçayı da alt yapı olarak içerir. $A$'nın yerine hiçbir şey koymazsak ortak gömmeyi elde ederiz. Sonlu kısmi sıralamalar bir Fraïssé sınıfı oluşturur.
:::

## Boole cebirleri

$0$, $1$, $\wedge$, $\vee$ ve $'$ sembollerini içeren dili kullanırız. F2'nin Boole cebirlerinde $0 \neq 1$'dir (@def:bool-algebra), dolayısıyla tek elemanlı cebir dışarıda kalır. Bir Boole cebirinin bir alt cebiri aynı denklemleri sağlar ve yine $0 \neq 1$ olan bir cebirdir.

$n$ eleman tarafından üretilen bir alt cebir sonludur. Elemanları, üreteçlerin ve onların tümleyenlerinin kesişimlerinin birleşimleridir ve böyle her kesişimi, her üreteç için bir işaret seçimi belirler. Bu biçimde en çok $2^n$ kesişim ve dolayısıyla en çok $2^{2^n}$ birleşim vardır. @thm:bool-finite-representation gereğince her sonlu Boole cebiri, $X$ atomlarının boş olmayan kümesi olmak üzere, $X$'in bütün alt kümelerinin $\mathcal{P}(X)$ cebirine izomorftur.

Bu cebirlerin gömmeleri öbür yöndeki örten dönüşümlerdir. Örten bir $s \colon X \to Y$ dönüşümü, $\mathcal{P}(Y)$'nin $\mathcal{P}(X)$ içine $S \mapsto s^{-1}(S)$ gömmesini verir; bu gömme, $s$ örten olduğu için birebirdir. Tersine, $e \colon \mathcal{P}(Y) \to \mathcal{P}(X)$ bir gömme olsun. $y \in Y$ için $e(\{y\})$ kümeleri boş değildir, ikişer ikişer ayrıktır ve birleşimleri $e(Y) = X$'tir. $s(x)$, $x \in e(\{y\})$ olan $y$ olsun. O zaman $s$ örtendir ve $e$ sonlu birleşimleri koruduğundan $e(S) = s^{-1}(S)$ olur. @fig:frai-boolean bu gömmelerden ikisini gösterir.

::: example ex:frai-boolean (Sonlu Boole cebirleri)
Sonlu Boole cebirleri bir Fraïssé sınıfı oluşturur. Kalıtsallık özelliği yukarıdaki açıklamalar gereğince geçerlidir. Amalgamlama için, $s_1 \colon X_1 \to Z$ ve $s_2 \colon X_2 \to Z$ örten dönüşümlerinin verdiği $\mathcal{P}(Z) \to \mathcal{P}(X_1)$ ve $\mathcal{P}(Z) \to \mathcal{P}(X_2)$ gömmelerini alın. $X$, $s_1(x_1) = s_2(x_2)$ olan $(x_1, x_2)$ ikililerinin kümesi, $p_1$ ve $p_2$ de iki izdüşüm olsun. Her $p_i$ örtendir: $x_1 \in X_1$ için $s_2(x_2) = s_1(x_1)$ olan bir $x_2$ seçin. $s_1 \circ p_1 = s_2 \circ p_2$'den $p_1^{-1} \circ s_1^{-1} = p_2^{-1} \circ s_2^{-1}$ elde ederiz, dolayısıyla $\mathcal{P}(X)$ bir amalgamdır. Ortak gömme, her cebirin içinde bulunan $\{0, 1\}$ alt cebiri üzerinde amalgamlamadır.
:::

::: figure fig:frai-boolean {fig=f8-frai-boolean width=0.8}
$2$, $4$ ve $8$ elemanlı Boole cebirleri, $1$, $2$ ve $3$ noktalı kümelerin alt kümeleri olarak; her biri bir sonrakinin içindedir. Her gömme bir atomu ikiye böler ve atomların örten dönüşümü cebirlerin altına çizilmiştir. Resim, $4$ elemanlı cebirin $8$ elemanlı cebir içine öbür gömmelerini göstermez.
:::

Hiç atomu olmayan bir Boole cebiri *atomsuz*dur. $\mathfrak{B}$ limit olsun. $a \in B$ bir atom olsaydı, $\mathfrak{B}$ sonsuz olduğundan $a \neq 1$ olurdu. $\{0, a, a', 1\}$ cebiri $a \mapsto \{1, 2\}$ ile $\mathcal{P}(\{1, 2, 3\})$ içine gömülür ve genişletme özelliği $a$'yı, $0$'dan farklı iki ayrık elemanın birleşimi olarak yazar. Demek ki $\mathfrak{B}$ atomsuzdur.

Tersine, $\mathfrak{M}$ sayılabilir atomsuz bir Boole cebiri olsun. $s \colon X \to Z$ örten dönüşümüyle sonlu $\mathcal{P}(Z) \subseteq \mathcal{P}(X)$ cebirlerini ve $\mathcal{P}(Z)$'nin $\mathfrak{M}$ içine bir $f$ gömmesini alın. Her $f(\{z\})$, $0$'dan farklıdır. $\mathfrak{M}$'nin atomu olmadığından $f(\{z\})$'yi, her $x \in s^{-1}(z)$ için bir tane olmak üzere, $0$'dan farklı ve birleşimi $f(\{z\})$ olan $\lvert s^{-1}(z) \rvert$ tane ayrık elemana ayırabiliriz; bunlara $c_x$ deyin. $S \mapsto \bigvee_{x \in S} c_x$ dönüşümü $0$'ı, $1$'i, birleşimleri ve kesişimleri korur; $c_x$'ler ayrık ve birleşimleri $1$ olduğundan tümleyenleri de korur. $c_x$'ler $0$'dan farklı olduğundan birebirdir ve $f$'yi genişletir. Demek ki $\mathfrak{M}$ genişletme özelliğini taşır ve $\{0, 1\} \subseteq \mathcal{P}(X)$ ile yaşı bütün sonlu cebirleri içerir. @lem:frai-extension-homogeneous lemmasının 3. maddesi gereğince herhangi iki sayılabilir atomsuz Boole cebiri izomorftur ve limit bunlardan biridir.

## Vektör uzayları ve ormanlar

::: example ex:frai-vector-spaces (Sonlu bir cisim üzerinde vektör uzayları)
$+$, $0$ ve $\mathbb{F}_q$'nun her elemanı için tekli bir fonksiyon içeren dili kullanın. Bir vektör uzayının alt yapıları alt uzaylarıdır ve sonlu üreteçli olanlar sonlu boyutlu olanlardır. $\{\mathbf{0}\}$ uzayı da içinde olmak üzere, sonlu boyutlu uzayların kalıtsallık özelliği vardır. $\mathfrak{A} \subseteq \mathfrak{B}_1, \mathfrak{B}_2$ ise $B_i = A \oplus W_i$ yazın; o zaman $A \oplus W_1 \oplus W_2$ bir amalgamdır ve ortak gömme, $\{\mathbf{0}\}$ uzayı üzerinde amalgamlamadır. Limit sayılabilirdir ve her sonlu boyuttan uzaylar içerir, dolayısıyla boyutu $\aleph_0$'dır.
:::

Döngüsü olmayan bir çizgeye *orman* denir. Sonlu ormanların kalıtsallık özelliği vardır ve ayrık birleşim ortak gömmeyi verir.

::: proposition prop:frai-forests (Ormanlar amalgamlanmaz)
Alt yapıları üretilmiş alt çizgeler olan sonlu ormanlar sınıfının amalgamlama özelliği yoktur.
:::

::: proof
$\mathfrak{A}$'nın $a$ ve $b$ olmak üzere iki köşesi olsun ve hiç ayrıtı olmasın. @fig:frai-forest içindeki gibi, $\mathfrak{B}_1$, $a x b$ yolu; $\mathfrak{B}_2$ de $a y w b$ yolu olsun. $g_1$ ve $g_2$'nin bunları bir $\mathfrak{C}$ çizgesi içine gömdüğünü ve $A$ üzerinde uyuştuğunu varsayalım. Görüntüler için de $a$ ve $b$ yazarız. $g_1(x)$ köşesi $b$'ye bağlıdır. $\mathfrak{B}_2$ içinde $y$ köşesi $b$'ye bağlı değildir ve gömmeler ayrıt olmayan çiftleri korur, dolayısıyla $g_2(y)$, $b$'ye bağlı değildir. Demek ki $g_1(x) \neq g_2(y)$ ve aynı biçimde $g_1(x) \neq g_2(w)$ olur. O hâlde $a$, $g_1(x)$, $b$, $g_2(w)$, $g_2(y)$ beş farklı köşedir; her biri bir sonrakine, sonuncusu da birinciye bağlıdır. Bu, uzunluğu $5$ olan bir döngüdür ve $\mathfrak{C}$ bir orman değildir.
:::

::: figure fig:frai-forest {fig=f8-frai-forest width=0.85}
Ortak $\{a, b\}$ parçası üzerindeki iki orman: $a$'dan $b$'ye, uzunluğu $2$ olan bir yol ve uzunluğu $3$ olan bir yol. $\{a, b\}$ üzerinde ikisini de içeren her çizge, sağda kesikli ayrıtlarla çizilen, uzunluğu $5$ olan bir döngü içerir. Resim, köşeleri özdeşleştirme denemelerini göstermez; ispat bunları dışlar.
:::

::: check chk:frai-examples

1. Serbest amalgam sonlu kısmi sıralamalar için neden işlemez?
2. $\{0, 1\}$'in $\mathcal{P}(X)$ içine gömmesine atomların hangi örten dönüşümü karşılık gelir?
3. $n = 2$ için @prop:frai-henson önermesindeki sınıfın limiti nedir?

:::
