---
title: Dönüşüm sınıfları grubu
source: content/G17-geometric-group-theory/10-mapping-class-groups/03-mcgs-definition.md
source_hash: "b55c299f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:mcgs-group (Dönüşüm sınıfları grubu)
Bir yüzeyin **dönüşüm sınıfları grubu** (mapping class group) $\operatorname{Mod}(S)$, şu koşulları sağlayan $f \colon S \to S$ homeomorfizmalarının izotopi sınıflarının grubudur: yönlendirmeyi korurlar, $\partial S$'nin her noktasını sabit bırakırlar ve $P$'yi $P$'ye gönderirler. İzotopiler bu türden dönüşümler içinde ilerler. $\operatorname{PMod}(S)$, her işaretli noktayı sabit bırakan sınıfların alt grubudur.
:::

$f$'nin sınıfı için de $f$ yazarız. $f$'den $f'$'ye bir izotopi $f(a)$'yı $f'(a)$'ya taşır. Bu yüzden grup, eğrilerin izotopi sınıfları üzerinde etki eder ve $i(f(a), f(b)) = i(a, b)$ olur.

::: lemma lem:mcgs-alexander (Alexander hilesi) {lean="none: not in Mathlib"}
$D$, işaretli noktası olmayan ya da işaretli noktası $0$ olan, düzlemdeki birim disk olsun. O zaman $\operatorname{Mod}(D) = 1$ olur.
:::

::: proof
$f$ sınırı, ikinci durumda ayrıca $0$'ı sabit bıraksın. $0 \leq s < 1$ için, $f_s(x) = (1 - s) f(\frac{x}{1 - s})$ olsun, eğer $|x| \leq 1 - s$ ise; ve $f_s(x) = x$ olsun, eğer $|x| \geq 1 - s$ ise. $f_1 = \mathrm{id}$ olsun. Her $f_s$ aynı türden bir homeomorfizmadır. Aile $s = 1$'de süreklidir, çünkü $|f_s(x) - x| \leq 2(1 - s)$.
:::

Alexander'ın hilesi [@alexander1923] bütün hareketi küçük bir diskin içine büzer. Onun yardımıyla başka yüzeylerdeki sınıfları yayların görüntülerinden tanırız.

::: lemma lem:mcgs-arcs (Yaylar belirler) {lean="none: not in Mathlib"}
$e_1, \dots, e_k$, $S \setminus P$ içinde, uçları $\partial S$'de olan gömülü yaylar olsun. Ortak uçları olabilir ama başka hiçbir ortak noktaları yoktur. $S$'yi, her birinde en çok bir işaretli nokta bulunan disklere kestiklerini varsayalım. $f$, @def:mcgs-group içindeki gibi bir homeomorfizma olsun. Her $f(e_j)$, $S \setminus P$ içinde uçlar sabit kalarak $e_j$'ye homotop ise $f$ özdeşliğe izotoptur.
:::

::: proof
@thm:mcgs-homotopy-isotopy gereğince $f$'yi bir izotopiyle, $f(e_1) = e_1$ olacak biçimde değiştirebiliriz. $f$'nin $e_1$'in her noktasını sabit bırakmasını da sağlayabiliriz. $S$'yi $e_1$ boyunca kesin. $j \geq 2$ için $f(e_j)$ ile $e_j$'nin kesilmiş yüzeyde de homotop olduğunu gösterelim. $S \setminus P$'nin evrensel örtüsünde $e_j$ ile $f(e_j)$'nin, ilk noktası aynı olan yükseltmelerini alın. Bunların son noktaları da aynıdır ve $e_1$'in yükseltmelerini kesmezler. Aynı tarafta başlarlar, çünkü $f$, $e_1$'i sabit bırakır ve yönlendirmeyi korur. Bu yüzden evrensel örtünün bu yükseltmeler boyunca kesilmesiyle oluşan parçalardan aynı parçada bulunurlar. Bu parça basit bağlantılıdır ve kesilmiş yüzeyin bir parçasını örter. Şimdi aynı akıl yürütmeyi $e_2$ ile yineleriz ve böyle devam ederiz. Sonunda $f$ bütün yayları sabit bırakır ve @lem:mcgs-alexander disklerin her birine uygulanır.
:::

::: proposition prop:mcgs-annulus (Dairesel halka) {lean="none: not in Mathlib"}
$\operatorname{Mod}(A)$ sonsuz devirlidir ve @eq:mcgs-model-twist ile verilen $T$ burgusu onu üretir.
:::

