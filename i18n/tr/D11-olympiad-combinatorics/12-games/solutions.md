---
title: Çözümler
source: content/D11-olympiad-combinatorics/12-games/solutions.md
source_hash: "3f6e3084"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cgt-positions
1. 15 sayısı 3'ün katıdır, bu yüzden 15 taşlı yığın bir P-konumudur ve hiçbir hamle kazandırmaz.
2. P-konumları, 7'ye bölündüğünde kalanı 0 ya da 2 olan yığınlardır. Kalanı 6 olan 20'den 4 taş alın ve 16 bırakın. Kalanı 5 olan 26'dan 3 taş alın ve 23 bırakın.
3. Uç konumdan hamle sırası gelen oyuncunun hamlesi yoktur, bu yüzden normal oyunda bu oyuncu kaybeder. Son hamleyi yapan oyuncu kazanır ve P-konumu bunu söyler.
4. Burada $n = 5! + 4 = 124$. En çok 3 taşlı bir yığına giden bir hamle 121, 122, 123 ya da 124 taş alır. Alınan sayının bir fazlası 122, 123, 124 ya da 125 olur. Bunlar $2 \cdot 61$, $3 \cdot 41$, $4 \cdot 31$ ve $5^3$'tür ve hiçbiri asal değildir.
:::

::: answer chk:cgt-pairing
1. Yığınlar farklıdır, bu yüzden birinci oyuncu 8 taşlı yığından 3 taş alarak kazanır. Geriye 5'er taşlı iki yığın kalır.
2. $C'$ noktasındaki cevap yalnızca yeni madenî para $C$ noktasındaki parayla çakışırsa başarısız olur. İki para $|CC'| < 2r$ olduğunda, yani $|OC| < r$ olduğunda çakışır ve o zaman $C$ noktasındaki para merkezi örter. Merkezdeki ilk para bunu olanaksız kılar, çünkü sonraki bir para onunla çakışamaz.
3. $n$ ve $k$ ikisi de tek sayıdır. Bloklar $\{1, 2\}$, $\{3, 4\}$, $\{5, 6\}$ ikilileri ve tek başına 7. deliktir. Alice 3. deliğin çivisini 7. deliğe taşır ve çiviler 1, 2 ve 7. deliklerde olur.
4. Her yüzün üç ayrıtı varsa ispattaki sayım $f = 4$ verir ve bu $f \ge 5$ koşuluna aykırıdır. Çifte tehdit için $m \ge 4$ de gerekir: $m = 3$ olsaydı $B_{j+1}$, $B_{j+2}$, $B_{j+3}$ yüzleri arasında $B_j$ de olurdu.
:::

::: answer chk:cgt-stealing
1. Tek hücrede köşe hücresi $c$ zehirli hücredir ve birinci oyuncu onu seçemez. Birinci oyuncunun hamlesi yoktur ve kaybeder.
2. Zehirli hücrenin yanındaki hücreyi yiyin. Zehirli hücre dışında bütün satır gider ve ikinci oyuncunun hamlesi kalmaz.
3. $\sigma$'nın istediği bir hücre, varsayımdaki oyunda boş olmalıdır. Varsayımdaki ikinci oyuncunun bütün hücreleri, birinci oyuncunun $\sigma$'yı izleyerek aldığı hücrelerdir, bu yüzden $\sigma$ onları bir daha istemez. Fazla hücre, varsayımdaki oyunda boş ama gerçek oyunda sahibi olan tek hücredir.
4. İspatın başında, beraberliği dışlamak için: dolu bir tahtada oyunculardan biri için her zaman bir zincir vardır, yani her oyunun bir kazananı vardır. Sonra Zermelo teoremi oyunculardan birine bir kazanma stratejisi verir. Strateji çalma kısmı yalnızca fazladan bir taşın asla zarar vermediği bilgisini kullanır.
:::

