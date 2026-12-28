---
title: "Çokgenlerden yüzeyler"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/05-cw-surfaces.md
source_hash: "971d97f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simit, projektif düzlem ve Klein şişesi, kenarları yapıştırılmış çokgenlerdir. Bölüm 3 gruplarını kelimelerinden buldu. Bu kısım, her kelimenin sonlu bir hücre yapısı olan kapalı bir yüzey verdiğini gösterir. Kelimelerin uç uca eklenmesine dönüşen bağlantılı toplamı tanıtır ve yüzeyler arasındaki iki bağıntıyı ispatlar.

## Kapalı yüzeyler

Bir topolojik manifold (@def:ury-manifold) Hausdorff ve ikinci sayılabilirdir ve her noktasının, $\mathbb{R}^n$'nin bir açık kümesine homeomorf bir komşuluğu vardır. Kompakt bir topolojik manifolda **kapalı manifold** (closed manifold) denir. *Kapalı yüzey*, $2$ boyutlu, bağlantılı bir kapalı manifolddur. $S^n$ küreleri ve simit kapalı manifoldlardır. $\mathbb{R}^2$ düzlemi bir yüzeydir, ama kompakt değildir. $D^2$ kapalı diski kompakttır, ama bir manifold değildir. $S^1$'in bir $x$ noktasının $D^2$ içinde, $\mathbb{R}^2$'nin bir açık kümesine homeomorf hiçbir komşuluğu yoktur. Bunun nedeni şudur: $x$'in $D^2$ içindeki küçük bir komşuluğu, $x$'i çıkardığımızda büzülebilir kalır, $\mathbb{R}^2$'deki merkezi çıkarılmış bir diskin ise grubu $\mathbb{Z}$'dir.

Gerçek projektif uzay $\mathbb{R}P^n$ bir kapalı manifolddur. @sec:cw-complexes gereğince kompakt ve Hausdorff'tur. $[x]$'in yakınındaki bir harita, $S^n$'de $x$'in çevresindeki küçük bir açık kalotun görüntüsüdür; bölüm dönüşümü bu kalotu homeomorfizmayla bir açık küme üzerine gönderir. Her kalot bir açık yuvara homeomorftur ve sonlu sayıda kalot $S^n$'yi örter, bu yüzden $\mathbb{R}P^n$ ikinci sayılabilirdir.

## Çokgenlerin kelimeleri

$k \ge 2$ kenarlı bir *çokgen*, sınır çemberi üzerinde $k$ işaretli noktası olan $D^2$ kapalı diskidir. Bunlar onun köşeleridir ve çemberi $k$ yaya, yani kenarlarına böler. $k \ge 3$ için radyal izdüşüm onu düzlemin dışbükey bir çokgeni yapar, $k = 2$ için ise iki kenarlı bir disktir. Bir kelime, @sec:svk-surfaces kısmındaki gibi, kenarları okuma sırasıyla, işaretli bir köşeden başlayarak saat yönünün tersine etiketler.

::: definition def:cw-polygon-word (Çokgen kelimesi)
$k \ge 2$ ve $\varepsilon_i = \pm 1$ olmak üzere, her harfin tam olarak iki kez geçtiği bir $w = x_1^{\varepsilon_1} \cdots x_k^{\varepsilon_k}$ kelimesine **çokgen kelimesi** (word of a polygon) denir. Daha genel olarak bir *kelime ailesi*, her birinin uzunluğu en az $2$ olan ve her harfin toplamda tam olarak iki kez geçtiği böyle kelimelerin sonlu bir listesidir. $w$'nin $X_w$ *yüzeyi*, kenarları $w$ ile etiketlenmiş ve her harfin kenarları okları örtüşecek biçimde yapıştırılmış $k$ kenarlı çokgendir. Bir aile için her kelimeye bir çokgen alın ve aynı biçimde yapıştırın.
:::

::: lean def:cw-polygon-word
:::

İki kenarı, açıya göre doğrusal olan dönüşümle yapıştırıyoruz. Aynı harfi taşıyan bir kenar çiftinin iki olası türü vardır. Harf $x \ldots x$ biçiminde, aynı üsle iki kez geçiyorsa çift *bükülmüştür*, $x \ldots x^{-1}$ biçiminde geçiyorsa *bükülmemiştir*. Bütün çiftleri bükülmemiş olan bir kelime *yönlendirilebilirdir*. Simidin $a b a^{-1} b^{-1}$ karesinde iki çift de bükülmemiştir. $a b a b^{-1}$ karesinde $a$ çifti bükülmüştür, $a b a b$'de ise iki çift de bükülmüştür.

