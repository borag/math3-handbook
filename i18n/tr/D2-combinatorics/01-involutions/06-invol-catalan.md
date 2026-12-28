---
title: Catalan nesneleri ve devir lemması
source: content/D2-combinatorics/01-involutions/06-invol-catalan.md
source_hash: "a7674de9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, Catalan sayılarını dört ailede buldu: ikili ağaçlar, Dyck yolları, parantezlemeler ve çokgenlerin üçgenlemeleri. $C_n = \frac{1}{n+1}\binom{2n}{n}$ formülünü iki kez ispatladı: bir kez üreteç fonksiyonla, bir kez de yansıma ilkesiyle. Bu kısım iki aile daha ekler, düzlem ağaçlarını ve kesişmeyen bölüntüleri, ve hepsini açık dönüşümlerle birbirine bağlar. Sonra Dvoretzky ve Motzkin'in devir lemmasını ispatlar; bu lemma formülün üçüncü bir ispatını ve oy sayımı teoreminin ikinci bir ispatını verir.

## Üç aile

::: definition def:invol-dyck-path (Dyck yolu)
$U$ ve $D$ harflerinden oluşan, her harften $n$ tane içeren ve her önekinde $U$ harfi sayısı $D$ harfi sayısından az olmayan bir kelimeye $n$ yarı uzunluklu bir **Dyck yolu** (Dyck path) denir. Düzlemde bir yol olarak bu kelime, $(0, 0)$ noktasından $(2n, 0)$ noktasına $U = (1, 1)$ ve $D = (1, -1)$ adımlarını kullanır ve yatay eksenin altına hiç inmez.
:::

::: lean def:invol-dyck-path
:::

Bu, @sec:catalan-numbers kısmındaki tanımdır. $2n$ uzunluğu için “$n$ yarı uzunluğu” deriz, böylece indis $C_n$ ile uyuşur. @prop:gf-dyck-count gereğince $n$ yarı uzunluklu $C_n$ tane Dyck yolu vardır.

::: definition def:invol-plane-tree (Düzlem ağacı)
Her köşenin çocuklarının soldan sağa bir sıraya konduğu bir [[rooted-tree|köklü ağaç]]a **düzlem ağacı** (plane tree) denir. Denk olarak, bir düzlem ağacı bir kök ile düzlem ağaçlarından oluşan sonlu bir $(T_1, \dots, T_k)$ listesidir, $k \ge 0$; bu ağaçlar sırayla kökün çocuklarının alt ağaçlarıdır.
:::

::: lean def:invol-plane-tree
:::

D1 bu ağaçlara sıralı ağaçlar demişti. Düzlem ağacı bir ikili ağaç değildir. Bir düzlem ağacında bir köşenin istediği sayıda çocuğu olabilir ve tek çocuk ne sol ne de sağ çocuktur. Ayrıtsız bir, tek ayrıtlı bir, iki ayrıtlı iki (bir yol ve iki çocuklu bir kök) ve üç ayrıtlı beş düzlem ağacı vardır.

::: definition def:invol-noncrossing-partition (Kesişmeyen bölüntü)
$[n]$ kümesinin bloklara bir bölüntüsünde $a$ ve $c$ bir blokta, $b$ ve $d$ başka bir blokta olacak biçimde $a < b < c < d$ sayıları yoksa bu bölüntüye **kesişmeyen bölüntü** (noncrossing partition) denir.
:::

::: lean def:invol-noncrossing-partition
:::

$1, \dots, n$ noktalarını bir çember üzerine sırayla koyun ve her bloğu, noktalarının oluşturduğu çokgen olarak çizin. O zaman bölüntü ancak ve ancak bu çokgenlerden hiçbir ikisi kesişmiyorsa kesişmeyendir. $[4]$ kümesinin 15 bölüntüsünden yalnızca $\{1, 3\}, \{2, 4\}$ kesişendir ve @fig:invol-noncrossing içindeki resim diğer 14 bölüntüyü gösterir. Kesişmeyen bölüntüleri bir aile olarak ilk kez Kreweras [@kreweras1972] inceledi.

::: figure fig:invol-noncrossing {fig=d2-invol-noncrossing width=1.0}
$[4]$ kümesinin 14 kesişmeyen bölüntüsü. $1, 2, 3, 4$ noktaları üstten başlayarak saat yönündedir. İki noktalı bir blok bir doğru parçasıdır, daha büyük bir blok gölgeli bir çokgendir. İlk satırda bir ya da iki bloklu bölüntüler, ikinci satırda üç ya da dört bloklu olanlar vardır. Her birinin altında, @thm:invol-catalan-bijections içindeki dönüşümle ona karşılık gelen Dyck yolu vardır.
:::

