---
title: Çözümler
source: content/D11-olympiad-combinatorics/11-construction-proofs/solutions.md
source_hash: "9bcf1512"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cons-bound-and-example
1. @ex:cons-kings içindeki her blokta en çok bir şah vardır. 16 blok ve 16 şah var, bu yüzden hiçbir blok boş değildir ve her blokta tam olarak bir şah vardır.
2. $n = 9$ için $\lfloor \sqrt{8} \rfloor = 2$, $n = 10$ için 3, $n = 17$ için 4 bulunur.
3. 0\. satır $0 \cdot 2 + 0$ olduğundan kalesi 0. sütundadır. 1, 2 ve 3. satırların kaleleri 2, 1 ve 3. sütunlardadır. 0 ve 1. satırlar 0 ve 2. sütunlarda, 1 ve 2. satırlar 2 ve 1. sütunlarda, 2 ve 3. satırlar 1 ve 3. sütunlarda kale tutar. Bu ikililerin her biri $\{0, 1\}$, $\{1, 2\}$ ve $\{2, 3\}$ sütun ikililerinin her biriyle kesişir.
4. Sütun blokları, 1. sütunun yanındaki 2'den $k^2 + 1$'e kadar olan sütunlardır. Bunlar yalnızca $k^2 + 1 \le n$ olduğunda vardır.
:::

::: answer chk:cons-induction
1. $G_4$ kodu şudur: $0000$, $0001$, $0011$, $0010$, $0110$, $0111$, $0101$, $0100$, $1100$, $1101$, $1111$, $1110$, $1010$, $1011$, $1001$, $1000$. İlk ve son kelime yalnızca ilk yerde farklıdır.
2. $G_3$ listesi $000$, $001$, $011$, $010$, $110$ ile başlar, bu yüzden $110$ 4. sıradadır.
3. Köşeler $0$ ve $1$ kelimeleridir. Dört ok şunlardır: $00$, yani $0$'da bir ilmek, sonra $0$'dan $1$'e giden $01$, sonra $1$'den $0$'a giden $10$ ve $1$'de bir ilmek olan $11$.
4. $0011$ kelimesinin, çember boyunca okunan pencereleri $00$, $01$, $11$, $10$'dur. $0101$ kelimesinin pencereleri $01$, $10$, $01$, $10$'dur ve $00$ eksiktir.
5. $w \ne v$ olan bir $w$'de duran yürüyüş, $w$'ye girerken çıkandan bir ok fazla kullanmıştır. Giriş derecesi çıkış derecesine eşit olduğundan kullanılmamış bir ok hâlâ $w$'den çıkar ve yürüyüş orada durmaz.
:::

::: answer chk:cons-greedy
1. $\frac{3}{7} = \frac{1}{3} + \frac{1}{11} + \frac{1}{231}$. $\frac{1}{3}$'ten sonra kalan $\frac{2}{21}$, $\frac{1}{11}$'den sonra kalan $\frac{1}{231}$'dir.
2. $n = 1$ için $\frac{1}{n} \le \frac{p}{q}$ eşitsizliği $p \ge q$ demek olurdu. Ama $p < q$.
3. Tutar 6'dır. Açgözlü yöntem $4 + 1 + 1$ öder ama $3 + 3$ iki madenî para kullanır. 1'den 5'e kadar olan tutarlar için açgözlü ödemeler $1$, $1 + 1$, $3$, $4$, $4 + 1$ en iyisidir.
4. Köşeleri döngü boyunca $v_1, \dots, v_6$ diye numaralayın. $v_1$'i seçin: bu, $v_6, v_1, v_2$'yi siler ve $v_3 v_4 v_5$ yolunu bırakır. Sonra $v_4$'ü seçmek 2 büyüklüğünde bir küme, önce $v_3$'ü sonra $v_5$'i seçmek 3 büyüklüğünde bir küme verir. Sınır $6/3 = 2$ vaat eder.
:::