Üç aşikâr durumda iki kelime aynı yüzeyi verir. $w$'nin devirli bir kaydırması yalnızca işaretli köşeyi değiştirir. $w^{-1}$ ters kelimesi, saat yönünde okunan aynı çokgendir, dolayısıyla ters çevrilmiş çokgendir. Harflerin adlarını değiştirmek ya da bir harf için $x$ ile $x^{-1}$'in yerlerini değiştirmek yalnızca etiketleri değiştirir.

Yapıştırma, çokgenlerin köşelerini sınıflara ayırır. Her harf, kenarlarının iki başlangıcını ve iki bitişini yapıştırır. $V$ sınıfların sayısı, $E$ harflerin sayısı ve $F$ kelimelerin sayısı olsun. $\chi(w) = V - E + F$ sayısı ailenin *Euler karakteristiğidir*. Simidin $a b a^{-1} b^{-1}$ karesinin tek bir köşe sınıfı vardır, bu yüzden $\chi = 1 - 2 + 1 = 0$ olur. $\mathbb{R}P^2$'nin $a a$ diski için $\chi = 1 - 1 + 1 = 1$'dir. $\mathbb{R}P^2$'nin $a b a b$ karesinin iki sınıfı vardır (@sec:svk-surfaces), bu yüzden yine $\chi = 2 - 2 + 1 = 1$ olur.

::: proposition prop:cw-word-surface (Bir kelimenin yüzeyi) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
$W$ bir kelime ailesi olsun. O zaman $X_W$ kompakt bir Hausdorff uzayıdır ve $V$ tane $0$-hücresi, $E$ tane $1$-hücresi ve $F$ tane $2$-hücresi olan sonlu bir CW kompleksidir. $X_W$'nin her noktasının, bir açık diske homeomorf bir açık komşuluğu vardır. Demek ki $X_W$, $2$ boyutlu bir kapalı manifolddur ve $W$'nin tek bir kelimesi varsa kapalı bir yüzeydir.
:::

::: proof
Bir $Y$ CW kompleksi kurun. $0$-hücreleri köşe sınıfları, $1$-hücreleri harflerdir. $x$ $1$-hücresi, $x$ kenarlarının başlangıçlarının sınıfından bitişlerinin sınıfına gider. Her kelime için, kelimenin kenarlarından sırayla geçen ilmek boyunca bir $2$-hücre yapıştırın. Her çokgen için bir tane olan $2$-hücrelerin karakteristik dönüşümleri, çokgenlerin ayrık birleşiminden $Y$ üzerine bir dönüşüm oluşturur. Bu dönüşüm süreklidir ve tam olarak, kenarların yapıştırılmasının yapıştırdığı noktaları yapıştırır. Ayrık birleşim kompakttır ve @prop:cw-finite-hausdorff gereğince $Y$ Hausdorff'tur. Demek ki, @lem:cw-recognize lemmasının ispatındaki gibi, $X_W \cong Y$ olur.

Şimdi haritaları buluyoruz. Bir çokgenin içindeki bir nokta, bir açık disk olan ve @lem:cw-attach gereğince $X_W$ içinde açık olan bir açık $2$-hücrenin içindedir. Bir kenarın içindeki bir nokta, çokgenlerin tam olarak iki kenarındadır. Onun çevresindeki, her çokgende bir tane olan iki küçük kapalı yarım disk, çapları boyunca yapışarak bir kapalı disk oluşturur. İki açık yarım disk ile açık çapın birleşimi bir açık disktir ve çokgenlerdeki ters görüntüsü açıktır.

