---
title: Alıştırmalar
source: content/D12-algorithms/09-network-flows/exercises.md
source_hash: "58c1884f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:flw-check-flow {level=1}
@fig:flw-opening içindeki ağı alın. Aşağıdaki iki fonksiyondan hangisi bir akıştır? Akış olan için değerini verin. Öbürü için @def:flw-flow içindeki hangi koşulların nerede sağlanmadığını belirtin.

1. $sa \mapsto 5$, $sb \mapsto 8$, $ba \mapsto 2$, $ac \mapsto 4$, $ad \mapsto 3$, $bd \mapsto 6$, $dc \mapsto 3$, $ce \mapsto 7$, $df \mapsto 6$, $ef \mapsto 1$, $et \mapsto 6$, $ft \mapsto 7$.
2. Resimdeki akış; yalnızca $ad$ ve $bd$ üzerindeki akışlar 2 ve 7 yapılmış.
:::

::: exercise exr:flw-cut-capacities {level=1}
@fig:flw-residual içindeki ağın bütün kesimlerini ve kapasitelerini listeleyin. Resimdeki değeri 2 olan akış için her kesimden geçen net akışı hesaplayın ve @lem:flw-cut-flow içindeki eşitliği kontrol edin. Hangi kesimler en küçük kesimlerdir?
:::

::: exercise exr:flw-ford-fulkerson-hand {level=1}
@alg:flw-edmonds-karp algoritmasını @fig:flw-opening içindeki ağda sıfır akıştan başlayarak çalıştırın. Arama her köşenin çıkış komşularını alfabetik sırayla tarasın. Her artırıcı yolu ve artık kapasitesini, son akışı ve @alg:flw-min-cut algoritmasının bulduğu en küçük kesimi verin.
:::

::: exercise exr:flw-min-cut-from-flow {level=2}
$f$ bir en büyük akış olsun. $S_f$, $N_f$ içinde $s$'nin ulaştığı köşelerin kümesi, $T_f$ ise $N_f$ içinde $t$'ye ulaşan köşelerin kümesi olsun.

1. Her en küçük kesim $(S, T)$ için $S_f \subseteq S$ olduğunu gösterin. $S_f$ kümesinin bütün en büyük akışlar için aynı olduğu sonucunu çıkarın.
2. $(V \setminus T_f, T_f)$ ikilisinin bir en küçük kesim olduğunu ve her en küçük kesim $(S, T)$ için $T_f \subseteq T$ olduğunu gösterin.
3. En küçük kesimin ancak ve ancak $S_f \cup T_f = V$ ise tek olduğunu gösterin.
:::

::: exercise exr:flw-vertex-capacities {level=2}
$s$ ve $t$ dışındaki her $v$ köşesinin de, içinden geçen akışa bir sınır koyan bir $c(v)$ kapasitesi olduğunu varsayın. Her köşeyi ikiye bölerek problemi sıradan bir ağa indirgeyin. Sonra $(s, t)$ yayı bulunmayan bir $G$ çizgesi için köşeler için olan Menger teoremini ispatlayın: $s$'den $t$'ye giden ve hiçbir iç köşesi ortak olmayan yolların en büyük sayısı, kaldırıldıklarında $s$'den $t$'ye hiç yol bırakmayan ve $s$ ile $t$'den farklı olan köşelerin en küçük sayısına eşittir.
:::

::: exercise exr:flw-multi-source {level=2}
Bir ağın birden çok kaynağı $s_1, \dots, s_k$ ve birden çok kuyusu $t_1, \dots, t_l$ vardır. Bir akış öteki bütün köşelerde korunum koşuluna uyar ve değeri, kaynaklardan çıkan toplam net akıştır. En büyük akış problemini tek kaynaklı ve tek kuyulu duruma indirgeyin. Her kaynağın sağlayabileceği miktara konan bir sınırı nasıl ele alırsınız?
:::

::: exercise exr:flw-decomposition {level=2}
$f$, $s$'ye giren ve $t$'den çıkan yayı olmayan bir ağda bir akış olsun. $f$ akışının en çok $m$ akışın toplamı olduğunu gösterin. Bu akışların her biri, $s$'den $t$'ye giden bir yol boyunca ya da bir döngü boyunca sabit bir miktar gönderir. Yollar üzerindeki miktarların toplamı $|f|$ eder. Tam değerli bir $f$ akışının tam değerli parçalara ayrıldığını gösterin.
:::

::: exercise exr:flw-konig-matrix {level=2}
Sıfırlardan ve birlerden oluşan bir matriste bir satıra ya da bir sütuna hat denir. @prop:flw-konig önermesini kullanarak, bütün birleri örten hatların en küçük sayısının, hiçbir ikisi aynı hat üzerinde olmayan birlerin en büyük sayısına eşit olduğunu gösterin. Satırları $1100$, $1000$, $0111$, $1000$ olan matris için iki sayıyı da bulun.
:::

::: exercise exr:flw-distances-to-t {level=3}
$\bar d_f(v)$, $N_f$ içinde $v$'den $t$'ye olan uzaklık olsun. @alg:flw-edmonds-karp algoritmasının bir artırmasının, hiçbir $v$ köşesi için $\bar d_f(v)$ değerini düşürmediğini gösterin. @lem:flw-distances ispatını uyarlayın ve ispatın artırıcı yolun bir en kısa yol olmasını nerede kullandığını belirtin.
:::

