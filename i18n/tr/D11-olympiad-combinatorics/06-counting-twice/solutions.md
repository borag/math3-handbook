---
title: Çözümler
source: content/D11-olympiad-combinatorics/06-counting-twice/solutions.md
source_hash: "73559272"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dbc-twice
1. (öğrenci, öğrencinin kulübü) ikililerini sayın. Öğrencilere göre $30 \cdot 4 = 120$, kulüplere göre $8c$ ikili vardır, yani $c = 15$ kulüp vardır. Bir kulüpte 7 üye varsa $7c = 120$ denkleminin tam sayı çözümü yoktur, bu yüzden bu durum imkânsızdır.
2. Üçüncü denklem $r = \lambda (n - 1)/(k - 1) = 6/2 = 3$ verir, birinci denklem de $m = nr/k = 21/3 = 7$ verir. Fano düzleminde 7 doğru vardır ve her nokta bunların 3'ü üzerindedir.
3. $(1, 1)$ yönündeki doğru $\{(0, 0), (1, 1), (2, 2)\}$, $(1, 2)$ yönündeki doğru $\{(0, 0), (1, 2), (2, 1)\}$ kümesidir. $(0, 0)$ noktasının satırı ve sütunuyla birlikte ondan dört doğru geçer. Bu, @ex:dbc-grid içindeki $r = 4$ değeridir.
:::

::: answer chk:dbc-pairs
1. Dokuz noktanın $\binom{9}{2} = 36$ ikilisi vardır ve seçilen her küme bunlardan 3 tanesini kullanır, bu yüzden $3m \le 36$ ve $m \le 12$. @ex:dbc-grid içindeki 12 doğru sınıra ulaşır.
2. $x = 0, 1, \dots, 7$ için değerler $21, 15, 11, 9, 9, 11, 15, 21$'dir. En küçük değer $9 = 3^2$'dir ve $x = 3$ ile $x = 4$ için elde edilir.
3. @fig:dbc-judges içindeki gölgeli hücreleri okuyun. $J_1$ ile olan ikililer, $J_2$, $J_3$, $J_4$ ve $J_5$ için sırasıyla 3, 4, 4 ve 4 yarışmacıda uyuşur. $J_2 J_3$, $J_2 J_4$ ve $J_2 J_5$ ikilileri 3, 3 ve 1 yarışmacıda uyuşur. $J_3 J_4$, $J_3 J_5$ ve $J_4 J_5$ ikilileri 2, 4 ve 4 yarışmacıda uyuşur. Toplam $32$'dir ve en büyük değer $k = 4$'tür.
:::

::: answer chk:dbc-weights
1. Özdeşlik permütasyonunun 4 sabit noktası vardır. Tam 3 sabit noktalı bir permütasyon dördüncü sayıyı da sabit tutmak zorunda kalır, yani $p_4(3) = 0$. 6 transpozisyonun 2 sabit noktası vardır. Uzunluğu 3 olan 8 devrin 1 sabit noktası vardır. Kalan 9 permütasyonun, yani iki transpozisyonun 3 çarpımının ve uzunluğu 4 olan 6 devrin hiç sabit noktası yoktur. Böylece değerler $9, 8, 6, 0, 1$ olur, toplamları 24'tür ve $\sum_k k \, p_4(k) = 8 + 12 + 0 + 4 = 24 = 4!$.
2. $p_4(2) = \binom{4}{2} D_2 = 6 \cdot 1 = 6$, çünkü iki sayının tek düzensiz sıralaması, ikisinin yerini değiştirendir.
3. $\{1, 2, 3\}$ kümesinin devirli sıralaması $2! = 2$ yolla, $\{4, 5, 6\}$ kümesinin herhangi bir permütasyonu $3! = 6$ yolla seçilir. Böylece $12$ permütasyon vardır.
:::

