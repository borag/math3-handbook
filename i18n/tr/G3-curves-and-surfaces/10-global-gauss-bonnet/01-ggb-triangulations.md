---
title: Regüler bölgeler ve üçgenlemeler
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/01-ggb-triangulations.md
source_hash: "5887f978"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yerel Gauss-Bonnet teoremi basit bölge için geçerlidir: tek bir sınır eğrisi olan ve içi tek bir haritada yer alan bir bölge. Küre basit bölge değildir, simit çevresindeki bir şerit de değildir. Bunlara ulaşmak için onları parçalara keseriz. Her parça, üç köşesi olan basit bir bölgedir. Bu kısım hangi bölgeleri keseceğimizi ve üçgenlere kesmenin ne olduğunu söyler. Bölüm boyunca $S$, Gauss dönüşümü $\mathbf{N}$ olan yönlendirilmiş bir yüzeydir.

## Regüler bölgeler

::: definition def:ggb-regular-region (Regüler bölge)
$S$ içindeki sınırı sonlu sayıda ayrık basit kapalı eğrinin birleşimi olan ve bu eğrilerin her biri bir eğrisel çokgen (@def:lgb-curvilinear-polygon) olan bir $R \subseteq S$ [[compact-set|kompakt kümesine]] $S$'nin bir **regüler bölge**si (regular region) denir. Sınır boş olabilir.
:::

Kompakt bir yüzey, sınırı boş olan bir regüler bölgedir. Basit bölge, tek sınır eğrisi olan bir regüler bölgedir. Bir kürenin iki enlemi arasındaki kapalı şerit iki sınır eğrisi olan bir regüler bölgedir, iki küçük dairesi çıkarılmış bir simit de öyledir. Kapalı bir yarı düzlem regüler bölge değildir, çünkü kompakt değildir. Kuzey kutbu çıkarılmış kapalı üst yarım küre de değildir: kompakt değildir ve sınırında bir eğri üzerinde olmayan bir nokta vardır.

Her sınır eğrisini, $R$ solunda kalacak biçimde yönlendiririz, @def:lgb-simple-region tanımındaki gibi: bir kenarın her noktasında $\mathbf{N} \times \boldsymbol{\alpha}'$ vektörü $R$'nin içine doğru bakar. Bu yönlendirmeyle eğriler, $R$'nin [pozitif yönlendirilmiş sınır]{.idx}ını oluşturur. Birim kürenin iki enlemi arasındaki şeritte, dış normalle, alt enlem doğuya, üst enlem batıya doğru ilerler.

## Üçgenler ve üçgenlemeler

$S$'nin bir üçgeni, sınırı üç köşeli olan basit bir bölgedir. Üç kenarı, onun ayrıtlarıdır. Sınırın dönmediği, dış açısı $0$ olan bir köşe de yine köşe sayılır. Yani bir üçgenin üç ayrıtı, yalnızca uçlarında buluşan $C^2$ sınıfından eğrilerdir.

::: definition def:ggb-triangulation (Üçgenleme)
Bir $R$ regüler bölgesinin **üçgenleme**si (triangulation), $S$'nin $T_1, \dots, T_F$ üçgenlerinden oluşan ve şu koşulları sağlayan sonlu bir $\mathcal{T}$ kümesidir:

1. üçgenlerin birleşimi $R$'dir;
2. iki farklı üçgen ayrıktır, ya da her birinin bir köşesinde buluşurlar, ya da her birinin bir ayrıtında, iki ucuyla birlikte buluşurlar;
3. $R$'nin sınırında bulunan bir ayrıt tek bir üçgenin ayrıtıdır, her öteki ayrıt tam iki üçgenin ayrıtıdır.

Üçgenlemenin köşeleri ve ayrıtları, üçgenlerinin köşeleri ve ayrıtlarıdır. Köşe, ayrıt ve üçgen sayılarını $V$, $E$ ve $F$ ile yazarız.
:::