::: answer chk:cons-algorithms
1. $B_j$ içindeki bir madenî paraya $2^{6-j}$ ağırlığını verin. Tür 1 bir hamle $2^{6-j}$ ağırlığını alır ve $2 \cdot 2^{5-j}$ ekler, bu yüzden toplam ağırlık değişmez. Başlangıçta $32 + 16 + 8 + 4 + 2 + 1 = 63$'tür ve $B_6$ içindeki her madenî paranın ağırlığı 1'dir.
2. $(2, 0, 0) \to (1, 2, 0) \to (1, 1, 2) \to (1, 0, 4) \to (0, 4, 0)$. Son adım, birinci kutudaki tür 2 hamledir.
3. 100 toplamı 3'e bölündüğünde kalan 1 olur. Bu yüzden 0 ve 1 kalanlı kutuları adlandırır ve üçüncü kutu 2 kalanlı kutudur.
4. $z$ kartı $Z$ içindedir ve @lem:cons-change, $z - 1$'i $Y$ içine, $z + 1$'i $X$ içine koyar.
:::

::: answer chk:cons-sharp
1. $12 = 2^3 + 4$ olduğundan 12. satırın kırmızı dairesi $2 \cdot 4 + 1 = 9$. sıradadır.
2. $k$ sayısı her üçgen için işlemelidir. Hiçbir yolda $\lfloor \log_2 n \rfloor + 1$'den fazla kırmızı daire bulunmayan tek bir üçgen, daha büyük bir $k$'nin başarısız olduğunu gösterir. Öbür eşitsizlik her üçgen hakkında bir önermedir ve tek bir örnek onu ispatlayamaz.
3. $S_1 = 1$. 2. satırda $2, 1$ sayıları vardır, bu yüzden $S_2 = 3$. 3. satırda $2, 2, 2$ sayıları vardır, bu yüzden $S_3 = 6$. Sınır $1$, $1 \cdot 2 + 0 + 1 = 3$ ve $1 \cdot 3 + 2 + 1 = 6$ verir, yani eşitlikle sağlanır.
4. Amy bir döngüdeki ilk kırmızı taşı koyduğunda Eren karşı yeri alır. Döngünün öbür iki yeri kırmızı taşa $\sqrt{5}$ uzaklıktadır, bu yüzden Amy onları hiçbir zaman kullanamaz.
:::

## Alıştırmalar

::: solution exr:cons-kings-seven
Cevap 16'dır. $r$ ve $c$ değerleri $\{1, 3, 5, 7\}$ içinde olan $(r, c)$ hücrelerine şah koyun. Bu hücrelerden herhangi ikisi bir satırda ya da sütunda en az 2 farklıdır, bu yüzden hiçbir iki şah birbirine saldırmaz. Sınır için tahtayı şu parçalara bölün: 1'den 6'ya kadar olan satır ve sütunlarda dokuz $2 \times 2$ blok, 7. sütunda üç $1 \times 2$ parça, 7. satırda üç $2 \times 1$ parça ve tek hücre $(7, 7)$. Bunlar 16 parçadır. Bir parçanın herhangi iki hücresi birbirine değer, bu yüzden her parçada en çok bir şah vardır.
:::

::: solution exr:cons-rooks-small
(a) Satırları ve sütunları 1'den başlayarak numaralayın. 1'den 6'ya kadar olan satırların kalelerini 1, 3, 5, 2, 4, 6. sütunlara koyun. Ardışık üç satır $\{1, 3, 5\}$, $\{3, 5, 2\}$, $\{5, 2, 4\}$ ya da $\{2, 4, 6\}$ sütunlarını tutar. Bu kümelerin her biri $\{1, 2, 3\}$, $\{2, 3, 4\}$, $\{3, 4, 5\}$ ve $\{4, 5, 6\}$ sütun bloklarının her biriyle kesişir.

(b) Ardışık üç satır, üç farklı sütunda üç kale tutar. Üç sütunluk bir blok yalnızca iki sütun bırakır, bu yüzden üç kaleden biri blok içindedir.

$n = 6$ ve $n = 5$ için @prop:cons-rooks sırasıyla $k = \lfloor \sqrt{5} \rfloor = 2$ ve $k = \lfloor \sqrt{4} \rfloor = 2$ verir. Yani iki maddede de olduğu gibi, boş $3 \times 3$ karesi olmayan bir yerleştirme vardır.
:::

::: solution exr:cons-gray-four
$G_4$ kodu @chk:cons-induction cevabındadır. $t = 0, 1, \dots, 14$ için değişen bit şu basamaklardadır:

$$
0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0.
$$

$t + 1 = 1, 2, \dots, 15$ sayıları ikilik tabanda tam olarak bu kadar sıfırla biter: örneğin $8 = 1000_2$ 3 sıfırla biter ve $0100$'den $1100$'e adım 3. basamaktaki biti değiştirir.
:::

