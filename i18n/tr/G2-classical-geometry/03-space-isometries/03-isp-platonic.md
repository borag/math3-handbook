---
title: Platon cisimleri
source: content/G2-classical-geometry/03-space-isometries/03-isp-platonic.md
source_hash: "9879ddb9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küpün altı kare yüzü vardır, her köşede üç yüz buluşur ve her yüz, her ayrıt ve her köşe diğerleriyle aynı görünür. Bu özelliğe sahip dört cisim daha vardır ve başka cisim yoktur. Öklid *Elemanlar*'ı bu olguyla bitirdi [@heath1908]. Bu kısımda bunu Euler formülüyle ispatlayacak ve beş cismi koordinatlarla kuracağız.

Dışbükey çokyüzlü, sonlu sayıda kapalı yarı uzayın, bir iç noktası olan sınırlı kesişimidir. Sınırı dışbükey çokgenlerden oluşur, bunlar yüzlerdir. İki yüz bir ayrıtta ya da bir köşede buluşur ya da hiç buluşmaz ve her ayrıt tam olarak iki yüz üzerinde yer alır. Ortak ayrıtı olan iki yüz bir açı yapar, buna o ayrıttaki dihedral açı denir.

::: definition def:isp-regular-polyhedron (Düzgün çokyüzlü) {lean="none: the definition uses the faces and dihedral angles of a convex polyhedron, which this library has not defined yet"}
Şu özelliklere sahip dışbükey bir çokyüzlüye **düzgün çokyüzlü** (regular polyhedron) denir: bütün yüzleri eş düzgün çokgenlerdir, her köşede aynı sayıda yüz buluşur ve bütün dihedral açıları eşittir. Düzgün çokyüzlüye **Platon cismi** (Platonic solid) de denir.
:::

::: definition def:isp-schlafli (Schläfli simgesi) {lean="none: the definition uses regular polyhedra, which this library has not defined yet"}
Yüzleri düzgün $p$-genler olan ve her köşesinde $q$ yüz bulunan bir düzgün çokyüzlünün **Schläfli simgesi** (Schläfli symbol) $\{p, q\}$'dur.
:::

Bir yüzün en az $3$ kenarı vardır ve bir köşe en az $3$ yüz üzerinde yer alır, bu yüzden $p \ge 3$ ve $q \ge 3$. Küp $\{4, 3\}$'tür. Ludwig Schläfli bu simgeleri her boyuttaki düzgün şekiller için kullandı [@schlafli1901].

::: proposition prop:isp-schlafli-inequality (Schläfli eşitsizliği) {lean="none: Lean proves the formulas and (p - 2)(q - 2) < 4 only for numbers V, E and F that are assumed to satisfy Euler's formula and the counts qV = 2E and pF = 2E; Lean has no polyhedra"}
$V$ köşesi, $E$ ayrıtı ve $F$ yüzü olan bir $\{p, q\}$ düzgün çokyüzlüsü için şu eşitlikler geçerlidir:
$$\frac{1}{p} + \frac{1}{q} = \frac{1}{2} + \frac{1}{E}, \qquad V = \frac{2E}{q}, \qquad F = \frac{2E}{p}.$$
Özel olarak $(p - 2)(q - 2) < 4$.
:::

::: proof
(Yüz, o yüzün ayrıtı) ikililerini sayın. Her yüzün $p$ ayrıtı vardır ve her ayrıt $2$ yüz üzerinde yer alır, bu yüzden $pF = 2E$. (Köşe, o köşedeki ayrıt) ikililerini aynı biçimde sayın. Her köşe $q$ ayrıt üzerinde yer alır ve her ayrıtın $2$ ucu vardır, bu yüzden $qV = 2E$. $V = 2E/q$ ve $F = 2E/p$ değerlerini Euler formülü $V - E + F = 2$ içine koyun. Bu formülü her dışbükey çokyüzlü için @thm:sph-legendre-euler ispatlar. $2E$'ye bölün:
$$\frac{1}{q} - \frac{1}{2} + \frac{1}{p} = \frac{1}{E}.$$
Sağ taraf pozitiftir, bu yüzden $1/p + 1/q > 1/2$. $2pq$ ile çarpın: $2q + 2p > pq$, bu da $(p - 2)(q - 2) < 4$ demektir.
:::