Koşul 2, bir üçgenin köşesinin başka bir üçgenin ayrıtının ortasında olmasını yasaklar ve iki ortak ayrıtı olan iki üçgeni de yasaklar. Koşul 3, üçgenlerin, $R$'nin sınırı boyunca dışında, kapalı bir çokyüzlünün yüzleri gibi birbirine oturduğunu söyler. Bir üçgen bir haritanın görüntüsünde yer aldığı için, kompakt bir yüzeyin üçgenlemesi için birkaç üçgen gerekir: küre tek bir haritanın görüntüsü değildir, dolayısıyla üçgen değildir.

Ortak ayrıtı olan iki üçgen, her biri pozitif yönlendirilmiş sınırını taşırken bu ayrıtı zıt yönlerde dolaşır. Her üçgen sınırının solunda kalır ve iki üçgen ayrıtın iki yanında bulunur. Bu yüzden $\mathbf{N}$'nin gösterdiği taraftan bakınca biri ayrıtı bir yönde, öbürü geri yönde dolaşır. Bütün bölüm bu olguya dayanır. @sec:ggb-theorem kısmındaki @fig:ggb-proof içindeki resim bunu gösteriyor.

İlk soru, üçgenlemelerin var olup olmadığıdır. Vardır ve istediğimiz kadar ince yapılabilirler. Teorem topolojik yüzeyler için 1925'te Radó tarafından ispatlandı [@rado1925]. Pürüzsüz bir yüzeyin regüler bölgesi için, bizim yaptığımız gibi, ayrıtların pürüzsüz eğriler olması da istenebilir. Teoremi söyleriz ama ispatlamayız.

::: theorem thm:ggb-triangulations-exist (Üçgenlemeler vardır)
$R$, $S$'nin bir regüler bölgesi olsun, $\{W_j\}$, $R$'yi örten $S$'nin açık kümelerinden oluşan bir aile olsun ve $P$, $R$'nin sınırında olmayan noktalarından oluşan sonlu bir küme olsun. O zaman $R$'nin öyle bir üçgenlemesi vardır ki her üçgen $W_j$ kümelerinden birinde yer alır, $R$'nin bir sınır eğrisinin her köşesi bir köşedir ve $P$'nin her noktası bir üçgenin içindedir, bir ayrıtın üzerinde değildir.
:::

## İki örnek

Küre. $\Delta$, merkezi orijinde olan düzgün bir dörtyüzlü olsun ve yüzeyini orijinden birim küre $S^2$'ye, $\mathbf{p} \mapsto \mathbf{p}/\lVert \mathbf{p} \rVert$ ile izdüşürelim. $\Delta$'nın bir ayrıtı orijinden geçen bir düzlemde yer alır, bu yüzden bir büyük çember yayına gider. Dört yüz, her birinin alanı $\pi$, yani kürenin dörtte biri olan dört üçgene gider. Her biri, yüzünün merkezinin görüntüsünde merkezlenen açık bir yarım kürede yer alır ve orijinden o merkezdeki teğet düzleme izdüşüm, onu içeren bir haritadır. İki üçgen bir ayrıtta buluşur, bu yüzden dört üçgen $S^2$'nin şu sayılarla bir üçgenlemesini oluşturur:
$$ V = 4 , \qquad E = 6 , \qquad F = 4 . $$
Aynı izdüşüm, üçgen yüzlü her dışbükey çokyüzlü için, ve yüzleri üçgenlere kesildikten sonra her dışbükey çokyüzlü için çalışır. Sekizyüzlü, $6$, $12$ ve $8$ olan bir $S^2$ üçgenlemesi verir, yirmiyüzlü ise $12$, $30$ ve $20$ olanı verir.