::: answer chk:cgt-nim
1. $5 \oplus 6 = 101 \oplus 110 = 011 = 3$. $12 \oplus 10 = 1100 \oplus 1010 = 0110 = 6$. $1 \oplus 2 \oplus 3 = 0$.
2. $3 \oplus 4 \oplus 5 = 2 \ne 0$, bu yüzden bu bir N-konumudur. Yalnızca 3 taşlı yığının 2'li basamağında 1 vardır, bu yüzden tek kazandıran hamle onu $3 \oplus 2 = 1$'e indirir.
3. $s$'nin baştaki basamağının üstünde $a_i$ ve $a_i \oplus s$ sayıları aynıdır. Baştaki 1'in basamağında $a_i$'nin basamağı 1, $a_i \oplus s$'nin basamağı 0'dır. İki sayının ilk farklı olduğu basamak hangisinin büyük olduğuna karar verir.
4. Nim toplamı $a \oplus b \oplus (a \oplus b) = 0$'dır, bu yüzden konum @thm:cgt-bouton gereğince bir P-konumudur.
:::

::: answer chk:cgt-sprague-grundy
1. $\operatorname{mex} \{0, 2, 3\} = 1$, $\operatorname{mex} \{0, 1, 2\} = 3$ ve $\operatorname{mex} \{4\} = 0$.
2. 0'dan 9'a kadar olan yığınların değerleri $0, 1, 0, 1, 2, 3, 2, 0, 1, 0$'dır. 0 değeri 0, 2, 7 ve 9'da görünür. Bunlar @ex:cgt-one-three-four örneğinin P-konumlarıdır.
3. Kazandıran bir hamle, değeri 0 olan bir köşeye gider. En üstteki köşeden böyle tek bir ok vardır: orta düzeydeki değeri 0 olan köşeye giden ok.
4. Değer $(4 \bmod 3) \oplus (6 \bmod 4) = 1 \oplus 2 = 3$'tür. $G$'de $1 \oplus 3 = 2 > 1$, bu yüzden oraya giden kazandıran bir hamle yoktur. $H$'de $2 \oplus 3 = 1 < 2$, bu yüzden 6'dan değeri 1 olan 5'e gidin. Yeni $(4, 5)$ konumunun değeri $1 \oplus 1 = 0$'dır.
:::

::: answer chk:cgt-computing
1. Değerler $0, 1, 2, 3, 0, 1, 2, 3, 0$'dır. $w_0$ ve $w_4$ pencerelerinin ikisi de $(0, 1, 2)$'dir, bu yüzden periyot baştan itibaren 4'tür.
2. Burada $K(4) \oplus K(7) = 1 \oplus 2 = 3$. 7'lik sırada üçüncü ve dördüncü lobutları devirin. Geriye 2'lik ve 3'lük sıralar kalır, $K(2) \oplus K(3) = 1$ olur ve bütün konumun değeri $1 \oplus 1 = 0$ olur.
3. $a_6 = \lfloor 9.70\dots \rfloor = 9$ ve $b_6 = 15$; $a_7 = \lfloor 11.32\dots \rfloor = 11$ ve $b_7 = 18$. Farklar 6 ve 7'dir.
4. Burada $4 = a_3$ ve $6 < b_3 = 7$. Yani $d = 2$ ve hamle her yığından 1 taş alır, $(3, 5) = (a_2, b_2)$ konumuna varır.
:::

## Alıştırmalar

::: solution exr:cgt-take-three
$P$, 4'ün katlarının kümesi olsun. $4q$'dan yapılan bir hamle 1, 2 ya da 3 taş alır ve 4'ün katı olmayan bir sayı bırakır. $r \in \{1, 2, 3\}$ için $4q + r$'den, $r$ taş alan hamle $4q$'ya varır. Uç yığın 0, $P$ içindedir. Kısım 1'deki argümana göre $P$, P-konumlarının kümesidir. 21 taşlı yığın bir N-konumudur ve birinci oyuncu 1 taş alır. 40 taşlı yığın bir P-konumudur ve ikinci oyuncu kazanır.
:::

