---
title: Çözümler
source: content/G9-differential-topology/07-handle-decompositions/solutions.md
source_hash: "0f2438bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hndl-opening
1. Yan yana iki düz şeridi olan diskin üç sınır çemberi vardır. Bu yüzden üç kapağa ihtiyacımız var. Yüzey bir küredir ve $\chi = 1 - 2 + 3 = 2$ olur.
2. Bir kenar. Kenar boyunca giden bir iplik, geri dönmeden önce şeritlerin dört kenarının hepsinden geçer.
3. Köşeler yuvarlandıktan sonra her $\lambda$ için bir $D^n$ yuvarıdır. Tuğlalar yalnızca sınırın yapıştırdığımız kısmında farklıdır.
4. Her ikisinin de bir diski ve bir şeridi vardır, bu yüzden $\chi = 1 - 1 = 0$ olur.
:::

::: answer chk:hndl-handles
1. Yapıştırma küresi ve kuşak küresi, $1$ indeksi için $S^0$ ve $S^2$, $2$ indeksi için $S^1$ ve $S^1$, $3$ indeksi için $S^2$ ve $S^0$ olur.
2. O önerme, her biri bütünüyle alınan sınır bileşenleri boyunca yapıştırır. Bir şeridin iki ucu, sınır çemberlerinin içinde aralıklardır ve bu aralıkların uçlarında sonucun başlangıçta köşeleri vardır.
3. $3\pi/2$ açısı: $W$ tarafından yarım dönüş, tuğladan da dörtte bir dönüş.
4. Adım 2'de ve Adım 3'te. Adım 2'de alan, yuvarlanmış köşeyi içeriden dışarıya doğru geçmelidir ve bunun için hem $\eta s > 0$ hem $\eta t > 0$ kullanılır. Adım 3'te kulptan çıkmış bir akış çizgisi geri dönmemelidir.
5. İki. @prop:hndl-isotopy içindeki madde 3 gereğince çatılamalar, $S^1 \to \mathrm{O}(1) = \{ \pm 1 \}$ dönüşümlerinin homotopi sınıflarına karşılık gelir. Aynı sonucu verirler, çünkü $D^1$'in $y \mapsto -y$ yansıması tuğlaya genişler.
:::

::: answer chk:hndl-morse
1. Çarpımın $|\mathbf{x}|^2 = \varepsilon$ tarafında $f = c - \varepsilon + |\mathbf{y}|^2$ olur. Bu, $\mathbf{y} \neq \mathbf{0}$ için $c - \varepsilon$'dan büyüktür, bu yüzden yalnızca yapıştırma küresi $c - \varepsilon$ seviyesinde bulunur. Çarpanla birlikte $|x| = 1$ tarafının tamamı bu seviyede bulunur, @eq:hndl-morse-level gereğince.
2. Bir $n$-kulp. Seviye kümesinin küçük bir $S^{n-1}$ küresi olan bir bileşeni bir noktaya büzülür ve kaybolur.
3. Tanım gereğince bir çarpımdır, $W \cong V \times [0, 1]$.
4. Evet. Kulplar kritik değerlerin sırasıyla gelir ve iki Morse fonksiyonunun kritik noktaları farklı sıralarda olabilir. @thm:hndl-rearrangement onları indekslerin sırasına koyar.
:::

::: answer chk:hndl-order
1. Boyut sayımında. $\mu = \lambda + 1$ için yapıştırma küresinin ve kuşak küresinin boyutlarının toplamı $\dim N$ olur. Transversal bir dönüşüm kuşak küresini ıskalamaz, onunla sonlu sayıda noktada kesişir.
2. Kapak bir disk, disk bir kapak, şerit de bir şerit olur. Yüzey aynıdır, bu yüzden şeritte yine bir yarım dönüş vardır. Aynı biçimde bir ayrışım elde ederiz.
3. 1-kulp, yuvarı $V \times [0, 1]$ yakasıyla birleştirmelidir, çünkü $W$ bağlantılıdır. Bu yüzden $V$ bağlantılıdır ve @ex:hndl-ball-pair gereğince $W \cong V \times [0, 1]$ olur.
4. Hayır. @prop:hndl-function ile verilen fonksiyonun kapalı bir manifold üzerinde bir maksimumu vardır, bu yüzden en az bir 3-kulp vardır.
:::

::: answer chk:hndl-complex
1. Yarım dönüşlü her şerit için kapak, şeridin üzerinden aynı yönde iki kez geçer. Bu yüzden uygun yönlendirmeler için $D_1 = 0$ ve $D_2 = \begin{pmatrix} 2 \\ 2 \end{pmatrix}$ olur. Dolayısıyla $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$ ve $H_2 = 0$ olur.
2. Bir kesişmedeki işaret, yapıştırma küresinin bir yönlendirmesini ve kuşak küresinin normal uzayının bir yönlendirmesini gerektirir. Özlerin yönlendirmeleri bunların her ikisini de verir.
3. Devriği. @eq:hndl-dual-matrix gereğince $D_2^* = (-1)^{\lambda+1} D_2^{\mathsf{T}} = D_2^{\mathsf{T}}$ olur.
4. $H_2(W) = \mathbb{Z}$ olur; @eq:hndl-duality gereğince de $H_1(W, \partial W) \cong H^3(W) = 0$ olur, çünkü $W$'nin $3$ indeksli kulbu yoktur ve $H_2(W)$ serbesttir.
5. Hayır. Euler karakteristiği $2 + 3 = 5$'tir ve @eq:hndl-euler-boundary gereğince bir sınırın Euler karakteristiği çifttir.
:::

::: answer chk:hndl-slides
1. Burulmuştur. Kendi yoluna ek olarak $h_j$'nin yarım dönüşünden bir kez geçer.
2. $D_\lambda' D_{\lambda+1}' = D_\lambda P P^{-1} D_{\lambda+1} = D_\lambda D_{\lambda+1} = 0$.
3. O zaman @eq:hndl-finger-chart içindeki $v$ ve $w$'nin her birinin en az bir koordinatı vardır. Çatıyı yay boyunca, $v$'nin bir yönü ve $w$'nin bir yönü işaret değiştirecek şekilde döndürebiliriz. Determinant işaretini korur ve $S_i$ küresi $B_j$'ye öbür yönlendirmeyle varır.
4. $D_1$ sıfırlardan oluşan yeni bir sütun alır, çünkü yeni 1-kulbun her iki ucu 0-kulpların aynı bileşeni üzerindedir. $D_2$ yeni bir satır ve yeni bir sütun alır; bunların kesiştiği yerde $\pm 1$, başka yerlerde $0$ vardır. $D_3$ yeni bir satır alır ve bu satır $0$'dır, çünkü $D_2D_3 = 0$.
:::