Bir köşe sınıfında, çokgenlerin sınıftaki köşelerine bakın. Her köşe iki kenar ucu üzerindedir ve her kenar ucu, aynı sınıfın bir köşesindeki tek bir başka kenar ucuna yapıştırılır. Demek ki köşeler, her köşenin iki komşusu olduğu bir çizge oluşturur ve sınıf bu çizgede bağlantılıdır. Böylece $c_1, \ldots, c_m$ köşeleri tek bir döngü oluşturur ve $c_{m+1} = c_1$ olmak üzere, $c_j$'den bir yanda ayrılan kenar $c_{j+1}$'e varan kenara yapıştırılır. Çokgenin $c_j$'deki, $\varepsilon$ uzunluğunda iki kenar parçası ve bir yayla sınırlanan küçük bir $S_j$ dilimini alın. $S_j$'yi, açıya ve yarıçapa göre doğrusal olarak, $\varepsilon$ yarıçaplı düzlem diskinin $2 \pi (j-1)/m$ ve $2 \pi j/m$ açıları arasındaki $2 \pi / m$ açılı dilimi üzerine gönderin. Bu dönüşümler yapıştırılan parçalar üzerinde uyuşur, bu yüzden yapıştırılmış dilimlerden kapalı disk üzerine sürekli ve birebir örten bir dönüşüm verirler. Bu bir homeomorfizmadır (@thm:tcpt-homeomorphism) ve yapıştırılmış dilimlerin iç kısmı köşenin bir açık komşuluğudur.

$X_W$ kompakttır, bu yüzden bu komşulukların sonlu sayıda olanı onu örter. Her biri ikinci sayılabilirdir, bu yüzden sonlu birleşimleri ikinci sayılabilirdir ve $X_W$ bir manifolddur. $W$ tek bir kelime ise $X_W$ bir diskin görüntüsüdür, bu yüzden bağlantılıdır.
:::

İspat, çokgen köşelerinin bir köşede nasıl buluştuğunu gösterir. Simidin karesinde dört köşenin hepsi tek köşede buluşur ve dört dik açıyla onun çevresindeki $2 \pi$ açısını doldurur. $a a^{-1}$ diskinde, her birinin bir köşesi olan iki sınıf vardır. Bunların her birinde köşedeki iki kenar yapıştırılır ve köşe kapanarak bir koni olur; bu da bir disktir. Demek ki $X_{a a^{-1}}$, $\chi = 2 - 1 + 1 = 2$ olan kapalı bir yüzeydir. Bu, küredir: diski, iki köşesini birleştiren çap boyunca katlayın ve bir kese gibi kapatın. @exr:cw-sphere-word bir formül ister.

Bölüm 3'ün standart yüzeylerinin artık kelimeleri vardır; sonraki kısımdaki @fig:cw-surface-list bunları çizer.

1. $S^2$ küresi $X_{a a^{-1}}$'dir, $\chi = 2$'dir.
2. $T^2$ simidi $X_{a b a^{-1} b^{-1}}$'dir, $\chi = 0$'dır.
3. Cinsi $g \ge 1$ olan $M_g$ yüzeyi, $w = a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ için $X_w$'dir; $V = 1$, $E = 2g$ ve $\chi = 2 - 2g$'dir. Yönlendirilebilirdir.
4. $h \ge 1$ için $N_h$ yüzeyi, $w = a_1 a_1 \cdots a_h a_h$ için $X_w$'dir; $V = 1$, $E = h$ ve $\chi = 2 - h$'dir. Yönlendirilebilir değildir. $N_1$ yüzeyi $\mathbb{R}P^2$'dir.
5. $K$ **Klein şişesi** (Klein bottle), $a b a b^{-1}$ karesinin yüzeyidir; $V = 1$, $E = 2$ ve $\chi = 0$'dır. Yönlendirilebilir değildir.

## Kesme ve yapıştırma

Çokgenini bir köşegen boyunca kesip parçaları başka bir kenar çifti boyunca yapıştırdığımızda bir kelimenin yüzeyi değişmez. Bu iki işlem, sınıflandırmanın araçlarıdır.

::: lemma lem:cw-cut-paste (Kesme ve yapıştırma) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
$W$ bir kelime ailesi olsun ve $A$, $B$, $X$, $Y$ alt kelimeleri göstersin.

