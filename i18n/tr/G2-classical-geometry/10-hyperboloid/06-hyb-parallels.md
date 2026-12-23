---
title: Paralel doğrular
source: content/G2-classical-geometry/10-hyperboloid/06-hyb-parallels.md
source_hash: "29d65ccb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Playfair aksiyomu, bir doğrunun dışındaki bir noktadan en çok bir paralel geçmesine izin verir (@def:hax-playfair, [@playfair1795]). $\mathbf{H}^2$'de sonsuz sayıda paralel vardır. Bu kısımda onları sayacağız, ilk paralellerin noktadan hangi açıyla çıktığını ölçeceğiz ve paralellik aksiyomunun bir Hilbert düzleminin öteki aksiyomlarından çıkmadığını göstereceğiz.

## Doğruların uçları

$\kappa(x) = (x_1 / x_3, x_2 / x_3)$ merkezî izdüşümü, $x_1^2 + x_2^2 < x_3^2$ olduğundan $\mathbf{H}^2$'yi açık birim diskin üzerine götürür. $n_1 x_1 + n_2 x_2 = n_3 x_3$ denklemini $x_3$'e bölün: $L_n$ doğrusu $n_1 u + n_2 v = n_3$ kirişine gider. $\kappa(e_3) = 0$ merkezinde açılar doğru görünür. Bölüm 12 bu resmi başlı başına bir model olarak inceler.

Kirişlerin uçları ışık konisinden gelir. @sec:hyb-model içindeki $\gamma(t) = \cosh t \, p + \sinh t \, u$ doğrusunda $t \to \infty$ iken $2 e^{-t} \gamma(t) \to p + u$ olur ve $\langle p + u, p + u \rangle = 0$'dır.

::: definition def:hyb-ideal-point (İdeal nokta)
$\ell_3 > 0$ olan ışık benzeri bir $\ell$ vektörünün $\{ t \ell : t > 0 \}$ ışınına **ideal nokta** (ideal point) denir. $\gamma$ doğrusunun ideal noktaları, yani uçları, $p + u$ ve $p - u$ vektörlerinin ideal noktalarıdır.
:::

::: lean def:hyb-ideal-point
:::

$\kappa$ dönüşümü, $\ell$ vektörünün ideal noktasını birim çemberin $(\ell_1 / \ell_3, \ell_2 / \ell_3)$ noktasına gönderir. Kesişmeyen iki doğru yine de bir uç paylaşabilir.

::: definition def:hyb-limiting-parallel (Limit paralel)
$\mathbf{H}^2$'nin farklı iki doğrusu kesişmiyor ve ortak bir ideal noktaları varsa bu doğrulara **limit paralel** (limiting parallel) denir.
:::

::: lean def:hyb-limiting-parallel
:::

::: definition def:hyb-ultraparallel (Ultraparalel doğrular)
$\mathbf{H}^2$'nin iki doğrusu kesişmiyor ve ortak bir ideal noktaları yoksa bu doğrulara **ultraparalel doğrular** (ultraparallel lines) denir.
:::

::: lean def:hyb-ultraparallel
:::

::: proposition prop:hyb-two-reflections (İki doğru ve iki yansıma) {lean="none: the proof is long and is left to a later pass"}
$m \ne \pm n$ birim normaller olsun ve $c = \langle m, n \rangle$ olsun. O zaman $\operatorname{tr}(r_m r_n) = 4 c^2 - 1$ olur ve şunlar geçerlidir:

1. $|c| < 1$ ise $L_m$ ve $L_n$ doğruları $\cos \theta = |c|$ olan $\theta$ açısıyla kesişir ve $r_m r_n$, ortak nokta etrafında $2 \theta$ kadar bir dönmedir.
2. $|c| = 1$ ise doğrular limit paraleldir ve $r_m r_n$ paraboliktir.
3. $|c| > 1$ ise doğrular ultraparaleldir ve $r_m r_n$, $\cosh \delta = |c|$ olmak üzere $2 \delta$ kadar bir ötelemedir.
:::