$p, q \ge 3$ ve $(p - 2)(q - 2) < 4$ koşullarını sağlayan $(p, q)$ ikilileri $(3, 3)$, $(3, 4)$, $(4, 3)$, $(3, 5)$ ve $(5, 3)$'tür. Her biri için formül $E$'yi, sonra da $V$ ve $F$'yi verir.

| Simge | Ad | $V$ | $E$ | $F$ |
|---|---|---|---|---|
| $\{3, 3\}$ | dörtyüzlü | $4$ | $6$ | $4$ |
| $\{4, 3\}$ | küp | $8$ | $12$ | $6$ |
| $\{3, 4\}$ | sekizyüzlü | $6$ | $12$ | $8$ |
| $\{5, 3\}$ | onikiyüzlü | $20$ | $30$ | $12$ |
| $\{3, 5\}$ | yirmiyüzlü | $12$ | $30$ | $20$ |

Eşitsizliğe ikinci bir bakış vardır ve bu Öklid'in bakışıdır. Düzgün bir $p$-genin açısı $(1 - 2/p)\pi$'dir. Dışbükey bir çokyüzlünün köşesinde yüz açılarının toplamı $2\pi$'den küçüktür, çünkü yüzler bir düzlemden katlanarak çıkar. Böylece $q(1 - 2/p)\pi < 2\pi$ olur ve bu yine $(p - 2)(q - 2) < 4$'tür. @fig:isp-schlafli içindeki resim beş durumu gösterir. Altı üçgen, dört kare ya da üç altıgen $2\pi$ açısını tam olarak doldurur, bu yüzden düz durur ve Bölüm 4'teki gibi düzlemi döşer.

::: figure fig:isp-schlafli {fig=g2-isp-schlafli width=1}
Bir köşedeki yüzler, düzleme açılmış hâlde. $\{3, 3\}$, $\{3, 4\}$, $\{3, 5\}$, $\{4, 3\}$ ve $\{5, 3\}$ için bir boşluk kalır ve boşluğu kapatmak yüzleri bir köşe biçiminde katlar. Üç altıgen $\{6, 3\}$ boşluk bırakmaz ve düz kalır.
:::

## Beş cisim vardır

::: theorem thm:isp-five-solids (Beş düzgün çokyüzlü) {lean="none: the statement uses regular polyhedra, which this library has not defined yet"}
Bir düzgün çokyüzlünün Schläfli simgesi $\{3, 3\}$, $\{4, 3\}$, $\{3, 4\}$, $\{5, 3\}$ ve $\{3, 5\}$'ten biridir. Bu simgelerin her biri için bir düzgün çokyüzlü vardır.
:::

::: proof
İlk iddia @prop:isp-schlafli-inequality ve ondan sonraki listedir. İkincisi için $\varphi = (1 + \sqrt{5})/2$ olsun, yani $\varphi^2 = \varphi + 1$. Şu noktaların dışbükey örtülerini alın.

1. Dörtyüzlü: $(1, 1, 1)$, $(1, -1, -1)$, $(-1, 1, -1)$, $(-1, -1, 1)$.
2. Küp: $(\pm 1, \pm 1, \pm 1)$ biçimindeki $8$ nokta.
3. Sekizyüzlü: $(\pm 1, 0, 0)$, $(0, \pm 1, 0)$, $(0, 0, \pm 1)$ biçimindeki $6$ nokta.
4. Yirmiyüzlü: $(0, \pm 1, \pm\varphi)$, $(\pm 1, \pm\varphi, 0)$, $(\pm\varphi, 0, \pm 1)$ biçimindeki $12$ nokta.
5. Onikiyüzlü: $(\pm 1, \pm 1, \pm 1)$ biçimindeki $8$ nokta ile $(0, \pm\varphi, \pm\varphi^{-1})$, $(\pm\varphi^{-1}, 0, \pm\varphi)$, $(\pm\varphi, \pm\varphi^{-1}, 0)$ biçimindeki $12$ nokta.

