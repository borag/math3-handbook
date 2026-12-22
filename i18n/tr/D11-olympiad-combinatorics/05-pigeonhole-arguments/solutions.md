---
title: Çözümler
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/solutions.md
source_hash: "e8e49f5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:php-boxes
1. $0, 1, 2, 3, 4, 5, 15$ sayılarını alın. $5, 15$ ikilisi $\{5\}$ kutusunda yer alır; toplamı 20, farkı 10'dur. Başka hiçbir ikili uymaz: $0, \dots, 5$ içindeki ikililerin toplamları ve farkları 1 ile 9 arasındadır, 15 ile $0, \dots, 4$ sayılarından biri ise 15 ile 19 arasında toplam ve 11 ile 15 arasında fark verir.
2. Boş olmayan bir alt küme en az bir sayı içerir ve her sayı en az 10'dur. On sayı farklıdır, bu yüzden en büyüğü en çok 99, bir sonraki en çok 98'dir ve böyle devam eder. Böylece on sayının toplamı en çok $99 + 98 + \dots + 90 = 945$ olur ve her alt kümenin toplamı bundan büyük olamaz.
3. $17 = 10001$ (2 tabanında); 0 ve 4 numaralı bitler var, bu yüzden maske birinci ve beşinci sayıları, yani 12 ve 45'i içerir. $32 = 100000$ (2 tabanında); 5 numaralı bit var, yani altıncı sayı, 57.
:::

::: answer chk:php-averages
1. Satır satır, $1, 2, 3$ üstte, $4, 5, 6$ ortada, $7, 8, 9$ altta olacak biçimde komşuların en büyük farkı 3'tür. 1'den 9'a giden yol en çok $2 + 2 = 4$ adımdır, bu yüzden argüman en az $8/4 = 2$ fark verir. @exr:php-board-n gereğince gerçek değer 3'tür.
2. Kısmi toplamlar $P_0, \dots, P_4 = 0, 1, -1, 0, 1$'dir. $P_0, \dots, P_3$ içindeki en küçük değer yalnızca 2. yerde olan $-1$'dir. 2. yerden başlarsak kısmi toplamlar $1, 2, 3, 1$ olur ve hepsi pozitiftir.
3. Altı problem, bir satırın erkek-hafif problemli hücreleri için $6 \cdot 2 = 12$ sınırını verir. $12 < 21$ olduğundan her kız erkek-ağır bir problem çözmüştür ve bu durumda hafif problemler en çok 10 hücreyi doldurur. 21 sayısı ayrıca $21 - 10 = 11$ hücre verir, bu da satırın yarısından fazladır; böylece $231 + 231 > 441$ olur.
:::

::: answer chk:php-area
1. Bir küçük karedeki dört nokta için $3 \cdot 25$ noktadan fazlası gerekir, yani 76 nokta.
2. $(a, b)$ sırasıyla $(0, 0)$, $(-1, -1)$, $(1, 0)$, $(-2, -1)$, $(0, 1)$ ve $(-1, -2)$ olmak üzere $(a + 0.05, a + 0.95) \times (b + 0.05, b + 0.95)$ biçimindeki altı açık kareyi alın. $p \mapsto -p$ dönüşümü $(a, b)$ karesini $(-a - 1, -b - 1)$ karesine götürür, bu yüzden birleşim simetriktir. Alanı $6 \cdot 0.81 = 4.86$'dır ve hiçbir kafes noktası içermez.
3. $-3 < x < 3$ ve $0.1 < y < 0.9$ olan bütün $(x, y)$ noktalarından oluşan dikdörtgen dışbükeydir ve alanı $4.8$'dir. $0.1$ ile $0.9$ arasında hiçbir tam sayı yoktur, bu yüzden hiçbir kafes noktası içermez.
:::