## Eşlemeler

@fig:invol-catalan-family içindeki resim, $n = 3$ için her aileden bir nesneyi ve onları birbirine bağlayan, sonraki teoremdeki dönüşümleri gösterir.

::: figure fig:invol-catalan-family {fig=d2-invol-catalan-family width=1.0}
$UUDUDD$ Dyck yolu ve dört başka ailedeki eşleri. Bunlar, konturu bu yol olan düzlem ağacı, ilk dönüşünden elde edilen ikili ağaç ve bu ikili ağaçtan elde edilen beşgenin üçgenlemesidir. Beşincisi $[3]$ kümesinin $\{1, 3\}, \{2\}$ kesişmeyen bölüntüsüdür.
:::

::: theorem thm:invol-catalan-bijections (Catalan aileleri arasındaki eşlemeler) {lean="none: this library has only the bijection of part 2, not the other three"}
$n \ge 0$ olsun. Aşağıdaki dönüşümlerin her biri bir eşlemedir ve her ailenin $C_n$ elemanı vardır.

1. $n$ ayrıtlı düzlem ağaçlarından $n$ yarı uzunluklu Dyck yollarına giden [kontur]{.idx} dönüşümü. Kökten başlayıp önce en soldaki alt ağaçtan aşağı inerek ağacın çevresinde dolaşın; kökten uzaklaşan her adım için $U$, geri dönen her adım için $D$ yazın.
2. $n$ yarı uzunluklu Dyck yollarından $n$ düğümlü ikili ağaçlara giden $U P_1 D P_2 \mapsto (L, R)$ dönüşümü. Burada $P_1$ ilk dönüşte biter, $L$ ve $R$ ise $P_1$ ile $P_2$'nin ikili ağaçlarıdır.
3. $n \ge 1$ için, $n$ düğümlü ikili ağaçlardan $0, 1, \dots, n + 1$ köşeli dışbükey çokgenin üçgenlemelerine giden dönüşüm. Kök, $k = \lvert L \rvert + 1$ olmak üzere $0, k, n + 1$ üçgenine gider. Sol alt ağaç $L$, $0, \dots, k$ çokgeninin üçgenlemesine, sağ alt ağaç $R$ ise $k, \dots, n + 1$ çokgeninin üçgenlemesine gider.
4. $[n]$ kümesinin kesişmeyen bölüntülerinden $n$ yarı uzunluklu Dyck yollarına giden dönüşüm. Sırayla $i = 1, 2, \dots, n$ için, $i$ sayısı $b$ elemanlı bir bloğun en küçük elemanıysa $U^b$ yazın, sonra $D$ yazın.
:::

::: proof
Madde 2 ve 3'teki dönüşümler, @prop:gf-dyck-count ve @prop:gf-triangulations içindeki ayrışımların dönüşüm olarak okunmasıdır. D1 orada ayrışımın tek olduğunu ve parçaların her seçiminin bir nesne verdiğini göstermişti, dolayısıyla bu dönüşümler birer eşlemedir.

Madde 1'deki dönüşüm. Yürüyüş her ayrıttan bir kez aşağı, bir kez yukarı geçer, bu yüzden kelimede her harften $n$ tane vardır. Bir önekten sonra yürüyüş bir köşededir ve $U$ sayısı eksi $D$ sayısı o köşenin derinliğidir, bu da hiç negatif değildir. Demek ki kelime bir Dyck yoludur. Ters dönüşüm için bir Dyck yolunu harf harf, bir kökten başlayarak okuyun. $U$ için, mevcut köşenin diğer çocuklarının sağına yeni bir çocuk ekleyin ve ona geçin. $D$ için ebeveyne geçin. Önek koşulu, $D$ harfinin hiçbir zaman kökün ebeveynini istemediğini söyler. Bu, ağacı yürüyüş sırasıyla çocuk çocuk yeniden kurar, dolayısıyla iki dönüşüm birbirinin tersidir.

