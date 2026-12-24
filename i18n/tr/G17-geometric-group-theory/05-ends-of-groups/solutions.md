---
title: Çözümler
source: content/G17-geometric-group-theory/05-ends-of-groups/solutions.md
source_hash: "7a40b9a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gend-opening
1. İki. Bir ayrıtın uzunluğu $1$ ya da $3$'tür, bu yüzden hiçbir ayrıt $\{ 0, 1, 2 \}$ kümesinin üzerinden atlamaz. $2$'den büyük sayılar $1$ uzunluğundaki adımlarla birbirine bağlanır, $0$'dan küçük sayılar da öyle.
2. İki. Her köşe bir üçgenin ve bir $c$-ayrıtının üzerindedir. Bileşenlerden biri üçgenin diğer iki köşesini, öbürü ise $c$-ayrıtının diğer uç noktasını içerir.
3. Örneğin $(0, 0)$, $(10, 0)$, $(20, 0)$ ve $(30, 0)$ noktalarının bütün komşularını çıkarın. Bu dört nokta birer bileşen olur ve geri kalan bağlantılıdır.
:::

::: answer chk:gend-graph
1. Yalnızca merkezi içeren $K$ kümesi geriye sonsuz sayıda bileşen bırakır ve bunların hepsi sonludur. Demek ki sonsuz bir $C \setminus K$ kümesinin sonsuz bir bileşen içermesi gerekmez. Bu adım, yalnızca sonlu sayıda bileşen olduğunu kullanır.
2. $f(x) = 2x$ dönüşümü. Komşular, aralarındaki uzaklık $2$ olan noktalara gider. $f_*$ dönüşümü iki uç üzerinde özdeşliktir.
:::

::: answer chk:gend-number
1. @prop:gend-product gereğince $F_2 \times \mathbb{Z}$ grubunun tek bir ucu vardır. $F_2 \times \mathbb{Z}/2$ grubu $F_2$'yi $2$ indeksiyle içerir, bu yüzden sonsuz sayıda ucu vardır.
2. $K$ kümesi $X \setminus gK$ kümesinin bir bileşeninde bulunur. İki yeni uç $\eta_1$ ve $\eta_2$ için iki bileşene daha ihtiyacımız vardır. Yalnızca iki sonsuz bileşen varsa geriye bir yeni uç kalır ve bu uç $\varepsilon$ olabilir.
3. Üç: adam sola iki adım atar, sonra $3$'teki lambayı yakar. $5, 4, 3$ yerleri $2$'den büyüktür, bu yüzden yol $K_2$'nin dışında kalır. Adamın en az iki adım atması gerekir ve bir lamba değişir, bu yüzden daha kısa bir yol yoktur.
4. İki çizge de $F_2$'ye kuazi izometriktir (@prop:qiso-trees). Bu yüzden @thm:gend-invariant ve @thm:gend-number gereğince iki uzay da Cantor kümesidir ve bu uzaylar homeomorftur.
:::

::: answer chk:gend-two
1. $hA = \{ (n, i) : n \geq 6 \}$, dolayısıyla $\varphi(h) = |A \setminus hA| = 5 \cdot 2 = 10$.
2. $H$, $x \mapsto x + n$ ötelemelerinden oluşur, çünkü yansımalar iki ucun yerini değiştirir. $x \mapsto -x$ ve $x \mapsto 1 - x$ üreteçleri için Cayley çizgesi bir doğrudur ve $x \mapsto x + 1$ onu iki adım kaydırır. Bu yüzden $\varepsilon^+$'nın bir seçimi için $\varphi(x \mapsto x + n) = 2n$, diğer seçimi için ise $-2n$ olur.
3. Evet, örneğin $\mathbb{Z} \times (\mathbb{Z}/2)^3$. $\mathbb{Z}^2$'yi içeremez. $\langle g \rangle$ alt grubunun $G$ içindeki indeksi sonluysa $\langle g \rangle \cap \mathbb{Z}^2$ alt grubunun $\mathbb{Z}^2$ içindeki indeksi de sonludur. Ama $\mathbb{Z}^2$'nin devirli bir alt grubunun indeksi sonsuzdur.
:::