::: answer chk:php-remainders
1. 3 modülündeki kalanlar $1, 1, 1, 2, 2$'dir. Yalnızca iki kalan görülür ve 1 kalanı üç kez görülür: $1 + 4 + 7 = 12$.
2. 513 ikili gerekir. 513. ikiliden önce 513 eleman gerekir; $2 \cdot 512 = 1024$ eleman kenara ayrıldıktan sonra $1024 + 513 = 1537$ eleman yeter.
3. Bir ikili, iki elemandan bir kare verir: $a b = c^2$. Problem ise çarpımı dördüncü kuvvet olan dört eleman ister ve bir kare genel olarak dördüncü kuvvet değildir. Bu yüzden karelerin kendileri de, kökleri yoluyla ikililere ayrılmalıdır.
:::

::: answer chk:php-schur
1. Birinci renk $1, 4, 7$ sayılarını, ikinci renk $2, 3, 5, 6, 8$ sayılarını içerir. İkinci renkte $2 + 3 = 5$ vardır. Birinci renkte böyle bir üçlü yoktur, çünkü 1 kalanlı iki sayının toplamının kalanı 2'dir.
2. $S_1$ kümesi, durmazsak içindeki hiçbir ayrıtın 1 rengine sahip olmayacağı biçimde seçildi. Bu yüzden $S_1$ içindeki ayrıtlar 2'den 6'ya kadar beş renge sahiptir.
3. Zincir, ilk köşede $16$ ayrıt ister: $\lceil 16/3 \rceil = 6$, sonra $\lceil 5/2 \rceil = 3$ ve ayrıtları iki rengi kullanmayan üç köşe. Yani 17 köşe, başka deyişle $1, \dots, 16$ numaralı üyeler.
:::

::: answer chk:php-patterns
1. En uzun artan alt dizilerin uzunluğu 5'tir, örneğin $3, 4, 5, 6, 8$. En uzun azalan alt dizi $9, 8, 7$ olup uzunluğu 3'tür. $9 = 4 \cdot 2 + 1$ terim için, $r = 4$ ve $s = 2$ ile teorem uzunluğu 5 olan artan ya da uzunluğu 3 olan azalan bir alt dizi vaat eder; burada ikisi de vardır.
2. Eğimler $1$, $3$ ve $5$'tir ve artıyorlar. $y = -x^2$ grafiğindeki noktaların eğimleri azalır, bu yüzden bunlardan herhangi $n$ tanesi bir $n$-başlık oluşturur.
3. Sayım gereğince $\lvert T \rvert \ge f(k, l - 1) \ge 2$.
:::

## Alıştırmalar

::: solution exr:php-name-boxes
(a) Nesneler tam sayılardır, kutular $n$ modülündeki $n$ kalandır. Aynı kalana sahip iki tam sayının farkı $n$'nin katıdır.

(b) Nesneler beş noktadır. $(a, b)$ noktasının kutusu, $a$ ile $b$'nin paritelerinden oluşan ikilidir ve dört kutu vardır. Aynı kutudaki $(a, b)$ ve $(c, d)$ noktaları için $a + c$ ve $b + d$ çifttir, bu yüzden orta nokta $\bigl(\frac{a+c}2, \frac{b+d}2\bigr)$ bir kafes noktasıdır.

(c) Nesneler 51 sayıdır, kutular $\{1, 2\}, \{3, 4\}, \dots, \{99, 100\}$ biçimindeki 50 ikilidir. Aynı kutudaki iki sayı ardışıktır. $m$ ve $m + 1$'in bir ortak böleni farklarını, yani 1'i böler; bu yüzden o bölen 1'dir.
:::

::: solution exr:php-egz-sharp
(a) Dört sayıdan üçü en az bir 0 ve en az bir 1 alır, bu yüzden toplamları 1 ya da 2'dir.

(b) $x$'in kalanı 0 ise $0, 0, x$ alın. Kalanı 1 ise $1, 1, x$ alın; toplamın kalanı $3$ olur. Kalanı 2 ise $0, 1, x$ alın; toplamın kalanı $3$ olur.
:::

