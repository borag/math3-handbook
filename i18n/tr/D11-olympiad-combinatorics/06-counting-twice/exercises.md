---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/06-counting-twice/exercises.md
source_hash: "a091ad1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dbc-table {level=1}
12 satırlı ve 9 sütunlu, 0 ve 1'lerden oluşan bir tabloda her satırda üç tane 1 var ve herhangi iki sütun için ikisinde de 1 bulunan tek bir satır var. (a) Her sütunda dört tane 1 olduğunu gösterin. (b) Satırları @ex:dbc-grid içindeki 12 doğru olan böyle bir tablo yazın.
:::

::: exercise exr:dbc-sum-sizes {level=1}
(a) $A \subseteq \{1, \dots, n\}$ ve $i \in A$ olan $(A, i)$ ikililerini iki yoldan sayın ve $\sum_{A} \lvert A \rvert = n \, 2^{n-1}$ olduğunu gösterin. Burada toplam bütün $A$ alt kümeleri üzerinden alınır. (b) Aynı yolla, $n \ge 2$ için $\sum_{A} \binom{\lvert A \rvert}{2} = \binom{n}{2} 2^{n-2}$ olduğunu gösterin. İkisini de $n = 3$ için kontrol edin.
:::

::: exercise exr:dbc-k33 {level=1}
(a) @eq:dbc-cherries eşitliğini $K_{3,3}$ tam iki parçalı çizgesi için kontrol edin: kirazlarını ortalarına göre ve uçlarına göre sayın. (b) @fig:dbc-no-c4 içindeki Petersen çizgesinde, komşu olmayan iki köşenin tek bir ortak komşusu olduğunu gösterin. Resimdeki sayımı kullanın: 30 kiraz, komşu olmayan 30 köşe ikilisi ve her ikili için en çok bir kiraz.
:::

::: exercise exr:dbc-triangles {level=1}
(a) $T$, bir çizgenin üçgen sayısı olsun. $3T$ sayısının, $uv$ ayrıtları üzerinden alınan, $u$ ve $v$ köşelerinin ortak komşu sayılarının toplamı olduğunu gösterin. (b) Her iki tarafı $K_4$ tam çizgesi için ve @fig:dbc-cherries içindeki çizge için hesaplayın.
:::

::: exercise exr:dbc-judges-small {level=1}
Üç jüri üyesi, @prop:dbc-judges içindeki gibi dört yarışmacıyı değerlendiriyor. (a) En az iki yarışmacı üzerinde uyuşan iki jüri üyesi bulunduğunu gösterin. (b) Hiçbir iki jüri üyesinin ikiden fazla yarışmacı üzerinde uyuşmadığı bir tablo bulun.
:::

::: exercise exr:dbc-chains-between {level=1}
(a) $\{1, \dots, 5\}$ kümesinin alt kümelerinden oluşan kaç maksimal zincir hem $\{1\}$ hem de $\{1, 2, 3\}$ kümesinden geçer? (b) $A \subseteq B \subseteq \{1, \dots, n\}$ olsun. Hem $A$ hem de $B$ kümesinden geçen maksimal zincirlerin sayısının $\lvert A \rvert! \, (\lvert B \rvert - \lvert A \rvert)! \, (n - \lvert B \rvert)!$ olduğunu gösterin.
:::

::: exercise exr:dbc-cycles-four {level=1}
@ex:dbc-cycles örneğini $n = 4$ için kontrol edin. $\{1, 2, 3, 4\}$ kümesinin 24 permütasyonunu devir sayılarına göre ayırın ve devirlerin toplam sayısının $24 \bigl( 1 + \frac12 + \frac13 + \frac14 \bigr) = 50$ olduğunu gösterin.
:::

::: exercise exr:dbc-second-moment {level=2}
$n \ge 2$ olsun. (a) $i \ne j$ sayılarının ikisi de $\sigma$ permütasyonunun sabit noktası olacak biçimdeki $(\sigma, i, j)$ üçlülerini iki yoldan sayın ve $\sum_k k (k - 1) \, p_n(k) = n!$ olduğunu gösterin. (b) Buradan $\sum_k k^2 \, p_n(k) = 2 \cdot n!$ olduğunu ve rastgele bir permütasyonun sabit nokta sayısı $X$ için varyansın $\mathbb{E}[X^2] - \mathbb{E}[X]^2 = 1$ olduğunu çıkarın.
:::