::: answer chk:dbc-graphs
1. Orta köşelere göre: 8 köşenin her birinin $\binom{3}{2} = 3$ kirazı vardır, yani 24. Uç köşelere göre: küpün aralarındaki uzaklık 2 olan iki köşesinin sözcükleri iki yerde farklıdır. Bu köşelerin 2 ortak komşusu vardır: her birinden bu yerlerin birinde farklı olan iki sözcük. Her köşenin uzaklığı 2 olan 3 köşesi vardır, bu yüzden böyle $8 \cdot 3/2 = 12$ ikili vardır ve $12 \cdot 2 = 24$ bulunur. Komşu ikililerin ve uzaklığı 3 olan ikililerin ortak komşusu yoktur.
2. Orta köşelere göre $5 \binom{2}{2} = 5$. Uç köşelere göre, döngü boyunca uzaklığı 2 olan 5 ikilinin her birinin bir ortak komşusu vardır. Diğer 5 ikili komşudur ve ortak komşuları yoktur.
3. Sınır $\frac54 (1 + \sqrt{17}) \approx 6.4$ olur, yani en çok 6 ayrıt vardır. Bir ortak köşesi olan iki üçgenin 5 köşesi ve 6 ayrıtı vardır. Herhangi iki köşenin en çok bir ortak komşusu vardır, bu yüzden 4 uzunluğunda döngü yoktur.
:::

::: answer chk:dbc-families
1. $k$. düzey $\binom{4}{k}$ küme içerir ve her küme $k! \, (4 - k)!$ zincirin üzerindedir. Böylece düzeyin kümeleri toplamda $\binom{4}{k} k! \, (4 - k)! = 4! = 24$ zincirin üzerindedir. Bir düzey bir antizincirdir ve her zincir onun tek bir kümesinden geçer.
2. Her sıralamayı 1'den başlatırsak altı devirli sıralama $1234$, $1243$, $1324$, $1342$, $1423$, $1432$ olur. $\{1, 2\}$ ikilisi $1234$, $1243$, $1342$ ve $1432$ sıralamalarında bir yaydır, yani çemberde 1 ile 2 komşudur. Bu 4 sıralamadır ve $2! \, 2! = 4$.
3. $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ kümeleri ikişer ikişer kesişir ve hiçbir eleman üçünde birden yer almaz. Burada $n = 2k$'dir ve ailenin $\binom{3}{1} = 3$ kümesi vardır, bu da bir yıldızın büyüklüğüdür.
:::

## Alıştırmalar

::: solution exr:dbc-table
(a) Tablo, $n = 9$, $k = 3$ ve $\lambda = 1$ olan bir sistemin geliş matrisidir. @prop:dbc-design içindeki üçüncü denkleme göre $r = \lambda (n - 1)/(k - 1) = 4$. Doğrudan: bir $p$ sütunu seçin. Diğer 8 sütunun her biri $p$ ile tek bir satır paylaşır ve $p$ sütununda 1 olan her satır bunlardan 2'sine hizmet eder, bu yüzden böyle $8/2 = 4$ satır vardır.

(b) $(x, y)$ noktasını $3x + y$ olarak numaralandırın. Satırlar şu doğrulardır: $\{0, 1, 2\}$, $\{3, 4, 5\}$, $\{6, 7, 8\}$ ($x$ sabit), $\{0, 3, 6\}$, $\{1, 4, 7\}$, $\{2, 5, 8\}$ ($y$ sabit), $\{0, 4, 8\}$, $\{1, 5, 6\}$, $\{2, 3, 7\}$ ($(1, 1)$ yönü) ve $\{0, 5, 7\}$, $\{1, 3, 8\}$, $\{2, 4, 6\}$ ($(1, 2)$ yönü). Her satırda üç noktasına 1 yazın. examples/D11/doublecount içindeki `TestGrid` testi aynı tabloyu kurar ve her sütun ikilisinin tek bir satır paylaştığını kontrol eder.
:::

::: solution exr:dbc-sum-sizes
(a) Kümelere göre $A$, $\lvert A \rvert$ ikili verir. Elemanlara göre $i$ elemanı, $\{i\}$ ile diğer $n - 1$ elemanın herhangi bir alt kümesinin birleşimi olan $2^{n-1}$ alt kümede yer alır. Böylece toplam $n \, 2^{n-1}$ olur.

(b) $i \ne j$ olan ve ikisi de $A$ içinde bulunan $(A, \{i, j\})$ ikililerini sayın. Kümelere göre $A$, $\binom{\lvert A \rvert}{2}$ ikili verir. İkililere göre $\binom{n}{2}$ ikilinin her biri $2^{n-2}$ alt kümede yer alır. $n = 3$ için sekiz alt kümenin büyüklükleri $0, 1, 1, 1, 2, 2, 2, 3$'tür ve toplamları $12 = 3 \cdot 4$'tür. $\binom{\lvert A \rvert}{2}$ değerlerinin toplamı $1 + 1 + 1 + 3 = 6 = 3 \cdot 2$'dir.
:::

