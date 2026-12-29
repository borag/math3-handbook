---
title: "Çözümler"
source: content/F8-model-theory/09-fraisse-limits/solutions.md
source_hash: "0fbd6aaf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:frai-opening
1. $1$ ve $2$ köşeleri. İkili yazılışta $6 = 110$'dur, dolayısıyla $6$'dan küçük komşular $1$ ve $2$'dir. $7 = 111$ sayısının $2^6$ yerindeki basamağı $0$'dır, dolayısıyla $7$ bir komşu değildir.
2. $n$ köşe verilsin; hepsini $U$'ya koyun ve $V$ boş olsun. Bir tanık bunların her birine bağlıdır ve bunlardan biri değildir. Demek ki her sonlu kümenin dışında bir köşe vardır.
3. $U$ ve $V$'nin bir seçimi için oran $(1 - 2^{-1})^{11 - 1} = 2^{-10} = 1/1024$'tür.
:::

::: answer chk:frai-age
1. En çok iki sınıfı olan bir denklik bağıntısıyla verilen sonlu kümeler. İki sınıf da sonsuz olduğundan böyle her yapı gömülür ve bir alt yapı en çok bu iki sınıfla kesişir.
2. Hayır. İki köşeli ve bir ayrıtlı çizgenin derecesi $0$ olan köşesi yoktur, ama tek köşeli alt yapısının vardır.
3. $1$'i içeren bir alt grup, her $n \geq 0$ için $1 + 1 + \dots + 1 = n$'yi ve $-n$'yi içerir. Demek ki $\mathbb{Z}$'dir.
:::

::: answer chk:frai-theorem
1. Hayır. $1 \mapsto 0$ dönüşümü tek elemanlı alt yapılar arasında bir izomorfizmadır. $g(1) = 0$ olan bir $g$ otomorfizması $0 < 1$'i bir $g(0) < 0$ elemanına götürürdü ve böyle bir eleman yoktur.
2. $n + k \geq 1$ ise $(n + k + 1)/2 \geq 1$, dolayısıyla $\pi(n, k) \geq n + k \geq n$ olur. $n = k = 0$ ise $\pi(0, 0) = 0$'dır.
3. İspattaki dönüşümlerin tanım kümeleri alt yapılardır. Dilin sabitleri varsa boş küme bir alt yapı değildir ve en küçük alt yapı sabitler tarafından üretilir. 2. madde $\langle n_0 \rangle$'ın bir gömmesini verir ve bu her dilde işler.
:::

::: answer chk:frai-examples
1. $\mathfrak{B}_1$ içinde $b_1 < a$ ve $\mathfrak{B}_2$ içinde $a < b_2$ olsun. Bir kısmi sıralamada geçişkenlik $b_1 < b_2$ olmasını zorlar. Serbest amalgam $b_1$ ile $b_2$'yi bağıntısız bırakır, dolayısıyla bir kısmi sıralama değildir.
2. $X$'ten tek noktalı bir kümeye giden tek dönüşüm. $X$ boş olmadığından örtendir.
3. $2$ köşeli tam parçası olmayan çizgeler ayrıtsız çizgelerdir. Limit, ayrıtsız, sayılabilir sonsuz bir kümedir.
:::

::: answer chk:frai-theory
1. Tek elemanlı bir $\mathfrak{A}$ yapısı ve onu içeren iki elemanlı iki $\mathfrak{B}$ yapısı vardır: yeni eleman onun üstünde ya da altındadır. Her doğrusal sıralamada geçerli olan literaller farkıyla, aksiyomlar $\forall x_1 \, \exists y \, (x_1 < y)$ ve $\forall x_1 \, \exists y \, (y < x_1)$'dir.
2. Üç: $x_1 < x_2$, $x_1 = x_2$ ve $x_2 < x_1$.
3. Sonlu $A_0$, $\{b\}$ ve $A_0 \cup \{b\}$ kümelerinin alt yapılar olduğunu, dolayısıyla $\mathfrak{N}_1$'in yaşında olduklarını kullanır. Fonksiyon sembolleri olsaydı bunların fonksiyonlar altında kapalı olması gerekirdi.
:::

::: answer chk:frai-random-graph
1. Burada $m = 3$ ve $z = 2^3 + 2^2 = 12$'dir.
2. Hayır. $V = \{v\}$ için tanık, $v$'ye bağlı olmayan bir köşe olmalıdır, oysa öbür her köşe $v$'ye bağlıdır.
3. Tek sayılar $\mathfrak{R}$'nin bir kopyasını oluşturur. Tek sayılardan oluşan ayrık ve sonlu $U, V$ kümeleri için, $m \geq 1$ bunların bütün elemanlarından büyük ve $z = 1 + 2^m + \sum_{u \in U} 2^u$ olsun. $0 \notin U$ olduğundan $z$'nin ikili basamakları tam olarak $2^0$, $2^m$ ve $u \in U$ için $2^u$ yerlerinde $1$'dir. Demek ki $z$ tek sayıdır, $U \cup V$'nin dışındadır, her $u \in U$'ya bağlıdır ve hiçbir $v \in V$'ye bağlı değildir. Çift sayılar bir kopya oluşturmaz. $0$ köşesi, ancak ve ancak $j$ tek sayı ise $j$'ye bağlıdır, dolayısıyla $0$'ın çift sayılar arasında komşusu yoktur ve $U = \{0\}$ ve boş $V$ için genişletme aksiyomu orada geçerli değildir.
:::

