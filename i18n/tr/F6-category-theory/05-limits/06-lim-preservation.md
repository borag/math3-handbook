---
title: Koruma ve yaratma
source: content/F6-category-theory/05-limits/06-lim-preservation.md
source_hash: "a845bace"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir funktör bir koniyi bir koniye gönderir. Bazen bir limiti de bir limite gönderir ve bazen aşağıdaki bir limit, yukarıdaki tek bir limitten gelir. Bu kısım bu özelliklere ad verir ve onları hom-funktörleri, unutkan funktörler ve funktör kategorileri için bulur.

## Üç özellik

$F \colon \mathcal{C} \to \mathcal{E}$ bir funktör ve $D \colon J \to \mathcal{C}$ bir diyagram olsun. $D$ üzerinde bir $(T, t)$ konisi, $F \circ D$ üzerinde bacakları $F(t_i)$ olan $(F(T), F t)$ konisini verir, çünkü $F(D(u)) \circ F(t_i) = F(D(u) \circ t_i) = F(t_j)$.

::: definition def:lim-preserves (Limitleri korumak, yansıtmak ve yaratmak)
$F \colon \mathcal{C} \to \mathcal{E}$ bir funktör ve $D \colon J \to \mathcal{C}$, $J$ küçük olan bir diyagram olsun.

1. $D$'nin her $(L, p)$ limiti için $(F(L), F p)$ konisi $F \circ D$'nin bir limiti ise $F$, $D$'nin limitini korur. $F$ böyle her diyagramın limitini koruyorsa $F$'nin **limitleri korur** (preserves limits) deriz.
2. $D$ üzerindeki bir $(T, t)$ konisi, $(F(T), F t)$ konisi $F \circ D$'nin bir limiti olduğunda her zaman bir limit oluyorsa $F$, $D$'nin limitlerini yansıtır.
3. $F$ bu limitleri yansıtıyorsa ve $F \circ D$'nin her $(M, q)$ limiti için $D$ üzerinde bir $(T, t)$ konisi ile $(F(T), F t)$'den $(M, q)$'ya bir koni izomorfizması varsa $F$, $D$'nin limitlerini yaratır. $F$ böyle her diyagramın limitlerini yaratıyorsa $F$'nin **limitleri yaratır** (creates limits) deriz.

Kolimitleri korumak, yansıtmak ve yaratmak dual özelliklerdir.
:::

::: lean def:lim-preserves
:::

İki olgu bu özellikleri kullanmayı kolaylaştırır. Birincisi, bir $m \colon T \to L$ koni izomorfizmasıyla bir $(L, p)$ limitine izomorf olan bir $(T, t)$ konisi kendisi de bir limittir. Bir $(S, s)$ konisi $L$ üzerinden tek bir $h$ ile çarpanlanır, bu yüzden $T$ üzerinden $m^{-1} \circ h$ ile çarpanlanır, başka bir morfizmayla çarpanlanmaz. İkincisi, @thm:lim-unique gereğince bir funktör, $D$'nin bir limitini bir limite gönderir göndermez $D$'nin limitini korur.

Yaratma, üç özelliğin en güçlüsüdür.

::: lemma lem:lim-creates-preserves (Yaratma limit verir)
$F$, $D$'nin limitlerini yaratsın ve $F \circ D$'nin bir limiti olsun. O zaman $D$'nin bir limiti vardır ve $F$ onu korur.
:::

::: proof
$(M, q)$, $F \circ D$'nin bir limiti olsun. Tanım gereğince $D$ üzerinde, $(F(T), F t)$ konisi $(M, q)$'ya izomorf olan bir $(T, t)$ konisi vardır. Yukarıdaki ilk olgu gereğince $(F(T), F t)$, $F \circ D$'nin bir limitidir. $F$, $D$'nin limitlerini yansıttığı için $(T, t)$, $D$'nin bir limitidir. $F$ bu limiti bir limite gönderdiği için $D$'nin limitini korur.
:::

