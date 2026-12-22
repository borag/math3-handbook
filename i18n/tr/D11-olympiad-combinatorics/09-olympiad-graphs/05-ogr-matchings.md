---
title: Uygulamalarda eşlemeler
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/05-ogr-matchings.md
source_hash: "4841300c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tarafları $X$ ve $Y$ olan bir [[bipartite-graph|iki parçalı çizge]]deki bir [[matching|eşleme]], $X$'in bazı köşelerini $Y$'nin birbirinden farklı köşeleriyle ayrıtlar boyunca eşler. Hall teoremi, bir eşlemenin $X$'in tamamını ne zaman kapsadığını söyler: ancak ve ancak her $S \subseteq X$ kümesinin en az $\lvert S \rvert$ komşusu varsa (@thm:hall). Bir problemde zor olan, iki tarafı görmektir. Bu kısım iki tarafı bir kart numarasında ve bir okul ders programında bulur.

## Bir derece koşulu

Hall koşulu $X$'in her alt kümesiyle ilgilidir ve çok sayıda alt küme vardır. Çoğu zaman bir ayrıt sayımı koşulu hepsi için birden ispatlar. Bu kısımda çizgeler [[multigraph|çoklu çizge]] olabilir, yani iki köşe birkaç ayrıtla birleştirilebilir. Hall teoremi yalnızca komşulara baktığı için yine geçerlidir.

::: lemma lem:ogr-degree-hall (Dereceler karar verir)
$G$, tarafları $X$ ve $Y$ olan iki parçalı bir çoklu çizge olsun ve $d \ge 1$ olsun. $X$'in her köşesinin derecesi en az $d$ ve $Y$'nin her köşesinin derecesi en çok $d$ ise $G$'nin $X$'i kapsayan bir eşlemesi vardır.
:::

::: proof
$S \subseteq X$ olsun ve $N(S)$, $Y$'nin $S$'nin bir köşesiyle birleşen köşelerinin kümesi olsun. $S$'den en az $d \lvert S \rvert$ ayrıt çıkar ve bunların her biri $N(S)$ içinde biter. $N(S)$ içinde en çok $d \lvert N(S) \rvert$ ayrıt biter. Demek ki $d \lvert S \rvert \le d \lvert N(S) \rvert$ ve $\lvert N(S) \rvert \ge \lvert S \rvert$. Hall teoremine göre bir eşleme $X$'i kapsar.
:::

$d = k$ ve her derece $k$ iken lemma, $k$-düzenli iki parçalı bir çizgede mükemmel bir eşleme verir. Bu, D1'deki @cor:match-regular sonucudur ve oradaki ispat aynı sayımdır.

## Beş kart numarası

Bir sihirbaz ve bir yardımcı şu numarayı yapar. Seyircilerden biri 52 kartlık bir desteden beş kart seçer ve yardımcıya verir. Yardımcı beş kartın birini saklar, öteki dördünü sırayla sihirbaza gösterir. Sonra sihirbaz saklanan kartı söyler. Gizli bir işaret yoktur: tek mesaj, dört kartın seçimi ve sırasıdır.

Strateji, yardımcıya her beş kartlık el için hangi kartı saklayacağını ve geri kalanı hangi sırayla göstereceğini söyleyen bir kuraldır. Sihirbaz kuralı geri alabilmelidir, bu yüzden iki farklı el asla aynı dört kartlık listeye götürmemelidir. Bu bir eşlemedir.

::: proposition prop:ogr-card-trick (Deste ne kadar büyük olabilir)
$N$ kartlık bir desteyle beş kart numarası için ancak ve ancak $N \le 124$ ise bir strateji vardır.
:::

::: proof
$X$ beş kartlık ellerin kümesi, $Y$ sıralı dört farklı kartlık listelerin kümesi olsun. Bir $H$ eli ile bir $L$ listesini, $L$'nin kartları $H$'de olduğunda birleştirin. Bir strateji, $X$'i kapsayan bir eşlemeyle aynı şeydir: yardımcı ele eşlenen listeyi gösterir, sihirbaz listeden eli bulur ve beşinci kartını söyler.

Bir elde saklanacak kart için 5 seçenek ve ötekilerin $4! = 24$ sıralaması vardır, bu yüzden elin derecesi $5! = 120$'dir. Dört kartlık bir liste, öteki $N - 4$ karttan birini ekleyen her elden gelebilir, bu yüzden listenin derecesi $N - 4$'tür. $N \le 124$ ise $N - 4 \le 120$ olur ve $d = 120$ ile @lem:ogr-degree-hall eşlemeyi verir.

