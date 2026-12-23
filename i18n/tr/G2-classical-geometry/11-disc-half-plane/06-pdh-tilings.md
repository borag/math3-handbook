---
title: Horosikller ve döşemeler
source: content/G2-classical-geometry/11-disc-half-plane/06-pdh-tilings.md
source_hash: "ab2ac421"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öklid düzleminde büyük yarıçaplı çemberler doğruya benzer, bir doğruya sabit uzaklıktaki eğriler de doğrudur. Hiperbolik düzlemde bunların hiçbiri doğru değildir. Her biri yeni bir eğri türü verir ve her biri modellerde bir Öklid çemberidir.

## Horosikller ve eşuzaklık eğrileri

::: definition def:pdh-horocycle (Horosikl) {lean="none: the definition uses connected curves that meet lines at right angles, which this library has not defined yet"}
$p$ bir ideal nokta olsun. Ucu $p$ olan her doğruyu dik açıyla kesen bağlantılı bir eğriye, merkezi $p$ olan bir **horosikl** (horocycle) denir.
:::

$\mathbb{U}$ içinde $p = \infty$ için, ucu $p$ olan doğrular düşey yarı doğrulardır; bu yüzden bir horosiklin her noktadaki teğeti yataydır ve horosikl bir $\operatorname{Im} z = c$ doğrusudur. $\infty$'u bir $p$ gerçek noktasına götüren bir Möbius izometrisi bu doğruyu, $p$'den geçen ve gerçek eksene orada teğet olan bir çembere götürür. $\mathbb{D}$ içinde horosikller, @fig:pdh-horocycles içindeki resimde olduğu gibi, $\mathbb{D}$'nin içinde kalan ve birim çembere teğet olan çemberlerdir. En alt noktası $i$ ve Öklid yarıçapı $\rho$ olan çember bir hiperbolik çemberdir ve $\rho$ büyüdükçe $\operatorname{Im} z = 1$ horosikline yakınsar. Yani bir horosikl, merkezi sonsuzda olan bir çemberdir. $z \mapsto z + t$ parabolik izometrileri (@def:hyb-parabolic) her $\operatorname{Im} z = c$ horosiklini kendi üzerinde kaydırır; tıpkı bir nokta etrafındaki dönmelerin, o nokta etrafındaki her çemberi kendi üzerinde kaydırması gibi. $\operatorname{Im} z = c$ üzerinde $x_1 + ic$'den $x_2 + ic$'ye giden yayın uzunluğu $|x_2 - x_1|/c$'dir; bu yüzden ucu $\infty$ olan iki doğru yukarı çıktıkça birbirine yaklaşır ve aralarındaki uzaklık, @def:hyb-limiting-parallel tanımındaki gibi, $0$'a yakınsar.

::: definition def:pdh-equidistant (Eşuzaklık eğrisi) {lean="none: the definition uses the distance from a point to a line, which this library has not defined yet"}
$\ell$ bir doğru ve $h > 0$ olsun. $\ell$'nin bir tarafında olan ve $\ell$'ye uzaklığı $h$ olan noktaların kümesine $\ell$'nin bir **eşuzaklık eğrisi** (equidistant curve) denir. $z$'nin $\ell$'ye uzaklığı, $z$'den $\ell$'nin bir noktasına olan uzaklıkların en küçüğüdür.
:::

$\ell$, $\mathbb{U}$'nun sanal ekseni olsun ve $0 < \varphi < \pi/2$ olmak üzere $z = s e^{i\varphi}$ alın. $z \mapsto z/s$ izometrisi $\ell$'yi korur, bu yüzden $s = 1$ alabiliriz. $\ell$'nin bir $iy$ noktası için şu eşitsizlik geçerlidir:
$$\cosh d(e^{i\varphi}, iy) = 1 + \frac{\cos^2 \varphi + (y - \sin \varphi)^2}{2 y \sin \varphi} = \frac{1 + y^2}{2 y \sin \varphi} \ \ge\ \frac{1}{\sin \varphi},$$
ve eşitlik $y = 1$ için sağlanır. Yani $s e^{i\varphi}$'nin $\ell$'ye uzaklığı, $\cosh h = 1/\sin \varphi$ olan $h$ sayısıdır ve $\ell$'nin eşuzaklık eğrileri $0$'dan çıkan $\arg z = \varphi$ ışınlarıdır. Bunların uçları $\ell$'ninkilerle aynıdır ama doğru değildirler, çünkü gerçek ekseni dik açıyla kesmezler. $\mathbb{D}$ içinde bir çapın eşuzaklık eğrileri, çapın iki ucundan geçen çember yaylarıdır.

