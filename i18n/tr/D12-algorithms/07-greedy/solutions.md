---
title: Çözümler
source: content/D12-algorithms/07-greedy/solutions.md
source_hash: "52597e53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:grd-greedy
1. Bitiş zamanına göre sıra $[1, 2)$, $[0, 3)$, $[3, 5)$, $[2, 6)$, $[4, 7)$, $[5, 8)$ olur. Algoritma $[1, 2)$, $[3, 5)$ ve $[5, 8)$ aralıklarını seçer.
2. Ayrık herhangi üç aralık olur. Kural, $-t$ zamanları için @alg:grd-interval-scheduling algoritmasıdır: zamanı tersine çevirmek son başlangıcı ilk bitişe dönüştürür. Bu yüzden @thm:grd-interval-scheduling gereğince optimaldir.
3. $s_{j_r} \ge f_{j_{r-1}}$ eşitsizliğinde. Bu eşitsizlik doğrudur, çünkü $j_{r-1}$ ve $j_r$ ayrıktır ve $j_r$ daha sonra biter.
:::

::: answer chk:grd-exchange
1. Derinlik 3'tür ve $2.5$ ya da $3.5$ anındadır. Odalar $\{[0, 4), [5, 7)\}$, $\{[1, 3), [3, 6)\}$ ve $\{[2, 5)\}$ olur.
2. EDF, son teslim zamanları $2, 3, 4$ olan işleri bu sırayla çalıştırır. İşler $1, 4, 6$ anında biter ve gecikmeler $0, 1, 2$ olur. Yani $L_{\max} = 2$.
3. Oranlar 3 ve $\frac12$'dir, bu yüzden ikinci iş önce çalışır. Bitiş zamanları 1 ve 4'tür ve toplam $2 \cdot 1 + 1 \cdot 4 = 6$ olur. Öbür sıra 11 verir.
:::

::: answer chk:grd-huffman
1. Birincisi, Kraft toplamı $\frac12 + \frac14 + \frac18 + \frac18 = 1$ olan bir önek kodudur. İkincisi değildir, çünkü $0$, $01$'in önekidir; oysa Kraft toplamı $\frac12 + \frac14 + \frac14 = 1$'dir. Eşitsizlik bir önek kodu için gereklidir ama yeterli değildir.
2. Algoritma ağırlığı 2 olan iki ağaç yapar ve bunları birleştirir. Her kod kelimesinin uzunluğu 2'dir ve maliyet 8'dir.
3. Hayır. Kraft toplamı $\frac12 + \frac14 + \frac14 + \frac18 = \frac98 > 1$'dir.
:::

::: answer chk:grd-mst
1. $bc$ ayrıtı, yani $a, b, c$ döngüsünün en ağır ayrıtı.
2. Birinci evrede köşeler $12$, $23$, $23$, $45$, $45$ ayrıtlarını seçer ve geriye $\{1, 2, 3\}$ ile $\{4, 5\}$ bileşenleri kalır. İkinci evre $34$ ayrıtını ekler. Yani iki evre sürer.
3. Üç ayrıtı da 1 ağırlığında olan bir üçgenin üç en küçük kapsayan ağacı vardır.
:::

::: answer chk:grd-matroids
1. Evet. Bu, $n = |E|$ için düzgün matroid $U_{n,n}$'dir ve tek tabanı $E$'dir.
2. Tabanlar $K_4$'ün kapsayan ağaçlarıdır. Cayley formülüne göre $4^2 = 16$ tane vardır ve rank 3'tür.
3. Ağırlığı 4 ve 3 olan elemanları tutar ve çıktının ağırlığı 7'dir.
:::