::: answer chk:hndl-surfaces
1. Kenarları @fig:hndl-surface-edges ile verilen kurala göre izleyin. İki sınır çemberi vardır. Bu yüzden bir kapak yetmez. İki kapakla $\chi = 1 - 2 + 2 = 1$ olur ve yüzey $\mathbb{R}P^2$'dir.
2. @lem:hndl-three-bands gereğince her simit iki projektif düzlem sayılır. Bu yüzden yüzey $\#^5 \, \mathbb{R}P^2$'dir ve $\chi = -3$ olur.
3. Bütün şeritlerin düz olduğu durumda. Ayakları dairesel halkanın iki farklı sınır çemberi üzerinde olan hiçbir $b$ şeridi olmasaydı, $\partial A$'nın en az iki bileşeni olurdu.
4. Hayır. Bir kaydırma, diskin şeritleriyle birlikte bir difeomorfizmasıdır ve sınır çemberlerinin sayısı bir değişmezdir.
:::

::: answer chk:hndl-low
1. Fonksiyon bir 0-kulp ve bir 3-kulp verir, yani iki yuvar ve $0$ cinsi. $1$ ve $2$ indeksli standart bir çift $1$ cinsini verir.
2. İki disk yerine bir tüp konur. Tüp yönlendirmeye uyuyorsa sonuç bir simit, uymuyorsa bir Klein şişesidir.
3. $\det \begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix} = 5$ olur ve bir elemanı $1$ olan bir matrisin koçekirdeği devirlidir. Bu yüzden grup $\mathbb{Z}/5$'tir.
4. Determinant $0$'dır, çünkü $H_1(S^2 \times S^1) = \mathbb{Z}$ sonsuzdur.
5. @eq:hndl-slide-form gereğince matris $\begin{pmatrix} \pm 2 & 1 \\ 1 & 0 \end{pmatrix}$ olur. Hareket eden bileşenin çatılaması artık $\pm 2$'dir.
:::

::: answer chk:hndl-computing
1. $D_2 = 3 \cdot (1, 2)^{\mathsf{T}}$ olur ve $(1, 2)$, $\mathbb{Z}^2$'nin bir tabanının parçasıdır. Bu yüzden $H_1 = \mathbb{Z}/3 \oplus \mathbb{Z}$ olur ve $h_1 + 2h_2$ sonlu kısmı üretir.
2. $g_2$'nin satırı. Bu satır, satır $2$ eksi satır $1$ olur.
3. Bilmiyoruz. Eleman, kesişmeleri işaretleriyle sayar. İşaretleri $+$, $+$, $-$ olan üç kesişme olabilir, standart bir çiftin ise yalnızca bir kesişmesi vardır. Bölüm 9, bazı koşullar altında fazla kesişmeleri giderir.
:::