::: solution exr:cons-de-bruijn-small
$0011$ kelimesinin pencereleri $00$, $01$, $11$, $10$'dur. İkinci dizinin, çember boyunca okunan pencereleri $0000$, $0001$, $0010$, $0100$, $1001$, $0011$, $0110$, $1101$, $1010$, $0101$, $1011$, $0111$, $1111$, $1110$, $1100$ ve $1000$'dir. Bunlar 4 uzunluğundaki 16 kelimenin her biridir ve her biri bir kez geçer.
:::

::: solution exr:cons-egyptian-run
$\frac{3}{7} = \frac{1}{3} + \frac{1}{11} + \frac{1}{231}$, @chk:cons-greedy içindeki gibi. $\frac{5}{6}$ için ilk adım $\frac{1}{2}$'yi alır ve $\frac{1}{3}$ bırakır, bu yüzden $\frac{5}{6} = \frac{1}{2} + \frac{1}{3}$. $\frac{2}{9}$ için $\frac{1}{5} \le \frac{2}{9} < \frac{1}{4}$ olduğundan ilk adım $\frac{1}{5}$'i alır ve $\frac{10 - 9}{45} = \frac{1}{45}$ bırakır. Yani $\frac{2}{9} = \frac{1}{5} + \frac{1}{45}$. Kontroller: $\frac{77 + 21 + 1}{231} = \frac{99}{231} = \frac{3}{7}$, $\frac{3 + 2}{6} = \frac{5}{6}$ ve $\frac{9 + 1}{45} = \frac{2}{9}$.
:::

::: solution exr:cons-coins-seven
Tutar 14'tür. Açgözlü yöntem beş madenî parayla $10 + 1 + 1 + 1 + 1$ öder, $7 + 7$ ise iki madenî para kullanır. Daha küçük $a$ tutarları için açgözlü yöntem en iyisidir. $a < 7$ ise yalnızca 1'lik madenî paralar sığar. $7 \le a \le 9$ ise bir ödeme en çok bir 7'lik kullanır ve açgözlü yöntem de bir tane kullanır, bu yüzden en iyisidir. $10 \le a \le 13$ ise açgözlü yöntem $a - 9$ madenî para kullanır. 10'luk madenî para olmayan bir ödeme en çok bir 7'lik, dolayısıyla en az $1 + (a - 7) = a - 6$ madenî para kullanır ve bu daha fazladır.
:::

::: solution exr:cons-gray-formula
$g(t) = t \oplus \lfloor t/2 \rfloor$ yazın. $d$ üzerinde tümevarım kullanırız. $d = 1$ için $g(0) = 0$ ve $g(1) = 1$ olur, bu $G_1$'dir. İddianın $G_d$ için doğru olduğunu varsayın. $t < 2^d$ için $G_{d+1}$ içindeki $t$ sırası, bir 0 ve ardından $G_d$ içindeki $t$ sırasını tutar ve $g(t)$ sayısının $d$ basamağındaki biti $0$'dır. Bu yüzden iddia orada geçerlidir.

Şimdi $0 \le s < 2^d$ olmak üzere $t = 2^d + s$ olsun. Yansımaya göre $G_{d+1}$ içindeki $t$ sırası, bir 1 ve ardından $G_d$ içindeki $2^d - 1 - s$ sırasını tutar. $\bar s = 2^d - 1 - s$ yazın; yani $\bar s = s \oplus (2^d - 1)$, $s$'nin $d$ bitinin değiştirilmiş hâlidir. $g(t)$ sayısının $d$ basamağındaki biti 1'dir. Alt $d$ biti $s \oplus (2^{d-1} + \lfloor s/2 \rfloor)$'dir, çünkü $t$'nin üst biti $\lfloor t/2 \rfloor$ sayısının $d - 1$ basamağına geçer. Tümevarıma göre ihtiyacımız olan kelime şudur:

$$
g(\bar s) = \bar s \oplus \lfloor \bar s / 2 \rfloor = s \oplus (2^d - 1) \oplus \lfloor s/2 \rfloor \oplus (2^{d-1} - 1) = s \oplus \lfloor s/2 \rfloor \oplus 2^{d-1}.
$$

Bu, $g(t)$ sayısının alt $d$ bitine eşittir.
:::