::: answer chk:grd-failures
1. Açgözlü yöntem $4 + 4 + 1 + 1$ öder, yani dört madenî para. En az sayı üçtür: $4 + 3 + 3$.
2. İlk iki eşyayı bütün olarak, üçüncünün $\frac23$'ünü alın. Değer $60 + 100 + 80 = 240$ olur.
3. Açgözlü yöntem $\{1, 2, 3\}$'ü alır, sonra $\{1, 4\}$ ve $\{2, 4\}$'ten birini alır; bunların her biri yeni olan tek eleman olarak 4'ü örter. İki küme optimaldir, çünkü tek başına hiçbir küme $U$'yu örtmez.
:::

## Alıştırmalar

::: solution exr:grd-intervals-hand
Algoritma bitiş zamanına göre $[1, 4)$, $[5, 7)$, $[8, 11)$ ve $[12, 16)$ aralıklarını seçer, yani dört aralık. Derinlik 6'dır: $8.5$ anı $[3, 9)$, $[5, 9)$, $[6, 10)$, $[8, 11)$, $[8, 12)$ ve $[2, 14)$ aralıklarının içindedir. @alg:grd-interval-partitioning algoritması altı oda açar: $\{[0, 6), [6, 10)\}$, $\{[1, 4), [5, 7), [8, 11)\}$, $\{[2, 14)\}$, $\{[3, 5), [5, 9), [12, 16)\}$, $\{[3, 9)\}$ ve $\{[8, 12)\}$.
:::

::: solution exr:grd-huffman-hand
Birleştirmeler $f + e = 14$, $c + b = 25$, $14 + d = 30$, $25 + 30 = 55$ ve $a + 55 = 100$'dür. Bir Huffman kodu $a = 0$, $c = 100$, $b = 101$, $d = 111$, $f = 1100$, $e = 1101$'dir. Maliyeti $45 + 3(12 + 13 + 16) + 4(5 + 9) = 224$'tür. Sabit bir kod harf başına 3 bit ister, yani maliyeti 300'dür.
:::

::: solution exr:grd-kraft-sum
Toplam $\frac14 + \frac14 + \frac18 + \frac18 + \frac18 = \frac78$'dir. Hiçbir kelime bir başkasının öneki değildir, yani bu bir önek kodudur. $111$ kelimesi $\frac18$ ekler ve toplam 1 olur. Ağaç doludur. Kökün çocukları $0$ ve $1$'dir, $0$ düğümünün yaprakları $00$ ve $01$'dir. $1$ düğümünün çocukları $10$ ve $11$'dir ve bunların altında $100$, $101$, $110$, $111$ yaprakları bulunur.
:::

::: solution exr:grd-earliest-start
$[0, 10)$, $[1, 2)$, $[3, 4)$ için kural $[0, 10)$'u alır ve durur; oysa $[1, 2)$ ile $[3, 4)$ uyumludur. Çarpanın bir sınırı yoktur: bir uzun $[0, n)$ aralığı ve onun içindeki $n - 1$ ayrık kısa aralık, 1'e karşı $n - 1$ verir.
:::

::: solution exr:grd-shortest
$[0, 5)$, $[4, 7)$, $[6, 11)$ için en kısa aralık $[4, 7)$ diğer ikisiyle çakışır. Bu yüzden kural ikiye karşı bir aralık kabul eder.

Sınır için $O$ optimal bir küme olsun. $O$'nun her aralığı ya seçilir ya da seçilen bir $i$ aralığı onunla çakıştığında silinir. O anda $i$ kalan aralıkların en kısasıdır, bu yüzden $O$'nun onunla birlikte silinen aralıkları en az $i$ kadar uzundur. $O$'nun ayrık üç aralığının $i$ ile çakıştığını varsayalım. Ortadaki, $s_i$'den sonra biten soldakiyle $f_i$'den önce başlayan sağdakinin kesinlikle arasındadır. Bu yüzden $i$'den kısadır ve bu bir çelişkidir. Yani seçilen her aralık $O$'nun en çok iki aralığına karşılık gelir ve $|O| \le 2|A|$ olur.
:::

