---
title: Çokgenler ve üçgenlemeler
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/04-cgeo-triangulations.md
source_hash: "d52ce75b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çokgen, kenarları denen doğru parçalarından oluşan kapalı bir yoldur. İki kenar yalnızca komşu olduklarında ve yalnızca ortak köşelerinde buluşur. Çokgenler için Jordan eğri teoremi (@thm:col-jordan) gereğince bir çokgenin bir içi ve bir dışı vardır. Bir çokgenin köşegeni, iki köşe arasındaki ve iki ucu dışında çokgenin içinde kalan bir doğru parçasıdır. Dışbükey çokgenler kolay durumdur: orada komşu olmayan iki köşe arasındaki her doğru parçası bir köşegendir. Genel durumda bu doğru parçalarının birçoğu çokgenin dışına çıkar.

## Her çokgenin bir köşegeni vardır

::: lemma lem:cgeo-diagonal (Bir köşegen vardır)
$n \ge 4$ köşeli her çokgenin bir köşegeni vardır.
:::

::: proof
$v$, $x$-koordinatı en küçük olan köşe olsun. Bu özellikte birden çok köşe varsa $y$-koordinatı en küçük olanı alın. Bütün çokgen, $v$ üzerinden geçen düşey doğrunun sağındadır ya da doğrunun üzerindedir. Bu yüzden çokgenin $v$ köşesindeki açısı $180°$'den küçüktür. $u$ ve $w$, $v$'nin komşuları olsun. $v$'nin yakınında $uvw$ üçgeni çokgenin içinde kalır.

$u$, $v$, $w$ dışında hiçbir köşe $uvw$ üçgeninin içinde değilse hiçbir kenar üçgenin içinde bitmeden üçgene giremez ve $uw$ bir köşegendir. Değilse üçgenin içindeki köşeler arasından $uw$ doğrusuna olabildiğince uzak olan bir $x$ köşesi alın. $x$ üzerinden geçen ve $uw$'ye paralel olan doğru, $v$ köşesinde daha küçük bir üçgen ayırır ve bu üçgenin kesin olarak içinde hiçbir köşe yoktur. $vx$ doğru parçasını $x$ dışındaki bir noktada kesen bir kenar, bu küçük üçgene paralel doğrudan girmek ve kesin olarak içindeki bir köşede bitmek zorunda kalırdı. Böyle bir köşe yoktur. Demek ki $vx$ hiçbir kenarı kesmez, $v$'de içeriye doğru başlar ve bir köşegendir.
:::

@fig:cgeo-diagonal iki durumu da gösteriyor. İkinci durumda $uw$ köşegen olamaz, bu yüzden $x$'in seçimi önemlidir.

::: figure fig:cgeo-diagonal {fig=d11-cgeo-diagonal}
İki çokgende de $v$ en soldaki köşedir ve $u$, $w$ onun komşularıdır. Solda: $uvw$ üçgeninde başka köşe yoktur ve $uw$ bir köşegendir. Sağda: $uvw$ üçgeninde dört köşe vardır ve $uw$ doğru parçası çokgenin dışına çıkar. $x$ köşesi $uw$ doğrusuna en uzak köşedir ve $vx$ bir köşegendir.
:::

Bir çokgenin üçgenlemesi, uçları dışında birbiriyle buluşmayan ve çokgeni üçgenlere ayıran köşegenlerden oluşan bir kümedir.

::: theorem thm:cgeo-triangulation (Üçgenlemeler)
$n \ge 3$ köşeli her çokgenin bir üçgenlemesi vardır. Her üçgenleme $n - 3$ köşegen kullanır ve $n - 2$ üçgen içerir.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. Bir üçgen için köşegen gerekmez. $n \ge 4$ için @lem:cgeo-diagonal içindeki bir köşegen çokgeni $n_1$ ve $n_2$ köşeli iki çokgene böler. Köşegenin iki ucu her iki parçaya da ait olduğundan $n_1, n_2 < n$ ve $n_1 + n_2 = n + 2$ olur. Tümevarım hipotezi ile iki parçayı da üçgenleyin.

