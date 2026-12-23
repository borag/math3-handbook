---
title: Cisimlerin grupları
source: content/G2-classical-geometry/03-space-isometries/04-isp-solid-groups.md
source_hash: "b1179f43"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küp kutusuna $24$ farklı biçimde geri konabilir. Bu kısımda her Platon cismini kendi üzerine taşıyan dönmeleri buluruz, sayarız ve grupları belirleriz. Bu gruplar, A3'teki alterne grup $A_4$, simetrik grup $S_4$ ve alterne grup $A_5$'tir.

$P$ dışbükey bir çokyüzlü olsun. Simetri grubu $\operatorname{Sym}(P)$, @def:grp-symmetry tanımındaki gibi, $g(P) = P$ olan $g$ izometrilerinin grubudur. Dönme grubu $\operatorname{Rot}(P)$ ise bunlardan yön koruyanların alt grubudur. Bir simetri köşeleri köşelere taşır, çünkü köşeler $P$'nin, $P$'nin başka iki noktası arasında olmayan noktalarıdır. Bu yüzden simetri, köşelerin ağırlık merkezini sabit bırakır. @thm:isp-five-solids içindeki modeller için bu ağırlık merkezi $0$'dır. Dolayısıyla her simetri $O(3)$ içinde bir matristir ve her dönme $SO(3)$ içinde bir matristir.

::: lemma lem:isp-conjugate (Eşlenik dönmeler) {lean="none: this library has not stated it yet"}
$g$, $SO(3)$ içindeyse $g R_{\mathbf{u}, \theta} g^{-1} = R_{g\mathbf{u}, \theta}$ olur.
:::

::: proof
$g$ dönüşümü $\mathbf{v}, \mathbf{w}, \mathbf{u}$ tabanını $g\mathbf{v}, g\mathbf{w}, g\mathbf{u}$ ortonormal tabanına gönderir ve $\det g = 1$ olduğundan $g\mathbf{v} \times g\mathbf{w} = g\mathbf{u}$ olur. $g R_{\mathbf{u}, \theta} g^{-1}$ dönüşümünün yeni tabandaki matrisi, $R_{\mathbf{u}, \theta}$ dönüşümünün eski tabandaki matrisidir.
:::

Demek ki eşlenik dönmelerin açısı aynıdır. Bir dönmenin eşlenikleri, onun ekseninin görüntüleri etrafında aynı açıyla yapılan dönmelerdir.

## Yönlü ayrıtlarla saymak

$P$'nin yönlü ayrıtı, birinci ucu seçilmiş bir ayrıttır. $E$ ayrıtlı bir çokyüzlünün $2E$ yönlü ayrıtı vardır ve $P$'nin bir dönmesi yönlü ayrıtları yönlü ayrıtlara taşır.

::: proposition prop:isp-order (Bir dönme grubunun mertebesi) {lean="none: the statement uses the edges of a convex polyhedron, which this library has not defined yet"}
$P$, $E$ ayrıtlı ve içinde $0$ bulunan dışbükey bir çokyüzlü olsun. $P$'nin dönmelerinden oluşan bir $G$ grubu herhangi bir yönlü ayrıtı herhangi başka bir yönlü ayrıta taşıyorsa $G = \operatorname{Rot}(P)$ ve $|G| = 2E$ olur.
:::

::: proof
$\operatorname{Rot}(P)$ içindeki $g$, $v$'den $w$'ye giden yönlü ayrıtı sabit bıraksın. O zaman $g$, $v$ ve $w$'yi sabit bırakır. $v$ ve $w$'den geçen doğru iç nokta $0$'dan geçmez, bu yüzden $v$ ve $w$ doğrusal bağımsızdır. $g \ne I$ olan bir dönme, @thm:isp-euler gereğince yalnızca ekseni üzerindeki vektörleri sabit bırakır, dolayısıyla $g = I$ olur. Böylece bir yönlü ayrıtın $\operatorname{Rot}(P)$ içindeki sabitleyeni aşikârdir ve @thm:act-orbit-stabilizer gereğince her yörüngenin $|\operatorname{Rot}(P)|$ elemanı vardır. $G$ altındaki yörünge $2E$ yönlü ayrıtın hepsini içerir, bu yüzden $2E \le |G| \le |\operatorname{Rot}(P)| = 2E$ olur.
:::