::: answer chk:frai-zero-one
1. $1/8$. $\{1, 2, 3\}$ üzerindeki $8$ çizgeden yalnızca tam olanında bir üçgen vardır.
2. $1$'e. Cümle $\mathfrak{R}$ içinde doğrudur: $k = 0$ ve $l = 1, 2, 3, 4$ için genişletme aksiyomları, art arda, herhangi ikisi arasında ayrıt olmayan beş köşe verir.
3. Evet. Ayrıtsız sonlu çizgelerin limitidir. @thm:frai-theory gereğince teorisi bu sınıf için $T_{\mathcal{K}}$'dir. Onda doğru olan bir cümle $T_{\mathcal{K}}$'nin sonlu sayıda aksiyomundan çıkar ve ayrıtsız, büyük bir sonlu çizge bunları sağlar.
:::

::: answer chk:frai-automorphisms
1. @prop:frai-orbits gereğince üç: $x_1 < x_2$ olan, $x_1 = x_2$ olan ve $x_2 < x_1$ olan ikililer.
2. $[0, 1]$ üzerinde dönüşüm $x \mapsto 3x$'tir, dolayısıyla $g(1/2) = 3/2$ olur. $1$'in üstünde $x \mapsto x + 2$'dir, dolayısıyla $g(2) = 4$ olur.
3. Evet: $m = 2$ ve $r = 3$ ile $m K_r$'dir. Üç köşeli yol değildir: bir uçtan ortadaki köşeye giden dönüşüm tek köşeli alt yapılar arasında bir izomorfizmadır, bir otomorfizma ise komşu sayısını korur.
:::

::: answer chk:frai-computing
1. İkili yazılışta $40 = 101000$'dır. $2^3$ ve $2^5$ yerlerindeki basamaklar $1$, $2^0$ ve $2^1$ yerlerindekiler $0$'dır. Demek ki $40$, $3$'e ve $5$'e bağlıdır, $0$'a ve $1$'e bağlı değildir ve $40 \notin \{0, 1, 3, 5\}$'tir.
2. O zaman $U \cup V$ bütün $13$ köşeyi içerir ve tanık olacak köşe kalmaz.
3. Kareler $1, 4, 9, 16 = 3, 25 = 12, 36 = 10$'dur, yani $1, 3, 4, 9, 10, 12$'dir.
:::

## Alıştırmalar

::: solution exr:frai-integers
$(\mathbb{Z}, <)$'nin bir alt yapısı, $\mathbb{Z}$'nin sıralamasıyla bir kümedir, dolayısıyla bir doğrusal sıralamadır. $n$ elemanlı her sonlu doğrusal sıralama $\{1, \dots, n\} \subseteq \mathbb{Z}$'ye izomorftur. Demek ki yaş, bütün sonlu doğrusal sıralamaların sınıfıdır.

Limit değildir. @ex:frai-orders gereğince bu sınıfın limiti $(\mathbb{Q}, <)$'dur ve genişletme özelliği $\mathbb{Z}$ içinde geçerli değildir. $\mathfrak{A} = \{a < c\}$, $\mathfrak{B} = \{a < b < c\}$, $f(a) = 0$ ve $f(c) = 1$ olsun. Bir genişletme $b$'yi, kesin olarak $0$ ile $1$ arasında olan bir tam sayıya gönderirdi.
:::

::: solution exr:frai-neighbors
$i < 5$ için $i$ köşesi, $5 = 101$'in $2^i$ yerindeki basamağı $1$ olduğunda, yani $i = 0$ ve $i = 2$ için $5$'e bağlıdır. $j > 5$ için $j$ köşesi, $j$'nin $2^5 = 32$ yerindeki basamağı $1$ olduğunda $5$'e bağlıdır. Bu basamak, $\lfloor j/32 \rfloor$'nin $2$ modülünde kalanıdır. Demek ki $5$'in komşuları $0$, $2$ ve $t \geq 0$ ve $32 \leq s \leq 63$ olmak üzere $j = 64 t + s$ sayılarıdır: bunlar $32, \dots, 63$, sonra $96, \dots, 127$'dir ve böyle sürer.
:::

::: solution exr:frai-four-vertices
$G$, $4$ köşeli ve ultrahomojen olsun. İki $u$ ve $w$ köşesi için $u \mapsto w$ dönüşümü tek köşeli alt yapılar arasında bir izomorfizmadır. Bir otomorfizmaya genişler ve bu otomorfizma $u$'nun komşularını $w$'ninkilerin üzerine gönderir. Demek ki bütün köşelerin komşu sayısı aynı $d$'dir. $d = 0$ ve $d = 3$ için ayrıtsız çizgeyi ve tam çizgeyi elde ederiz. $d = 1$ için ayrıtlar her köşeyi bir kez örter, dolayısıyla $G$ iki ayrık ayrıttır. $d = 2$ için tümleyende $d = 1$'dir, dolayısıyla tümleyen iki ayrık ayrıttır ve $G$ onun tümleyeni olan $C_4$'tür: $ab$ ve $cd$ ayrıtlarının tümleyeni $a, c, b, d$ döngüsüdür.

Tersine, bu çizgeler ultrahomojendir. Ayrıtsız çizgede ve tam çizgede alt kümeler arasındaki her birebir dönüşüm bir izomorfizmadır ve köşe kümesinin birebir örten bir dönüşümüne genişler; bu da bir otomorfizmadır. İki ayrık ayrıt $2 K_2$'yi oluşturur ve bu, Kısım 9.8 gereğince ultrahomojendir. Ultrahomojen bir çizgenin tümleyeni ultrahomojendir ve bu $C_4$'ü verir.

