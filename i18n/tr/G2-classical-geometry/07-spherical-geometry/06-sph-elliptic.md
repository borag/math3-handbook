---
title: Eliptik düzlem
source: content/G2-classical-geometry/07-spherical-geometry/06-sph-elliptic.md
source_hash: "8a6021a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küre üzerinde iki antipodal nokta sonsuz sayıda büyük çember üzerinde bulunur, bu yüzden I1 geliş aksiyomu bozulur. Bunu, her noktayı antipoduyla yapıştırarak onarırız. Felix Klein 1871'de elde edilen geometriye eliptik düzlem adını verdi [@klein1871].

::: definition def:sph-elliptic-plane (Eliptik düzlem)
Noktaları $S^2$'nin antipodal noktalarının $\{ x, -x \}$ çiftleri olan geometriye **eliptik düzlem** (elliptic plane) denir. Doğruları büyük çemberlerdir; her biri içerdiği çiftlerin kümesi olarak görülür. $\{ x, -x \}$ ve $\{ y, -y \}$ noktalarının uzaklığı $\arccos |\langle x, y \rangle|$'dir.
:::

::: lean def:sph-elliptic-plane
:::

Uzaklık, $d(x, y)$ ile $d(x, -y)$ değerlerinden küçüğüdür, bu yüzden $[0, \pi/2]$ aralığındadır ve $x$ ile $y$'nin kendi çiftlerinden nasıl seçildiğine bağlı değildir. Her çift $0$'dan geçen bir doğru gerer, bu yüzden eliptik düzlem $\mathbb{R}^3$ içinde $0$'dan geçen doğruların kümesidir ve doğruları $0$'dan geçen düzlemlerdir. @fig:sph-elliptic içindeki resim iki model gösterir. Bölüm 8 bu kümeyi, uzaklık olmadan, gerçek projektif düzlem olarak inceler.

::: proposition prop:sph-elliptic-lines (Eliptik düzlemin doğruları) {lean="none: this library has not stated it yet"}
1. Eliptik düzlemin birbirinden farklı iki noktası tek bir doğru üzerindedir.
2. Eliptik düzlemin birbirinden farklı iki doğrusu tek bir noktada kesişir.
3. Eliptik düzlem, paralel doğruları olmayan bir geliş geometrisidir.
:::

::: proof
(1) Farklı iki nokta, $y \ne \pm x$ olmak üzere $\{ x, -x \}$ ve $\{ y, -y \}$ çiftleridir. @prop:sph-great-circles-meet gereğince $x$ ile $y$'yi içeren tek bir büyük çember vardır ve bu çember $-x$ ile $-y$'yi de içerir.

(2) @prop:sph-great-circles-meet gereğince farklı iki büyük çember $\pm u$ noktalarında kesişir ve bu iki nokta eliptik düzlemin tek bir noktasını oluşturur.

(3) 1. madde, I1 aksiyomudur. Her doğrunun sonsuz sayıda noktası vardır, bu da I2'yi verir. $e_1$, $e_2$ ve $e_3$'ün çiftleri aynı doğru üzerinde değildir, çünkü $e_1$, $e_2$, $e_3$ aynı düzlemde değildir; bu da I3'ü verir. 2. madde gereğince hiçbir iki doğru paralel değildir.
:::

::: figure fig:sph-elliptic {fig=g2-sph-elliptic width=1}
(a) Eliptik düzlemin bir noktası, burada $0$'dan geçen noktalı bir doğruyla birleştirilmiş bir $x$, $-x$ çiftidir. İki büyük çember $u$ ve $-u$ noktalarında kesişir ve bu iki nokta tek bir nokta oluşturur. (b) Her çiftin kapalı üst yarım kürede bir temsilcisi vardır; yarım küre burada yukarıdan, bir disk olarak görülüyor. Sınır çemberinin karşıt noktaları, örneğin $P$ ve $P'$, tek bir nokta oluşturur. Her doğru bir büyük çemberin yarısıdır ve sınır çemberinin bir noktasından onun karşıt noktasına gider; iki doğru bir kez kesişir.
:::

## Bir Hilbert düzlemi değil

Eliptik düzlemde paralel doğru yoktur, bu yüzden Playfair aksiyomu sağlanır. Ama eliptik düzlem bir Hilbert düzlemi değildir, çünkü her Hilbert düzleminde iç ters açılarla yapılan çizim, bir doğrunun dışındaki her noktadan bir paralel verir (@prop:hax-alternate-angles).

Aslında sıralama aksiyomları bozulur. @thm:hax-plane-separation gereğince bir Hilbert düzleminin bir doğrusu düzlemi iki tarafa ayırır, ama eliptik düzlemin bir doğrusu ayırmaz. $\ell$, kutbu $n$ olan büyük çember olsun ve $P$ ile $Q$, $\ell$ üzerinde olmayan noktalar olsun. $P$'nin $x$ temsilcisini ve $Q$'nun $y$ temsilcisini $\langle x, n \rangle > 0$ ve $\langle y, n \rangle > 0$ olacak şekilde seçin. $xy$ yayı, $\lambda, \mu \ge 0$ olmak üzere $(\lambda x + \mu y)/|\lambda x + \mu y|$ birim vektörlerinden oluşur, bu yüzden $\langle \cdot, n \rangle > 0$ açık yarım küresinde kalır. Böylece $P$ ile $Q$, $\ell$ ile kesişmeyen bir yolla birleştirilebilir ve iki taraf yoktur.

$\ell$'ye yakın noktalar, küre üzerinde $|\langle x, n \rangle| < \sin \varepsilon$ bandından gelir; burada $x$, $-x$ ile yapıştırılmıştır. Bandı iki antipodal yerden kesin ve bir yarısını tutun. Antipodal dönüşüm bu yarının iki ucunu yapıştırır ve $\langle x, n \rangle$ işaretini değiştirir, bu yüzden yapıştırmada yarım bir büküm vardır. Böylece eliptik düzlem bir Möbius şeridi içerir ve yönlendirilebilir değildir.

## Alan ve üçgenler

Eliptik düzlemdeki küçük bir üçgen, küre üzerinde aynı açılara sahip iki antipodal üçgenden gelir. Eliptik düzlemin alanı $2\pi$'dir ve Girard teoremi değişmeden geçerlidir. Bu yüzden her üçgenin açı toplamı $\pi$'den büyüktür. Bölüm 10 ve 11, bu toplamın $\pi$'den küçük olduğu hiperbolik düzlemi kurar.

::: check chk:sph-elliptic
1. $(1, 0, 0)$ ve $(-1, 1, 0)/\sqrt{2}$ ile verilen noktaların eliptik uzaklığını bulun.
2. Eliptik düzlemin $x_1 = 0$ ve $x_2 = x_3$ doğrularının kesiştiği noktayı bulun.
3. Eliptik düzlemin iki noktasının en büyük uzaklığı nedir?
:::
