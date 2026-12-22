---
title: Çözümler
source: content/D1-discrete-mathematics/11-trees/solutions.md
source_hash: "4cf0ead1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tree-forests
1. @prop:tree-forest-edges gereğince $n$ köşeli ve $c$ bileşenli bir ormanın $n - c$ ayrıtı vardır. Yani $c = 50 - 42 = 8$ ağaç vardır.
2. Hayır. Çizgenin $m = 5 = n - 1$ ayrıtı vardır, ama $\{1, 2, 3\}$ bir üçgendir ve $\{4, 5, 6\}$ ikinci bir bileşendir. Bu yüzden altı önermenin hiçbiri sağlanmaz; denk oldukları için böyle olması gerekir. 1'den 4'e giden bir yol yoktur ve 1'den 2'ye giden iki yol vardır. Madde 3 ve 4, $m = n - 1$ olduğu hâlde sağlanmaz ve üçgenin ayrıtları köprü değildir.
3. Bir $r$ köşesi seçin ve $v$ köşesini $d(r, v)$ uzaklığının tek ya da çift oluşuna göre bir tarafa koyun. Komşu $u$ ve $v$ köşelerinin uzaklıklarının ikisi de tek ya da ikisi de çift olsaydı, $r$'den $u$'ya ve $v$'ye giden yollar $uv$ ayrıtıyla birlikte uzunluğu tek sayı olan bir döngü içerirdi. Bir ağaçta döngü yoktur, bu yüzden her ayrıt iki tarafı birleştirir.
:::

::: answer chk:tree-leaves
1. Yaprak formülü gereğince yaprak sayısı $2 + 3 \cdot (3 - 2) + 2 \cdot (4 - 2) = 9$'dur. Ağacın $3 + 2 + 9 = 14$ köşesi vardır. Kontrol: dereceler toplamı $9 + 8 + 9 = 26 = 2 \cdot 13$ eder.
2. En fazla $n - 1$, çünkü $n \ge 3$ köşeli bir ağacın yaprak olmayan bir köşesi vardır: $n$ köşenin hepsi yaprak olsaydı ayrıtlar bir eşleme oluştururdu ve bu bağlantılı değildir. $n - 1$ yapraklı bir ağacın bir köşesi diğer hepsine komşudur, yani ağaç $K_{1,n-1}$ yıldızıdır.
3. Merkezin derecesi $n - 1 \ge 2$'dir ve diğer $n - 1$ köşenin derecesi 1'dir.
:::

::: answer chk:tree-spanning
1. $K_{1,n}$ bir ağaçtır, bu yüzden 1 tane vardır. Ortak bir köşesi olan iki üçgen için, bir kapsayan ağaç her üçgenden tek bir ayrıt çıkarır, bu yüzden $3 \cdot 3 = 9$ tane vardır.
2. Bir kapsayan ağacın 9 ayrıtı vardır, bu yüzden $14 - 9 = 5$ ayrıt çıkmalıdır.
3. $Q_3$'ün köşelerini üç bitlik kelimeler olarak yazın ve $s = 000$ olsun. Komşular artan sırada alınırsa, genişlik öncelikli aramanın ağacının ayrıtları $\{000, 001\}$, $\{000, 010\}$, $\{000, 100\}$, $\{001, 011\}$, $\{001, 101\}$, $\{010, 110\}$ ve $\{011, 111\}$'dir. $010$ ile $011$ arasındaki $e$ ayrıtı bunun içinde değildir. Bu ayrıt $(010, 000, 001, 011, 010)$ döngüsünü kapatır ve $f$, bu döngünün üç ağaç ayrıtından herhangi biri olabilir.
:::