Madde 4'teki dönüşüm. $1, \dots, i$ elemanları, en küçük elemanı en çok $i$ olan bloklarda yer alır. Bu yüzden $i$. $D$ harfine kadar yazılan $U$ harflerinin sayısı en az $i$'dir. Demek ki kelime bir Dyck yoludur. Dönüşümü tersine çevirmek için bir olguya ihtiyacımız var. En küçük elemanı en çok $i$ olan ve $i$'den büyük bir elemanı bulunan bir bloğa $i$. adımdan sonra açık diyelim. $i$, kendi $B$ bloğunun en küçük elemanı değilse, $B$ bloğu, $(i - 1)$. adımdan sonraki açık bloklar arasında en küçük elemanı en büyük olandır. Gerçekten, $B'$, $\min B < \min B' < i$ olan açık bir blok olsun ve $d \in B'$, $d > i$ olsun. O zaman $\min B < \min B' < i < d$ olur; $\min B$ ile $i$ $B$ içinde, $\min B'$ ve $d$ $B'$ içindedir: bu bir kesişmedir.

Dolayısıyla şu okuma dönüşümü tersine çevirir. Açık blokların ve her birinde kalan yerin bir yığınını tutun. $i$. $D$ harfinde, hemen öncesindeki $U$ harflerinin sayısı $b$ olsun. $b > 0$ ise $i$, $b$ elemanlı yeni bir blok açar ve bu blok $b > 1$ ise yığının tepesine konur. $b = 0$ ise $i$, yığının tepesindeki bloğa katılır ve blok dolunca yığından çıkar. Önek koşulu, gerektiğinde yığının boş olmamasını sağlar. Okuma $i$'yi yalnızca tepedeki bloğa koyar, bu yüzden kesişme oluşturmaz. Gerçekten, $a, i \in B$ ve $a', d \in B'$ olmak üzere $a < a' < i < d$ olsaydı, $i$ geldiğinde $d$ hâlâ eksik olduğundan $B'$ yığında $B$'nin üstünde olurdu. Böylece her Dyck yolu tek bir kesişmeyen bölüntüden gelir.

Artık dört ailenin hepsi Dyck yollarının büyüklüğündedir ve bu büyüklük @prop:gf-dyck-count gereğince $C_n$ olur.
:::

@fig:invol-plane-tree-dyck içindeki resim, beş ayrıtlı bir ağaç için madde 1'deki dönüşümü gösterir. Her ayrıt eşlenmiş bir harf çifti verir: kendi $U$ harfi ve aynı yüksekliğe geri dönen $D$ harfi.

::: figure fig:invol-plane-tree-dyck {fig=d2-invol-plane-tree-dyck width=0.9}
Beş ayrıtlı bir düzlem ağacı ve konturu $UUDUDDUUDD$. Her ayrıtın üzerinde iki adımının, yani aşağı iniş ve geri dönüş adımlarının numaraları yazılıdır; ayrıtın rengi bu iki adımın yoldaki rengidir.
:::

`examples/D2/involution` içindeki `DyckToNC` fonksiyonu, madde 4'teki dönüşümün yığın okumasıdır. Testi, tüm $n \le 10$ için düzlem ağaçları, Dyck yolları ve kesişmeyen bölüntüler arasındaki dönüşümlerin birbirinin tersi olduğunu kontrol eder. $n \le 9$ için ayrıca kesişmeyen bölüntüleri, $[n]$ kümesinin bütün bölüntüleri üzerinde yapılan bir taramayla karşılaştırır.

## Devir lemması

Catalan formülünün üçüncü ispatı, kelimeleri döndürmelerine göre sayar. $x = (x_1, \dots, x_N)$ tam sayılardan oluşan bir dizi olsun; bu sayılara adım diyoruz. Dizinin [kısmi toplam]{.idx}ları, $s_0 = 0$ olmak üzere $s_j = x_1 + \dots + x_j$ sayılarıdır. $0 \le r < N$ için $x$'in $r$ kadar [döndürme]{.idx}si $(x_{r+1}, \dots, x_N, x_1, \dots, x_r)$ dizisidir. Bir döndürmenin bütün $s_1, \dots, s_N$ kısmi toplamları pozitifse ona iyi diyelim. İyi döndürmeleri sayan sonuca **devir lemması** (cycle lemma) denir.

::: theorem thm:invol-cycle-lemma (Devir lemması) {lean="none: a long combinatorial proof on rotations"}
$x_1, \dots, x_N$ tam sayılar olsun. Her $i$ için $x_i \le 1$ ve $k = x_1 + \dots + x_N \ge 1$ olsun. O zaman $x$'in $N$ döndürmesinden tam $k$ tanesi iyidir.
:::