::: answer chk:hndl-g18-link
1. 4-manifold, $W_L \natural W_{L'}$ sınır bağlantılı toplamıdır, bu yüzden yeni sınır $\partial W_L \# \partial W_{L'}$ olur. Kenetlenme matrisinin köşegeninde $Q_L$ ve $Q_{L'}$ blokları, başka yerlerde $0$ vardır, çünkü birbirinden ayrılmış düğümler kenetlenmiş değildir.
:::

## Alıştırmalar

::: solution exr:hndl-annulus-mobius
1. Bir düz şeridi olan bir disk bir dairesel halkadır, bir burulmuş şeridi olan bir disk ise bir Möbius şerididir. Bir 0-kulba ihtiyacımız vardır ve ikinci bir kulp olmadan bir disk elde ederiz. Bu yüzden en küçük sayı iki kulptur.
2. Bir $V$ çemberine göre dairesel halka $V$'nin bir yakasıdır ve hiçbir kulp gerekmez. $V$ her iki çemberden oluşsun. @eq:hndl-euler gereğince $0 = c_0 - c_1 + c_2$ olur. Dairesel halkanın $V$'nin dışında sınır bileşeni yoktur, bu yüzden üzerindeki bir fonksiyonun içeride bir maksimumu vardır ve $c_2 \geq 1$ olur. Dolayısıyla $c_1 \geq 1$ olur. Bir 1-kulp ve bir 2-kulp yeterlidir: madde 1'deki ayrışımı baş aşağı çevirin (@prop:hndl-dual). Şerit iki yakayı birleştirir ve kapak deliği kapatır.
:::

::: solution exr:hndl-extreme-index
$0$ indeksi için yapıştırma küresi boştur ve kuşak küresi $S^{n-1}$ küresinin tamamıdır, yani yeni bir yuvarın sınırıdır. $n \geq 2$ için üst sınır yeni bir bileşen kazanır.

$n$ indeksi için yapıştırma küresi $S^{n-1}$'dir ve kuşak küresi boştur. Kulp, üst sınırın bir bileşeninin tamamını örter ve bu bileşen kaybolur.

$n = 1$ için $S^0$ küresi iki noktadan oluşur, bu yüzden iki bileşen gelir ya da gider.
:::

::: solution exr:hndl-count
1. Boyutu tek sayı olan kapalı bir manifold için $\chi = 0$ olur (@prop:pdual-odd-euler). Bu yüzden $1 - 5 + c_2 - 1 = 0$ ve $c_2 = 5$ olur.
2. $\chi = 1 + b + 1 = b + 2$. Aralarındaki fark $1$ olan iki indeks yoktur, bu yüzden bütün $d$ dönüşümleri $0$'dır. Gruplar $\mathbb{Z}$, $0$, $\mathbb{Z}^b$, $0$, $\mathbb{Z}$ olur.
3. @thm:hndl-boundary-operator gereğince $H_\lambda$, $\mathbb{Z}^{c_\lambda}$'nın bir alt grubunun bir bölümüdür, bu yüzden $c_\lambda$ en az $H_\lambda$'nın rankı kadardır. Bu ranklar $1$, $2g$, $1$'dir. Bu yüzden en az $2g + 2$ kulp vardır ve $2g$ şeridi ve bir kapağı olan bir diskte bu sayıda kulp vardır.
:::

::: solution exr:hndl-dual-projective
1. Dual ayrışımın yine her indeksten bir kulbu vardır. Şeridinde bir yarım dönüş vardır, çünkü yüzey $\mathbb{R}P^2$'dir. Bu yüzden @ex:hndl-projective-plane gereğince $D_1^* = (0)$ ve $D_2^* = (\pm 2)$ olur.
2. $n = 2$ ile formül $D_2^* = -D_1^{\mathsf{T}} = (0)$ ve $D_1^* = D_2^{\mathsf{T}} = (\pm 2)$ verirdi. Her ikisi de yanlıştır. @eq:hndl-dual-matrix için verilen ispat, dual kulbun özünü $W$'nin bir yönlendirmesinin yardımıyla yönlendirir ve $\mathbb{R}P^2$'nin bir yönlendirmesi yoktur. $\mathbb{Z}/2$ katsayılarıyla yönlendirme gerekmez ve dört matrisin hepsi $0$'dır.
:::

::: solution exr:hndl-sphere-product
1. Her küreyi iki diske kesin: $S^p = D_-^p \cup D_+^p$ ve $S^q = D_-^q \cup D_+^q$. $D_-^p \times D_-^q$ parçası bir yuvardır, 0-kulp budur.

   $D_+^p \times D_-^q$ parçası bir $p$-kulptur. Yapıştırma küresi $\partial D_-^p \times 0$'dır. Bu adımdan sonra elimizde, sınırı $S^p \times \partial D_-^q$ olan $S^p \times D_-^q$ vardır. $D_-^p \times D_+^q$ parçası, $D_-^p \times \partial D_+^q$ boyunca yapıştırılmış bir $q$-kulptur ve yapıştırma küresi $0 \times \partial D_-^q$'dur. Son parça $D_+^p \times D_+^q$ bütün sınırı boyunca yapıştırılır. Bu yüzden bir $(p+q)$-kulptur.

   İki yapıştırma küresi $S^{p+q-1} = \partial(D_-^p \times D_-^q)$ içinde bulunur. Bunlar, $\mathbb{R}^p \times \mathbb{R}^q$'nun iki çarpanındaki $S^{p-1}$ ve $S^{q-1}$ küreleridir. $D_-^p \times 0$ ve $0 \times D_-^q$ disklerini sınırlarlar ve bu diskler bir noktada, transversal olarak kesişir. Bu yüzden iki küre, $p = q = 2$ için Hopf kenedinin iki çemberi gibi, bir kez kenetlenmiştir.

2. $n = p + q$ olsun. $S^p \times S^q$ manifoldu kapalı ve yönlendirilebilirdir. Ayrıca bağlantılıdır ve bir $n$-kulp vardır. Bu yüzden $H_n = \mathbb{Z}$, $D_n$'nin çekirdeğidir ve $D_n = 0$ olur. Aynı nedenle $D_1 = 0$ olur: bir 0-kulp vardır ve $H_0 = \mathbb{Z}$'dir.

   $\lambda$ ne $1$ ne de $n$ ise, $D_\lambda$ yalnızca $\{ \lambda - 1, \lambda \} = \{ p, q \}$ için $0$'dan farklı olabilir. O zaman $\lambda - 1$ indeksli kulbun kuşak küresi ile öbür kulbun yapıştırma küresi kesişmez. Örneğin $q = p + 1$ olsun. $p$-kulbun kuşak küresi $\operatorname{int} D_+^p \times \partial D_-^q$ içinde, $q$-kulbun yapıştırma küresi ise $D_-^p \times \partial D_-^q$ içinde bulunur. $p = q + 1$ için iki çarpanın yerlerini değiştirin.

   Demek ki homoloji serbesttir ve $0$, $p$, $q$ ve $p + q$ derecelerinin her birinde bir üreteci vardır. $p = q$ için bu, $p$ derecesinde $\mathbb{Z}^2$ demektir.
:::

::: solution exr:hndl-torus-slope
1. $S$ bu eğri olsun. $p$ ve $q$ sayıları aralarında asaldır, bu yüzden $(p, q)$, $\mathrm{GL}_2(\mathbb{Z})$'deki bir matrisin bir sütunudur. Bu matris, simidin $S^1 \times 1$'i $S$'ye gönderen bir difeomorfizmasını verir. Bu yüzden $S$ boyunca kesilen simit bir dairesel halkadır. 2-kulp bunun iki ucunu iki diskle kapatır, bu yüzden $\partial W$ bir küredir.
2. $W$'nin bir 0-kulbu, bir 1-kulbu ve bir 2-kulbu vardır. @thm:svk-attach-cell gereğince $\pi_1(W) = \mathbb{Z}/p$ olur. Bu, $p = 0$ için $\mathbb{Z}$'dir. Matrisler $D_1 = (0)$ ve $D_2 = (p)$'dir. Bu yüzden $p \geq 1$ için $H_2(W) = 0$, $p = 0$ için $H_2(W) = \mathbb{Z}$ olur.
3. $\partial W$ küresine bir 3-kulp yapıştırın. 2-kulp ve 3-kulp birlikte, meridyeni $S$ olan ikinci bir dolu simit oluşturur. @ex:hndl-lens-matrices gereğince kapalı manifold, $p = 1$ için $S^3$, $p \geq 2$ için $L(p, q)$ mercek uzayıdır. $p = 0$ için $S$ eğrisi $V$'nin bir meridyenidir ve @ex:tubn-solid-tori gereğince $S^2 \times S^1$ elde ederiz. Demek ki $W$, açık bir yuvarı çıkarılmış bu manifolddur. $S^3$ için geriye kalan bir yuvardır, @cor:tubn-disc-complement sonrasındaki açıklama gereğince.
:::

::: solution exr:hndl-surface-one-disc
Yüzeyin disklerden, şeritlerden ve kapaklardan oluşan bir ayrışımını alın. $\Gamma$, her disk için bir köşesi ve her şerit için bir ayrıtı olan çizge olsun.

*Çizge bağlantılıdır.* Her kapak bir çember boyunca yapıştırılmıştır, bu yüzden kapaklar olmadan da yüzey hâlâ bağlantılıdır. Disklerin ve şeritlerin birleşimi, ancak ve ancak $\Gamma$ bağlantılı ise bağlantılıdır.

*Bir adım.* İki ya da daha çok disk varsa, bir $h$ şeridi iki farklı $D_1$ ve $D_2$ diskini birleştirir, çünkü $\Gamma$ bağlantılıdır. Bunları çizin: $D_1 \cup h \cup D_2$ yine bir disktir. Öbür bütün şeritlerin uçları bu yeni diskin sınırı üzerindedir ve kapaklar oldukları gibi kalır. Bir disk ve bir şerit eksilmiştir ve çizge hâlâ bağlantılıdır. Sonlu sayıda adımdan sonra bir disk kalır.

*Yukarıdan.* Şimdi resmi baş aşağı okuyun. Kapaklar disk, şeritler şerit, disk de bir kapaktır. Aynı adımlarla kapakların sayısı bire iner. Her adım bir kapağı ve bir şeridi kaldırır ve disklerin sayısı değişmez.
:::

::: solution exr:hndl-simply-connected
1. $\pi_1(\Sigma)$ aşikârsa $H_1(\Sigma) = 0$ olur. $\Sigma$, $k \geq 1$ şeridi ve bir kapağı olan bir disk olsun. O zaman $D_1 = 0$ olur ve $D_2$'nin $k$ elemanlı bir sütunu vardır. $k \geq 2$ için $H_1 = \mathbb{Z}^k / D_2\mathbb{Z}$ grubu sonsuzdur. $k = 1$ için şerit burulmuştur, çünkü tek bir kapak yüzeyi kapatır. Bu yüzden $H_1 = \mathbb{Z}/2$ olur. Dolayısıyla $k = 0$'dır ve $\Sigma$, $S^2$'dir. @eq:hndl-surface-list listesindeki öbür bütün yüzeyler için $k \geq 1$ olur.
2. @prop:hndl-one-zero-handle gereğince, $V = \emptyset$ ve $V' = \partial F$ alınarak, $F$ yüzeyinin bir 0-kulbu olan ve 2-kulbu olmayan bir ayrışımı vardır. $c$, 1-kulpların sayısı olsun. @lem:hndl-core gereğince $F$, bir köşesi ve $c$ ayrıtı olan bir çizgenin homotopi tipindedir, bu yüzden $\pi_1(F)$, $c$ üreteçli serbest gruptur. Bu grup aşikârdır, bu yüzden $c = 0$ olur. Dolayısıyla $F$ bir 0-kulptur, yani bir disktir.
:::

::: solution exr:hndl-boundary-sum
$X = W \natural W'$ olsun. $\operatorname{int} W$ ve $\operatorname{int} W'$ kümeleri, $\operatorname{int} X$'in ayrık açık kümeleridir. Kompakt destekli sınıfların sıfırla genişletilmesi şu dönüşümleri verir:
$$ e \colon H^{2k}(W, \partial W) \to H^{2k}(X, \partial X) , \qquad e' \colon H^{2k}(W', \partial W') \to H^{2k}(X, \partial X) . $$

*Bir taban oluştururlar.* Kap çarpımının doğallığı gereğince, $i \colon W \to X$ kapsama dönüşümü olmak üzere $D(e(a)) = i_*D(a)$ olur; aynısı $e'$ için de geçerlidir. Homotopi farkıyla $X$, $W$ ve $W'$ ile bunları birleştiren bir yaydan oluşur. Bu yüzden $H_{2k}(X) = H_{2k}(W) \oplus H_{2k}(W')$ olur. $D$ üç manifoldun hepsi için bir izomorfizma olduğundan, $e \oplus e'$ bir izomorfizmadır.

*Çarpımlar.* $e(a) \smile e(b) = e(a \smile b)$ olur ve $e$, yönlendirmenin sınıfı üzerindeki değeri korur. Bu yüzden $Q_X(e(a), e(b)) = Q_W(a, b)$ olur. $e(a)$ ve $e'(a')$ sınıflarının destekleri ayrıktır ve çarpımları $0$'dır. Bu yüzden $Q_X = Q_W \oplus Q_{W'}$ olur. $\mathbb{R}$ üzerinde iki formun her biri için köşegen bir matris seçin ve işaretleri sayın: $\sigma(X) = \sigma(W) + \sigma(W')$.

*Kenet.* $L$ ve $L'$'yü, aynı çatılamalarla, $S^3$'ün iki ayrık yuvarına koyun. 0-kulp $D^4 = D^4 \natural D^4$'tür ve $L$'nin kulpları ile $L'$'nün kulpları farklı kısımlara yapıştırılmıştır. Bu yüzden bu kenet $W_L \natural W_{L'}$'yü verir.
:::