::: answer chk:gend-cuts
1. Evet, iki taraf da sonsuzdur. Sınırda beş ayrıt vardır: $-1$'den $0$'a, $-1$'den $1$'e, $-2$'den $-1$'e, $-2$'den $-3$'e ve $-2$'den $-4$'e giden ayrıtlar. $-2$'den $0$'a giden ayrıt kümenin içindedir.
2. $k = 5$. Beş $\{ (n, i) : n \in \mathbb{Z} \}$ doğrusunun ortak ayrıtı yoktur ve her birinin, her kesimin sınırında bir ayrıtı vardır. $\{ n \geq 0 \}$ kesiminin beş sınır ayrıtı vardır.
3. İndirgenmiş kelimesi $a$ ile başlayan elemanların kümesi ve bu kümenin tümleyeni.
:::

::: answer chk:gend-nested
1. İlk küme $A$'nın sınır ayrıtları $-1$'den $0$'a giden ayrıt ile $-3$'teki iki ayrıttır, ikinci küme $B$'nin ise bir sınır ayrıtı vardır; bu yüzden ikisi de kesimdir. Köşe bölgeleri $A \cap B = \{ x \geq 0 \}$, $A \cap B^* = \{ -3 \}$, $A^* \cap B = \{ -1 \}$ ve $-2$ ile $x \leq -4$ sayılarından oluşan $A^* \cap B^*$ kümeleridir. Hiçbiri boş değildir. Tek noktalı iki köşe bölgesi sonludur.
2. $A \cap B^* = \emptyset$. Burada $A \cap B = A$ ve $A \cup B = B$ olur, bu yüzden eşitlik vardır.
3. $B$ ve $B^*$'ın bağlantılı olduğunu kullanır (@prop:gend-connected-sides). @lem:gend-finitely-many içindeki sonluluk da buna ihtiyaç duyar.
:::

::: answer chk:gend-tree
1. İki kesim: $C = \{ x \geq 0 \}$ ve $D = \{ x \leq 0 \}$. $C^* = \{ x \leq -1 \} \subsetneq D$ olur ve ikisinin arasında hiçbir şey yoktur. Demek ki ağacın köşesi, her iki yanında birer ayrıt bulunan $0$ sayısıdır.
2. Bütün köşelerin derecesi $2$'dir. Dar kesimler doğrunun tek tek ayrıtlarının taraflarıdır ve $A$, $c$-ayrıtlarını verir. Bu yüzden $T$ bir doğrudur, $T'$ de öyle.
3. Bir ağaç üzerinde evirmesiz etki eden sonlu bir grup bir köşeyi sabit bırakır. Bunu Bölüm 6 ispatlar. Burada bunu doğrudan da görebilirsiniz. Ayrıtlar bir yörünge oluşturur, bu yüzden ağaç sonludur. Geriye bir köşe ya da bir ayrıt kalana kadar bütün yaprakları tekrar tekrar çıkarın. Grup kalanı korur ve evirme olmadığı için bir köşeyi sabit bırakır.
:::

::: answer chk:gend-computing
1. $c(5) \leq 4$. Uçların sayısı hakkında hiçbir şey bilmiyoruz. Daha büyük bir $R$ için parçalar birleşebilir ve daha büyük bir yuvarın dışında daha fazla bileşen olabilir.
2. Bu $n$ için $c(n) \leq 1$ olduğunu ispatlar. Daha büyük bir yuvar için daha fazla bileşen olabilir. $1$ ve $2$ üreteçleriyle $\mathbb{Z}$'de, $0$ noktasını çıkardıktan sonra hiçbir şey parçalanmaz, ama iki uç vardır.
3. $n = 2$ ve daha büyük her sayı, çünkü var olan iki ucu bir dar kesim ayırır.
:::

## Alıştırmalar

::: solution exr:gend-comb
$B_n$, $m, j \leq n$ koşulunu sağlayan $(m, j)$ köşelerinin kümesi olsun. $B_n$'nin dışında şu bileşenler vardır: her $m \leq n$ için bir dişin geri kalanı olan $T_m = \{ (m, j) : j > n \}$ ve $m > n$ olan bütün köşelerin, $j = 0$ satırı boyunca bağlantılı olan $R_n$ kümesi. Hepsi sonsuzdur. Her sonlu küme bir $B_n$'nin içindedir, bu yüzden bir uç, böyle bileşenlerin azalan bir dizisidir. Bunlardan biri $m$ dişinin geri kalanı ise sonrakiler de öyledir. Bu, her $m \geq 0$ için bir $\tau_m$ ucu verir. Aksi hâlde dizi $R_0 \supseteq R_1 \supseteq \cdots$ dizisidir ve bu bir uç daha verir: $\sigma$.