::: solution exr:dbc-k33
(a) Orta köşelere göre, derecesi 3 olan 6 köşe $6 \cdot 3 = 18$ kiraz verir. Uç köşelere göre, aynı taraftaki iki köşenin ortak komşuları öbür taraftaki 3 köşedir ve böyle $2 \binom{3}{2} = 6$ ikili vardır, bu da 18 eder. Farklı taraflardaki iki köşenin ortak komşusu yoktur.

(b) Bir kirazın uçları komşu değildir, çünkü Petersen çizgesinde üçgen yoktur. Bu yüzden 30 kirazın uçları, komşu olmayan 30 ikilinin arasındadır. Hiçbir ikili iki kirazın ucu olmaz, çünkü bu 4 uzunluğunda bir döngü oluştururdu. Böylece 30 ikilinin her biri tek bir kirazın ucudur ve tek bir ortak komşusu vardır.
:::

::: solution exr:dbc-triangles
(a) (üçgen, üçgenin ayrıtı) ikililerini sayın. Üçgenlere göre $3T$ ikili vardır. Bir $uv$ ayrıtı, $u$ ile $v$'nin her ortak komşusu $w$ için, yani $uvw$ üçgeni için, bir üçgende yer alır.

(b) $K_4$ çizgesinde 6 ayrıtın her birinin 2 ortak komşusu vardır, yani toplam 12'dir ve $K_4$'ün $T = 4$ üçgeni vardır. @fig:dbc-cherries içindeki çizgede $01$, $12$, $23$ ve $03$ ayrıtlarının her birinin bir ortak komşusu, $02$ ayrıtının iki ortak komşusu (1 ve 3) vardır, diğer dört ayrıtın yoktur. Toplam 6'dır ve çizgenin $012$ ile $023$ olmak üzere iki üçgeni vardır.
:::

::: solution exr:dbc-judges-small
(a) @prop:dbc-judges önermesinde $b = 3$ ve $a = 4$ alırsak $k \ge 4 \cdot 2/6 = \frac43$ olur ve $k$ bir tam sayıdır, bu yüzden $k \ge 2$.

(b) Dört yarışmacıya $J_1, J_2, J_3$ jüri üyelerinden (G, G, K), (G, K, G), (K, G, G) ve (G, K, K) değerlendirmelerini verin. $J_1 J_2$ ikilisi yalnızca birinci yarışmacıda, $J_1 J_3$ ikilisi yalnızca ikinci yarışmacıda, $J_2 J_3$ ikilisi üçüncü ve dördüncü yarışmacıda uyuşur. Böylece $k = 2$.
:::

::: solution exr:dbc-chains-between
(a) Zincir önce 1'i ekler, sonra 2 ile 3'ü bir sırayla, sonra 4 ile 5'i bir sırayla ekler. Bu $1! \cdot 2! \cdot 2! = 4$ zincir verir.

(b) Bir maksimal zincir, $n$ elemanın bir sıralamasıdır. Bu zincir, ancak ve ancak önce $A$'nın elemanları, sonra $B \setminus A$'nın elemanları, sonra geri kalanlar geliyorsa $A$ ve $B$'den geçer. Üç blok sırasıyla $\lvert A \rvert!$, $(\lvert B \rvert - \lvert A \rvert)!$ ve $(n - \lvert B \rvert)!$ yolla sıralanabilir.
:::

::: solution exr:dbc-cycles-four
Özdeşlik permütasyonunun 4 devri vardır. 6 transpozisyonun her birinin 3 devri vardır. Uzunluğu 3 olan 8 devrin ve iki transpozisyonun 3 çarpımının her birinin 2 devri vardır. Uzunluğu 4 olan 6 devrin her birinin 1 devri vardır. Permütasyonların sayıları $1 + 6 + 11 + 6 = 24$'tür ve devirlerin sayısı $4 + 18 + 22 + 6 = 50$'dir. Ayrıca $24 \bigl( 1 + \frac12 + \frac13 + \frac14 \bigr) = 24 + 12 + 8 + 6 = 50$.
:::

