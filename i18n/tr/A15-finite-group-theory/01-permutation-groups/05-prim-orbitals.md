---
title: Orbital çizgeler
source: content/A15-finite-group-theory/01-permutation-groups/05-prim-orbitals.md
source_hash: "67500b24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir blok sistemi, hangi nokta ikililerinin bir arada olduğunu söyler. Öyleyse ikililere bakın. $G$, $X$ üzerinde etki ediyorsa $g(x, y) = (gx, gy)$ ile sıralı ikililer üzerinde de etki eder. Bu, bloklar üzerine olan soruyu çizgelerdeki yollar üzerine bir soruya dönüştürür.

## İkililer üzerindeki yörüngeler

::: definition def:prim-orbital (Orbital, orbital çizge, alt yörünge) {lean="none: not in Mathlib"}
$G$, $X$ üzerinde geçişli olarak etki etsin. *Orbital*, $G$'nin $X \times X$ üzerindeki bir $\Delta$ yörüngesidir. $\{(x, x) : x \in X\}$ orbitaline *köşegen* denir. Köşe kümesi $X$ olan ve her $(x, y) \in \Delta$ için $x$'ten $y$'ye bir yayı olan yönlü çizgeye $\Delta$'ya ait **orbital çizge** (orbital graph) denir. Bir $G_x$ nokta sabitleyeninin $X$ üzerindeki bir yörüngesine **alt yörünge** (suborbit) denir.
:::

$G$ geçişli olduğundan köşegen bir orbitaldir. Orbitallerin sayısı etkinin rankıdır (@def:indr-rank). A8, bunun aynı zamanda $G_x$'in alt yörüngelerinin sayısı olduğunu ispatladı (@prop:indr-rank). Bize bu eşitliğin arkasındaki birebir örten fonksiyon gerekir. Bir $\Delta$ orbitali için şu küme olsun:

$$
\Delta(x) = \{y \in X : (x, y) \in \Delta\} .
$$ {#eq:prim-suborbit}

Bu, $x$'ten yay giden noktaların kümesidir. $y$ ve $y'$, $\Delta(x)$'teyse bir $g$, $(x, y)$'yi $(x, y')$'ye gönderir ve $g \in G_x$'tir. Demek ki $\Delta(x)$, $G_x$'in bir yörüngesidir ve $\Delta \mapsto \Delta(x)$, orbitallerden $G_x$'in alt yörüngelerine birebir örten bir fonksiyondur. Köşegen $\{x\}$'e karşılık gelir.

Rank yalnızca tek noktalı bir küme üzerinde 1'dir. Rank ancak ve ancak $|X| \ge 2$ ise ve farklı noktalardan oluşan herhangi iki ikili birbirine götürülebiliyorsa, yani ancak ve ancak etki 2 kat geçişli ise 2'dir.

$\Delta$ bir orbitalse $\Delta^* = \{(y, x) : (x, y) \in \Delta\}$ da bir orbitaldir. Buna $\Delta$ ile *eşlenmiş* orbital denir ve çizgesinde bütün yaylar ters çevrilmiştir. $\Delta = \Delta^*$ ise yaylar iki yönde de gelir ve orbital çizgeyi yönsüz ayrıtlarla çizeriz.

::: example ex:prim-petersen (Beş noktadan on çift)
$S_5$, $\{1, 2, 3, 4, 5\}$'in iki elemanlı on $\{a, b\}$ alt kümesi üzerinde etki etsin. $\{1, 2\}$'nin sabitleyeni $1, 2$'yi ve $3, 4, 5$'i serbestçe permüte edebilir. Yörüngeleri $\{1, 2\}$'nin kendisi, $\{1, 2\}$ ile ayrık olan 3 çift ve onunla bir ortak elemanı olan 6 çifttir. Demek ki rank 3'tür ve alt yörüngelerin büyüklükleri 1, 3 ve 6'dır. Köşegen dışındaki iki orbital de kendisiyle eşlenmiştir. Birinci çizgede iki çift ayrıksa komşudur. Bu, 15 ayrıtlı Petersen çizgesidir. İkincisi onun 30 ayrıtlı tümleyenidir, bkz. @fig:prim-orbitals.
:::

::: figure fig:prim-orbitals {fig=a15-prim-orbitals width=0.98}
$S_5$'in on çift üzerindeki, köşegen dışındaki iki orbital çizgesi. Solda: iki çift ayrıksa birleştirilir ve bu Petersen çizgesini verir. Sağda: iki çiftin bir ortak elemanı varsa birleştirilir. İki resimde de 12 çiftinin komşuları doludur. Solda 3, sağda 6 komşu vardır. İki çizge de bağlantılıdır.
:::

::: example ex:prim-seven-orbitals (Ters dönmeyen oklar)
$G$, $a \in \{1, 2, 4\}$ olmak üzere $\mathbb{Z}/7$'nin 21 tane $t \mapsto at + b$ dönüşümünün grubu olsun. 0'ın sabitleyeninin yörüngeleri $\{0\}$, $\{1, 2, 4\}$ ve $\{3, 5, 6\}$'dır. $\{1, 2, 4\}$ için orbital çizgede $x$'ten $x + 1$'e, $x + 2$'ye ve $x + 4$'e birer yay gider. Farklı iki nokta arasında tam olarak bir yay vardır, çünkü $-1, -2, -4$ sayıları $6, 5, 3$'tür. Demek ki iki orbital birbiriyle eşlenmiştir. $G$'nin hiçbir elemanı iki noktanın yerlerini değiştirmez ve bu başka bir yoldan da açıktır: 21 tek sayıdır ve $G$'nin mertebesi çift sayı olan hiçbir elemanı yoktur.
:::

## Bağlantılı çizgeler ve ilkel gruplar

$G$'nin her elemanı her orbital çizgenin bir otomorfizmasıdır. Demek ki parçalara ayrılan bir çizge, noktaların bir bölünüşünü verir.

::: theorem thm:prim-higman (Higman ölçütü) {lean="none: not in Mathlib"}
$G$, $|X| \ge 2$ olan $X$ üzerinde geçişli olarak etki etsin. Etki ancak ve ancak köşegenden farklı her orbitalin orbital çizgesi bağlantılı ise ilkeldir. Burada bağlantılı, herhangi iki köşenin, yayların yönlerinin önemli olmadığı bir yolla birleştiği anlamına gelir.
:::

::: proof
$\Delta$'nın, köşegenden farklı ve çizgesi bağlantılı olmayan bir orbital olduğunu varsayalım. $B$, bir $x$ noktasının bağlantılı bileşeni olsun. Bir $g \in G$ elemanı çizgenin bir otomorfizmasıdır, bu yüzden bileşenleri bileşenlere gönderir. Böylece bileşenler bir blok sistemi oluşturur. $B$ bileşeni $X$ değildir ve birden fazla noktası vardır, çünkü $x$'te başlayıp başka bir noktada biten bir yay vardır. Demek ki etki ilkel değildir.

Tersine, $B$'nin $1 < |B| < |X|$ olan bir blok olduğunu varsayalım. İki farklı $x, y \in B$ noktasını ve $(x, y)$'nin $\Delta$ orbitalini alın. Çizgesinin bir yayı $(gx, gy)$ biçimindedir ve iki ucu da $gB$ bloğundadır. Demek ki hiçbir yay sistemin farklı bloklarını birleştirmez ve çizge bağlantılı değildir.
:::

$S_5$'in on çift üzerindeki etkisi için @fig:prim-orbitals içindeki iki çizge de bağlantılıdır. Demek ki etki ilkeldir ve bir çiftin sabitleyeni, mertebesi 12 olan bir grup, $S_5$'in maksimal bir alt grubudur. Şimdi altı çift üzerinde $S_4$'ü alın. $\{1, 2\}$ çifti yalnızca bir başka çiftle, $\{3, 4\}$ ile ayrıktır. Ayrık çiftlerin çizgesi birbirinden ayrı üç ayrıttan oluşur, bu yüzden bu etki ilkel değildir. Blokları bu üç ayrıttır.

## Okları izleyen yollar

Yönlü bir çizgede $x$'ten $y$'ye oklar boyunca gidebilmeniz, ama geri dönememeniz mümkündür. Sonlu bir grubun orbital çizgesinde bu olanaksızdır.

::: proposition prop:prim-strongly-connected (Bağlantılı olan güçlü bağlantılıdır) {lean="none: not in Mathlib"}
$G$ sonlu ve $X$ üzerinde geçişli olsun. $G$'nin bir orbital çizgesi bağlantılıysa herhangi bir $x$ noktasından herhangi bir $y$ noktasına, yayların yönlerini izleyen bir yol vardır.
:::

::: proof
$x \in X$ için $R(x)$, $x$'ten yaylar boyunca giden bir yolla ulaşabildiğiniz noktaların, $x$'in kendisiyle birlikte, kümesi olsun. $G$'nin elemanları yolları yollara gönderir, bu yüzden $gR(x) = R(gx)$ olur ve bütün $R(x)$ kümelerinin büyüklüğü aynıdır. $y \in R(x)$ ise $R(y) \subseteq R(x)$ olur, çünkü $x$'ten $y$'ye giden bir yol devam ettirilebilir. Büyüklükler eşit ve sonludur, bu yüzden $R(y) = R(x)$'tir. Özellikle $x \in R(y)$ olur. Demek ki $x$'ten $y$'ye bir yay gittiği her durumda $y$'den $x$'e geri dönen bir yol vardır. Bir yolun ters yönde kullandığı her yayın yerine böyle bir yol koyun. O zaman yönleri göz ardı eden bir yol, yönleri izleyen bir yola dönüşür.
:::

Sonluluk olmadan bu doğru değildir. $\mathbb{Z}$ kendi üzerinde ötelemelerle etki etsin. $(0, 1)$'in orbital çizgesi, bütün okları sağa giden sonsuz bir doğrudur ve bağlantılıdır. 1'den 0'a geri dönen bir yol yoktur.

Önermenin sayma için yararlı bir sonucu vardır. $G$, rankı $r$ olan ilkel bir grupsa bir $x$ noktasından öbür her noktaya, köşegen dışındaki herhangi bir orbital çizgenin yayları boyunca giden bir yolla ulaşılır. $x$'ten uzaklığı $j$ olan noktalar bir alt yörüngeler birleşimi oluşturur, bu yüzden en çok $r - 1$ farklı pozitif uzaklık vardır. @exr:prim-rank-bound bunu derece için bir sınıra dönüştürür.

::: check chk:prim-orbitals
1. $D_6$ dihedral grubu bir altıgenin köşeleri üzerinde etki eder. 0 köşesinin alt yörüngelerini ve rankı bulun. Hangi orbital çizgeler bağlantılıdır?
2. @ex:prim-seven-orbitals içindeki $\{1, 2, 4\}$ için orbital çizgede 1'den 0'a yaylar boyunca giden bir yol bulun. $G$ ilkel midir?
3. İlkel bir grubun rankı 4, alt yörüngelerinin büyüklükleri 1, 2, 2 ve 2'dir. Derecesi kaçtır? Böyle bir grubun adını verin.
:::