::: solution exr:cons-de-bruijn-letters
$k = 1$ için $0, 1, \dots, q - 1$ dizisi işe yarar. $k \ge 2$ için $D_k$ gibi bir çizge kurun: köşeler $k - 1$ uzunluğundaki $q^{k-1}$ kelimedir ve her $x_1 \dots x_k$ kelimesi $x_1 \dots x_{k-1}$'den $x_2 \dots x_k$'ye giden bir oktur. Her $w$ köşesinden çıkan $wa$ biçiminde $q$ ok, ona giren $aw$ biçiminde $q$ ok vardır. Yürüyüş, herhangi bir hedef kelimenin harflerini birer birer ekleyebildiği için çizge bağlantılıdır. @lem:cons-directed-euler gereğince çizgenin $q^k$ oklu bir Euler devresi vardır. Oklarının son harfleri, @thm:cons-de-bruijn ispatındaki gibi diziyi oluşturur. $q = 3$ ve $k = 2$ için $001021122$ dizisinin pencereleri $00$, $01$, $10$, $02$, $21$, $11$, $12$, $22$, $20$'dir.
:::

::: solution exr:cons-de-bruijn-three
Dizi $x_1 \dots x_8$ olsun ve $x_1 x_2 x_3 = 000$ olsun. $x_4 = 0$ ise $000$ penceresi iki kez görünür; $x_8 = 0$ ise $x_8 x_1 x_2$ penceresi yine $000$ olur. Bu yüzden dizi $0001abc1$ biçimindedir ve pencereleri $000$, $001$, $01a$, $1ab$, $abc$, $bc1$, $c10$, $100$'dür. $111$ kelimesi bir pencere olmalıdır. Bu, $a = b = 1$ ile $1ab$, ya da $abc$, ya da $b = c = 1$ ile $bc1$ olabilir.

$a = b = 1$ ise $c = 1$, $111$'i iki kez görünür kılar; $c = 0$ ise $00011101$ çıkar ve bu işe yarar. $abc = 111$ ise $1ab = 111$ de olur. $b = c = 1$ ve $a = 0$ ise $00010111$ çıkar ve bu işe yarar. Yani tam olarak iki dizi vardır.
:::

::: solution exr:cons-egyptian-split
(a) $\frac{1}{n + 1} + \frac{1}{n(n + 1)} = \frac{n + 1}{n(n + 1)} = \frac{1}{n}$.

(b) $k = 3$ için $1 = \frac{1}{2} + \frac{1}{3} + \frac{1}{6}$. Toplamı 1 olan $k$ farklı payda verildiğinde $d$ en büyükleri olsun ve $\frac{1}{d}$ yerine $\frac{1}{d + 1} + \frac{1}{d(d + 1)}$ yazın. $d \ge 2$ olduğundan yeni paydalar $d$'den büyüktür ve birbirinden farklıdır. Böylece $k + 1$ farklı payda elde ederiz ve $k$ üzerinde tümevarım ispatı bitirir.

(c) $a < b$ olmak üzere $1 = \frac{1}{a} + \frac{1}{b}$ olsun. O zaman $\frac{1}{a} > \frac{1}{2}$, yani $a = 1$ ve bu durumda $\frac{1}{b} = 0$ olur, bu imkânsızdır.
:::

::: solution exr:cons-boxes-finite
Durumu, doğal sayıların $(b_1, \dots, b_6)$ listesi olarak yazın. $B_j$ üzerindeki tür 1 bir hamle $b_j$'yi 1 azaltır ve yalnızca daha sonra gelen $b_{j+1}$'i değiştirir. $B_k$ üzerindeki tür 2 bir hamle $b_k$'yi 1 azaltır ve yalnızca $b_{k+1}$ ile $b_{k+2}$'yi değiştirir. İki durumda da listelerin ilk farklı olduğu yer seçilen kutunun yeridir ve yeni liste orada daha küçüktür. Böylece her hamle durumu @def:mono-lex sıralamasında düşürür. @thm:mono-lex-wellfounded gereğince sonsuz bir azalan zincir yoktur, bu yüzden her hamle dizisi sonludur.
:::