1. Yapıştırma: $W$, bir $u$ harfi için $u X$ ve $u^{-1} Y$ kelimelerinin ikisini de içeriyorsa, bunların yerine tek $X Y$ kelimesini koymak $X_{W'} \cong X_W$ olan bir $W'$ ailesi verir.
2. Kesme: $W$, $A$ ve $B$ boş olmamak üzere bir $A B$ kelimesi içeriyorsa, yeni bir $c$ harfi için bunun yerine $A c^{-1}$ ve $c B$ kelimelerini koymak $X_{W'} \cong X_W$ olan bir $W'$ ailesi verir.
3. $W$'nin her kelimesinin yerine bir devirli kaydırması ya da tersi konabilir ve harflerin adı değiştirilebilir ya da tersi alınabilir.
:::

::: proof
Madde 3 yukarıda gösterildi. Madde 1 için $u X$ çokgenini, $u$ bir $p$ köşesinden bir $q$ köşesine gidecek biçimde okuyun; böylece $X$, $q$'dan $p$'ye geri gider. $u^{-1} Y$ çokgeninde de $u$'nun oku $p$'den $q$'ya gider. Demek ki bu kenar $q$'dan $p$'ye okunur ve $Y$, $p$'den $q$'ya geri gider. İki çokgeni $u$ kenarları boyunca yapıştırın. İki disk bir yayda kesişir, bu yüzden birleşimleri bir disktir; bu, sınırı $q$'dan $p$'ye $X$'i, sonra $p$'den $q$'ya $Y$'yi okuyan bir çokgendir. $X_W$ ve $X_{W'}$'nün ikisi de artık çokgenlerin aynı ayrık birleşiminin, aynı yapıştırmaya göre bölüm uzaylarıdır. Ardışık iki bölüm dönüşümü bir bölüm dönüşümü verir, bu yüzden iki uzay homeomorftur.

Madde 2, geriye doğru okunan madde 1'dir. $A$, çokgenin $u$ köşesinden $v$ köşesine gitsin. Çokgeni, diskin içinde $u$'dan $v$'ye giden bir $c$ yayı boyunca kesin. $A$'nın yanındaki parçanın sınırı, $A$ ve ardından geriye doğru $c$'dir, yani $A c^{-1}$'dir. Öteki parçanın sınırı $c B$'dir. Bunları $c$ boyunca yapıştırmak, madde 1 gereğince, devirli bir kaydırma farkıyla yine $A B$'yi verir.
:::

Madde 1'de $u$ harfi her üsle bir kez geçmelidir. İki kelime de $u$'yu aynı üsle içeriyorsa, önce madde 3 gereğince birinin yerine tersini koyun. Her adım $\chi$'yi korur: yapıştırma bir harfi ve bir kelimeyi kaldırır ve köşe sınıflarını korur, kesme ise her ikisinden birer tane ekler.

Lemmanın ilk kullanımı bükülmüş bir çifti bir araya getirir.

::: lemma lem:cw-twisted (Bükülmüş bir çifti bir araya getirmek) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Bir $x$ harfi ve $A$ ve $B$ alt kelimeleri için, yeni bir $y$ harfiyle şu geçerlidir:
$$ X_{x A x B} \cong X_{y y A B^{-1}} . $$
:::

::: proof
$x A x B$ çokgenini, dört parçasının uçlarındaki $p_0, p_1, p_2, p_3$ köşeleriyle, birinci $x$ $p_0$'dan $p_1$'e, ikincisi $p_2$'den $p_3$'e gidecek biçimde okuyun. $p_1$'den $p_3$'e giden bir $y$ yayı boyunca kesin. @lem:cw-cut-paste lemmasının 2. maddesi gereğince parçalar, devirli bir kaydırmadan sonra, $A x y^{-1}$ ve $y B x$'tir. İkisi de $x$'i $+1$ üssüyle içerir. İkincinin yerine tersini, $x^{-1} B^{-1} y^{-1}$'i koyun. Şimdi $x$ boyunca yapıştırın: $x \, y^{-1} A$ ve $x^{-1} \, B^{-1} y^{-1}$ kelimeleri $y^{-1} A B^{-1} y^{-1}$ verir. Devirli bir kaydırma $y^{-1} y^{-1} A B^{-1}$ verir ve $y^{-1}$'i $y$ diye adlandırmak iddiayı verir.
:::

@fig:cw-normal-form hamleyi bir altıgen üzerinde gösterir. Örneğin $a b a b^{-1}$ Klein şişesinin, $A = b$ ve $B = b^{-1}$ ile bükülmüş $a$ çifti vardır. Lemma $K \cong X_{y y b b}$ verir, bu yüzden Bölüm 3'ün bildirdiği gibi $K \cong N_2$ olur.

::: figure fig:cw-normal-form {fig=g5-cw-normal-form width=0.95}
@lem:cw-twisted lemmasındaki hamle, $A = a b$ ve $B = b a$ ile $x a b x b a$ altıgeni üzerinde. (a) $y$ yayı boyunca kesim. (b) $a b x y^{-1}$ ve $y b a x$ parçaları; ikinci parça ters çevrilmiştir, böylece bir çokgen $x$'i ileri, öteki geri okur. (c) $x$ boyunca yapıştırılmış parçalar: $y y a b a^{-1} b^{-1}$ altıgeni.
:::

## Bağlantılı toplam

::: definition def:cw-connected-sum (Bağlantılı toplam) {lean="none: Mathlib has no connected sum of surfaces"}
$S_1$ ve $S_2$ kapalı yüzeyler olsun. Bir haritanın tanım kümesi içinde bulunan ve onda bir kapalı disk olan bir $D_i \subseteq S_i$ kapalı diski seçin. $S_1 \# S_2$ **bağlantılı toplam**ı (connected sum), $D_1$ ve $D_2$'nin sınır çemberleri bir homeomorfizmayla yapıştırılmış olarak, $S_1 \setminus \operatorname{int} D_1$ ile $S_2 \setminus \operatorname{int} D_2$'nin birleşimidir.
:::

$S_1 \# S_2$'nin, homeomorfizma farkıyla, disklerin ya da homeomorfizmanın seçimine bağlı olmadığını ispatsız ifade ediyoruz [@massey1991, Bölüm 1]. İspat, bağlantılı bir yüzeydeki iki diskin bir homeomorfizmayla birbiri üzerine taşınabildiği olgusuna ihtiyaç duyar. İşlem değişmeli ve birleşmelidir ve $S \# S^2 \cong S$ olur. Gerçekten, bir açık diski çıkarılmış $S^2$, bir $D$ kapalı diskidir ve $h \colon \partial D \to \partial D_1$ yapıştırma homeomorfizması, kutupsal koordinatlarla, $D$'den $D_1$ üzerine $t x \mapsto t h(x)$ homeomorfizmasına genişler.

::: proposition prop:cw-sum-words (İki kelimenin bağlantılı toplamı) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
$w_1$ ve $w_2$, ortak harfi olmayan çokgen kelimeleri olsun. O zaman $X_{w_1} \# X_{w_2} \cong X_{w_1 w_2}$ olur.
:::

::: proof
$u$, $w_1$'in $P_1$ çokgeninin ilk köşesi olsun. $u$ köşesindeki küçük dilimin içine, $u$'da başlayıp biten bir $x$ ilmeği, yani bir gözyaşı damlası çizin. Bu, $P_1$'in sınırıyla yalnızca $u$'da kesişen bir $D_1$ kapalı diskini sınırlar. $X_{w_1}$ içinde $D_1$ diski, $u$'nun köşe sınıfının @prop:cw-word-surface önermesinden gelen haritasının içindedir, bu yüzden onu @def:cw-connected-sum tanımında kullanabiliriz. $D_1$'i $P_1$'den kesip çıkarmak, bir kenarı fazla olan bir çokgen bırakır; bu kenar, sonda okunan $x$ ilmeğidir. Demek ki $X_{w_1} \setminus \operatorname{int} D_1$, $x$ dışındaki bütün kenarları yapıştırılmış $w_1 x$ çokgenidir. Aynı biçimde $X_{w_2} \setminus \operatorname{int} D_2$, $x^{-1}$ kenarı serbest olan $x^{-1} w_2$ çokgenidir; burada gözyaşı damlası öteki yönde okunur. Bağlantılı toplam iki serbest kenarı yapıştırır; bu, @lem:cw-cut-paste lemmasının 1. maddesindeki yapıştırmanın $w_1 x$ ve $x^{-1} w_2$'ye uygulanmasıdır. Bu, $w_1 w_2$'yi verir.
:::

@fig:cw-connected-sum önermeyi iki simide uygular. Sekizgen $M_2$'nin kelimesidir, bu yüzden $T^2 \# T^2 \cong M_2$ olur. Tümevarımla $M_g$, $g$ simidin bağlantılı toplamıdır ve $N_h$, $\mathbb{R}P^2$'nin $h$ kopyasının bağlantılı toplamıdır. Bir diski çıkarılmış projektif düzleme *çapraz başlık* denir, dolayısıyla $N_h$, $h$ çapraz başlıklı küredir.

::: figure fig:cw-connected-sum {fig=g5-cw-connected-sum width=0.95}
İki simidin bağlantılı toplamı. (a) Her birinin bir köşesinde gözyaşı damlası biçiminde bir $x$ ilmeği olan $a b a^{-1} b^{-1}$ ve $c d c^{-1} d^{-1}$ kareleri. (b) İlmeklerin içindeki diskler kesilip çıkarıldıktan ve ilmekler yapıştırıldıktan sonra $a b a^{-1} b^{-1} c d c^{-1} d^{-1}$ sekizgeni. (c) İki kulplu $M_2$ yüzeyi.
:::

## İki bağıntı

::: proposition prop:cw-klein-rp2 (İki projektif düzlemden Klein şişesi) {lean="none: the statement uses the connected sum, which Mathlib does not have"}
Klein şişesi iki projektif düzlemin bağlantılı toplamıdır: $K \cong \mathbb{R}P^2 \# \mathbb{R}P^2$.
:::

::: proof
Önce, bir açık diski çıkarılmış $\mathbb{R}P^2$'nin, @ex:htpy-mobius örneğindeki, $(0, s)$ noktası $(1, -s)$'ye yapıştırılmış $[0, 1] \times [-1, 1]$ modelinde bir Möbius şeridi olduğunu gösteriyoruz. $\mathbb{R}P^2 = S^2 / \{ \pm 1 \}$ kullanın. $S^2$'nin, üçüncü $z$ koordinatı için $|z| > \frac12$ olan iki kalotunun yerlerini $x \mapsto -x$ değiştirir, bu yüzden bunlar $\mathbb{R}P^2$'de bir açık disk verir. Bir kapalı kalotun görüntüsü olan kapanışı, bir haritada bir kapalı disktir. Geri kalanı $|z| \le \frac12$ kuşağının görüntüsüdür. $\theta$, $z$ ekseninin çevresindeki açı olmak üzere $(\theta, z)$ koordinatlarında $-1$ dönüşümü $(\theta, z)$'yi $(\theta + \pi, -z)$'ye gönderir. Demek ki kuşaktaki her yörüngenin $0 \le \theta \le \pi$ olan bir noktası vardır ve yalnızca $\theta = 0$ ve $\theta = \pi$ olan noktalar $(0, z) \sim (\pi, -z)$ ile yapıştırılır. $0 \le \theta \le \pi$ yarım kuşağından model üzerine giden $(\theta, z) \mapsto (\theta / \pi, 2 z)$ dönüşümü aynı çiftleri yapıştırır. Demek ki @thm:tcpt-homeomorphism gereğince, @lem:cw-recognize lemmasının ispatındaki gibi, kuşağın $\mathbb{R}P^2$'deki görüntüsü ve Möbius şeridi, kompakt yarım kuşağın aynı bölüm uzayına homeomorftur.

Şimdi $K$'nin $a b a b^{-1}$ karesini, @fig:cw-klein-cut içindeki gibi, $x = \frac14$ ve $x = \frac34$ düşey doğruları boyunca kesin. $b$ kenarları $(0, y)$'yi $(1, y)$'ye, $a$ kenarları $(x, 0)$'ı $(1 - x, 1)$'e yapıştırır. Ortadaki $\frac14 \le x \le \frac34$ şeridinde yalnızca, $[\frac14, \frac34]$ aralığını ters çeviren $(x, 0) \sim (1 - x, 1)$ yapıştırması vardır. Demek ki bu bir Möbius şerididir. Dıştaki iki şerit $b$ boyunca yapıştırılarak tek bir şerit olur; koordinatı $x \le \frac14$ için $t = x$ ve $x \ge \frac34$ için $t = x - 1$'dir. O zaman $t$, $[-\frac14, \frac14]$ üzerinde değişir ve $a$ boyunca yapıştırma $(t, 0) \sim (-t, 1)$ olur. Demek ki bu da bir Möbius şerididir. Böylece $K$, sınır çemberleri boyunca bir homeomorfizmayla yapıştırılmış iki Möbius şerididir. İlk kısım gereğince bu, $\mathbb{R}P^2$'nin iki kopyasının bağlantılı toplamıdır.
:::

::: figure fig:cw-klein-cut {fig=g5-cw-klein-cut width=0.9}
İki Möbius şeridi olarak Klein şişesi. (a) $x = \frac14$ ve $x = \frac34$ doğrularıyla $a b a b^{-1}$ karesi. (b) Uçları yarım dönüşle yapıştırılmış orta şerit. (c) $b$ boyunca tek bir şeritte birleştirilmiş iki dış şerit; bu şeridin uçları yarım dönüşle yapıştırılmıştır.
:::

@fig:cw-klein-cut kesimi gösterir. Önerme kelimelerden de elde edilir: @prop:cw-sum-words gereğince $\mathbb{R}P^2 \# \mathbb{R}P^2 \cong X_{a a b b}$ ve @lem:cw-twisted gereğince $X_{a a b b} \cong K$ olur. @exr:cw-klein-diagonal, tek bir köşegen kesimiyle üçüncü bir ispat verir.

::: proposition prop:cw-three-crosscaps (Bir kulp ve bir çapraz başlık) {lean="none: the statement uses the connected sum, which Mathlib does not have"}
$T^2 \# \mathbb{R}P^2 \cong \mathbb{R}P^2 \# \mathbb{R}P^2 \# \mathbb{R}P^2$.
:::

::: proof
@prop:cw-sum-words gereğince iki taraf $a b a^{-1} b^{-1} c c$'nin ve $x x y y z z$'nin yüzeyleridir. @lem:cw-twisted lemmasını $y = c$, $A = a b$ ve $B = b a$ ile geriye doğru okuyun: $c c a b a^{-1} b^{-1}$ altıgeni $c a b c b a$ olur. Bu kelimede üç çiftin hepsi bükülmüştür. @lem:cw-twisted lemmasını, her seferinde devirli bir kaydırmadan sonra, üç kez uygulayın:
$$ a b c b a c \ \to \ z z \, b c b \, c^{-1} , \qquad b c^{-1} z z \, b c \ \to \ y y \, c^{-1} z z \, c^{-1} , \qquad c^{-1} z z \, c^{-1} y y \ \to \ x x \, z z \, y^{-1} y^{-1} . $$
İlk adım $A = b c b$ ve $B = c$ ile $a$ çiftini kullanır. İkincisi $A = c^{-1} z z$ ve $B = c$ ile $b$ çiftini kullanır. Üçüncüsü $A = z z$ ve $B = y y$ ile $c^{-1}$ çiftini kullanır. $y^{-1}$'i $y$ diye adlandırmak $x x z z y y$'yi verir; bu, bir ad değişikliği daha yapılınca $N_3$'tür.
:::

@fig:cw-crosscaps beş altıgeni gösterir. Demek ki bir çapraz başlıkla birlikte bir kulp, üç çapraz başlıktır. Yüzeyler listesinde karışık bir türün bulunmamasının nedeni budur. Her adım $\chi$'yi korur: bütün altıgenlerin tek bir köşe sınıfı ve üç harfi vardır, bu yüzden $\chi = 1 - 3 + 1 = -1$ olur.

::: figure fig:cw-crosscaps {fig=g5-cw-crosscaps width=1}
Bir kulp ve bir çapraz başlıktan üç çapraz başlığa. Her altıgen, altındaki kelimenin yüzeyidir ve her ok, @lem:cw-twisted lemmasının bir hamlesidir. (a) $T^2 \# \mathbb{R}P^2$'nin $c c a b a^{-1} b^{-1}$ kelimesi. (b) $c a b c b a$ kelimesi. (c) $z z b c b c^{-1}$. (d) $y y c^{-1} z z c^{-1}$. (e) $x x z z y^{-1} y^{-1}$, üç çapraz başlık.
:::

::: check chk:cw-surfaces
1. $a b c a^{-1} b^{-1} c^{-1}$ ve $a b c a b c$ kelimeleri için $V$'yi ve $\chi$'yi bulun. Hangileri yönlendirilebilirdir?
2. @lem:cw-twisted lemmasını $x = a$ ile $a b a b$'ye uygulayın. Hangi kelimeyi elde edersiniz ve bu neden $\mathbb{R}P^2$ yüzeyidir?
3. $T^2 \# T^2 \# \mathbb{R}P^2$'nin kelimesi ve Euler karakteristiği nedir?
:::