$U(B_n, T_m) = \{ \tau_m \}$ kümesi $m \leq n$ için açıktır, bu yüzden her $\tau_m$ yalıtılmıştır. $U(B_n, R_n)$ kümesi $\sigma$'dan ve $m > n$ olan bütün $\tau_m$'lerden oluşur. Bu yüzden $\sigma$ yalıtılmış değildir ve $m \to \infty$ iken $\tau_m \to \sigma$ olur. Uçlar uzayı $\{ 0 \} \cup \{ \frac1n : n \geq 1 \}$ kümesine homeomorftur.
:::

::: solution exr:gend-prism
$(1, 0)$ ve $(0, 1)$ üreteçlerini alın ve $K_n = \{ (x, i) : |x| \leq n \}$ olsun. Hiçbir ayrıt $x > n$ olan bir noktayı $x < -n$ olan bir noktaya bağlamaz. $x > n$ olan noktalar bağlantılıdır: önce $i$'yi, sonra $x$'i değiştirin. Aynısı $x < -n$ için de geçerlidir. Bu yüzden $X \setminus K_n$ kümesinin iki bileşeni vardır ve ikisi de sonsuzdur.

Her sonlu $K$ kümesi bir $K_n$'nin içindedir. $X \setminus K$ kümesinin her sonsuz bileşeni $K_n$'nin dışında noktalar içerir, bu yüzden $X \setminus K_n$ kümesinin iki bileşeninden birini içerir. Demek ki $K$ hiçbir zaman ikiden fazla sonsuz bileşen bırakmaz. $K_0, K_1, \dots$ kümelerinin dışındaki bileşenlerin dizileri, tarafın iki sabit seçimidir, bu yüzden iki uç vardır.
:::

::: solution exr:gend-free-parts
Çizge $T_{2r}$ ağacıdır. $g$'nin uzunluğu $n + 1$ olsun ve $W_g$, indirgenmiş kelimesi $g$'nin indirgenmiş kelimesiyle başlayan elemanların kümesi olsun. Uzunluğu $n$'den büyük olan her eleman yalnız bir $W_g$'nin içindedir. $W_g$ kümesi bağlantılıdır, çünkü daha uzun bir kelimenin son harfini silip $W_g$ içinde kalabilirsiniz. $W_g$'den çıkan bir ayrıt, indirgenmiş kelimesi $g$'nin indirgenmiş kelimesinin son harfi silinmiş hâli olan elemanda biter ve bu elemanın uzunluğu $n$'dir. Bu yüzden bileşenler $W_g$ kümeleridir. İlk harf için $2r$ seçim, sonraki $n$ harfin her biri için $2r - 1$ seçim vardır. Bu yüzden sayı $2r(2r - 1)^n$'dir ve bütün bileşenler sonsuzdur. $r = 2$ için bu sayı $4 \cdot 3^n$'dir. $n \geq 1$ iken yalnızca uzunluğu $n$'den küçük olan köşeleri çıkarırsak $B(n - 1)$ yuvarını çıkarmış oluruz. Bu yüzden sayı $2r(2r - 1)^{n - 1}$'dir.
:::

::: solution exr:gend-ladder
$n$'yi, $\partial A$'nın ayrıtlarının bütün uç noktaları $|x| \leq n$ koşulunu sağlayacak şekilde seçin. $\{ x > n \}$ ve $\{ x < -n \}$ kümeleri bağlantılıdır, bu yüzden her biri $A$'nın ya da $A^*$'ın içindedir. Bunlar farklı taraflardadır, çünkü aksi hâlde taraflardan biri sonlu olur. Merdivenin iki yan kolunun her biri bu kümelerin birinden öbürüne gider. Bu yüzden her yan kolun $\partial A$ içinde en az bir ayrıtı vardır ve $|\partial A| \geq 2$ olur. Bir basamak da $\partial A$ içindeyse $|\partial A| \geq 3$ olur. Ama $\{ x \geq 0 \}$ kümesinin yalnızca iki sınır ayrıtı vardır, bu yüzden $A$ dar değildir.