::: solution exr:cons-knights
Cevap 32'dir. At hamlesi açık renkli bir kareden koyu renkli bir kareye gider, bu yüzden açık renkli karelerdeki 32 at birbirine saldırmaz. Sınır için tahtayı 2 satır ve 4 sütunluk sekiz parçaya bölün. $r \in \{1, 2\}$, $c \in \{1, 2, 3, 4\}$ olan $(r, c)$ hücreli bir parçada

$$
(1, 1)\text{ ve }(2, 3), \quad (1, 2)\text{ ve }(2, 4), \quad (1, 3)\text{ ve }(2, 1), \quad (1, 4)\text{ ve }(2, 2)
$$

ikilileri birbirinden bir at hamlesi uzaklıktadır. Her ikili en çok bir at tutar, bu yüzden her parça en çok 4, tahta en çok 32 at tutar.
:::

::: solution exr:cons-stones-small
Cevap $4m^2$'dir. @prop:cons-stones ispatı, sayılar değiştirilerek aynen işler. $x + y$ çift olan $8m^2$ yer vardır. Amy'nin $i$. hamlesinden önce oyuncular $2(i - 1)$ taş koymuştur ve bu, $i \le 4m^2$ için $8m^2$'den küçüktür, bu yüzden Amy en az $4m^2$ taş koyar. Tahta 4'e 4 yerlik $m^2$ bloğa, dolayısıyla $4m^2$ döngüye ayrılır. Eren'in stratejisiyle her döngüye en çok bir kırmızı taş düşer.
:::

::: solution exr:cons-japanese-four
(a) Kırmızı daireler 1'den 4'e kadar olan satırlarda sırasıyla 1, 1, 3, 1. sıralardadır. Bir yol, 1'den başlayan ve her adımda 0 ya da 1 artan sıralarıyla verilir. $1111$, $1112$, $1122$, $1123$, $1222$, $1223$, $1233$, $1234$ yollarında sırasıyla 3, 2, 2, 2, 1, 1, 2, 2 kırmızı daire vardır. Yani en iyi yolda 3 vardır.

(b) $S_1 = M_1 = 1$. Sonra $S_2 \ge 1 + 1 + 1 = 3$ ve $M_2 \ge 3/2$, yani $M_2 \ge 2$. Sonra $S_3 \ge 3 + 2 + 1 = 6$ ve $M_3 \ge 2$. Sonra $S_4 \ge 6 + 2 + 1 = 9$ ve $M_4 \ge 9/4$, yani $M_4 \ge 3$. Demek ki 4 satırlı her üçgenin 3 kırmızı daireli bir yolu vardır ve $n = 4$ için cevap $3 = \lfloor \log_2 4 \rfloor + 1$'dir.
:::

::: solution exr:cons-coins-best
$a$ tutarının, en az madenî parayla yapılan bir ödemesini alın. Bu ödemede en çok bir 1'lik vardır, çünkü $1 + 1$, $2$ olabilir. En çok iki 2'lik vardır, çünkü $2 + 2 + 2$, $5 + 1$ olabilir. $2 + 2 + 1$ yoktur, çünkü bu $5$ olabilir. En çok bir 5'lik vardır, çünkü $5 + 5$, $10$ olabilir. Her değişiklik daha az madenî para kullanır. Yani 10'dan küçük madenî paraların değeri en çok $5 + 2 + 2 = 9$'dur.

Böylece ödeme, açgözlü yöntemin yaptığı gibi $\lfloor a/10 \rfloor$ tane 10'luk kullanır. $r < 10$ kalan olsun. 1'likler ve 2'likler en çok $2 + 2 = 4$ verir, bu yüzden ödeme, açgözlü yöntemin yaptığı gibi, ancak ve ancak $r \ge 5$ ise bir 5'lik kullanır. Kalan $r' \le 4$, en çok iki 2'lik ve en çok bir 1'likle ödenir, $2 + 2 + 1$ ile değil. Yani $r' = 4$ için $2 + 2$, $r' = 3$ için $2 + 1$, $r' = 2$ için $2$, $r' = 1$ için $1$ gelir. Bu yine açgözlü ödemedir. Yani açgözlü yöntem en iyisidir.
:::

::: solution exr:cons-egyptian-code
Böyle 773 kesir vardır. Açgözlü açılımları 1 ile 6 terim arasındadır ve 7 kesir 6 terim ister: $\frac{27}{29}$, $\frac{30}{31}$, $\frac{33}{41}$, $\frac{34}{41}$, $\frac{36}{41}$, $\frac{35}{47}$ ve $\frac{39}{47}$. En büyük son payda şuradan gelir:

$$
\frac{35}{47} = \frac{1}{2} + \frac{1}{5} + \frac{1}{23} + \frac{1}{832} + \frac{1}{1498987} + \frac{1}{6740884579520}.
$$

Son paydanın 13 basamağı vardır, bu yüzden `Egyptian` fonksiyonunun yaptığı gibi, daha uzun çalıştırmalar için bir program 64 bitten büyük tam sayılara ihtiyaç duyar.
:::

::: hint exr:cons-fleas
Cevap $k \ge \frac{1}{N - 1}$'dir. $k \ge \frac{1}{N - 1}$ ise en soldaki nokta her zaman en sağdakinin üzerinden atlasın. Komşular arasındaki her yeni aralık, önceki $N - 1$ aralığın toplamının $k$ katıdır, yani en az onların ortalaması kadardır. $N - 1$ hamleden sonra bütün aralıklar pozitiftir ve o andan sonra hiçbir aralık en küçüklerinden küçük olmaz. $k < \frac{1}{N - 1}$ ise $M$ en büyük konum, $S$ konumların toplamı, $D = NM - S$ ve $c = \frac{1}{k} - (N - 1) > 0$ olsun. $M$'yi $\delta$ kadar yukarı taşıyan bir sıçramanın $D$'yi en az $c\delta$ kadar düşürdüğünü ve $M$'yi değiştirmeyen bir sıçramanın $D$'yi düşürdüğünü gösterin. Böylece $M + D/c$ hiçbir zaman büyümez ve $M$, $M + D/c$ ifadesinin ilk değerinin altında kalır.
:::

::: hint exr:cons-caro-wei
@ex:cons-independent içindeki açgözlü kuralı değiştirin: derecesi en küçük olan bir $v$ köşesi seçin ve onu komşularıyla birlikte silin. Silinen her $u$ köşesinin $d(u) \ge d(v)$ olduğundan silinen köşeler toplama en çok $(d(v) + 1) \cdot \frac{1}{d(v) + 1} = 1$ ekler. Köşeleri silmek diğerlerinin derecelerini artırmaz, bu yüzden kalan çizgenin toplamı eskisinden en çok 1 eksiktir. Köşe sayısı üzerinde güçlü tümevarım kullanın. Karşılaştırma için $d(v) \le \Delta$ kullanın ve $n$ köşeli bir yıldıza bakın.
:::

::: hint exr:cons-line-graph
Bir dizinin $w_1, w_2, \dots, w_{2^k}$ pencerelerini, $w_1 = 0 \dots 0$ ile başlayarak sırayla okuyun. Art arda iki pencere $k - 1$ harfte örtüşür, bu yüzden kapsadıkları $k + 1$ uzunluğundaki kelime $D_{k+1}$ içinde $w_i$'den $w_{i+1}$'e giden bir oktur ve $w_{2^k}$'dan $w_1$'e giden de bir oktur. Karşıtı için bir Hamilton döngüsüne $0 \dots 0$ köşesinden başlayın ve her köşenin ilk harfini yazın. @exr:cons-de-bruijn-three alıştırması gereğince $D_4$ içinde 2 Hamilton döngüsü vardır.
:::

::: hint exr:cons-prefer-one
Kurala göre hiçbir kelime iki kez görünmez. Önce, çalıştırmanın yalnızca son $k - 1$ harfi sıfır olduğunda durduğunu gösterin. Son $k - 1$ harf, tümü sıfır olmayan bir $u$ kelimesi oluşturuyorsa $u$ başlangıçta geçmez, bu yüzden $u$'nun her geçişinden önce bir harf vardır. $u$'nun geçişlerini ve $0u$, $1u$, $u0$, $u1$ kelimelerini sayın. Sonra kural $u0$'ı yalnızca $u1$ daha önce görünmüşse ekler. Yani bir $xu$ kelimesi eksikse ve $u$ tümüyle sıfır değilse $u0$ da eksiktir: yine sayın. Eksik kelime $10 \dots 0$ olana kadar bu adımı tekrarlayın. Çalıştırmanın sonunda $k - 1$ uzunluğundaki $0 \dots 0$ kelimesi, biri başta olmak üzere üç kez geçer, bu yüzden $10 \dots 0$ görünmüştür.
:::
