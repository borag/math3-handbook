---
title: Düşük boyutlar
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/07-mnsr-low.md
source_hash: "6a2c68ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi $k$ değerleri için $\mathbb{R}^k$ tekil bir en küçükleyen koni içerir? Burada $k = 2$ ve $k = 3$ değerlerini eliyoruz. İlk araç, birbirine değen iki en küçükleyen kümenin karşılaştırılmasıdır.

## Birbirine değen iki en küçükleyen küme

::: proposition prop:mnsr-maximum-principle (Güçlü maksimum ilkesi) {lean="none: Mathlib has no sets of finite perimeter"}
$E \subset F$ kümeleri $U$ içinde en küçükleyen kümeler olsun ve $x \in U \cap \partial E \cap \partial F$ her iki küme için de regüler bir nokta olsun. O zaman $\partial E \cap B(x, r) = \partial F \cap B(x, r)$ olacak şekilde bir $r > 0$ vardır.
:::

::: proof
$E$ ve $F$ kümelerinin $x$ noktasındaki büyütmeleri $\{ y \cdot \nu_E(x) < 0 \} \subset \{ y \cdot \nu_F(x) < 0 \}$ yarı uzaylarıdır. Öyleyse iki normal aynı $\nu$ vektörüdür. Her iki kümenin $B(x, r)$ içinde $\nu$ vektörüne göre fazlalığı $r \to 0$ için $0$'a yakınsar. @thm:mnsr-epsilon gereğince öyle bir $Z$ silindiri vardır ki bunun içinde $E$ ve $F$, aynı $D$ diski üzerindeki iki pürüzsüz $u$ ve $v$ fonksiyonunun grafiklerinin altında kalan kısımlardır. Her ikisi de minimal yüzey denklemini çözer, $E \subset F$ olduğu için $u \le v$ olur ve merkezde $u = v$ olur (@fig:mnsr-touching). $n \ge 3$ için @thm:eql-comparison teoreminin 2. maddesi $D$ içinde $u = v$ verir. $n = 2$ için fonksiyonlar bir aralık üzerinde afindir ve $v - u \ge 0$ bir iç noktada $0$'dır, dolayısıyla yine $u = v$ olur.
:::

::: figure fig:mnsr-touching {fig=n20-mnsr-touching width=0.95}
(a) $x$ noktasında birbirine değen iki sınır, burada $E \subset F$. (b) İki fonksiyonun $v - u$ farkı. Bu fark negatif değildir ve bir iç noktada bir sıfırı vardır. Minimal yüzey denkleminin iki çözümü için bu, $v = u$ olmasını zorunlu kılar. Öyleyse (a) içindeki iki kümeden en az biri en küçükleyen değildir.
:::

@thm:eql-comparison için verilen ispat, $w = v - u$ fonksiyonunun $0$ mertebeli terimi olmayan bir doğrusal eliptik denklemi çözdüğünü gösterir ve sonra @thm:emx-strong teoremini kullanır. $x$ noktasında *her iki* kümenin de düzgünlüğüne ihtiyacımız vardır. $x$ bunlardan biri için tekilse ispat hiçbir şey söylemez. Miranda bu ilkeyi minimal sınırlar için [@miranda1971] çalışmasında inceledi.

Sınırın bütün parçaları için bundan ne çıkar? $M$, $\operatorname{reg}(E)$ kümesinin $x$ noktasını içeren bağlantılı bileşeni olsun. $M$'nin, $\operatorname{reg}(F)$ içinde bulunan ve yakınında $\partial E = \partial F$ olan noktalarının kümesi $M$ içinde açıktır. $\operatorname{sing}(F) \cap M = \emptyset$ ise bu küme $M$ içinde kapalıdır da, çünkü böyle noktaların bir limiti $\partial E \cap \partial F$ içindedir. Öyleyse bu durumda $M \subset \partial F$ olur. $n \le 3$ için bu koşul, @cor:mnsr-low gereğince her zaman sağlanır.

