---
title: Alıştırmalar
source: content/C7-combinatorial-optimization/12-travelling-salesman/exercises.md
source_hash: "49447c5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:trsp-neighbor {level=1}
Kısım 12.1'deki uzaklık tablosunu ve en yakın komşu kuralını kullanın.

1. F'den başlayın ve her zaman en yakın yeni kasabayı alın. Beraberlikte alfabede ilk olanı alın. Hangi turu elde edersiniz ve uzunluğu ne kadardır?
2. H'den başlayın. Sonucu Kısım 12.1'in en iyi turlarıyla karşılaştırın.
:::

::: exercise exr:trsp-walk {level=1}
Harita üzerinde bir kapalı yürüyüş A, C, F, G, D, E, B, H, B, A kasabalarını ziyaret ediyor.

1. Yollar üzerinde uzunluğu ne kadardır?
2. Kestirmeler hangi turu verir ve uzunluğu ne kadardır?
3. Aynı kapalı yürüyüşü B'nin ikinci ziyaretinden başlatın ve kestirmeleri yeniden kullanın.
:::

::: exercise exr:trsp-one-tree-bound {level=1}
D özel kasabasıyla, fiyatlar olmadan, sekiz kasabanın bir en ucuz 1-ağacını bulun. Sınır ve dereceler nedir? Hangi kasabaların fiyatını artırırdınız?
:::

::: exercise exr:trsp-two-triangles {level=1}
Altı kasaba üçer kasabalık iki grup oluşturur. Bir grubun içinde maliyet 1, gruplar arasında 10'dur. Elemanları negatif olmayan tam sayılar olan, bütün derece denklemlerini sağlayan ve maliyeti en küçük olan bir vektör bulun. En iyi turu bulun. Vektörünüz hangi kesim eşitsizliğini sağlamaz?
:::

::: exercise exr:trsp-crossing {level=2}
Kasabalar düzlemin hepsi birden bir doğru üzerinde olmayan noktalarıdır ve maliyetler düz uzaklıklardır.

1. Bir turun $ab$ ve $cd$ ayrıtlarının ortak ucu yoktur ve $ab$ ile $cd$ doğru parçaları bir noktada buluşur. Dört noktanın hepsi birden bir doğru üzerinde değildir. Turun bir en kısa tur olmadığını gösterin.
2. Dört nokta bir doğru üzerindeyse de aynısının doğru olduğunu gösterin. *İpucu:* O zaman bir kasaba başka bir ayrıtın doğru parçasının içindedir. Turdaki iki komşusu nerededir?
3. Şimdi bütün kasabalar bir doğru üzerindedir. Örtüşen ve ortak ucu olmayan iki doğru parçası bulunan bir en kısa tur verin.
:::

::: exercise exr:trsp-double-tight {level=2}
$n \ge 6$ olsun. 0 kasabası merkezdir ve $1, \dots, n - 1$ kasabaları onun çevresindeki bir çember üzerindedir. Merkez ile öbür her kasaba arasında ve çember üzerindeki iki komşu arasında maliyet 1, öbür bütün çiftler için 2'dir. @thm:trsp-double-tree teoreminin yönteminin $2n - 2$ maliyetli bir tur döndürebildiğini, oysa $\operatorname{opt} = n$ olduğunu gösterin.
:::

::: exercise exr:trsp-upper-bound {level=2}
$n \ge 3$ olsun ve $x$, alt tur eleme gevşetmesinin bir çözümü olsun. Her $e$ ayrıtı için $x_e \le 1$ olduğunu gösterin. Sonra $n = 5$ olsun. Derece denklemlerinin ve $0 \le x_e \le 1$'in bütün kesim eşitsizliklerini gerektirdiğini gösterin.
:::

::: exercise exr:trsp-half-matching {level=2}
$S$, metrik bir örneğin köşelerinin eleman sayısı çift olan bir kümesi olsun ve $M$, $S$ üzerinde bir en ucuz mükemmel eşleme olsun.

1. Yalnızca bir ağacın derecesi tek sayı olan köşeleri için değil, böyle her küme için $c(M) \le \frac12 \operatorname{sub}$ olduğunu gösterin.
2. Çift sayı olan her $n \ge 4$ için $c(M) = \frac12 \operatorname{opt}$ olan bir örnek verin.
3. Üçgen eşitsizliği olmadan birinci maddenin geçerli olmayabileceğini dört köşeyle gösterin.
:::