::: solution exr:php-triangle-area
@ex:php-fifty-one içindeki gibi, noktalardan üçü kenarı $\frac15$ ve alanı $\frac{1}{25}$ olan küçük bir karede yer alır. Bu üçün üçgeni o karenin içindedir, bu yüzden kenarı $s$ olan bir karenin içindeki bir üçgenin alanının en çok $s^2/2$ olduğunu göstermek kalır. Üçgenin yüksekliği diğer ikisinin arasında olan köşesinden yatay doğruyu çizin. Bu doğru üçgeni, uzunluğu $w \le s$ olan ortak bir yatay kenarı ve bu kenar üzerinde $h_1 + h_2 \le s$ olan $h_1$ ve $h_2$ yükseklikleri bulunan iki üçgene böler. Alan $\frac12 w (h_1 + h_2) \le \frac12 s^2$ olur. $s = \frac15$ ile alan en çok $\frac{1}{50}$'dir.
:::

::: solution exr:php-nine-numbers
(a) Dokuz sayının boş olmayan $2^9 - 1 = 511$ alt kümesi vardır. Toplamları 10 ile $91 + 92 + \dots + 99 = 855$ arasındadır, yani 846 kutu vardır ve bu nesnelerden fazladır. Güvercin yuvası ilkesi hiçbir şey söylemez.

(b) 1'den 100'e kadar sayılardan $k$ tanesi için toplamlar 1 ile $100 + 99 + \dots + (101 - k) = k(201 - k)/2$ arasındadır. $k = 10$ için 955 kutu ve 1023 nesne vardır, sayım işe yarar. $k = 9$ için 864 kutu ve yalnızca 511 nesne vardır. Yani en küçük değer $k = 10$'dur.
:::

::: solution exr:php-schur-three
(a) $0, 1, \dots, 16$ üzerinde tam çizgeyi çizin; $\{i, j\}$ ayrıtı, $\lvert i - j \rvert$ sayısının ülkesinin renginde olsun. Bir köşenin 3 renkte 16 ayrıtı vardır, bu yüzden bunlardan 6'sı bir rengi paylaşır; $S_1$ bunların uzak uçları olsun. $S_1$ içindeki hiçbir ayrıt o renkte değilse, $S_1$'in bir köşesinin 2 renkte 5 ayrıtı vardır ve bunlardan 3'ü bir rengi paylaşır; $S_2$ bunların uzak uçları olsun. $S_2$ içindeki hiçbir ayrıt iki renkten birinde değilse, üç ayrıtı üçüncü renktedir. Her durumda tek renkli bir $i < j < k$ üçgeni vardır ve $j - i$, $k - j$ ve $k - i$ bir ülkenin üyeleridir; ayrıca $(j - i) + (k - j) = k - i$.

(b) Üç sınıfta her sınıf toplamsızdır, D1'in kontrol ettiği gibi (@ex:ram-schur-check). Her sınıfın üyelerini bir ülkeye verin. O zaman hiçbir üyenin numarası aynı ülkeden iki numaranın toplamı ya da bir sayının iki katı olmaz. Yani 13 üye yetmez.
:::

::: solution exr:php-cycle-small
(a) $0, 1, 2, 3, 4$ başlangıçları sırasıyla şunları verir: $1, 2, 1, 2, 1$ kısmi toplamları; sonra $1, 0, \dots$; sonra $-1, \dots$; sonra $1, 0, \dots$; sonra $-1, \dots$. Yalnızca 0 başlangıcı işe yarar. $P_0, \dots, P_4$ kısmi toplamları $0, 1, 2, 1, 2$'dir ve lemmanın dediği gibi en küçük değer 0 yalnızca 0. yerde görülür.

(b) $P_0, \dots, P_{n-1}$ içinde en küçük olan son $s$ yerini alın. @lem:php-cycle ispatındaki gibi, bu kez $P_{k+n} = P_k$ ile, bütün $P_{s+m} \ge P_s$ olur. $1, -1, 1, -1$ için $P_0, \dots, P_3$ kısmi toplamları $0, 1, 0, 1$'dir ve 0 ile 2 başlangıçlarının ikisi de $1, 0, 1, 0$ verir.
:::

