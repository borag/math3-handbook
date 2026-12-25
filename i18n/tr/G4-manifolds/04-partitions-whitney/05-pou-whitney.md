---
title: Whitney gömme teoremi
source: content/G4-manifolds/04-partitions-whitney/05-pou-whitney.md
source_hash: "15cdab96"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, bir manifoldu çevreleyen bir uzay olmadan yalnızca haritalarıyla tanımladı ve her manifoldun sonuçta bir $\mathbb{R}^N$ uzayının alt kümesi olup olmadığını sordu. G1, bu soruyu topolojik manifoldlar ve sürekli dönüşümler için yanıtladı (@thm:ury-manifold-embedding). Bu kısım, kompakt manifoldlar için pürüzsüz yanıtı $N$ üzerinde bir sınırla birlikte verir: her kompakt $n$ boyutlu manifold, $\mathbb{R}^{2n+1}$ içindeki bir altmanifolda difeomorftur.

## Bir Öklid uzayına gömme

Bölüm 3'ten hatırlayın: pürüzsüz gömme, görüntüsü üzerine homeomorfizma olan birebir bir daldırmadır (@def:sie-smooth-embedding) ve görüntüsü gömülü bir altmanifolddur.

::: proposition prop:pou-compact-embedding (Kompakt manifoldlar gömülür)
$M$ kompakt pürüzsüz bir $n$ boyutlu manifold olsun. O zaman bir $N$ için pürüzsüz bir gömme $F \colon M \to \mathbb{R}^N$ vardır.
:::