::: proof
$x$'i her $j$ tam sayısı için $x_{j+N} = x_j$ koyarak periyodik olarak genişletin. Kısmi toplamları da her $j$ tam sayısı için $s_j - s_{j-1} = x_j$ ve $s_0 = 0$ ile genişletin. O zaman $s_{j+N} = s_j + k$ olur. $r$ kadar döndürmenin kısmi toplamları $s_{r+1} - s_r, \dots, s_{r+N} - s_r$ sayılarıdır. $s_{j+N} > s_j$ olduğundan, $r$ kadar döndürme ancak ve ancak şu koşul sağlanıyorsa iyidir:
$$ s_j > s_r \qquad \text{şu tam sayıların her biri için: } j > r . $$ {#eq:invol-good-index}
@eq:invol-good-index koşulunu sağlayan her $r$ tam sayısına iyi indis diyelim. O zaman $r$ ancak ve ancak $r + N$ iyi ise iyidir.

$j \to \infty$ iken $s_j$ toplamları $+\infty$'a, $j \to -\infty$ iken $-\infty$'a ıraksar. Bu yüzden her $v$ tam sayısı için $\{ j : s_j \le v \}$ kümesi boş değildir ve en büyük bir $r(v)$ elemanı vardır. O zaman her adım en çok 1 olduğundan $s_{r(v)} \le v < s_{r(v)+1} \le s_{r(v)} + 1$ olur. Demek ki $s_{r(v)} = v$ ve sonraki her toplam $v$'yi aştığından $r(v)$ iyi bir indistir. Tersine, iyi bir $r$ indisi, $s_j \le s_r$ sağlayan en büyük $j$'dir, yani $r = r(s_r)$. Böylece $v \mapsto r(v)$, tam sayılardan iyi indislere giden artan bir eşlemedir. $s_{j+N} = s_j + k$ olduğundan $r(v + k) = r(v) + N$ olur. Dolayısıyla $0, 1, \dots, N - 1$ indisleri arasında tam olarak $k$ iyi indis vardır: bunlar $k$ ardışık $v$ tam sayısı için $r(v)$ değerleridir.
:::

Lemma Dvoretzky ve Motzkin'e [@dvoretzky1947] uzanır. Raney 1960'ta kuvvet serilerinin bileşke tersi üzerine bir makalede onun bir biçimini ispatladı [@raney1960]. @fig:invol-cycle-lemma içindeki resim, $N = 7$ ve $k = 1$ için adımları $\pm 1$ olan durumu gösterir.

::: figure fig:invol-cycle-lemma {fig=d2-invol-cycle-lemma width=1.0}
$U = +1$ ve $D = -1$ olmak üzere $UDDUUDU$ kelimesinin yedi döndürmesi. Her yürüyüş gri eksenden başlar ve 1 yüksekliğinde biter. Yalnızca renkli $UUDUUDD$ döndürmesi başlangıçtan sonra eksenin üstünde kalır; $k = 1$ için devir lemmasının öngördüğü de budur.
:::

İspat bir algoritma verir. $s_r$ sonraki bütün toplamlardan küçükse $r$ iyidir ve $0 \le r < N$ için, periyodiklik nedeniyle, $s_{2N}$ toplamına kadar olan sonraki toplamlara bakmak yeter.

::: algorithm alg:invol-cycle-lemma (İyi döndürmeler)
1. girdi: her biri en çok 1 olan ve toplamı pozitif olan $x_1, \dots, x_N$ tam sayıları
2. $s_0 = 0$ ve $s_j = s_{j-1} + x_{((j-1) \bmod N) + 1}$ olacak biçimde $s_0, s_1, \dots, s_{2N}$ değerlerini hesaplayın
3. $\mu \leftarrow s_{2N}$
4. $r = 2N - 1, 2N - 2, \dots, 0$ için:
5. | $r < N$ ve $s_r < \mu$ ise: $r$'yi iyi olarak kaydedin
6. | $\mu \leftarrow \min(\mu, s_r)$
7. kaydedilen $r$ değerlerini döndürün
:::

Döngü her seferinde sabit işle $2N$ kez çalışır, bu yüzden algoritma $O(N)$ zaman alır. `GoodShifts` Go fonksiyonu bu algoritmayı izler. Testi, $a \le 9$ tane $+1$ ve $b < a$ tane $-1$ harfi içeren bütün kelimelerde ve başka adımlı bir kelimede $k$ sayısını kontrol eder.

```go file=examples/D2/involution/involution.go region=cycle-lemma
s := make([]int, 2*n+1) // s[j] = x[0] + ... + x[j-1], over two periods
for j := 0; j < 2*n; j++ {
    s[j+1] = s[j] + x[j%n]
}
min := s[2*n] // the least partial sum after the current place
var good []int
for r := 2*n - 1; r >= 0; r-- {
    if r < n && s[r] < min {
        good = append(good, r)
    }
    if s[r] < min {
        min = s[r]
    }
}
```

## İki sonuç

::: corollary cor:invol-catalan-third-proof (Catalan formülünün üçüncü ispatı)
$n \ge 0$ için $n$ yarı uzunluklu Dyck yollarının sayısı şudur:
$$ C_n = \frac{1}{2n + 1} \binom{2n + 1}{n} = \frac{1}{n + 1} \binom{2n}{n} . $$
:::

::: proof
$W$, $n + 1$ tane $U = +1$ ve $n$ tane $D = -1$ harfi içeren kelimelerin kümesi olsun. Böylece $\lvert W \rvert = \binom{2n+1}{n}$ olur ve her kelimenin toplamı 1'dir. $w \in W$, $0 \le r \le 2n$ ve $w$'nin $r$ kadar döndürmesi iyi olacak biçimdeki $(w, r)$ çiftlerini sayın. $k = 1$ için devir lemması gereğince her $w$ için böyle tek bir $r$ vardır, yani $\binom{2n+1}{n}$ çift vardır. Öte yandan, iyi bir $g$ kelimesi, $r$'nin $2n + 1$ değerinin her biri için tek bir kelimenin, yani $g$'nin $2n + 1 - r$ kadar döndürmesinin, $r$ kadar döndürmesidir. Dolayısıyla iyi kelimelerin sayısı $\binom{2n+1}{n}/(2n + 1)$ olur.

İyi bir kelime $U$ ile başlar ve geri kalanı en az 1 yüksekliğinde kalıp 1 yüksekliğinde biter. Yani iyi kelimeler, $P$ bir $n$ yarı uzunluklu Dyck yolu olmak üzere $UP$ kelimeleridir. Son olarak $\frac{1}{2n+1}\binom{2n+1}{n} = \frac{(2n)!}{n!\,(n+1)!} = \frac{1}{n+1}\binom{2n}{n}$ olur.
:::

::: lean cor:invol-catalan-third-proof
:::

$a$ tane $+1$ ve $b$ tane $-1$ harfiyle yapılan aynı sayım, D1'deki [[ballot-problem|oy sayımı teoremi]]ni yeniden verir.

::: corollary cor:invol-ballot (Devir lemmasıyla oy sayımı teoremi) {lean="none: rests on the cycle lemma"}
$a > b \ge 0$ olsun. $a$ tane $+1$ ve $b$ tane $-1$ harfi içeren $\binom{a+b}{a}$ kelimeden tam olarak $\frac{a - b}{a + b}\binom{a+b}{a}$ tanesinin bütün kısmi toplamları pozitiftir.
:::

::: proof
Her kelimenin toplamı $k = a - b \ge 1$ olur. $(w, r)$ çiftlerini son ispattaki gibi sayın. Her $w$ kelimesinin tam olarak $a - b$ iyi döndürmesi vardır, bu da $(a - b)\binom{a+b}{a}$ çift verir. Her iyi kelime, her $r$ için bir tane olmak üzere $a + b$ çiftten doğar. Bölün.
:::

Bu, @thm:ballot teoremidir: bütün kısmi toplamları pozitif olan bir kelime, $A$ adayının her oydan sonra önde olduğu bir sayım sırasıdır. D1'in ispatı yansıma ilkesini kullanmıştı. Devir lemması yansımanın yerine bir döndürme koyar ve her adım en çok 1 olduğu sürece $\pm 1$ dışındaki adımlara da uygulanır. Bölüm 12 bu serbestliği, çocuk sayısı herhangi bir sayı olan ağaçları saymak için kullanır.

::: check chk:invol-catalan
1. Yığın okumasıyla, $[4]$ kümesinin, Dyck yolu $UUDUDDUD$ olan kesişmeyen bölüntüsünü bulun.
2. $DUUDUDU$ kelimesinin iyi döndürmesini ve konturu bu döndürmenin ilk harfi atılmış hâli olan düzlem ağacını bulun.
:::