::: solution exr:php-cycle-count
$n + 1$ tane $+1$ ve $n$ tane $-1$ terimi olan $\binom{2n+1}{n}$ dizi vardır ve her birinin toplamı 1'dir. $0 < d < 2n + 1$ olmak üzere $d$ yer döndürmenin aynı diziyi verdiğini varsayın. O zaman $g = \gcd(d, 2n + 1)$ yer döndürme de aynı diziyi verir, çünkü $g$, $d$ ile $2n + 1$'in bir tam sayı bileşimidir. Bu yüzden dizi, ilk $g$ teriminin $(2n + 1)/g$ kopyasından oluşur ve toplamı olan 1, $(2n + 1)/g > 1$ sayısının katı olur. Bu imkânsızdır. Yani bir dizinin $2n + 1$ döndürmesi farklıdır ve diziler $2n + 1$ elemanlı sınıflara ayrılır. @lem:php-cycle gereğince her sınıfta bütün kısmi toplamları pozitif olan tek bir dizi vardır. Böylece bunlardan $\binom{2n+1}{n}/(2n + 1)$ tane vardır. $n = 2$ için sayı $10/5 = 2$'dir ve iki dizi $+1, +1, +1, -1, -1$ ile $+1, +1, -1, +1, -1$'dir.
:::

::: solution exr:php-distinct-sums
$M$ en büyük sayı olsun. $2^n$ toplam, 0 ile $nM$ arasında tam sayılardır ve farklıdırlar, bu yüzden $2^n \le nM + 1$ ve $M \ge (2^n - 1)/n$ olur. On sayı için bu $M \ge 1023/10$, yani $M \ge 103$ verir. Demek ki on tane iki basamaklı sayının, aynı toplama sahip iki farklı alt kümesi vardır ve ortak kısım çıkarılınca @prop:php-equal-sums elde edilir. Sekiz sayı için sınır $255/8 < 32$'dir ve Kısım 1'deki sekiz sayının en büyüğü 99'dur.
:::

::: solution exr:php-egz-six
Herhangi üç tam sayıdan ikisinin toplamı çifttir. 11 tam sayıdan böyle bir ikili alın, kenara ayırın ve en az üç tam sayı kaldığı sürece tekrarlayın. Bu, 11, 9, 7, 5 ve 3 tam sayıdan ikililer verir, yani toplamları $2b_1, \dots, 2b_5$ olan beş ayrık ikili. $n = 3$ durumu gereğince beş $b_i$ sayısından üçünün toplamı $3c$'dir. O üç ikilinin altı tam sayısının toplamı $2 \cdot 3c = 6c$'dir.
:::

::: solution exr:php-chess
11 haftada 77 gün vardır ve en çok $11 \cdot 12 = 132$ oyun oynar. $a_i$, ilk $i$ gündeki oyun sayısı olsun. Her gün oynadığı için $1 \le a_1 < a_2 < \dots < a_{77} \le 132$ olur. Ayrıca $22 \le a_1 + 21 < \dots < a_{77} + 21 \le 153$. Bunlar 1 ile 153 arasında 154 sayıdır, bu yüzden ikisi eşittir. Aynı listenin iki sayısı farklıdır, bu yüzden bazı $i$ ve $j$ için $a_j = a_i + 21$ olur ve o zaman $j > i$'dir. $i + 1, \dots, j$ günlerinde $a_j - a_i = 21$ oyun oynar.
:::

::: solution exr:php-chain-space
Noktaları $x$'e göre sıralayın ve $y$ koordinatlarını okuyun. Bu, $n^4 + 1 = n^2 \cdot n^2 + 1$ farklı sayıdan oluşan bir dizidir, bu yüzden $r = s = n^2$ ile @thm:erdos-szekeres gereğince uzunluğu $n^2 + 1$ olan monoton bir alt dizisi vardır. Bu noktaları, hâlâ $x$'e göre sıralı olarak tutun ve $z$ koordinatlarını okuyun. $r = s = n$ ile teoremden, uzunluğu $n + 1$ olan monoton bir alt dizi vardır. Bu noktaların $z$ koordinatları monotondur ve $y$ koordinatları da monotondur, çünkü monoton bir dizinin parçasıdırlar.
:::