::: solution exr:grd-smith-exchange
1. $w_j = 1$ iken oran $p_j$'dir, bu yüzden en kısa iş önce çalışır. Ortalama bitiş zamanı $\frac1n \sum_j C_j$'dir, yani toplam bir sabite bölünmüştür.
2. $(p, d) = (10, 10)$ ve $(1, 11)$ işleri: EDF uzun işi önce çalıştırır ve $\sum C_j = 10 + 11 = 21$ olur; öbür sıra $1 + 11 = 12$ verir. $(1, 10)$ ve $(5, 5)$ işleri: en kısa işi önce çalıştırmak ikinci iş için 1 gecikme verir, EDF ise $L_{\max} = 0$ verir.
3. $(4, 4)$, $(2, 5)$, $(2, 6)$ işleri: EDF bunları $4, 6, 8$ anında bitirir ve iki iş gecikir. $(2, 5)$, $(2, 6)$, $(4, 4)$ sırası $2, 4, 8$ anında biter ve bir iş gecikir.
:::

::: solution exr:grd-coins-us
$a$ tutarını en az madenî parayla ödeyen bir yol alın. Bu yolda en çok dört tane 1'lik vardır, çünkü beş tane bir 5'lik yapabilir. En çok bir tane 5'lik vardır, çünkü iki tane bir 10'luk yapabilir. En çok iki tane 10'luk vardır, çünkü üç tane $25 + 5$ yapabilir; iki 10'luk ile bir 5'lik de birlikte bulunmaz, çünkü bunlar bir 25'lik yapabilir. Yani 25'liklerden başka madenî paraların toplamı en çok $20 + 4 = 24$ ya da $10 + 5 + 4 = 19$'dur ve 25'ten azdır. Böylece 25'lik sayısı, açgözlü yöntemdeki gibi $\lfloor a / 25 \rfloor$'dir. Kalan $r < 25$ için aynı argüman $\lfloor r / 10 \rfloor$ tane 10'luk verir, çünkü 5'liklerle 1'liklerin toplamı en çok 9'dur. Sonra 5'likler ve 1'likler açgözlü yöntemdeki gibidir. Yani açgözlü yöntem optimal yolu verir.
:::

::: solution exr:grd-reverse-delete
$T$ en küçük kapsayan ağaç olsun. Kalan çizgenin her zaman $T$'yi içerdiğini ve bağlantılı kaldığını gösteririz. Algoritmanın tuttuğu bir $f$ ayrıtı o anda hiçbir döngü üzerinde değildir. Ayrıtlar yalnızca silindiği için sonraki hiçbir döngü üzerinde de değildir. $e$, kalan çizgenin bir $C$ döngüsü üzerinde olduğu için silinmiş olsun. $C$'nin öbür ayrıtları henüz ele alınmamıştır, çünkü tutulan ayrıtlar hiçbir döngü üzerinde değildir. Yani bunlar $e$'den hafiftir ve $e$, $C$'nin en ağır ayrıtıdır. @prop:grd-cycle-property gereğince $e \notin T$'dir. Sonunda hiçbir ayrıt bir döngü üzerinde değildir, bu yüzden kalan çizge $T$'yi içeren bağlantılı bir ormandır ve $T$'ye eşittir.
:::