Her durumda yüzler ve sayıları elle kontrol edilebilir ve @exr:isp-icosahedron-edges alıştırması bunu yirmiyüzlü için yapar. Her model aynı zamanda düzgündür. @sec:isp-solid-groups kısmında her model için, modeli kendi üzerine götüren ve herhangi bir yönlü ayrıtı herhangi başka bir yönlü ayrıta götüren bir dönme grubu buluruz. Bir dönme uzunlukları ve açıları korur. Böylece bütün yüzler eştir, bütün köşeler aynı sayıda yüz üzerinde yer alır ve bütün dihedral açılar eşittir. Yüzler düzgündür, çünkü bir yüzün merkezi etrafındaki bir dönme onun ayrıtlarını döngüsel olarak birbirine götürür.
:::

::: example ex:isp-icosahedron
Yirmiyüzlüde $a = (0, 1, \varphi)$ köşesini alın. $\varphi^2 = \varphi + 1$ ile, $a$'dan $(1, \varphi, 0)$'a uzaklığın karesi $1 + (\varphi - 1)^2 + \varphi^2 = 4$'tür. $a$'ya $2$ uzaklıktaki beş köşe $(0, -1, \varphi)$, $(\pm 1, \varphi, 0)$ ve $(\pm\varphi, 0, 1)$'dir, diğer altısı daha uzaktadır. Ayrıtların uzunluğu $2$'dir, bunlardan beşi $a$'da buluşur ve düzgün bir beşgende biter. $a$'da beş üçgen buluşur, tıpkı $\{3, 5\}$'in söylediği gibi.
:::

Bölümün başındaki @fig:isp-opening içindeki resim beş modeli gösterir. Teorem teklik hakkında bir şey söylemez. Aynı simgeye sahip iki düzgün çokyüzlü benzerdir ve @exr:isp-five-solids-unique alıştırması bunun ispatını ister. İspat cismi yüz yüz kurar: bir köşedeki yüzler $p$ ve $q$ ile izometri farkıyla belirlenir, yanlarındaki yüzler de öyle [@coxeter1948].

## Dualler

Bir küpün her yüzünün merkezine bir nokta koyun. Bu altı nokta bir sekizyüzlünün köşeleridir. O sekizyüzlünün her yüzünün merkezine bir nokta koyun, bu sekiz nokta daha küçük bir küpün köşeleridir.

::: definition def:isp-dual (Dual çokyüzlü) {lean="none: the definition uses regular polyhedra, which this library has not defined yet"}
Bir $P$ düzgün çokyüzlüsünün **dual çokyüzlü**sü (dual polyhedron), $P$'nin yüzlerinin merkezlerinin dışbükey örtüsüdür.
:::

$P$, $\{p, q\}$ ise duali $\{q, p\}$'dir. $P$'nin bir yüzü dualin bir köşesini verir ve $P$'nin bir köşesindeki $q$ yüz, dualin $q$ kenarlı bir yüzünü verir. Böylece dörtyüzlünün duali bir dörtyüzlüdür, küp ve sekizyüzlü birbirinin dualidir, onikiyüzlü ve yirmiyüzlü de birbirinin dualidir. @fig:isp-duals içindeki resim üç çifti gösterir.

::: example ex:isp-cube-dual
$(\pm 1, \pm 1, \pm 1)$ küpünün yüzlerinin merkezleri $(\pm 1, 0, 0)$, $(0, \pm 1, 0)$ ve $(0, 0, \pm 1)$'dir. Bunlar @thm:isp-five-solids içindeki sekizyüzlünün köşeleridir. O sekizyüzlünün $x + y + z = 1$ yüzünün merkezi $(1/3, 1/3, 1/3)$'tür, bu yüzden sekizyüzlünün duali, köşeleri $(\pm 1/3, \pm 1/3, \pm 1/3)$ olan küptür.
:::

::: figure fig:isp-duals {fig=g2-isp-duals width=1}
Üç dual çift. Her cisim, içinde duali ile birlikte çizilmiştir; dualin köşeleri yüzlerin merkezleridir. (a) Dörtyüzlü ve dual dörtyüzlüsü. (b) Küp ve sekizyüzlü. (c) Onikiyüzlü ve yirmiyüzlü.
:::

::: check chk:isp-platonic
1. @prop:isp-schlafli-inequality ile $\{3, 5\}$ için $E$'yi bulun.
2. $\{5, 3\}$'ün duali hangi simgedir?
3. Hiçbir düzgün çokyüzlünün yüzleri neden altıgen olamaz?
:::