::: solution exr:php-subsetsum-run
`randomTwoDigit` yerine 1'den 100'e kadar on farklı sayı döndüren bir fonksiyon koyun. Boş olmayan alt kümelerin toplamları 1 ile $91 + \dots + 100 = 955$ arasındadır, bu yüzden ispat, programın en geç $956$. alt kümede duracağını söyler. 5000 rastgele kümeden oluşan bir çalıştırmada en çok 192 alt küme görüldü, yani sınır yine sıkı olmaktan çok uzaktır. Nedeni @fig:php-opening içindekiyle aynıdır: alt kümelerin toplamları aralığın ortasında toplanır ve çoğu tekrar eder.
:::

::: solution exr:php-ellipse
Elipsin yarı eksenleri $\sqrt c$ ve $\sqrt{c/5}$'tir, bu yüzden alanı $\pi c/\sqrt5$'tir. Elips dışbükeydir ve orijine göre simetriktir, bu yüzden $\pi c/\sqrt5 > 4$ olduğunda, yani $c > 4\sqrt5/\pi \approx 2.85$ olduğunda teorem uygulanır. Gerçekte $(1, 0)$ noktası $c > 1$ olur olmaz elipstedir. $c \le 1$ için orijinden başka hiçbir kafes noktası elipste değildir, çünkü böyle bir nokta için $x^2 + 5y^2 \ge 1$ olur. Teorem burada doğru ama kaba bir cevap verir, çünkü elips kafes noktaları için en iyi şekil değildir.
:::

::: solution exr:php-imo2001-p4
$S(a)$ değerlerini bütün $n!$ permütasyon üzerinden toplayın. Sabit bir $i$ yeri için her $j$ değeri $(n - 1)!$ permütasyonda $i$ yerinde durur, bu yüzden bütün permütasyonlar üzerinden $a_i$'lerin toplamı $(n - 1)! (1 + 2 + \dots + n) = n! \cdot \frac{n + 1}{2}$'dir. $n$ tek sayı olduğundan $\frac{n+1}{2}$ bir tam sayıdır ve
$$ \sum_a S(a) = \sum_{i=1}^n k_i \cdot n! \cdot \frac{n + 1}{2} \equiv 0 \pmod{n!} . $$
Şimdi $n!$ tane $S(a)$ sayısından hiçbir ikisinin $n!$ modülündeki kalanının aynı olmadığını varsayın. O zaman kalanları bir sırayla $0, 1, \dots, n! - 1$'dir ve toplamlarının kalanı şunun kalanıdır:
$$ 0 + 1 + \dots + (n! - 1) = \frac{n!}{2} (n! - 1) \equiv -\frac{n!}{2} \equiv \frac{n!}{2} \pmod{n!} , $$
çünkü $n!$ çifttir. Ama $\frac{n!}{2}$, $n!$ ile bölünmez; bu bir çelişkidir. Yani $b \ne c$ olan iki permütasyonun kalanı aynıdır ve $n!$, $S(b) - S(c)$'yi böler.
:::

::: solution exr:php-egz-product
$2mn - 1$ tam sayı alın. Bunlardan en az $2n - 1$ tanesi kaldığı sürece, toplamı $n$ ile bölünen $n$ tanesini alın ve kenara ayırın. $k$. gruptan önce $2mn - 1 - (k - 1)n$ tam sayı kalır ve bu, $k \le 2m - 1$ için en az $2n - 1$'dir. Böylece toplamları $n b_1, \dots, n b_{2m-1}$ olan $2m - 1$ ayrık grup elde ederiz. $m$ için teorem gereğince $b_i$ sayılarından $m$ tanesinin toplamı $mc$'dir. O $m$ grubun $mn$ tam sayısının toplamı $n \cdot mc$'dir ve $mn$ ile bölünür.
:::

