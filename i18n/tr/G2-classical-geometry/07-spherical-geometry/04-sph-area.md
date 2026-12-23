---
title: Alan
source: content/G2-classical-geometry/07-spherical-geometry/04-sph-area.md
source_hash: "d7071fd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küresel bir üçgenin alanı yalnızca açılarına bağlıdır. Alanla ilgili üç olguyu analizden alıyoruz:

- bütün kürenin alanı $4\pi$'dir, bunu Arşimet ispatlamıştır [@heath1897];
- alan toplamsaldır: iki bölge yalnızca yaylar boyunca kesişiyorsa birleşimlerinin alanı alanlarının toplamıdır ve bir yayın alanı $0$'dır;
- bir izometri alanı korur.

Toplamsallık gereğince, başka bir bölgenin içinde kalan bir bölgenin alanı onunkinden küçük ya da ona eşittir.

## Küresel ikigenler

Bir $x$ noktasından geçen iki büyük çember $-x$ noktasında da kesişir ve küreyi dört küresel ikigene ayırır; @fig:sph-lune içindeki resme bakın.

::: definition def:sph-lune (Küresel ikigen)
Bir $x$ noktasından onun antipodu $-x$ noktasına giden iki yarım büyük çember arasındaki bölgeye **küresel ikigen** (lune) denir. Açısı, iki yarım çember arasında $x$ noktasındaki $\theta$ açısıdır; burada $0 < \theta < 2\pi$.
:::

::: lean def:sph-lune
:::

::: figure fig:sph-lune {fig=g2-sph-lune width=0.38}
Kuzey kutbu $N$ ile güney kutbu $-N$ arasında $\theta$ açılı bir küresel ikigen. Alanı $2\theta$'dır.
:::

::: proposition prop:sph-lune-area (Küresel ikigenin alanı) {lean="none: the proof needs the area measure on the sphere, and it is long"}
$\theta$ açılı bir küresel ikigenin alanı $2\theta$'dır.
:::

::: proof
Dönmeler her küresel ikigeni aynı açılı her öbür küresel ikigene götürür, bu yüzden bir küresel ikigenin alanı açısının bir $f(\theta)$ fonksiyonudur.

$\theta$ ve $\varphi$ açılı iki küresel ikigen yan yana konduğunda $\theta + \varphi$ açılı bir küresel ikigen oluşturur. Bu yüzden $\theta + \varphi < 2\pi$ iken $f(\theta + \varphi) = f(\theta) + f(\varphi)$ olur. $2\pi k/n$ açılarındaki $n$ meridyen arasındaki $2\pi/n$ açılı küresel ikigenler küreyi örter ve yaylar boyunca kesişir, bu yüzden $n f(2\pi/n) = 4\pi$ olur. O zaman toplamsallık gereğince $0 < k < n$ için $f(2\pi k/n) = 4\pi k/n$ olur.

$f$ fonksiyonu artandır, çünkü bir küresel ikigen, tepesi aynı olan ve onunla bir kenarı ortak olan daha küçük açılı her küresel ikigeni içerir. Her $\theta$ ve her $n$ için $2\pi k/n \le \theta < 2\pi (k + 1)/n$ olacak biçimde $k$ seçin. O zaman $4\pi k/n \le f(\theta) \le 4\pi(k + 1)/n$ olur. İki sınırın da $2\theta$'ya uzaklığı en çok $4\pi/n$'dir ve $n$ keyfîdir, bu yüzden $f(\theta) = 2\theta$ olur.
:::

## Girard teoremi