$N \ge 125$ ise köşeleri sayın. $X$'i kapsayan bir eşleme için $\lvert X \rvert \le \lvert Y \rvert$ gerekir, oysa
$$ \frac{\lvert X \rvert}{\lvert Y \rvert} = \frac{\binom{N}{5}}{N (N - 1)(N - 2)(N - 3)} = \frac{N - 4}{120} > 1 . $$
Bu yüzden strateji yoktur.
:::

@fig:ogr-cards aynı çizgeyi en küçük durum için gösteriyor: iki kartlık eller ve gösterilen bir kart.

::: figure fig:ogr-cards {fig=d11-ogr-cards}
İki kartlık ellerle numara; yardımcı bir kart gösteriyor. Sol: 3 kartlık deste. Her elin ve her kartın derecesi 2'dir ve renkli mükemmel eşleme bir stratejidir: saklanan kart, $1 \to 2 \to 3 \to 1$ döngüsünde gösterilen karttan sonraki karttır. Sağ: 4 kartlık deste. 6 el ve gösterilecek yalnızca 4 kart var, bu yüzden hiçbir eşleme elleri kapsamaz.
:::

İspat bir stratejinin var olduğunu gösterir ama bir insanın aklında tutabileceği bir kural vermez. 52 kartlık deste için W. Fitch Cheney böyle bir kural buldu.

::: example ex:ogr-cheney (Fitch Cheney kuralı)
A, 2, ..., 10, J, Q, K olmak üzere 13 değeri, bir saat kadranındaki 1'den 13'e kadar olan sayılar olarak düşünün. Beş kart arasında, dört takımla güvercin yuvası ilkesine göre, ikisi aynı takımdandır. Kadran üzerindeki iki farklı değerden biri, ötekinin saat yönünde en çok 6 adım ilerisindedir. Yardımcı ilerideki kartı saklar ve o takımın öteki kartını ilk olarak gösterir. Öteki üç kartın sabit bir sırası vardır: önce değere, sonra takıma göre (sinek, karo, kupa, maça). Bunlara küçük, orta ve büyük deyin. Altı sıralaması 1'den 6'ya kadar sayıları verir: küçük-orta-büyük 1, küçük-büyük-orta 2, orta-küçük-büyük 3, orta-büyük-küçük 4, büyük-küçük-orta 5 ve büyük-orta-küçük 6'dır.

4♣, J♣, 7♦, Q♠, 2♥ elini alın. İki sinek J ve 4'tür ve 4, J'nin 6 adım ilerisindedir: Q, K, A, 2, 3, 4. Yardımcı 4♣'yi saklar, önce J♣'yi gösterir, sonra Q♠, 7♦, 2♥ kartlarını gösterir; bu büyük-orta-küçük, yani 6 sayısıdır. Sihirbaz J'den başlayarak sinekte 6 adım sayar ve sinek dörtlüyü söyler.
:::

Fitch Cheney kuralı gösterilen kartların 24 sıralamasından yalnızca 6'sını kullanır ve takımlara ihtiyaç duyar. @prop:ogr-card-trick, 24 sıralamanın hepsiyle 124 kartlık bir destenin mümkün olduğunu gösterir. Kleber [@kleber2002] numaranın tarihçesini anlatır ve @prop:ogr-card-trick içindeki sayımı verir. $k$ kartlık eller için aynı ispat en büyük deste olarak $k! + k - 1$ değerini verir (@exr:ogr-cards-general).

## Ders programları

Bir okulda öğretmenler ve sınıflar vardır ve her öğretmen, her biri bir sınıfa olmak üzere bir ders listesi vermelidir. Bir ders saatinde bir öğretmen en çok bir ders verir ve bir sınıfın en çok bir dersi olur. Öğretmenleri ve sınıfları iki parçalı bir çoklu çizgenin iki tarafı olarak alın ve her ders için bir ayrıt çizin. Bir öğretmenin bir sınıfla iki dersi, aynı iki köşe arasındaki iki ayrıttır. O zaman bir ders saati bir eşlemedir ve $k$ ders saatlik bir program, ayrıtları $k$ eşlemeye ayırır.