Simit. $\mathbf{x}(u, v) = \big( (a + r\cos v)\cos u, \ (a + r\cos v)\sin u, \ r\sin v \big)$, $0 < r < a$ olan dönel simit olsun. $\mathbf{x}$ dönüşümünün $u$'ya ve $v$'ye göre periyodu $2\pi$'dir. $[0, 2\pi]^2$ karesini $m \times n$ küçük dikdörtgene, $m, n \ge 3$ olacak şekilde kesin ve her dikdörtgeni bir köşegenle iki üçgene ayırın. Görüntüler, @fig:ggb-triangulation içinde gösterilen simidin bir üçgenlemesini oluşturur. Karenin her ızgara noktası bir köşe verir, ama sağ kenardaki noktalar sol kenardaki noktalardır ve üstteki noktalar alttakilerdir. Bu yüzden
$$ V = mn , \qquad E = 3mn , \qquad F = 2mn , $$
çünkü her dikdörtgen alt ayrıtını, sol ayrıtını ve köşegenini, bir de iki üçgeni katar. $m, n \ge 3$ koşulu, koşul 2 için gereklidir: $m = 2$ olduğunda bir sıradaki dikdörtgenlerin iki alt ayrıtı aynı iki köşeyi birleştirir ve @exr:ggb-torus-grid alıştırması, koşul 2'nin buna izin vermediğini gösteriyor.

::: figure fig:ggb-triangulation {fig=g3-ggb-triangulation width=0.9}
Solda: $[0, 2\pi]^2$ karesi $6 \times 4$ dikdörtgene ve $48$ üçgene kesilmiş, sol ve sağ kenar ile alt ve üst kenar aynı kabul edilmiştir. Sağda: üçgenlerin dönel simit üzerindeki görüntüsü. İşaretli üçgen ve üç komşusu iki panelde de aynıdır.
:::

$m = n = 3$ olan ızgaranın $9$ köşesi vardır. Simidin daha akıllıca kurulmuş bir üçgenlemesinin yalnızca $7$ köşesi vardır ve köşelerinin her çifti bir ayrıtla birleşir. Köşeleri $0, 1, \dots, 6$ diye numaralandırın ve
$$ \{i, \ i + 1, \ i + 3\} \quad\text{ve}\quad \{i, \ i + 2, \ i + 3\} , \qquad i = 0, 1, \dots, 6 , $$
olan $14$ üçgeni alın. Sayılar mod $7$ alınır. $21$ köşe çiftinin her biri, bunlardan tam ikisinin ayrıtıdır. @fig:ggb-seven-vertex içindeki resim, $14$ üçgeni bir şerit üzerinde gösteriyor; şeridin uçları yapıştırılmıştır, uzun kenarları da üç yer kaydırılarak yapıştırılmıştır ve bu bir simit verir. Bu üçgenlemede $V = 7$, $E = 21$ ve $F = 14$'tür. @exr:ggb-rado1925 alıştırması, simidin hiçbir üçgenlemesinin daha az köşesi olmadığını gösteriyor.

::: figure fig:ggb-seven-vertex {fig=g3-ggb-seven-vertex width=1.0}
Yedi köşeli simit. $14$ üçgen, üçgen kafesin bir şeridi üzerinde yer alır. Kafesin $(a, b)$ köşesinin numarası $a + 3b$ mod $7$'dir. Şeridin iki ucu aynı sayıları taşır ve yapıştırılır, üst kenar ise sayıların uyuştuğu yerde, üç yer sağa kaydırılarak alt kenara yapıştırılır. İşaretli üçgenler, $0$ köşesi çevresindeki $6$ üçgendir.
:::

::: check chk:ggb-triangulations
1. $z = 0$ düzleminde $x^2 + y^2 \le 1$ kapalı dairesi bir regüler bölge midir? Kapalı $[0, 1]^2$ karesi bir regüler bölge midir?
2. Köşeleri $\pm\mathbf{e}_1$, $\pm\mathbf{e}_2$, $\pm\mathbf{e}_3$ olan sekizyüzlü $S^2$ üzerine izdüşürülür. Sekiz üçgeni anlatın.
3. $m = n = 2$ olan simit ızgarası neden koşul 2'yi sağlamaz?
:::
