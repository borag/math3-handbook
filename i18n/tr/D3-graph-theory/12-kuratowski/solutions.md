---
title: Çözümler
source: content/D3-graph-theory/12-kuratowski/solutions.md
source_hash: "1b99e516"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kur-plane-graphs
1. @prop:kur-triangulation-edges gereğince $3 \cdot 12 - 6 = 30$ ayrıtı ve $2 \cdot 12 - 4 = 20$ yüzü vardır. Yirmiyüzlü buna bir örnektir.
2. $C_5$'in iki yüzü vardır, iç ve dış yüz, ve her ayrıt bu ikisini ayırır. Bu yüzden dualin, beş paralel ayrıtla birleşen iki köşesi vardır.
3. Hayır. 8 köşeli maksimal düzlemsel bir çizgenin $3 \cdot 8 - 6 = 18$ ayrıtı vardır. Küpün her kare yüzünün içine bir köşegen sığar.
:::

::: answer chk:kur-minors
1. İkisi için de evet. $Q_3$'ün köşelerini 3 bitlik kelimeler olarak yazın. $\{000, 001\}$, $\{010, 110\}$, $\{100, 101\}$ ve $\{011, 111\}$ dal kümeleri birer ayrıttır ve herhangi ikisi bir ayrıtla birleşir, bu yüzden $K_4$ bir minördür. Altbölüntü için $000$, $001$, $010$, $100$ dal köşelerini alın. $000$ köşesi diğer üçüne komşudur ve $001, 011, 010$ ile $001, 101, 100$ ve $010, 110, 100$ yolları geri kalanları birleştirir.
2. $C_4$ döngüsü.
3. $K_5$'in bir altbölüntüsünün beş dal köşesi vardır ve her birinin derecesi 4'tür. Diğer köşelerin derecesi 2'dir.
:::

::: answer chk:kur-kuratowski
1. $H_2$ çiziminin, $xy$ ayrıtında $H_1$'in bir yüzüne konduğu adım. $H_2$ çiziminin tamamı $xy$'nin bir yanında kalmalıdır, böylece $xy$'nin yanında $H_1$'in bir yüzüne sığar.
2. 1\. durum, çünkü iki köşe de $P_i$ yolu üzerindedir.
3. $G/e - z$ çizgesinde $z$'nin çevresindeki yüz bir $C$ döngüsüyle sınırlanmalıdır. $G/e$ 3-bağlantılı olduğunda $G/e - z$ 2-bağlantılı olur, bu yüzden bu, @prop:kur-face-cycles ile sağlanır.
:::

::: answer chk:kur-tutte
1. Dördüncü köşenin komşuları üçgenin üç köşe noktasıdır, bu yüzden bu köşe onların ortalamasına, yani üçgenin ağırlık merkezine gider.
2. Teorem, dış yüzü $C$ ile sınırlanan, kesişmesiz bir çizim verir. $C$ hiçbir çizimde bir yüzü sınırlamıyorsa böyle bir çizim yoktur.
3. Merkezle dış döngünün bir ayrıtının oluşturduğu beş üçgen ve dış döngünün kendisi. Euler formülünün dediği gibi $2 - 6 + 10 = 6$ yüz vardır.
:::

::: answer chk:kur-planarity-test
1. $02$ ve $13$ köşegenleri parçacıklardır. Her birinin kabul edilebilir yüzleri iç ve dış yüzdür ve iki köşegen çakışır.
2. Tek bir $a$ bağlanma noktası olan bir parçacık, $G$'nin geri kalanından $a$ ile ayrılırdı, bu yüzden $a$ bir kesim köşesi olurdu. Bir kirişin iki bağlanma noktası vardır.
3. $G$ üzerinde bir çalıştırma, sonra 10 ayrıtın her biri için birer çalıştırma.
:::

::: answer chk:kur-four-color
1. $G - v$ düzlemseldir ve daha küçüktür, bu yüzden bir 4-boyaması vardır. $v$'nin üç komşusu en çok üç renk kullanır ve $v$ dördüncüyü alır.
2. $8 - 6 - 4 \cdot \frac15 = \frac65$.
3. Bütün köşelerinin derecesi 5'tir, bu yüzden her ayrıt derecesi 5 olan iki köşeyi birleştirir.
:::