Sayılar için $n \ge 4$ olan herhangi bir üçgenleme alın. Bu üçgenlemenin en az bir köşegeni vardır ve bu köşegen onu iki parçanın üçgenlemelerine böler. Tümevarımla köşegen sayısı $(n_1 - 3) + (n_2 - 3) + 1 = n - 3$ ve üçgen sayısı $(n_1 - 2) + (n_2 - 2) = n - 2$ olur.
:::

$n - 2$ üçgenin açıları çokgenin açılarını doldurur, bu yüzden $n$ köşeli bir çokgenin açıları toplamı $(n - 2) \cdot 180°$ olur.

## Üç renk ve sanat galerisi

1973'te V. Klee, zemini $n$ köşeli bir çokgen olan bir sanat galerisini gözetlemek için kaç nöbetçi gerektiğini sordu. Bir nöbetçi bir noktada durur ve nöbetçiden çıkan doğru parçasının çokgenden çıkmadan ulaştığı her noktayı görür. Chvátal soruyu iki yıl sonra yanıtladı [@chvatal1975] ve aşağıdaki ispatı Fisk buldu [@fisk1978].

::: lemma lem:cgeo-three-colours (Bir üçgenleme için üç renk)
Üçgenlenmiş bir çokgenin köşeleri üç renkle öyle boyanabilir ki her üçgenin her renkten bir köşesi olur.
:::

::: proof
Köşe sayısı üzerinden tümevarım kullanırız. Bir üçgen için köşelerine üç rengi verin. Değilse üçgenlemenin bir köşegenini alın. Köşegen, çokgeni daha az köşeli iki üçgenlenmiş çokgene böler. Her parçayı tümevarım hipotezi ile boyayın. Her parçada köşegenin iki ucu ortak bir üçgende bulundukları için farklı renklerdedir. İkinci parçanın renklerini, iki uç ilk parçadaki renkleri alacak biçimde yeniden adlandırın. O zaman boyamalar ortak köşelerde uyuşur ve her üçgenin üç rengi olur.
:::

::: theorem thm:cgeo-art-gallery (Sanat galerisi teoremi)
$n \ge 3$ köşeli her çokgen $\lfloor n/3 \rfloor$ nöbetçi ile gözetlenebilir. Her $n \ge 3$ için $\lfloor n/3 \rfloor$ nöbetçi gerektiren $n$ köşeli bir çokgen vardır.
:::

::: proof
Çokgeni @thm:cgeo-triangulation ile üçgenleyin ve köşelerini @lem:cgeo-three-colours ile boyayın. Üç renk sınıfında birlikte $n$ köşe vardır, bu yüzden en küçük sınıfta en çok $\lfloor n/3 \rfloor$ köşe vardır. Bu sınıfın her köşesine bir nöbetçi koyun. Her üçgenin bu renkte bir köşesi vardır ve bir üçgenin köşesindeki nöbetçi, üçgen dışbükey olduğu için bütün üçgeni görür. Üçgenler çokgeni örter, bu yüzden nöbetçiler çokgenin tamamını görür.

İkinci önerme için $k = \lfloor n/3 \rfloor$ olsun ve @fig:cgeo-gallery içindeki, $k$ dişli ve $3k$ köşeli tarağı alın. Tabanı ince bir şerittir. Bir dişin ucunu gören bir nokta, o dişin içinde ya da şeridin onun hemen altındaki kısmında bulunur. Yeterince ince bir şerit için bu kısımlar farklı dişler için ayrıktır. Bu yüzden her dişin kendi nöbetçisi gerekir. $n = 3k + 1$ ya da $3k + 2$ için, $n$ köşe elde etmek üzere tarağın alt kenarını bir ya da iki noktada biraz bükün.
:::

::: figure fig:cgeo-gallery {fig=d11-cgeo-gallery}
Solda: 11 köşeli bir çokgen, 8 köşegenle 9 üçgene ayrılmış. Köşeler üç renk taşır ve her üçgenin her renkten bir köşesi vardır. En küçük renk sınıfında 3 köşe var, daire içine alınmış, ve oradaki nöbetçiler bütün çokgeni gözetler. Sağda: 4 dişli ve 12 köşeli bir tarak, 4 nöbetçi gerektirir.
:::