::: proof
$f$, $\partial A$'yı sabit bıraksın. $f$'nin $\mathbb{R} \times [0, 1]$ şeridine, $F(x, 0) = (x, 0)$ koşulunu sağlayan yalnız bir $F$ yükseltmesi vardır. Üst doğruda, bir $n = n(f)$ tam sayısı ile $F(x, 1) = (x + n, 1)$ olur ve bu tam sayı izotopiler altında değişmez. $n(fg) = n(f) + n(g)$ ve $n(T) = 1$ olur. $n(f) = 0$ olsun ve $e = \{ 0 \} \times [0, 1]$ olsun. $F(e)$ yükseltmesinin uçları $e$'ninkilerle aynıdır. Şeritte $F(e)$'nin her noktasını bir doğru parçası boyunca $e$'ye taşıyabiliriz, bu yüzden $f(e)$ ile $e$ uçlar sabit kalarak homotoptur. Bu yalnızca bir homotopidir, ama $e$, $A$'yı keserek bir diske dönüştürür ve @lem:mcgs-arcs gereğince $f$ özdeşliğe izotoptur. Demek ki $n$, $\mathbb{Z}$'ye bir izomorfizmadır.
:::

::: theorem thm:mcgs-torus (Simit) {lean="none: not in Mathlib"}
$H_1(\mathbb{T}) = \mathbb{Z}^2$ üzerindeki etki, $\operatorname{Mod}(\mathbb{T})$'den ve $\operatorname{Mod}(\mathbb{T}, 0)$'dan $\mathrm{SL}(2, \mathbb{Z})$'ye izomorfizmalar verir. Burada $(\mathbb{T}, 0)$, işaretli noktası $0$ olan simittir.
:::

::: proof
Yönlendirmeyi koruyan bir homeomorfizma cebirsel kesişim sayılarını korur. @eq:mcgs-algebraic gereğince bunlar işaret farkıyla determinantlardır, bu yüzden $f_*$ matrisinin determinantı $1$'dir. Tersine, $M \in \mathrm{SL}(2, \mathbb{Z})$, $\mathbb{R}^2$'nin $M\mathbb{Z}^2 = \mathbb{Z}^2$ koşulunu sağlayan bir doğrusal dönüşümüdür. $\mathbb{T}$'nin, $0$'ı sabit bırakan ve $H_1$ üzerinde $M$ olarak etki eden bir homeomorfizmasını verir. Demek ki her iki dönüşüm de örtendir.

*İşaretli nokta olmadan birebirlik.* $f_* = 1$ olsun. @prop:mcgs-torus-curves gereğince $f(a)$ eğrisi $a$'ya izotoptur ve yönler uyuşur. Bu yüzden $f$'nin $a$'nın her noktasını sabit bıraktığını varsayabiliriz. $f$ yönlendirmeyi korur, bu yüzden $a$'nın taraflarını değiş tokuş etmez ve $\mathbb{T}$'nin $a$ boyunca kesilmesiyle oluşan dairesel halkanın, sınırı sabit bırakan bir homeomorfizmasını verir. @prop:mcgs-annulus gereğince bu homeomorfizma bir $T^n$ kuvvetine izotoptur. $b$ eğrisi dairesel halkayı bir kez geçer, bu yüzden $f_*(b) = b \pm na$ olur. Buradan $n = 0$ çıkar.

*İşaretli noktayla birebirlik.* $f(0) = 0$ ve $f_* = 1$ olsun. Birinci duruma göre $\mathbb{T}$'nin, $f$'den $\mathrm{id}$'ye bir $f_t$ izotopisi vardır. Bu izotopi $0$'ı hareket ettirebilir. O zaman $g_t(x) = f_t(x) - f_t(0)$, $f$'den $\mathrm{id}$'ye, $g_t(0) = 0$ koşulunu sağlayan bir izotopidir.
:::

Genel olarak, kapalı bir yüzeyin homotop homeomorfizmaları, Baer ve Epstein'ın teoremleri gereğince izotoptur [@epstein1966].

## Koordinat değişimi

Aynı türden bütün eğriler birbirine benzer, bu yüzden bir önermeyi bir eğri için kontrol etmek çoğu zaman yeterlidir.

::: proposition prop:mcgs-change (Koordinat değişimi) {lean="none: not in Mathlib"}
1. $S$'nin herhangi iki yönlendirilmiş ayırmayan $c, c'$ eğrisi için, $f(c) = c'$ koşulunu sağlayan bir $f \in \operatorname{PMod}(S)$ vardır.
2. $a, b$ bir kez kesişsin ve $a', b'$ bir kez kesişsin. O zaman bir $f \in \operatorname{PMod}(S)$ için $f(a) = a'$ ve $f(b) = b'$ olur.
3. $c, c'$ ayıran eğriler olsun; öyle ki $S$'nin $c$ boyunca ve $c'$ boyunca kesilmesiyle oluşan parçaların cinsleri aynı olsun ve bu parçalar aynı sınır çemberlerini ve aynı işaretli noktaları içersin. O zaman bir $f \in \operatorname{PMod}(S)$ için $f(c) = c'$ olur.
:::