::: solution exr:hndl-free-group
1. @lem:hndl-core gereğince $W$, $g$ yayı olan bir yuvarın homotopi tipindedir. Yuvarı bir noktaya büzün. $g$ çemberin bir kama toplamını elde ederiz ve bunun temel grubu $g$ üreteçli serbest gruptur (@prop:svk-wedge).
2. $\pi_1(T^2 \times [0, 1]) = \mathbb{Z}^2$ grubu değişmelidir ve devirli değildir. Serbest bir grup yalnızca en çok bir üreteci varsa değişmelidir ve o zaman devirlidir. Bu yüzden kalın simit dışlanır. Kapalı bir $M$ 3-manifoldu için $H_3(M; \mathbb{Z}/2)$ grubu $0$ değildir. Bir çizgenin homotopi tipi ise $0$ verirdi.
:::

::: solution exr:hndl-lens-sum
1. $W$, açık bir yuvarı çıkarılmış $L(p, q)$ olsun; $W'$ de $L(p', q')$ için aynısı olsun. Bunların @exr:hndl-torus-slope içindeki $0$, $1$, $2$ indeksli kulplardan oluşan ayrışımlarını alın. Toplam $M = W \cup (S^2 \times [0, 1]) \cup W'$ olur.

   Küreyi iki diske kesin: $S^2 = D_- \cup D_+$. $D_- \times [0, 1]$ parçası, $W$ ile $W'$'yü birleştiren bir 1-kulptur. $D_+ \times [0, 1]$ parçası, bütün sınırı boyunca yapıştırılmış bir yuvardır, yani bir 3-kulptur. İki 0-kulp ve birleştiren 1-kulp bir yuvar oluşturur (@ex:hndl-ball-pair). $W$'nin kulpları ile $W'$'nün kulpları bunun sınırının farklı kısımlarına yapıştırılmıştır.

   Böylece bir 0-kulbumuz, $1$ indeksli iki kulbumuz, $2$ indeksli iki kulbumuz ve bir 3-kulbumuz vardır. Her 2-kulbun yapıştırma çemberi yalnızca kendi kısmının 1-kulbunun üzerinden geçer. Dolayısıyla şunu elde ederiz:
   $$ D_1 = 0 , \qquad D_2 = \begin{pmatrix} p & 0 \\ 0 & p' \end{pmatrix} , \qquad D_3 = 0 , $$
   burada $D_3 = 0$ olmasının nedeni $M$'nin kapalı ve yönlendirilmiş olmasıdır. Homoloji $\mathbb{Z}$, $\mathbb{Z}/p \oplus \mathbb{Z}/p'$, $0$, $\mathbb{Z}$ olur.