İspat, Bölüm 5 ve Bölüm 8'deki gibi bir boyama üzerine kurulu bir güvercin yuvası argümanıdır: üç sınıf $n$ köşeyi paylaşır, bu yüzden bir sınıfta köşelerin en çok üçte biri vardır. Geometrik işi boyama yapar.

## 2006 kenarlı çokgen

::: example ex:cgeo-imo2006 (IMO 2006, Problem 2)
$P$ düzgün bir 2006 kenarlı çokgen olsun. $P$'nin bir köşegeninin uç noktaları $P$'nin sınırını, her biri $P$'nin tek sayıda kenarından oluşan iki parçaya ayırıyorsa bu köşegene iyi denir. $P$'nin kenarlarına da iyi denir. $P$'nin, hiçbir ikisinin $P$'nin iç bölgesinde ortak noktası olmayan 2003 köşegenle üçgenlere ayrıldığını varsayın. Böyle bir düzenlemede ortaya çıkabilecek, iki iyi kenarı olan ikizkenar üçgenlerin en büyük sayısını bulun.

Bu, Ljubljana'da yapılan olimpiyatın 2. problemidir [@imo2006]. Cevap 1003'tür. Problemi $2m$ köşeli düzgün bir çokgen için çözeriz ve cevap $m$ olur.
:::

Düzgün bir $2m$ kenarlı çokgenin köşeleri bir çember üzerindedir. Ayrışımın bir üçgeninin köşeleri çokgenin köşelerinde olsun. Üç kenarı sınırı keser ve her kenar için, üçüncü köşeyi içermeyen sınır parçasındaki çokgen kenarlarını sayarız. Bu üç sayıya üçgenin $a$, $b$, $c$ yayları diyelim. O zaman $a + b + c = 2m$ olur.

$a$ yaylı bir kenar sınırı $a$ ve $2m - a$ kenarlı parçalara böler ve bu sayıların tek ya da çift olması aynıdır. Bu yüzden kenar, ancak ve ancak $a$ tek sayı ise iyidir. Üçgenin iki kenarı, ancak ve ancak yayları eşitse eşittir, çünkü bir çemberde yayları eşit olan kirişler eşittir ve $a = 2m - b$ olsaydı $c = 0$ olurdu. $a + b + c$ çift olduğu için ya hiçbir yay ya da tam olarak iki yay tek sayıdır. Yani bir üçgen ancak ve ancak iki yayı eşit ve tek sayı ise iki iyi kenarlı bir ikizkenar üçgendir; böyle üçgenlere iyi-ikiz diyelim. O zaman üçüncü yay çifttir.

::: lemma lem:cgeo-iso-region (Bir bölge için sınır)
$AB$, ayrışımın bir kenarı ya da köşegeni olsun. $L$, $A$ ile $B$ arasındaki sınırın iki parçasından biri olsun ve $s$ kenarlı olsun, $s \le m$. O zaman ayrışımın en çok $s/2$ iyi-ikiz üçgeni, $AB$ ile $L$ arasındaki bölgede bulunur.
:::

::: proof
$s$ üzerinden tümevarım kullanırız. $s = 1$ ise $AB$ bir kenardır ve bölgede üçgen yoktur. $s \ge 2$ olsun. Ayrışımın bölge içinde $AB$ üzerinde duran üçgeninin üçüncü köşesi $C$, $L$ üzerindedir. $a$ ve $b$, $L$'nin $A$'dan $C$'ye ve $C$'den $B$'ye kenar sayıları olsun. Böylece $a + b = s$ ve $a, b \ge 1$ olur. Bölgedeki diğer üçgenler $AC$ ve $CB$ bölgelerinde bulunur ve tümevarım hipotezine göre bunlarda en çok $\lfloor a/2 \rfloor$ ve $\lfloor b/2 \rfloor$ iyi-ikiz üçgen vardır.

$ABC$'nin yayları $a$, $b$ ve $2m - s$'dir ve $2m - s \ge m \ge s > a, b$ olur. $ABC$ iyi-ikiz ise eşit ve tek sayı olan iki yayı $a$ ve $b$ olmalıdır. O zaman toplam en çok $\frac{a-1}{2} + \frac{b-1}{2} + 1 = \frac{s}{2}$ olur. $ABC$ iyi-ikiz değilse toplam en çok $\frac{a}{2} + \frac{b}{2} = \frac{s}{2}$ olur.
:::