$P$'nin dönmelerinden oluşan bir $G$ grubu, iki özelliğe sahipse herhangi bir yönlü ayrıtı herhangi başka bir yönlü ayrıta taşır. Birincisi, herhangi bir köşeyi herhangi başka bir köşeye taşır. İkincisi, $q$ ayrıtı olan bir $v$ köşesi için, $v$'den geçen eksen etrafında $v$'deki $q$ ayrıtı döngüsel olarak birbirine taşıyan bir dönmeye sahiptir. $(v, w)$ yönlü ayrıtını $(v', w')$ yönlü ayrıtına taşımak için önce $v$ noktasını $v'$ noktasına taşıyın, sonra $w$'nin görüntüsü $w'$ olana kadar $v'$ etrafında dönün.

::: proposition prop:isp-dual-group (Bir cisim ve duali) {lean="none: the statement uses regular polyhedra, which this library has not defined yet"}
$P$, merkezi $0$ olan ve duali $P^*$ olan düzgün bir çokyüzlü olsun. $P$'nin bir dönmesi $P^*$'nin de bir dönmesidir. $P$'nin dönmelerinden oluşan bir $G$ grubu $P$'nin herhangi bir yönlü ayrıtını herhangi başka bir yönlü ayrıta taşıyorsa, $G$ aynısını $P^*$ için de yapar ve $\operatorname{Rot}(P) = \operatorname{Rot}(P^*)$ olur.
:::

::: proof
$P$'nin bir $g$ dönmesi yüzleri yüzlere taşır ve uzunlukları korur, bu yüzden bir yüzün merkezini görüntü yüzün merkezine taşır. $P^*$'nin köşelerini permüte eder ve dolayısıyla $g(P^*) = P^*$ olur. $P^*$'nin bir ayrıtı, $P$'nin bir $e$ ayrıtındaki iki yüzün merkezlerini birleştirir. $P$'ye dışarıdan, $P$'nin $(v, w)$ yönlü ayrıtı boyunca bakın ve soldaki yüze $f$ deyin. $(v, w) \mapsto$ ($e$'ye karşılık gelen, $f$'nin merkezinden yönlendirilmiş $P^*$ ayrıtı) dönüşümü, $P$'nin yönlü ayrıtlarından $P^*$'nin yönlü ayrıtlarına birebir örten bir dönüşümdür. Bir dönme sağı ve solu korur, bu yüzden bu dönüşüm $G$ ile değişmelidir ve $G$, $P^*$'nin herhangi bir yönlü ayrıtını herhangi başka bir yönlü ayrıta taşır. Şimdi @prop:isp-order, $\operatorname{Rot}(P) = G = \operatorname{Rot}(P^*)$ sonucunu verir.
:::

## Dörtyüzlü grubu

::: theorem thm:isp-tetrahedral (Dörtyüzlünün dönmeleri) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
Dörtyüzlünün dönme grubunun $12$ elemanı vardır ve $A_4$'e izomorftur. Bu grup **dörtyüzlü grubu** (tetrahedral group) $\mathcal{T}$'dir.
:::