$a, b, c, d$ yolu ultrahomojen değildir. $a$ köşesinin bir, $b$'nin iki komşusu vardır, dolayısıyla $a \mapsto b$ dönüşümü genişlemez.
:::

::: solution exr:frai-sets
Bir $\mathcal{L}$-yapısı bir kümedir ve bir gömme birebir bir dönüşümdür. Sonlu bir kümenin bir alt kümesi sonludur, dolayısıyla kalıtsallık özelliği geçerlidir. Her büyüklük için bir izomorfizma tipi vardır, dolayısıyla sayılabilir sayıda tip vardır. Amalgamlama için, yeniden adlandırdıktan sonra, $B_1 \cap B_2 = A$ olmak üzere $\mathfrak{A} \subseteq \mathfrak{B}_1, \mathfrak{B}_2$ olsun. O zaman $B_1 \cup B_2$ ikisini de içeren sonlu bir kümedir. $A$ boş alınırsa bu, ortak gömme özelliğini de verir.

Limit, yaşı her sonlu büyüklükte kümeler içeren sayılabilir bir kümedir, dolayısıyla sayılabilir sonsuzdur. Gerçekten de sayılabilir sonsuz bir küme genişletme özelliğini taşır: sonlu bir $A$ kümesinden birebir bir dönüşüm, herhangi bir sonlu $B \supseteq A$'ya genişler, çünkü sonsuz sayıda nokta görüntüde değildir.
:::

::: solution exr:frai-equivalence
Üzerinde bir denklik bağıntısı olan bir kümenin bir alt yapısının bağıntısı kısıtlanmış bağıntıdır ve bu yine bir denklik bağıntısıdır, dolayısıyla kalıtsallık özelliği geçerlidir. Her $n$ için $\{1, \dots, n\}$ üzerinde sonlu sayıda yapı vardır, dolayısıyla sayılabilir sayıda izomorfizma tipi vardır.

Amalgamlama için, $B_1 \cap B_2 = A$ olmak üzere $\mathfrak{A} \subseteq \mathfrak{B}_1$ ve $\mathfrak{A} \subseteq \mathfrak{B}_2$ olsun. $Q_i$, $\mathfrak{B}_i$'nin sınıflarının kümesi olsun. $\mathfrak{A}$'nın bağıntısı kısıtlama olduğundan, $\mathfrak{A}$'nın farklı iki sınıfı $\mathfrak{B}_i$'nin farklı sınıflarının içindedir. Demek ki $\mathfrak{A}$'nın sınıfları, $Q_1$ içine ve $Q_2$ içine birebir gönderilen bir $Q_A$ kümesi oluşturur. $Q_1$ ile $Q_2$'yi $Q_A$ boyunca bir $Q$ kümesine yapıştırın; öyle ki $Q_1, Q_2 \subseteq Q$ ve $Q_1 \cap Q_2 = Q_A$ olsun. $q(b)$, $b \in B_1$ için $b$'nin $Q_1$ içindeki, $b \in B_2$ için $Q_2$ içindeki sınıfı olsun; $b \in A$ için ikisi de $b$'nin $Q_A$ içindeki sınıfını verir. $C = B_1 \cup B_2$ üzerinde, $q(x) = q(y)$ ise $x \sim y$ olsun. Bu bir denklik bağıntısıdır ve $Q_i \subseteq Q$ olduğundan $B_i$ üzerinde $\mathfrak{B}_i$'nin bağıntısıyla uyuşur. $A$'nın boş olduğu durum ortak gömme özelliğini verir.

Limit, her biri sonsuz olan sonsuz sayıda sınıflı bir denklik bağıntısı taşıyan sayılabilir bir kümedir. $a_1, \dots, a_n$ limitin elemanları, $\mathfrak{A}$ da bunların üzerindeki alt yapı olsun. $\mathfrak{A}$ ve $a_1$'in sınıfında yeni bir eleman eklenmiş $\mathfrak{A}$ için genişletme özelliği, o sınıfta yeni bir eleman verir. Aynısı, yeni bir sınıfta yeni bir eleman için, yeni bir sınıf verir. Demek ki her sınıf sonsuzdur ve sonsuz sayıda sınıf vardır.

Tersine, $\mathfrak{E}$ böyle bir yapı olsun. $\mathfrak{A} \subseteq \mathfrak{B}$ sonlu ve $f \colon \mathfrak{A} \to \mathfrak{E}$ bir gömme olsun. $B \setminus A$'nın elemanlarını her seferinde bir tane olmak üzere ekleyin ve $D$ o andaki tanım kümesi olsun. Yeni $b$ elemanı bir $d \in D$'nin sınıfındaysa onu $f(d)$'nin sınıfının $f(D)$ dışındaki bir elemanına gönderin; sınıf sonsuz olduğundan böyle bir eleman vardır. Değilse $b$'yi, $f(D)$ ile kesişmeyen bir sınıfın bir elemanına gönderin. Demek ki $\mathfrak{E}$ genişletme özelliğini taşır. Yaşı $\mathcal{K}$'dir: boş olmayan bir $\mathfrak{B} \in \mathcal{K}$ için $B$'nin bir elemanını $E$'nin herhangi bir elemanına gönderin ve genişletin. @lem:frai-extension-homogeneous lemmasının 3. maddesi gereğince $\mathfrak{E}$ limite izomorftur.
:::