::: proposition prop:cgeo-isosceles (2006 kenarlı çokgen)
Düzgün bir $2m$ kenarlı çokgenin, kesişmeyen $2m - 3$ köşegenle üçgenlere ayrıldığı her ayrışımda en çok $m$ üçgen iyi-ikizdir ve bazı ayrışımlarda tam olarak $m$ tane vardır.
:::

::: proof
$O$ çokgenin merkezi olsun. $O$ ayrışımın bir köşegeni üzerindeyse bu köşegen sınırı her biri $m$ kenarlı iki parçaya böler ve @lem:cgeo-iso-region en çok $\frac{m}{2} + \frac{m}{2} = m$ iyi-ikiz üçgen verir.

Değilse $O$, ayrışımın $a$, $b$, $c$ yaylı bir $ABC$ üçgeninin içindedir. Bir çembere çizilmiş bir üçgen merkezi yalnızca her yayı çemberin yarısından küçükse içerir, yani $a, b, c < m$. Lemma, $ABC$'nin kenarlarının ötesindeki üç bölgeye uygulanır. $ABC$ iyi-ikiz ise, örneğin $a = b$ tek ve $c$ çift ise toplam en çok $\frac{a-1}{2} + \frac{b-1}{2} + \frac{c}{2} + 1 = m$ olur. Değilse toplam en çok $\frac{a + b + c}{2} = m$ olur.

Örnek için köşeleri çokgenin çevresinde $P_0, P_1, \dots, P_{2m-1}$ diye numaralandırın. İndisleri $2m$ modunda alarak $P_{2i} P_{2i+2}$ biçimindeki $m$ köşegen, yayları 1, 1 ve $2m - 2$ olan $P_{2i} P_{2i+1} P_{2i+2}$ biçimindeki $m$ üçgeni çokgenden ayırır. Her biri iyi-ikizdir. Geriye kalan $m$ kenarlı $P_0 P_2 \dots P_{2m-2}$ çokgenini $m - 3$ köşegen daha üçgenler. Bu, problemin istediği gibi toplam $2m - 3$ köşegen kullanır ve @fig:cgeo-2006 bunu $m = 6$ için gösterir.
:::

::: figure fig:cgeo-2006 {fig=d11-cgeo-2006}
Solda: 9 köşegenle ayrılmış düzgün bir 12 kenarlı çokgen. Boyalı altı üçgen iyi-ikizdir, bu yüzden $m = 6$ sınırına ulaşılır. Sağda: @lem:cgeo-iso-region içindeki adım. $AB$ köşegeni 6 kenarlı bir parça ayırır ve $ABC$ üçgeninin bu parçadaki yayları $a = b = 3$'tür, dolayısıyla $AC = CB$ olur ve ikisi de iyidir.
:::

Resmi çizen betik sınırı bilgisayarla da kontrol eder: $m = 2, \dots, 9$ için düzgün $2m$ kenarlı çokgenin bütün ayrışımları üzerinde çalışan bir dinamik program iyi-ikiz üçgenlerin en büyük sayısını bulur ve bu sayı her seferinde $m$'dir.

::: check chk:cgeo-triangulations
1. 10 köşeli bir çokgenin bir üçgenlemesinde kaç köşegen ve kaç üçgen vardır?
2. Dışbükey bir beşgenin kaç üçgenlemesi vardır?
3. Dışbükey bir $v_1 \dots v_6$ altıgeni $v_1 v_3$, $v_1 v_4$ ve $v_1 v_5$ köşegenleriyle üçgenleniyor. Onu @lem:cgeo-three-colours ile boyayın. Üç sınıf kaçar köşeden oluşur ve nöbetçi nerede durmalıdır?
4. Düzgün bir 12 kenarlı çokgende yayları $3, 3, 6$ olan, yayları $2, 2, 8$ olan ve yayları $1, 5, 6$ olan üçgenlerden hangileri iyi-ikizdir?
:::