::: answer chk:kur-heawood
1. $\sqrt{193} \approx 13.9$ ve $\sqrt{241} \approx 15.5$, bu yüzden $H(4) = 10$ ve $H(5) = 11$.
2. $K_8$'in 28 ayrıtı vardır, ama $n = 8$ ve $g = 1$ ile @eq:kur-genus-edges en çok $3 \cdot 8 = 24$ ayrıta izin verir.
3. $g = (2 - 10 + 20 - 8)/2 = 2$.
:::

::: answer chk:kur-formal-proof
1. Her ayrıt için iki tane olmak üzere $2m$ dart vardır ve $\alpha$'nın her devrinin uzunluğu 2'dir: bir dart ve onun tersi.
2. Coq'un denetleyicisi, onu çalıştıran bilgisayar ve yazılım, ve tanımlarının ne demek istediğimizi söylemesi gereken biçimsel önerme.
:::

## Alıştırmalar

::: solution exr:kur-cube-dual
Küpün altı yüzü altı köşe verir ve iki köşe, yüzler bir ayrıtı paylaştığında, yani karşılıklı olmadıkça komşudur. Bu, 6 köşeli, 12 ayrıtlı ve 8 yüzlü sekizyüzlüdür, @prop:kur-dual-faces de bunu söyler. Aynı biçimde sekizyüzlünün duali, 8 köşeli, 12 ayrıtlı ve 6 yüzlü küptür.
:::

::: solution exr:kur-dual-dual
$F$, $G^{*}$'ın bir yüzü olsun. Sınırında, $G$'nin bir $e$ ayrıtını bir noktada kesen bir $e^{*}$ ayrıtı vardır. Bu noktanın yakınında $e$'nin bir parçası $F$ içindedir. $e$'yi oradan $e^{*}$'dan uzaklaşacak biçimde izleyin. $G^{*}$ ile yalnızca kesişim noktasında buluşur, bu yüzden $F$ içinde kalır ve ucu, yani $G$'nin bir köşesi, $F$ içinde yer alır. Demek ki $G^{*}$'ın her yüzü $G$'nin bir köşesini içerir. @prop:kur-dual-faces gereğince $n$ yüz ve $n$ köşe vardır, bu yüzden her yüz tek bir köşe içerir.

Şimdi $G^{*}$'ın her yüzündeki $G$ köşesini $(G^{*})^{*}$'ın köşesi olarak kullanın. $e$ ayrıtı $e^{*}$'ı bir kez kestiği için $e$'nin iki ucu $u$ ve $v$, $e^{*}$'ın iki yanında yer alır. Bu yüzden $(G^{*})^{*}$'ın $e^{*}$'ı geçen ayrıtı $u$ ile $v$'yi birleştirir ve onu $e$ boyunca çizebiliriz. Dolayısıyla $(G^{*})^{*} = G$.
:::

::: solution exr:kur-dual-loops
$e^{*}$ ayrıtı ancak ve ancak $e$'nin iki yanı aynı yüzdeyse bir ilmektir. @thm:kur-plane-facts teoreminin 1. maddesi gereğince bu, ancak ve ancak $e$ hiçbir döngü üzerinde değilse, yani $e$ bir köprüyse olur. Bunu $G^{*}$'a uygulayın ve @exr:kur-dual-dual alıştırmasını kullanın: $(e^{*})^{*} = e$, ancak ve ancak $e^{*}$ ayrıtı $G^{*}$'ın bir köprüsüyse $G$'nin bir ilmeğidir. Özellikle bir düzlem üçgenlemesinin dualinde köprü yoktur.
:::

::: solution exr:kur-petersen-two-ways
Petersen çizgesinin bir çizimi olduğunu varsayın. Çizgede daha kısa döngü olmadığı için her yüzün uzunluğu en az 5'tir, bu yüzden $5f \le 2m = 30$ ve $f \le 6$. Euler formülü $f = 2 - 10 + 15 = 7$ verir, bu bir çelişkidir.

İkinci ispat için dış döngüyü $0, \dots, 4$, iç köşeleri $5, \dots, 9$ diye numaralayın. $i + 5$ köşesi $i$'ye bağlı ve iç ayrıtlar $57, 79, 96, 68, 85$ olsun. İç köşe 5'i silin. $0$, $7$ ve $8$ köşelerinin derecesi artık 2'dir ve geri kalan, $\{1, 3, 9\}$ ve $\{2, 4, 6\}$ parçalarıyla $K_{3,3}$'ün bir altbölüntüsüdür. $0$, $7$ ve $8$'den geçen yollar $14$, $29$ ve $36$ ayrıtlarını verir. @fig:kur-subdivision içindeki resimde ise bunun yerine bir dış köşe silinir.
:::

