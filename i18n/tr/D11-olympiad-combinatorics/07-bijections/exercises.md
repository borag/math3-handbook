---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/07-bijections/exercises.md
source_hash: "b5a33c4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bij-compositions-k {level=1}
(a) 7'nin 3 parçalı kaç bileşimi vardır? @ex:bij-compositions içindeki resimde çubukları ikinci ve altıncı noktadan sonra olan bileşim, 7'nin hangi bileşimidir? (b) $n$'nin $k$ parçalı bileşimlerinden, her parçası en az 2 olanların sayısının $\binom{n - k - 1}{k - 1}$ olduğunu gösterin. Her parçadan 1 çıkarın.
:::

::: exercise exr:bij-ones-twos {level=1}
$f_n$, bütün parçaları tek sayı olan $n$ bileşimlerinin sayısı ve $g_n$, $n$'nin 1 ve 2 parçalarından oluşan bileşimlerinin sayısı olsun; $g_0 = 1$. (a) Tek sayı olan her $2j + 1$ parçasını, bir 1 parçası ve ardından $j$ tane 2 parçasıyla değiştirin. Bunun, bütün parçaları tek sayı olan $n$ bileşimlerinden, 1'lerden ve 2'lerden oluşan ve 1 ile başlayan $n$ bileşimlerine bir birebir eşleme verdiğini ve bu yüzden $n \ge 1$ için $f_n = g_{n-1}$ olduğunu gösterin. (b) $n \ge 2$ için $g_n = g_{n-1} + g_{n-2}$ olduğunu gösterin; böylece $g_n$ sayıları $1, 1, 2, 3, 5, 8, \dots$ Fibonacci sayılarıdır. $f_5 = 5$ olduğunu bir listeyle kontrol edin.
:::

::: exercise exr:bij-catalan-read {level=1}
@sec:bij-catalan içindeki dönüşümleri $UDUUDD$ Dyck kelimesi için kullanın. Onun ikili ağacını, $abcd$ için parantezlemesini ve köşeleri $0, 1, 2, 3, 4$ olan beşgenin üçgenlemesini bulun. @fig:bij-catalan-family içindeki sütununu bulun.
:::

::: exercise exr:bij-cycle-small {level=1}
$1, 1, -1, 0, 1, -1, 1$ dizisinin bir çember üzerindeki iyi başlangıçlarını bulun. @fig:bij-cycle-lemma içindeki gibi kısmi toplamların yürüyüşünü çizin ve iyi başlangıçların sayısının toplam olduğunu kontrol edin.
:::

::: exercise exr:bij-glaisher-small {level=1}
@thm:bij-glaisher içindeki $g$ dönüşümünü $k = 2$ ile kullanın. (a) $g(7 + 3 + 3 + 1 + 1 + 1 + 1)$ değerini bulun. (b) $g(\lambda) = 8 + 4 + 3 + 2$ olan ve bütün parçaları tek sayı olan $\lambda$ bölüntüsünü bulun.
:::

::: exercise exr:bij-franklin-eight {level=1}
8'in bölüntülerinden, parçaları birbirinden farklı olanları listeleyin. Onları Franklin hamlesiyle eşleyin ve @thm:bij-pentagonal teoreminin söylediği gibi $e(8) = o(8)$ olduğunu kontrol edin.
:::

::: exercise exr:bij-rotation-three {level=1}
@prop:bij-imo1995 ispatında $p = 3$ alın. (a) $\{1, 2, 5\}$ ve $\{3, 4, 6\}$ kümelerinin yörüngelerini, toplamları 3 modülünde yazarak bulun. (b) $\{1, \dots, 6\}$ kümesinin 3 elemanlı ve toplamı 3'e bölünen 8 alt kümesini listeleyin.
:::

::: exercise exr:bij-imo1989-small {level=1}
@prop:bij-imo1989 içinde $n = 2$ alın; eşler $1, 3$ ve $2, 4$ olsun. $\{1, 2, 3, 4\}$ kümesinin P özelliği olmayan 8 permütasyonunu listeleyin ve her birinin ispattaki $f$ dönüşümü altındaki görüntüsünü bulun. 8 görüntünün birbirinden farklı olduğunu ve her birinde yan yana duran tek bir eş ikilisi bulunduğunu kontrol edin.
:::

