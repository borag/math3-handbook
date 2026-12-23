---
title: "Çokgenleri ve çokyüzlüleri yapıştırmak"
source: content/G8-riemannian-geometry/10-space-forms/08-scc-hyperbolic.md
source_hash: "14c56936"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yapıştırma teoremi

$M_k^2$'de bir *dışbükey çokgen*, sonlu çoklukta yarı düzlemin, kompakt olan ve iç noktaları olan bir kesişimidir. $k > 0$ için ayrıca açık bir yarım kürenin içinde olmalıdır. $M_k^3$'te bir dışbükey çokyüzlü aynı biçimde tanımlanır.

::: theorem thm:scc-gluing (Yapıştırma)
1. $M_k^2$'de sonlu çoklukta dışbükey çokgen alın. Kenarlarını, aynı çokgene ait olabilen farklı kenarlardan oluşan çiftlere ayırın ve her çiftin iki kenarını bir izometriyle yapıştırın. Yapıştırılan köşelerin her sınıfındaki açıların toplamı $2\pi$ olsun. O zaman $X$ sonucu, eğriliği $k$ sabiti olan bir metriği bulunan kapalı bir yüzeydir. Her çokgen üzerinde bu, verilen metriktir. $X$'in birkaç bileşeni olabilir.
2. $M_k^3$'te sonlu çoklukta dışbükey çokyüzlü alın. Yüzlerini farklı yüzlerden oluşan çiftlere ayırın. $P$'nin $F$ yüzünü, onun eşi olan ve $P'$'ye ait olan $F'$ yüzüne, $M_k^3$'ün yönü koruyan bir izometrisiyle yapıştırın. Bu izometri $F$'yi $F'$'ye, $P$'yi ise $F'$'nün, $P'$'nün bulunmadığı tarafına götürür. Yapıştırılan ayrıtların her sınıfındaki dihedral açıların toplamı $2\pi$ olsun. O zaman $X$, eğriliği $k$ sabiti olan bir metriği bulunan, boyutu $3$ olan kapalı ve yönlendirilmiş bir manifolddur. Her çokyüzlü üzerinde bu, verilen metriktir.

$X$'in her bileşeni tamdır, dolayısıyla $M_k^2$'nin ya da $M_k^3$'ün bir bölüm uzayıdır.
:::

::: proof
*$2$ boyut.* Bir $x \in X$ noktası, çokgenlerin noktalarının sonlu bir sınıfıdır. Küçük $r$ için $U_r(x)$, sınıfın bir noktasına uzaklığı $r$'den küçük olan bütün noktaların görüntüsü olsun. $U_r(x)$'ten $M_k^2$'de $r$ yarıçaplı bir disk üzerine, her çokgendeki parça üzerinde bir izometri olan bir $\varphi_x$ haritası kuruyoruz.

$x$ bir çokgenin iç noktasıysa bu açıktır. $x$ bir kenarın içindeyse parçalar iki yarım disktir. $M_k^2$'nin bir izometrisi yapıştırma dönüşümünü genişletir ve yarım diskleri doğrunun farklı taraflarına koyar. $x$ bir köşe sınıfıysa parçalar dilimlerdir. Bir dilimle başlayın, kenarlarından birini geçerek sonraki dilime gidin, bundan öbür kenarıyla çıkın ve böyle sürdürün. Her dilimin iki kenarı ve her kenarın tek bir eşi vardır. Demek ki yol, sınıfın her dilimiyle bir kez karşılaştıktan sonra kapanır. Dilimleri bu sırayla $M_k^2$'nin bir $o$ noktasının çevresine koyun. Yapıştırma dönüşümleri köşeye uzaklığı korur, dolayısıyla kenarlar uyar. Açıların toplamı $2\pi$'dir, dolayısıyla son kenar ilk kenarın üzerine düşer ve bu ikisi de uyar.

$w \in U_r(x)$ ve küçük $s$ için $U_s(w)$'nin parçaları $\varphi_x$'te, $\varphi_w$'deki gibi durur, çünkü yapıştırma dönüşümleri aynıdır. Demek ki $\varphi_x$ orada, $\varphi_w$'nin ardından $M_k^2$'nin bir izometrisidir. Dolayısıyla harita değişimleri yerel olarak $M_k^2$'nin izometrileridir ve haritaların metrikleri uyuşur. Farklı iki $x$, $y$ sınıfı, ortak noktası olmayan sonlu kümelerdir, dolayısıyla küçük $r$ için $U_r(x)$ ve $U_r(y)$ birbirinden ayrıktır ve $X$ bir Hausdorff uzayıdır. Kompakt bir kümenin görüntüsüdür, dolayısıyla kompakttır ve @thm:hori-hopf-rinow gereğince her bileşen tamdır. Son cümle @thm:scc-killing-hopf teoremidir.