::: solution exr:kur-k44-matching
Parçalar $\{a_1, \dots, a_4\}$ ve $\{b_1, \dots, b_4\}$ olsun ve $a_i b_i$ ayrıtlarını silin. $Q_3$'ü 3 bitlik kelimelerle yazın: ağırlığı çift sayı olan her kelime, tümleyeni dışında ağırlığı tek sayı olan üç kelimeye komşudur. Demek ki bir mükemmel eşlemesi silinmiş $K_{4,4}$, düzlemsel olan $Q_3$'tür. Bir mükemmel eşlemesi silinmiş $K_6$ da düzlemsel olan sekizyüzlüdür.
:::

::: solution exr:kur-cubic-minor
@def:kur-minor tanımından sonraki açıklamaya göre bir topolojik minör bir minördür. Tersine, $V_h$ kümeleri $H$'nin $G$ içindeki dal kümeleri olsun ve @thm:kur-k5-k33-minor ispatındaki gibi $H$'nin her ayrıtı için $G$'den bir ayrıt seçin. Her $V_h$ en çok üç seçilmiş ayrıtla buluşur. @lem:kur-tripod ya da, üçten az olduklarında, bir yol ya da tek bir köşe, $V_h$ içinde, bu ayrıtların uçlarına yalnızca merkezde buluşan yollarla bağlı bir merkez verir. Merkezler, yollar ve seçilmiş ayrıtlar $H$'nin bir altbölüntüsünü oluşturur.
:::

::: solution exr:kur-outerplanar
1. $G$ dış düzlemselse, $v$'yi dış yüze koyun ve onu bu yüzün sınırında yer alan bütün köşelere bağlayın. Tersine, $G + v$'yi çizin ve $v$'yi ayrıtlarıyla birlikte silin. $v$'nin noktası artık $G$'nin bir yüzündedir ve $G$'nin bütün köşeleri bu yüzün sınırındadır. @thm:kur-plane-facts teoreminin 3. maddesi gereğince bu yüz dış yüz olabilir.

2. $K_4 + v = K_5$ ve $K_{2,3} + v$ içinde $K_{3,3}$ vardır, bu yüzden 1. madde gereğince ne $K_4$ ne de $K_{2,3}$ dış düzlemseldir; altbölüntüleri ve onları içeren çizgeler de dış düzlemsel değildir. Tersine, $G$ dış düzlemsel olmasın. 1. madde ve @thm:kur-kuratowski gereğince $G + v$'nin bir Kuratowski alt çizgesi $K$ vardır. $v \notin K$ ise $K \subseteq G$ olur ve $K$, $K_4$'ün ya da $K_{2,3}$'ün bir altbölüntüsünü içerir. $v$ bir dal köşesiyse $K - v$, $K_4$'ün ya da $K_{2,3}$'ün bir altbölüntüsüdür. $v$ bir yolun iç köşesiyse $K - v$, bir ayrıtı eksik $K_5$'in ya da $K_{3,3}$'ün bir altbölüntüsüdür. Bunlar $K_4$'ün ve $K_{2,3}$'ün altbölüntülerini içerir.
:::

::: solution exr:kur-program-planarity
Bir parçasının içinde bir ayrıt bulunan $K_{3,3}$ düzlemsel değildir ve program $K_{3,3}$'ün kendisini döndürür. Bir mükemmel eşlemesi silinmiş $K_6$ düzlemsel olan sekizyüzlüdür. $Q_4$ düzlemsel değildir: 16 köşeli ve 32 ayrıtlı iki parçalı bir çizgedir ve $2 \cdot 16 - 4 = 28$'den fazla ayrıtı vardır. Program $K_{3,3}$'ün bir altbölüntüsünü bulur. Bir köşesi silinmiş Petersen çizgesi, @exr:kur-petersen-two-ways alıştırmasındaki gibi, kendisi $K_{3,3}$'ün bir altbölüntüsüdür. `TestExercises` fonksiyonu dört cevabı da kontrol eder.
:::

