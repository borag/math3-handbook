---
title: Çözümler
source: content/G17-geometric-group-theory/09-cat-zero-spaces/solutions.md
source_hash: "b2c1e8b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:catz-opening
1. $p$, uzunluğu $4$ olan bacağın ucu olsun. Öbür iki uç arasındaki uzaklık $2$'dir ve bunların orta noktası iç köşedir. Bu yüzden kenarortay $4$'tür. Karşılaştırma üçgeninin kenarları $5, 5, 2$, kenarortayı da $\sqrt{25 - 1} = 4.899$'dur.
2. $b, c$ öbür iki kenar ise @eq:catz-stewart eşitliğinden $\frac{b^2 + c^2}{2} - \frac{a^2}{4} = \frac{a^2}{4}$, yani $b^2 + c^2 = a^2$ elde edilir. Bunlar, $p$'de dik açısı olan üçgenlerdir.
:::

::: answer chk:catz-definition
1. İki tarafın farkı, @prop:catz-examples ispatındaki gibi $a = d(p, o)$ ve $c = d(y, o) \leq d(x, o)$ olmak üzere $2ac$'dir. Bu fark ancak ve ancak $p = o$ veya $y = o$ ise, yani $p \in [x, y]$ ise veya $y \in [p, x]$ ise $0$'dır. $x$ ile $y$'nin yerlerini değiştirirsek $x \in [p, y]$ durumu eklenir. Demek ki eşitlik ancak ve ancak üç nokta bir jeodezik üzerinde ise vardır.
2. @eq:catz-cn gereğince $d(p, m)^2 \leq 1.21 - 1 = 0.21$, bu yüzden $d(p, m) \leq 0.458$ olur. Düzlemde bu değer alınır.
:::

::: answer chk:catz-centres
1. Dört köşenin merkezi karenin merkezidir ve yarıçap köşegenin yarısıdır. Tripodda en büyük uzaklık $5$'tir ve $2$ ile $3$ uzunluğundaki bacakların uçları arasındadır. Bunların orta noktası $3$ uzunluğundaki bacağın üzerinde, iç köşeden $0.5$ uzaklıktadır. $1$ uzunluğundaki bacağın ucunun bu noktaya uzaklığı $1.5$'tir. Demek ki bu nokta merkezdir ve yarıçap $2.5$'tir.
2. $x$'ten $C$'nin herhangi bir noktasına giden yol $C$ ile ilk kez hep aynı noktada karşılaşır ve bu nokta $\pi(x)$'tir. $y \in C$ için $d(x, y) = d(x, \pi(x)) + d(\pi(x), y)$ olur. Bu toplamın karesi, karelerin toplamına yalnız $y = \pi(x)$ için eşittir, çünkü $x \neq \pi(x)$'tir.
:::

::: answer chk:catz-link
1. Bir köşede üç üçgen buluşur, bu yüzden link, uzunluğu $3 \cdot \frac\pi3 = \pi$ olan bir ilmektir. Başka üçgenler için dört açı toplamı birlikte $4\pi$ eder ve dört köşe vardır. Bu yüzden en az bir köşenin linkinin uzunluğu en çok $\pi$'dir, bu da $2\pi$'den küçüktür.
2. $taTAA$ kelimesinin köşeleri $t^+a^-$, $a^+t^+$, $t^-a^+$, $a^-a^+$ ve $a^-t^-$'dir. $a^-, a^+, t^+, a^-$ ilmeğinin üç ayrıtı vardır. Düzgün beşgenin her açısı $\frac{3\pi}{5}$'tir, bu yüzden uzunluk $\frac{9\pi}{5} < 2\pi$ olur.
:::

::: answer chk:catz-isometries
1. Dönme için $\ell(g) = 0$ ve $\operatorname{Min}(g) = \{ 0 \}$ olur. Vida hareketi, $z$ eksenine uzaklığı $\rho$ olan bir noktayı $\sqrt{2\rho^2 + 1}$ kadar hareket ettirir. Bu yüzden $\ell(g) = 1$'dir ve $\operatorname{Min}(g)$, $z$ eksenidir.
2. Hayır. $d((z, t), g(z, t))^2 = d(z, z + 1)^2 + 1$ olur. @ex:catz-isometries, madde 3 gereğince en büyük alt sınır $1$'dir. Hiçbir nokta bu değeri almaz, çünkü $z \mapsto z + 1$ dönüşümünün sabit noktası yoktur.
:::