$k$ dersi olan bir öğretmenin en az $k$ ders saatine ihtiyacı vardır. $G$ çoklu çizgesinin en büyük derecesine $\Delta(G)$ deyin. Cevap, $\Delta(G)$ ders saatinin her zaman yettiğidir.

::: proposition prop:ogr-timetable (Kőnig)
İki parçalı her $G$ çoklu çizgesinin ayrıtları $\Delta(G)$ eşlemeye ayrılır.
:::

::: proof
Taraflar $X$ ve $Y$ olsun ve $k = \Delta(G)$ olsun. Önce küçük tarafa ayrıtsız köşeler ekleyin, böylece $\lvert X \rvert = \lvert Y \rvert = n$ olsun. Her taraftaki dereceler toplamı, ayrıt sayısı $e$'ye eşittir. Bir köşenin derecesi $k$'dan küçükse $e < kn$ olur, bu yüzden her tarafta derecesi $k$'dan küçük bir köşe vardır. Böyle iki köşeyi, her taraftan birini, yeni bir ayrıtla birleştirin. Her derece $k$ olana kadar tekrarlayın.

Şimdi çoklu çizge $k$-düzenlidir ve $d = k$ ile @lem:ogr-degree-hall mükemmel bir eşleme verir. Onu çıkarın. Geriye kalan $(k - 1)$-düzenlidir ve $k - 1 \ge 1$ ise onun da mükemmel bir eşlemesi vardır. $k$ adım sonra her ayrıt $k$ eşlemeden birinde yer alır. Eklenen ayrıtları ve köşeleri silin. Eşlemeler eşleme olarak kalır ve her dersi tam olarak bir kez içerir.
:::

@fig:ogr-timetable, 8 dersi olan küçük bir okulu ve ispattaki ders programını gösteriyor.

::: figure fig:ogr-timetable {fig=d11-ogr-timetable}
Sol: üç öğretmen $t_1, t_2, t_3$ ve üç sınıf $c_1, c_2, c_3$; 8 dersin her biri için bir ayrıt. En büyük derece 3'tür ve üç renk ayrıtları üç eşlemeye ayırır. Sağ: ders programı. Her renk bir ders saatidir ve tablodaki eleman, öğretmenin o saatteki sınıfıdır. $t_2$ öğretmeninin yalnızca iki dersi vardır ve bir ders saatinde boştur.
:::

D. Kőnig düzenli durumu 1916'da ispatladı [@konig1916]. D1'de aynı eşlemeler bir Latin dikdörtgenini bir Latin karesine tamamlar (@exr:match-latin-square) ve D1 Bölüm 13'teki ayrıt boyamaları iki parçalı olmak zorunda olmayan çizgeleri ele alır. İşte bir kullanım daha.

::: example ex:ogr-rooks (İşaretli hücrelerde kaleler)
$n \times n$ bir tahtada bazı hücreler işaretlidir; her satırda ve her sütunda tam olarak $k \ge 1$ işaretli hücre vardır. O zaman işaretli hücreler, her biri $n$ hücreli $k$ kümeye ayrılır ve her kümede her satırdan ve her sütundan bir hücre vardır. Böylece işaretli hücrelere, hiçbir ikisi aynı satırda ya da aynı sütunda olmayacak biçimde $n$ kale yerleştirilebilir. Satırları ve sütunları iki taraf olarak alın ve bir satırı, ortak hücreleri işaretliyse bir sütunla birleştirin. Çizge $k$-düzenlidir ve @prop:ogr-timetable onu $k$ mükemmel eşlemeye ayırır. Mükemmel bir eşleme her satırda, hepsi farklı sütunlarda olacak biçimde bir işaretli hücre seçer.
:::

::: check chk:ogr-matchings
1. @lem:ogr-degree-hall içinde $X$'in derecesi 2 olan 3 köşesi, $Y$'nin derecesi 1 olan 6 köşesi olsun. $X$'i kapsayan bir eşleme var mı? $Y$'yi kapsayan bir eşleme var mı?
2. Dört kartlık eller ve sırayla gösterilen üç kart için @prop:ogr-card-trick çizgesinde dereceler nedir ve en büyük deste kaçtır?
3. Fitch Cheney kuralında iki kupa 3♥ ve 9♥'dir. Yardımcı hangisini saklar ve öteki üç kart hangi sayıyı göstermelidir?
4. $t_1$ öğretmeni 4 ders veriyor ve her öteki öğretmenin ve her sınıfın en çok 4 dersi var. Programın kaç ders saatine ihtiyacı vardır?
:::