::: proof
$(I - 2 m m^{\mathsf{T}} J)(I - 2 n n^{\mathsf{T}} J)$ çarpımını açın ve $\operatorname{tr}(a b^{\mathsf{T}} J) = \langle b, a \rangle$ eşitliğini kullanın: iz $3 - 2 - 2 + 4 c^2$ olur. $m^{\perp}$ ve $n^{\perp}$ düzlemlerinin ortak vektörleri $V^{\perp}$ doğrusunu oluşturur; burada $V$, $m$ ve $n$'nin gerdiği düzlemdir ve Gram determinantı $1 - c^2$'dir. $|c| < 1$ ise form $V$ üzerinde pozitif tanımlıdır. O zaman $V^{\perp}$ zaman benzeridir ve ortak bir $p$ noktası içerir. $p^{\perp}$ içinde form standart iç çarpımdır, doğrular $m$ ve $n$'ye dik uzanır ve $r_m r_n$, aralarında $\theta$ açısı bulunan iki doğruya göre yansımaların çarpımıdır. $|c| > 1$ ise form $V$ üzerinde $(1, 1)$ imzalıdır, dolayısıyla $V^{\perp}$ uzay benzeridir: doğrular ne kesişir ne de bir uç paylaşır. İz $1 + 2 \cosh 2 \delta$ olur, bu yüzden @thm:hyb-classification uygulanır. $|c| = 1$ ise $m - c n$ vektörü ışık benzeridir ve $m$ ile $n$'ye ortogonaldir, yani $V^{\perp}$ ortak bir ideal noktadır ve iz $3$'tür.
:::

Üçüncü durumda normali $J(m \times n)$ olan doğru iki doğruya da diktir ve $\delta$, bu doğru boyunca ölçülen, iki doğru arasındaki uzaklıktır (@exr:hyb-ultraparallel-distance).

::: proposition prop:hyb-distance-to-line (Doğruya uzaklık) {lean="none: this library has not stated it yet"}
Bir $p$ noktasından $L_n$'nin en yakın noktasına olan $d$ uzaklığı $\sinh d = |\langle p, n \rangle|$ eşitliğini sağlar.
:::

::: proof
$s = \langle p, n \rangle$ ve $q = (p - s n) / \sqrt{1 + s^2}$ olsun. O zaman $q$, $L_n$ üzerindedir ve $L_n$'nin her $q'$ noktası için
$$\cosh d(p, q') = -\langle p, q' \rangle = -\sqrt{1 + s^2} \, \langle q, q' \rangle = \sqrt{1 + s^2} \, \cosh d(q, q').$$
Bu değer en küçük değerini $q' = q$ iken alır; orada $\cosh d = \sqrt{1 + s^2}$ olur.
:::

## Çok sayıda paralel

::: proposition prop:hyb-many-parallels (Çok sayıda paralel) {lean="none: the proof is long and is left to a later pass"}
$p$ noktası bir $L$ doğrusundan $d > 0$ uzaklığında olsun. $p$'den $L$'ye limit paralel olan tam iki doğru ve $L$'ye ultraparalel olan sonsuz sayıda doğru geçer.
:::

::: proof
@lem:hyb-transitive ve @prop:hyb-distance-to-line gereğince $p = e_3$ ve $n = (0, \cosh d, \sinh d)$ olmak üzere $L = L_n$ alabiliriz. $e_3$'ten geçen doğruların normalleri $0 \le \phi < \pi$ için $m_\phi = (\cos \phi, \sin \phi, 0)$ vektörleridir ve $\langle m_\phi, n \rangle = \cosh d \sin \phi$ olur. @prop:hyb-two-reflections gereğince doğru, $\sin \phi < 1 / \cosh d$ olduğunda $L$'yi keser. $\sin \phi = 1 / \cosh d$ olan iki açı için doğru limit paraleldir, bu ikisi arasındaki her $\phi$ için ultraparaleldir.
:::

$\phi = 0$ doğrusu, $e_3$'ten $L$'ye inen dikmedir. @fig:hyb-parallels içindeki resim $d = 0.9$ durumunu gösterir; bu durumda $L$, $v = \tanh d$ kirişi olur.

::: figure fig:hyb-parallels {fig=g2-hyb-parallels width=0.5}
Bir $L$ doğrusundan $0.9$ uzaklıktaki bir $p$ noktası, merkezî izdüşümle çizilmiştir. $d$ dikmesi $L$'yi dik açıyla keser. İki limit paralel $L$'nin uçlarında biter ve $p$'den dikmeyle $\Pi$ açısı yaparak çıkar. Aralarındaki gri doğrular $L$'ye ultraparaleldir.
:::