::: solution exr:cgt-powers-two
2'nin bir kuvveti 3'e bölündüğünde 1 ya da 2 kalanını verir, asla 0 vermez. Bu yüzden 3'ün bir katından yapılan hamle asla 3'ün bir katına varmaz. $3q + 1$'den 1 taş, $3q + 2$'den 2 taş alın. Uç yığın 0, 3'ün katıdır, bu yüzden 3'ün katları P-konumlarıdır.
:::

::: solution exr:cgt-sub-25
0 ve 1 taşlı yığınların hamlesi yoktur. Sonra her değer, var oldukları yerde, 2 ve 5 adım gerideki değerlerin mex değeridir. 0'dan 13'e kadar olan yığınların değerleri şunlardır:
$$ 0, 0, 1, 1, 0, 2, 1, 0, 0, 1, 1, 0, 2, 1 . $$
0 ve 7'deki 5 uzunluklu pencerelerin ikisi de $(0, 0, 1, 1, 0)$'dır, bu yüzden teste göre değerler baştan itibaren 7 periyotludur. P-konumları, 7'ye bölündüğünde kalanı 0, 1 ya da 4 olan yığınlardır. 100 taşlı yığının kalanı 2'dir. 2 taş almak kalanı 0 olan 98'i, 5 taş almak kalanı 4 olan 95'i bırakır. İki hamle de kazandırır.
:::

::: solution exr:cgt-nim-small
$3 \oplus 5 \oplus 6 = 011 \oplus 101 \oplus 110 = 000$, bu yüzden 3, 5 ve 6 taşlı yığınlar bir P-konumu oluşturur. 2, 5 ve 6 taşlı yığınlar için Nim toplamı $010 \oplus 101 \oplus 110 = 001 = 1$'dir. Yalnızca 5 taşlı yığının 1'li basamağında 1 vardır, bu yüzden tek kazandıran hamle ondan 1 taş alır ve 2, 4 ve 6 bırakır.
:::

::: solution exr:cgt-mex-small
$n$ taşlı yığının seçenekleri $n - 1, \dots, n - \lfloor n/2 \rfloor$'dir. 0'dan 15'e kadar olan yığınların değerleri şunlardır:
$$ 0, 0, 1, 0, 2, 1, 3, 0, 4, 2, 5, 1, 6, 3, 7, 0 . $$
Bunlar arasında P-konumları 0, 1, 3, 7 ve 15'tir. Tahmin, P-konumlarının $2^j - 1$ sayıları olduğudur. Liste daha fazlasını düşündürür: $\mathcal{G}(2k) = k$ ve $\mathcal{G}(2k + 1) = \mathcal{G}(k)$, ve $n$ üzerinden tümevarımla ispat iki kuralı da doğrular.
:::

::: solution exr:cgt-tetrahedron
Bir dörtyüzlünün her köşesi üç yüz üzerindedir: karşısındaki yüz dışındaki yüzler. Dört yüz vardır ve oyuncular sırayla imzalar, bu yüzden her oyuncu tam olarak iki yüz imzalar. Bir köşedeki üç yüz için bir oyuncunun üç imzası gerekir, bu yüzden kimse kazanamaz. Oyun dört yüz de imzalanınca biter.
:::

::: solution exr:cgt-wythoff-small
$b_k \le 20$ olan ikililer, $k$'nin 0'dan 8'e kadar olan değerleri için $(0, 0)$, $(1, 2)$, $(3, 5)$, $(4, 7)$, $(6, 10)$, $(8, 13)$, $(9, 15)$, $(11, 18)$ ve $(12, 20)$'dir. $(5, 9)$'dan: $5 = b_2$ olduğu için ikinci yığından 6 taş alan hamle P-konumu olan $(5, 3)$'e varır. Başka hiçbir hamle kazandırmaz. $W$'nin 9 içeren tek ikilisi, sıra göz ardı edilirse, $(9, 15)$'tir ve 15, 5'ten küçük değildir. İki yığından birden alan bir hamle farkı 4 olarak korur ve $W$'nin farkı 4 olan tek ikilisi $(6, 10)$'dur, o da $(5, 9)$'un altında değildir.
:::

