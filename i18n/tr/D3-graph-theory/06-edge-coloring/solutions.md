---
title: Çözümler
source: content/D3-graph-theory/06-edge-coloring/solutions.md
source_hash: "000546d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ecol-line-graphs
1. $K_{1,4}$ çizgesinin dört ayrıtı merkezi paylaşır, bu yüzden $L(K_{1,4}) = K_4$. $P_5$ çizgesinin dört ayrıtı, her ayrıtın bir sonrakiyle buluştuğu bir zincir oluşturur, bu yüzden $L(P_5) = P_4$.
2. Derecesi $d$ olan bir köşedeki ayrıtlar, $L(G)$ içinde $\binom{d}{2}$ ayrıt verir. Böylece $L(G)$'nin $3 + 3 + 1 + 1 + 1 = 9$ ayrıtı vardır.
3. $x$'ten çıkan yollar, $x$'te farklı ayrıtlarla başlar. Bu yüzden $L(G)$'nin hiçbir köşesi tek başına $x$'i temsil etmez. Yeni $a$ köşesi, $L(G')$ içinde tam olarak $x$'teki ayrıtlara komşudur, dolayısıyla $x$'in rolünü oynar. Aynı biçimde $b$, $y$'nin rolünü oynar.
:::

::: answer chk:ecol-konig
1. $uv$ ayrıtının henüz rengi yoktur, bu yüzden $u$'daki ayrıtların en çok $\Delta - 1$ tanesi renklidir. $\Delta$ renkten biri boştur.
2. $c(ux) = 1$ ve $c(vx) = 2$ olan $uvx$ üçgeninde, 2 rengi $u$'da, 1 rengi $v$'de boştur. $v$'den çıkan $21$-yolu $v x u$'dur ve $u$'da biter. Değişimden sonra 2 rengi $v$'de boştur ama $u$'da artık boş değildir. İki parçalılık yol köşelerinin hangi tarafta olduğunu verir ve bu, $u$'nun yol üzerinde olmadığını gösterir.
3. $Q_3$ çizgesinin köşeleri üç bitlik kelimelerdir ve her ayrıt bir biti değiştirir. Her ayrıta, değiştirdiği bitin konumunu renk olarak verin.
:::

::: answer chk:ecol-vizing
1. $uv_2$ ayrıtının rengi 2'dir ve $v_0 a_0$ ayrıtı bu rengi taşıdığı için 2 rengi $v_0$'da boş değildir.
2. $c_0$ rengi $u$'da boştur, bu yüzden $P$'nin $u$'daki ayrıtı diğer $d$ rengini taşır. Bu ayrıt $uv_{j+1}$'dir.
3. $ua$ ve $ub$ ayrıtlı $P_3$ ile $1, 2, 3$ renklerini alın. $ua$ ayrıtı 1 rengini alır. $ub$ için $ua$'nın 1 rengi $b$'de boş olduğundan yelpaze $b, a$'dır. $d = 2$ rengi $a$'da ve $u$'da boştur, bu yüzden döndürme $ub$'ye 1, $ua$'ya 2 rengini verir. $x, y, z$ köşeli $K_3$ için: $xy$ 1 alır. $xz$ için $x$'teki yelpaze $z, y$'dir ve $d = 2$ ile döndürme $c(xz) = 1$ ve $c(xy) = 2$ verir. $yz$ için $y$'deki yelpaze $z, x$'tir ve $d = 3$ ile döndürme $c(yz) = 2$ ve $c(xy) = 3$ verir. Hiçbir yol değişimi gerekmez.
:::

::: answer chk:ecol-classes
1. İkisi de birinci sınıftır. Dış döngünün köşeleri döngüsel sırayla $r_1, \dots, r_n$ olsun ve $n$ modülünde $1, \dots, n$ renklerini kullanın. $r_i$'ye giden kolun rengi $i$, $r_i r_{i+1}$ dış döngü ayrıtının rengi $i + 2$ olsun. $r_i$'de renkler $i$, $i + 1$ ve $i + 2$'dir ve $n \ge 3$ için bunlar farklıdır. Merkezde renkler $1, \dots, n$'dir.
2. $K_{2n+1}$ çizgesinin $n(2n + 1) = 2n^2 + n$ ayrıtı vardır. $n - 1$ ayrıt çıkarılınca $2n^2 + 1$ ayrıt kalır. Bu $n - 1$ ayrıtın en çok $2n - 2$ ucu vardır, bu yüzden bir köşe $2n$ derecesini korur. Yani $\Delta = 2n$ ve $2n^2 + 1 > 2n \cdot n$.
3. $K_4$'ün köşe sayısı çifttir, bu yüzden aşırı dolu değildir. Birinci sınıftır: $\{12, 34\}$, $\{13, 24\}$ ve $\{14, 23\}$ mükemmel eşlemeleri renk sınıflarıdır. Bir ayrıtının altbölüntüsü alınmış $K_4$, @fig:ecol-overfull gereğince aşırı doludur, bu yüzden ikinci sınıftır.
:::

::: answer chk:ecol-multigraphs
1. $\Delta = 5$ ile çiftlerin 2, 2 ve 3 ayrıtı vardır, toplam yedi ayrıt eder ve herhangi ikisi bir uç paylaşır. Onlara $1, \dots, 7$ renklerini verin.
2. Vizing sınırı $6 + 2 = 8$, Shannon sınırı 9 verir. Vizing sınırı daha iyidir.
3. Kőnig'in ispatı yalnızca her köşede boş olan renkleri ve iki renkli yolları kullanır ve bunlar paralel ayrıtlarla da işler. Bir yelpaze $uv_i$ ayrıtının renginden söz eder ve bu rengi $uv_{i-1}$'e taşır. Paralel ayrıtlarda $uv_i$ tek bir ayrıt değildir ve renk, $u$'dan $v_{i-1}$'e giden başka bir ayrıtta zaten bulunabilir.
:::

::: answer chk:ecol-tait
1. $10 + 11 = 01$. Ayrıca $01 + 10 = 11$ ve $11 + 11 = 00$.
2. $1, 2, 3, 4$ köşeli $K_4$ için, @chk:ecol-classes cevabındaki üç mükemmel eşlemeyi renk sınıfı olarak kullanın. $Q_3$ için @chk:ecol-konig cevabındaki boyamayı kullanın.
3. $G$'nin bir köşesindeki üç ayrıt $01$, $10$ ve $11$ renklerini taşır. Bunlardan ikisinin, $10$ ve $11$'in, ilk biti 1'dir.
:::

## Alıştırmalar

::: solution exr:ecol-small
$C_n$ döngü çizgesi için çift $n$'de $\chi' = 2$ olur, renkler dönüşümlü verilir. $n$ tek sayı ise köşe sayısı tek sayı olan düzenli bir çizge olduğu için $\chi' = 3$ olur. Yıldız için $\chi'(K_{1,n}) = n$ olur, çünkü bütün ayrıtlar merkezde buluşur. $K_{2,3}$ için @thm:ecol-konig gereğince $\chi' = 3$. Prizmanın $a b c c' b' a' a$ Hamilton döngüsü vardır. Bu döngünün ayrıtlarına sırayla 1 ve 2 renkleri verilir, diğer $ac$, $bb'$ ve $a'c'$ ayrıtları 3 rengiyle bir mükemmel eşleme oluşturur. Yani $\chi' = 3$. $W_n$ tekerleği için @chk:ecol-classes cevabındaki boyamadan dolayı $\chi' = n$.
:::

::: solution exr:ecol-line-k4
1. $K_4$'ün altı ayrıtı vardır ve her ayrıt yalnızca bir başka ayrıtla, karşısındakiyle, ayrıktır. Yani $L(K_4)$, bir mükemmel eşlemesi çıkarılmış $K_6$'dır, bu da $K_{2,2,2}$'dir.
2. $ab$, $S$ içinde olsun. $S$'nin bütün ayrıtları $a$'yı ya da hepsi $b$'yi içeriyorsa işimiz biter. Aksi hâlde $S$'de $a$'yı içermeyen bir $e$ ayrıtı ve $b$'yi içermeyen bir $f$ ayrıtı vardır. $ab$ ile buluştukları için $e = bx$ ve $f = ay$ olur. Ayrıca $e$ ve $f$ bir uç paylaşır, bu yüzden $x = y$. $S$'nin başka her ayrıtı $ab$, $bx$ ve $ax$ ile buluşur, yani $a$, $b$, $x$ uçlarından ikisini içerir. Böylece $S$, $abx$ üçgenidir.
3. $L(G)$'nin bir kliği, madde 2'deki gibi bir $S$ kümesidir. Bir köşedeki ayrıtlar en çok $\Delta(G)$ eleman verir, bir üçgen ise $3 \le \Delta(G)$ verir. En büyük dereceli bir köşedeki ayrıtlar $\Delta(G)$ büyüklüğünde bir klik oluşturur.
:::

::: solution exr:ecol-k33
$a_i$'deki üç ayrıt farklı renklere sahiptir, bu yüzden $i$. satırda $1, 2, 3$ birer kez bulunur. $b_j$'deki üç ayrıt farklı renklere sahiptir, bu yüzden $j$. sütun için de aynısı geçerlidir. Tersine, bir Latin karesi aynı biçimde bir ayrıt boyaması verir. 3. mertebeden bir Latin karesi, birinci ve ikinci satırıyla belirlenir. Birinci satır $3! = 6$ sıralamadan biridir ve ikinci satır, birincinin iki devirli kaydırmasından biridir. Böylece $1, 2, 3$ renkleriyle 12 ayrıt boyaması vardır.
:::

::: solution exr:ecol-complete
1. Çift $n$ için $K_n$'nin 1-faktörizasyonunun $n - 1$ mükemmel eşlemesi vardır ve bunlar renk sınıflarını oluşturur. $n$ tek sayı ise $K_n$, köşe sayısı tek sayı olan düzenli bir çizgedir, bu yüzden @thm:ecol-overfull gereğince ikinci sınıftır ve $\chi'(K_n) = n$.
2. $K_n - e$ çizgesinin $n(n - 1)/2 - 1$ ayrıtı vardır ve $n \ge 4$ olduğundan $\Delta = n - 1$. Çizge şu koşulda aşırı doludur:
$$ \frac{n(n - 1)}{2} - 1 > (n - 1) \cdot \frac{n - 1}{2} , $$
yani $(n - 1)/2 > 1$, ya da $n > 3$. Bu yüzden tek sayı olan her $n \ge 5$ için ikinci sınıftır. $n = 3$ için $K_3 - e$, birinci sınıf olan $P_3$ yoludur.
:::

::: solution exr:ecol-cut-vertex
$G$'nin $r$ renkli bir ayrıt boyaması olsun. Her köşenin farklı renkli $r$ ayrıtı vardır, bu yüzden her renk sınıfı bir mükemmel eşlemedir. $G - v$ çizgesinin, $v$'nin hiçbir komşusunu içermeyen bileşenleri $G$'nin bileşenleridir. $v$ bir kesim köşesi olduğundan, $G - v$'nin en az iki bileşeni $v$'nin komşularını içerir. Bunlardan biri $C$ olsun ve $v$'den $C$'ye giden ayrıt sayısı $s$ olsun. Bu durumda $1 \le s \le r - 1$.

$M$ bir renk sınıfı olsun. $C$'nin köşeleri, $C$ içindeki $M$ ayrıtlarıyla ikişer ikişer ve olası bir tane $v$'den gelen $M$ ayrıtıyla örtülür. Bu yüzden $v$'deki $M$ ayrıtı $C$'ye gidiyorsa $|C|$ tek sayıdır, gitmiyorsa çift sayıdır. Birinci durum $s \ge 1$ renk için, öbür durum $r - s \ge 1$ renk için gerçekleşir. Bu bir çelişkidir.
:::

::: solution exr:ecol-petersen-line
$L(P)$'nin 15 köşesi vardır. Her $uv$ ayrıtının $d(u) + d(v) - 2 = 4$ komşusu vardır, bu yüzden $L(P)$ 4-düzenlidir ve 30 ayrıtı vardır. Petersen çizgesinde üçgen yoktur, bu yüzden @exr:ecol-line-k4 gereğince $L(P)$ içindeki klikleri tek bir köşede bulunur ve $\omega(L(P)) = 3$. @thm:ecol-line-chromatic ve @thm:ecol-petersen-class-two gereğince $\chi(L(P)) = 4$. Program da aynı sonucu verir: `LineGraph` 15 köşe ve 30 ayrıt verir. `Colorable` fonksiyonu bir ayrıt boyaması arar ve $P$ üzerinde üç renkle yanlış, dört renkle doğru verir.
:::

::: solution exr:ecol-hamiltonian-tait
Kübik bir çizgenin köşe sayısı çifttir, çünkü dereceler toplamı $3n$ çifttir. Bu yüzden Hamilton döngüsünün uzunluğu çifttir ve ayrıtlarına sırayla $01$ ve $10$ renkleri verilir. Her köşenin bir ayrıtı daha vardır, bu yüzden diğer ayrıtlar bir mükemmel eşleme oluşturur. Onlara $11$ rengini verin. Prizma için @exr:ecol-small çözümüne bakın. $Q_3$ için $000, 001, 011, 010, 110, 111, 101, 100$ döngüsü Hamilton döngüsüdür.
:::

::: solution exr:ecol-greedy-bad
Bir $uv$ ayrıtı alın. $u$'ya, yaprak olan $p_1, \dots, p_{\Delta - 1}$ komşularını ekleyin. $v$'ye $w_1, \dots, w_{\Delta - 1}$ komşularını ekleyin ve her $w_j$'ye, yaprak olan $q_{j,1}, \dots, q_{j, \Delta - 1}$ komşularını ekleyin. Bu ağacın en büyük derecesi $\Delta$'dır.

Önce $u$'dan yapraklara giden ayrıtları alın. Bunlar $1, \dots, \Delta - 1$ alır. Sonra her $w_j$'den yapraklarına giden ayrıtları alın. Bunlar da $1, \dots, \Delta - 1$ alır. Sonra $vw_1, \dots, vw_{\Delta - 1}$ ayrıtlarını bu sırayla alın. $vw_j$ sırası geldiğinde $w_j$'de $1, \dots, \Delta - 1$ renkleri, $v$'de $\Delta, \dots, \Delta + j - 2$ renkleri vardır. Böylece $vw_j$, $\Delta + j - 1$ alır. Sonunda $u$'da $1, \dots, \Delta - 1$, $v$'de $\Delta, \dots, 2\Delta - 2$ renkleri vardır, bu yüzden $uv$, $2\Delta - 1$ alır.
:::

::: solution exr:ecol-shannon-sharp
1. $\lfloor 3\Delta/2 \rfloor$ ayrıtının herhangi ikisi bir uç paylaşır, bu yüzden $\chi' \ge \lfloor 3\Delta/2 \rfloor$ ve @thm:ecol-shannon eşitliği verir. $\Delta$ tek sayı ise paralel ayrıtların en büyük sayısı $\lceil \Delta/2 \rceil = (\Delta + 1)/2$'dir.
2. $\Delta$ tek sayı ise $\Delta + \mu = (3\Delta + 1)/2$, oysa $\lfloor 3\Delta/2 \rfloor = (3\Delta - 1)/2$.
3. $\mu \le \Delta/2$ ise $\Delta + \mu \le 3\Delta/2$. Kromatik indeks bir tam sayıdır, bu yüzden $\chi' \le \lfloor 3\Delta/2 \rfloor$.
:::

::: solution exr:ecol-konig-hall
1. $X_\Delta$, $X$ içindeki derecesi $\Delta$ olan köşelerin kümesi olsun ve $S \subseteq X_\Delta$ olsun. Tam olarak $\Delta |S|$ ayrıt $S$'den başlar ve $N(S)$'de biter. $N(S)$'nin her köşesi en çok $\Delta$ ayrıtın ucudur. Bu yüzden $\Delta |S| \le \Delta |N(S)|$ ve Hall teoremi, $X_\Delta$ ile onun $Y$'ye giden ayrıtları için $M_X$'i verir. Aynı biçimde $M_Y$'yi elde ederiz.
2. Her köşe $M_X$'ten en çok bir ayrıtla ve $M_Y$'den en çok bir ayrıtla buluşur, bu yüzden bileşenler ayrıtları dönüşümlü olan yollar ve döngülerdir ve döngüler çift uzunluktadır. Bir döngüde $M_X$ ayrıtlarını alın. Bunlar döngüyü örter. $Q$ bir yol ve $z$ onun bir ucu olsun. $Q$'nun $z$'deki ayrıtı $M_X$ içindeyse $z$ hiçbir $M_Y$ ayrıtıyla buluşmaz. Bu yüzden $z$, $Y$ içindeyse derecesi $\Delta$'dan küçüktür. Aynı biçimde, uç ayrıt $M_Y$ içindeyse ve $z$, $X$ içindeyse $z$'nin derecesi $\Delta$'dan küçüktür. $Q$'nun ayrıt sayısı tek sayıysa iki uç ayrıt da aynı eşlemededir ve bu eşleme $Q$'yu örter. $Q$'nun ayrıt sayısı çiftse iki uç aynı taraftadır. Bu taraf $X$ ise $Q$ üzerindeki $M_X$ ayrıtlarını alın. Bunlar yalnızca ayrıtı $M_Y$ içinde olan ucu kaçırır ve bu ucun derecesi $\Delta$'dan küçüktür. Taraf $Y$ ise $M_Y$ ayrıtlarını alın.
3. $M$, madde 2'deki eşleme olsun. Bu durumda $G - M$ çizgesinin en büyük derecesi $\Delta - 1$'dir. Tümevarımla bu çizgenin $\Delta - 1$ renkli bir ayrıt boyaması vardır ve $M$ bir renk daha alır. $\Delta = 1$ için $G$ bir eşlemedir.
:::

::: solution exr:ecol-rotation
$1 \le i \le k$ için $uv_i$'nin eski rengi $\gamma_i$ olsun. Yalnızca $uv_0, \dots, uv_k$ ayrıtları değişir. Bu yüzden $u, v_0, \dots, v_k$ köşelerini kontrol ederiz.

$u$'da $\gamma_1, \dots, \gamma_k$ renkleri $u$'daki ayrıtlarda kalır ve $d$ eklenir. $d$ rengi $u$'da boştu, bu yüzden $u$'daki renkler hâlâ farklıdır. $0 \le i \le k - 1$ olsun. $v_i$'de yalnızca $uv_i$ ayrıtı değişir ve yeni rengi $\gamma_{i+1}$, yelpazenin tanımı gereği $v_i$'de boştu. $v_k$'de yalnızca $uv_k$ değişir ve yeni rengi $d$, $v_k$'de boştu. Böylece boyama uygundur. Rengi olan her ayrıt hâlâ renklidir ve $uv_0$ rengi $\gamma_1$'i alır.
:::

::: solution exr:ecol-parity-lemma
$M$ bir renk sınıfı olsun. Her köşe üç renkle de buluşur, bu yüzden $M$ bir mükemmel eşlemedir. $M$'nin $S$ içindeki ayrıtları $S$'nin çift sayıda köşesini örter ve $S$'nin geri kalan her köşesi, $S$'den çıkan tek bir $M$ ayrıtıyla buluşur. Bu yüzden $S$'den çıkan $M$ ayrıtlarının sayısı, $|S|$ eksi bir çift sayıdır.

$e$ bir köprü olsun ve $S$, $G - e$'nin bir bileşeninin köşe kümesi olsun. Bu durumda $S$'den çıkan tek ayrıt $e$'dir. Onun rengi bu kesimde bir kez, diğer iki renk 0 kez görünür. Bu sayıların paritesi farklıdır ve bu, alıştırmanın ilk yarısıyla çelişir.
:::

::: solution exr:ecol-petersen-parity
1. $S$'den çıkan ayrıtlar beş koldur. @exr:ecol-parity-lemma gereğince her renk tek sayıda kolda bulunur. Toplamı 5 olan üç tek sayı, bir sırayla $3$, $1$ ve $1$'dir.
2. Kolunun rengi 1 olan bir $u_i$ köşesinin 1 renkli başka ayrıtı yoktur. $u_j$ köşesinin 1 renkli bir ayrıtı vardır ve bu ayrıt dış döngü üzerindedir. Bu ayrıtın öbür ucu, kolu 1 rengini taşımayan bir dış köşedir, yani $u_k$'dir. Aynı biçimde $v_j$'deki 1 renkli ayrıt bir iç ayrıttır ve $v_k$'ye gider.
3. $u_j u_k$ ayrıtı 5 modülünde $k = j \pm 1$ verir, $v_j v_k$ ayrıtı $k = j \pm 2$ verir. İkisi birden doğru olamaz. Bu yüzden Petersen çizgesinin Tait boyaması yoktur.
:::

::: solution exr:ecol-petersen-vertex
1. $P - v$ çizgesinin 9 köşesi vardır: $v$'nin üç komşusunun derecesi 2, diğer altısının derecesi 3'tür. $P - v$ çizgesinin üç renkli bir ayrıt boyaması olduğunu varsayın. Her renk sınıfı $M$, derecesi 3 olan altı köşenin hepsini örter. Çift sayıda köşe örter, bu yüzden derecesi 2 olan üç köşeden 0 ya da 2 tanesini örter. Derecesi 2 olan her köşe üç sınıftan ikisi tarafından örtülür, bu yüzden üç sınıf toplam 6 böyle köşe örter. Dolayısıyla her sınıf bunlardan tam olarak ikisini örter ve her renk derecesi 2 olan tek bir köşede boştur. $v$'yi geri koyun ve her $vx$ ayrıtına $x$'te boş olan rengi verin. Bu üç renk farklıdır, yani bu, $P$'nin üç renkli bir ayrıt boyamasıdır ve @thm:ecol-petersen-class-two ile çelişir.
2. $H$'nin $n_H$ köşesi olsun, $n_H$ tek sayı olsun ve $H$'nin $3(n_H - 1)/2$'den çok ayrıtı olsun. $n_H = 9$ için $H$'nin 12'den çok ayrıtı olmalıdır ama $P - v$'nin 12 ayrıtı vardır. $n_H = 7$ için $H$'nin 9'dan fazla ayrıtı olmalıdır. $P$'nin yedi köşesi $15 - 9 + e$ ayrıt üretir. Burada $e \le 2$, diğer üç köşe arasındaki ayrıt sayısıdır, çünkü $P$'de üçgen yoktur. Yani en çok 8 ayrıt üretirler. $n_H = 5$ için $H$'nin 6'dan fazla ayrıtı olmalıdır. Beş köşeli ve 6 ayrıtlı bir çizgenin bir döngüsü vardır. Uzunluğu en çok 4 olan döngü yoksa döngünün uzunluğu 5'tir ve altıncı ayrıt onun bir kirişidir, bu da uzunluğu 3 ya da 4 olan bir döngü verir. Ama $P$'nin çevresi 5'tir. $n_H \le 3$ için $H$'nin $\Delta(H) = 3$ olması mümkün değildir.
:::

::: solution exr:ecol-konig-paper
$G$'nin tarafları $X$ ve $Y$, $G'$'nin kopya tarafları $X'$ ve $Y'$ olsun. Yeni çizgenin tarafları $X \cup Y'$ ve $Y \cup X'$'dir. $G$'nin ve $G'$'nin ayrıtları bu taraflar arasındadır, yeni her $xx'$ ya da $yy'$ ayrıtı da öyledir. Yeni bir ayrıt bir köşeyi kopyasına bağlar, bu yüzden eski bir ayrıta paralel değildir. Derecesi $\Delta$'dan küçük olan bir köşe bir ayrıt kazanır, derecesi $\Delta$ olan köşe kazanmaz. Böylece en küçük derece $\delta + 1$ olur ve en büyük derece $\Delta$ olarak kalır. Böyle $\Delta - \delta$ adımdan sonra çizge $\Delta$-düzenli, basit ve iki parçalı olur ve $G$'yi içerir.
:::

::: solution exr:ecol-misra-paper
1. İspat, yelpazenin maksimallik özelliğini yalnızca bir kez kullanır: $d$, $u$'da boş değilse $d$ renkli $uw$ ayrıtının $w$ ucu yelpazededir. Madde 1'deki yelpaze yalnızca bu durum gerçekleştiğinde ya da $d$ rengi $u$'da boş olduğunda durur.
2. Tablo, bir köşedeki bir rengin ayrıtını $O(1)$ sürede verir ve listeler boş bir rengi $O(1)$ sürede verir. Yelpaze köşeleri üzerindeki bir işaret, üyeliği $O(1)$ sürede test eder. Yelpazenin en çok $\Delta + 1 \le n$ köşesi vardır, bu yüzden $O(n)$ sürede büyür. Yolun en çok $n$ köşesi vardır ve tablo onu $O(n)$ sürede izler. Bir yol değişimi boş renkleri yalnızca yolun iki ucunda değiştirir ve her ayrıt için iki tablo elemanını değiştirir. Döndürme en çok $n$ ayrıtı değiştirir. Böylece bir adım $O(n)$ sürer ve tablolar $O(n\Delta) \le O(mn)$ sürede kurulduktan sonra algoritma $O(mn)$ sürede çalışır.
:::

::: solution exr:ecol-shannon-paper
1. $G$'nin bir kopyası $G'$'yi alın ve her $x$ köşesini kopyası $x'$'e $\Delta - d(x)$ yeni paralel ayrıtla bağlayın. Bu durumda her köşenin derecesi $\Delta$ olur ve hiçbir ilmek oluşmaz.
2. Düzenli çoklu çizge $\Delta/2$ tane 2-faktöre ayrışır. Her 2-faktör ayrık döngülerin birleşimidir ve bunların bazılarının uzunluğu 2 olabilir. Uzunluğu çift sayı olan bir döngü iki renk, uzunluğu tek sayı olan bir döngü üç renk ister. Bu yüzden her 2-faktör, yalnızca kendisine ait en çok üç renk ister ve $3\Delta/2$ renk yeter. $G$'ye kısıtlayın.
3. Derecesi tek sayı olan düzenli bir çoklu çizgenin 2-faktörizasyonu yoktur, çünkü bir 2-faktörizasyon her köşeye çift derece verir. Bu durumda yöntem $\Delta$ yerine $\Delta + 1$ ister ve $3(\Delta + 1)/2$ verir. Bu da $\lfloor 3\Delta/2 \rfloor = (3\Delta - 1)/2$'den 2 fazladır.
:::

::: solution exr:ecol-holyer-paper
1. Üç renkli bir boyama bir sertifikadır. Her ayrıt için bir rengi vardır ve $O(m)$ sürede kontrol edilebilir.
2. Kübik bir çizgenin $uv$ ayrıtının ayrıt çizgesinde $d(u) + d(v) - 2 = 4$ komşusu vardır.
3. Kübik bir $G$ çizgesi verilsin ve $L(G)$'yi polinom sürede kurun. @thm:ecol-line-chromatic gereğince, $G$'nin ancak ve ancak $L(G)$'nin üç renkli bir köşe boyaması varsa üç renkli bir ayrıt boyaması vardır. Bu yüzden 4-düzenli çizgeler için bir algoritma, @thm:ecol-holyer problemine karar verir. 4-düzenli çizgeler için problem aynı sertifika argümanıyla NP içindedir, bu yüzden NP-tamdır.
:::