::: exercise exr:flw-menger-undirected {level=3}
Yönsüz bir çizgede ayrıtlar için Menger teoremini ispatlayın: $s$'den $t$'ye giden, ikişer ikişer hiçbir ayrıtı ortak olmayan yolların en büyük sayısı, kaldırıldıklarında $s$ ile $t$'nin bağlantısını kesen ayrıtların en küçük sayısına eşittir. Her $uv$ ayrıtını $(u, v)$ ve $(v, u)$ yaylarıyla değiştirin ve ikisini de kullanan bir akışa ne yapılacağını açıklayın.
:::

::: exercise exr:flw-lower-bounds {level=3}
Şimdi her yayın ayrıca bir $\ell(u, v) \le c(u, v)$ alt sınırı vardır ve bir dolaşım, taleplerin yanında $\ell(u, v) \le f(u, v) \le c(u, v)$ koşulunu da sağlamalıdır. Bu problemi alt sınırı olmayan talepli bir dolaşıma indirgeyin (@def:flw-circulation). Sonra bir $(t, s)$ yayı ekleyerek, alt sınırlı bir $s$-$t$ akışının var olup olmadığına karar verin.
:::

::: exercise exr:flw-elimination {level=3}
@sec:flw-applications kısmındaki takım eleme ağında, en büyük akışın öteki takımlar arasında kalan maç sayısından az olduğunu varsayın. $R$, bir en küçük kesim $(S, T)$ için $S$ içindeki takımların kümesi olsun. $R$ takımlarının şimdiye kadarki ve kendi aralarındaki maçlardaki galibiyetlerinin toplamının $|R| W$ değerinden çok olduğunu, dolayısıyla $R$ içindeki bir takımın ligi $W$'den çok galibiyetle bitirdiğini gösterin. Bunu galibiyet sayıları $18, 17, 17, 15$ olan $A, B, C, D$ takımlarına uygulayın. $A$ ile $B$ arasında bir, $A$ ile $C$ arasında bir, $B$ ile $C$ arasında iki maç kalmıştır. $D$ ile ötekilerin her biri arasında da birer maç kalmıştır. $D$ elendi mi?
:::

::: exercise exr:flw-hall-deficiency {level=3}
$G$, parçaları $U$ ve $W$ olan iki parçalı bir çizge olsun. @prop:flw-hall ispatındaki en küçük kesimden yola çıkarak en büyük bir eşlemenin büyüklüğünün şu sayı olduğunu gösterin:
$$|U| - \max_{X \subseteq U} \bigl( |X| - |N(X)| \bigr).$$
Formülü @fig:flw-matching içindeki çizgede kontrol edin.
:::

::: exercise exr:flw-ford-paper {level=4 source=ford1956}
Ford ve Fulkerson [@ford1956], bir akışı $s$'den $t$'ye giden yollar boyunca akışların toplamı olarak ele alır. $s$'ye giren ve $t$'den çıkan hiçbir yay olmasın. Kapasiteleri aşmayan bu tür yol akışlarının en büyük toplamının, @def:flw-flow anlamındaki bir akışın en büyük değerine eşit olduğunu gösterin. Sonra makalede problemi yazarlara kimin sorduğunu bulun.
:::

::: exercise exr:flw-elias-paper {level=4 source=elias1956}
Elias, Feinstein ve Shannon [@elias1956], teoremi, kesimi çıkarıldığında kaynaktan kuyuya hiç yol bırakmayan bir yay kümesi sayarak ifade eder. İçermeye göre minimal olan böyle her kümenin, bir $s$-$t$ kesimi $(S, T)$ için ileri yaylar kümesi olduğunu gösterin. Bütün kapasiteler pozitif olduğunda, onların en küçük değerinin @def:flw-cut içindeki en küçük değere eşit olduğu sonucunu çıkarın.
:::

::: exercise exr:flw-edmonds-karp-paper {level=4 source=edmonds1972}
Edmonds ve Karp [@edmonds1972], artık kapasitesi en büyük olan bir yol boyunca artıran kuralı da inceler. Kapasiteler tam sayı ve en büyük değer $|f^*|$ iken, böyle bir yolun artık kapasitesinin en az $(|f^*| - |f|)/(2m)$ olduğunu gösterin. Bu kuralın $O(m \log |f^*|)$ artırma yaptığı sonucunu çıkarın ve böyle bir yolu bulmak için bir yöntem verin.
:::

::: exercise exr:flw-history {level=4 source=schrijver2002}
Schrijver'in [@schrijver2002] anlatımını okuyun. Harris ve Ross hangi ağı, kimin için inceledi ve neyi bulmak istedi? Taşıma problemi ne soruyordu ve akışlarla nasıl ilişkilidir? En büyük akış en küçük kesim teoreminin ilk ispatlarının tarihlerini verin.
:::

::: exercise exr:flw-dinitz-paper {level=4 source=dinitz2006}
Dinitz [@dinitz2006], 1970 tarihli algoritmasını katmanlı ağlarla anlatır. @sec:flw-edmonds-karp kısmındaki şu iddiayı ispatlayın: @alg:flw-dinitz algoritmasının her evresinden sonra $d_f(t)$ uzaklığı büyür, dolayısıyla en çok $n - 1$ evre vardır.
:::

::: exercise exr:flw-random-compute {level=2 compute=true}
Her köşenin rastgele beş köşeye yayları olduğu, kapasiteleri 1 ile 100 arasında rastgele seçilen $n = 250, 500, 1000, 2000$ köşeli rastgele ağlar oluşturun. Kaynak olarak 0'ı, kuyu olarak $n - 1$'i alın. `EdmondsKarp` ve `Dinitz` algoritmalarını çalıştırın ve artırmaları, evreleri ve yolları sayın. Bunları @thm:flw-edmonds-karp içindeki $nm$ sınırıyla ve evreler için $n - 1$ sınırıyla karşılaştırın.
:::