::: exercise exr:bij-ballot {level=2}
Bir seçimde A adayı $a$ oy, B adayı $b$ oy alıyor ve $a > b$. Oylar rastgele bir sırayla, tek tek sayılıyor. (a) @prop:bij-good-words önermesini kullanarak A'nın sayım boyunca kesin önde olma olasılığının $(a - b)/(a + b)$ olduğunu gösterin. (b) $a = 3$ ve $b = 2$ için sıraları listeleyin ve $1/5$ değerini kontrol edin. (c) Bu ispatı, @thm:ballot teoreminin yansıma ile ispatıyla karşılaştırın.
:::

::: exercise exr:bij-ternary {level=2}
Üçlü ağaç, bir yaprak ya da her biri bir üçlü ağaç olan sol, orta ve sağ alt ağaca sahip bir iç düğümdür. (a) $n$ iç düğümlü bir üçlü ağacın $2n + 1$ yaprağı olduğunu gösterin. (b) Ağacı önsırada okuyun: önce kök, sonra sol, orta ve sağ alt ağaç. Yaprak için $1$, iç düğüm için $-2$ yazın, sonra kelimeyi ters çevirin. Bunun, $n$ iç düğümlü üçlü ağaçlardan, $2n + 1$ tane $1$ ve $n$ tane $-2$ harfi içeren ve kısmi toplamlarının hepsi pozitif olan kelimelere bir birebir eşleme olduğunu gösterin. (c) @thm:bij-cycle-lemma lemmasını kullanarak böyle $\frac{1}{2n + 1} \binom{3n}{n}$ ağaç olduğunu gösterin. $n = 1$ ve $n = 2$ için ağaçları çizerek kontrol edin.
:::

::: exercise exr:bij-handshakes {level=2}
Yuvarlak bir masanın etrafında sırayla $1, \dots, 2n$ diye numaralanmış $2n$ kişi oturuyor. Aynı anda $n$ ikili hâlinde el sıkışıyorlar ve hiçbir iki kol kesişmiyor. 1. kişiden başlayarak masayı dolaşın; eşi sonra gelen kişi için $U$, eşi önce gelen kişi için $D$ yazın. Bunun, $2n$ uzunluğundaki Dyck kelimelerine bir birebir eşleme verdiğini, dolayısıyla el sıkışma biçimlerinin sayısının $C_n$ olduğunu gösterin. $n = 3$ için 5 biçimi çizin.
:::

::: exercise exr:bij-staircase {level=2}
(a) $k \ge 1$ olsun. Birbirinden farklı $k$ parçası olan $n$ bölüntülerinin sayısının, tam $k$ parçası olan $n - \binom{k}{2}$ bölüntülerinin sayısına eşit olduğunu gösterin. Diyagramın satırlarından $k - 1, k - 2, \dots, 1, 0$ hücre çıkarın. (b) Bunu $n = 10$ ve $k = 3$ için iki listeyle kontrol edin.
:::

::: exercise exr:bij-surjection-zero {level=2}
$m, n \ge 1$ olsun. $X$, $S \subseteq [n]$ ve $h$, $[m]$'den $[n] \setminus S$ kümesine bir fonksiyon olmak üzere $(S, h)$ ikililerinin kümesi olsun; işaret $(-1)^{\lvert S \rvert}$ olsun. (a) İşaretlerin toplamının $\sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)^m$ olduğunu gösterin. (b) $\varphi$, $[n]$ içinde $h$'nin değeri olmayan en küçük elemanı $S$'ye koysun ya da $S$'den çıkarsın. $\varphi$'nin işaret değiştiren bir involüsyon olduğunu gösterin ve sabit noktalarını bulun. (c) Toplamın $m < n$ için 0, $m = n$ için $n!$ olduğunu çıkarın.
:::