::: answer chk:catz-strips
1. $c'$, $c$'ye paralel olsun. $T \times \mathbb{R}$'deki jeodezikler biriciktir, bu yüzden bir doğrunun her iki koordinatının da hızı sabittir (@prop:catz-examples, @prop:catz-geodesics). Demek ki $c'(t)$'nin ikinci koordinatı $t$'nin afin bir fonksiyonudur. Sınırlıdır, bu yüzden sabittir. O zaman birinci koordinat, $T$'de $c$'nin yakınında kalan bir doğrudur. Bir ağaçta iki paralel doğrunun görüntüsü aynıdır. Demek ki paralel doğrular $s \in \mathbb{R}$ olmak üzere $c \times \{ s \}$ kümeleridir ve $X_c$, $c \times \mathbb{R}$ düzlemidir.
2. $g = h$ için $\operatorname{Min}(h)$ kümesi bir doğrudur. Bu yüzden $Y$ bir noktadır, $h' = \mathrm{id}$ ve $\tau(h) = 1$ olur. $h^2$ karesi $2$ kadar ötelemedir, bu yüzden $\operatorname{Min}(h^2)$ bütün düzlemdir ve $Y = \mathbb{R}$ olur. Burada $h'(y) = -y$ ve $\tau(h) = 1$'dir.
:::

::: answer chk:catz-torus
1. $\tau$'nun çekirdeği sonludur. $A$ burulmasız olduğundan çekirdek aşikârdır.
2. Grup $\mathbb{H}^2$ üzerinde geometrik olarak etki eder. @cor:catz-flat-planes gereğince bir $\mathbb{Z}^2$ alt grubu, $\mathbb{H}^2$'nin $E^2$'ye izometrik bir alt kümesini verirdi. Ama $\mathbb{H}^2$ pozitif genişlikte hiçbir düz şerit içermez. Başka bir gerekçe @cor:hypg-no-plane ile verilir.
3. Teorem gereğince $E^m$, $E^n$'ye izometrik bir alt küme içerir, bu yüzden $n \leq m$ olur.
:::

::: answer chk:catz-groups
1. Birincisi mümkündür. $\mathbb{R}$ üzerinde etki eden sonsuz dihedral grupta $t \mapsto t + 1$ ötelemesi, $t \mapsto -t$ aracılığıyla tersine eşleniktir. İkincisi mümkün değildir. $\ell(g) = \ell(g^3) = 3\ell(g)$ eşitliğinden $\ell(g) = 0$ elde ederdik, ama @prop:catz-geometric gereğince $\ell(g) > 0$'dır.
2. Grup $\langle a, t \rangle \cong \mathbb{Z}^2$ alt grubunu içerir ve hiperbolik bir grubun böyle bir alt grubu yoktur (@cor:hypg-no-plane).
:::

::: answer chk:catz-computing
1. Üç köşenin her biri $a$'nın sonunu başlangıcına birleştirir. Bu yüzden çizgenin iki köşesi ve bunların arasında $\frac\pi3$ uzunluğunda üç ayrıtı vardır. En kısa ilmeğin iki ayrıtı vardır ve uzunluğu $\frac{2\pi}{3}$'tür.
2. $0$'a en uzak nokta $1$'dir, bu yüzden $x_2 = \frac12$ olur. Şimdi her iki nokta da eşit uzaklıktadır. $0$'ı alırsak $x_3 = \frac12 - \frac13 \cdot \frac12 = \frac13$ olur. Buna en uzak nokta $1$'dir ve $x_4 = \frac13 + \frac14 \cdot \frac23 = \frac12$ olur. $1$'i alırsak $x_3 = \frac23$ ve yine $x_4 = \frac12$ olur.
:::

## Alıştırmalar

::: solution exr:catz-tripod
Uçların birbirine uzaklıkları $3$, $4$ ve $5$'tir. $o$ iç köşe olsun.

- $1$ uzunluğundaki bacağın ucundan: $5$ uzunluğundaki kenarın orta noktası, $3$ uzunluğundaki bacağın üzerinde $o$'dan $0.5$ uzaklıktadır. Kenarortay $1.5$'tir. Düzlemde $\sqrt{\frac{9 + 16}{2} - \frac{25}{4}} = 2.5$'tir.
- $2$ uzunluğundaki bacağın ucundan: $4$ uzunluğundaki kenarın orta noktası, $3$ uzunluğundaki bacağın üzerinde $o$'dan $1$ uzaklıktadır. Kenarortay $3$'tür. Düzlemde $\sqrt{\frac{9 + 25}{2} - \frac{16}{4}} = \sqrt{13} = 3.606$'dır.
- $3$ uzunluğundaki bacağın ucundan: $3$ uzunluğundaki kenarın orta noktası, $2$ uzunluğundaki bacağın üzerinde $o$'dan $0.5$ uzaklıktadır. Kenarortay $3.5$'tir. Düzlemde $\sqrt{\frac{16 + 25}{2} - \frac94} = \sqrt{18.25} = 4.272$'dir.