::: solution exr:php-blichfeldt-k
@thm:php-blichfeldt ispatındaki gibi $R$'yi birim hücrelerle kesin ve parçaları $[0, 1) \times [0, 1)$ hücresine taşıyın. Hücrenin bir $z$ noktası için $c(z)$, $z$'yi içeren taşınmış parçaların sayısı olsun. Her $z$ için $c(z) \le k$ ise parçaların toplam alanı en çok hücrenin alanının $k$ katıdır, yani en çok $k$'dir. Toplam alanları $R$'nin alanıdır ve bu $k$'den büyüktür. Bu yüzden bir $z$ noktası, sol alt köşeleri hepsi farklı $u_0, \dots, u_k$ olan hücrelerden gelen $k + 1$ taşınmış parçada bulunur. $z + u_0, \dots, z + u_k$ noktaları $R$ içindedir, farklıdır ve herhangi ikisinin farkı bir $u_i - u_j$ kafes noktasıdır.
:::

::: solution exr:php-tangent
Yedi sayıyı, $t_i$ sayıları $\bigl(-\frac\pi2, \frac\pi2\bigr)$ açık aralığında olmak üzere $\tan t_1, \dots, \tan t_7$ olarak yazın. Bu aralığı uzunluğu $\frac\pi6$ olan altı aralığa bölün. Yedi açıdan ikisi bunlardan birinde yer alır; diyelim $0 \le t_i - t_j \le \frac\pi6$. $x = \tan t_i$ ve $y = \tan t_j$ koyun. O zaman
$$ \tan(t_i - t_j) = \frac{x - y}{1 + xy} , $$
ve payda pozitiftir: $1 + xy = \cos(t_i - t_j)/(\cos t_i \cos t_j)$ ve üç kosinüs de pozitiftir. $\tan$ fonksiyonu $\bigl[0, \frac\pi6\bigr]$ üzerinde arttığından değer $\tan 0 = 0$ ile $\tan \frac\pi6 = \frac{1}{\sqrt3}$ arasındadır.
:::

::: solution exr:php-board-n
Kareleri numaralarının sırasıyla doldurun ve $m$, $m$'nin karesi doldurulduktan sonra bir satırın ya da sütunun dolu olduğu ilk numara olsun. Bunun bir satır olduğunu varsayalım; sütun için satır ve sütun sözcüklerini birbirinin yerine koyun.

$m$. adımdan sonra hiçbir sütun dolu değilse, her sütunun, dolu satırda bir dolu karesi ve bir boş karesi vardır. Yani her sütunda, üstünde ya da altında bir boş kareye komşu dolu bir kare vardır. Bu, $n$ farklı sütunda $n$ komşu ikilisi verir. Dolu kareleri en çok $m$ olan $n$ farklı sayı içerir, bu yüzden bunların en küçüğü en çok $m - n + 1$'dir. Boş komşusu en az $m + 1$ içerir ve fark en az $n$'dir.

$m$. adımdan sonra bir sütun da doluysa, daha önce hiçbir satır ya da sütun dolu olmadığı için $m$'nin karesi ikisini birden tamamlamıştır. Bunun yerine $m - 1$. adımdan sonrasına bakın. Hiçbir satır ya da sütun dolu değildir. $m$'nin sütunundan başka her sütunun, $m$'nin satırında dolu bir karesi vardır ve $m$'nin sütununun $n - 1 \ge 1$ dolu karesi vardır. Yani her sütunda dolu ve boş bir kare vardır ve $m$ yerine $m - 1$ ile aynı argüman en az $m - (m - n) = n$ fark verir.

Sayıları satır satır yazmak tam olarak $n$ olan en büyük farkı verir, bu yüzden $n$, $n + 1$ ile değiştirilemez.
:::