$A$ dar olsun. O zaman hiçbir basamak $\partial A$ içinde değildir ve her yan kolun $\partial A$ içinde tek bir ayrıtı vardır. Gerekirse $A$ yerine $A^*$ alarak $\{ x > n \} \subseteq A$ olmasını sağlarız. O zaman $A$, $x \geq n_0$ olan $(x, 0)$ noktalarından ve $x \geq n_1$ olan $(x, 1)$ noktalarından oluşur. Hiçbir basamak $A$'dan çıkmaz, bu yüzden $n_0 = n_1$ olur. Dar kesimler $\{ x \geq n \}$ kümeleri ve bunların tümleyenleridir.
:::

::: solution exr:gend-finite-normal
$G \to G/N$ izdüşümü @prop:qiso-first gereğince bir kuazi izometridir. Bu yüzden @thm:gend-invariant gereğince uçlar uzayları arasında bir homeomorfizma verir.

$n \in N$ olsun ve $M$, $N$'nin elemanlarının uzunluklarının en büyüğü olsun. Kelime metriği soldan çarpma altında değişmez, bu yüzden şu elde edilir:
$$ d(g, ng) = |g^{-1}ng| \leq M \quad \text{bütün şu elemanlar için: } g \in G , $$
çünkü $g^{-1}ng \in N$. Demek ki $f(g) = ng$ dönüşümünün özdeşliğe uzaklığı sınırlıdır. @thm:gend-invariant ispatında, böyle iki dönüşümün uçlar üzerinde aynı dönüşümü verdiğini gördük. Bu yüzden her $\varepsilon$ ucu için $n\varepsilon = f_*(\varepsilon) = \varepsilon$ olur.
:::

::: solution exr:gend-no-group
$\mathbb{Z}$ doğrusunu alın ve her $n \neq 0$ için $n$ köşesine $|n|$ ayrıtlı bir yol ekleyin. $-n, \dots, n$ köşelerine ve bunların yollarına ait bütün noktaların sonlu kümesinin dışında iki bileşen vardır. Bu yüzden çizgenin iki ucu vardır.

Doğrunun $n \neq 0$ köşesinin derecesi $3$'tür. Bu köşedeki yolun serbest uç noktasının derecesi $1$'dir ve diğer bütün köşelerin derecesi $2$'dir. Bir otomorfizma dereceleri ve uzaklıkları korur. Bu yüzden derecesi $1$ olan bir köşe için, derecesi $3$ olan en yakın köşeye uzaklığı korur. $n$'deki yolun uç noktası için bu uzaklık $|n|$'dir. Demek ki $1, 2, 3, \dots$ köşelerindeki yolların uç noktaları, etki eden her grubun farklı yörüngelerindedir.
:::

::: solution exr:gend-torsion
$G$'nin iki ucu varsa @thm:gend-two gereğince $G$ sonsuz mertebeli bir eleman içerir. Bu yüzden her elemanının mertebesi sonlu olan sonsuz bir grubun uç sayısı iki değildir.

$G$'nin iki ucu olsun ve $H$, iki ucu da sabit bırakan elemanların alt grubu olsun. $H = G$ ise @thm:gend-two ispatı gereğince sonlu mertebeli elemanlar $N$ alt grubunu oluşturur. $H \neq G$ olsun. İspat, her $x \in G \setminus H$ elemanının $x^2 \in N$ koşulunu sağladığını gösterir, bu yüzden $x$'in mertebesi sonludur. $g \in H$ sonsuz mertebeli bir eleman ve $x \in G \setminus H$ olsun. O zaman $gx \notin H$ olur, bu yüzden $gx$ ve $x^{-1}$ sonlu mertebelidir. Ama bunların çarpımı olan $g$ sonlu mertebeli değildir. Demek ki sonlu mertebeli elemanlar bir alt grup değildir.
:::