::: proof
$v_1 = (1, 1, 1)$, $v_2 = (1, -1, -1)$, $v_3 = (-1, 1, -1)$, $v_4 = (-1, -1, 1)$ olsun. @ex:isp-cyclic örneğindeki devirli matris $C$, $v_1$'i sabit bırakır ve $v_2 \mapsto v_3 \mapsto v_4 \mapsto v_2$ biçiminde taşır, yani $v_1$'deki üç ayrıtı döngüsel olarak birbirine taşır. $\operatorname{diag}(1, -1, -1)$, $\operatorname{diag}(-1, 1, -1)$ ve $\operatorname{diag}(-1, -1, 1)$ yarım dönüşleri $v_1$'i sırasıyla $v_2$, $v_3$ ve $v_4$'e taşır ve dört köşenin kümesini kendi üzerine taşır. @prop:isp-order sonrasındaki açıklamaya göre, bu dönmelerin ürettiği $\mathcal{T}$ grubu herhangi bir yönlü ayrıtı herhangi başka bir yönlü ayrıta taşır. Bu yüzden $|\mathcal{T}| = 2 \cdot 6 = 12$ olur ve $\mathcal{T}$ dönme grubunun tamamıdır.

$\mathcal{T}$ grubu dört köşe üzerinde etki eder. Dört köşenin hepsini sabit bırakan bir dönme, doğrusal bağımsız üç vektörü sabit bırakır, dolayısıyla $I$'dır. Böylece bu etki birebir bir $\mathcal{T} \to S_4$ homomorfizması verir ve görüntüsü mertebesi $12$ olan bir alt gruptur. @lem:cls-s4-twelve gereğince görüntü $A_4$'tür.
:::

@fig:isp-tetrahedron-axes içindeki resim eksenleri gösterir. $12$ dönme şunlardır: birim dönüşüm, bir köşeden ve karşısındaki yüzün merkezinden geçen dört doğru etrafında $\pm 2\pi/3$ dönmeleri ve üç yarım dönüş. Yarım dönüşlerin eksenleri, karşılıklı ayrıtların orta noktalarından geçen doğrulardır. Toplam $1 + 8 + 3 = 12$ eder. $A_4$ içinde bunlar birim eleman, sekiz $3$-devir ve iki ayrık transpozisyonun çarpımı olan üç elemandır.

::: figure fig:isp-tetrahedron-axes {fig=g2-isp-tetrahedron-axes width=0.9}
Dörtyüzlü grubunun eksenleri. (a) Bir köşeden ve karşısındaki yüzün merkezinden geçen eksen. Bu eksen etrafında $\pm 2\pi/3$ dönmeleri dörtyüzlüyü kendi üzerine taşır. (b) Karşılıklı iki ayrıtın orta noktalarından geçen eksen, bir yarım dönüş için. Dörtyüzlünün birinci türden dört, ikinci türden üç ekseni vardır.
:::

## Sekizyüzlü grubu

::: theorem thm:isp-octahedral (Küpün dönmeleri) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
Küpün dönme grubunun $24$ elemanı vardır ve $S_4$'e izomorftur. Bu aynı zamanda sekizyüzlünün de dönme grubudur. Bu grup **sekizyüzlü grubu** (octahedral group) $\mathcal{O}$'dur.
:::

::: proof
Üç koordinat ekseni etrafında $\pi/2$ dönmeleri $(\pm 1, \pm 1, \pm 1)$ küpünü kendi üzerine taşır ve herhangi bir köşeyi herhangi başka bir köşeye taşır. $C$ matrisi $(1, 1, 1)$'i sabit bırakır ve oradaki üç ayrıtı döngüsel olarak birbirine taşır. Böylece @prop:isp-order gereğince dönme grubunun $2 \cdot 12 = 24$ elemanı vardır ve @prop:isp-dual-group gereğince bu aynı zamanda sekizyüzlünün de dönme grubudur.

