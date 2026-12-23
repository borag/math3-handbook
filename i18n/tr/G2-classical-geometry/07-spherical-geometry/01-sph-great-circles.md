---
title: Büyük çemberler ve uzaklık
source: content/G2-classical-geometry/07-spherical-geometry/01-sph-great-circles.md
source_hash: "aa936f2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim küre, uzunluğu $1$ olan vektörlerin $S^2 = \{ x \in \mathbb{R}^3 : \langle x, x \rangle = 1 \}$ kümesidir. Onun noktaları geometrimizin noktalarıdır, doğruları ise $0$'dan geçen düzlemlerden gelir.

## Büyük çemberler

$0$'dan geçen bir düzlem küreyi yarıçapı $1$ olan bir çember boyunca keser.

::: definition def:sph-great-circle (Büyük çember)
$S^2$ ile $0$'dan geçen bir düzlemin kesişimine **büyük çember** (great circle) denir. Bir $n$ birim vektörü için, kutbu $n$ olan büyük çember $C_n = \{ x \in S^2 : \langle n, x \rangle = 0 \}$ kümesidir.
:::

::: lean def:sph-great-circle
:::

$n$ ve $-n$ vektörleri aynı büyük çemberi verir, bu yüzden her büyük çemberin iki kutbu vardır. Ekvator, kutupları $(0, 0, \pm 1)$ olan büyük çemberdir ve meridyenler bu iki kutuptan geçen büyük çemberlerdir. Öbür enlem çemberleri büyük çember değildir.

::: definition def:sph-antipodal (Antipodal noktalar)
$S^2$ üzerindeki $x$ ve $-x$ noktalarına **antipodal noktalar** (antipodal points) denir. $-x$ noktası $x$'in antipodudur ve $x \mapsto -x$ dönüşümü antipodal dönüşümdür.
:::

::: lean def:sph-antipodal
:::

$x$ bir büyük çember üzerindeyse $-x$ de bu çember üzerindedir, çünkü $\langle n, -x \rangle = -\langle n, x \rangle$. Yani her büyük çember antipodal çiftlerin birleşimidir.

::: proposition prop:sph-great-circles-meet (Büyük çemberler ve noktalar) {lean="none: this library has not stated it yet"}
1. Birbirinden farklı iki büyük çember tam iki noktada kesişir ve bu noktalar antipodaldir.
2. $S^2$ üzerinde $y \ne \pm x$ koşulunu sağlayan iki $x$ ve $y$ noktası tek bir büyük çember üzerindedir. Bu çemberin kutbu $(x \times y) / |x \times y|$ vektörüdür.
3. İki antipodal nokta sonsuz sayıda büyük çember üzerindedir.
:::

::: proof
(1) Kutuplar $n$ ve $m$ olsun, $m \ne \pm n$. İki düzlem birbirinden farklıdır, bu yüzden $0$'dan geçen bir doğruda kesişirler. $n \times m$ vektörel çarpımı hem $n$'ye hem $m$'ye ortogonaldir ve $0$ değildir, bu yüzden bu doğruyu gerer. Doğru küreyi $u = (n \times m) / |n \times m|$ olmak üzere $\pm u$ noktalarında keser.

(2) $x$ ve $y$ vektörleri doğrusal bağımsızdır, bu yüzden $0$'dan geçen tek bir düzlem gererler. $x \times y$ vektörü bu düzleme ortogonaldir ve $0$ değildir.

(3) $x$'in gerdiği doğrudan geçen her düzlem $x$ ve $-x$ noktalarını içerir ve böyle sonsuz sayıda düzlem vardır.
:::

Madde 1 gereğince iki doğru her zaman kesişir, yani paralel doğru yoktur. Madde 3, @def:hax-incidence-geometry tanımındaki I1 geliş aksiyomunun kürede bozulduğunu gösterir. Bunu @sec:sph-elliptic kısmında onaracağız. @fig:sph-great-circles içindeki resim 1. ve 2. maddeleri gösterir.

::: figure fig:sph-great-circles {fig=g2-sph-great-circles width=1}
(a) Kutupları $n$ ve $m$ olan büyük çemberler $u$ noktasında ve onun kürenin arkasında kalan antipodu $-u$ noktasında birbirini keser. (b) $x$ ile $y$'nin uzaklığı, aralarında $0$ merkezinde oluşan $d$ açısıdır.
:::