2. $h_1, h_2$ 2-kulplar, $g_1, g_2$ de 1-kulplar olsun. Olası listelerden biri şudur ve `examples/G9/handles` içindeki `TestSum` bunu tekrarlar:

   | Kaydırma | Kaç kez | Sonraki matris |
   | --- | --- | --- |
   | $h_2$, $h_1$ üzerinden | $1$ | $\begin{pmatrix} 2 & 2 \\ 0 & 3 \end{pmatrix}$ |
   | $g_1$, $g_2$ üzerinden | $1$ | $\begin{pmatrix} 2 & 2 \\ -2 & 1 \end{pmatrix}$ |
   | $h_1$, $h_2$ üzerinden | $2$ | $\begin{pmatrix} 6 & 2 \\ 0 & 1 \end{pmatrix}$ |
   | $g_2$, $g_1$ üzerinden | $2$ | $\begin{pmatrix} 6 & 0 \\ 0 & 1 \end{pmatrix}$ |

   Bu yüzden $H_1(M) = \mathbb{Z}/6$ olur ve $M$ ile $L(6, 1)$'in homolojisi aynıdır.

3. Hayır. @thm:svk-attach-cell gereğince $\pi_1(M)$'nin $a$, $b$ olmak üzere iki üreteci ve $a^2 = b^3 = 1$ bağıntıları vardır. $a \mapsto (1\,2)$, $b \mapsto (1\,2\,3)$ kuralı, $S_3$ simetrik grubuna örten bir homomorfizma tanımlar. Bu yüzden $\pi_1(M)$ değişmeli değildir, ama $\pi_1(L(6, 1)) = \mathbb{Z}/6$ değişmelidir.
:::