::: solution exr:gend-hyperbolic-plane
Bir $0$ noktasını sabit tutalım. Her sınırlı $K$ kümesi, $0$ merkezli ve bir $r$ yarıçaplı bir diskin içindedir. $p$ ve $q$, $0$'a uzaklıkları $s \geq s' > r$ olan noktalar olsun. $q$'dan başlayarak, $0$'dan çıkıp $q$'dan geçen jeodezik boyunca, $0$'dan uzaklaşarak $s$ uzaklığına kadar gidin. Sonra $0$ merkezli $s$ yarıçaplı çember boyunca $p$'ye gidin. Çember bir yoldur, çünkü bir açıyı bu yönde $s$ uzaklığındaki noktaya gönderen sürekli dönüşümün görüntüsüdür. Yolun tamamı diskin dışında kalır. Demek ki diskin dışı yol bağlantılıdır. $\mathbb{H}^2 \setminus K$ kümesinin her sınırsız yol bileşeni diskin dışında bir nokta içerir, bu yüzden dışarının tamamını içerir. Demek ki her $K$ için böyle yalnız bir bileşen vardır ve $\mathbb{H}^2$'nin tek bir ucu vardır.
:::

::: solution exr:gend-bs
$(k, d)$ ikilisi, $d \in \mathbb{Z}[\frac12]$ olmak üzere $u \mapsto 2^ku + d$ dönüşümüdür. $(k, d)$'deki ayrıtlar $(k \pm 1, d)$'ye ve $(k, d \pm 2^k)$'ye gider. $Q_n$ kümeleri sonludur ve her sonlu küme bunlardan birinin içindedir. $Q_n$'nin dışının bağlantılı olduğunu gösterelim. O zaman $K \subseteq Q_n$ olmak üzere $X \setminus K$ kümesinin her sonsuz bileşeni dışarının tamamını içerir ve tek bir uç vardır.

$|d| > n$ ya da $2^nd \notin \mathbb{Z}$ ise $d$'ye *serbest* deyin. $d$ serbestse $(k, d)$ her $k$ için $Q_n$'nin dışındadır ve $k$'yi istediğimiz gibi değiştirebiliriz.

*$Q_n$'nin dışındaki her nokta, $k = n + 1$ olan bir noktaya bağlanır.* $d$ serbestse ya da $k > n$ ise $k$'yi $n + 1$ yaparız. Geriye $k < -n$ durumu kalır. Bu $k$'ye sahip bütün noktalar $Q_n$'nin dışındadır. $d$'yi, $n$'den büyük olana kadar $2^k$'lik adımlarla değiştiririz. Artık $d$ serbesttir.

*Her $(n + 1, d)$ noktası $(n + 1, n + 1)$ noktasına bağlanır.* $k = n + 1$ olan bütün noktalar $Q_n$'nin dışındadır. $d > n$ olana kadar $d$'ye $2^{n+1}$ ekleyin, böylece $d$ serbest olur. $2^jd \in \mathbb{Z}$ olacak şekilde bir $j > n$ seçin ve $(-j, d)$'ye gidin. $k = -j$ olan bütün noktalar $Q_n$'nin dışındadır. $d$ ile $n + 1$'in farkı $2^{-j}$'nin bir katıdır, bu yüzden $(-j, n + 1)$'e gidebiliriz. $n + 1$ sayısı serbesttir ve yukarı doğru $(n + 1, n + 1)$'e çıkarız.
:::

::: solution exr:gend-free-product
$|G_2| \geq 3$ olduğunu varsayabiliriz. $a \in G_1 \setminus \{ 1 \}$ elemanını ve iki farklı $b, b' \in G_2 \setminus \{ 1 \}$ elemanını seçin. Üreteç olarak $G_1$ ve $G_2$'nin sonlu üreteç kümelerinin birleşimini alın. $G_1 * G_2$'nin her elemanının bir indirgenmiş biçimi vardır: sırayla $G_1$'den ve $G_2$'den gelen, birimden farklı elemanların bir çarpımı. Bu elemanlara onun heceleri deriz.

$W$, indirgenmiş biçimi $G_1$'den bir heceyle başlayan elemanların kümesi olsun. Bir üreteçle sağdan çarpmak yalnızca son heceyi değiştirir, siler ya da bir son hece ekler. Bu yüzden $W$'den çıkan bir ayrıt $1$'de biter. Buradan $bW$'den çıkan her ayrıtın $b$'de, $b'W$'den çıkan her ayrıtın da $b'$'de bittiği çıkar. $bW$'nin elemanlarının ilk hecesi $b$'dir ve en az iki heceleri vardır; $b'$ için de aynısı geçerlidir. Bu yüzden $W$, $bW$ ve $b'W$ ayrıktır ve $1, b, b'$ elemanlarını içermezler. Bunlar sonsuzdur, çünkü $W$ kümesi $a, aba, ababa, \dots$ elemanlarını içerir.