::: exercise exr:trsp-prices {level=2}
$c$ herhangi simetrik maliyetler, $p$ fiyatlar olsun ve $c^p(uv) = c(uv) + p_u + p_v$ olsun.

1. $c$ ile $c^p$'nin en iyi turlarının aynı olduğunu gösterin.
2. En az bir $p$ için $c^p$ maliyetlerinin üçgen eşitsizliğini sağladığını ve negatif olmadığını gösterin.
3. İkinci madde gereğince her örneği metrik yapabiliriz. Bu neden @prop:trsp-no-ratio önermesiyle çelişmez?
:::

::: exercise exr:trsp-five {level=2}
$x$, $n = 5$ için alt tur politopunun bir köşesi olsun. $x$'in bir turun geliş vektörü olduğunu gösterin. Demek ki beş köşe için $\operatorname{sub} = \operatorname{opt}$'tur. *İpucu:* @exr:trsp-upper-bound alıştırmasını kullanın ve $0 < x_e < 1$ olan ayrıtların çizgesine bakın.
:::

::: exercise exr:trsp-bottleneck {level=2}
Şimdi amaç, *en pahalı ayrıtı* olabildiğince ucuz olan bir turdur. Maliyetler üçgen eşitsizliğini sağlar.

1. Sekiz kasaba için böyle bir turu bir ispatla bulun.
2. P $\neq$ NP ise bu problem için hiçbir polinom zamanlı algoritmanın oranının 2'nin altında olmadığını gösterin.
3. $T$, en az iki köşeli bir ağaç olsun ve $uv$, $T$'nin bir ayrıtı olsun. $u$'dan $v$'ye $T$'nin bütün köşelerinden geçen ve her adımı $T$'nin en çok üç ayrıtından geçen bir yol olduğunu gösterin. Oranı 3 olan bir algoritma bulunduğu sonucunu çıkarın.
:::

::: exercise exr:trsp-insertion {level=2 source=rosenkrantzstearnslewis1977}
$T$ bir en ucuz kapsayan ağaç olmak üzere, en yakın ekleme turunun en çok $2 c(T)$'ye mal olduğunu gösterin. Demek ki kuralın oranı 2'dir. *İpucu:* Kuralın aldığı kasabaları Prim algoritmasının adımlarıyla karşılaştırın.
:::

::: exercise exr:trsp-comb {level=3}
Bir *tarağın* bir $H \subset V$ kümesi, yani sapı, ve $s \ge 3$ tek sayı olmak üzere $s$ ayrık $T_1, \dots, T_s \subset V$ kümesi, yani dişleri vardır. Her dişin $H$ içinde köşeleri ve $H$ dışında köşeleri vardır.

1. Her turun şu tarak eşitsizliğini sağladığını gösterin:
$$ x(\delta(H)) + \sum_{i=1}^{s} x(\delta(T_i)) \ \ge \ 3s + 1 . $$
2. @prop:trsp-gap-example önermesinin $G_k$ çizgesinde, eşitsizliğini gevşetmenin $x$ çözümünün sağlamadığı bir tarak bulun.
:::

::: exercise exr:trsp-one-end {level=3 source=hoogeveen1991}
Metrik bir örneğin bütün köşelerinden geçen ucuz bir yol arayın.

1. Yalnızca $s$ başlangıcı verilmiştir ve son serbesttir. @thm:trsp-path teoreminin algoritmasını, oranı $\frac32$ olacak biçimde değiştirin ve bunu ispatlayın. *İpucu:* Onarılacak köşelerin sayısı artık tek sayıdır ve bunlardan biri eşlenmeden kalabilir.
2. Hiçbir uç verilmemiştir. Oranı $\frac32$ olan bir algoritma bulun.
:::

::: exercise exr:trsp-assignment {level=3}
$c \ge 0$, $n \ge 3$ köşe için simetrik maliyetler olsun ve Kısım 12.8'deki gibi en ucuz döngü örtülerine bakın.