::: solution exr:hndl-heegaard-genus
1. @prop:hndl-heegaard ispatındaki ayrışımı ve $H_1$ ve $H_2$ parçalarını, $1$ indeksli $g$ kulp ve $2$ indeksli $g'$ kulpla alın. @eq:hndl-euler-boundary gereğince, $n = 3$ için şunlar geçerlidir:
   $$ \chi(\Sigma) = 2\chi(H_1) = 2(1 - g) , \qquad \chi(\Sigma) = 2\chi(H_2) = 2(1 - g') . $$
   Bu yüzden $g = g'$ ve $\chi(M) = 1 - g + g' - 1 = 0$ olur. Bu sayım hiçbir yönlendirme kullanmaz.

2. $H_2$ kulplu cismi, $\Sigma$'dan bakıldığında, $2$ ve $3$ indeksli kulplardan oluşur. Bu yüzden $M$, homotopi farkıyla, $H_1$'e $2$ ve $3$ boyutlu hücreler yapıştırılarak elde edilir. @thm:svk-attach-cell ve @prop:svk-higher-cells gereğince $\pi_1(M)$, $g$ üreteçli serbest bir grup olan $\pi_1(H_1)$'in bir bölümüdür (@exr:hndl-free-group). Bu yüzden bu üreteçlerin görüntüleri $\pi_1(M)$'yi üretir. $T^3$ için grup $\mathbb{Z}^3$'tür ve bunun bölümü olan $(\mathbb{Z}/2)^3$ üçten az elemanla üretilemez.

3. $T^3 = \mathbb{R}^3/\mathbb{Z}^3$ üzerinde $f(x, y, z) = \cos 2\pi x + \cos 2\pi y + \cos 2\pi z$ alın. Kritik noktaların bütün koordinatları $\{ 0, \frac12 \}$ içindedir. Bu noktalar yozlaşmamıştır ve indeks, $0$ olan koordinatların sayısıdır. Bu yüzden değerler, $0$ indeksli bir nokta için $-3$, $1$ indeksli üç nokta için $-1$, $2$ indeksli üç nokta için $1$ ve $3$ indeksli bir nokta için $3$ olur. @thm:hndl-morse gereğince $\{ f \leq 0 \}$, üç 1-kulbu olan bir yuvardır ve yönlendirilebilirdir. Bu yüzden @ex:hndl-solid gereğince $V_3$'tür. $(\frac12, \frac12, \frac12)$ ile öteleme $f$'nin işaretini değiştirir ve bu küme ile $\{ f \geq 0 \}$ kümesinin yerlerini değiştirir. Bu yüzden $f = 0$ yüzeyi, cinsi $3$ olan bir ayrışım verir.
:::

::: solution exr:hndl-hopf-attaching
1. Küçük yuvar $\{ |z_0|^2 + |z_1|^2 < \delta |z_2|^2 \}$'dir. $W$ üzerinde $(z_0, z_1)$ ikilisi $0$ değildir. Bu yüzden $([z_0, z_1, z_2], t) \mapsto [z_0, z_1, (1 - t)z_2]$, $W$'nin $z_2 = 0$ doğrusu üzerine bir deformasyon retraksiyonudur. 4-kulp, koordinatları $(z_0/z_2, z_1/z_2)$ olan yuvardır ve sınırı $0$ çevresinde bir $S^3$ küresidir. Retraksiyon, bu kürenin $(z_0, z_1)$ noktasını $[z_0, z_1]$'e gönderir.
2. $\varphi_1(z, y) = z \cdot (\sqrt{1 - r^2|y|^2}, \, ry)$ olur. Bu yüzden $y$ sabit tutulduğunda eğri, $z \in S^1$ sayılarıyla çarpmanın bir yörüngesidir ve $h$ bunun üzerinde $[\sqrt{1 - r^2|y|^2}, \, ry]$ sabit değerini alır. $y = 0$ ve $y = 1$ liflerinin kenetlenme sayısı @ex:hndl-unknot-framings gereğince $1$'dir. $\mathbb{C}P^1$'in farklı iki noktasından oluşan sıralı ikililer bağlantılı bir uzay oluşturur. Böyle bir ikili bir yol boyunca hareket ederse, iki lif kesişmeden hareket eder ve kenetlenme sayısı sabittir. Bu yüzden bütün lif ikilileri bir kez kenetlenmiştir.
3. $h$'nin sabit bir dönüşüme homotop olduğunu varsayalım. O zaman $h$, bir $D^4 \to \mathbb{C}P^1$ dönüşümüne genişler. Bu, $W \to \mathbb{C}P^1$ retraksiyonuyla birlikte bir $r \colon \mathbb{C}P^2 \to \mathbb{C}P^1$ retraksiyonu verir. $x$, $H^2(\mathbb{C}P^2)$'nin bir üreteci, $x'$ de bunun $\mathbb{C}P^1$'e kısıtlaması olsun. $H^2(\mathbb{C}P^2) \to H^2(\mathbb{C}P^1)$ kısıtlaması bir izomorfizmadır, çünkü $\mathbb{C}P^2$'nin $4$ boyutlu bir hücresi fazladır. Bu yüzden $x = r^*x'$ ve $x \smile x = r^*(x' \smile x') = 0$ olur, çünkü $H^4(\mathbb{C}P^1) = 0$'dır. Ama $x \smile x$, $H^4(\mathbb{C}P^2)$'yi üretir (@thm:cup-projective). Bu bir çelişkidir.
:::

::: solution exr:hndl-surgery-product
1. $D^{p+q+1}$ yuvarı, köşesi yuvarlanmış $D^{p+1} \times D^q$'dur (@ex:tubn-disc-product). Bu yüzden şu geçerlidir:
   $$ S^{p+q} = (S^p \times D^q) \cup (D^{p+1} \times S^{q-1}) , $$
   ve birinci parça $S^p$'nin standart tüpüdür. Cerrahi bu parçayı çıkarır ve $D^{p+1} \times S^{q-1}$'in ikinci bir kopyasını $S^p \times S^{q-1}$ boyunca özdeşlikle yapıştırır. $D^{p+1}$'in, $S^p$'nin özdeşliğiyle yapıştırılmış iki kopyası $S^{p+1}$'dir. Sonuç $S^{p+1} \times S^{q-1}$ olur.
2. $D^{p+1} \times D^q$ yuvarına, $S^p \times D^q$ boyunca özdeşlikle $D^{p+1} \times D^q$ kulbu yapıştırılır. Bu, $S^{p+1} \times D^q$'dur ve sınırı madde 1'deki manifolddur.
3. Şimdi $x \in S^p$ ve $y \in S^{q-1}$ için, yeni parçanın $(x, y)$ noktası eski parçadaki $(x, A(x)y)$ noktasına yapıştırılır. İki parçanın $D^{p+1}$ üzerine izdüşümleri $S^p \times S^{q-1}$ üzerinde aynıdır, bu yüzden $D^{p+1} \cup D^{p+1} = S^{p+1}$'e bir dönüşüm verirler. $A$'yı, her yarıçap üzerinde $A(x)$ alarak $S^p$'nin bir yakasına genişletin. O zaman iki parça, iki disk üzerindeki aşikârlaştırmalardır ve aralarındaki geçiş $(x, y) \mapsto (x, A(x)y)$ olur. Bu yüzden bu, lifi $S^{q-1}$ olan bir demettir. $S^{p+1}$ üzerinde yapıştırma fonksiyonu $A$ olan vektör demetinin küre demetidir.
:::

::: solution exr:hndl-unimodular
1. $Q$'nun $c$ satırı olsun. Ayrık yuvarlardaki $c$ aşikâr düğümle başlayın. $\operatorname{lk}(K_i, K_j)$'yi, öbür kenetlenme sayılarını değiştirmeden $\pm 1$ kadar değiştiririz. $K_i$ çevresinde, iki yönlendirmeden herhangi biriyle, küçük bir $\mu$ çemberi alın. Bu çember, $K_i$ ile bir kez kesişen ve başka hiçbir düğümle kesişmeyen küçük bir diski sınırlar. $K_j$'yi $\mu$'ye, kenedin geri kalanıyla kesişmeyen ve yönlendirmelere uyan ince bir bantla birleştirin. Yeni $K_j'$ düğümü, öbür düğümlerin tümleyeninde $K_j + \mu$'ye homologdur. Bu yüzden $\operatorname{lk}(K_i, K_j)$, $\operatorname{lk}(K_i, \mu) = \pm 1$ kadar değişir ve $k \neq i$ için $\operatorname{lk}(K_k, K_j)$ aynı kalır. Sonlu sayıda adımdan sonra bütün kenetlenme sayıları doğru olur. Son olarak $K_i$'ye $q_{ii}$ çatılamasını verin. @prop:hndl-isotopy içindeki madde 3 gereğince her tam sayı mümkündür.
2. @prop:hndl-linking-matrix içindeki madde 3 gereğince koşul $\det Q = \pm 1$'dir. İki satırla şunu elde ederiz:
   $$ Q = \begin{pmatrix} a & k \\ k & b \end{pmatrix} , \qquad ab = k^2 + 1 \ \text{ veya } \ ab = k^2 - 1 . $$
   Bu yüzden bir $k$ tam sayısı ile iki sayıdan birinin pozitif ya da negatif bir $a$ bölenini seçin ve $b$'yi bölüm olarak alın. $k = \pm 1$ için ikinci sayı $0$'dır. O zaman $a$, $b$'den biri $0$'dır ve öbürü herhangi bir tam sayıdır.
3. Matris $\begin{pmatrix} n_1 & 1 \\ 1 & n_2 \end{pmatrix}$'dir. Bir elemanı $1$'dir, bu yüzden normal biçimin ilk elemanı $1$ olur ve koçekirdek, mertebesi $|n_1n_2 - 1|$ olan devirli gruptur. $n_1 = 1$ ve $n_2 = m + 1$ çatılamaları, her $m \geq 1$ için $m$ mertebesini verir.
:::

::: solution exr:hndl-poincare-sphere
*Plan.* Çizgenin kolları, birbirine paralel üç çemberin çevresindeki tüplerin içindedir. Ortadaki düğüm üzerinde cerrahi, tüplerin dışında bir çemberle çarpımı korur. Bir kol üzerinde cerrahi, tüpü yeni bir dolu simide dönüştürür.

*Bir araç.* $F$, en az iki sınır çemberi olan kompakt, bağlantılı, yönlendirilmiş bir yüzey, $B$ de bu çemberlerden biri olsun. $F \times S^1$'e $B \times S^1$ boyunca, meridyeni her $x \times S^1$, $x \in B$, çemberiyle bir kez kesişecek şekilde bir dolu simit yapıştırın. O zaman sonuç, $\hat{F} = F \cup_B D^2$ olmak üzere, $x \times S^1$ çemberlerine uyan bir difeomorfizmayla $\hat{F} \times S^1$'dir. İspat için $B$ üzerindeki $\theta$ koordinatını, bir $m$ tam sayısı için meridyen izotopi farkıyla $s = m\theta$ olacak şekilde seçin. $B$'yi başka bir sınır çemberine $F$ içinde bir yayla birleştirin. $u \colon F \to S^1$, yay boyunca uzanan ince bir şeridi enine geçerken çemberin çevresinde bir kez dönen ve şeridin dışında sabit olan pürüzsüz bir dönüşüm olsun. Dönüşün uygun bir yönü için $u$'nun $B$ üzerindeki derecesi $1$'dir. $F \times S^1$'in, toplamsal yazılan $(x, s) \mapsto (x, s - m u(x))$ difeomorfizması meridyeni $B \times 0$'a izotop yapar. Artık dolu simit, ikinci çarpanı aynı olan $D^2 \times S^1$'dir.

*Ortadaki düğüm.* $K_0$, ortadaki köşenin düğümü olsun. $S^3$'te $K_0$'ın küçük bir tüpünün dışında kalan kısım bir $D^2 \times S^1$ dolu simididir. Bunun $x \times S^1$ çemberleri $K_0$'ın meridyenleridir ve bunların herhangi ikisinin kenetlenme sayısı, @ex:hndl-unknot-framings içindeki $\varphi_0$'ın paralel eğrileri gibi, $0$'dır. $K_0$'ın kenetteki üç komşusu böyle $x_i \times S^1$ çemberleridir. $i$ kolunun öbür düğümleri birincinin yakınındadır. Bu yüzden kolun tamamı, $E_1, E_2, E_3 \subset D^2$ ayrık diskler olmak üzere, $U_i = E_i \times S^1$ içindedir.

$K_0$ üzerinde cerrahi, meridyeni $K_0$'ın $2$ çatılamalı bir paralel eğrisi olan bir dolu simit yapıştırır. Bu meridyen $x \times S^1$ çemberiyle bir kez kesişir. $F = D^2 \setminus \bigcup \operatorname{int} E_i$ ile araç gereğince sonuç $P \times S^1$'dir; burada $P$, üç açık diski çıkarılmış bir küredir. Bu yüzden $M = (P \times S^1) \cup T_1 \cup T_2 \cup T_3$ olur; burada $T_i$, $U_i$'den $i$ kolu üzerinde cerrahiyle elde edilir.

1. *$T_i$ bir dolu simittir.* Kol $J_1, \dots, J_k$'den oluşsun; burada $J_1$, $U = U_i$'nin özüdür. $J_1$'in bir tüpünün dışında $U$ dolu simidi $S^1 \times S^1 \times [0, 1]$'dir. Birinci çarpan $J_1$'in $m_1$ meridyenidir. $k = 1$ için bu yalnızca bir yakadır ve $T_i$, cerrahinin dolu simidiyle bir yakadan oluşur.

   $k \geq 2$ olsun. $J_2$ düğümü $J_1$'in bir meridyenidir, yani birinci çarpanın çemberlerinden biridir. $U'$, bunun $J_2, \dots, J_k$'yi içeren bir tüpü olsun. $S^1 \times S^1 \times [0, 1]$ içinde $U'$'nün dışında kalan kısım, üç açık diski çıkarılmış bir küre ile $m_1$ çemberinin çarpımıdır. $J_1$ üzerinde cerrahinin dolu simidinin, $J_1$ boyunca bir kez dolanan bir meridyeni vardır. Bu yüzden bu meridyen $m_1$ ile bir kez kesişir. Araç gereğince sonuç, bir dairesel halka ile çemberin çarpımıdır, bu da $\partial U'$'nün bir yakasıdır. Bu yüzden $U$ içinde $J_1, \dots, J_k$ üzerinde cerrahi, $U'$ içinde $J_2, \dots, J_k$ üzerinde cerrahiyle aynı sonucu verir. $k$ üzerinde tümevarımla bu bir dolu simittir.

   *$t$'nin sınıfı.* $m_j$, $J_j$'nin meridyeni olsun ve $m_0 = t$, $K_0$'ın meridyeni olsun. $J_1, \dots, J_k$ düğümleri çıkarılmış $U$'nun homolojisi, $K_0, J_1, \dots, J_k$ kenedinin $S^3$'teki tümleyeninin homolojisidir. Tabanı $m_0, \dots, m_k$ olan serbest bir gruptur ve bir eğrinin katsayıları, eğrinin bu düğümlerle kenetlenme sayılarıdır. $J_j$ üzerinde cerrahi, $J_j$'nin $2$ çatılamalı paralel eğrisini sıfırlar. Bu yüzden $H_1(T_i)$'nin bağıntıları şunlardır:
   $$ m_{j-1} + 2m_j + m_{j+1} = 0 , \qquad 1 \leq j \leq k , \quad m_{k+1} = 0 . $$
   Sonuncudan yukarı doğru $m_{k-1} = -2m_k$, $m_{k-2} = 3m_k$ ve genel olarak $m_{k-i} = (-1)^i (i + 1) m_k$ elde ederiz. Bu yüzden $m_k$, $H_1(T_i) \cong \mathbb{Z}$'yi üretir ve $t = \pm (k + 1) m_k$ olur. $k = 1, 2, 4$ olan kollar $\pm 2$, $\pm 3$ ve $\pm 5$ verir.

2. $\gamma$, $P$ içinde $T_1$'in sınır çemberinden $T_2$'ninkine giden bir yay, $R = \gamma \times [-\delta, \delta]$ de $P$ içinde bunun çevresinde bir şerit olsun. Çemberi iki aralığa bölün: $S^1 = J \cup J'$. Şunu alalım:
   $$ H_1 = T_1 \cup T_2 \cup (R \times J) . $$
   Son parça, iki dolu simidi birleştiren bir $\gamma \times ([-\delta, \delta] \times J)$ 1-kulbudur. Bu yüzden $H_1$, cinsi $2$ olan bir kulplu cisimdir (@ex:hndl-ball-pair ve @ex:hndl-solid).

   Geriye kalan $H_2 = \bigl( (P \setminus R) \times S^1 \bigr) \cup T_3 \cup (R \times J')$'dür. $P$'yi $\gamma$ boyunca kesersek üçüncü sınır çemberinin çevresinde bir dairesel halka kalır. Bu yüzden ilk iki parça, bir yakayla birlikte $T_3$'ü, yani bir dolu simidi oluşturur. $R \times J' = [-\delta, \delta] \times (\gamma \times J')$ parçası buna $\pm \delta$ iki ucu boyunca yapıştırılmıştır. Bu bir 1-kulptur ve $H_2$ de cinsi $2$ olan bir kulplu cisimdir. Kenarlar yuvarlandıktan sonra $H_1$ ve $H_2$ bir ayrışım oluşturur.

3. $c_1, c_2, c_3$, $P$'nin bir taban noktasına bağlanmış ve $c_1c_2c_3 = 1$ olacak şekilde yönlendirilmiş sınır çemberleri olsun. O zaman $\pi_1(P \times S^1)$, $c_1$, $c_2$, $c_3$ ve $t$ ile üretilir; burada $t$ öbürleriyle değişmelidir. $T_i$ dolu simidi bir bağıntı ekler: meridyeni olan $c_i^{\alpha_i} t^{\beta_i}$. $\alpha_i$ sayısı, işaret farkıyla, meridyenin simit üzerinde $t$ ile kesişim sayısıdır. Bu, $t$'nin $T_i$ boyunca kaç kez dolandığıdır, bu yüzden $\alpha_i = \pm 2, \pm 3, \pm 5$ olur. Ayrıca $t = 1$ alırsak $\pi_1(M)$'nin şu bölümünü elde ederiz:
   $$ \langle c_1, c_2, c_3 \mid c_1c_2c_3 = c_1^2 = c_2^3 = c_3^5 = 1 \rangle . $$
   $A_5$ içinde $c_1 = (1\,2)(3\,4)$ ve $c_2 = (2\,3\,5)$ alın ve çarpımları soldan sağa okuyun. O zaman $c_1c_2 = (1\,3\,4\,5\,2)$'nin mertebesi $5$'tir ve $c_3 = (c_1c_2)^{-1}$ bütün bağıntıları sağlar. Bunların ürettiği alt grubun mertebesi $2$, $3$ ve $5$ ile bölünür, bu yüzden $30$ ya da $60$'tır. Mertebesi $30$ olan bir alt grup normal olurdu, oysa $A_5$ basittir. Bu yüzden $A_5$'i üretirler.

   Dolayısıyla $\pi_1(M)$ aşikâr değildir ve $M$, $S^3$'e homotopi denk değildir. @ex:hndl-e8 gereğince $S^3$'ün homolojisine sahiptir. $\pi_1(M)$'nin tam olarak $120$ elemanı olduğu [@gompfstipsicz1999] kaynağında gösterilmiştir.
:::

::: solution exr:hndl-random-links
1. `examples/G9/handles/links.go` içindeki `RandomLinks` fonksiyonu matrisleri oluşturur ve `Smith`'i kullanır. Normal biçimde sıfırdan farklı dört eleman varsa grup sonludur, bunların hepsi $1$ ise grup aşikârdır. Test, dört elemanın çarpımını, farklı bir yöntem kullanan `Determinant`'ın mutlak değeriyle $100$ matris için karşılaştırır. Sonuçlar aynıdır.
2. Tablo, $2026$ tohumuyla ve her $s$ için $100$ matrisle yapılan bir çalıştırmayı gösterir.

   | $s$ | sonlu | aşikâr |
   | --- | --- | --- |
   | $1$ | $69$ | $25$ |
   | $3$ | $97$ | $4$ |
   | $100$ | $100$ | $0$ |

   $s = 1$ için $3^{10} = 59\,049$ matris vardır. `AllLinks` fonksiyonu bunların hepsini dolaşır. $44\,868$ sonlu grup ve $16\,700$ aşikâr grup bulur, bu yüzden kesin oranlar $0.760$ ve $0.283$'tür. $69$ ve $25$ sayıları iki standart sapma içindedir; standart sapmalar yaklaşık $4.3$ ve $4.5$'tir.

   Büyük bir $s$ için determinant $s^4$ büyüklüğünde bir tam sayıdır ve $0$, $1$ ya da $-1$ gibi belirli bir değeri yalnızca seyrek olarak alır. Bu yüzden neredeyse bütün grupların sonlu olmasını ve neredeyse hiçbirinin aşikâr olmamasını bekleriz.
:::

::: solution exr:hndl-lean-matrices
Birinci olgu ters matrisi kullanır; determinant tersinir eleman olduğu için bu matrisin elemanları tam sayıdır. İkincisi için `step` şunu söyler: her uzayın boyutu, kendi dönüşümünün görüntüsünün boyutu, artı homolojinin boyutu, artı ondan önceki dönüşümün görüntüsünün boyutudur. Alterne toplamda görüntüler birbirini götürür.

```lean
import Mathlib.LinearAlgebra.Dimension.RankNullity
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Field.Rat
import Mathlib.Tactic.Ring

open Module

example {n : ℕ} (A : Matrix (Fin n) (Fin n) ℤ) (h : A.det = 1 ∨ A.det = -1)
    (v : Fin n → ℤ) : ∃ w, A.mulVec w = v := by
  have hu : IsUnit A.det := Int.isUnit_iff.mpr h
  exact ⟨A⁻¹.mulVec v, by
    rw [Matrix.mulVec_mulVec, Matrix.mul_nonsing_inv _ hu, Matrix.one_mulVec]⟩

/-- The dimension of the homology at `B` for `A → B → C`. -/
noncomputable def homologyDim {A B C : Type} [AddCommGroup A] [Module ℚ A]
    [AddCommGroup B] [Module ℚ B] [AddCommGroup C] [Module ℚ C]
    (f : A →ₗ[ℚ] B) (g : B →ₗ[ℚ] C) : ℕ :=
  finrank ℚ (LinearMap.ker g ⧸ (LinearMap.range f).submoduleOf (LinearMap.ker g))

example (C : ℕ → Type) [∀ k, AddCommGroup (C k)] [∀ k, Module ℚ (C k)]
    [∀ k, FiniteDimensional ℚ (C k)] (d : ∀ k, C (k + 1) →ₗ[ℚ] C k)
    (hd : ∀ k, d k ∘ₗ d (k + 1) = 0) (n : ℕ) (h0 : d 0 = 0) (hn : d (n + 1) = 0) :
    ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) := by
  have step : ∀ k, (finrank ℚ (C (k + 1)) : ℤ) = finrank ℚ (LinearMap.range (d k)) +
      homologyDim (d (k + 1)) (d k) + finrank ℚ (LinearMap.range (d (k + 1))) := by
    intro k
    have hle : LinearMap.range (d (k + 1)) ≤ LinearMap.ker (d k) :=
      LinearMap.range_le_ker_iff.mpr (hd k)
    have h1 := LinearMap.finrank_range_add_finrank_ker (d k)
    have h2 := Submodule.finrank_quotient_add_finrank
      ((LinearMap.range (d (k + 1))).submoduleOf (LinearMap.ker (d k)))
    have h3 := (Submodule.submoduleOfEquivOfLe hle).finrank_eq
    unfold homologyDim
    omega
  have sums : ∀ m, ∑ k ∈ Finset.range (m + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (m + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) +
      (-1) ^ m * finrank ℚ (LinearMap.range (d (m + 1))) := by
    intro m
    induction m with
    | zero => simp [step 0, h0]
    | succ m ih =>
      rw [Finset.sum_range_succ, ih, Finset.sum_range_succ _ (m + 1), step (m + 1), pow_succ]
      ring
  rw [sums n, hn]
  simp
```
:::