::: solution exr:cgt-chomp-square
Birinci oyuncu $(1, 1)$'i yer. Bu, alt satır ve sol sütun dışındaki bütün hücreleri kaldırır: zehirli hücrenin yanında, her biri $n - 1$ hücrelik iki kolu olan bir L kalır. Şimdi her hamle bir $(j, 0)$ ya da $(0, j)$ hücresindedir, $j \ge 1$, ve bir kolu $j - 1$ hücreye kısaltır. Birinci oyuncu $(j, 0)$'daki hamleye $(0, j)$'deki hamleyle, $(0, j)$'deki hamleye $(j, 0)$'deki hamleyle karşılık verir. Karşılık geçerlidir, çünkü öbür kolda hâlâ $j$ ya da daha fazla hücre vardır. Her karşılıktan sonra iki kol yine eşit uzunluktadır. Oyun sonludur, bu yüzden iki boş kolla, yani yalnızca zehirli hücreyle karşılaşan oyuncu ikinci oyuncu olur ve kaybeder.
:::

::: solution exr:cgt-chomp-two-rows
$t$'den küçük bir $a$ için $(a, 1)$'deki hamle $(a, b)$ verir. $1 \le a < b$ için $(a, 0)$'daki hamle $(\min(t, a), a)$ verir. Uç konum, $b = t + 1$ olan $(0, 1)$'dir.

$(t, t + 1)$'den bir hamle, $b - t \ge 2$ olan $(a, t + 1)$ ($a < t$) ya da $b - t = 0$ olan $(a, a)$ ($a \le t$) verir. İkisinde de $b = t + 1$ değildir.

$b \ne t + 1$ olan $(t, b)$'den, ya $b \ge t + 2$ ya da $b = t \ge 1$ olur. İlk durumda $(t + 1, 0)$'daki hamle $(t, t + 1)$ verir. İkinci durumda $(t - 1, 1)$'deki hamle $(t - 1, t)$ verir. Yani $b = t + 1$ olan konumlar P-konumlarıdır. Dolu tahta $(n, n)$'dir ve kazandıran ilk hamle sağ üst hücre $(n - 1, 1)$'i yer.
:::

::: solution exr:cgt-kayles-first
$n$ tek sayıysa birinci oyuncu ortadaki lobutu devirir. $n$ çiftse ortadaki iki lobutu devirir. Her iki durumda da, her yanda birer tane olmak üzere eşit iki sıra kalır. Sol sıranın her lobutunu sağ sıranın aynı yerdeki lobutuyla eşleyin. İkinci oyuncu bir sırada bir ya da iki lobutu devirince birinci oyuncu öbür sırada onların eşlerini devirir. Eşler hâlâ ayaktadır, çünkü iki sıra hamleden önce eşitti ve iki komşu lobutun eşleri de komşudur. Yani karşılık geçerlidir ve ondan sonra sıralar yine eşittir. Birinci oyuncunun hamlesi hiç bitmez, bu yüzden ikinci oyuncu kaybeder.
:::

::: solution exr:cgt-nim-sum-props
1. $a_i$ ve $b_i$, $a$ ile $b$'nin $2^i$ basamağındaki değerleri olsun. O zaman $a_i + b_i = (a_i \oplus b_i) + 2 a_i b_i$ olur, bunu dört basamak ikilisi için kontrol edin. $2^i$ ile çarpın ve bütün basamaklar üzerinden toplayın.
2. $d \ge 0$ olduğu için $a \oplus b \le a + b$. Fark $2d$ çifttir.
3. $a \oplus b \oplus c = 0$ ise $c = a \oplus b \le a + b$. Aynı şekilde $a \le b + c$ ve $b \le a + c$.
:::