::: lean lem:lim-creates-preserves
:::

## Hom-funktörleri

Hom-funktörleri bütün limitleri korur. Bu, limit tanımının $\mathsf{Set}$ içinde okunmasıdır.

::: theorem thm:lim-hom-preserves (Hom-funktörleri limitleri korur)
$\mathcal{C}$ yerel olarak küçük olsun ve $X$, $\mathcal{C}$'nin bir nesnesi olsun. $\operatorname{Hom}(X, -) \colon \mathcal{C} \to \mathsf{Set}$ hom-funktörü limitleri korur. Özel olarak, limiti olan her $D$ diyagramı için
$$ \operatorname{Hom}(X, \lim D) \cong \lim_i \operatorname{Hom}(X, D(i)) $$
izomorfizması vardır ve bu, $h \mapsto (p_i \circ h)_i$ fonksiyonuyla verilir.
:::

::: proof
$(L, p)$, $D \colon J \to \mathcal{C}$'nin bir limiti olsun. @prop:lim-set gereğince $i \mapsto \operatorname{Hom}(X, D(i))$ diyagramının bir limiti, uyumlu ailelerin $K$ kümesidir: yani her $u \colon i \to j$ için $h_i \colon X \to D(i)$ ve $D(u) \circ h_i = h_j$ olan $(h_i)$ aileleri. Böyle bir aile, $D$ üzerinde tepe nesnesi $X$ olan bir konidir. @def:lim-limit gereğince bu aile tek bir $h \colon X \to L$ için $(p_i \circ h)_i$ biçimindedir. Yani $h \mapsto (p_i \circ h)_i$ fonksiyonu, $\operatorname{Hom}(X, L)$'den $K$'ya birebir örten bir fonksiyondur.

Bu birebir örten fonksiyon bir koni izomorfizmasıdır: $\operatorname{Hom}(X, p)$ konisinin görüntüsünün bacakları $h \mapsto p_i \circ h$ fonksiyonlarıdır ve bunlar, bu fonksiyondan sonra $K$'nın izdüşümleridir. Dolayısıyla bu kısmın ilk olgusu gereğince bu bacaklarla $\operatorname{Hom}(X, L)$ bir limittir.
:::

::: lean thm:lim-hom-preserves
:::

Teorem, bir limite giden bir morfizmanın, parçalara giden morfizmaların uyumlu bir ailesi olduğunu söyler. Üç durum tanıdıktır.

1. Bir çarpıma giden bir morfizma, bir morfizma çiftidir: $\operatorname{Hom}(X, Y \times Z) \cong \operatorname{Hom}(X, Y) \times \operatorname{Hom}(X, Z)$.
2. $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörü $\operatorname{Hom}(\mathbb{Z}, -)$'ye izomorftur, çünkü bir $\mathbb{Z} \to G$ homomorfizması $1$'in görüntüsüyle belirlenir ve her görüntü mümkündür. Dolayısıyla $U$ limitleri korur. $\mathsf{Ring}$'den çıkan ve $\operatorname{Hom}(\mathbb{Z}[x], -)$'ye izomorf olan unutkan funktör ile $\mathsf{Top}$'tan çıkan ve $\operatorname{Hom}(\{\ast\}, -)$'ye izomorf olan unutkan funktör de limitleri korur. Limitleri koruyan bir funktöre izomorf olan bir funktör de limitleri korur, çünkü doğal izomorfizma bir koni izomorfizması verir.
3. $\mathsf{Mod}_R$ içinde $R$'den çıkan bir homomorfizma, $1$'in görüntüsüdür. Dolayısıyla modüllerin bir çekirdeğinin, çarpımının ya da geri çekmesinin elemanları, $\mathsf{Set}$ içindeki aynı kurulumun elemanlarıdır.