## Küresel uzaklık

::: definition def:sph-distance (Küresel uzaklık)
$[0, \pi]$ aralığındaki $d(x, y) = \arccos \langle x, y \rangle$ sayısına $S^2$ üzerindeki $x$ ve $y$ noktalarının **küresel uzaklık**ı (spherical distance) denir.
:::

::: lean def:sph-distance
:::

Uzaklık ancak ve ancak $x = y$ ise $0$'dır, ancak ve ancak $y = -x$ ise $\pi$'dir. Uzaklık aynı zamanda bir uzunluktur. $y \ne \pm x$ olsun ve $u$, $y$'nin $x$'e ortogonal kısmı olan $y - \langle x, y \rangle x$ yönündeki birim vektör olsun. $d = d(x, y)$ ile $y = \cos d \, x + \sin d \, u$ elde ederiz. Şu eğri:

$$\gamma(t) = \cos t \, x + \sin t \, u, \quad 0 \le t \le d,$$

$x$ ve $y$'den geçen büyük çember boyunca $x$'ten $y$'ye gider. Hızı $|\gamma'(t)| = |-\sin t \, x + \cos t \, u| = 1$'dir, bu yüzden uzunluğu $d$'dir. $\gamma$'nın görüntüsü, büyük çemberin $x$'ten $y$'ye giden kısa $xy$ [yay]{.idx}ıdır. Yarıçapı $6371$ km olan Dünya'da kilometre cinsinden uzaklık $6371 \, d(x, y)$ olur.

## Üçgen eşitsizliği

::: theorem thm:sph-triangle-inequality (Üçgen eşitsizliği)
$S^2$ üzerindeki her $x$, $y$, $z$ noktası için şu eşitsizlik sağlanır:
$$d(x, z) \le d(x, y) + d(y, z).$$
$d(x, y) + d(y, z) \le \pi$ olduğunda eşitlik ancak ve ancak $y$ noktası $xz$ yayı üzerindeyse sağlanır.
:::

::: proof
$a = d(x, y)$ ve $b = d(y, z)$ olsun. $a + b \ge \pi$ ise eşitsizlik, $d(x, z) \le \pi$ olduğu için sağlanır. $a = 0$ ya da $b = 0$ ise eşitsizlik eşitlik olarak sağlanır. Yani $0 < a$, $0 < b$ ve $a + b < \pi$ olsun. Yukarıdaki gibi, $y$'ye ortogonal $u$ ve $v$ birim vektörleriyle şunu yazalım:
$$x = \cos a \, y + \sin a \, u, \qquad z = \cos b \, y + \sin b \, v,$$
O zaman şu olur:
$$\langle x, z \rangle = \cos a \cos b + \sin a \sin b \, \langle u, v \rangle \ge \cos a \cos b - \sin a \sin b = \cos(a + b),$$
çünkü $\langle u, v \rangle \ge -1$ ve $\sin a \sin b > 0$'dır. arccos fonksiyonu $[-1, 1]$ üzerinde azalandır, bu yüzden $d(x, z) \le a + b$ olur.

Eşitlik ancak ve ancak $\langle u, v \rangle = -1$, yani $v = -u$ ise sağlanır. O zaman $x$, $y$ ve $z$, $y$'den geçen ve $y$ ile $u$'nun düzleminde bulunan büyük çember üzerindedir. $x$ noktası $y$'nin bir yanında $a$ açısı kadar, $z$ noktası öbür yanında $b$ açısı kadar uzaktadır, bu yüzden $y$, $xz$ yayı üzerindedir.
:::

::: lean thm:sph-triangle-inequality
:::

Yani $(S^2, d)$ bir metrik uzaydır ve büyük çember yayları onun en kısa yollarıdır. Düzlemdeki doğru parçalarının rolünü oynarlar.

::: check chk:sph-great-circles
1. $x = (1, 0, 0)$ ve $y = (1, 1, 0)/\sqrt{2}$ için, ayrıca $x = (0, 0, 1)$ ve $y = (0, 0, -1)$ için $d(x, y)$ değerini hesaplayın.
2. $(1, 0, 0)$ ve $(0, 0, 1)$ noktalarından geçen büyük çemberin bir kutbunu bulun. Bu çember üzerinde hangi koordinat $0$'dır?
3. $x_3 = 0$ ve $x_1 = 0$ büyük çemberleri nerede kesişir?
:::