::: solution exr:dbc-second-moment
(a) Permütasyonlara göre, $k$ sabit noktalı bir permütasyon, birbirinden farklı sabit noktalardan oluşan $(i, j)$ sıralı ikililerinden $k(k - 1)$ tane verir. İkililere göre, hem $i$'yi hem $j$'yi sabit tutan permütasyonlar, diğer sayıların $(n - 2)!$ permütasyonudur ve $n(n - 1)$ sıralı ikili vardır. Böylece sayı $n(n - 1)(n - 2)! = n!$ olur.

(b) (a) ve @prop:dbc-fixed-points gereğince $\sum_k k^2 p_n(k) = \sum_k k(k - 1) p_n(k) + \sum_k k \, p_n(k) = n! + n! = 2 \cdot n!$. $n!$'e bölün: $\mathbb{E}[X^2] = 2$ ve $\mathbb{E}[X] = 1$, yani varyans $2 - 1 = 1$'dir.
:::

::: solution exr:dbc-steiner
Burada $k = 3$ ve $\lambda = 1$. @prop:dbc-design içindeki üçüncü denklem $r = (n - 1)/2$ verir, yani $n$ tek sayıdır. İkincisi $m = \binom{n}{2}/3 = n(n - 1)/6$ verir, yani 3, $n(n - 1)$'i böler ve $n$ sayısı 3'e bölündüğünde kalan 0 ya da 1'dir. 3'e bölündüğünde kalanı 0 ya da 1 olan tek sayılar, 6'ya bölündüğünde 3 ya da 1 kalanını verir. Fano düzleminde $n = 7$'dir ve @ex:dbc-grid içindeki ızgarada $n = 9$'dur.
:::

::: solution exr:dbc-inversions
$\sigma'$, $\sigma$'nın değerlerini ters sırada listelesin: $\sigma'(i) = \sigma(n + 1 - i)$. $\sigma \mapsto \sigma'$ dönüşümü birebir eşlemedir ve kendi tersidir. Bir konum ikilisi, $\sigma$ ve $\sigma'$ permütasyonlarından tek birinin inversiyonudur, bu yüzden $\operatorname{inv}(\sigma) + \operatorname{inv}(\sigma') = \binom{n}{2}$. Bütün $\sigma$'lar üzerinden toplamak her permütasyonu iki kez sayar, yani $2 \sum_\sigma \operatorname{inv}(\sigma) = n! \binom{n}{2}$ ve ortalama $\frac12 \binom{n}{2} = n(n - 1)/4$ olur.

Tablo diliyle: satırlar permütasyonlardır, sütunlar $i < j$ olan $\binom{n}{2}$ ikilidir ve bir hücre, ikili bir inversiyon ise 1 içerir. $\sigma(i)$ ile $\sigma(j)$ değerlerinin yer değiştirmesi, her sütunun $n!/2$ tane 1 içerdiğini gösterir.
:::

::: solution exr:dbc-mantel-sharp
(a) @ex:dbc-mantel gereğince $e \le n^2/4$. $n$ tek sayıysa $n^2/4$ bir tam sayı değildir ve altındaki en büyük tam sayı $(n^2 - 1)/4$'tür.

(b) Köşeleri $\lfloor n/2 \rfloor$ ve $\lceil n/2 \rceil$ büyüklüğünde iki parçaya ayırın ve bir parçanın her köşesini öbür parçanın her köşesine bağlayın. Çizge iki parçalıdır, bu yüzden üçgeni yoktur ve $\lfloor n/2 \rfloor \lceil n/2 \rceil = \lfloor n^2/4 \rfloor$ ayrıtı vardır.

(c) $e = n^2/4$ eşitliği $\sum_v \deg(v)^2 = (\sum_v \deg(v))^2/n$ ister. @lem:dbc-convex gereğince bu yalnızca bütün dereceler eşit olduğunda geçerlidir, yani her derece $2e/n = n/2$'dir.
:::

::: solution exr:dbc-ekr-star
(a) Yıldızın her kümesi 1'i içerir, bu yüzden yıldızın herhangi iki kümesi kesişir. Kümeler, $\{1\}$ ile diğer $n - 1$ elemanın bir $(k - 1)$-alt kümesinin birleşimidir, yani bunlardan $\binom{n-1}{k-1}$ tane vardır.