::: solution exr:cgt-dominoes
$O$ tahtanın merkezi olsun ve bir hücrenin görüntüsü, $O$ etrafındaki yarım dönüş altındaki görüntüsü olsun. O zaman bir $D$ dominosunun görüntüsü bir $D'$ dominosudur.

İkisi de çift: ikinci oyuncu her $D$ dominosuna $D'$ ile karşılık verir. O zaman örtülen hücreler, her karşılıktan sonra yarım dönüşün kendi üzerine gönderdiği bir küme oluşturur. $D$ hamlesinden önce bu doğrudur, $D$ boş olduğu için $D'$ hücreleri de boştur. $D$ ile $D'$'nin ortak hücresi olmadığını kontrol etmeliyiz. Bir hücre asla kendi görüntüsü değildir, çünkü $O$ hücrelerin bir köşesidir, bir hücrenin merkezi değildir. $D$ bir $c$ hücresini ve onun görüntüsünü içerseydi $D$ bu iki hücre olurdu ve $O$ aralarındaki kenarın orta noktası olurdu. Ama $O$ hücrelerin bir köşesidir. Yani karşılık geçerlidir ve ikinci oyuncunun hamlesi hiç bitmez.

$m$ çift ve $n$ tek sayı: şimdi $O$, orta sütunun iki orta hücresi arasındaki kenarın orta noktasıdır. Birinci oyuncu bu iki hücreyi, kendi görüntüsü olan bir dominoyla örter, sonra her $D$ dominosuna $D'$ ile karşılık verir. Daha önce olduğu gibi $D'$ boştur. $D$ ile $D'$ bir hücreyi paylaşsaydı $D$ ortadaki domino olurdu ve o zaten tahtadadır. Yani birinci oyuncu kazanır.
:::

::: solution exr:cgt-pegs-small
$n = 4$ ve $k = 2$ için bloklar $\{1, 2\}$ ve $\{3, 4\}$ ikilileridir. Alice'in $1 \to 3$, $1 \to 4$, $2 \to 3$, $2 \to 4$ hamlelerinin karşılıkları $2 \to 4$, $2 \to 3$, $1 \to 4$, $1 \to 3$'tür. Her karşılık çivileri 3. ve 4. deliklere koyar ve Alice hamle yapamaz.

$n = 5$ ve $k = 2$ için arama, ispattaki gibi tek bir kazandıran hamle bulur: $1 \to 3$. Diğer beş hamlenin her birinin Bob için kazandıran bir karşılığı vardır. $1 \to 4$'e karşı $2 \to 5$, $1 \to 5$'e karşı $2 \to 4$, $2 \to 4$'e karşı $1 \to 5$, $2 \to 5$'e karşı $1 \to 4$ oynar. Bu dört karşılığın her biri oyunu bitirir. $2 \to 3$'e karşı $1 \to 2$ oynar ve bu, Alice'i çivileri 2. ve 3. deliklerde olan, ispattaki dengeli konumda bırakır.
:::

::: solution exr:cgt-sum-values
11 taşlı yığının değeri $11 \bmod 3 = 2$'dir. 12 taşlı yığının 7'ye bölündüğünde kalanı 5'tir, bu yüzden $0, 1, 0, 1, 2, 3, 2$ değerlerinden değeri 3'tür. Toplamın değeri $2 \oplus 3 = 1$'dir, yani bir N-konumudur. İlk parçada $2 \oplus 1 = 3 > 2$, bu yüzden oraya giden kazandıran hamle yoktur. İkinci parçada $3 \oplus 1 = 2 < 3$ ve değeri 2 olan bir seçenek gerekir. 12'nin seçenekleri 11, 9 ve 8'dir ve değerleri 2, 0 ve 1'dir. Yani tek kazandıran hamle 12 taşlı yığından 1 taş alır.
:::