Kontravaryant hom-funktörü kolimitleri limitlere çevirir: $\operatorname{Hom}(\operatorname{colim} D, X) \cong \lim_i \operatorname{Hom}(D(i), X)$ (@exr:lim-hom-colimits). Bir $Y \sqcup Z$ koçarpımından çıkan bir morfizma, $Y$'den ve $Z$'den çıkan bir morfizma çiftidir ve bir koeşitleyiciden çıkan bir morfizma, iki görüntüde uyuşan bir morfizmadır.

## Unutkan funktörler

Grupların unutkan funktörü limitleri korumaktan fazlasını yapar. Kümelerin bir limiti üzerinde bir grup yapısı vardır ve bacakların homomorfizma olmasını istediğimizde bu yapı tektir.

::: proposition prop:lim-grp-creates (Grupların unutkan funktörü limitleri yaratır)
$U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörü limitleri yaratır.
:::

::: proof
$D \colon J \to \mathsf{Grp}$, $J$ küçük olan bir diyagram olsun ve $(M, q)$, $U \circ D$'nin bir limiti olsun. $K$, @prop:lim-set içindeki uyumlu ailelerin kümesi olsun. $K$, $\prod_i D(i)$ direkt çarpımının bir alt grubudur: $(x_i)$ ve $(y_i)$ uyumluysa $D(u)(x_i y_i) = D(u)(x_i) D(u)(y_i) = x_j y_j$ olur ve aynısı birim ve tersler için de geçerlidir. @thm:lim-unique gereğince $\mathsf{Set}$ içinde bir $m \colon M \to K$ koni izomorfizması vardır. $M$'ye $x \cdot y = m^{-1}(m(x) m(y))$ grup işlemini verin. O zaman $m$ bir grup izomorfizmasıdır ve her $q_i$, $m$'den sonra $K \to D(i)$ izdüşümüdür, yani bir homomorfizmadır. Bu, $\mathsf{Grp}$ içinde, $U$ altındaki görüntüsü $(M, q)$'nun kendisi olan bir koni verir.

Yansıtma için $(T, t)$, görüntüsü $\mathsf{Set}$ içinde bir limit olan, $\mathsf{Grp}$ içindeki bir koni olsun. Her $i$ için $t_i(a) = t_i(b)$ olan $a, b \in T$ elemanları eşittir. Gerçekten, bir noktalı kümeden $a$'ya ve $b$'ye giden fonksiyonlar $U \circ D$ üzerindeki aynı koniyi çarpanlar ve bir koni bir limit üzerinden yalnızca tek bir biçimde çarpanlanır. $(S, s)$ bir grup konisi olsun. $t_i \circ h = s_i$ olan tek bir $h \colon S \to T$ fonksiyonu vardır. $x, y \in S$ için
$$ t_i(h(xy)) = s_i(xy) = s_i(x) s_i(y) = t_i(h(x)) \, t_i(h(y)) = t_i(h(x) h(y)) $$
eşitliği bütün $i$ için geçerlidir, dolayısıyla $h(xy) = h(x) h(y)$ olur. Yani $h$ bir homomorfizmadır ve koniyi çarpanlayan tek homomorfizmadır, çünkü kümeler arasındaki tek fonksiyondur.
:::

::: lean prop:lim-grp-creates
:::

Aynı ispat, $\mathsf{Ab}$, $\mathsf{Ring}$, $\mathsf{CRing}$ ve $\mathsf{Mod}_R$'den $\mathsf{Set}$'e giden unutkan funktörlerin limitleri yarattığını gösterir. @lem:lim-creates-preserves gereğince bu kategorilerin bütün limitleri vardır, çünkü $\mathsf{Set}$'in vardır. Unutkan funktörler kolimitleri korumaz.

