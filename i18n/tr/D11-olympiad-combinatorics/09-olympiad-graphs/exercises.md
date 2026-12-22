---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/exercises.md
source_hash: "ad1d8251"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ogr-regular-count {level=1}
(a) Hangi $n$ için, $n$ köşeli ve her derecesi 3 olan bir çizge vardır? (b) Yedi kişi, her biri diğerlerinden bazılarıyla el sıkışıyor. Her biri diğerlerinden tam olarak 5 kişiyle el sıkışabilir mi? Tam olarak 4 kişiyle?
:::

::: exercise exr:ogr-insert-run {level=1}
@fig:ogr-opening içindeki turnuvada, $v - u \bmod 6$ değeri 1 ya da 2 olduğunda ya da 3 olup $u \le 2$ olduğunda $u$ oyuncusu $v$ oyuncusunu yener. @alg:ogr-insertion algoritmasını oyuncular $0, 1, 4, 2, 5, 3$ sırasında olacak şekilde çalıştırın. 4. adımdaki arama hangi oyunlara bakar ve hangi yol çıkar?
:::

::: exercise exr:ogr-transitive {level=1}
Bir turnuva geçişlidir. (a) Bir oyuncunun diğer her oyuncuyu yendiğini gösterin. (b) Oyuncuların, her oyuncu kendinden sonraki her oyuncuyu yenecek biçimde listelenebileceğini ve puanların $0, 1, \dots, n - 1$ olduğunu gösterin. (c) Karşıtını gösterin: puanlar $0, 1, \dots, n - 1$ ise turnuva geçişlidir.
:::

::: exercise exr:ogr-label-small {level=1}
$K_4$ çizgesinin ve $C_5$ döngü çizgesinin ayrıtlarını, @prop:ogr-imo1991 ispatındaki yürüyüşlerle etiketleyin. Her köşede koşulu kontrol edin.
:::

::: exercise exr:ogr-goodman-values {level=1}
@eq:ogr-goodman sınırının $n = 10$, $11$ ve $12$ için değerini hesaplayın ve tam sayıya yukarı yuvarlayın. $n = 12$ için bu, bütün üçgenlerin hangi kesridir?
:::

::: exercise exr:ogr-cards-three {level=1}
Daha küçük bir numarada seyirci $N$ kartlık bir desteden üç kart seçiyor ve yardımcı bunlardan ikisini sırayla gösteriyor. (a) @prop:ogr-card-trick içindeki çizgede ellerin ve listelerin derecelerini bulun. (b) $N = 8$ için bir stratejinin var olduğunu ve iki kartlık her listenin tam olarak bir el tarafından kullanıldığını gösterin. (c) $N = 9$ için hiçbir stratejinin olmadığını gösterin.
:::

::: exercise exr:ogr-complement-connected {level=2}
Her $G$ çizgesi için $G$ çizgesinin ya da onun [[complement-graph|tümleyeni]] olan çizgenin bağlantılı olduğunu gösterin. ($G$ bağlantılı değilse $u$ ve $v$ köşelerini alın ve bunların $G$ içinde aynı bileşende olup olmadığına bakın.)
:::

::: exercise exr:ogr-three-cycle {level=2}
$k \ge 3$ farklı oyuncudan oluşan bir $v_1 \to v_2 \to \dots \to v_k \to v_1$ döngüsü bulunan bir turnuvada, üç oyunculu bir döngünün de bulunduğunu gösterin. Üç oyunculu döngüsü olmayan bir turnuvanın geçişli olduğunu çıkarın.
:::

::: exercise exr:ogr-king-source {level=2}
Bir turnuvada hiçbir oyuncu diğer bütün oyuncuları yenmiyor. (a) $x$ bir kral olsun ve $W$, $x$ oyuncusunu yenen oyuncuların kümesi olsun. $W$ içindeki oyuncuların turnuvasının bir kralının, bütün turnuvanın da kralı olduğunu gösterin. (b) En az üç kral bulunduğunu çıkarın.
:::

::: exercise exr:ogr-rademacher {level=2}
$n$ çift olsun ve $n$ köşeli bir çizgenin $n^2/4 + 1$ ayrıtı olsun. (a) @prop:ogr-many-triangles ile çizgenin $n/3$'ten çok üçgeni olduğunu gösterin. (b) $n = 4$ için, 5 ayrıtlı ve üçgen sayısı sınırın vaat ettiği sayıya tam eşit olan bir çizge bulun.
:::

::: exercise exr:ogr-landau-necessary {level=2}
$n$ oyunculu bir turnuvanın puanları $s_1 \le s_2 \le \dots \le s_n$ olsun. Her $k$ için $s_1 + \dots + s_k \ge \binom{k}{2}$ olduğunu ve $k = n$ için eşitlik bulunduğunu gösterin. (En küçük puanlı $k$ oyuncunun kendi aralarındaki oyunlara bakın.)
:::

::: exercise exr:ogr-gallai-odd {level=2}
$G$ bir çizge olsun. Yeni bir $w$ köşesi ekleyin ve onu $G$ çizgesinin her köşesine bağlayın. @thm:ogr-gallai-even teoremini yeni çizgeye uygulayın ve $G$ çizgesinin köşelerinin, $A$ içindeki bütün dereceler tek ve $B$ içindeki bütün dereceler çift olacak biçimde iki kümeye ayrıldığını çıkarın.
:::

::: exercise exr:ogr-even-half {level=2}
(a) $n$ köşeli her çizgenin, her derecesi çift olan ve en az $n/2$ köşeli bir üretilmiş alt çizge içerdiğini gösterin. (b) 5 köşeli yol çizgesinde 3 köşeli böyle bir üretilmiş alt çizge bulun. Üçgenin hangi üretilmiş alt çizgelerinin bütün dereceleri çifttir?
:::