::: solution exr:frai-complement
$\overline{\mathfrak{R}}$ tümleyen olsun. $U$ ve $V$ ayrık ve sonlu köşe kümeleri olsun. $\mathfrak{R}$'nin $V$ ve $U$ için genişletme özelliği gereğince, $\mathfrak{R}$ içinde $V$'nin her köşesine bağlı olan ve $U$'nun hiçbir köşesine bağlı olmayan bir $z \notin U \cup V$ vardır. $\overline{\mathfrak{R}}$ içinde $z$ köşesi $U$'nun her köşesine bağlıdır ve $V$'nin hiçbir köşesine bağlı değildir. Demek ki $\overline{\mathfrak{R}}$ genişletme özelliğini taşıyan sayılabilir bir çizgedir ve @thm:frai-random-graph gereğince $\mathfrak{R}$'ye izomorftur.
:::

::: solution exr:frai-change
$W$ kaldırılan köşelerin sonlu kümesi, $P$ değiştirilen çiftlerin sonlu kümesi, $G$ de sonuç olsun. $F$, $W$ ile $P$'deki çiftlerin köşelerinin birleşimi olsun; sonludur. $U$ ve $V$, $G$'nin köşelerinin ayrık ve sonlu kümeleri olsun. $\mathfrak{R}$ içinde, ayrık olan $U$ ve $V \cup (F \setminus U)$ kümeleri için genişletme aksiyomunu kullanın. Bu, $U$'nun her köşesine bağlı olan ve $V$'nin hiçbir köşesine bağlı olmayan bir $z \notin U \cup V \cup F$ köşesi verir. $z \notin W$ olduğundan $z$, $G$'nin bir köşesidir. $z$, $P$'nin hiçbir çiftinde olmadığından, $G$ içindeki ayrıtları $\mathfrak{R}$ içindeki ayrıtlarıdır. Demek ki $z$, $G$ içinde bir tanıktır. $G$ çizgesi sayılabilirdir ve genişletme özelliğini taşır, dolayısıyla $G \cong \mathfrak{R}$ olur.
:::

::: solution exr:frai-tournaments
Bir turnuvanın bir alt yapısı bir turnuvadır, dolayısıyla kalıtsallık özelliği geçerlidir. Dil sonludur, dolayısıyla sayılabilir sayıda izomorfizma tipi vardır.

Amalgamlama için, $B_1 \cap B_2 = A$ olmak üzere $\mathfrak{A} \subseteq \mathfrak{B}_1, \mathfrak{B}_2$ olsun. $C = B_1 \cup B_2$ üzerinde $\mathfrak{B}_1$'in ve $\mathfrak{B}_2$'nin yaylarını koruyun; bunlar $A$ üzerinde uyuşur. $b_1 \in B_1 \setminus A$ ve $b_2 \in B_2 \setminus A$ için $b_1 \to b_2$ koyun. $C$'nin farklı elemanlarından oluşan her çift ya $B_1$ içindedir ya $B_2$ içindedir ya da böyle bir $\{b_1, b_2\}$ çiftidir ve tam olarak bir yay alır. Demek ki $C$ bir turnuvadır ve $\mathfrak{B}_1$ ile $\mathfrak{B}_2$ onun alt yapılarıdır. $A$ boş alınırsa bu, ortak gömme özelliğini verir.

Serbest amalgam $b_1$ ile $b_2$ arasında yay vermez. Bir turnuvada farklı herhangi iki eleman arasında bir yay vardır, dolayısıyla $B_1 \setminus A$ ve $B_2 \setminus A$'nın ikisi de boş olmadığında serbest amalgam bir turnuva değildir.
:::

::: solution exr:frai-posets
$\mathfrak{Q}$ sayılabilir bir kısmi sıralama olsun. $\mathfrak{Q}$'nun her sonlu üreteçli alt yapısı sonlu bir kısmi sıralamadır, dolayısıyla $\operatorname{Age}(\mathfrak{Q})$, sonlu kısmi sıralamaların $\mathcal{K}$ sınıfının içindedir. $\mathfrak{P}$ limiti $\mathcal{K}$ için genişletme özelliğini taşır. @lem:frai-extension-homogeneous lemmasının 2. maddesi gereğince $\mathfrak{Q}$, $\mathfrak{P}$ içine gömülür. Kısmi sıralamaların bir gömmesi, bir alt yapı olan görüntüsü üzerine bir izomorfizmadır.
:::

::: solution exr:frai-degree
$\mathfrak{A}$ tek bir $a$ köşesi olsun. $\mathfrak{B}_1$ bir $a, b, c$ üçgeni, $\mathfrak{B}_2$ de $d$ ile $e$'nin bağlı olmadığı $d, a, e$ yolu olsun. İkisinde de her köşenin en çok $2$ komşusu vardır. $\mathfrak{C}$'nin sınıfta olduğunu ve $g_1 \colon \mathfrak{B}_1 \to \mathfrak{C}$ ile $g_2 \colon \mathfrak{B}_2 \to \mathfrak{C}$'nin $a$ üzerinde uyuşan gömmeler olduğunu varsayalım. $g_1(a) = g_2(a)$ köşesinin en çok iki komşusu vardır. Hem $g_1(b), g_1(c)$ hem de $g_2(d), g_2(e)$ onun farklı iki komşusudur, dolayısıyla $\{g_1(b), g_1(c)\} = \{g_2(d), g_2(e)\}$ olur. $g_1$ gömmesi $bc$ ayrıtını korur, dolayısıyla bu iki köşe bağlıdır. $g_2$ gömmesi, ayrıt olmayan $de$ çiftini korur, dolayısıyla bağlı değildirler. Bu bir çelişkidir.
:::