::: figure fig:pdh-horocycles {fig=g2-pdh-horocycles width=0.5}
Merkezi $1$ olan horosikller ($1$'de birim çembere teğet olan çemberler) ve $-i$'den $i$'ye giden çapın (vurgulu) eşuzaklık eğrileri, yani $\pm i$'den geçen yaylar.
:::

## İdeal üçgenler

::: definition def:pdh-ideal-triangle (İdeal üçgen)
Köşeleri üç ideal nokta, kenarları da bu noktaları birleştiren üç doğru olan üçgene **ideal üçgen** (ideal triangle) denir. @fig:pdh-ideal içindeki resim $\mathbb{U}$ içinde bir ideal üçgen gösterir.
:::

::: lean def:pdh-ideal-triangle
:::

::: proposition prop:pdh-ideal-area (İdeal üçgenler) {lean="none: the proof needs the area of a triangle as its defect, which this library has not stated yet"}
Bütün ideal üçgenler eştir ve her birinin alanı $\pi$'dir.
:::

::: proof
$p$, $q$, $r$, $\mathbb{U}$ içindeki köşeler olsun. @prop:pdh-three-points ispatındaki $T(z) = (z, q; p, r)$ dönüşümü $p$, $q$, $r$ noktalarını $0$, $1$, $\infty$ noktalarına götürür ve @lem:pmap-cross-ratio-coordinates gereğince, $a$, $b$, $c$, $d$ gerçek olmak üzere $z \mapsto (az + b)/(cz + d)$ biçimindedir. $ad - bc > 0$ ise $T$ bir izometridir. $ad - bc < 0$ ise $z \mapsto T(\overline{z})$ dönüşümü bir izometridir (@thm:pdh-half-plane-isometries) ve gerçek doğru üzerinde $T$ ile aynıdır. İki durumda da bir izometri, üçgeni köşeleri $0$, $1$, $\infty$ olan ideal üçgenin üzerine götürür. @thm:pdh-area-defect gereğince bunun alanı $\pi$'dir.
:::

::: figure fig:pdh-ideal {fig=g2-pdh-ideal width=0.62}
$\mathbb{U}$ içinde köşeleri $-1$, $1$ ve $\infty$ olan ideal üçgen (gölgeli). Sonsuza uzanır ama alanı $\int_{-1}^{1} dx / \sqrt{1 - x^2} = \pi$'dir.
:::

Bir ideal üçgenin küçültülebilecek açısı yoktur, bu yüzden $\pi$ bir üçgenin alabileceği en büyük alandır.

## Düzgün döşemeler

::: definition def:pdh-regular-tiling (Düzgün döşeme) {lean="none: the definition uses convex polygons that tile the hyperbolic plane, which this library has not defined yet"}
Hiperbolik düzlemi kaplayan eş dışbükey çokgenlerden oluşan bir aileye bir $\{p, q\}$ **düzgün döşeme** (regular tiling) denir; burada her çokgenin $p$ eşit kenarı ve $p$ eşit açısı vardır, iki çokgen ya hiç buluşmaz ya ortak bir köşede ya da ortak bir kenarda buluşur ve her köşede $q$ çokgen buluşur.
:::

::: theorem thm:pdh-tilings (Düzgün döşemeler) {lean="none: the statement uses regular tilings, which this library has not defined yet"}
$p, q \ge 3$ için hiperbolik düzlemin bir $\{p, q\}$ düzgün döşemesi ancak ve ancak şu koşul sağlanırsa vardır:
$$\frac{1}{p} + \frac{1}{q} < \frac{1}{2}.$$
Karolarının alanı $(p - 2)\pi - 2\pi p / q$'dur ve bir karonun merkezinden köşelerine olan $R$ uzaklığı için $\cosh R = \cot(\pi/p) \cot(\pi/q)$ olur.
:::

::: proof
Bir köşedeki $q$ açı eşittir ve toplamları $2\pi$'dir, bu yüzden bir karonun her açısı $2\pi/q$'dur. Bir karoyu, aynı köşeden çıkan köşegenlerle $p - 2$ üçgene ayırın. Üçgenlerin açıları karonun açılarını oluşturur, bu yüzden @thm:pdh-area-defect gereğince
$$\operatorname{area} = (p - 2)\pi - p \cdot \frac{2\pi}{q},$$
olur ve bu, ancak ve ancak $1/p + 1/q < 1/2$ ise pozitiftir.

Tersine, $1/p + 1/q < 1/2$ olsun. O zaman $\pi/p + \pi/q < \pi/2$ olur, dolayısıyla $\tan(\pi/p) \tan(\pi/q) < 1$ olur ve $\cosh R = \cot(\pi/p) \cot(\pi/q)$ olan bir $R > 0$ vardır. $\mathbb{D}$ içinde $0$'a uzaklığı $R$ olan $p$ tane $V_k = \tanh(R/2) e^{2\pi i k/p}$ noktası alın ve onları sırayla doğru parçalarıyla birleştirin. $M$, $V_0 V_1$'in orta noktası olsun. $OM$ doğrusuna göre yansıma $V_0$ ile $V_1$'in yerini değiştirir, bu yüzden $O M V_0$ üçgeninin $M$'deki açısı dik açıdır ve $O$'daki açısı $\pi/p$'dir. $\theta$, bu üçgenin $V_0$'daki açısı olsun. Dik açı $O V_0$ kenarının karşısında olmak üzere açılar için kosinüs teoremi (@thm:hyb-dual-law-cosines) şunu verir:
$$0 = -\cos \frac{\pi}{p} \cos \theta + \sin \frac{\pi}{p} \sin \theta \cosh R,$$
dolayısıyla $\cot \theta = \tan(\pi/p) \cosh R = \cot(\pi/q)$ ve $\theta = \pi/q$ olur. Demek ki çokgenin açıları $2\pi/q$'dur. $0$ etrafında $2\pi/p$ kadar dönmeler ve çokgenin kenarlarına göre yansımalar bir izometri grubu üretir. Poincaré'nin çokgen teoremi [@poincare1882; @ratcliffe2019], çokgenin bu grup altındaki görüntülerinin $\mathbb{D}$'yi kapladığını ve yalnızca kenarlarda ve köşelerde buluştuğunu gösterir. Bu teoremi burada ispatlamıyoruz. @fig:pdh-opening içindeki resim $\{7, 3\}$ durumunu gösterir.
:::

$\{7, 3\}$ için formül $\cosh R = \cot(\pi/7) \cot(\pi/3) \approx 1.199$ verir, yani $R \approx 0.621$ olur ve köşeler $|z| = \tanh(R/2) \approx 0.301$ çemberi üzerindedir. Her karonun alanı $5\pi - 14\pi/3 = \pi/3$'tür. Düzlemde aynı açı sayımı $1/p + 1/q = 1/2$ koşulunu ve $\{3, 6\}$, $\{4, 4\}$ ve $\{6, 3\}$ biçimindeki üç döşemeyi verir.

## Modüler döşeme {#sec:pdh-complex link=N5}

Karmaşık analiz, yarı düzlemi elemanları tam sayı olan bir dönüşüm grubuyla birlikte kullanır. $\Delta$, $\mathbb{U}$ içinde köşeleri $i$, $\omega = e^{i\pi/3}$ ve $\infty$ olan üçgen olsun. Kenarları $\operatorname{Re} z = 0$, $\operatorname{Re} z = 1/2$ ve $|z| = 1$ doğruları üzerindedir ve açıları $i$'de $\pi/2$, $\omega$'da $\pi/3$, $\infty$'da $0$'dır. @thm:pdh-area-defect gereğince alanı $\pi - \pi/2 - \pi/3 = \pi/6$'dır. Kenarlarına göre yansımalar şunlardır:
$$s_1(z) = -\overline{z}, \qquad s_2(z) = 1 - \overline{z}, \qquad s_3(z) = 1/\overline{z}.$$
$s_2 s_1(z) = z + 1$ ve $s_3 s_1(z) = -1/z$ çarpımlarının matrisleri tam sayı elemanlıdır ve determinantları $1$'dir; bunlar, @def:ell-modular-group tanımındaki modüler grubun $\mathbb{U}$ üzerindeki Möbius dönüşümleriyle (@def:conf-mobius) etkisini üretir. $\Delta$'nın $s_1$, $s_2$, $s_3$ tarafından üretilen grup altındaki görüntüleri, @fig:pdh-modular içindeki resimde olduğu gibi, $\mathbb{U}$'yu döşer. $\Delta$ ile $s_1(\Delta)$'nın birleşimi, @prop:ell-fundamental-domain önermesindeki, alanı $\pi/3$ olan temel bölgedir.

::: figure fig:pdh-modular {fig=g2-pdh-modular width=0.9}
Açıları $\pi/2$, $\pi/3$ ve $0$ olan $\Delta$ üçgeni (vurgulu) ve onun kenarlara göre yansımalar altındaki görüntüleriyle $\mathbb{U}$'nun döşenmesi. Her karonun alanı $\pi/6$'dır.
:::

$\mathbb{D}$'nin holomorf birebir örten dönüşümleri @thm:conf-disc-automorphisms teoremindeki dönüşümlerdir ve bunlar, @thm:pdh-disc-isometries teoremindeki izometrilerden yönü koruyanlardır. @def:conf-hyperbolic-distance tanımındaki uzaklık bizim uzaklığımızdır, çünkü $d(z, w) = d(0, \varphi_w(z)) = 2 \operatorname{artanh} |\varphi_w(z)|$ olur. O zaman Schwarz-Pick lemması (@thm:conf-schwarz-pick), $\mathbb{D}$'yi kendi içine götüren holomorf bir dönüşümün hiperbolik uzaklığı artırmadığını söyler.

::: check chk:pdh-tilings
1. $\mathbb{U}$ içinde merkezi $0$ olan ve $i$'den geçen horosikli bulun.
2. $\{3, 7\}$, $\{4, 4\}$, $\{5, 4\}$ ve $\{3, 6\}$ döşemelerinden hangileri hiperbolik döşemedir? Hiperbolik olanların her biri için karo alanını verin.
3. $s_3 s_2$'nin mertebesinin $3$ olduğunu gösterin.
:::