::: exercise exr:bij-subset-sums-p {level=2}
$p$, tek sayı olan bir asal olsun. $\{1, 2, \dots, p\}$ kümesinin, her büyüklükteki, toplamı $p$'ye bölünen alt kümelerinin sayısının $(2^p - 2)/p + 2$ olduğunu gösterin. Her elemana 1 ekleyen ve $p + 1$'i 1 olarak okuyan kaydırmayı kullanın. $p = 3$ ve $p = 5$ için 4 ve 8 değerlerini listelerle kontrol edin.
:::

::: exercise exr:bij-binary-partitions {level=2}
$b(n)$, $n$'nin 2'nin kuvvetlerinden oluşan bölüntülerinin sayısı olsun; $b(0) = 1$. (a) $m \ge 0$ için $b(2m + 1) = b(2m)$ olduğunu gösterin. Bir 1 parçası kullanın. (b) $m \ge 1$ için $b(2m) = b(2m - 1) + b(m)$ olduğunu gösterin. 1 parçası olup olmamasına göre ayırın; hiç yoksa parçaları ikiye bölün. (c) $n \le 10$ için $b(n)$ değerlerini hesaplayın ve 6'nın 6 bölüntüsünü listeleyin.
:::

::: exercise exr:bij-compute {level=2 compute=true}
Bu bölümdeki sayımları kaba kuvvetle kontrol eden bir program yazın. (a) @prop:bij-lamps içindeki lambalar için $n = 2, 3$ ve $k = n, n + 2, n + 4$ değerlerinde $N$ ve $M$'yi hesaplayın ve $N = 2^{k - n} M$ olduğunu kontrol edin. (b) @prop:bij-imo1995 için $p = 3, 5, 7$ değerlerinde iyi alt kümeleri sayın. (c) $n \le 10$ için $2n$ uzunluğundaki Dyck kelimelerini sayın ve $\binom{2n}{n}/(n + 1)$ ile karşılaştırın.
:::

::: exercise exr:bij-chung-feller {level=3}
$n$ tane $U$ ve $n$ tane $D$ harfi olan bir kelime, 0 yüksekliğinden 0 yüksekliğine giden bir yoldur. Bir adım, iki ucundan birinde 0 yüksekliğinin altına inerse eksenin altındadır. Her $j = 0, 1, \dots, n$ için $\binom{2n}{n}$ kelimenin tam $C_n$ tanesinin eksenin altında $2j$ adımı olduğunu gösterin.
:::

::: exercise exr:bij-imo2002 {level=3}
$n \ge 1$ olsun ve $S$, $h, k \ge 0$ tam sayıları ve $h + k < n$ olan $(h, k)$ noktalarının kümesi olsun. $S$'nin her noktası kırmızı ya da mavidir; öyle ki $(h, k)$ kırmızı ve $h' \le h$, $k' \le k$ ise $(h', k')$ de kırmızıdır. 1. tip küme, birinci bileşenleri farklı $n$ mavi noktadan oluşan bir küme, 2. tip küme ise ikinci bileşenleri farklı $n$ mavi noktadan oluşan bir kümedir. 1. tip kümelerin sayısının 2. tip kümelerin sayısı kadar olduğunu gösterin [@imo2002].
:::

::: exercise exr:bij-even-derangements {level=3}
$d_n$, $[n]$'nin çift düzensiz sıralamalarının sayısından tek olanların sayısının çıkarılmasıyla elde edilen sayı olsun. (a) @prop:bij-derangement-recurrence ispatında permütasyonun işaretini izleyin ve $n \ge 2$ için $d_n = -(n - 1)(d_{n-1} + d_{n-2})$ olduğunu gösterin; $d_0 = 1$ ve $d_1 = 0$. (b) $n \ge 1$ için $d_n = (-1)^{n-1} (n - 1)$ olduğunu çıkarın. (c) $n = 4$ için $[4]$'ün 9 düzensiz sıralamasıyla kontrol edin.
:::