::: solution exr:cgt-hex-small
1. Birinci oyuncu $(0, 1)$ üzerine bir taş koyar. Üst satırdadır ve alt satırı oluşturan $(1, 0)$ ile $(1, 1)$'e değer. İkinci oyuncu yalnızca birini alabilir, birinci oyuncu öbürünü alır ve bir zincir elde eder. $(1, 0)$ üzerindeki ilk taş da aynı şekilde kazandırır.
2. Merkez $(1, 1)$, üst satırda $(0, 1)$ ve $(0, 2)$'ye, alt satırda $(2, 0)$ ve $(2, 1)$'e değer. $(0, 1)$'i $(0, 2)$ ile, $(2, 0)$'ı $(2, 1)$ ile eşleyin. İkinci oyuncu bir ikilinin bir hücresini alınca birinci oyuncu ikilinin öbür hücresini alır, aksi hâlde herhangi bir boş hücreyi alır. Sonunda birinci oyuncu merkezin yanında bir üst hücreye ve bir alt hücreye sahip olur ve bu üç taş bir zincir oluşturur. Tahtanın taranması, kazandıran ilk hamlelerin $(0, 2)$, $(1, 0)$, $(1, 1)$, $(1, 2)$ ve $(2, 0)$ olduğunu gösterir.
:::

::: solution exr:cgt-rook-queen
1. Bir hamle, $a$ ve $b$ sayılarından birini pozitif bir miktar azaltır, tıpkı $a$ ve $b$ yığınlı Nim'de olduğu gibi. P-konumları $a = b$ olan hücrelerdir, yani $(0, 0)$'dan geçen köşegen.
2. Bir köşegen hamle iki sayıyı da aynı miktar azaltır. Bunlar Wythoff oyununun hamleleridir. $(9, 14)$'ten: burada $9 = a_6$ ve $14 < b_6 = 15$. Yani $d = 5$ ve vezir bir hücre köşegen giderek $(8, 13) = (a_5, b_5)$'e varır.
:::

::: solution exr:cgt-grundy-code
Values(41, Subtraction([]int{2, 5, 6})) çağrısı, 0'dan 10'a kadar olan yığınlar için şu değerleri verir:
$$ 0, 0, 1, 1, 0, 2, 1, 3, 0, 2, 1 $$
Sonra aynı blok tekrar tekrar gelir. En büyük hamle 6'dır ve 0 ile 11'deki 6 uzunluklu pencerelerin ikisi de $(0, 0, 1, 1, 0, 2)$'dir. Teste göre periyot baştan itibaren 11'dir. P-konumları, 11'e bölündüğünde kalanı 0, 1, 4 ya da 8 olan yığınlardır.
:::

::: solution exr:cgt-nim-player
Program yığınları bir dilimde tutar. Sırası gelince NimMove'u çağırır. Sonuç ok ise $i$ yığınını yeni boyuta ayarlar. Değilse en büyük yığını bulur ve ondan 1 taş alır. Sonra yığınları yazar, kişinin hamlesini okur ve hamlenin bir yığından en az bir taş aldığını kontrol eder. 3, 4 ve 5 taşlı yığınlardan Nim toplamı 2'dir. Birinci oyuncu olarak program 3 taşlı yığını 1'e indirir ve kazanır. İkinci oyuncu olarak, kişi bu hamleyi bulmadıkça kazanır.
:::