*$3$ boyut, yüzler ve ayrıtlar.* Çokyüzlülerin ya da yüzlerin içindeki noktalar için haritalar önceki gibidir. $P$'nin bir $e$ ayrıtının içindeki bir nokta için, dilimlerle yaptığımız gibi, $e$'nin sınıfının çokyüzlülerini ayrıtın çevresine koyuyoruz. Açıların toplamı $2\pi$'dir, dolayısıyla son yüz birincinin düzleminin üzerine düşer. Yapıştırma dönüşümlerinin $h$ bileşkesi, $M_k^3$'ün, $e$'yi kendisine ve birinci yüzü kendisine götüren ve bu yüzün $P$'nin bulunduğu tarafını koruyan bir izometrisidir. Demek ki $h$ ya $1$'dir ya da $e$'ye orta noktasında ortogonal olan düzleme göre yansımadır. İkinci dönüşüm yönü değiştirir. Demek ki $h = 1$'dir, yapıştırma kapanır ve $e$'nin farklı noktaları yapıştırılmaz.

*Köşeler.* $x$ bir köşe sınıfı olsun. $P$'nin sınıftaki bir $v$ köşesi için, $v$'de $P$'nin içini gösteren birim vektörler, teğet uzayın $S^2$ birim küresinde bir dışbükey çokgen oluşturur. Kenarları $v$'deki yüzlere aittir. Köşeleri ayrıtlara aittir ve açıları dihedral açılardır. Yapıştırma dönüşümlerinin türevleri bu çokgenlerin kenarlarını çiftler hâlinde yapıştırır. Ayrıtlar durumu gereğince her sınıftaki açıların toplamı $2\pi$'dir. 1\. madde gereğince $\Sigma$ sonucu, $K = 1$ olan kapalı bir yüzeydir. Yapıştırma dönüşümleri yönü koruduğundan yönlendirilmiştir. $x$ sınıfının noktaları yapıştırma dönüşümlerinin zincirleriyle birleştirildiğinden bağlantılıdır. @thm:scc-killing-hopf ve @thm:scc-even gereğince $\Sigma$, $S^2$ ya da $\mathbb{R}P^2$'dir. Yönlendirilmiş olduğundan, bir $o$ noktası için $\Sigma$'dan $T_oM_k^3$'ün birim küresi üzerine bir $I$ izometrisi vardır. Harita, $v$'den $\xi$ yönünde $t < r$ uzaklığındaki noktayı, $o$'dan $I(\xi)$ yönünde $t$ uzaklığındaki noktaya götürür. Her parça üzerinde $I$, doğrusal bir izometrinin kısıtlamasıdır, dolayısıyla harita orada bir izometridir. İspatın geri kalanı $2$ boyuttakinin aynısıdır.
:::

Ayrıtlardaki koşul yeter: köşelerde kontrol edilecek hiçbir şey kalmaz. Ama bunun için yönlendirme gereklidir.

::: corollary cor:scc-genus (Bütün cinsler)
Cinsi $g \ge 2$ olan her kapalı yönlendirilebilir yüzeyin $K = -1$ olan bir metriği vardır.
:::

::: proof
$\mathbb{H}^2$'nin, $4g$ kenarlı ve açısı $\frac{\pi}{2g}$ olan düzgün çokgenini alın. $\frac{\pi}{2g} < \pi - \frac{\pi}{2g}$ olduğundan @ex:scc-regular gereğince vardır ve $\cosh R = \cot^2\frac{\pi}{4g}$'dir. Kenarlarını $M_g$'nin $a_1b_1a_1^{-1}b_1^{-1} \cdots a_gb_ga_g^{-1}b_g^{-1}$ kelimesiyle yapıştırın. Uzunlukları aynıdır. @prop:svk-surfaces gereğince bütün köşeler aynı sınıftadır ve açıların toplamı $4g \cdot \frac{\pi}{2g} = 2\pi$'dir. Şimdi @thm:scc-gluing teoremini kullanın.
:::