::: solution exr:frai-not-pseudofinite
$<$ bağıntısının bir doğrusal sıralama olduğunu ve her elemandan büyük bir eleman bulunduğunu söyleyen cümle $\mathbb{Q}$ içinde doğrudur. Yapılar boş olmadığından sonlu bir doğrusal sıralamanın en büyük elemanı vardır. Demek ki bu cümlenin sonlu modeli yoktur ve $(\mathbb{Q}, <)$ sözde sonlu değildir.

$\sigma$; Boole cebirlerinin aksiyomlarının, $0 \neq 1$'in ve her $x \neq 0$'ın altında, $0 \neq y \neq x$ ve $y \leq x$ olan bir $y$ bulunduğunu söyleyen cümlenin tümel evetlemesi olsun. Atomsuz cebirde doğrudur. $0 \neq 1$ olan sonlu bir Boole cebirinin bir atomu vardır: $0$'dan farklı elemanlar arasında, altında $0$'dan farklı en az sayıda eleman olanı seçin. Demek ki $\sigma$'nın sonlu modeli yoktur.
:::

::: solution exr:frai-diameter
Mantık kullanmadan. $n \geq 2$ olsun. Farklı herhangi iki köşenin ortak bir komşusu varsa çizge bağlantılıdır ve çapı en çok $2$'dir. Bu özelliği taşımayan bir çizge, $k = 2$ ve $l = 0$ için genişletme aksiyomunu sağlamaz. $m = 2$ ile @lem:frai-count gereğince bu çizgelerin oranı en çok $f(n, 2)$'dir ve bu $0$'a yakınsar.

Mantıkla. $\sigma$, $\forall x \, \forall y \, (x \neq y \to \exists z \, (E(x, z) \wedge E(z, y)))$ olsun. $k = 2$ ve $l = 0$ için genişletme aksiyomu gereğince $\mathfrak{R}$ içinde doğrudur. @thm:frai-zero-one gereğince $\mu_n(\sigma) \to 1$ olur. $\sigma$'yı sağlayan her sonlu çizge bağlantılıdır ve çapı en çok $2$'dir.
:::

::: solution exr:frai-names
Bir yapı, $a = 1$ ve $b = 2$ ile $\{1, \dots, n\}$ üzerinde bir çizgedir. $E(a, b)$ cümlesi, $\{1, 2\}$ bir ayrıt olduğunda geçerlidir ve her $n \geq 2$ için çizgelerin tam olarak yarısı böyledir. $\{1, 2\}$ çiftini değiştirmek, bu ayrıtı olan çizgelerle olmayanların yerlerini değiştirir. Demek ki oran her $n \geq 2$ için $1/2$'dir.

Başarısız olan adım tamlıktır. Çizge aksiyomları ve genişletme aksiyomları $a$ ve $b$ hakkında hiçbir şey söylemez. Adları bağlı iki köşeye verilmiş rastgele çizge ile adları bağlı olmayan iki köşeye verilmiş rastgele çizgenin ikisi de modeldir. Demek ki bu aksiyomlardan ne $E(a, b)$ ne de $\neg E(a, b)$ çıkar ve kompaktlık bunların hiçbiri için sonlu bir aksiyom kümesi vermez.
:::