1. En az bir en ucuz döngü örtüsünde yalnızca iki köşeli döngülerin ve köşe sayısı tek olan döngülerin bulunduğunu gösterin.
2. Bir en ucuz döngü örtüsünün, her $v$ köşesi için $x(\delta(v)) = 1$ olan bütün $x \ge 0$'lar üzerinden $cx$'in minimumunun iki katına mal olduğunu gösterin.
3. Sekiz kasabanın hiçbir örtüsünün 36'dan azına mal olmadığını ikinci maddeyle ispatlayın.
4. Her en ucuz döngü örtüsünde üç köşeli bir döngü bulunan metrik bir örnek verin.
:::

::: exercise exr:trsp-cubic {level=4 source=momkesvensson2016}
$G$, her köşesinde üç ayrıt olan ve hiçbir ayrıtı köprü olmayan, $n$ köşeli bağlantılı basit bir çizge olsun. İki köşenin maliyeti, aralarındaki en küçük ayrıt sayısıdır. Bu alıştırma, maliyeti en çok $\frac43 n - \frac23$ olan bir tur verir.

1. Her ayrıt için $x_e = \frac13$ olsun. $x$'in $G$'nin mükemmel eşleme politopunda olduğunu gösterin. Demek ki her ayrıtı $\frac13$ olasılıkla içeren rastgele bir $M$ mükemmel eşlemesi vardır.
2. $T$, kökü $r$ olan bir derinlik öncelikli arama ağacı olsun. Öbür ayrıtlar *geri ayrıtlardır* ve her biri bir köşeyi atalarından biriyle birleştirir. $r$'nin bir çocuğu ve iki geri ayrıtı olduğunu gösterin. Öbür her köşenin en çok bir geri ayrıtın üst ucu olduğunu ve bir geri ayrıtın üst ucuysa tam olarak bir çocuğu olduğunu gösterin.
3. $u$ bir geri ayrıtın üst ucu olsun ve $e_u$, $u$'dan çocuğuna giden ayrıt olsun. $R$, bütün geri ayrıtların ve bütün bu $e_u$ ayrıtlarının kümesi olsun. $\lvert R \rvert = n + 1$ olduğunu gösterin.
4. $M \cap R$'nin ayrıtlarını $G$'den çıkarın ve $M \setminus R$'nin her ayrıtını iki kez alın. Sonucun bağlantılı olduğunu ve bütün derecelerinin çift sayı olduğunu gösterin.
5. Beklenen ayrıt sayısını hesaplayın ve ispatı bitirin.
:::

::: exercise exr:trsp-random {level=2 compute=true}
Kenarı 1000 olan bir karede 60 rastgele nokta alın. En iyi tur için üç alt sınır hesaplayın: en ucuz kapsayan ağaç, 1-ağaçlarla tırmanış ve alt tur eleme gevşetmesi. Bunları, @alg:trsp-christofides turunun, ikişer çift değiştirilmeden önceki ve değiştirildikten sonraki biçimiyle karşılaştırın. En iyi turu bulmadan onun hakkında ne söyleyebilirsiniz?
:::

::: exercise exr:trsp-lean-shortcut {level=2 lean=true}
Lean'de, bir psödometrik uzayda bir nokta listesiyle verilen bir yürüyüşün uzunluğunu tanımlayın. Bir alt listenin hiçbir zaman daha uzun bir yürüyüş vermediğini gösterin. Sonra başlangıcı sabit olan kapalı yürüyüşler için aynı sonucu çıkarın. Bu, @lem:trsp-shortcut lemmasının ana adımıdır.
:::

## Konuşalım

- *Öğretin.* Bir masaya sekiz para koyun ve bir arkadaşınızdan kısa bir tur isteyin. Sonra paraların çevresine diskler çizin ve hiçbir turun ne kadar kısa olamayacağını gösterin.
- Bir dağıtım şirketi rotalarının optimal olduğunu söylüyor. Neyi görmek isterdiniz?
- $\frac32$'den $\frac32 - 10^{-36}$'ya geçiş, dünyada hiçbir rotayı değiştirmez. Önemli bir sonuç mudur? İki yanda da hangi savları bulursunuz?
- Proje: Kentinizde on yer seçin ve aralarındaki süreleri, yürüyerek ya da otobüsle, ölçün. Maliyetler simetrik midir? Üçgen eşitsizliğini sağlar mı? İyi bir tur ve onun için bir alt sınır bulun.