::: answer chk:tree-mst
1. Tek köşelerdeki en hafif ayrıtlar şunlardır: $a$ ve $d$ için $ad$, $b$ için $ab$, $c$ ve $f$ için $cf$, $e$ ve $g$ için $eg$. Her biri kendi kesiminin tek en hafif ayrıtıdır, bu yüzden her en küçük kapsayan ağaçta bulunur. Aslında Kruskal algoritmasının ağacındaki altı ayrıtın hepsi, madde 3 gereğince her en küçük kapsayan ağaçta bulunur.
2. $g$'den: $eg$ (1), $de$ (4), $ad$ (3), $ab$ (5), $ac$ (7), $cf$ (2). Toplam yine 22'dir.
3. Bütün ağırlıklar farklıysa her kesimin tek bir en hafif ayrıtı vardır. $T$ ve $T'$, $T \ne T'$ olan en küçük kapsayan ağaçlar olsun ve $e = uv$, $T$'de olup $T'$'de olmayan bir ayrıt olsun. $e$'nin silinmesi $T$'yi iki parçaya ayırır; $S$, $u$'nun parçası olsun. @thm:cut-property teoreminin ispatı, $S$ kesiminin tek en hafif ayrıtının her en küçük kapsayan ağaçta bulunduğunu gösterir. Bu ayrıt $e$ olmasaydı $e$'den daha hafif olurdu ve $T - e$ artı bu ayrıt daha hafif bir kapsayan ağaç olurdu. Demek ki bu ayrıt $e$'dir ve $e \in T'$ olur, bu bir çelişkidir.
:::

::: answer chk:tree-rooted
1. $011$, $101$ ve $110$ köşeleri, yani iki tane 1 harfi olan kelimeler. Yükseklik 3'tür ve $111$ köşesinden gelir.
2. Kökün iki çocuğu vardır; ya da kökün sol veya sağda bir çocuğu vardır ve bu çocuğun da sol veya sağda bir çocuğu vardır. Bu $1 + 4 = 5$ ağaç verir.
3. @prop:tree-binary-height gereğince $h$ yüksekliği $2^{h+1} - 1 \ge 100$ koşulunu sağlar, yani $h \ge 6$. Yükseklik 6 mümkündür: $0, \dots, 5$ düzeylerini 63 köşeyle doldurun ve 37 köşeyi daha 6. derinliğe koyun.
:::

::: answer chk:tree-pruefer
1. Yol $(2, 3, 4)$ verir: 1, 2, 3 yaprakları bu sırayla çıkar. Merkezi 5 olan yıldız $(5, 5, 5)$ verir.
2. $(5, 5, 5, 5)$ kodu merkezi 5 olan yıldıza aittir. $(2, 3, 4, 5)$ kodu $(1, 2, 3, 4, 5, 6)$ yoluna aittir.
3. @prop:tree-code-degree gereğince 1 köşesi ancak ve ancak kodda geçmiyorsa yapraktır. Böyle $(n-1)^{n-2}$ kelime vardır.
:::