(b) İki ayrık $k$-küme için $2k$ farklı eleman gerekir, bu da $n$'den fazladır, yani herhangi iki $k$-küme kesişir. Bunlardan $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ tane vardır ve $k \le n - 1$ olduğundan $\binom{n-1}{k} \ge 1$.

(c) $n = 2k$ için iki $k$-küme, ancak ve ancak her biri ötekinin tümleyeniyse ayrıktır. Bu yüzden (küme, tümleyen) ikililerinin her birinden bir küme içeren her aile kesişendir ve $\frac12 \binom{2k}{k} = \binom{2k-1}{k-1}$ kümesi vardır. 1'in yıldızını alın ve $\{1, \dots, k\}$ kümesini tümleyeni $\{k + 1, \dots, 2k\}$ ile değiştirin. $k \ge 2$ için hiçbir eleman bütün kümelerde yer almaz, yani aile bir yıldız değildir.
:::

::: solution exr:dbc-intersecting-all
Her alt kümeyi tümleyeniyle eşleyin. Bu, $2^n$ alt kümeyi $2^{n-1}$ ikiliye ayırır. Bir küme ile tümleyeni kesişmez, bu yüzden kesişen bir aile her ikiliden en çok bir küme içerir. 1'i içeren bütün alt kümelerin ailesi kesişendir ve $2^{n-1}$ kümesi vardır.
:::

::: solution exr:dbc-tournament
Bir üçlüde üç maç, üç oyuncuya üçlü içinde $0 + 1 + 2$ ya da $1 + 1 + 1$ galibiyet verir, çünkü galibiyetler toplamda 3 eder ve olası listeler $(2, 1, 0)$ ile $(1, 1, 1)$'dir. Yani devirli olmayan bir üçlüde öbür ikisini yenen tek bir oyuncu vardır. ($v$, $v$'nin öbür ikisini yendiği üçlü) ikililerini sayın. Oyunculara göre $v$, yendiği her oyuncu ikilisi için böyle bir oyuncudur, yani sayı $\sum_v \binom{s_v}{2}$ olur. Üçlülere göre devirli olmayan her üçlü bir kez sayılır, devirli bir üçlü hiç sayılmaz. Böylece devirli olmayan üçlüler $\sum_v \binom{s_v}{2}$ tanedir ve $\binom{n}{3}$ üçlünün geri kalanı devirlidir.
:::

::: solution exr:dbc-random-judges
Sınır $k \ge a(b - 1)/(2b) = 20 \cdot 4/10 = 8$'dir. 10 000 rastgele tablonun bir denemesinde $k$'nin en küçük değeri 10 ve ortalaması yaklaşık $13.4$ çıktı, yani rastgele tablolar sınırın hayli üstünde kalır. Sayılarınız rastgele seçimlere bağlıdır ama yakın olmalıdır.

Beş jüri üyesinden tam ikisinin “geçti” dediği on sütun, her jüri üyesi ikilisine 4 uyuşma verir: ikisinin de “geçti” dediği 1 sütun ve ikisinin de “kaldı” dediği $\binom{3}{2} = 3$ sütun. Bu on sütunun iki kopyası, $a = 20$ ve $k = 8$ olan, sınıra ulaşan bir tablo yapar. Bu tabloda her sütunun $\binom{2}{2} + \binom{3}{2} = 4 = m^2$ uyuşan ikilisi vardır ve her jüri üyesi ikilisinin uyuşma sayısı aynıdır, bu yüzden ispattaki iki eşitsizlik de eşitliktir.
:::

::: solution exr:dbc-imo1989
$S$'nin her $P$ noktası için, merkezi $P$ olan ve $S$'nin en az $k$ noktasından geçen bir çember seçin. $A \ne B$ noktalarının, $S$'nin $P$ için seçilen çember üzerindeki noktaları olduğu $(P, \{A, B\})$ üçlülerini sayın.

Merkezlere göre: her $P$ en az $\binom{k}{2}$ ikili verir, yani en az $n \binom{k}{2}$ üçlü vardır.

İkililere göre: $A$ ile $B$ merkezi $P$ olan bir çember üzerindeyse $PA = PB$ olur ve $P$, $AB$'nin orta dikmesi üzerindedir. $S$'nin hiçbir üç noktası doğrusal olmadığından bu doğru $S$'nin en çok iki noktasını içerir. Böylece $\binom{n}{2}$ ikilinin her biri en çok 2 üçlü verir.