::: exercise exr:dbc-steiner {level=2}
$n$ kişi, herhangi iki kişi tek bir komitede birlikte yer alacak biçimde üçlü komiteler oluşturuyor. @prop:dbc-design önermesini kullanarak $n$ sayısının 6'ya bölümünden kalanın 1 ya da 3 olduğunu gösterin. Bu bölümün hangi örneklerinde $n = 7$ ve $n = 9$ vardır?
:::

::: exercise exr:dbc-inversions {level=2}
$\{1, \dots, n\}$ kümesinin bir $\sigma$ permütasyonunun bir inversiyonu, @sec:ivt-permutations içindeki gibi, $\sigma(i) > \sigma(j)$ olan bir $i < j$ ikilisidir. Bütün $n!$ permütasyon üzerinden inversiyon sayısının ortalamasının $n(n - 1)/4$ olduğunu gösterin. (Her permütasyonu, aynı değerleri ters sırayla listeleyen permütasyonla eşleyin.)
:::

::: exercise exr:dbc-mantel-sharp {level=2}
(a) $n$ tek sayı olmak üzere, $n$ köşeli ve üçgen içermeyen bir çizgenin en çok $(n^2 - 1)/4$ ayrıtı olduğunu gösterin. (b) Her $n$ için üçgen içermeyen ve $\lfloor n^2/4 \rfloor$ ayrıtı olan bir çizge bulun. (c) @ex:dbc-mantel ispatında, çift $n$ için eşitliğin bütün derecelerin $n/2$ olmasını gerektirdiğini gösterin.
:::

::: exercise exr:dbc-ekr-star {level=2}
(a) @thm:dbc-ekr içindeki 1'in yıldızının $\binom{n-1}{k-1}$ kümeli, kesişen bir aile olduğunu gösterin. (b) $k < n < 2k$ için, bütün $k$ elemanlı kümelerin ailesinin kesişen bir aile olduğunu ve yıldızdan daha büyük olduğunu gösterin. (c) $n = 2k$ için, büyüklüğü $\binom{n-1}{k-1}$ olan ve yıldız olmayan, kesişen bir aile bulun. (Her $k$ elemanlı kümeyi tümleyeniyle eşleyin.)
:::

::: exercise exr:dbc-intersecting-all {level=2}
$\{1, \dots, n\}$ kümesinin alt kümelerinden oluşan bir aile kesişen bir ailedir. Bu ailenin en çok $2^{n-1}$ kümesi olduğunu gösterin ve tam $2^{n-1}$ kümeli, kesişen bir aile bulun.
:::

::: exercise exr:dbc-tournament {level=2}
$n$ oyunculu bir turnuva, her ayrıtı yönlendirilmiş bir tam çizgedir: her ikilide bir oyuncu ötekini yener. $s_v$, $v$ oyuncusunun yendiği oyuncuların sayısı olsun. Bir oyuncu üçlüsünde her oyuncu diğer ikisinden tek birini yeniyorsa bu üçlü devirlidir. Devirli üçlülerin sayısının şu olduğunu gösterin:
$$ \binom{n}{3} - \sum_{v} \binom{s_v}{2} . $$
(Devirli olmayan bir üçlüde, diğer ikisini yenen tek bir oyuncu vardır.)
:::

::: exercise exr:dbc-random-judges {level=2 compute=true}
$b = 5$ jüri üyesi ve $a = 20$ yarışmacılı 10 000 rastgele tablo alın. Her değerlendirme $\frac12$ olasılıkla “geçti” ya da “kaldı” olsun. Her tablo için $k$ değerini, examples/D11/doublecount içindeki `Agreement` fonksiyonuyla ya da kendi programınızla hesaplayın. En küçük ve ortalama $k$ değerini kaydedin ve bunları @prop:dbc-judges içindeki $k \ge 8$ sınırıyla karşılaştırın. Sonra tam iki “geçti” içeren sütunlardan $a = 20$ ve $k = 8$ olan bir tablo kurun.
:::

::: exercise exr:dbc-imo1989 {level=3}
$n$ ve $k$ pozitif tam sayılar olsun ve $S$, düzlemde $n$ noktalı bir küme olsun. $S$ içindeki hiçbir üç nokta bir doğru üzerinde değildir ve $S$ içindeki her $P$ noktası için $S$ içinde $P$'ye aynı uzaklıkta en az $k$ nokta vardır. $k < \frac12 + \sqrt{2n}$ olduğunu ispatlayın. Bu, IMO 1989, Problem 3'tür [@imo1989].
:::