::: proof
Her $p$ noktasının bir $(U, \varphi)$ haritası ve $\bar{V} \subseteq U$ koşulunu sağlayan açık bir $V$ komşuluğu vardır. Örneğin küçük bir yuvarın ters görüntüsü alınabilir. Kompaktlıktan dolayı sonlu sayıda böyle $(U_i, \varphi_i)$, $V_i$ ikilisi, $i = 1, \dots, k$, $V_i$ kümeleriyle $M$'yi örter. @prop:pou-cutoff gereğince, $\bar{V}_i$ için $U_i$ içinde desteklenen $\rho_i$ tümsek fonksiyonları vardır. Şunu tanımlayalım:
$$ F = \big( \rho_1 \varphi_1, \ \dots, \ \rho_k \varphi_k, \ \rho_1, \ \dots, \ \rho_k \big) \colon M \to \mathbb{R}^{kn + k} , $$ {#eq:pou-compact-embedding}
burada $\rho_i \varphi_i$, $U_i$ dışında $0$ alınır. Destekler için yapıştırma kuralı gereğince her bileşen pürüzsüzdür.

$F$ birebirdir. $F(p) = F(q)$ olsun ve $p \in V_i$ olacak şekilde bir $i$ alalım. O zaman $\rho_i(q) = \rho_i(p) = 1$ olur, dolayısıyla $q \in U_i$ ve $\varphi_i(q) = \rho_i \varphi_i(q) = \rho_i \varphi_i(p) = \varphi_i(p)$ elde edilir. $\varphi_i$ birebir olduğundan $q = p$ olur.

$F$ bir daldırmadır. $p \in V_i$ olsun. $p$ yakınında $\rho_i$ fonksiyonu $1$'dir, bu yüzden $F$'nin $\rho_i \varphi_i$ bileşenleri $p$ yakınında $\varphi_i$ ile aynıdır. $d(\varphi_i)_p$ diferansiyeli bir izomorfizma olduğundan $dF_p$ birebirdir.

Son olarak $M$ kompakt ve $\mathbb{R}^N$ Hausdorff olduğundan, sürekli ve birebir olan $F$, @thm:tcpt-homeomorphism gereğince görüntüsü üzerine bir homeomorfizmadır. Yani $F$ pürüzsüz bir gömmedir.
:::

::: lean prop:pou-compact-embedding
:::

Bu, G1'deki @thm:ury-manifold-embedding ispatının pürüzsüz tümsek fonksiyonlarıyla yapılmış hâlidir. $N = k(n + 1)$ sınırı harita sayısına bağlıdır. İki stereografik haritalı $S^2$ için $N = 6$ çıkar, oysa $S^2$, $\mathbb{R}^3$ içinde yer alır.

## Gömmeyi koruyan izdüşümler

$M \subseteq \mathbb{R}^N$ gömülü kompakt bir $n$ boyutlu manifold olsun. Bir $\mathbf{a} \in S^{N-1}$ birim vektörü için $\pi_{\mathbf{a}}(\mathbf{x}) = \mathbf{x} - (\mathbf{x} \cdot \mathbf{a}) \mathbf{a}$, $\mathbf{a}^\perp \cong \mathbb{R}^{N-1}$ hiperdüzlemi üzerine ortogonal izdüşüm olsun. $\pi_{\mathbf{a}}$ ne zaman $M$ üzerine kısıtlandığında hâlâ bir gömmedir?

1. $M$ içindeki $\mathbf{x} \ne \mathbf{y}$ için $\pi_{\mathbf{a}}(\mathbf{x}) \ne \pi_{\mathbf{a}}(\mathbf{y})$ ise, yani $\mathbf{a}$ hiçbir $\mathbf{x} - \mathbf{y}$ kesenine paralel değilse, birebirdir.
2. Her $\mathbf{x}$ noktasındaki diferansiyeli, yani $T_{\mathbf{x}}M \subseteq \mathbb{R}^N$ teğet uzayı üzerinde $\pi_{\mathbf{a}}$, birebir ise bir daldırmadır. $\pi_{\mathbf{a}}$'nın çekirdeği $\mathbf{a}$ doğrusudur, bu yüzden her $\mathbf{x}$ için $\mathbf{a} \notin T_{\mathbf{x}}M$ ise bu geçerlidir.

Her koşul bir yönler kümesini dışarıda bırakır ve boyut sayımı, $N$ büyük olduğunda dışarıda bırakılan kümelerin küçük olduğunu gösterir. Kesen yönleri şu dönüşümün değerleridir:
$$ \sigma \colon (M \times M \setminus \Delta) \times \mathbb{R} \to \mathbb{R}^N , \qquad \sigma(\mathbf{x}, \mathbf{y}, t) = t (\mathbf{x} - \mathbf{y}) , $$
burada $\Delta$ köşegendir. Tanım kümesi, çarpımın açık bir alt kümesi olan $2n + 1$ boyutlu bir manifolddur (@prop:smf-product, @prop:smf-open-subset). Teğet yönleri şu dönüşümün değerleridir:
$$ \tau \colon TM \to \mathbb{R}^N , \qquad \tau(\mathbf{x}, v) = d\iota_{\mathbf{x}}(v) , $$
burada $\iota$ içerme dönüşümüdür. Tanım kümesi $2n$ boyutlu teğet demettir (@thm:tgt-tangent-bundle) ve $\tau$ doğal haritalarda pürüzsüzdür. Bir $\mathbf{a}$ vektörü, ancak ve ancak $\sigma$ dönüşümünün bir değeri ise bir kesene paraleldir; $\mathbf{a}$, ancak ve ancak $\tau$ dönüşümünün bir değeri ise bir teğet uzayda yer alır.

::: theorem thm:pou-whitney (Whitney gömme teoremi, kompakt biçim) {lean="none: Mathlib has an embedding of each compact manifold in some Euclidean space, but not in dimension 2n plus 1"}
$M$ kompakt pürüzsüz bir $n$ boyutlu manifold olsun. O zaman $M$'nin $\mathbb{R}^{2n+1}$ içine pürüzsüz bir gömmesi ve $\mathbb{R}^{2n}$ içine bir daldırması vardır.
:::

::: proof
@prop:pou-compact-embedding gereğince $M \subseteq \mathbb{R}^N$ gömülü alınabilir. $N > 2n + 1$ olsun. O zaman $2n + 1 < N$ olur, dolayısıyla @prop:pou-mini-sard gereğince $\sigma$ ve $\tau$ dönüşümlerinin görüntüleri $\mathbb{R}^N$ içinde sıfır ölçülüdür. Birleşimleri de sıfır ölçülüdür, bu yüzden birleşim $\mathbb{R}^N \setminus \{ \mathbf{0} \}$ kümesinin tamamı olamaz. Her iki görüntünün dışında kalan ve $\mathbf{0}$ olmayan bir vektör seçelim ve $\mathbf{a}$, bu vektörün uzunluğu $1$ olan katı olsun. İki görüntü de ölçeklemeyle kapalı olduğundan $\mathbf{a}$, $\sigma$ ya da $\tau$'nun bir değeri değildir. Yani $M$ üzerine kısıtlanmış $\pi_{\mathbf{a}}$, $\mathbf{a}^\perp \cong \mathbb{R}^{N-1}$ içine birebir bir daldırmadır. $M$ kompakt olduğundan @thm:tcpt-homeomorphism gereğince görüntüsü üzerine bir homeomorfizmadır. Böylece bu dönüşüm $M$'nin $\mathbb{R}^{N-1}$ içine bir gömmesidir. $N = 2n + 1$ olana kadar bunu yineleyin.

Daldırma için $M \subseteq \mathbb{R}^{2n+1}$ ile başlayın. $\tau$ dönüşümünün tanım kümesi $2n < 2n + 1$ boyutludur, bu yüzden görüntüsü sıfır ölçülüdür. Görüntünün dışında kalan bir $\mathbf{a}$ birim vektörü, $M$'nin $\mathbb{R}^{2n}$ içine bir $\pi_{\mathbf{a}}$ daldırmasını verir.
:::

Bu, kompakt manifoldlar için **Whitney gömme teoremi**dir (Whitney embedding theorem). Bölüm 1'in sorusunun yanıtı evettir: haritalarla tanımlanmış kompakt bir manifold, $\mathbb{R}^{2n+1}$ içindeki bir altmanifolda difeomorftur ve soyut tanım yeni kompakt manifoldlar vermez. Yine de soyut tanım önemlidir. $\mathbb{R}P^2$ ve $SO(3)$ için bir Öklid uzayında doğal bir yer yoktur ve soyut tanım, bir yer seçmeden bunlar üzerinde çalışmamızı sağlar.

Bir eğri için ($n = 1$) teorem $\mathbb{R}^3$ içine bir gömme ve $\mathbb{R}^2$ içine bir daldırma verir. $\sigma$'nın tanım kümesi $3$ boyutlu olduğundan, $\mathbb{R}^3$ içindeki bir eğrinin kesen yönleri yönler küresinin açık bir kümesini doldurabilir. Bu yüzden düzleme bir izdüşümde genellikle kesişmeler olur. Teğet yönleri $S^2$ üzerinde $\pm \gamma'(t)/\lVert \gamma'(t) \rVert$ eğrisini oluşturur ve bu, sıfır ölçülü bir kümedir. Başka herhangi bir yön boyunca izdüşüm bir daldırmadır. @fig:pou-whitney-projection bunu bir yonca düğümü için gösteriyor.

::: figure fig:pou-whitney-projection {fig=g4-pou-whitney-projection width=1.0}
(a) $\mathbb{R}^3$ içinde bir $\gamma$ yonca düğümü. (b) Teğet yönlerinin sıfır ölçülü kümesi olan $\pm \gamma'/\lVert \gamma' \rVert$ eğrileriyle birlikte yönler küresi. Bu eğrilerin dışında kalan bir yön boyunca izdüşüm bir daldırmadır. (c) Düğümün, eğrilerin dışındaki bir yön boyunca bir düzleme izdüşümü: üç kesişmesi olan daldırılmış kapalı bir eğri. Yonca düğümünün düzleme hiçbir izdüşümü birebir değildir.
:::

İspat bir yönden fazlasını verir: hemen hemen her yön işe yarar. Bu yüzden bir izdüşüm biraz değiştirildiğinde gömme olarak kalır. @exr:pou-compute, yonca düğümünün kötü yönlerinin ölçüsünü $S^2$ üzerinde bir ızgarayla tahmin eder.

## Genel teorem

@thm:pou-whitney teoreminin iki iyileştirmesi doğrudur; bunları ispatsız veriyoruz.

Birincisi kompaktlığı kaldırır. $M$ kompakt olmayan pürüzsüz bir $n$ boyutlu manifold olsun. $M$'nin sayılabilir çoklukta kompakt parçası üzerinde tümsek fonksiyonlarıyla yapılan aynı türden bir argüman, $\mathbb{R}^{2n+1}$ içine birebir bir daldırma verir. Bu, görüntüsü üzerine homeomorfizma olmayabilir. Bunu düzeltmek için pürüzsüz bir $f$ tüketme fonksiyonunu (@prop:pou-exhaustion) bir koordinat daha olarak ekleyin: $(F, f)$ dönüşümü has olur ve birebir, has bir daldırma, görüntüsü kapalı olan bir gömmedir. İzdüşümler seçilirken daha fazla özen gösterilirse her pürüzsüz $n$ boyutlu manifoldun, $\mathbb{R}^{2n+1}$ içine kapalı bir alt küme olarak pürüzsüz bir gömmesi vardır [@whitney1936], [@lee2013, Teorem 6.15].

İkincisi boyutu düşürür. Whitney 1944'te her pürüzsüz $n$ boyutlu manifoldun $\mathbb{R}^{2n}$ içine gömüldüğünü ispatladı [@whitney1944]. Aynı yıl yayımlanan ikinci bir makalede, $n > 1$ iken manifoldun $\mathbb{R}^{2n-1}$ içine daldırıldığını gösterdi. Bu, güçlü Whitney gömme teoremidir. İspatı, $\mathbb{R}^{2n}$ içindeki bir daldırmanın çift noktalarını, bugün Whitney hilesi denen bir düzenekle teker teker kaldırır. $n = 2$ ve $\mathbb{R}P^2$ için $2n = 4$ sınırı keskindir; bunu şimdi göreceğiz.

## Dört boyutta projektif düzlem

::: proposition prop:pou-rp2-r4 (Projektif düzlemin bir gömmesi) {lean="none: the statement uses the smooth structure of the projective plane, which this library has not defined yet"}
$G \colon S^2 \to \mathbb{R}^4$, $G(x, y, z) = (x^2 - y^2, \ xy, \ xz, \ yz)$ dönüşümü $G(-\mathbf{p}) = G(\mathbf{p})$ eşitliğini sağlar. $F([\mathbf{p}]) = G(\mathbf{p})$ ile verilen $F \colon \mathbb{R}P^2 \to \mathbb{R}^4$ dönüşümü pürüzsüz bir gömmedir.
:::

::: proof
$G$'nin her bileşeni bir kuadratik formdur, bu yüzden $G(-\mathbf{p}) = G(\mathbf{p})$ olur ve $F$ iyi tanımlıdır. $\pi \colon S^2 \to \mathbb{R}P^2$ bölüm dönüşümü yerel bir difeomorfizma olduğundan (@prop:tgt-double-cover) ve $F \circ \pi = G$ olduğundan, $F$ pürüzsüzdür ve $G$ bir daldırma ise $F$ de bir daldırmadır.

$F$ birebirdir. $\mathbf{p} = (x, y, z)$ olmak üzere $G(\mathbf{p}) = G(\mathbf{q})$ olsun. Karmaşık gösterimde $(x + iy)^2 = (x^2 - y^2) + 2ixy$ olur, dolayısıyla $G(\mathbf{p})$, $(x + iy)^2$ değerini belirler. Bu, $x + iy$ değerini işaret farkıyla ve $x^2 + y^2$ değerini verir, böylece $z^2 = 1 - x^2 - y^2$ de bilinir. $z = 0$ ise $\mathbf{p} = (x, y, 0)$ işaret farkıyla bilinir. $z \ne 0$ ise $z$'nin işaretini seçin; o zaman $x = xz/z$ ve $y = yz/z$ son iki bileşenden bilinir. Her iki durumda da $\mathbf{q} = \pm \mathbf{p}$ olur, dolayısıyla $[\mathbf{q}] = [\mathbf{p}]$.

$G$ bir daldırmadır. $\mathbf{v} = (v^1, v^2, v^3)$, $S^2$'ye $\mathbf{p}$ noktasında teğet olsun, yani $\mathbf{p} \cdot \mathbf{v} = 0$, ve $dG_{\mathbf{p}}(\mathbf{v}) = 0$ olduğunu varsayalım:
$$ 2(x v^1 - y v^2) = 0 , \quad y v^1 + x v^2 = 0 , \quad z v^1 + x v^3 = 0 , \quad z v^2 + y v^3 = 0 . $$
İlk iki denklem $(x + iy)(v^1 + iv^2) = 0$ olduğunu söyler. $x + iy \ne 0$ ise $v^1 = v^2 = 0$ olur ve son iki denklem $x v^3 = y v^3 = 0$ verir, dolayısıyla $v^3 = 0$ olur. $x = y = 0$ ise $z = \pm 1$ olur, son iki denklem $v^1 = v^2 = 0$ verir ve $\mathbf{p} \cdot \mathbf{v} = z v^3 = 0$ eşitliği $v^3 = 0$ verir. Yani $dG_{\mathbf{p}}$, $T_{\mathbf{p}}S^2$ üzerinde birebirdir.

$\mathbb{R}P^2$, $S^2$'nin görüntüsü olarak kompakttır. Bu yüzden birebir daldırma olan $F$, @thm:tcpt-homeomorphism gereğince bir gömmedir.
:::

$\mathbb{R}P^2$, $\mathbb{R}^3$ içine gömülmez. Bölüm 9, $\mathbb{R}^{n+1}$ içindeki her kompakt hiperyüzeyin yönlendirilebilir olduğunu ispatlar ve $\mathbb{R}P^2$ yönlendirilebilir değildir. Ama $\mathbb{R}^3$ içine daldırılır. @thm:pou-whitney yalnızca $\mathbb{R}^{2n} = \mathbb{R}^4$ içine bir daldırma verir, ama güçlü teorem $\mathbb{R}^{2n-1} = \mathbb{R}^3$ içine bir daldırma verir. Boy böyle bir daldırmayı 1901'de, Hilbert'in öğrencisi olarak buldu [@boy1903]. @fig:pou-boy bunu çiziyor. Yüzey, hepsi tek bir üçlü noktadan geçen üç halkalı kapalı bir eğri boyunca kendisiyle kesişir.

::: figure fig:pou-boy {fig=g4-pou-boy width=1.0}
Boy yüzeyi, $\mathbb{R}P^2$'nin $\mathbb{R}^3$ içine bir daldırması; Bryant ve Kusner parametrizasyonundan çizilmiş ve iki yönden görülmektedir. (a) Üç katlı simetri ekseni boyunca görünüş. (b) Yandan görünüş. Sınırı ve tekil noktası yoktur ama eğriler boyunca kendisiyle kesişir.
:::

::: check chk:pou-whitney
1. İki stereografik haritalı $S^1$ için @eq:pou-compact-embedding dönüşümünü yazın. Değerleri hangi $\mathbb{R}^N$ uzayındadır?
2. $\mathbb{R}^3$ içindeki $x^2 + y^2 = 1$, $z = 0$ çemberinin bir düzleme hangi izdüşümleri birebirdir? Hangileri daldırmadır?
3. @prop:pou-rp2-r4 içindeki $G(\mathbf{p})$ değerini $\mathbf{p} = (1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ için hesaplayın.
:::