İkisini birleştirirsek $n \binom{k}{2} \le 2 \binom{n}{2}$ olur, yani $k(k - 1) \le 2(n - 1)$. Böylece $k^2 - k - 2(n - 1) \le 0$ ve
$$ k \le \frac12 + \sqrt{\frac14 + 2n - 2} < \frac12 + \sqrt{2n} . $$
:::

::: solution exr:dbc-sperner
(a) $0 \le k \le n$ için $\binom{n}{k} \le \binom{n}{\lfloor n/2 \rfloor}$. Bu yüzden @thm:dbc-lym içindeki her terim en az $1/\binom{n}{\lfloor n/2 \rfloor}$'dir ve $\lvert \mathcal{F} \rvert / \binom{n}{\lfloor n/2 \rfloor} \le 1$.

(b) Çift $n$ için $k \ne n/2$ olduğunda $\binom{n}{k} < \binom{n}{n/2}$. $\lvert \mathcal{F} \rvert = \binom{n}{n/2}$ ise ve $\mathcal{F}$'nin bir kümesinin büyüklüğü $n/2$'den farklı olsaydı, onun terimi $1/\binom{n}{n/2}$'yi, toplam da 1'i aşardı. Bu yüzden bütün kümelerin büyüklüğü $n/2$'dir ve bunlardan $\binom{n}{n/2}$ tane vardır, yani $\mathcal{F}$ bütün düzeydir.

(c) Büyüklüğü 1 olan düzey $\{1\}, \{2\}, \{3\}$ ve büyüklüğü 2 olan düzey $\{1, 2\}, \{1, 3\}, \{2, 3\}$. $n$ tek sayıysa iki orta düzey de sınıra ulaşır.
:::

::: solution exr:dbc-balanced
Tam sayılar için $\binom{x}{2}$ değerleri $\binom{x}{2} - \binom{x - 1}{2} = x - 1$ eşitliğini sağlar. $x_i \ge x_j + 2$ ise değiştirme toplamı şu kadar değiştirir:
$$ \Bigl( \binom{x_i - 1}{2} - \binom{x_i}{2} \Bigr) + \Bigl( \binom{x_j + 1}{2} - \binom{x_j}{2} \Bigr) = -(x_i - 1) + x_j = -(x_i - x_j - 1) < 0 . $$
Değiştirme $s$ toplamını korur ve $\sum x_i^2$ değerini pozitif bir tam sayı olan $2(x_i - x_j - 1) > 0$ kadar azaltır. Bu yüzden değiştirmeler sonsuza dek sürmez ve en çok 1 farklı olan tam sayılarda durur, bu sırada $\sum \binom{x_i}{2}$ değeri daha küçük ya da eşit olur. Toplamı $qn + r$ olan ve en çok 1 farklı olan tam sayılar, $n - r$ tane $q$ ile $r$ tane $q + 1$'dir ve sağ tarafı verirler.

@ex:dbc-overlap içinde $s = 35 = 3 \cdot 10 + 5$, yani $\sum \binom{x_p}{2} \ge 5 \binom{3}{2} + 5 \binom{4}{2} = 15 + 30 = 45$. $45 > 42$ olduğundan iddia bu kez daha fazla payla yine çıkar.
:::

::: solution exr:dbc-bipartite-c4
Parçalar $L$ ve $R$ olsun, her birinin $n$ köşesi olsun ve $e$ ayrıt sayısı olsun. Ortası $R$ içinde olan kirazları sayın. Uçları $L$ içindedir ve $L$'nin her köşe ikilisi bunlardan en çok birinin ucudur, bu yüzden $\sum_{v \in R} \binom{\deg(v)}{2} \le \binom{n}{2}$. $R$ içindeki derecelerin toplamı $e$'dir ve ortalaması $d = e/n$'dir. @lem:dbc-convex gereğince $n \binom{d}{2} \le \binom{n}{2}$, yani $d^2 - d - (n - 1) \le 0$. Böylece $d \le \frac12 (1 + \sqrt{4n - 3})$ ve $e = nd \le \frac{n}{2} (1 + \sqrt{4n - 3})$.