::: solution exr:grd-ternary-huffman
$k$ iç düğümü olan dolu bir üçlü ağacın $2k + 1$ yaprağı, yani tek sayıda yaprağı vardır. Optimal bir ağaç, en büyük derinlikteki eksik yapraklar dışında dolu yapılabilir; bu yaprakları sıklığı 0 olan harflerle doldururuz. $n$ çift sayıysa böyle bir harf ekleyin. O zaman en küçük sıklığa sahip üç harf, @lem:grd-siblings içindeki yer değiştirmelerle, bir optimal ağaçta en büyük derinlikte kardeştir. Algoritma her seferinde üç ağacı birleştirir. @thm:grd-huffman içindeki tümevarım $\mathrm{cost}(T) = \mathrm{cost}(T') + f_x + f_y + f_z$ ile yürür. Ek harf olmadan $1, 1, 1, 1$ sıklıkları için önce üç harfi birleştirmek $2, 2, 2, 1$ uzunluklarını ve 7 maliyetini verir. Sıklığı 0 olan bir harfle ilk birleştirme onu iki harfle birleştirir ve maliyet $1 + 1 + 2 + 2 = 6$ olur.
:::

::: solution exr:grd-any-weights
En büyük ağırlıklı bir bağımsız küme, negatif ağırlıklı elemanlarını bırakabilir, çünkü bağımsız bir kümenin her alt kümesi bağımsızdır. Ağırlığı en az 0 olan elemanlar bir matroid, yani $M$'nin kısıtlamasını oluşturur ve @thm:grd-rado-edmonds ona uygulanır. Değiştirilmiş algoritma bu kısıtlama üzerinde açgözlüdür.

Değişiklik yapılmazsa algoritma, @thm:grd-rado-edmonds ispatındaki gibi bir taban döndürür. Bütün ağırlıkları en az 0 yapan bir $c$ sabiti ekleyin. Elemanların sırası değişmez, bu yüzden çıktı aynıdır. Bütün tabanların $r$ elemanı vardır, bu yüzden her taban $rc$ kazanır ve $w + c$ için en büyük ağırlıklı bir taban $w$ için de en büyük ağırlığa sahiptir. Açgözlü çıktı böyle bir tabandır. En küçük ağırlıklı taban için algoritmayı $-w$ ile, yani $w$'nin artan sırasıyla çalıştırın. Çizgesel matroidde bu Kruskal algoritmasıdır.
:::

::: solution exr:grd-uniform-transversal
1. Büyüklüğü en çok $k$ olan bir kümenin alt kümelerinin büyüklüğü en çok $k$'dir. $|I| < |J| \le k$ ise $J \setminus I$'nın herhangi bir elemanı eklenebilir. Rank $r(A) = \min(|A|, k)$'dır.
2. Kısmi bir transversal, $E$ ile $\{1, \dots, k\}$ arasındaki iki parçalı çizgenin bir eşlemesinin kapsadığı eleman kümesidir. Bunun bir alt kümesi, eşlemenin bir parçası tarafından kapsanır. $I$ ve $J$, $M_I$ ve $M_J$ eşlemeleriyle kapsansın ve $|I| < |J|$ olsun. $M_I \triangle M_J$ simetrik farkı, ayrıtları sırayla değişen yollardan ve döngülerden oluşur. $|M_J| > |M_I|$ olduğundan bir yolda $M_J$ ayrıtlarının sayısı $M_I$ ayrıtlarının sayısından bir fazladır. Bu yolun uçları farklı taraflardadır ve $E$ içindeki $e$ ucu $M_J$ ile kapsanır ama $M_I$ ile kapsanmaz, yani $e \in J \setminus I$'dır. Yolun ayrıtlarını $M_I$ içinde değiştirmek, $I \cup \{e\}$'i kapsayan bir eşleme verir.
:::

::: solution exr:grd-unit-jobs
$A$ zamanında bitebiliyorsa, $A$'nın son teslim zamanı en çok $t$ olan işleri $t$ zaman dilimi ister, yani bu işler en çok $t$ tanedir. Tersine, $A$'yı son teslim zamanlarının sırasıyla çalıştırın. $k$'inci sıradaki iş geç kalsaydı, ona kadar olan $k$ işin hepsinin son teslim zamanı en çok $d < k$ olurdu ve koşul $t = d$'de bozulurdu.

$N_t(A) = |\{j \in A : d_j \le t\}|$ yazın. Alt kümeler koşulu korur. Değiştirme aksiyomu için $|I| < |J|$ olsun ve $t$, $N_t(J) \le N_t(I)$ olan en büyük zaman olsun; $t = 0$ bunu sağlar. O zaman $J$'nin son teslim zamanı $t$'den sonra olan işleri $I$'nınkilerden fazladır, bu yüzden bir $e \in J \setminus I$ için $d_e > t$ olur. $s < d_e$ için $N_s(I \cup \{e\}) = N_s(I) \le s$'dir. $s \ge d_e > t$ için $N_s(I \cup \{e\}) = N_s(I) + 1 \le N_s(J) \le s$'dir. Yani $I \cup \{e\}$ bağımsızdır.

Toplam ceza, $\sum_j w_j$ eksi zamanında biten işler kümesinin ağırlığıdır. Bu yüzden, bu küme en büyük ağırlıklı bir bağımsız küme olduğunda en küçüktür ve @thm:grd-rado-edmonds, $w_j$'nin azalan sırasıyla açgözlü yöntemin bunu bulduğunu söyler. Öbür işler ondan sonra, herhangi bir sırayla çalışır.
:::

::: solution exr:grd-boruvka-tight
$1, 2, \dots, n$ yolunu alın ve $\{j, j + 1\}$ ayrıtına $n \nu(j) + j$ ağırlığını verin; burada $\nu(j)$, $j$ içindeki 2'nin üssüdür. $j$ tek sayıysa $j$ köşesinin, $\nu(j) = 0$ olan, $j + 1$'e giden ayrıtı ve $\nu(j - 1) \ge 1$ olan, $j - 1$'e giden ayrıtı vardır; bu yüzden $j + 1$'e giden ayrıtı seçer. Çift bir $j$ köşesi de aynı biçimde $j - 1$'e giden ayrıtı seçer. Yani birinci evre tam olarak $\{2i - 1, 2i\}$ çiftlerini birleştirir. Daraltılmış yol, $\nu(j) \ge 1$ için ağırlıklarla aynı biçimdedir ve tümevarımla her evre bileşen sayısını yarıya indirir. Yani tam olarak $k$ evre olur.

Bir evreden sonra her bileşeni bir köşeye daraltın, ilmekleri atın ve paralel ayrıtlardan en hafifini tutun. Ayrıtları uçlarına göre taban sıralamasıyla sıralamak bunu $O(n + m)$ adımda yapar. Daraltılmış çizge düzlemsel ve basittir, bu yüzden $n' \ge 3$ köşe için en çok $3n' - 6$ ayrıtı vardır. O zaman $p$'inci evre $O(n / 2^{p-1})$ adım sürer ve bütün evreler üzerindeki toplam $O(n)$'dir.
:::

::: solution exr:grd-huffman-paper
Huffman, optimal bir kodun sağlaması gereken koşulları sıralar. Daha olası bir ileti hiçbir zaman daha uzun bir kod kelimesi almaz. En az olası iki ileti, aynı ve en büyük uzunlukta kod kelimelerine sahiptir. En büyük uzunluktaki kod kelimelerinden ikisi yalnızca son basamakta farklıdır; bu, @lem:grd-siblings lemmasıdır. En büyük uzunluktan bir kısa her basamak dizisi bir kod kelimesi olarak ya da bir kod kelimesinin öneki olarak kullanılır; bu, ağacın dolu olduğunu söyler. Sonra en az olası iki iletiyi tek bir iletide birleştirir ve işlemi yineler; bu @thm:grd-huffman içindeki tümevarımdır.

$D$ basamak için ilk birleştirme $n_0$ iletiyi birleştirir; burada $2 \le n_0 \le D$ ve $(N - n_0)/(D - 1)$ bir tam sayıdır. Sonraki birleştirmelerin her biri $D$ iletiyi birleştirir. $D = 3$ ve $N = 4$ için $n_0 = 2$ çıkar. Bu, @exr:grd-ternary-huffman alıştırmasındaki sıklığı 0 olan ek harfle uyuşur; o harf ilk birleştirmede iki gerçek harfle birleşir.
:::

::: solution exr:grd-edmonds-paper
Edmonds, $\max \sum_e w_e x_e$ doğrusal programını politop üzerinde açgözlü algoritmayla çözer. Aynı değere sahip, dual programın bir olurlu çözümünü kurar ve böylece açgözlü kümenin kesirli noktalar arasında da optimal olduğunu ispatlar. Bu her $w$ için geçerli olduğundan, politopun her köşesi bir bağımsız kümenin gösterge vektörüdür.

$U_{1,2}$ için eşitsizlikler $x_1, x_2 \ge 0$, $x_1 \le 1$, $x_2 \le 1$ ve $x_1 + x_2 \le 1$'dir. Çokgen, köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan üçgendir; bunlar $\emptyset$, $\{1\}$ ve $\{2\}$ bağımsız kümelerinin vektörleridir.
:::

::: solution exr:grd-rado-paper
Son kısım için $|I| < |J|$ olsun. 2. özellik gereğince $J$'nin $|I| + 1$ elemanlı bir $J'$ alt kümesi bağımsızdır. Özel durum, $I \cup \{e\}$ bağımsız olacak biçimde bir $e \in J' \setminus I \subseteq J \setminus I$ verir. Yani özel durum 3. özelliği gerektirir ve karşıtı açıktır.

Rado'nun sonucu, @thm:grd-rado-edmonds teoreminin “matroid ise açgözlü yöntem optimaldir” yönüdür. Metindeki ispat yalnızca değiştirme aksiyomunu ve 2. özelliği kullanır, her ispatın böyle olması gerektiği gibi. Karşıtını Edmonds ispatladı [@edmonds1971] ve teorem artık iki adı da taşıyor.
:::

::: solution exr:grd-gale-paper
Gale'in teoremi, @thm:grd-rado-edmonds ispatındaki $w(g_r) \ge w(b_r)$ iddiasıdır; bir taban yerine herhangi bir bağımsız $B$ kümesi için ifade edilmiştir. İspat aynı değiştirme argümanıdır. $w'$ elemanların sırasını koruyan başka bir ağırlıksa, $w'$ için açgözlü yöntem aynı $G$ kümesini seçer. Yani $G$, $w'$ için de her bağımsız kümeye terim terim baskındır ve $w'$ için en büyük ağırlığa sahiptir. Gale bunu, eşlenen kümelerin bir transversal matroid oluşturduğu, kişilerin öncelik sırasıyla işlere atanmasına uygular (@exr:grd-uniform-transversal).
:::

::: solution exr:grd-mst-history
Graham ve Hell, Borůvka yöntemini şöyle anlatır. Her parça, başka bir parçaya giden en kısa ayrıtını alır, parçalar birleşir ve adım yinelenir; bu, @alg:grd-boruvka algoritmasıdır. Tek bir ağaç büyüten ve Prim'in daha sonra yeniden bulduğu 1930 tarihli Jarník yöntemini anlatırlar. Kruskal yöntemini ve 1970'lerin daha hızlı algoritmalarını da anlatırlar. Yao'nun (1975) ve Cheriton ile Tarjan'ın (1976) algoritmaları $O(m \log \log n)$ adımda çalışır.
:::

::: solution exr:grd-english-compute
Project Gutenberg'den “Pride and Prejudice” romanını, lisans metni olmadan kullandık. 26 harfi ve her beyaz boşluk dizisini tek bir boşluk olarak saydık; toplam $N = 691\,086$ harf eder. Boşluğun sıklığı $0.184$'tür ve 3 bit alır; $0.105$ sıklıklı $e$ de öyle. Seyrek harfler $j$, $q$, $x$, $z$ 10 bit alır. Huffman kodu $2\,857\,851$ bite, yani harf başına $4.135$ bite mal olur. Sabit kod 5 bit ister, bu yüzden Huffman yaklaşık $\%17$ tasarruf sağlar. Entropi $H = 4.101$ bittir ve $H \le L < H + 1$ yalnızca $0.034$ farkla sağlanır.
:::