::: hint exr:cgt-misere
Bir taş içeren ve ifadedeki iki türden birine giren bir konuma iyi konum deyin. Kısım 1'deki iki koşulu tek bir değişiklikle kontrol edin: son taşı alan hamle kaybeder, bu yüzden asla iyi bir konuma hamle sayılmaz. Bir yığında en az 2 taş varsa ve Nim toplamı 0 ise, en az iki yığında en az 2 taş vardır. Yani her hamleden sonra bir yığında hâlâ en az 2 taş vardır ve Nim toplamı 0 değildir. Tam olarak bir yığında en az 2 taş olan kötü bir konumdan, o yığını 0 ya da 1'e indirin, öyle ki 1 taşlı yığınların sayısı tek sayı olsun. Öteki kötü konumlardan Nim'in hamlesini oynayın.
:::

::: hint exr:cgt-staircase
$s = g_1 \oplus g_3 \oplus g_5 \oplus \dots$ olsun ve $s = 0$ ise konuma iyi konum deyin. $i$ madenî parasını $t$ kare oynatan bir hamle $g_i$'yi $t$ azaltır ve $i \ge 2$ için $g_{i-1}$'i $t$ artırır. $i$ ile $i - 1$'den tam olarak biri tek sayıdır, bu yüzden hamle sıra numarası tek sayı olan boşluklardan tam olarak birini değiştirir ve $s$ değişir. $s \ne 0$ olan bir konumdan, @thm:cgt-bouton ispatındaki gibi $g_j \oplus s < g_j$ koşulunu sağlayan ve tek sayı olan bir $j$ seçin ve $j$ madenî parasını $g_j - (g_j \oplus s)$ kare sola oynatın. Bu geçerlidir, çünkü $j$ madenî parasının solunda $g_j$ boş kare vardır. Uç konumda bütün boşluklar 0'dır.
:::

::: solution exr:cgt-two-moves
$r < b$ ve $r \bmod 2a < a$ ise $n$'ye iyi deyin. 0 taşlı yığın iyidir. $r = 2aq + u$ yazın, $0 \le u < 2a$.

*İyi bir $n$'den her hamle iyi olmayan bir yığına gider.* Burada $u < a$. $a$ taş alın. $r \ge a$ ise yeni kalan $r - a$'dır ve $q \ge 1$ olur, bu yüzden $r - a = 2a(q - 1) + (a + u)$ için $(r - a) \bmod 2a = a + u \ge a$. $r < a$ ise yeni kalan $r - a + (a + b) = r + b \ge b$'dir. $b$ taş alın. $r < b$ olduğu için yeni kalan $r + a$'dır. $r + a \ge b$ ise iyi değildir. Değilse $r + a = 2aq + (a + u)$ için $(r + a) \bmod 2a = a + u \ge a$.

*İyi olmayan bir yığından bir hamle iyi bir yığına gider.* $r \ge b$ ise $b$ taş alın. Geçerli hamle $r - b < a$ kalanını bırakır, bu kalan $b$'den küçüktür ve $2a$'ya bölündüğünde de $a$'dan küçüktür. $r < b$ ve $u \ge a$ ise $r \ge a$ olur ve $a$ taş alırız. $r - a$ kalanı $b$'den küçüktür ve $(r - a) \bmod 2a = u - a < a$.

Kısım 1'deki argümana göre iyi yığınlar P-konumlarıdır. $S = \{2, 5\}$ için kural, $r = n \bmod 7$ olmak üzere $r < 5$ ve $r \bmod 4 < 2$ ister, bu da @exr:cgt-sub-25 içindeki gibi $r \in \{0, 1, 4\}$ verir.
:::

::: solution exr:cgt-wythoff-mex
$a$'nın 0'dan 5'e kadar olan değerlerinin satırları, $b$'nin 0'dan 5'e kadar olan değerleri için şöyledir:

| $a$ | $b = 0$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 2 | 3 | 4 | 5 |
| 1 | 1 | 2 | 0 | 4 | 5 | 3 |
| 2 | 2 | 0 | 1 | 5 | 3 | 4 |
| 3 | 3 | 4 | 5 | 6 | 2 | 0 |
| 4 | 4 | 5 | 3 | 2 | 7 | 6 |
| 5 | 5 | 3 | 4 | 0 | 6 | 8 |