Tripodun her kenarortayı daha kısadır.
:::

::: solution exr:catz-circle
$x$ ve $y$ karşılıklı noktalar, $m$ ve $p$ de bunların arasındaki iki yayın orta noktaları olsun. Her iki yay da $\frac L2$ uzunluğunda jeodeziktir ve $m$ bunlardan birinin orta noktasıdır. $d(p, x) = d(p, y) = \frac L4$ olur. Bu yüzden @eq:catz-cn eşitsizliğinin sağ tarafı $\frac{L^2}{16} - \frac14 \cdot \frac{L^2}{4} = 0$'dır, ama $d(p, m) = \frac L2$'dir.
:::

::: solution exr:catz-max-norm
$(0, 0)$ ile $(2, 0)$'ın bir $(u, s)$ orta noktası $\max(|u|, |s|) \leq 1$ ve $\max(|2 - u|, |s|) \leq 1$ eşitsizliklerini sağlar. Bu yüzden $u = 1$ ve $|s| \leq 1$ olur ve bu noktaların hepsi orta noktadır. $(0, 0)$'dan $(1, s)$'ye ve oradan $(2, 0)$'a giden iki doğru parçası, $|s| \leq 1$ olan her $s$ için bir jeodezik oluşturur. Demek ki iki nokta arasındaki jeodezikler biricik değildir ve @prop:catz-geodesics gereğince uzay CAT(0) değildir.
:::

::: solution exr:catz-tree-lengths
$a$ elemanı $a^n$ köşelerini bir doğru boyunca, her birini bir sonrakine hareket ettirir. Bu yüzden @prop:catz-axis gereğince $\ell(a) = 1$'dir ve bu doğru eksendir.

$ab$ elemanının ekseni $\dots, b^{-1}, 1, a, ab, aba, abab, \dots$ köşelerinden geçer. Eleman $1$'i $ab$'ye götürür, bu yüzden $\ell(ab) = 2$ olur.

$aba^{-1}$ elemanı $b$'ye eşleniktir. @eq:catz-conjugate gereğince $\ell(aba^{-1}) = \ell(b) = 1$ olur ve eksen, $b$'nin ekseninin $a$ altındaki görüntüsüdür. $n \in \mathbb{Z}$ olmak üzere $ab^n$ köşelerinden geçer.
:::

::: solution exr:catz-convex-subset
$C \subseteq X$ dışbükey olsun. $x, y \in C$ için $X$'in $[x, y]$ jeodeziği $C$'nin içindedir. Bu yüzden $C$ jeodezik bir uzaydır ve üçgenleri, aynı uzaklıklara ve aynı karşılaştırma üçgenlerine sahip $X$ üçgenleridir. Demek ki bu üçgenler incedir.

Düzlemden $r$ yarıçaplı bir açık disk çıkarılınca kalan uzay bir CAT(0) uzayı değildir. $x$ ve $y$ sınır çemberinin karşılıklı noktaları olsun. $x$'ten $y$'ye diskin dışından giden her yolun uzunluğu en az $\pi r$'dir, çünkü kapalı diske giden en yakın nokta dönüşümü bir yolu uzatmaz. Her iki yarım çemberin de uzunluğu budur. Demek ki $x$'ten $y$'ye iki jeodezik vardır.
:::

::: solution exr:catz-limit
$a_n = d(x, g^nx)$ olsun. O zaman $a_{n+k} \leq a_n + a_k$ olur, çünkü $d(g^nx, g^{n+k}x) = a_k$'dir. $k \geq 1$ sayısını sabit tutalım ve $0 \leq r < k$ olmak üzere $n = qk + r$ yazalım. O zaman $a_n \leq qa_k + a_r$ olur. $n$'ye bölelim ve $n \to \infty$ alalım. $\frac{a_n}{n}$ sayılarının hiçbir yığılma noktasının $\frac{a_k}{k}$'den büyük olmadığını görürüz. Bu her $k$ için geçerlidir, bu yüzden $L = \inf_k \frac{a_k}{k}$ limiti vardır.