1. $\mathsf{Grp}$'nin başlangıç nesnesi aşikâr gruptur. Altta yatan kümesinin tek bir elemanı vardır, $\mathsf{Set}$'in başlangıç nesnesi ise boş kümedir.
2. @sec:lim-products kısmında görüldüğü gibi $\mathbb{Z}/2 \ast \mathbb{Z}/2$ koçarpımı sonsuzdur. Büyüklüğü $2$ olan iki kümenin ayrık birleşiminin $4$ elemanı vardır. Dolayısıyla $U$, ikili koçarpımları korumaz.
3. $\mathsf{Ab} \to \mathsf{Grp}$ içerme funktörü limitleri korur, çünkü değişmeli grupların bir çarpımı ya da eşitleyicisi değişmelidir. Koçarpımları korumaz: $\mathbb{Z} \oplus \mathbb{Z}$ değişmelidir, $\mathbb{Z} \ast \mathbb{Z}$ değişmeli değildir.

Bölüm 6 bu örüntüyü açıklar. Sol eşleniği olan bir funktör limitleri korur ve unutkan funktörlerin sol eşlenikleri serbest funktörlerdir. Dolayısıyla kolimitleri korumayan bir unutkan funktörün sağ eşleniği yoktur.

$U \colon \mathsf{Top} \to \mathsf{Set}$ unutkan funktörü yeni bir biçimde davranır. @thm:lim-top gereğince, bir uzay diyagramının limitinin ve kolimitinin altta yatan kümeleri, altta yatan kümelerin limiti ve kolimitidir. Dolayısıyla $U$ limitleri ve kolimitleri korur. Ama $U$ onları yansıtmaz.

1. $\mathbb{R}_d$, ayrık topolojili $\mathbb{R}$ kümesi olsun. $\mathbb{R}_d \to \mathbb{R}$ birim fonksiyonu, tek nesnesi $\mathbb{R}$ ve onun birim morfizması olan diyagram üzerinde bir konidir. $\mathsf{Set}$ içindeki görüntüsü birebir örten bir fonksiyondur, dolayısıyla orada bir limittir. $\mathsf{Top}$ içinde bir limit değildir, çünkü $1_{\mathbb{R}}$ konisi onun üzerinden sürekli bir dönüşümle çarpanlanmaz.
2. Ayrık topolojili $\mathbb{R}^2$ kümesi ve iki izdüşüm, $\mathbb{R}, \mathbb{R}$ çifti üzerinde bir konidir. Görüntüsü $\mathsf{Set}$ içinde bir çarpımdır. $\mathsf{Top}$ içinde bir çarpım değildir, çünkü çarpım topolojisi ayrık değildir.
3. Dual olarak, aşikâr topolojiye giden $\mathbb{R} \to \mathbb{R}_i$ birim fonksiyonu, tek nesnesi $\mathbb{R}$ olan diyagram üzerinde bir kokonidir. $\mathsf{Set}$ içinde bir kolimittir, $\mathsf{Top}$ içinde değildir.

Dolayısıyla $U$ ne limitleri ne de kolimitleri yaratır. Bir uzay konisi yalnızca tepe nesnesi doğru topolojiye sahip olduğunda bir limittir ve kümeler topolojiyi görmez.

## Funktör kategorilerinde limitler

Bir $[\mathcal{C}, \mathcal{E}]$ funktör kategorisindeki bir diyagram, $\mathcal{C}$'nin her nesnesinde $\mathcal{E}$ içinde bir diyagram verir. Limitler orada, her seferinde bir nesne için hesaplanır.

::: theorem thm:lim-pointwise (Bir funktör kategorisinde limitler)
$\mathcal{C}$ ve $J$ küçük olsun ve $D \colon J \to [\mathcal{C}, \mathcal{E}]$ bir diyagram olsun. $\mathcal{C}$'nin her $X$ nesnesi için $D_X \colon J \to \mathcal{E}$, $i \mapsto D(i)(X)$ diyagramı olsun ve $(L(X), p_X)$, $D_X$'in bir limiti olsun. O zaman her $p_i = (p_{i, X})_X$ ailesi bir $L \Rightarrow D(i)$ doğal dönüşümü olacak biçimde $L$'yi bir $\mathcal{C} \to \mathcal{E}$ funktörü yapmanın tek bir yolu vardır. Bu funktörle $(L, p)$, $D$'nin bir limitidir. Özel olarak, $\mathcal{E}$ tam ise $[\mathcal{C}, \mathcal{E}]$ tamdır.
:::