::: exercise exr:bij-imo1989-bonferroni {level=3}
Bu alıştırma @prop:bij-imo1989 için ikinci bir ispat verir. $A_i$, $\{1, \dots, 2n\}$ kümesinin $i$ ile $i + n$'nin yan yana olduğu permütasyonlarının kümesi olsun. (a) $\lvert \bigcup_i A_i \rvert \ge \sum_i \lvert A_i \rvert - \sum_{i < j} \lvert A_i \cap A_j \rvert$ olduğunu gösterin. Tam $t$ kümede bulunan bir permütasyonun sağ tarafta kaç kez sayıldığını sayın. (b) $\lvert A_i \rvert$ ve $\lvert A_i \cap A_j \rvert$ değerlerini hesaplayın ve $(2n)!$ permütasyonun yarısından fazlasının P özelliğine sahip olduğunu gösterin.
:::

::: exercise exr:bij-k-subsets-shift {level=3}
$n \ge 2$ ve $1 \le k < n$ olsun; $\gcd(k, n) = 1$. (a) Her $r$ için $\{0, 1, \dots, n - 1\}$ kümesinin $k$ elemanlı alt kümelerinden tam $\binom{n}{k}/n$ tanesinin toplamının $n$ modülünde $r$ kalanını verdiğini gösterin. Her elemana $n$ modülünde 1 ekleyen kaydırmayı kullanın. (b) $\{0, 1, 2, 3\}$ kümesinin 2 elemanlı alt kümelerinin listesiyle $\gcd(k, n) = 1$ koşulunun atılamayacağını gösterin.
:::

::: exercise exr:bij-lamps-count {level=3}
$M$, @prop:bij-lamps içindeki gibi, $1, \dots, n$ lambalarının durumunu değiştiren $k$ adımlık dizilerden, her lambanın durumunun tek sayıda kez değiştirildiği dizilerin sayısı olsun. Şunu gösterin:
$$ M = \frac{1}{2^n} \sum_{j=0}^{n} (-1)^j \binom{n}{j} (n - 2j)^k . $$
$n = 2$, $k = 4$ için $M = 8$ ve $n = 3$, $k = 5$ için $M = 60$ değerlerini kontrol edin.
:::

::: exercise exr:bij-hook {level=4 source=frame1954}
$n$'nin bir $\lambda$ bölüntüsünün $n$ hücreli bir diyagramı vardır. Standart doldurma, $1, \dots, n$ sayılarını hücrelere birer tane yazar; öyle ki sayılar her satırda sağa doğru ve her sütunda aşağı doğru artar. Bir hücrenin kancası, hücrenin kendisi, satırında sağındaki hücreler ve sütununda altındaki hücrelerdir; $h(c)$ onun hücre sayısıdır. Standart doldurmaların sayısının $n! / \prod_c h(c)$ olduğunu ispatlayın. İki satırı $n$ hücreli olan $n + n$ biçiminin $C_n$ verdiğini kontrol edin.
:::

## Konuşalım

- Bu bölümde bir birebir eşleme, daha önce bir indirgeme bağıntısının ya da bir üreteç fonksiyonun ispatladığı bir özdeşliği ispatladı. Birebir eşlemenin, öbür ispatın vermediği neyi verdiğini bir arkadaşınızla tartışın. Örnek olarak Catalan sayılarını ve beşgen sayı teoremini kullanın.
- @thm:bij-cycle-lemma lemmasını bir arkadaşınıza, @fig:bij-cycle-lemma içindeki gibi kareli kâğıda çizilmiş bir yürüyüşle öğretin. İspatı vermeden önce arkadaşınızın iyi başlangıçları gözle bulmasını sağlayın.
- Küçük bir proje: `examples/D11/catalan` programını, Dyck kelimelerinden @exr:bij-handshakes içindeki el sıkışmalara giden bir dönüşümle genişletin ve $n \le 8$ olan tüm kelimelerde kontrol edin. Sonra Franklin hamlesini ekleyin ve @thm:bij-pentagonal teoremini $n \le 50$ için kontrol edin.