*$L \leq \ell(g)$.* $y \in X$ için $d(y, g^ny)$ ile $a_n$ sayılarının farkı en çok $2d(x, y)$'dir. Bu yüzden $y$ aynı $L$ limitini verir ve $L \leq d(y, gy)$ olur. $y$ üzerinden en büyük alt sınırı alalım.

*$\ell(g) \leq L$.* $m$, $[x, gx]$'in orta noktası olsun. O zaman $gm$, $[gx, g^2x]$'in orta noktasıdır. İki jeodeziğin $gx$ ucu ortaktır, bu yüzden @eq:catz-convex eşitsizliğinden $d(m, gm) \leq \frac12 d(x, g^2x)$ elde edilir. Demek ki her $x$ için $\ell(g) \leq \frac12 d(x, g^2x)$, dolayısıyla $\ell(g) \leq \frac12 \ell(g^2)$ olur. Tümevarımla şunu elde ederiz:
$$ \ell(g) \leq 2^{-k}\ell(g^{2^k}) \leq 2^{-k}d(x, g^{2^k}x) . $$
Sağ taraf $k \to \infty$ için $L$'ye yakınsar.
:::

::: solution exr:catz-convex-distance
$w$, $[x, y']$ köşegeninin $t$ oranındaki noktası olsun. $[x, y]$ ve $[x, y']$ jeodezikleri aynı noktada başlar, bu yüzden @prop:catz-geodesics ispatının ilk kısmı gereğince $d(z, w) \leq t\,d(y, y')$ olur. $[x, y']$ ve $[x', y']$ jeodezikleri aynı noktada biter. Ters yönde izlenince $d(w, z') \leq (1 - t)\,d(x, x')$ verirler. İki eşitsizliğin toplamı @eq:catz-convex eşitsizliğidir.