::: exercise exr:ogr-timetable-run {level=2}
$t_1$ öğretmeni $c_1, c_2, c_3$ sınıflarına birer kez ders veriyor. $t_2$ öğretmeni $c_1, c_2, c_4$ sınıflarına birer kez ders veriyor. $t_3$ öğretmeni $c_3$ sınıfına bir kez, $c_4$ sınıfına iki kez ders veriyor. İki parçalı çoklu çizgeyi çizin, en büyük derecesini bulun ve bu sayıda ders saatiyle bir ders programı yazın.
:::

::: exercise exr:ogr-cheney-run {level=2}
@ex:ogr-cheney kuralını kullanın. (a) El 2♠, 9♦, K♠, 5♥, 10♣ kartlarından oluşuyor. Yardımcı hangi dört kartı hangi sırayla gösterir? (b) Sihirbaz 6♦, 8♣, 3♥, Q♠ kartlarını bu sırayla görüyor. Hangi kart gizlidir?
:::

::: exercise exr:ogr-piles {level=2}
Bir destenin 52 kartı, 4'er kartlık 13 yığına dağıtılıyor. (a) Her yığından bir kart seçilerek, seçilen 13 kartın 13 farklı değerde olmasının sağlanabileceğini gösterin. (b) Bütün destenin böyle 4 seçime ayrılabileceğini gösterin.
:::

::: exercise exr:ogr-random {level=2 compute=true}
examples/D11/tournament programını, bütün oyunculardan geçen yolları sayacak biçimde genişletin. Numaralı 5 oyunculu $2^{10}$ turnuvanın hepsi için ortaya çıkan sayıları ve en büyük sayıyı bulun ve bulunan her değerin tek sayı olduğunu kontrol edin. Turnuvaların kaçında bu tür yol tam olarak bir tanedir?
:::

::: exercise exr:ogr-camion {level=3}
Bir turnuvada $n \ge 3$ oyuncu var ve her oyuncu diğer her oyuncuya bir yolla ulaşabiliyor. Bütün oyunculardan geçen bir döngünün bulunduğunu gösterin. Bu, P. Camion'a ait bir teoremdir [@camion1959].
:::

::: exercise exr:ogr-k4-free {level=3}
$K_4$ içermeyen, $n$ köşeli bir çizgenin en çok $n^2/3$ ayrıtı olduğunu gösterin. (Bir üçgenin üç köşesini çıkarın ve $n$ üzerinde üçer üçer ilerleyen tümevarım kullanın.) $n$ sayısı 3'e bölünüyorsa sınıra ulaşan bir çizge bulun.
:::

::: exercise exr:ogr-cards-general {level=3}
$k \ge 2$ kartlık ellerle yapılan numarada yardımcı bunlardan $k - 1$ tanesini sırayla gösteriyor. Ancak ve ancak $N \le k! + k - 1$ ise bir strateji bulunduğunu gösterin.
:::

::: exercise exr:ogr-goodman-sharp {level=3}
$n = 2k$ olsun. $K_n$ çizgesinin ayrıtlarını şöyle boyayın: köşeleri $k$'şar köşeli iki kümeye ayırın, her kümenin içindeki ayrıtları kırmızıya, kümeler arasındaki ayrıtları maviye boyayın. Tek renkli üçgenleri sayın ve sayının @eq:ogr-goodman sınırına eşit olduğunu gösterin.
:::

::: exercise exr:ogr-friendship {level=4 source=erdos1966}
Sonlu bir insan grubunda herhangi iki kişinin tam olarak bir ortak arkadaşı var. Bir kişinin herkesin arkadaşı olduğunu gösterin. Bu, P. Erdős, A. Rényi ve V. T. Sós'a ait arkadaşlık teoremidir.
:::

::: exercise exr:ogr-two-rooms {level=4 source=imo2007}
Bir matematik yarışmasında bazı yarışmacılar arkadaştır ve arkadaşlık karşılıklıdır. Herhangi ikisi arkadaş olan yarışmacılardan oluşan gruba klik denir. İkiden az yarışmacılı bir grup da kliktir. En büyük kliğin büyüklüğü çifttir. Yarışmacıların iki odaya, bir odadaki en büyük kliğin büyüklüğü diğer odadaki en büyük kliğin büyüklüğüne eşit olacak biçimde yerleştirilebileceğini gösterin. Bu, 2007'de Hanoi'de düzenlenen 48. Uluslararası Matematik Olimpiyatı'nın 3. problemidir.
:::

## Konuşalım

- Bu bölümün her problemi köşelerin ve ayrıtların bir seçimiyle başlar. @ex:ogr-committees ve @ex:ogr-knights için diğer seçimleri bir arkadaşınızla tartışın ve bu seçimlerin problemleri neden zorlaştırdığını konuşun.
- Beş kart numarasını bir arkadaşınıza gerçek bir deste ile öğretin. @ex:ogr-cheney kuralıyla yapın, arkadaşınızın yöntemi tahmin etmesine izin verin, sonra 124 kartlık bir destenin neden mümkün olduğunu, 125 kartlık bir destenin ise neden mümkün olmadığını açıklayın.
- Küçük proje: `examples/D11/tournament` programını bir turnuvanın bütün krallarını listeleyecek biçimde genişletin. Programı çok sayıda rastgele turnuvada çalıştırın ve her oyuncunun kral olduğu turnuvaları arayın.