::: proof
*Bir araç.* $X$ ve $Y$, cinsleri aynı olan kompakt, bağlantılı, yönlendirilmiş yüzeyler olsun. O zaman yönlendirmelere uyan her $\partial X \to \partial Y$ homeomorfizması, işaretli noktaların birebir örten bir eşlemesiyle birlikte, yönlendirmeyi koruyan bir $X \to Y$ homeomorfizmasına genişler. Bunu görmek için bütün çemberleri disklerle kapatın. @cor:cw-distinct-surfaces gereğince kapalı yüzeyler homeomorftur ve $S_g$'nin bir yansıması olduğu için yönlendirmeyi koruyabiliriz. Görüntü disklerini ve noktalarını verilenlere taşıyın. Her çemberin bir yakasında, çember üzerindeki dönüşümü düzeltin; çünkü bir çemberin, yönünü koruyan iki homeomorfizması izotoptur.

1. $S$'nin cinsi $g$ olsun ve $r$ sınır çemberi bulunsun. $c$ boyunca kesin. Kesilmiş yüzey bağlantılıdır, $r + 2$ çemberi vardır ve Euler karakteristiği hâlâ $2 - 2g - r$'dir. Bu yüzden cinsi $g - 1$'dir ve aynısı $c'$ için de geçerlidir. Aracı, yeni çemberlerin yapıştırmaya uyan ve $c$'nin sol tarafını $c'$'nin sol tarafına gönderen bir dönüşümüyle kullanın.
2. $a \cup b$'nin ince bir komşuluğu, bir delikli bir simittir. Euler karakteristiği $-1$'dir, bu yüzden $S$'nin geri kalanının cinsi $g - 1$'dir ve bir yeni çemberi vardır. $S$'yi $a \cup b$ boyunca kesersek yeni çember, kenarları $a, b, a^{-1}, b^{-1}$ olan bir karedir. $a$ ve $b$'ye $b \cdot a = 1$ olacak biçimde yönler verin, aynısını $a', b'$ için de yapın. Şimdi aracı, iki karenin kenarlara uyan dönüşümüyle kullanın.
3. Aracı her iki parça için kullanın.
:::

::: lemma lem:mcgs-partner (Verilen bir eğriyi kesen eğriler) {lean="none: not in Mathlib"}
1. Bir esas $a$ eğrisi için öyle bir $b$ eğrisi vardır ki $a$ ayırmıyorsa $i(a, b) = 1$, $a$ ayırıyorsa $i(a, b) = 2$ olur.
2. $a$ ve $b$, izotop olmayan ayrık esas eğriler olsun. O zaman $i(a, c) \geq 1$ ve $i(b, c) = 0$ koşullarını sağlayan bir $c$ eğrisi vardır.
:::

::: proof
1. $a$ ayırmıyorsa $a$'yı bir kez kesen bir $b$ eğrisi vardır ve $a \cdot b = \pm 1$, hiçbir izotopinin bu kesişimi kaldırmadığını gösterir. $a$ ayırsın ve $X$ parçalardan biri olsun. $X$'in cinsi pozitiftir ya da $a$ dışında en az iki sınır çemberi veya işaretli noktası vardır, çünkü $a$ esastır. Bu yüzden $X$'te, uçları $a$ üzerinde olan ve işaretli noktası olmayan bir disk kesip ayırmayan bir yay vardır. $a$'nın her bir tarafında bir tane olmak üzere böyle iki yay, iki kesişimi olan ve hiç ikigeni olmayan bir $b$ eğrisi oluşturur.
2. $S$'yi $b$ boyunca kesin ve $X$, $a$'yı içeren parça olsun. $X$'te $a$ eğrisi aşikâr değildir ve çevresel de değildir, çünkü ne $S$'de çevreseldir ne de $b$'ye izotoptur. Madde 1 gereğince $X$'te, $a$ ile sıkı olan ve onu kesen bir $c$ vardır. @lem:mcgs-tight-family sonrasında gördüğümüz gibi, $a$ ve $c$ $S$'de de sıkıdır.
:::

::: check chk:mcgs-definition
1. $-1$, simidin her eğrisini ona izotop bir eğriye gönderdiği hâlde, $-1 \in \mathrm{SL}(2, \mathbb{Z})$ neden özdeşliğin sınıfı değildir?
2. Homeomorfizma farkıyla, $S_4$'ün kaç tür esas ayıran eğrisi vardır?
:::