::: example ex:scc-octagon (Sekizgenin karşılıklı kenarları)
Sekizgenin (@fig:scc-octagon) köşeleri $v_0, \dots, v_7$ ve kenarları, indisler $8$ modülünde olmak üzere, $s_j = v_jv_{j+1}$ olsun. $s_{j+4}$'ü $s_j$'ye götüren öteleme $v_{j+4}$'ü $v_{j+1}$'e götürür. Demek ki $v_i$, $v_{i-3}$'e yapıştırılır ve $3$, $8$ ile aralarında asal olduğundan bütün köşeler aynı sınıftadır. $\frac{\pi}{4}$ açısı $2\pi$ toplamını verir. Sınır boyunca kelime $ab^{-1}cd^{-1}a^{-1}bc^{-1}d$'dir. Yönlendirilebilirdir ve $\chi = 1 - 4 + 1 = -2$'dir. Demek ki yüzeyin cinsi $2$ (@thm:cw-classification) ve alanı $4\pi$'dir.
:::

::: figure fig:scc-octagon {fig=g8-scc-octagon width=1.0}
(a) Disk modelinde, açıları $\frac{\pi}{4}$ olan düzgün sekizgen. Oklar karşılıklı kenar çiftlerini gösterir. Sekiz köşenin hepsi tek bir nokta olur. (b) $P$ sekizgeni ve onunla bir kenar boyunca karşılaşan sekiz $a_kP$ görüntüsü. Kesikli çizgi $a_0$'ın eksenidir. $P$ içindeki parçası, uzunluğu $3.05714$ olan bir kapalı jeodezik olur.
:::

## Seifert ve Weber uzayı

$P$, $M_k^3$'te iç yarıçapı $r$ ve dihedral açısı $\delta$ olan düzgün bir onikiyüzlü olsun. $o$ merkezinden komşu iki yüze giden yönler arasındaki $\omega$ açısı için $\cos\omega = \frac{1}{\sqrt{5}}$'tir. $o$'dan geçen ve bu yönleri içeren düzlem ortak ayrıta ortogonaldir. Bu düzlemde $o$, bir yüzün merkezi ve ayrıtın noktası, açıları $\frac{\omega}{2}$, $\frac{\pi}{2}$ ve $\frac{\delta}{2}$ olan bir üçgen oluşturur. $r$ kenarı $\frac{\delta}{2}$'nin karşısındadır. Dolayısıyla @eq:scc-angle-law şunu verir:
$$ \cos\frac{\delta}{2} = \sin\frac{\omega}{2}\ \mathrm{cs}_k(r) , \qquad \sin\frac{\omega}{2} = 0.525731 . $$ {#eq:scc-dihedral}

::: example ex:scc-seifert-weber (Üç onikiyüzlü)
$k = 0$ için her $r$'de $\delta = 116.565°$ elde ederiz. $k = 1$ için açı $r$ ile artar ve $\delta = 120°$, $\cos r = 0.951057$ verir, dolayısıyla, @prop:scc-poincare içindeki gibi, $r = 18°$'dir. $k = -1$ için azalır ve $\delta = 72°$, $\cosh r = 1.53884$ ve $r = 0.99638$ verir. $\mathbb{H}^3$'ün, hiperbolik doğruların düz olduğu, $o$'dan izdüşümünde, $o$'ya $t$ uzaklığındaki bir noktanın birim yuvarın merkezine uzaklığı $\tanh t$'dir. Orada $P$, iç yarıçapı $\tanh r = 0.7601$ ve çevrel yarıçapı $0.7601/0.794654 = 0.956 < 1$ olan bir Öklid onikiyüzlüsüdür. Demek ki köşeleri $\mathbb{H}^3$'ün noktalarıdır ve $P$ kompakttır.

Her yüzü karşıt yüze, eksen boyunca $2r$ ile öteleme ve tam turun $\frac{3}{10}$'u ile bir dönmeyle yapıştırın. $30$ ayrıt beşerli altı sınıf oluşturur (@exr:scc-seifert-weber) ve $5 \cdot 72° = 360°$'dir. @thm:scc-gluing gereğince sonuç, $K = -1$ olan kapalı ve yönlendirilmiş bir manifolddur. Bu manifolda **Seifert-Weber uzayı** (Seifert-Weber space) denir [@weberseifert1933].
:::

::: check chk:scc-hyperbolic
1. $\mathbb{R}^2$'nin düzgün bir altıgeninin karşılıklı kenarlarını ötelemelerle yapıştırın. Kaç köşe sınıfı vardır? Koşul sağlanır mı?
2. $\mathbb{R}^2$'nin bir karesinin kenarlarını $aabb$ kelimesiyle yapıştırın. Koşul sağlanır mı ve hangi yüzeyi elde edersiniz? $aabbcc$ kelimesi için düzgün bir altıgenin açısı ne olmalıdır?
3. $12$ kenarlı ve tek bir köşe sınıfı olan düzgün bir çokgenden, kelime yönlendirilebilirse, hangi cinsi elde edersiniz? Açısını bulun.
:::