::: proof
$f \colon X \to Y$, $\mathcal{C}$'nin bir morfizması olsun. $J$ içindeki $u \colon i \to j$ için $D(u)$'nun doğallığı $D(u)_Y \circ D(i)(f) = D(j)(f) \circ D(u)_X$ eşitliğini verir. Dolayısıyla
$$ D(u)_Y \circ D(i)(f) \circ p_{i, X} = D(j)(f) \circ D(u)_X \circ p_{i, X} = D(j)(f) \circ p_{j, X} , $$
olur ve $D(i)(f) \circ p_{i, X}$ morfizmaları, $D_Y$ üzerinde tepe nesnesi $L(X)$ olan bir koni oluşturur. Dolayısıyla şu eşitliği sağlayan tek bir $L(f) \colon L(X) \to L(Y)$ vardır:
$$ p_{i, Y} \circ L(f) = D(i)(f) \circ p_{i, X} \quad \text{her } i . $$
Bu eşitlik, $p_i$'nin $f$'deki doğallık karesidir, dolayısıyla $L(f)$'nin başka bir seçeneği yoktur. $g \colon Y \to Z$ için hem $L(g) \circ L(f)$ hem de $L(g \circ f)$, eşitliği iki kez kullanarak $g \circ f$'nin eşitliğini sağlar. Her ikisi de $D_Z$ üzerindeki aynı koniyi çarpanlar, dolayısıyla eşittirler. Aynı biçimde $L(1_X) = 1_{L(X)}$ olur. Yani $L$ bir funktördür, her $p_i$ doğaldır ve $D(u) \circ p_i = p_j$ her $X$'te geçerli olduğu için $(L, p)$, $D$ üzerinde bir konidir.

$(T, t)$, $D$ üzerinde bir koni olsun ve $t_i \colon T \Rightarrow D(i)$ olsun. Her $X$'te $t_{i, X}$ morfizmaları $D_X$ üzerinde bir koni oluşturur, dolayısıyla $p_{i, X} \circ m_X = t_{i, X}$ olan tek bir $m_X \colon T(X) \to L(X)$ vardır. $f \colon X \to Y$ için $L(f) \circ m_X$ ve $m_Y \circ T(f)$ morfizmalarının ikisi de şunu verir:
$$ p_{i, Y} \circ L(f) \circ m_X = D(i)(f) \circ t_{i, X} = t_{i, Y} \circ T(f) = p_{i, Y} \circ m_Y \circ T(f) . $$
İkisi de $D_Y$ üzerindeki aynı koniyi çarpanlar, dolayısıyla eşittirler ve $m$ doğaldır. Her bileşen tek olduğu için $m$, tek koni morfizmasıdır.
:::

::: lean thm:lim-pointwise
:::

Dual önerme kolimitleri her nesnede hesaplar, dolayısıyla $[\mathcal{C}, \mathsf{Set}]$ hem tam hem kotamdır. Üç örnek aşağıdadır.