::: answer chk:tree-matrix-tree
1. $L = \begin{bmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{bmatrix}$ ve $L_2$, boyutu 2 olan birim matristir; determinantı $1$'dir.
2. Merkez için $L_v$, boyutu 3 olan birim matristir. Bir yaprak için $L_v$'nin satırları $(3, -1, -1)$, $(-1, 1, 0)$, $(-1, 0, 1)$'dir ve $\det L_v = 3 - 1 - 1 = 1$ olur. İkisi de $\tau = 1$ ile uyuşur.
3. Çizgenin 9 kapsayan ağacı vardır, bu yüzden her $v$ için $\det L_v = 9$ olur.
:::

## Alıştırmalar

::: solution exr:tree-check-examples
1. Bir ağaç: 7 köşe, 6 ayrıt vardır ve çizge 1 üzerinden bağlantılıdır.
2. İkisi de değil: $\{1, 2, 3\}$ bir üçgendir.
3. Bir ağaç: $(4, 3, 2, 1, 8, 7, 6, 5)$ yoludur.
4. $9 - 6 = 3$ bileşenli bir orman: $\{1, 2\}$, $\{3, 4, 5\}$ ve $\{6, 7, 8, 9\}$.
:::

::: solution exr:tree-forest-count
1. @prop:tree-forest-edges gereğince $40 - 33 = 7$ bileşen.
2. Her bileşen en az 2 köşeli bir ağaçtır, bu yüzden @prop:tree-two-leaves gereğince en az 2 yaprağı vardır. Bir bileşenin yaprağı ormanın da yaprağıdır, yani en az $2c$ yaprak vardır.
3. 12 köşeli ve 11 ayrıtlı bağlantılı bir çizge @thm:tree-characterizations gereğince bir ağaçtır ve bir ağaçta döngü yoktur.
:::

::: solution exr:tree-mst-change
1. Kruskal, $eg$ (1), $cf$ (2), $ad$ (3), $de$ (4) ve $ab$ (5) ayrıtlarını alır, $bd$ (6) ayrıtını reddeder ve $\{c, f\}$'yi geri kalana bağlayan $cd$ (8) ayrıtını alır. $be$, $df$, $fg$ ve $ac$ ayrıtları döngü kapatır. Ağacın ağırlığı $1 + 2 + 3 + 4 + 5 + 8 = 23$'tür.
2. $S = \{c, f\}$ kesiminin ayrıtları $ac$, $cd$ (8), $df$ (10) ve $fg$ (11)'dir. $w(ac) < 8$ ise $ac$ kesimin tek en hafif ayrıtıdır ve her en küçük kapsayan ağaçta bulunur. $w(ac) > 8$ ise $ac$, $(a, c, d)$ döngüsünün en ağır ayrıtıdır ve @exr:tree-cycle-property gereğince hiçbir en küçük kapsayan ağaçta bulunmaz. $w(ac) = 8$ için biri $ac$'li, biri $cd$'li iki en küçük kapsayan ağaç vardır.
:::

::: solution exr:tree-pruefer-hand
1. Önce 2 ve 3 yaprakları çıkar ve 1, 1 yazar. Sonra 1 bir yaprak olur ve 4 yazar, sonra 5 de 4 yazar. Kod $(1, 1, 4, 4)$'tür ve geriye $46$ ayrıtı kalır.
2. Ayrıtlar $31$, $41$, $12$, $52$ ve $26$'dır.
3. İki ağaçta da iki köşenin derecesi 3'tür ve kodda iki kez geçer; yapraklar kodda geçmez.
:::

::: solution exr:tree-degree-k
1. $v$'nin derecesi $k$ olsun. $v$'nin silinmesi her komşu için bir tane olmak üzere $k$ bileşen bırakır, çünkü aynı bileşendeki iki komşu $v$ ile bir döngü kapatırdı. Tek köşeli bir bileşen $T$'nin bir yaprağıdır. En az 2 köşeli bir bileşen en az 2 yapraklı bir ağaçtır ve bunlardan en çok biri, yani $v$'nin komşusu, $T$'de derece kazanır. Böylece her bileşen $T$'nin bir yaprağını içerir.
2. $K_{1,k}$ yıldızının tam olarak $k$ yaprağı vardır; bir köşeden başlayan $k$ yoldan oluşan her ağacın da öyledir.
3. Yaprak formülü gereğince yaprak sayısı, derecesi en az 3 olan köşeler üzerinden $2 + \sum (\deg v - 2)$'dir. Derecesi $\Delta$ olan köşe $\Delta - 2$ verir ve böyle olan diğer $n_3 - 1$ köşenin her biri en az 1 verir. Yani en az $2 + (\Delta - 2) + (n_3 - 1) = \Delta + n_3 - 1$ yaprak vardır.
:::

::: solution exr:tree-cycles-count
1. Bir kapsayan orman $F$'nin $n - c$ ayrıtı vardır: her bileşende bir kapsayan ağaç. Geri kalan $m - n + c$ ayrıtın her biri $e = uv$ için $u$ ve $v$ aynı bileşendedir ve $e$, $F$'deki $u$'dan $v$'ye giden yolla bir $C_e$ döngüsü oluşturur. $C_e$ döngüsü $e$'yi içerir ve $F$ dışında başka ayrıt içermez, bu yüzden $C_e$ döngüleri farklıdır.
2. $K_4$ için $m - n + c = 6 - 4 + 1 = 3$ olur. Ama $K_4$'ün 4 üçgeni ve 4 uzunluğunda 3 döngüsü vardır.
3. Döngü sayısı üzerinden tümevarım kullanın. Döngü yoksa $G$ bir ormandır ve $m = n - c$ olur. Aksi hâlde bir $C$ döngüsünün bir $e$ ayrıtını alın. $e$'nin silinmesi bileşen sayısını korur ve $C$'yi yok eder, başka döngüyü yok etmez, çünkü başka hiçbir döngü $e$'yi içermez. Böylece iki taraf da 1 azalır.
:::

::: solution exr:tree-centre
1. $v$, $T'$ içinde bir köşe olsun. $v$'ye en uzak $u$ köşesi bir yapraktır: değilse $u$'nun $v$'den gelen yolda olmayan bir komşusu vardır ve bu komşu daha uzaktadır. $T'$ ağacının iki köşesi arasındaki $T$ içindeki yolda yaprak yoktur, bu yüzden $T'$ içindeki uzaklıklar $T$'dekilerle aynıdır. $T$ en az 3 köşeli olduğundan, en uzak yaprağın komşusu $T'$ içindedir. Yani $v$'nin $T'$ içindeki dış merkezliği, $T$ içindekinden 1 eksiktir. $x$ komşulu bir $\ell$ yaprağının dış merkezliği $x$'inkinden 1 fazladır, çünkü $\ell$'den çıkan her yol $x$'ten geçer. Bu yüzden hiçbir yaprak $T$'nin merkezinde değildir. Demek ki merkezler aynıdır.
2. Yaprakları tekrar tekrar çıkarın. Her adım merkezi korur ve tek bir köşe ya da tek bir ayrıt kalana dek ağaç küçülür. Kalan bu çizgenin merkezi kendisinin tamamıdır.
3. $K_3 = C_3$ üçgeni. Üç köşenin de dış merkezliği 1'dir, yani merkezin üç köşesi vardır. Başka hiçbir döngü işe yaramaz: $C_n$'nin bütün köşelerinin dış merkezliği aynıdır, bu yüzden $C_n$'nin merkezinin $n$ köşesi vardır.
:::

::: solution exr:tree-dyck
1. Üç köşeli sol yol $UUUDDD$ verir; kökün bir sol çocuğu ve bunun bir sağ çocuğu varsa $UUDUDD$ verir. İki çocuklu kök $UUDDUD$ verir. Kökün bir sağ çocuğu ve bunun bir sol çocuğu varsa $UDUUDD$ verir; sağ yol $UDUDUD$ verir. Bunlar 6 uzunluğundaki beş kelimedir.
2. Boş ağaç boş kelimeyi verir. $L$'nin $k$ köşesi ve $R$'nin $n - 1 - k$ köşesi varsa, tümevarım gereğince $U \, w(L) \, D \, w(R)$ kelimesinde her harften $1 + k + (n - 1 - k) = n$ tane vardır. $U \, w(L)$ içindeki bir önek, $w(L)$'nin bir önekinden bir $U$ fazlasını içerir. $w(R)$ içine uzanan bir önek, $U$ ve $D$ sayıları eşit olan $U \, w(L) \, D$'yi ve ardından $w(R)$'nin bir önekini içerir. Her iki durumda da en az $D$ kadar $U$ vardır.
3. $x$, iki özelliği de sağlayan boş olmayan bir kelime olsun ve $2j$, $x$'in bir önekinde $D$ sayısının $U$ sayısına eşit olduğu ilk uzunluk olsun. O zaman $x = U a D b$ olur; burada $a$'nın uzunluğu $2j - 2$'dir. $a$ kelimesi iki özelliği de sağlar, çünkü $a$'nın $U$'dan çok $D$ içeren bir öneki $x$'in daha önceki bir dengeli önekini verirdi; $b$ de öyledir. $w(T) = x$ olan her $T$ ağacı için $w(L) = a$ ve $w(R) = b$ olmalıdır, çünkü $U \, w(L) \, D$, $w(T)$'nin en kısa dengeli önekidir. Tümevarım gereğince $a$ için tek bir ağaç ve $b$ için tek bir ağaç vardır, yani $x$ için tek bir ağaç vardır.
:::

::: solution exr:tree-degree-sequence
1. @prop:tree-code-degree gereğince $\deg i = d_i$ olan ağaçlar, her $i$'nin $d_i - 1$ kez geçtiği $n - 2$ uzunluğundaki kelimelere karşılık gelir. Bu tür kelimelerin sayısı formüldeki multinom katsayısıdır.
2. $n = 6$ ve $(d_i) = (3, 3, 1, 1, 1, 1)$, yani $4! / (2! \, 2!) = 6$.
3. 1 köşesi kodda $k - 1$ kez geçer. Yerlerini seçin, $\binom{n-2}{k-1}$ yolla, ve diğer $n - 1 - k$ yeri diğer $n - 1$ köşeyle doldurun. Bu $\binom{n-2}{k-1} (n-1)^{n-1-k}$ verir.
:::

::: solution exr:tree-k2n
1. Bir kapsayan ağacın $n + 1$ ayrıtı vardır ve her ayrıtın bir ucu $n$ köşeli tarafta bulunur. Ağaç bağlantılı olduğundan $n$ köşenin her birinin derecesi en az 1'dir ve oradaki dereceler toplamı $n + 1$'dir. Yani tek birinin derecesi 2'dir.
2. Derecesi 2 olan $x$ köşesini seçin, $n$ yolla; $a$ ve $b$ köşelerine komşudur. Diğer $n - 1$ köşenin her biri $a$'ya ya da $b$'ye komşudur, $2^{n-1}$ yolla. Her seçim, $n + 2$ köşeli ve $n + 1$ ayrıtlı bağlantılı bir çizge verir ve bu bir ağaçtır. Yani $\tau(K_{2,n}) = n \, 2^{n-1}$.
:::

::: solution exr:tree-union-height
1. $j = 1, \dots, k$ turunda ağaçları çiftler hâlinde birleştirin: $0, \dots, 2^{j-1} - 1$ ağacını $2^{j-1}, \dots, 2^j - 1$ ağacıyla ve böyle devam ederek. Her tur eşit büyüklükte ve eşit yükseklikte ağaçları birleştirir, bu yüzden yükseklik 1 artar. $2^{k-1} + \dots + 2 + 1 = 2^k - 1$ birleştirmeden sonra yüksekliği $k$ olan tek bir ağaç vardır.
2. Yüksekliği $h$ olan bir ağaçta en az $2^h$ eleman vardır ve toplam yalnızca $2^k$ eleman olduğundan $h \le k$ olur.
3. $x$ üzerindeki bir `Find`, $x$'ten başlayan yoldaki her köşeyi kökün çocuğu yapar. Her elemanda birer `Find` çalıştırıldıktan sonra, kök olmayan her eleman kökün çocuğudur.
:::

::: solution exr:tree-kruskal-prim-compute
1. Toplamlar, farklı sırayla toplandıkları için yaklaşık $10^{-15}$'lik yuvarlama hataları farkıyla uyuşur.
2. Bir çalıştırmada ortalamalar $n = 50, 100, 200, 400$ için $1.223$, $1.219$, $1.211$ ve $1.208$ çıktı. Frieze, beklenen toplamın $\zeta(3) = 1 + 1/2^3 + 1/3^3 + \dots \approx 1.202$ değerine yakınsadığını ispatladı [@frieze1985].
3. Rastgele gerçek ağırlıklar 1 olasılıkla farklıdır ve o zaman en küçük kapsayan ağaç tektir, bu yüzden iki fonksiyon da aynı ayrıtları verir. Ağırlıklar eşitse iki fonksiyon, aynı toplama sahip farklı ağaçlar verebilir.
:::

::: solution exr:tree-cycle-property
1. $e = uv$, bir $C$ döngüsünün en ağır ayrıtı olsun ve bir en küçük kapsayan ağaç $T$'nin $e$'yi içerdiğini varsayın. $e$'nin silinmesi $T$'yi iki parçaya ayırır; $S$, $u$'nun parçası olsun. $C - e$ yolu $u$'dan $v$'ye gider, bu yüzden $S$ kesiminde bir $f$ ayrıtı vardır ve $w(f) < w(e)$ olur. O zaman $T - e + f$, $T$'den daha hafif bir kapsayan ağaçtır; bu bir çelişkidir.
2. $T$ en küçük kapsayan ağaç olsun. Algoritmanın $T$'nin bir $e$ ayrıtını hiçbir zaman silmediğini gösteriyoruz. Sildiğini varsayın ve $H$, o andaki çizge olsun; tümevarım gereğince $T \subseteq H$. $e$'nin silinmesi $T$'yi iki parçaya ayırır ve $H - e$ bağlantılıdır, bu yüzden aralarında bir $f$ ayrıtı vardır. $w(f) < w(e)$ ise $T - e + f$, $T$'den daha hafiftir. $w(f) > w(e)$ ise $f$ daha önce bir köprü olduğu için tutulmuştur ve hâlâ $H$'nin bir köprüsüdür. Ama $f$ ile $T$'nin $f$'nin uçları arasındaki yolu $H$'de bir döngü oluşturur. İki durum da imkânsızdır. Sonunda kalan her ayrıt bir köprüdür, bu yüzden sonuç bir ağaçtır ve $T$'yi içerir, yani $T$'dir.
3. $T$ bir en küçük kapsayan ağaç ve $e$ onun dışında bir ayrıt olsun. $T + e$ çizgesinin döngüsündeki bir $f$ ayrıtı $e$'den ağır olsaydı $T + e - f$, $T$'den daha hafif olurdu. Yani $e$ bu döngünün en ağır ayrıtıdır ve madde 1 gereğince hiçbir en küçük kapsayan ağaçta bulunmaz. Böylece her en küçük kapsayan ağaç $T$'nin içindedir ve bütün kapsayan ağaçların $n - 1$ ayrıtı olduğundan $T$'ye eşittir.
:::

::: solution exr:tree-bottleneck
1. $P$, $T$ içindeki yol ve $e$ onun en ağır ayrıtı olsun ve $G$ içinde $u$'dan $v$'ye giden bir $P'$ yolu için $\max P' < w(e)$ olduğunu varsayın. $e$'nin silinmesi $T$'yi $u$'lu bir parçaya ve $v$'li bir parçaya ayırır, bu yüzden $P'$'nin iki parça arasında bir $f$ ayrıtı vardır ve $w(f) < w(e)$ olur. O zaman $T - e + f$, $T$'den daha hafiftir; bu bir çelişkidir.
2. $T$, en ağır ayrıtı $e$ olan bir en küçük kapsayan ağaç ve $B$ herhangi bir kapsayan ağaç olsun. $e$'nin silinmesi $T$'yi iki parçaya ayırır ve $B$'nin aralarında bir $f$ ayrıtı vardır. $w(f) < w(e)$ olsaydı $T - e + f$, $T$'den daha hafif olurdu. Yani $B$'nin en ağır ayrıtı en az $w(e)$ ağırlığındadır ve $T$ bir en küçük darboğaz kapsayan ağaçtır. Örnek olarak $w(ab) = 1$ ve $w(bc) = w(ca) = 2$ ağırlıklı üçgeni alın. $\{bc, ca\}$ ağacının darboğazı, her en küçük kapsayan ağacınki gibi 2'dir, ama ağırlığı 3 yerine 4'tür.
:::

::: solution exr:tree-rooted-labelled
1. $n^{n-2}$ ağacın her birinde kök için $n$ seçenek vardır, yani $n \cdot n^{n-2} = n^{n-1}$ köklü ağaç vardır.
2. Ters fonksiyon 0 köşesini siler ve komşularını kök yapar. Böylece $\{1, \dots, n\}$ üzerindeki köklü ormanlar $\{0, \dots, n\}$ üzerindeki ağaçlara karşılık gelir ve @thm:cayley-formula gereğince bunlardan $(n+1)^{n-1}$ tane vardır.
3. $k$ bileşenli bir orman, 0'ın derecesinin $k$ olduğu bir ağaç verir. @exr:tree-degree-sequence alıştırmasının madde 3'ü $n + 1$ köşeyle $\binom{n-1}{k-1} n^{n-k}$ verir.
:::

::: solution exr:tree-pruefer-compute
1. @thm:cayley-formula teoreminin ispatının dediği gibi kelimeler her zaman geri gelir.
2. 2000 ağaçlık bir çalıştırmada ortalamalar $n = 10, 100, 1000$ için $4.31$, $37.47$ ve $368.24$ çıktı.
3. Bir $v$ köşesi ancak ve ancak kodda yoksa yapraktır. Rastgele bir kelimenin her yeri bağımsız olarak $1 - 1/n$ olasılıkla $v$'den farklıdır, bu yüzden $v$, $(1 - 1/n)^{n-2}$ olasılıkla yapraktır. Beklenen değerin doğrusallığı gereğince beklenen yaprak sayısı $n (1 - 1/n)^{n-2}$'dir: $4.30$, $37.35$ ve $368.43$. $(1 - 1/n)^{n} \to 1/e$ olduğundan köşelerin yaklaşık $n/e$ kadarı yapraktır; bu $3.68$, $36.79$ ve $367.88$ eder.
:::

::: solution exr:tree-kirchhoff-cayley
1. $K_n$ içinde her köşenin derecesi $n - 1$'dir ve herhangi iki köşe komşudur. Bir satır ve aynı sütun silindikten sonra, boyutu $n - 1$ olan matrisin köşegeninde $n - 1$, başka her yerinde $-1$ vardır; bu $n I - J$'dir.
2. Boyutu $n - 1$ olan $J$ matrisinin rankı 1'dir. Birler vektöründe $n - 1$ özdeğerine, toplamı 0 olan $n - 2$ bağımsız vektörde 0 özdeğerine sahiptir. Yani $n I - J$ matrisinin 1 özdeğeri bir kez ve $n$ özdeğeri $n - 2$ katlılıkla vardır; determinantı bunların çarpımı olan $n^{n-2}$'dir.
3. $12$ ayrıtını silin ve $n$ köşesinin satırını ve sütununu kullanın. Matris, $x = e_1 - e_2$ olmak üzere $M = n I - J - x x^{\mathsf T}$'dir. $x$ vektörünün toplamı 0'dır, bu yüzden $M x = (n - 2) x$ olur. $\mathbf 1$ birler vektörü $x$'e ortogonaldir, bu yüzden $M \mathbf 1 = \mathbf 1$ olur. İkisine de ortogonal vektörlerde $M$, $n I$ gibi etki eder. Yani $\det M = (n - 2) \cdot 1 \cdot n^{n-3}$. $n = 4$ için bu, @ex:tree-count-small örneğindeki gibi $8$'dir.
:::