::: solution exr:php-dirichlet-minkowski
Bölge, $y = \alpha x \pm \frac1N$ doğruları arasındaki şeridin, $x = \pm(N + \frac12)$ doğruları arasında kalan kısmıdır. Sınırlıdır, iki şeridin ortak kısmı olarak dışbükeydir ve orijine göre simetriktir. Her $x$ için bölgenin noktaları uzunluğu $\frac2N$ olan bir doğru parçası oluşturur, bu yüzden alan $(2N + 1) \cdot \frac2N = 4 + \frac2N > 4$'tür. @thm:php-minkowski gereğince bölge, $\lvert q \rvert \le N$ ve $\lvert q\alpha - p \rvert < \frac1N$ olan bir $(q, p) \ne (0, 0)$ kafes noktası içerir. $q = 0$ ise $\lvert p \rvert < \frac1N \le 1$ olduğundan $p = 0$ olur ve bu dışlanmıştır. $q < 0$ ise $(q, p)$ yerine $(-q, -p)$ alın. O zaman $1 \le q \le N$.
:::

::: solution exr:php-schur-factorial
$m_r - 1 = r(m_{r-1} - 1) + 1$ eşitliğinden $u_1 = 2$ ile $u_r = r u_{r-1} + 1$ elde ederiz. $v_r = r! \sum_{k=0}^{r} \frac{1}{k!}$ koyun. O zaman $v_1 = 2$ ve
$$ v_r = r \cdot (r - 1)! \sum_{k=0}^{r-1} \frac{1}{k!} + \frac{r!}{r!} = r v_{r-1} + 1 , $$
bu yüzden bütün $r$ için $u_r = v_r$'dir. $v_r$ bir tam sayıdır ve
$$ e \cdot r! - v_r = \sum_{k > r} \frac{r!}{k!} = \frac{1}{r + 1} + \frac{1}{(r + 1)(r + 2)} + \dots < \frac1{r+1} + \frac{1}{(r+1)^2} + \dots = \frac1r \le 1 . $$
Fark pozitiftir, bu yüzden $v_r = \lfloor e \cdot r! \rfloor$ ve $m_r = \lfloor e \cdot r! \rfloor + 1$ olur. $r = 6$ için bu $\lfloor 1957.2 \rfloor + 1 = 1958$'dir.
:::

::: solution exr:php-egz-prime
$2p - 1$ tam sayının $p$ modülündeki kalanlarını alın ve sıralayın: $0 \le a_1 \le a_2 \le \dots \le a_{2p-1} < p$. Bir $i$ için $a_i = a_{i+p-1}$ ise $p$ kalan eşittir ve toplamları $p$ ile bölünür. Aksi hâlde $i = 1, \dots, p - 1$ için $d_i = a_{i+p-1} - a_i$ farkları $p$ ile bölünmez. Her $(a_i, a_{i+p-1})$ ikilisinden bir tam sayı seçin ve buna $a_{2p-1}$'i ekleyin: bu $p$ tam sayıdır ve toplamları, $a_1 + \dots + a_{p-1} + a_{2p-1}$ artı bazı $d_i$'lerin toplamıdır. $d_1, \dots, d_{p-1}$ sayılarının alt kümelerinin toplamlarının $p$ kalanın hepsini aldığını göstermek kalır.

$A$, $p$ modülündeki kalanlardan oluşan bir küme ve $d \not\equiv 0$ olsun. $A + d = A$ ise $A$, her $a$ elemanı için $a, a + d, a + 2d, \dots$ elemanlarını içerir ve $d$'nin $p$ modülünde tersi olduğundan bunlar $p$ kalanın hepsidir. Bu yüzden $\lvert A \rvert < p$ için $A \cup (A + d)$ kümesi $A$'dan daha çok eleman içerir. $A_0 = \{0\}$ ile başlayın ve $A_i = A_{i-1} \cup (A_{i-1} + d_i)$ koyun; bu, $d_1, \dots, d_i$ sayılarının alt kümelerinin toplamlarının kümesidir. Her adım, hepsine ulaşılana kadar en az bir kalan ekler, bu yüzden $A_{p-1}$ $p$ kalanın hepsini içerir. Toplamının kalanı $-(a_1 + \dots + a_{p-1} + a_{2p-1})$ olan alt kümeyi seçin. Alt kümedeki $i$ için $a_{i+p-1}$'i, diğerleri için $a_i$'yi alıp $a_{2p-1}$ ile birlikte kullanmak, toplamı $p$ ile bölünen $p$ tam sayı verir.
:::