## Düzlemde ve uzayda koniler

::: proposition prop:mnsr-cones-low (Düşük boyutlarda en küçükleyen koniler) {lean="none: Mathlib has no sets of finite perimeter"}
$\mathbb{R}^2$ içindeki ve $\mathbb{R}^3$ içindeki her en küçükleyen koni bir yarı uzaydır.
:::

::: proof
$C$, $\mathbb{R}^n$ içinde bir en küçükleyen koni olsun. O zaman $\partial C \ne \{ 0 \}$ olur. Aksi hâlde bağlantılı $\mathbb{R}^n \setminus \{ 0 \}$ kümesi hiçbir sınır noktası içermez ve $C$ ya da tümleyeni sıfır ölçülü bir kümedir; bu, $0 \in \partial C$ olmasıyla çelişir.

*Düzlem.* @lem:mnsr-split gereğince $p \ne 0$ olan her $p \in \partial C$ noktası regülerdir. Öyleyse $\partial C$, $p$ yakınında pürüzsüz bir eğridir. Bu eğri $p$'den geçen ışını içerir, dolayısıyla $p$ yakınında bu ışındır. Demek ki $\partial C \cap \partial B(0, 1)$ kümesinin yığılma noktası yoktur. Bu küme kompakttır, dolayısıyla sonludur. Sınır $k \ge 1$ ışından oluşur ve $C$ bunların her birinin bir yanında bulunur. Öyleyse ışınların arasındaki dilimler sırayla $C$ içinde ve tümleyenin içinde bulunur ve $k$ çifttir. $k = 2$ ise ve ışınlar zıt yönlüyse $C$ bir yarı düzlemdir. Diğer bütün durumlarda dilimlerden birinin açısı $\theta < 180°$ olur. Bu dilimin $C$ içinde olduğunu varsayabiliriz, çünkü tümleyen de bir en küçükleyendir. Kısım 11.1'deki kesme, bu dilimin köşesinde uygulandığında bir rakiptir ve @eq:mnsr-saved gereğince çevreyi $s(\theta) \, t > 0$ kadar azaltır. Öyleyse $C$ en küçükleyen değildir.