$ABC$ küresel üçgeni, her kenar doğrusunun karşı köşeyle aynı tarafında kalan noktaların $T$ bölgesini sınırlar. @def:sph-polar-triangle tanımındaki kutupsal üçgenle şunu yazarız:
$$T = \{ x \in S^2 : \langle x, A' \rangle \ge 0, \ \langle x, B' \rangle \ge 0, \ \langle x, C' \rangle \ge 0 \}.$$
Üçgenin alanı $T$'nin alanıdır.

::: definition def:sph-excess (Küresel fazlalık)
Açıları $A$, $B$, $C$ olan bir üçgende $A + B + C - \pi$ sayısına üçgenin **küresel fazlalık**ı (spherical excess) denir.
:::

::: lean def:sph-excess
:::

::: theorem thm:sph-girard (Girard teoremi) {lean="none: the proof needs the area of a lune, which this library has not stated yet"}
Küresel bir üçgenin alanı küresel fazlalığına eşittir:
$$\operatorname{area}(T) = A + B + C - \pi.$$
:::

Bu önermeye **Girard teoremi** (Girard's theorem) denir. @fig:sph-girard içindeki resim ispatı gösterir.

::: proof
Kenarların üç büyük çemberi küreyi sekiz üçgene ayırır. Çemberlerin hiçbirinin üzerinde olmayan her $x$ noktası $\langle x, A' \rangle$, $\langle x, B' \rangle$, $\langle x, C' \rangle$ için üç işaret verir ve her bölgenin bir işaret örüntüsü vardır. $T$ üçgeninin örüntüsü $(+, +, +)$'dır. $T_A$, $T_B$, $T_C$, örüntüleri $(-, +, +)$, $(+, -, +)$, $(+, +, -)$ olan bölgeler olsun. Antipodal dönüşüm üç işareti de değiştirir, bu yüzden öbür dört bölge $-T$, $-T_A$, $-T_B$, $-T_C$'dir.

$\langle x, B' \rangle \ge 0$ ve $\langle x, C' \rangle \ge 0$ olduğu bölge, $A$ köşesinde, $B$'den ve $C$'den geçen yarım çemberler arasındaki, açısı $A$ olan küresel ikigendir. Bu bölge $T$ ile $T_A$'nın birleşimidir. @prop:sph-lune-area ve onun $B$ ile $C$'deki benzerleri gereğince şunlar sağlanır:
$$\operatorname{area}(T) + \operatorname{area}(T_A) = 2A, \quad \operatorname{area}(T) + \operatorname{area}(T_B) = 2B, \quad \operatorname{area}(T) + \operatorname{area}(T_C) = 2C.$$
Sekiz bölge küreyi örter ve antipodal dönüşüm bir izometridir, bu yüzden şu olur:
$$2 \bigl( \operatorname{area}(T) + \operatorname{area}(T_A) + \operatorname{area}(T_B) + \operatorname{area}(T_C) \bigr) = 4\pi.$$
Küresel ikigenlerin üç denklemini toplayın ve son denklemi kullanın: $2 \operatorname{area}(T) + 2\pi = 2(A + B + C)$.
:::

::: figure fig:sph-girard {fig=g2-sph-girard width=0.5}
Bir $T$ üçgeninin kenarlarının üç büyük çemberi küreyi $T$'ye, üç komşusu $T_A$, $T_B$, $T_C$'ye ve bu dördünün antipodlarına ayırır. $A$ köşesindeki, açık renkle boyalı küresel ikigen $T$ ile $T_A$'nın birleşimidir.
:::

Alanı pozitif olduğu için her küresel üçgenin açı toplamı $\pi$'den büyüktür ve küçük bir üçgenin açı toplamı $\pi$'ye yakındır. $R$ yarıçaplı bir kürede alan $R^2(A + B + C - \pi)$'dir.

## Benzer üçgenler yoktur

::: corollary cor:sph-no-similar (Eşit açılar eş üçgenler verir) {lean="none: the proof needs the dual law of cosines, which this library has not stated yet"}
$ABC$ ve $A_1 B_1 C_1$ küresel üçgenlerinin karşılıklı köşelerdeki açıları eşitse, kürenin bir izometrisi $A$, $B$, $C$ noktalarını $A_1$, $B_1$, $C_1$ noktalarına götürür.
:::

::: proof
@thm:sph-dual-law-cosines gereğince $\cos a = (\cos A + \cos B \cos C)/(\sin B \sin C)$ olur ve aynısı $b$ ile $c$ için de geçerlidir. Bu yüzden iki üçgenin kenarları eşittir. $N$ ve $N_1$, sütunları $A, B, C$ ve $A_1, B_1, C_1$ olan matrisler olsun. $N^{\mathsf{T}} N$ matrisinin köşegeninde $1$'ler, başka yerlerinde kenarların kosinüsleri vardır, bu yüzden $N^{\mathsf{T}} N = N_1^{\mathsf{T}} N_1$ olur. $Q = N_1 N^{-1}$ olsun. O zaman şu olur:
$$Q^{\mathsf{T}} Q = N^{-\mathsf{T}} N_1^{\mathsf{T}} N_1 N^{-1} = N^{-\mathsf{T}} N^{\mathsf{T}} N N^{-1} = I,$$
yani $Q$ ortogonaldir ve $Q$, $A$, $B$, $C$ noktalarını $A_1$, $B_1$, $C_1$ noktalarına götürür.
:::

@thm:hax-parallel-equivalents teoremiyle karşılaştırın: kürede paralel doğrular yoktur ve farklı büyüklükte benzer üçgenler yoktur.

## Euler formülü

Adrien-Marie Legendre, 1794'te çokyüzlüler için Euler formülünü ispatlamak üzere Girard teoremini kullandı [@legendre1794]. Kürede bir yarım küre içinde kalan $n$ kenarlı dışbükey bir çokgen, bir köşesinden çıkan yaylarla $n - 2$ üçgene ayrılır. Bu üçgenlerin açıları toplanınca çokgenin açıları elde edilir. Bu yüzden @thm:sph-girard gereğince çokgenin alanı, açı toplamı eksi $(n - 2)\pi$'dir.

::: theorem thm:sph-legendre-euler (Euler formülü) {lean="none: the statement uses the vertices, edges and faces of a convex polyhedron, which this library has not defined yet"}
$V$ köşeli, $E$ ayrıtlı ve $F$ yüzlü dışbükey bir çokyüzlü için $V - E + F = 2$ olur.
:::

::: proof
Çokyüzlüyü, $0$ noktası içinde kalacak biçimde taşıyın. $x \mapsto x / |x|$ dönüşümü çokyüzlünün sınırını birebir ve örten biçimde küreye götürür. Bir ayrıt ile $0$ noktası, $0$'dan geçen bir düzlemi gerer, bu yüzden her ayrıt bir büyük çember yayına gider. $n$ kenarlı her yüz, $n$ kenarlı dışbükey bir küresel çokgene gider. Yüzlerin görüntüleri küreyi örter ve yalnızca yaylar boyunca kesişir. Bütün yüzlerin alanlarını toplayın:
$$4\pi = \sum_{\text{yüzler}} \bigl( \text{açı toplamı} - (n - 2)\pi \bigr).$$
Her köşede yüzlerin açılarının toplamı $2\pi$'dir, çünkü yüzlerin görüntüleri köşenin görüntüsünün bir komşuluğunu doldurur. Bu yüzden açı toplamlarının toplamı $2\pi V$'dir. Her ayrıt iki yüzün üzerindedir, bu yüzden $n$ sayılarının toplamı $2E$, $2\pi$ terimlerinin toplamı ise $2\pi F$'dir. Dolayısıyla $4\pi = 2\pi V - 2\pi E + 2\pi F$ olur. $2\pi$'ye bölün.
:::

Formülü Leonhard Euler 1758'de ifade etti [@euler1758]. İspat, formülün düz yüzlerle değil küreyle ilgili bir olgu olduğunu gösterir.

::: check chk:sph-area
1. Bir küresel ikigenin açısı $\pi/3$'tür. Kürenin hangi kesrini örter?
2. Bir küresel üçgenin açıları $\pi/2$, $\pi/3$ ve $\pi/4$'tür. Alanını bulun.
3. Bir küresel üçgenin açıları $\pi/2$, $\pi/4$ ve $\pi/4$ olabilir mi?
:::