Küpün dört köşegeni vardır: bunlar $0$'dan ve önceki ispattaki $v_1$, $v_2$, $v_3$, $v_4$ noktalarından geçen doğrulardır. Küpün bir dönmesi bunları permüte eder ve bu, $\mathcal{O} \to S_4$ homomorfizmasını verir. $g$ bu homomorfizmanın çekirdeğinde olsun. O zaman $\varepsilon_i = \pm 1$ işaretleriyle $g v_i = \varepsilon_i v_i$ olur. $v_1 + v_2 + v_3 + v_4 = 0$ olduğundan $v_4 = -(v_1 + v_2 + v_3)$ olur. $g$'yi uygulayın:
$$-\varepsilon_4 (v_1 + v_2 + v_3) = \varepsilon_4 v_4 = g v_4 = -(\varepsilon_1 v_1 + \varepsilon_2 v_2 + \varepsilon_3 v_3).$$
$v_1, v_2, v_3$ vektörleri doğrusal bağımsızdır, bu yüzden dört işaretin hepsi eşittir ve $g = \pm I$ olur. $\det(-I) = -1$ olduğundan $g = I$ bulunur. Homomorfizma birebirdir ve $|\mathcal{O}| = 24 = |S_4|$ olduğundan bir izomorfizmadır.
:::

$24$ dönme şunlardır: birim dönüşüm ve karşılıklı yüzlerin merkezlerinden geçen üç doğru etrafında $\pi/2$, $\pi$ ya da $3\pi/2$ ile yapılan $9$ dönme. Diğerleri, dört köşegen etrafında $\pm 2\pi/3$ ile yapılan $8$ dönme ve karşılıklı ayrıtların orta noktalarından geçen doğrular etrafındaki $6$ yarım dönüştür. @fig:isp-cube-diagonals içindeki resim bir çeyrek dönüşün köşegenleri nasıl taşıdığını gösterir. $S_4$ içinde çeyrek dönüş bir $4$-devirdir.

::: figure fig:isp-cube-diagonals {fig=g2-isp-cube-diagonals width=0.9}
Küpün dört köşegeni; $v_i$'den geçen köşegen $i$ ile işaretlenmiştir. (a) Küp. (b) Düşey eksen etrafında çeyrek dönüşten sonra köşegenler $(1\,2\,4\,3)$ $4$-devrine göre yer değiştirir.
:::

## Yirmiyüzlü grubu

@thm:isp-five-solids içindeki onikiyüzlü, $(\pm 1, \pm 1, \pm 1)$ küpünü içerir, çünkü bu sekiz nokta onun köşeleri arasındadır. Bu küpün her ayrıtı, bir beşgen yüzün köşegenidir. @fig:isp-icosahedron-cubes içindeki resim bu yolla bulduğumuz beş küpü gösterir.

::: theorem thm:isp-icosahedral (Yirmiyüzlünün dönmeleri) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
Yirmiyüzlünün dönme grubunun $60$ elemanı vardır ve $A_5$'e izomorftur. Bu aynı zamanda onikiyüzlünün de dönme grubudur. Bu grup **yirmiyüzlü grubu** (icosahedral group) $\mathcal{I}$'dır.
:::

::: proof
$C$ matrisi ve her birinde iki eksi işareti bulunan üç $\operatorname{diag}(\pm 1, \pm 1, \pm 1)$ yarım dönüşü, yirmiyüzlüyü ve onikiyüzlüyü kendi üzerine taşır. Yirmiyüzlünün $a = (0, 1, \varphi)$ köşesini on iki köşenin her birine taşırlar. $a$ etrafında $2\pi/5$ dönmesi şu matristir:
$$R = \frac{1}{2} \begin{pmatrix} \varphi^{-1} & -\varphi & 1 \\ \varphi & 1 & \varphi^{-1} \\ -1 & \varphi^{-1} & \varphi \end{pmatrix},$$
nitekim @prop:isp-trace-angle bunu doğrular: izi $(\varphi^{-1} + 1 + \varphi)/2 = \varphi = 1 + 2\cos(2\pi/5)$ olur. Bu dönme iki cismi de kendi üzerine taşır ve $a$'nın beş komşusunu döngüsel olarak birbirine taşır. @prop:isp-order gereğince yirmiyüzlünün dönme grubu $\mathcal{I}$'nın $2 \cdot 30 = 60$ elemanı vardır ve @prop:isp-dual-group gereğince bu aynı zamanda onikiyüzlünün de dönme grubudur.