*Uzay.* $p \in \partial C$ ve $p \ne 0$ olsun. $p$ noktasındaki bir büyütme konisi, $\mathbb{R}^2$ içindeki bir en küçükleyen $C'$ konisi ile $C' \times \mathbb{R}$ biçimindedir. Bu $C'$ konisi bir yarı düzlemdir, dolayısıyla @lem:mnsr-split gereğince $p$ regülerdir. Koordinatları $p = (|p|, 0, 0)$ olacak ve $p$ noktasındaki teğet düzlem $\{ t = 0 \}$ olacak şekilde seçin. $p$ yakınında sınır, minimal yüzey denkleminin pürüzsüz bir çözümünün $t = u(z_1, z_2)$ grafiğidir. $z = (|p|, 0)$ noktasında $\nabla u = 0$ olur ve denklem $u_{11} + u_{22} = 0$ verir. $\partial C$ kümesi homotetiler altında değişmezdir, dolayısıyla $u$ bu noktanın yakınında $1$. dereceden homojendir ve $\nabla u$ $0$. dereceden homojendir. Demek ki $p$'den geçen ışın üzerinde $\partial_1 \nabla u = 0$ olur, yani
$$ u_{11} = u_{12} = 0 , \qquad u_{22} = -u_{11} = 0 . $$ {#eq:mnsr-flat}
Öyleyse $u$'nun bütün ikinci türevleri bu noktada sıfırdır ve $\nu_C$'nin $\partial C$ boyunca türevi $p$ noktasında sıfır olur.

$p$ noktası keyfîydi. Öyleyse $\nu_C$, $\partial C \setminus \{ 0 \}$ yüzeyinin her bağlantılı $M$ bileşeni üzerinde sabittir. Yüzey, her $y$ noktasından geçen ışını içerir, dolayısıyla $y \cdot \nu_C(y) = 0$ olur. Demek ki $M$, $\nu^\perp$ düzleminin içindedir; burada $\nu$, $M$'nin sabit normalidir. $\nu^\perp \setminus \{ 0 \}$ içinde $M$ kümesi açıktır ve kapalıdır, çünkü $\partial C$ kapalıdır. Bir noktası çıkarılmış bir düzlem bağlantılıdır, dolayısıyla $M = \nu^\perp \setminus \{ 0 \}$ olur. $0$'dan geçen iki farklı düzlem bir doğru boyunca kesişir, ama iki bileşen ayrıktır. Öyleyse yalnız bir bileşen vardır, $\partial C$ bir düzlemdir ve $C$ bir yarı uzaydır.
:::

$\mathbb{R}^3$ içinde denklem eğri konileri dışlar. Daha yüksek boyutlarda eğri minimal koniler vardır. Bunların hangilerinin en küçükleyen olduğu, Bölüm 12'nin sorusudur.

::: corollary cor:mnsr-low (Düşük boyutlarda en küçükleyen kümeler) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, açık bir $U \subset \mathbb{R}^n$ kümesinde bir en küçükleyen küme olsun.

1. $n = 2$ ya da $n = 3$ ise $\operatorname{sing}(E) = \emptyset$ olur. $n = 4$ ise $\operatorname{sing}(E)$ kümesinin $U$ içinde yığılma noktası yoktur. $n \ge 5$ ise boyutu en çok $n - 4$'tür.
2. $U = \mathbb{R}^2$ ya da $U = \mathbb{R}^3$ ise $E$ bir yarı uzaydır ya da $E$ veya tümleyeni sıfır ölçülü bir kümedir.
3. Minimal yüzey denklemini çözen bir $u \in C^2(\mathbb{R}^2)$ fonksiyonu afindir.
:::

::: proof
@prop:mnsr-cones-low gereğince @thm:mnsr-dimension-reduction, $N = 4$ ile geçerlidir. Bu, 1. maddedir. 2. maddede $\partial E \ne \emptyset$ olsun. $E$'nin bir küçültmesi, @thm:mnsr-cones teoreminin 3. maddesi gereğince, sınırında $0$ bulunan bir en küçükleyen konidir. Öyleyse bu koni bir yarı uzaydır ve @cor:mnsr-regular-cone gereğince $E$ bir yarı uzaydır. 3. maddede $u$'nun grafiğinin altındaki bölge, @thm:mnsr-graph-minimizes gereğince $\mathbb{R}^3$ içinde bir en küçükleyendir. 2. madde gereğince bu bölgenin sınırı, yani grafik, bir düzlemdir.
:::

Madde 3, Bernstein'ın teoremidir [@bernstein1915]. Düzgünlükten bu teoreme giden yol Fleming'e aittir [@fleming1962]: *alanı en küçük olan ve bütün uzaya yayılan bir yüzey, çok uzaktan bakıldığında bir konidir*. Bu yöntem, her en küçükleyen koninin bir yarı uzay olduğu her $\mathbb{R}^n$ içinde işler. $\mathbb{R}^4$'ten $\mathbb{R}^7$'ye kadar olan uzaylar için henüz bir cevabımız yok. Bölüm 12 cevabı alanın ikinci varyasyonuyla bulur.

::: check chk:mnsr-low
1. $\{ 0 < x_2 < 1 \}$ şeridi $\{ x_2 < 1 \}$ yarı düzleminin içindedir ve sınırlar bir doğru üzerinde çakışır. Bu, @prop:mnsr-maximum-principle ile çelişir mi?
2. $\mathbb{R}^2$ için verilen ispatta ışınların sayısı neden çifttir?
3. @cor:mnsr-low, hangi $n$ değerleri için tek bir tekil noktası olan bir en küçükleyen kümenin var olma olasılığını açık bırakır?
:::