Şimdi $x, y \in X$ olsun, $z$, $[x, y]$'nin $t$ oranındaki noktası olsun ve $\epsilon > 0$ olsun. $C$'ye uzaklık için $d(\cdot, C)$ yazalım. $d(x, x') \leq d(x, C) + \epsilon$ ve $d(y, y') \leq d(y, C) + \epsilon$ olacak şekilde $x', y' \in C$ seçelim. $[x', y']$'nün $t$ oranındaki $z'$ noktası $C$'nin içindedir. Bu yüzden şu elde edilir:
$$ d(z, C) \leq d(z, z') \leq (1 - t)\,d(x, C) + t\,d(y, C) + \epsilon . $$
Bu her $\epsilon > 0$ için geçerlidir.
:::

::: solution exr:catz-genus-two
Birinci kelime $p = aba^{-1}$, üçüncü kelime $q = cdc^{-1}$ verir. Üç kareyi $p$ ve $q$ boyunca yapıştıralım. Sonuç, kelimesi şu olan bir sekizgendir:
$$ aba^{-1}b^{-1}cdc^{-1}d^{-1} . $$
@prop:svk-surfaces gereğince bu, cinsi $2$ olan yüzeydir ve sekizgenin bütün köşeleri bir nokta olur. $p$ ve $q$'nun dört ucu da sekizgenin köşeleridir, bu yüzden yüzeyin tek bir köşesi vardır. Üç karenin orada $12$ köşesi vardır. Demek ki link, uzunluğu $12 \cdot \frac\pi2 = 6\pi$ olan tek bir ilmektir.

Cinsi $g$ olan kapalı bir yüzeyin $F$ karesi, $V$ köşesi ve $E = 2F$ ayrıtı olsun. O zaman $V - E + F = V - F = 2 - 2g$ olur. Her köşede en az beş kare buluşuyorsa $4F \geq 5V$'dir. Bu yüzden $4(V + 2g - 2) \geq 5V$, yani $V \leq 8(g - 1)$ olur. Cins $2$ için en çok $8$ köşe vardır.

Bu sayıya ulaşılır. Cins $2$ için on kareyi $abcd$, $AeCf$, $ghij$, $kHIl$, $mnop$, $FLqr$, $RMNs$, $OtGD$, $PEJT$ ve $KBSQ$ kelimeleri boyunca yapıştıralım; burada büyük harf, küçük harfin tersidir. $8$ köşe vardır ve her birinde beş kare bulunur. $g - 1$ yapraklı bağlantılı bir örtü, cinsi $g$ olan ve $8(g - 1)$ köşesi bulunan bir yüzeydir.
:::

::: solution exr:catz-two-trees
$F$'nin $T$ üzerindeki etkisi geometriktir. $FK = T$ olan kompakt $K$ için $K \times K$ kümesi kompakttır ve görüntüleri $T \times T$'yi örter. $T \times T$'nin bir yuvarı, yuvarların bir $B \times B'$ çarpımının içindedir. $(u, v)$, $B \times B'$ kümesini onunla kesişen bir kümeye götürüyorsa $uB \cap B \neq \emptyset$ ve $vB' \cap B' \neq \emptyset$ olur. Bu yalnızca sonlu sayıda $(u, v)$ ikilisi için geçerlidir.

Böyle bir alt grup ancak ve ancak $c$ ve $c'$, $w, w' \in F$ elemanlarının eksenleri ise vardır.

- Eksen iseler $\langle w \rangle \times \langle w' \rangle \cong \mathbb{Z}^2$, $c \times c'$ üzerinde iki yöndeki ötelemelerle etki eder. Bölüm bir simittir.
- $A$, $c \times c'$ üzerinde kompakt bir bölümle etki etsin ve $U$, $A$'nın birinci çarpana izdüşümü olsun. Her $u \in U$, $c$'yi kendisine götürür ve $U$'nun $c$ üzerinde kompakt bir bölümü vardır. Bu yüzden $U$ bir $u \neq 1$ içerir. $F$, $T$ üzerinde serbest olarak etki ettiğinden $u$'nun $c$ üzerinde sabit noktası yoktur. Demek ki $u$, $c$'nin bir yansıması değil, bir ötelemesidir ve $c$, $u$'nun eksenidir. Aynısı $c'$ için de geçerlidir.

$F$ grubu sayılabilirdir, bu yüzden yalnızca sayılabilir çoklukta doğru eksendir. Ama $1$ köşesinden geçen sayılamaz çoklukta doğru vardır. Demek ki $c \times c'$ düzlemlerinin çoğu hiçbir $\mathbb{Z}^2$ alt grubuna ait değildir.
:::

::: solution exr:catz-central
$G$, $X$ CAT(0) uzayı üzerinde geometrik olarak etki etsin. @prop:catz-geometric gereğince $z$ hiperboliktir. Bütün $g \in G$ elemanları $z$ ile değişmelidir. @cor:catz-min gereğince $\operatorname{Min}(z) = Y \times \mathbb{R}$ olur ve bütün $g \in G$ için $g(y, t) = (g'(y), t + \tau(g))$ olur. Demek ki $\tau \colon G \to \mathbb{R}$, $\tau(z) = \ell(z) > 0$ olan bir homomorfizmadır.

$G$ grubu sonlu üreteçlidir, bu yüzden $\tau(G)$, $\mathbb{R}$'nin sonlu üreteçli bir alt grubudur. Burulmasızdır, bu yüzden $\mathbb{Z}^m$'ye izomorftur (@thm:fab-structure). $\tau(z)$'nin $m$ koordinatından biri $0$ değildir. Bu koordinat, $k = \varphi(z) \neq 0$ olan bir $\varphi \colon G \to \mathbb{Z}$ homomorfizmasıdır.

$N$, $\varphi$'nin çekirdeği ve $H = \varphi^{-1}(k\mathbb{Z})$ olsun. $H$'nin $G$'deki indeksi en çok $|k|$'dir. $h \in H$ ve $\varphi(h) = jk$ ise $hz^{-j} \in N$ olur. Ayrıca $N \cap \langle z \rangle = 1$'dir ve $z$, $N$ ile değişmelidir. Bu yüzden $H = N \times \langle z \rangle$ olur.

Heisenberg grubunda $z = [x, y]$ merkezdedir ve mertebesi sonsuzdur. $\mathbb{Z}$'ye giden her homomorfizma bir komütatörü $0$'a götürür. Demek ki bu grup bir CAT(0) grubu değildir.
:::

::: solution exr:catz-braids
*Sunum.* $B_3$'te $x = \sigma_1\sigma_2\sigma_1$ ve $y = \sigma_1\sigma_2$ olsun. O zaman şu elde edilir:
$$ y^3 = \sigma_1\sigma_2\sigma_1(\sigma_2\sigma_1\sigma_2) = \sigma_1\sigma_2\sigma_1(\sigma_1\sigma_2\sigma_1) = x^2 . $$
Tersine, $\langle x, y \mid x^2 = y^3 \rangle$ grubunda $\sigma_1 = y^{-1}x$ ve $\sigma_2 = x^{-1}y^2$ koyalım. O zaman $\sigma_1\sigma_2 = y$ ve $\sigma_1\sigma_2\sigma_1 = x$, ayrıca $\sigma_2\sigma_1\sigma_2 = x^{-1}y^2 \cdot y = x^{-1}x^2 = x$ olur. Demek ki iki dönüşüm de homomorfizmadır ve birbirinin tersidir.

*Kompleks.* Bir sıra hâlinde altı birim kare alalım ve ilkini sonuncusuna yapıştırarak uzunluğu $6$, genişliği $1$ olan bir bant elde edelim. Alt kenarını $3$ ayrıtlı bir çemberin çevresine iki kez, üst kenarını $2$ ayrıtlı bir çemberin çevresine üç kez dolayarak yapıştıralım. Sonuca $K$ diyelim. İki çemberin komşuluklarına uygulanan @thm:svk-van-kampen gereğince $\pi_1(K) = \langle x, y \mid x^2 = y^3 \rangle = B_3$ olur.

Alt çemberin bir köşesinde iki yatay uç ile iki dikey uç buluşur ve her yatay uç her dikey uca birleştirilmiştir. Üst çemberin bir köşesinde, aynı biçimde birleştirilmiş iki yatay ve üç dikey uç vardır. Linklerin bütün ayrıtlarının uzunluğu $\frac\pi2$'dir ve her birebir ilmekte bunlardan en az dört tane vardır. Bu yüzden $K$ link koşulunu sağlar. @cor:catz-complexes gereğince $B_3$, $\widetilde K$ CAT(0) uzayı üzerinde geometrik olarak etki eder.

*Çarpım.* $z = x^2 = y^3$ elemanı $x$ ve $y$ ile değişmelidir, bu yüzden merkezdedir. $K$'nin her noktası $6$ uzunluğunda kapalı bir yatay yol üzerindedir; bu yol bandı bir kez, ya da alt çemberi iki kez, ya da üst çemberi üç kez dolanır. Bütün bu yollar birbirine homotoptur. Bu yüzden $z$, $\widetilde K$'nin her noktasını $6$ uzunluğunda yatay bir yol boyunca hareket ettirir ve bütün $p$ için $d(p, zp) \leq 6$ olur. Bir bandın ortasındaki yatay doğru yerel bir jeodeziktir, bu yüzden @prop:catz-geodesics gereğince jeodezik bir doğrudur. @prop:catz-axis gereğince $\ell(z) = 6$ olur. Demek ki $\operatorname{Min}(z) = \widetilde K$'dir ve @cor:catz-min, $\widetilde K = Y \times \mathbb{R}$ verir; burada $\{ y \} \times \mathbb{R}$ doğruları yatay doğrulardır.

$\widetilde K$'nin her bandı $Y$'de $1$ uzunluğunda bir ayrıt, bir çemberin üzerindeki her doğru da bir köşe verir. Bu yüzden $Y$ bir çizgedir. Bir CAT(0) uzayıdır, bu yüzden büzülebilirdir ve büzülebilir bir çizge bir ağaçtır.
:::

::: solution exr:catz-solvable
$G$, $X$ CAT(0) uzayı üzerinde geometrik olarak etki etsin, $K$, $GK = X$ olan kompakt bir küme olsun ve sonlu indeksli değişmeli bir alt grubu olan bir gruba sanal değişmeli diyelim. Bu türden sonlu üreteçli bir grubun, @thm:wmet-finite-index ve @thm:fab-structure gereğince sonlu indeksli bir $\mathbb{Z}^n$ alt grubu vardır. $n$ sayısı onun rankıdır. [@bridsonhaefliger1999, Kısım II.7] kaynağını izliyoruz.

*1. Rank sınırlıdır.* $\mathbb{Z}^n \subseteq G$ olsun. @cor:catz-flat-planes gereğince $X$, $E^n$'ye izometrik bir küme içerir ve bu kümeyi orijini $K$'nin içinde olacak şekilde hareket ettirebiliriz. $2n$ tane $\pm e_i$ noktasının birbirine uzaklıkları en az $\sqrt2$'dir ve bu noktalar $n$'ye bağlı olmayan bir yuvarın içindedir. Bu yuvar kompakttır, bu yüzden $n$ sınırlıdır.

*2. Artan diziler.* $H_1 \subseteq H_2 \subseteq \dots$, $G$'nin sonlu üreteçli sanal değişmeli alt grupları olsun. Ranklar artar ve sınırlıdır, bu yüzden hepsinin $n$'ye eşit olduğunu varsayabiliriz. $A \cong \mathbb{Z}^n$'nin $H_1$'deki indeksi sonlu olsun. $A_i \cong \mathbb{Z}^n$'nin $H_i$'deki indeksi sonlu ise $A \cap A_i$'nin $A$'daki indeksi sonludur. Bu yüzden rankı $n$'dir ve $A_i$'deki indeksi sonludur. Dolayısıyla $A$'nın her $H_i$'deki indeksi sonludur. Bu indekslerin sınırlı olduğunu gösterelim. O zaman dizi durur.

$i$'yi sabit tutalım. $A$ alt grubunun $H_i$'de yalnızca sonlu sayıda eşleniği vardır. Bunların $N$ kesişimi $H_i$'de normaldir ve indeksi sonludur. @thm:catz-flat-torus gereğince $a \in N$ için $\operatorname{Min}(a)$ kümelerinin $M$ kesişimi $Y \times E^n$'dir ve $N$, $E^n$ üzerinde bir kafes olarak etki eder. ($n = 0$ için $M = Y = X$ olsun.) @eq:catz-conjugate gereğince her $h \in H_i$, $M$'yi kendisine götürür. $\{ y \} \times E^n$ kümesi, $N$'nin kendi içindeki bir yörüngesini içeren en küçük dışbükey kümedir ve $h$, $N$'nin yörüngelerini $N$'nin yörüngelerine götürür. Bu yüzden $h$, $\{ y \} \times E^n$ kümelerini birbirine götürür ve $H_i$, bu kümelerin $Y$ uzayı üzerinde izometrilerle etki eder. $N$ alt grubu $Y$'nin her noktasını sabit bırakır, bu yüzden sonlu $H_i/N$ grubu etki eder. @thm:catz-fixed-point gereğince bu grup bir $y$'yi sabit bırakır. Demek ki $H_i$, $\Phi = \{ y \} \times E^n$ düz uzayını korur.

Her $a \in A$, $\Phi$'nin ötelemelerinden oluşan $N$ kafesiyle değişmelidir. Bu yüzden $a$'nın $\Phi$ üzerindeki doğrusal kısmı bir tabanı sabit bırakır ve $a$, uzunluğu $\ell(a)$ olan bir vektörle ötelemedir (@prop:catz-axis). $a_1, \dots, a_n$, $A$'nın bir tabanı ve $D = \ell(a_1) + \dots + \ell(a_n)$ olsun. $p \in \Phi$ olsun. $\Phi$'nin her noktasının $Ap$ yörüngesine uzaklığı en çok $D$'dir. Bu yüzden her $h \in H_i$ için $d(p, a^{-1}hp) \leq D$ olan bir $a \in A$ vardır. Dolayısıyla her $Ah$ yan kümesi, $p$'yi en çok $D$ kadar hareket ettiren bir eleman içerir. $D$ sayısı $i$'ye bağlı değildir. $p \in K$ için $d(p, gp) \leq D$ olan $g \in G$ elemanlarının sayısı en çok bir $C$ sabitidir, çünkü etki geometriktir. Her $p \in X$, $q \in K$ olmak üzere $gq$ biçimindedir, bu yüzden aynı $C$ onun için de geçerlidir. Demek ki $A$'nın $H_i$'deki indeksi en çok $C$'dir.

*3. Bir sonuç.* $S \subseteq G$, bütün sonlu üreteçli alt grupları sanal değişmeli olan bir alt grup olsun. $G$ grubu sayılabilirdir, bu yüzden $S$, sonlu üreteçli alt grupların artan bir dizisinin birleşimidir. Dizi durur, bu yüzden $S$'nin kendisi sonlu üreteçli ve sanal değişmelidir. Özel olarak $G$'nin bütün sanal değişmeli alt grupları sonlu üreteçlidir ve adım 2 onlar için de geçerlidir.

*4. Çözülebilir gruplar.* $S$'nin türetilmiş uzunluğu üzerinde tümevarım kullanıyoruz. Aşikâr grup için iddia açıktır. Adım 3 gereğince $S$'nin sonlu üreteçli olduğunu varsayabiliriz. Tümevarım gereğince $S'$ komütatör alt grubu sonlu üreteçli ve sanal değişmelidir. $\mathbb{Z}^n$'nin $S'$'deki indeksi $k$ olsun ve $A$, $S'$'de indeksi $k$ olan bütün alt grupların kesişimi olsun. Bunlar sonlu sayıdadır (@lem:wmet-finitely-many). Bu yüzden $A \cong \mathbb{Z}^n$'nin $S'$'deki indeksi sonludur ve $S'$'nin her otomorfizması $A$'yı kendisine götürür. Demek ki $A$, $S$'de normaldir.

$s \in S$ ve $a \in A$ için, @thm:catz-flat-torus içindeki $\tau(A)$ kafesiyle $\ell(sas^{-1}) = \ell(a) = |\tau(a)|$ olur. $A$'nın yalnızca sonlu sayıda elemanının öteleme uzunluğu verilen bir değere eşittir. Bu yüzden eşlenik alma, $A$'nın bir tabanını yalnızca sonlu sayıda başka tabana götürür ve $A$'nın $S$'deki $S_0$ merkezleyeninin indeksi sonludur. Adım 2'deki gibi $S_0$, $Y \times E^n$'yi kendisine götürür ve $\{ y \} \times E^n$ kümelerinin yerlerini kendi aralarında değiştirir. $\{ y' \} \times E^n$ içinde $(y, w)$'ye en yakın nokta $(y', w)$'dir. Bu yüzden her $s \in S_0$, $E^n$ üzerinde bütün $y$ için aynı biçimde etki eder ve bu dönüşüm bir ötelemedir, çünkü bir kafesle değişmelidir. $A$ üzerinde birebir olan bir $S_0 \to \mathbb{R}^n$ homomorfizması elde ederiz. $S_0'$ komütatör alt grubu bunun çekirdeğinin içindedir, bu yüzden $S_0' \cap A = 1$ olur. Ama $S_0' \subseteq S'$'dir ve $A$'nın $S'$'deki indeksi sonludur. Demek ki $S_0'$ sonludur.

$x, s \in S_0$ için $sxs^{-1} \in S_0'x$ olur. Bu yüzden $x$'in $S_0$'da yalnızca sonlu sayıda eşleniği vardır ve merkezleyeninin indeksi sonludur. $S_0$ grubu sonlu üreteçlidir (@thm:wmet-finite-index) ve merkezi, sonlu sayıda üretecin merkezleyenlerinin kesişimidir. Demek ki merkez, $S_0$'da ve $S$'de sonlu indeksli değişmeli bir alt gruptur.
:::

::: solution exr:catz-random-centre
`examples/G17/catzero` içindeki `centre.go` dosyasında her iki uzay da vardır ve `TestCentre` testi bu sayıları hesaplar.

| Uzay | Çevrel yarıçap | En büyük uzaklığın yarısı |
|---|---|---|
| rastgele ağaç | $15$ | $15$ |
| $\mathbb{H}^2$ | $2.998$ | $2.996$ |

Ağaçta iki sayı, Kısım 9.9'da gösterildiği gibi eşittir. $\mathbb{H}^2$'de $x$ noktası, kenara yakın noktalar için $10\,000$ adımla @alg:catz-centre algoritmasından gelir ve $R(x) = 2.9981$'dir. Yarıçap en az, en büyük uzaklığın yarısı kadardır, bu da $2.9963$'tür. Demek ki çevrel yarıçap bu iki sayının arasındadır. $10^6$ adımla $R(x) = 2.9979$ olur.
:::

::: solution exr:catz-lean-cn
$p - x$ ve $p - y$ vektörleri için paralelkenar yasası iddianın kendisidir: toplamları $2(p - m)$, farkları $-(x - y)$'dir.

```lean
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] (p x y : E) :
    ‖p - midpoint ℝ x y‖ ^ 2 = ‖p - x‖ ^ 2 / 2 + ‖p - y‖ ^ 2 / 2 - ‖x - y‖ ^ 2 / 4 := by
  have h := parallelogram_law_with_norm ℝ (p - x) (p - y)
  have h1 : (p - x) + (p - y) = (2 : ℝ) • (p - midpoint ℝ x y) := by
    rw [midpoint_eq_smul_add, smul_sub, smul_smul]
    norm_num [two_smul]
    abel
  have h2 : (p - x) - (p - y) = -(x - y) := by abel
  rw [h1, h2, norm_smul, norm_neg, Real.norm_ofNat] at h
  linarith
```
:::