Sıfırlar, $(0, 0)$, $(1, 2)$, $(2, 1)$, $(3, 5)$ ve $(5, 3)$ P-konumlarıdır.

*En çok bir kez.* $b' < b$ olan $(a, b)$ ve $(a, b')$ konumlarından ikincisi birincinin bir seçeneğidir, bu yüzden değerleri farklıdır. İkinci bileşeni aynı olan iki konum için de, $b - a = \text{sabit}$ olan bir köşegen üzerindeki iki konum için de aynısı geçerlidir.

*En az bir kez.* $v$ değerinin $a$ satırında görünmediğini varsayın. Satırdaki değerlerin hepsi farklıdır, bu yüzden en çok $v$ tanesi $v$'den küçüktür. Diğer her $b$ için $\mathcal{G}(a, b) > v$ olur ve Kısım 5'teki 1. olguya göre $(a, b)$'nin bir seçeneğinin değeri $v$'dir. Bu seçenek $a$ satırında değildir, yani $i < a$ olan $(i, b)$ ya da $e \ge 1$ olan $(a - e, b - e)$ biçimindedir. İki durumda da ilk bileşeni $a$'dan küçüktür. İlk adıma göre $0, \dots, a - 1$ satırlarının her biri $v$ değerini en çok bir kez içerir, bu yüzden ilk bileşeni $a$'dan küçük olan ve değeri $v$ olan en çok $a$ konum vardır. Bir $(i, j)$ konumu, bu biçimlerde $(a, b)$'nin bir seçeneği olarak yalnızca $b = j$ ya da $b = j + a - i$ için görünür. Yani bu $a$ konum en çok $2a$ tane $b$ değerine hizmet eder. Ama en çok $v$ tanesi dışında bütün $b$ değerlerinin birine ihtiyacı vardır. Bu bir çelişkidir.
:::

::: hint exr:cgt-kayles-period
$n \ge 2 n_0 + p + 2$ için $n$ üzerinden güçlü tümevarım kullanın. Bir sıranın her seçeneğini $x \le y$ olan bir sıra ikilisi $(x, y)$ olarak yazın. $n + p$ sırasının bir $(x, y)$ seçeneği için $y \ge n_0 + p$ olduğunu gösterin, böylece $(x, y - p)$, $n$ sırasının aynı değerli bir seçeneğidir. $n$ sırasının bir $(x, y)$ seçeneği için $y \ge n_0$ olduğunu gösterin, böylece $(x, y + p)$, $n + p$ sırasının aynı değerli bir seçeneğidir. İki seçenek değerleri kümesi aynıdır, bu yüzden mex değerleri de aynıdır. $n_0 = 71$ ve $p = 12$ için koşul $K(167)$'ye kadar olan değerleri ister.
:::

::: hint exr:cgt-hex-theorem
Tahtanın üstüne ve altına birer koyu hücre satırı, her yanına birer açık hücre sütunu ekleyin. Bir yanında koyu, öbür yanında açık hücre olan altıgen kenarlarını çizin. Altıgenlerin her köşesinde üç hücre buluşur, bu yüzden bu kenarlardan ikisi bir köşede buluşursa üçüncüsü buluşmaz. Sınırların buluştuğu bir tahta köşesinden bir yürüyüş başlatın ve bu kenarları izleyin. Yürüyüşün tahtanın içinde duramayacağını ve tahtanın başka bir köşesinden çıkması gerektiğini gösterin. Yürüyüşün bir yanındaki koyu hücreler, ya da öbür yanındaki açık hücreler, o zaman gereken kenarlar arasında bir zincir oluşturur. “En çok bir” için, üstten alta koyu bir zincirin tahtayı bir sol ve bir sağ parçaya ayırdığını gösterin.
:::