::: solution exr:kur-tutte-prism
Denklemler $3 p_i = u_i + p_j + p_k$ biçimindedir, burada $\{i, j, k\} = \{1, 2, 3\}$. $P = p_1 + p_2 + p_3$ ve $S = u_1 + u_2 + u_3$ alıp bunları toplayın: $3P = S + 2P$, yani $P = S$. Sonra $3 p_i = u_i + P - p_i$, yani $p_i = (u_i + S)/4$. $S = (3, 3)$ ile $p_1 = (3/4, 3/4)$, $p_2 = (3/2, 3/4)$ ve $p_3 = (3/4, 3/2)$ buluruz. `Tutte` fonksiyonunun köşe noktalarıyla $S = (3, 5)$ olur ve iç köşeler $(3/4, 5/4)$, $(1, 3/2)$ ve $(5/4, 9/4)$ noktalarına gider.
:::

::: solution exr:kur-tutte-two-connected
$abcd$ karesini ve $a$ ile $b$'ye bağlı bir $x$ köşesini alın. Çizge 2-bağlantılıdır ve $x$, $ab$ kenarının orta noktasına gider. Bozulan adım sonuncusudur: $D = \{x\}$ kümesinin $C$ üzerinde yalnızca $a$ ve $b$ komşuları vardır. Bunlar $x$'i $c$ ve $d$'den ayırır ve $G$ yalnızca 2-bağlantılı olduğu için bu bir çelişki değildir. İkinci örnek için iki komşu $x$ ve $y$ köşesini hem $a$'ya hem $c$'ye bağlayın. $3x = a + c + y$ ve $3y = a + c + x$ denklemleri $x = y = (a + c)/2$ verir.
:::

::: solution exr:kur-dmp-k33
Parçalar $\{0, 1, 2\}$ ve $\{3, 4, 5\}$ olsun ve $0, 3, 1, 4, 2, 5$ döngüsüyle başlayın. Parçacıklar $04$, $15$ ve $23$ kirişleridir ve her birinin iki kabul edilebilir yüzü vardır. Algoritmanın $04$'ü içeriye çizdiğini varsayalım. İç kısım $0, 3, 1, 4$ ve $4, 2, 5, 0$ yüzlerine bölünür. Şimdi $15$'in tek kabul edilebilir yüzü dıştır, bu yüzden oraya gider ve dış kısım, köşeleri $\{1, 4, 2, 5\}$ ve $\{5, 0, 3, 1\}$ olan yüzlere bölünür. $23$ kirişi hem $2$'yi hem $3$'ü içeren bir yüz ister ve dört yüzün hiçbirinde ikisi birden yoktur. Algoritma “düzlemsel değil” çıktısını verir.
:::

::: solution exr:kur-blocks
Düzlemsel bir çizgenin alt çizgesi düzlemseldir, bu yüzden düzlemsel bir çizgenin blokları düzlemseldir. Karşıtı için blok sayısı üzerinden tümevarım kullanın ve bileşenleri yan yana çizin. Birden fazla bloğu olan bağlantılı bir çizgenin, yalnızca bir $x$ kesim köşesi içeren bir $B$ bloğu vardır. $G - (V(B) \setminus \{x\})$ çizgesini tümevarımla çizin ve @thm:kur-plane-facts teoreminin 3. maddesi gereğince $B$'yi $x$ dış yüzünde olacak biçimde çizin. $B$'nin çizimini küçültün ve $x$'in iki kopyası aynı noktada olacak şekilde $x$'te bir yüzün içine koyun.
:::

::: solution exr:kur-degree-five-count
@eq:kur-charge gereğince $\sum_d (d - 6)\, n_d = -12$. Derecesi 6 olan köşeler 0 katkı yapar, bu yüzden $-n_5 + \sum_{d \ge 7} (d - 6)\, n_d = -12$. Dolayısıyla $n_5 \ge 12$ ve $T$'nin en az 12 köşesi vardır. Yirmiyüzlünün tam 12 köşesi vardır ve hepsinin derecesi 5'tir.
:::

::: solution exr:kur-heawood-table
Değerler $4, 7, 8, 9, 10, 11, 12, 12, 13, 13, 14$'tür. $x = (7 + \sqrt{1 + 48 g})/2$ sayısı $(x - 3)(x - 4) = 12 g$ denkleminin büyük köküdür ve $(x - 3)(x - 4)$, $x \ge 4$ için artar. Bu yüzden $h = \lfloor x \rfloor$ için $(h - 3)(h - 4) \le 12 g$ olur ve $h + 1 > x$ olduğundan $(h - 2)(h - 3) > 12 g$ olur. `TestHeawood` fonksiyonu bunu $g \le 10$ için kontrol eder.
:::