::: definition def:hyb-angle-of-parallelism (Paralellik açısı) {lean="none: the definition uses the distance from a point to a line, which this library has not defined yet"}
$p$ noktası bir $L$ doğrusundan $d > 0$ uzaklığında olsun. $p$ noktasında $L$'ye inen dikme ile $L$'ye limit paralel bir doğru arasındaki açıya **paralellik açısı** (angle of parallelism) denir ve bu açı $\Pi(d)$ ile gösterilir.
:::

::: theorem thm:hyb-angle-of-parallelism (Lobaçevski formülü) {lean="none: the statement uses the angle of parallelism, which this library has not defined yet"}
Her $d > 0$ için $\sin \Pi(d) = 1 / \cosh d$ olur. Denk olarak $\tan(\Pi(d) / 2) = e^{-d}$ olur.
:::

::: proof
$e_3$ noktasında iki doğru arasındaki açı, $x_3 = 0$ düzleminde normalleri arasındaki açıdır. Yani $\Pi(d)$, $\sin \phi = 1 / \cosh d$ olan $\phi < \pi / 2$ açısıdır. O zaman $\cos \Pi = \tanh d$ olur ve
$$\tan \frac{\Pi}{2} = \frac{\sin \Pi}{1 + \cos \Pi} = \frac{1}{\cosh d + \sinh d} = e^{-d}.$$
:::

Lobaçevski ikinci biçimi 1840'ta buldu [@lobachevsky1840]. $d \to 0$ iken açı $\pi / 2$'ye, $d \to \infty$ iken $0$'a yakınsar. $d = 1$ için açı yaklaşık $0.71$'dir.

## Paralellik aksiyomunun bağımsızlığı

::: theorem thm:hyb-independence (Playfair aksiyomu olmayan bir Hilbert düzlemi) {lean="none: the proof needs a check of each axiom of a Hilbert plane, and it is long"}
$\mathbf{H}^2$'nin noktalarını ve doğrularını alın. Üç nokta farklıysa ve $d(x, y) + d(y, z) = d(x, z)$ ise $y$, $x$ ile $z$ arasında sayılsın. Doğru parçaları uzunlukları eşitse, açılar da ölçüleri eşitse eş sayılsın. Bu, Playfair aksiyomunun geçersiz olduğu bir Hilbert düzlemidir.
:::

::: proof
Adımları kabaca gösteriyoruz. Geliş aksiyomları @prop:hyb-unique-line gereğince sağlanır. Her doğru $\mathbb{R}$'nin bir kopyasıdır ve @thm:hyb-triangle-inequality gereğince bir doğru üzerindeki arasında olma bağıntısı $\mathbb{R}$'nin sıralamasıdır. Bu, B1'den B3'e kadar olan aksiyomları ve doğru parçalarının taşınmasını verir. B4 için (@def:hax-pasch): bir doğru boyunca $\langle \gamma(t), n \rangle = a \cosh t + b \sinh t$ ifadesinin, $0$ olmadıkça en çok bir sıfırı vardır. Bu yüzden bir doğru parçası ancak ve ancak uçlarındaki $\langle x, n \rangle$ değerlerinin işaretleri farklı ise $L_n$'yi keser ve B4 işaretlerin sayılmasıyla çıkar (@exr:hyb-plane-separation). Açı aksiyomları için köşeyi $e_3$'e taşıyın; orada açılar $e_3^{\perp}$ içindeki Öklid açılarıdır. KAK için @lem:hyb-transitive, bir üçgeni ötekinin üzerine taşıyan bir izometri verir. Playfair aksiyomu @prop:hyb-many-parallels gereğince geçersizdir.
:::

Kartezyen düzlem, Playfair aksiyomunun geçerli olduğu bir Hilbert düzlemidir (@thm:hax-cartesian-model). Dolayısıyla ne [[parallel-postulate]] ne de onun değillemesi öteki aksiyomlardan çıkar.

::: check chk:hyb-parallels
1. $m = (1, 0, 0)$ ve $n = (\cosh 1, 0, \sinh 1)$ için $\langle m, n \rangle$ değerini bulun. Doğrular kesişir mi?
2. $e_3$ noktasının, normali $(0, \cosh 2, \sinh 2)$ olan doğruya uzaklığını bulun.
3. $d = \ln 3$ için $\Pi(d)$ değerini bulun.
:::