::: solution exr:frai-aut-rationals
*Madde 1.* $g \in L$, $x < c$ için $g(x) = x$ olacak biçimde olsun. O zaman $x < c$ için $g^{-1}(x) = x$ de olur ve $g' \in L$, $c'$'nün altında birim dönüşümse $g g'$, $\min(c, c')$'nün altında birim dönüşümdür. Demek ki $L$ bir alt gruptur. $h \in G$ ve $x < h(c)$ için $h^{-1}(x) < c$, dolayısıyla $h g h^{-1}(x) = h(h^{-1}(x)) = x$ olur. $h(c)$ rasyonel olduğundan $h g h^{-1} \in L$'dir ve $L$ normaldir. Aynı akıl yürütme $R$ için işler ve $B = L \cap R$, normal alt grupların kesişimi olarak normaldir.

Şimdi @prop:frai-extend-automorphism önermesini kullanırız. $a = (0, 1, 2)$ ve $b = (0, 1/2, 2)$ için, $x \leq 0$ ve $x \geq 2$ için $g_B(x) = x$ ve $g_B(1) = 1/2$ olan $g_B$'yi verir. Demek ki $g_B \in B$ ve $B \neq \{1\}$ olur. $a = (0, 1)$ ve $b = (0, 2)$ için, $x \leq 0$ için $g_L(x) = x$ ve $x \geq 1$ için $g_L(x) = x + 1$ olan $g_L$'yi verir, dolayısıyla $g_L \in L \setminus R$ olur. $a = (0, 1)$ ve $b = (-1, 1)$ için $g_R \in R \setminus L$ olan bir $g_R$ verir. $x \mapsto x + 1$ ötelemesi ne $L$ ne de $R$ içindedir. Demek ki $B \subsetneq L$, $B \subsetneq R$, $L \neq R$ ve $L, R \neq G$ olur.

*Madde 2.* $g \in G$ olsun ve rasyonel bir $d > \max(0, g(0))$ seçin. $r$'yi $x \leq 0$ için $r(x) = g(x)$, $0 \leq x \leq d$ için $r(x) = g(0) + (d - g(0)) x / d$ ve $x \geq d$ için $r(x) = x$ ile tanımlayın. $g$ artan, birebir örten bir dönüşüm olduğundan birinci parça $(-\infty, 0] \cap \mathbb{Q}$'yu $(-\infty, g(0)] \cap \mathbb{Q}$ üzerine götürür. @prop:frai-extend-automorphism ispatındaki gibi, ikinci parça $[0, d] \cap \mathbb{Q}$'yu $[g(0), d] \cap \mathbb{Q}$ üzerine götürür; üçüncü parça $[d, \infty) \cap \mathbb{Q}$ üzerinde birim dönüşümdür. Demek ki $r \in G$ ve $r \in R$ olur. $l = g r^{-1}$ olsun. $y \leq g(0)$ için $r^{-1}(y) = g^{-1}(y)$, dolayısıyla $l(y) = y$ olur. O hâlde $l \in L$ ve $g = l r$ olur.
:::

::: solution exr:frai-metric
Sınıfın bir yapısı, farklı noktaların ikililerinden pozitif rasyonel sayılara giden, $d(x, y) = d(y, x)$ koşulunu ve üçgen eşitsizliğini sağlayan bir $d$ fonksiyonuyla sonlu bir kümedir. Böyle bir uzayın bir alt kümesi böyle bir uzaydır, dolayısıyla kalıtsallık özelliği geçerlidir. $\{1, \dots, n\}$ üzerindeki bir yapıyı sonlu sayıda rasyonel sayı belirler, dolayısıyla sayılabilir sayıda izomorfizma tipi vardır.

*Ortak gömme.* $\mathfrak{B}_1$ ve $\mathfrak{B}_2$ ayrık olsun ve $M$, en az $1$ olan ve ikisinin de çapından küçük olmayan bir rasyonel sayı olsun. $b_1 \in B_1$ ve $b_2 \in B_2$ için $d(b_1, b_2) = M$ koyun. $x, y \in B_1$ ve $z \in B_2$ olan bir üçgen için $d(x, y) \leq M + M = d(x, z) + d(z, y)$ ve $d(x, z) = M \leq d(x, y) + d(y, z)$ olur. Tek bir parçanın içindeki üçgenler eskidir.

*Amalgamlama.* $A$ boş olmasın ve $B_1 \cap B_2 = A$ olsun. $b_1 \in B_1 \setminus A$ ve $b_2 \in B_2 \setminus A$ için $d(b_1, b_2) = \min_{a \in A} (d(b_1, a) + d(a, b_2))$ koyun. Bu pozitif bir rasyonel sayıdır. Önce, bütün $x \in B_1$ ve $y \in B_2$ için şu geçerlidir:
$$ d(x, y) = \min_{a \in A} \big( d(x, a) + d(a, y) \big) . \quad (\ast) $$
$x, y \notin A$ için bu tanımdır. $x \in A$ ise $a = x$ terimi $d(x, y)$'yi verir ve $\mathfrak{B}_2$'deki üçgen eşitsizliği gereğince her terim en az $d(x, y)$'dir. $y \in A$ durumu aynıdır.

Şimdi $x, y, z \in C = B_1 \cup B_2$ olsun; $d(x, z) \leq d(x, y) + d(y, z)$ olduğunu gösteririz. Üçü de aynı $B_i$ içindeyse bu eski eşitsizliktir. $B_1$ ile $B_2$ arasındaki simetri gereğince iki durum kalır.

1. $x, z \in B_1$ ve $y \in B_2 \setminus A$. $(\ast)$'ın $d(x, y) = d(x, a) + d(a, y)$ ve $d(y, z) = d(y, a') + d(a', z)$ verdiği $a, a' \in A$ seçin. $\mathfrak{B}_2$ içinde $d(a, y) + d(y, a') \geq d(a, a')$'dür. Demek ki $\mathfrak{B}_1$ içinde $d(x, y) + d(y, z) \geq d(x, a) + d(a, a') + d(a', z) \geq d(x, z)$ olur.
2. $x \in B_1$ ve $z \in B_2$. $y \in B_1$ ise $d(y, z) = d(y, a) + d(a, z)$ olan bir $a$ seçin. O zaman $(\ast)$ gereğince $d(x, y) + d(y, z) \geq d(x, a) + d(a, z) \geq d(x, z)$ olur. $y \in B_2$ ise akıl yürütme, $x$ ile $z$'nin rolleri değiştirilerek, aynıdır.

Demek ki $C$ sınıftadır ve $\mathfrak{B}_1$ ile $\mathfrak{B}_2$'yi alt yapılar olarak içerir. Sınıf bir Fraïssé sınıfıdır. Dili sonsuzdur, dolayısıyla Kısım 9.5'in teorisi uygulanmaz. Genişletme aksiyomları her büyüklük için sonlu sayıda olmazdı ve iki noktanın tipini sonsuz sayıda uzaklıktan biri belirler.
:::

::: solution exr:frai-hrushovski
$G$'nin köşesi yoksa $H = G$ alın. Varsa $k \geq 1$'dir ve her $F_v$'nin $k - \deg(v) \geq 1$ noktası vardır, dolayısıyla boş değildir. Her $c(v)$'nin $\deg(v) + (k - \deg(v)) = k$ elemanı vardır.

*Adım 2.* $v \neq w$ olsun. $F_v$ ve $F_w$ kümeleri ayrıktır ve hiçbir ayrıt içermez, dolayısıyla $c(v) \cap c(w)$, hem $v$'deki hem $w$'deki ayrıtlardan oluşur. Bu, $v$ ile $w$ bağlıysa $\{vw\}$'dir, değilse boştur. Özel olarak $F_v \subseteq c(v) \setminus c(w)$, dolayısıyla $c(v) \neq c(w)$ olur ve $c$ birebirdir. Ayrıca $c(v)$ ile $c(w)$, ancak ve ancak $v$ ile $w$ bağlıysa kesişir, dolayısıyla $c$, $H$'nin üretilmiş bir alt çizgesi üzerine bir izomorfizmadır. $\Omega$ sonlu olduğundan $H$ çizgesi sonludur.

*Adım 3.* $p$, $A$ üzerindeki üretilmiş alt çizgeden $B = p(A)$ üzerindeki üretilmiş alt çizge üzerine bir izomorfizma olsun. $E_A$ ve $E_B$ sırasıyla $A$ içindeki ve $B$ içindeki ayrıtların kümeleri olsun. $v \in A$ için $R_v = c(v) \setminus E_A$ olsun; bu, $v$'den $A$ dışındaki köşelere giden ayrıtlardan ve $F_v$'den oluşur. $w \in B$ için $R'_w = c(w) \setminus E_B$ olsun. $p$ bir izomorfizma olduğundan $v$'nin $A$ içindeki komşu sayısı $p(v)$'nin $B$ içindeki komşu sayısına eşittir, dolayısıyla $|R_v| = |R'_{p(v)}|$ olur.

$v \in A$ için $R_v$ kümeleri ikişer ikişer ayrıktır: $R_v \cap R_{v'}$ içindeki bir ayrıt, $E_A$ içinde olan $v v'$ ayrıtı olurdu. Aynısı $R'_w$ kümeleri için de geçerlidir. $E_A$ üzerinde $\pi_0$'ı $\pi_0(v u) = p(v) p(u)$ ile tanımlayın; $p$ bir izomorfizma olduğundan bu, $E_B$ üzerine birebir örten bir dönüşümdür. Her $R_v$ üzerinde $\pi_0$, $R'_{p(v)}$ üzerine herhangi bir birebir örten dönüşüm olsun. O zaman $\pi_0$, $D = E_A \cup \bigcup_v R_v$'den $D' = E_B \cup \bigcup_w R'_w$ üzerine birebir örten bir dönüşümdür. $\Omega \setminus D$ ve $\Omega \setminus D'$ kümelerinin büyüklükleri aynıdır, dolayısıyla $\pi_0$, $\Omega$'nın bir $\pi$ permütasyonuna genişler. $v \in A$ için
$$ \pi(c(v)) = \pi_0(\text{ayrıtlar: } E_A \text{ içinde, bir ucu } v) \cup \pi_0(R_v) = (\text{ayrıtlar: } E_B \text{ içinde, bir ucu } p(v)) \cup R'_{p(v)} = c(p(v)) . $$

$\Omega$'nın $k$ elemanlı her $S$ alt kümesi için $\alpha(S) = \pi(S)$ olsun. Bu, $H$'nin köşelerinin birebir örten bir dönüşümüdür ve ancak ve ancak $\pi(S) \cap \pi(T) \neq \emptyset$ ise $S \cap T \neq \emptyset$ olur. Demek ki $\alpha$, $H$'nin bir otomorfizmasıdır ve $v \in A$ için $\alpha(c(v)) = c(p(v))$'dir. $G$'yi $c(G)$ görüntüsüyle özdeşleştirin; o zaman $\alpha$, $p$'yi genişletir.
:::

::: solution exr:frai-directed
*Madde 1.* $F_n$'nin farklı köşelerinden oluşan her çiftin tam olarak bir yayı vardır, dolayısıyla $F_n$ bir turnuvadır. $a < b < c$ olsun. $a$ ile $c$ arasındaki yay, $c = a + 1$ ya da $\{a, c\} = \{0, n - 1\}$ olmadıkça yukarı doğrudur: $a \to c$. $\{a, b, c\}$ döngüsel üçgenlerini bulalım.

1. $b = a + 1$ ve $c = a + 2$ ise yaylar $b \to a$, $c \to b$ ve $a \to c$'dir. Bu döngüsel bir üçgendir.
2. $b = a + 1$ ve $c > a + 2$ ise $b \to a$ ve $b \to c$ olur. Döngüsel değildir.
3. $b > a + 1$ ve $c = b + 1$ ise $c \to b$ ve $a \to b$ olur. Döngüsel değildir.
4. $b > a + 1$ ve $c > b + 1$ ise $a \to b$ ve $b \to c$ olur. Üçgen, ancak ve ancak $c \to a$ ise, yani $a = 0$ ve $c = n - 1$ ise döngüseldir.

Demek ki döngüsel üçgenler, $0 \leq i \leq n - 3$ için $\{i, i + 1, i + 2\}$ ve $2 \leq b \leq n - 3$ için $\{0, b, n - 1\}$ üçgenleridir. $0$ ve $n - 1$ köşeleri bunlardan $1 + (n - 4) = n - 3$ tanesindedir. $1$ ve $n - 2$ köşeleri $2$ tanesindedir. Öbür her $b$ köşesi birinci türden üç üçgende ve ikinci türden bir üçgende, dolayısıyla $4$ tanesindedir.

$8 \leq n < m$ olmak üzere $f \colon F_n \to F_m$ bir gömme olsun. Döngüsel üçgenleri döngüsel üçgenlere birebir gönderir, dolayısıyla $f(v)$ en az $v$ kadar çok döngüsel üçgendedir. $F_n$'nin uçları bunlardan $n - 3 \geq 5$ tanesindedir ve $F_m$ içinde $4$'ten çok üçgende yalnızca uçlar bulunur. Demek ki $\{f(0), f(n - 1)\} = \{0, m - 1\}$ olur. $n - 1 \to 0$ ve $F_m$ içinde yay $m - 1 \to 0$ olduğundan $f(0) = 0$ ve $f(n - 1) = m - 1$ elde ederiz.

$F_m$ içinde $x \to i$ olan $x$ köşeleri şunlardır: $i = 0$ için $1$ ve $m - 1$ köşeleri; $1 \leq i \leq m - 2$ için $x < i - 1$ köşeleri ve $x = i + 1$. $F_n$ içinde $1 \to 0$'dır, dolayısıyla $f(1) \to 0$ ve $f(1) \neq m - 1$ olur. Demek ki $f(1) = 1$'dir. $1 \leq i \leq n - 3$ olmak üzere bütün $j \leq i$ için $f(j) = j$ olduğunu varsayalım. $F_n$ içinde $i + 1 \to i$'dir, dolayısıyla $F_m$ içinde $f(i + 1) \to i$ olur. $x < i - 1$ köşeleri zaten başka köşelerin görüntüleridir; $m - 1$ de öyledir. Demek ki $f(i + 1) = i + 1$ olur. Tümevarımla $f(n - 2) = n - 2$'dir. Ama $F_n$ içinde $n - 1 \to n - 2$'dir, $F_m$ içinde ise $n - 2 < m - 2$ olduğundan $n - 2$ ile $m - 1$ arasındaki yay yukarı doğrudur. Bu, $f$'nin bir gömme olmasıyla çelişir.

*Madde 2.* Yönlendirilmiş bir çizgenin bir alt yapısı yönlendirilmiş bir çizgedir ve $F_n$ bir alt yapının içine gömülüyorsa bütünün içine de gömülür. Demek ki $\mathcal{K}_S$ kalıtsaldır. Dil sonludur, dolayısıyla sayılabilir sayıda izomorfizma tipi vardır. $\mathcal{K}_S$ içinde, $B_1 \cap B_2 = A$ olmak üzere $\mathfrak{A} \subseteq \mathfrak{B}_1, \mathfrak{B}_2$ olsun ve $\mathfrak{C}$ serbest amalgam olsun: $\mathfrak{C}$'nin yayları $\mathfrak{B}_1$'in ve $\mathfrak{B}_2$'nin yaylarıdır. Bu, yönlendirilmiş bir çizgedir. $n \in S$ olan bir $F_n$'nin, görüntüsü $T$ olmak üzere, $\mathfrak{C}$ içine gömüldüğünü varsayalım. $T$'nin herhangi iki köşesi arasında bir yay vardır ve hiçbir yay $B_1 \setminus A$'yı $B_2 \setminus A$'ya bağlamaz. Demek ki $T \subseteq B_1$ ya da $T \subseteq B_2$ olur, bu ise olanaksızdır. O hâlde $\mathfrak{C} \in \mathcal{K}_S$ olur. $A$ boş alınırsa bu, ortak gömme özelliğini verir.

*Madde 3.* $\mathfrak{M}_S$, $\mathcal{K}_S$'nin limiti olsun; ultrahomojendir ve yaşı $\mathcal{K}_S$'dir. $S \neq S'$, diyelim $n \in S \setminus S'$ olsun. O zaman $F_n \notin \mathcal{K}_S$'dir. Ama $F_n \in \mathcal{K}_{S'}$'dür: $m \in S'$ olan bir $F_m$'nin $F_n$ içine bir gömmesi $m \leq n$ olmasını gerektirir ve $m \neq n$'dir, dolayısıyla $m < n$ olur; madde 1 bunu dışlar. Demek ki yaşlar farklıdır ve $\mathfrak{M}_S \not\cong \mathfrak{M}_{S'}$ olur. $2^{\aleph_0}$ tane $S$ kümesi vardır. $\mathbb{N}$ üzerinde en çok $2^{\aleph_0}$ yönlendirilmiş çizge vardır, çünkü her biri $\mathbb{N}^2$'nin bir alt kümesidir. Demek ki izomorfizma farkıyla tam olarak $2^{\aleph_0}$ tane sayılabilir ultrahomojen yönlendirilmiş çizge vardır.
:::

::: solution exr:frai-paley-three
$q \equiv 1 \pmod{4}$ olan $q < 50$ asal kuvvetleri $5, 9, 13, 17, 25, 29, 37, 41, 49$'dur. Program $3$ için genişletme özelliğini $P_{29}$, $P_{37}$, $P_{41}$ ve $P_{49}$'da bulur, daha küçük olanlarda bulmaz. Demek ki en küçüğü $P_{29}$'dur. Sınır $f(29, 3) = \binom{29}{3} \cdot 8 \cdot (7/8)^{26} \approx 908$ verir; bu, $1$'in çok üstündedir. Sayım $29$ köşe için hiçbir şey söylemez; bu özelliği taşıyan çizgeleri yalnızca $111$ köşeden başlayarak verir. Paley çizgesi, sayımın gerektirdiğinden çok daha küçüktür.
:::