1. *Etkiler.* $G$-kümeleri, $\mathsf{B}G \to \mathsf{Set}$ funktörleridir. İki $G$-kümesi $X$ ve $Y$'nin çarpımı, $g \cdot (x, y) = (g \cdot x, g \cdot y)$ ile $X \times Y$'dir. Koçarpım ayrık birleşimdir ve $G$ her parçaya etki eder.
2. *Oklar.* $\mathsf{2} \to \mathsf{Set}$ funktörleri, $f \colon A \to B$ fonksiyonlarıdır. $f$ ile $f' \colon A' \to B'$ fonksiyonunun çarpımı $f \times f' \colon A \times A' \to B \times B'$ fonksiyonudur.
3. *Ön demetler.* Bir $X$ uzayı için $X$'in açık kümelerinin kısmi sıralı kümesi üzerindeki ön demetler bir funktör kategorisi oluşturur. $C(-, \mathbb{R})$ ve $C(-, \mathbb{Z})$ ön demetlerinin çarpımı, $V$ açık kümesine $C(V, \mathbb{R}) \times C(V, \mathbb{Z})$ kümesini karşılık getirir.

Teorem, iki limiti değiş tokuş etmek için bir kural verir. $I$ ve $J$ küçük olsun ve $D \colon I \times J \to \mathcal{E}$ bir funktör olsun. @thm:fnt-bifunctor gereğince $D$, bir $I \to [J, \mathcal{E}]$ funktörüdür ve aynı zamanda bir $J \to [I, \mathcal{E}]$ funktörüdür.

::: corollary cor:lim-commute (Limitler limitlerle yer değiştirir)
$\mathcal{E}$ tam olsun ve $D \colon I \times J \to \mathcal{E}$, $I$ ve $J$ küçük olan bir funktör olsun. O zaman
$$ \lim_{i} \lim_{j} D(i, j) \cong \lim_{(i, j)} D(i, j) \cong \lim_{j} \lim_{i} D(i, j) . $$
:::

::: proof
$i \mapsto \lim_j D(i, j)$ diyagramı üzerinde tepe nesnesi $T$ olan bir koni, $i$ bakımından uyumlu olan $T \to \lim_j D(i, j)$ morfizmaları ailesidir. @def:lim-limit gereğince bu morfizmaların her biri, $j$ bakımından uyumlu bir $T \to D(i, j)$ ailesidir. Dolayısıyla koni, $I$ ve $J$'nin morfizmalarıyla uyumlu bir $t_{ij} \colon T \to D(i, j)$ ailesidir. Bunlar $I \times J$'nin morfizmalarını üretir, dolayısıyla bu, $D$ üzerinde bir konidir. Bu karşılık gelme $T$ bakımından doğaldır, dolayısıyla iki limit aynı $\operatorname{Cone}(-, D)$ ön demetini temsil eder ve @prop:lim-representation ile @thm:yon-unique gereğince izomorftur. İkinci izomorfizma simetriden çıkar.
:::

::: lean cor:lim-commute
:::

Örneğin $(X \times Y) \times Z \cong X \times (Y \times Z)$, çünkü ikisi de üç nesne üzerindeki ayrık diyagramın limitidir. $\mathsf{Grp}$ içinde $f \times f' \colon A \times A' \to B \times B'$ homomorfizmasının çekirdeği $\ker f \times \ker f'$'dir, çünkü bir çekirdek bir eşitleyicidir ve eşitleyiciler çarpımlarla yer değiştirir. Limitler genel olarak kolimitlerle yer değiştirmez. @sec:lim-filtered kısmı yer değiştirdikleri bir durum bulur.

::: check chk:lim-preservation
1. $\mathsf{Ab} \to \mathsf{Set}$ unutkan funktörü, iki içermesiyle birlikte $\mathbb{Z} \oplus \mathbb{Z}$ koçarpımını kümelerin bir koçarpımına gönderir mi?
2. $\operatorname{Hom}(\{\ast\}, -) \colon \mathsf{Top} \to \mathsf{Set}$ funktörünün unutkan funktöre izomorf olduğunu gösterin.
3. $G = \mathbb{Z}/2$, $X = G$ üzerinde toplamayla ve bir noktalı $Y$ kümesi üzerinde etki etsin. $G$-kümeleri kategorisinde $X$ ile $Y$'nin çarpımının ve koçarpımının eleman sayısını ve yörünge sayısını bulun.
:::