Fano düzlemi için $n = 7$, $\frac72 (1 + 5) = 21$ verir. Geliş çizgesinin 21 ayrıtı vardır, tablodaki her 1 için bir ayrıt. İki doğru tek bir noktada kesişir, bu yüzden doğrular tarafındaki iki köşenin yalnız bir ortak komşusu vardır ve çizgede 4 uzunluğunda döngü yoktur.
:::

::: solution exr:dbc-max-cyclic
$s_v$ sayılarının toplamı $\binom{n}{2} = nm$'dir, çünkü her maç bir galibiyet verir, yani ortalamaları $m$'dir. @lem:dbc-convex gereğince $\sum_v \binom{s_v}{2} \ge n \binom{m}{2}$. Bu yüzden devirli üçlüler en çok şu kadardır:
$$ \binom{2m+1}{3} - (2m + 1) \frac{m (m - 1)}{2} = \frac{(2m + 1) m}{6} \bigl( 2(2m - 1) - 3(m - 1) \bigr) = \frac{(2m + 1) m (m + 1)}{6} = \frac{n (n^2 - 1)}{24} . $$
$n = 5$ için bu 5'tir. Oyuncuları $0, \dots, 4$ olarak bir çemberin etrafına oturtun ve her oyuncu sonraki ikisini yensin. Her $s_v = 2$'dir, bu yüzden sayım $10 - 5 \binom{2}{2} = 5$ devirli üçlü verir.
:::

::: solution exr:dbc-unit-distances
$n$ nokta üzerinde, uzaklığı 1 olan iki nokta arasında bir ayrıt bulunan bir çizge kurun. İki farklı $u$ ve $w$ noktasının en çok iki ortak komşusu vardır, çünkü bir ortak komşu hem $u$ merkezli birim çember üzerinde hem de $w$ merkezli birim çember üzerinde yer alır. Bu yüzden @eq:dbc-cherries içindeki sağ taraf en çok $2 \binom{n}{2}$'dir. Ortalama derece $d = 2e/n$ ile @lem:dbc-convex, $n \binom{d}{2} \le 2 \binom{n}{2}$ verir, yani $d^2 - d - 2(n - 1) \le 0$. Böylece $d \le \frac12 (1 + \sqrt{8n - 7})$ ve $e = nd/2$ sınırı verir.
:::

::: solution exr:dbc-kst
$e$ ayrıt sayısı ve $d = 2e/n$ ortalama derece olsun. $T$'nin $v$'nin $t$ komşusundan oluşan bir küme olduğu $(v, T)$ ikililerini sayın.

Kümelere göre: $T \subseteq N(v)$ olan $v$ köşeleri $T$'nin ortak komşularıdır ve $T$'nin dışındadırlar. Bunlardan en çok $t - 1$ tane vardır, yoksa $T$ ile birlikte bir $K_{t,t}$ oluştururlardı. Bu yüzden sayı en çok $(t - 1) \binom{n}{t} \le (t - 1) \frac{n^t}{t!}$'dir.

Köşelere göre: sayı $\sum_v \binom{\deg(v)}{t}$'dir. $h(x) = \max(x - t + 1, 0)^t$ olsun. $x \ge t - 1$ tam sayısı için $x (x - 1) \cdots (x - t + 1)$ çarpımının $t$ çarpanının her biri en az $x - t + 1$'dir, bu yüzden $\binom{x}{t} \ge h(x)/t!$. $x < t - 1$ tam sayısı için iki taraf da 0'dır. $h$ fonksiyonu dışbükeydir: $y \ge 0$ üzerinde artan dışbükey $y \mapsto y^t$ fonksiyonunun dışbükey $\max(x - t + 1, 0)$ fonksiyonuna uygulanmasıdır. Jensen eşitsizliğiyle $\sum_v h(\deg(v)) \ge n \, h(d)$. Böylece sayı en az $n \, h(d)/t!$'dir.

İkisini birleştirirsek $n \, h(d) \le (t - 1) n^t$ olur. $d < t - 1$ ise $e < \frac12 (t - 1) n$ olur ve sınır geçerlidir. Değilse $(d - t + 1)^t \le (t - 1) n^{t-1}$, yani
$$ d \le (t - 1)^{1/t} n^{1 - 1/t} + (t - 1) , $$
ve $e = nd/2$ sınırı verir. $t = 2$ için bu $e \le \frac12 n^{3/2} + \frac12 n$ olur ve @prop:dbc-no-c4 sınırından biraz daha zayıftır.
:::