::: solution exr:kur-k4-rotation
Her köşenin derecesi 3'tür ve iki devirli sırası vardır, bu da $2^4 = 16$ döndürme sistemi verir. Bunlardan ikisinin 4 yüz yürüyüşü vardır ve cinsi 0'dır: düzlem çizimi ve onun ayna görüntüsü. Diğer 14'ünün 2 yüz yürüyüşü vardır ve cinsi 1'dir. @thm:kur-genus-integer gereğince $2 - 4 + 6 - f$ çifttir, bu yüzden $f$ çifttir.
:::

::: solution exr:kur-genus-k5-k33
İki çizge de düzlemsel değildir, bu yüzden cinsleri en az 1'dir. İkisi de $K_7$'nin alt çizgesidir. @cor:kur-k7-torus sonucundaki cinsi 1 olan döndürme sistemini bunlara kısıtlayın. @thm:kur-genus-integer ispatına göre ayrıtları ve köşeleri silmek $\Phi$'yi azaltmaz, bu yüzden cins en çok 1 kalır.

İki parçalı bir çizgede her kapalı yürüyüşün uzunluğu çifttir ve uzunluğu 2 olan bir yüz yürüyüşü yalnızca $K_2$'de görülür. Bu yüzden $n \ge 3$ ile her yüz yürüyüşünün uzunluğu en az 4'tür, $4f \le 2m$ olur ve $n - m + m/2 \ge 2 - 2g$ eşitsizliğinden $m \le 2(n - 2 + 2g)$ çıkar. $K_{3,3}$ için bu $9 \le 8 + 4g$ olur ve $g \ge 1$ olduğunun ikinci bir ispatıdır.
:::

::: solution exr:kur-genus-kn-lower
$m = n(n - 1)/2$ ile @eq:kur-genus-edges, $n^2 - n \le 6n - 12 + 12 g$ biçimini alır, yani $(n - 3)(n - 4) = n^2 - 7n + 12 \le 12 g$. $K_8$ için bu $g \ge 20/12$ verir, yani $\gamma(K_8) \ge 2$. @thm:kur-ringel-youngs gereğince cins tam olarak 2'dir.
:::

::: solution exr:kur-papers-kuratowski
Kuratowski'nin makalesi düzlemdeki eğrilerle ve kümelerle çalışır ve ispatı en küçük bir karşı örneği birçok durumla inceler. Thomassen'in ispatında @thm:kcon-contractible-edge teoremi, tümevarımın bir ayrıtı daraltıp 3-bağlantılı kalmasını sağlar. Sonra @lem:kur-extend-embedding lemmasının üç durumu uzun çözümlemenin işini yapar. Wagner'in makalesi minörlü biçimi, @thm:kur-wagner teoremini verir. Ayrıca $K_5$ minörü olmayan bütün çizgeleri betimler: bunlar düzlemsel çizgelerden ve 8 köşeli tek bir çizgeden birbirine yapıştırılarak elde edilir.
:::

::: solution exr:kur-papers-drawing
3-bağlantılı bir çizgede her iç köşenin, hepsi o doğru üzerinde değilse, kendisinden geçen her doğrunun iki yanında komşuları vardır. Yüzlerdeki açıların sayımıyla birlikte bu, kesişmeleri dışarıda bırakır. Hopcroft ve Tarjan'ın testi derinlik öncelikli aramayı kullanır. Arama ağacının yollarını birer birer ekler ve her yolun olası yanlarını yığınlarda tutar, böylece her ayrıt sınırlı sayıda işlenir.
:::

::: solution exr:kur-papers-four-color
Robertson, Sanders, Seymour ve Thomas'ın ispatında okuyucu, indirgenebilirliği ve kaçınılmazlığı kontrol eden programlara, derleyiciye ve bilgisayara, ve argümanın elle yazılmış kısımlarına güvenir. Gonthier'nin ispatında okuyucu Coq'un denetleyicisine ve biçimsel önermeye güvenir. Ringel ve Youngs, $K_n$'nin doğru cinste döndürme sistemlerini, $n$'nin 12 modülündeki her kalan sınıfı için ayrı bir kuruluşla oluşturur. Alt sınır @exr:kur-genus-kn-lower alıştırmasıdır ve Heawood'un argümanı (@thm:kur-heawood) $g \ge 1$ için kromatik sayıyı hiçbir konfigürasyon kullanmadan sınırlar. Yani bilgisayara gerek yoktur.
:::