$K = \{ 1, b, b' \}$ olsun. $X \setminus K$'nin hiçbir ayrıtı bu üç kümenin birinden çıkmaz, bu yüzden her biri $X \setminus K$'nin bileşenlerinin bir birleşimidir. Yalnızca sonlu sayıda bileşen vardır, bu yüzden üç kümenin her biri sonsuz bir bileşen içerir. Demek ki en az üç uç vardır ve @thm:gend-number gereğince sonsuz sayıda uç vardır.
:::

::: solution exr:gend-normal
$G$'nin, $N$'nin sonlu bir üreteç kümesini içeren sonlu bir üreteç kümesini seçin. Uçların sayısı bu seçime bağlı değildir. Bir $gN$ yan kümesi bağlantılıdır, çünkü $gn$'den her $gn'$'ye $N$'nin üreteçleriyle gidebilirsiniz. $N$ normal olduğu için $gN = Ng$ olur.

$K$ sonlu bir köşe kümesi olsun. $K$ ile kesişmeyen bir yan kümeye *serbest* deriz. Sonsuz sayıda yan küme vardır ve bunların yalnızca sonlu tanesi serbest değildir.

$g, h \in G$ olsun ve $\pi$, $g$'den $h$'ye bir yol olsun. $n \in N$ için $n\pi$ yolu $ng \in gN$'den $nh \in hN$'ye gider. Grup köşeler üzerinde serbest etki eder, bu yüzden $\pi$'nin bir köşesi ile $K$'nin bir noktasından oluşan her ikili en çok bir $n$'yi dışlar. Demek ki sonlu sayıda $n \in N$ dışında hepsi için $n\pi$ yolu $K$'den kaçınır. Bunu iki kez kullanırız.

- $gN$ ve $hN$ serbest olsun. $N$ sonsuzdur, bu yüzden öyle bir $n$ vardır ki $n\pi$ yolu $K$'den kaçınır. Demek ki iki yan küme $X \setminus K$'nin aynı bileşenindedir. Bu yüzden bütün serbest yan kümeler ortak bir $D$ bileşeninin içindedir.
- $gN$ serbest olmayan bir yan küme, $hN$ ise serbest olsun. O zaman $gN$'nin sonlu sayıda noktası dışında bütün $ng$ noktaları $K$'nin dışında $hN$'ye bağlanır. Bu yüzden bu noktalar $D$'nin içindedir.

$X \setminus K$'nin $D$'den farklı bir bileşeni, serbest bir yan kümenin hiçbir noktasını içermez ve sonlu sayıdaki diğer yan kümelerin her birinin yalnızca sonlu sayıda noktasını içerir. Bu yüzden bu bileşen sonludur ve $D$ var olan tek sonsuz bileşendir. Bu her $K$ için geçerlidir, bu yüzden $G$'nin tek bir ucu vardır.
:::

::: solution exr:gend-dunwoody
Bu çözümde, $\partial A$ sonluysa ve hem $A$ hem $A^*$ bir ışın içeriyorsa $A$'ya *kalın kesim* deriz. $k$, bir kalın kesimin sınırındaki en küçük ayrıt sayısı olsun ve *dar* kesimler, $k$ sınır ayrıtı olan kalın kesimler olsun. Kısım 5.5-5.7 boyunca ilerler ve “sonsuzdur” yerine “bir ışın içerir” koyarız. Temel gözlem şudur. $B$'nin sınırı sonluysa ve bir $P$ kümesi bir ışın içeriyorsa $P \cap B$ ya da $P \cap B^*$ bir ışın içerir. Çünkü ışın $\partial B$'nin her ayrıtını en çok bir kez kullanır, bu yüzden bir noktadan sonra $B$'nin bir tarafında kalır.

*Bağlantılı taraflar.* $A$ dar olsun. $\partial A$'nın ayrıtları olmadan $A$ kümesi bileşenlere ayrılır ve her bileşenin sınırında $\partial A$'nın bir ayrıtı vardır. $A$ içindeki bir ışın bir $D$ bileşeninin içindedir. $D$'nin tümleyeni $A^*$'ı içerir, bu yüzden bir ışın içerir ve $D$ bir kalın kesimdir. İkinci bir bileşen olsaydı $|\partial D| < |\partial A| = k$ olurdu ve bu yanlıştır. Bu yüzden $A$ bağlantılıdır, $A^*$ da öyle.

*Sonlu sayıda kesim.* @lem:gend-finitely-many ispatı yalnızca çizgenin bağlantılı olduğunu kullanır. Bu yüzden her ayrıt yalnızca sonlu sayıda dar kesimin sınırındadır.

*Köşe bölgeleri.* @lem:gend-corners içindeki madde 1, sınırı sonlu olan bütün kümeler için geçerlidir. $A$ ve $B$ dar olsun. $P = A$ ve $P = A^*$ için, ayrıca $A$ ile $B$'nin yerleri değiştirilerek, temel gözlem gereğince ışın içermeyen bir köşe bölgesinin, ışın içeren iki komşu köşe bölgesi vardır. Bu ikisi karşılıklıdır. Demek ki her zaman, ikisi de bir ışın içeren bir karşılıklı köşe bölgesi çifti vardır. $C$ ve $D$ böyle bir çift olsun. O zaman $C^* \supseteq D$ ve $D^* \supseteq C$ olur, bu yüzden ikisi de kalın kesimdir. Madde 1 gereğince sınırlarında birlikte en çok $2k$ ayrıt vardır, bu yüzden ikisi de dardır.

*Çaprazlamalar.* $m(A)$, $A$'yı çaprazlayan dar kesimlerin sayısı olsun. $\partial A$'nın ayrıtlarının uç noktalarını içeren sonlu ve bağlantılı bir $K$ kümesi vardır. @thm:gend-nested içindeki gibi, $A$'yı çaprazlayan her dar kesimin, $K$'nin iki köşesi arasında bir sınır ayrıtı vardır. Böyle sonlu sayıda ayrıt vardır, bu yüzden $m(A)$ sonludur. Madde 2'deki çaprazlama karşılaştırması yalnızca bütün kesimlerin ve $C$ ile $D$'nin boş olmadığını kullanır. Bu yüzden @eq:gend-crossings geçerlidir ve $m(A)$ değeri en küçük olan herhangi iki dar kesim iç içedir. $A$ bunlardan biriyse ve $g$ bir otomorfizmaysa $gA$ da bunlardan biridir. Bu yüzden $A$, her $gA$ ile iç içedir.

*Ağaç.* $\mathcal{E}$, $X$'in $g$ otomorfizmaları için bütün $gA$ ve $gA^*$ kümelerinin kümesi olsun. Bu kesimler ikişer ikişer iç içedir. $\mathcal{E}$ içinde $C \subseteq E \subseteq D$ ise $C$'den $D^*$'a giden bir yol $\partial E$'nin bir ayrıtını içerir. Bu yüzden verilen $C$ ve $D$ için böyle yalnızca sonlu sayıda $E$ vardır. Demek ki $\mathcal{E}$, Kısım 5.7'deki üç özelliği taşır. @prop:gend-structure-tree ispatı yalnızca bu özellikleri ve $\mathcal{E}$'nin elemanları ile bunların tümleyenlerinin boş olmadığını kullanır. Bu yüzden $T(\mathcal{E})$ bir ağaçtır. Otomorfizmalar onun üzerinde $g[C] = [gC]$ ile etki eder ve ayrıtlar bir yörünge oluşturur.
:::

::: solution exr:gend-extra-generator
Kısım 5.8'deki `Cuts` programı, $1$'deki ayrıtlardan geçen, bir ya da iki sınır ayrıtlı hiçbir küme bulmaz. Üç ayrıt için, tümleyen farkıyla, $1$'den $c$'ye ve $cu$'ya giden ayrıtlardan geçen bir küme ve $1$'den $u^{-1}c$'ye giden ayrıttan geçen bir küme bulur. $1$'den $u$'ya ve $u^{-1}$'e giden ayrıtlardan geçen hiçbir küme bulmaz. İlk kümenin sınır ayrıtları $\{ 1, c \}$, $\{ 1, cu \}$ ve $\{ u, c \}$'dir.

Şimdi sonsuz $X$ çizgesi için ispatı verelim. $g$'deki *üçgen* $\{ g, gu, gu^{-1} \}$ kümesidir. Her $g$ köşesi iki komşu üçgen verir: $g$'deki üçgen ve $gc$'deki üçgen. Bunları üç ayrıt bağlar: $g$'den $gc$'ye, $g$'den $gcu$'ya ve $gu$'dan $gc$'ye giden ayrıtlar. Sonuncusu $cu$ üretecine aittir, çünkü $gc \cdot cu = gu$. $g$ yerine $gc$ alınırsa bunlar yine aynı üç ayrıttır. Farklı üçgenler arasında başka ayrıt yoktur. Üçgenler, bu komşu çiftleriyle, $c$ ve $u$ üreteçlerinde olduğu gibi $T_3$ ağacını oluşturur.

$A$, $X$'in bir kesimi olsun.

- *Hiçbir üçgenin her iki tarafta da noktası yoktur.* O zaman $A$ üçgenlerin bir birleşimidir ve farklı taraflarda bulunan komşu üçgenler vardır. Aralarındaki üç ayrıtın hepsi $\partial A$'nın içindedir. Bu yüzden $|\partial A| \geq 3$ olur. Eşitlik varsa yalnızca bir komşu üçgen çifti farklı taraflardadır. Bu yüzden $A$, ağacın bu yerinin iki tarafından biridir.
- *Bir üçgenin her iki tarafta da noktası vardır.* O zaman ayrıtlarından ikisi $\partial A$'nın içindedir. Noktalarından biri, buna $v$ deyin, bir taraftadır, diğer ikisi öbür taraftadır. $v$'den $vc$ üzerinden $vu$'ya giden yol ile $vu^{-1}$'den $vu^{-1}c$ üzerinden $v$'ye giden yol, $v$'yi diğer iki noktaya bağlar. Bu yolların ortak ayrıtı yoktur ve üçgenin hiçbir ayrıtını kullanmazlar, bu yüzden her biri $\partial A$'nın bir ayrıtını içerir. Demek ki $|\partial A| \geq 4$ olur.

Bu yüzden $k = 3$ olur ve dar kesimler, iki komşu üçgen arasındaki yerlerin taraflarıdır. $k$ artık $1$ değil $3$ olduğu hâlde, bunlar $c$ ve $u$ üreteçleri için dar kesimlerle aynı kümelerdir. İç içedirler ve yapı ağacı değişmez.
:::

::: solution exr:gend-lean-corners
Mathlib'de, $x \in A$ ve $y \in B$ olan komşu köşe ikilileri $(x, y)$ için `G.interedges A B` vardır. Bu yüzden $|\partial A|$, `G.interedges A Aᶜ` kümesinin eleman sayısıdır. İlk teorem bunu, bütün köşe ikilileri üzerinden, terimleri $0$ ve $1$ olan bir toplam olarak yazar. O zaman her ikili için terimleri karşılaştırmak yeter ve bu, $32$ durumluk bir listedir.

```lean
open Finset

theorem card_boundary {V : Type*} [Fintype V] [DecidableEq V]
    (G : SimpleGraph V) [DecidableRel G.Adj] (A : Finset V) :
    #(G.interedges A Aᶜ) = ∑ p : V × V,
      if p.1 ∈ A ∧ p.2 ∉ A ∧ G.Adj p.1 p.2 then 1 else 0 := by
  rw [← card_filter]
  congr 1
  ext p
  simp [SimpleGraph.mem_interedges_iff]

theorem card_boundary_corners {V : Type*} [Fintype V] [DecidableEq V]
    (G : SimpleGraph V) [DecidableRel G.Adj] (A B : Finset V) :
    #(G.interedges (A ∩ B) (A ∩ B)ᶜ) + #(G.interedges (A ∪ B) (A ∪ B)ᶜ)
      ≤ #(G.interedges A Aᶜ) + #(G.interedges B Bᶜ) := by
  simp only [card_boundary, ← sum_add_distrib]
  refine sum_le_sum fun p _ => ?_
  by_cases h₁ : p.1 ∈ A <;> by_cases h₂ : p.1 ∈ B <;>
    by_cases h₃ : p.2 ∈ A <;> by_cases h₄ : p.2 ∈ B <;>
    by_cases h₅ : G.Adj p.1 p.2 <;> simp [h₁, h₂, h₃, h₄, h₅]
```
:::