::: exercise exr:dbc-sperner {level=3}
(a) @thm:dbc-lym sonucundan, $\{1, \dots, n\}$ kümesinin alt kümelerinden oluşan bir antizincirin en çok $\binom{n}{\lfloor n/2 \rfloor}$ kümesi olduğunu çıkarın. (b) Çift $n$ için, eşitliğin antizincirin $n/2$ büyüklüğündeki bütün kümelerin ailesi olmasını gerektirdiğini gösterin. (c) $n = 3$ için, aynı büyüklükte kümelerden oluşan, büyüklüğü 3 olan iki antizinciri de bulun.
:::

::: exercise exr:dbc-balanced {level=3}
$x_1, \dots, x_n$ tam sayılar olsun ve toplamları $s = qn + r$ olsun; burada $0 \le r < n$. Şunu gösterin:
$$ \sum_{i=1}^{n} \binom{x_i}{2} \ge (n - r) \binom{q}{2} + r \binom{q + 1}{2} , $$
$x_i$ sayılarından $n - r$ tanesi $q$'ya, diğer $r$ tanesi $q + 1$'e eşit olduğunda eşitlik sağlanır. ($x_i \ge x_j + 2$ ise $x_i$ yerine $x_i - 1$, $x_j$ yerine $x_j + 1$ yazın ve toplama dikkat edin.) Bunu kullanarak @ex:dbc-overlap örneğindeki iddiayı tam sayılarla kontrol edin.
:::

::: exercise exr:dbc-bipartite-c4 {level=3}
Bir iki parçalı çizgenin iki parçasının her birinde $n$ köşe var ve çizgede uzunluğu 4 olan döngü yok. Çizgenin en çok $\frac{n}{2} \bigl( 1 + \sqrt{4n - 3} \bigr)$ ayrıtı olduğunu gösterin. Fano düzleminin, bir yanda 7 nokta, öbür yanda 7 doğru bulunan ve @fig:dbc-opening içindeki her 1 için bir ayrıt içeren geliş çizgesinin bu sınıra ulaştığını kontrol edin.
:::

::: exercise exr:dbc-max-cyclic {level=3}
@exr:dbc-tournament alıştırmasını kullanarak $n = 2m + 1$ oyunculu bir turnuvanın en çok $\frac{n (n^2 - 1)}{24}$ devirli üçlüsü olduğunu gösterin. 5 devirli üçlüsü olan, 5 oyunculu bir turnuva bulun.
:::

::: exercise exr:dbc-unit-distances {level=3}
Düzlemde $n$ nokta olsun. Bunların en çok $\frac{n}{4} \bigl( 1 + \sqrt{8n - 7} \bigr)$ ikilisinin birbirine uzaklığının 1 olduğunu gösterin. (Merkezleri farklı, yarıçapı 1 olan iki çember en çok iki noktada kesişir.)
:::

::: exercise exr:dbc-kst {level=4 source=kovari1954}
$t \ge 2$ olsun ve $n$ köşeli bir çizgede $K_{t,t}$ kopyası bulunmasın: hiçbir $t$ köşenin $t$ ortak komşusu yok. Çizgenin ayrıt sayısının en çok şu olduğunu gösterin:
$$ \frac12 (t - 1)^{1/t} \, n^{2 - 1/t} + \frac12 (t - 1) \, n $$
$T$, $v$ köşesinin $t$ komşusundan oluşan bir küme olacak biçimdeki $(v, T)$ ikililerini sayın.
:::

## Konuşalım

- Bu bölümün her ispatında sayımın bir tarafı kesindi, öbür tarafı bir sınırdı. Üç ispat seçin ve hangi tarafın hangisi olduğunu bir arkadaşınızla konuşun. Önermeye bakarak hangi kümeyi sayacağınızı tahmin edebilir miydiniz?
- @thm:dbc-lym ve @prop:dbc-fixed-points sonuçlarının ikisi de bir beklenen değer olarak okunabilir. Olasılık diliyle iki yoldan bir sayımın ne zaman daha kolay bulunduğunu, ne zaman gizlendiğini tartışın.
- @prop:dbc-judges ispatını bir arkadaşınıza öğretin. @fig:dbc-judges içindeki tabloyla başlayın, arkadaşınızın uyuşmaları sütunlara göre saymasını sağlayın, sonra bunları kaç jüri üyesi ikilisinin paylaştığını sorun.
- Küçük bir proje: $n = 5, 6, \dots, 10$ için, $n$ köşeli, 4 uzunluklu döngüsü olmayan ve ayrıt sayısı mümkün olduğunca fazla olan bir çizge arayan bir program yazın. En iyi çizgelerinizi @prop:dbc-no-c4 içindeki sınırla karşılaştırın.