$60$ eleman şunlardır: birim dönüşüm, karşılıklı köşelerden geçen $6$ eksen etrafında mertebesi $5$ olan $24$ dönme ve karşılıklı yüzlerin merkezlerinden geçen $10$ eksen etrafında mertebesi $3$ olan $20$ dönme. Diğer $15$ eleman, karşılıklı ayrıtların orta noktalarından geçen eksenler etrafındaki yarım dönüşlerdir. $\mathcal{I}$ grubu herhangi bir köşeyi, yüzü ya da ayrıtı herhangi başka bir köşeye, yüze ya da ayrıta taşır. Bu yüzden @lem:isp-conjugate gereğince eşlenik sınıflarının büyüklükleri $1$, $12$, $12$, $20$ ve $15$'tir. $\pm 2\pi/5$ dönmeleri bir sınıf, $\pm 4\pi/5$ dönmeleri ise $12$ elemanlı öbür sınıfı oluşturur. Bir normal alt grup $N$, içinde $1$ bulunan sınıfların birleşimidir ve $|N|$, $60$'ı böler. $1$ ile $12$, $12$, $15$, $20$ sayılarından bazılarının toplamı olan sayılar arasında $60$'ı bölen yalnızca $1$ ve $60$'tır. Bu yüzden $\mathcal{I}$ basittir.

$\mathcal{I}$ içinde $(\pm 1, \pm 1, \pm 1)$ küpünün sabitleyeni, $C$ ve yarım dönüşlerin ürettiği $\mathcal{T}$'yi içerir. Bu sabitleyen, küpün dönme grubu $\mathcal{O}$'nun bir alt grubudur. $\mathcal{O}$'nun tamamı değildir, çünkü $(x, y, z) \mapsto (-y, x, z)$ çeyrek dönüşü onikiyüzlünün $(0, \varphi, \varphi^{-1})$ köşesini bir köşe olmayan $(-\varphi, 0, \varphi^{-1})$ noktasına taşır. Demek ki sabitleyen, mertebesi $12$ olan $\mathcal{T}$'dir ve küpün yörüngesinde $60 / 12 = 5$ küp vardır. Bunlar üzerindeki etki $\mathcal{I} \to S_5$ homomorfizmasını verir. Çekirdeği normal bir alt gruptur ve $\mathcal{I}$'nın tamamı değildir, bu yüzden $\mathcal{I}$ basit olduğundan aşikârdir. Görüntünün mertebesi $60$'tır ve $S_5$ içinde indeksi $2$'dir, bu yüzden normaldir (@prop:hom-index-two) ve @cor:alt-normal-sn gereğince $A_5$'tir.
:::

Bu ispat, @thm:alt-a5-simple teoreminin yanında, $A_5$'in basit olduğunun ikinci bir ispatını verir. Geometri sınıf büyüklüklerini bulur, geri kalanı sınıf büyüklükleri yapar.

::: figure fig:isp-icosahedron-cubes {fig=g2-isp-icosahedron-cubes width=1}
Onikiyüzlünün içindeki beş küp. Her panel onikiyüzlüyü ve içine çizilmiş beş küpten birini gösterir. Küpün ayrıtları beşgen yüzlerin köşegenleridir. Onikiyüzlünün her köşesi küplerden ikisinin üzerindedir.
:::

::: check chk:isp-solid-groups
1. Düzgün bir sekizyüzlüyü kendi üzerine kaç dönme taşır ve bu hangi gruptur?
2. Dörtyüzlünün bir dönmesi bir köşeyi sabit bırakıyor ve $I$ değil. Mertebesi kaçtır?
3. Yirmiyüzlü grubunun neden tam olarak $15$ yarım dönüşü vardır?
:::
