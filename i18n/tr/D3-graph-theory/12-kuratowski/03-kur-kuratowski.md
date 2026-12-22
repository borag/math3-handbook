---
title: Kuratowski teoremi
source: content/D3-graph-theory/12-kuratowski/03-kur-kuratowski.md
source_hash: "b9fa0d3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi D1'in @thm:col-kuratowski olarak ifade ettiği teoremi ispatlıyoruz. İspat C. Thomassen'e aittir [@thomassen1981]. İspat, teoremi 3-bağlantılı çizgelere indirger, Thomassen'in lemmasıyla (@thm:kcon-contractible-edge) bir ayrıtı daraltır, daha küçük çizgeyi tümevarımla çizer ve sonra ayrıtı yeniden açar.

::: theorem thm:kur-kuratowski (Kuratowski teoremi) {lean="none: Kuratowski's theorem is not in Mathlib, and it needs plane drawings"}
Bir çizge ancak ve ancak Kuratowski alt çizgesi yoksa düzlemseldir.
:::

Düzlemsel bir çizgenin Kuratowski alt çizgesi yoktur. Bu, @cor:col-k5-k33 ile @def:kur-subdivision tanımından sonraki açıklamadan çıkar. Kısmın geri kalanı karşıt yönü ispatlar. Karşıt yönün sağlanmadığını varsayalım ve $G$, düzlemsel olmayan, Kuratowski alt çizgesi bulunmayan ve en az sayıda ayrıtı olan bir çizge olsun. Çelişkiye iki adımda ulaşırız.

## 3-bağlantılı çizgelere indirgeme

::: lemma lem:kur-three-connected-reduction (En küçük karşı örnek 3-bağlantılıdır) {lean="none: a step in the proof of Kuratowski's theorem, which needs plane drawings"}
$G$ çizgesi 3-bağlantılıdır.
:::

::: proof
$G$'den yalıtılmış köşeleri silebiliriz. En çok dört köşeli çizgeler düzlemseldir, bu yüzden $G$'nin en az beş köşesi vardır. $G$'nin alt çizgelerinde Kuratowski alt çizgesi yoktur, bu yüzden $G$'den daha az ayrıtlı her alt çizge düzlemseldir.

Önce $G$'nin 2-bağlantılı olmadığını varsayalım. O zaman $G = G_1 \cup G_2$ olur. Burada $G_1$ ve $G_2$'nin ayrıtları vardır ve en çok bir $x$ köşesini paylaşırlar. Her $G_i$'nin $G$'den daha az ayrıtı vardır, bu yüzden düzlemseldir. @thm:kur-plane-facts teoreminin 3. maddesi gereğince $G_2$'yi, $x$ dış yüzünde olacak biçimde çizeriz. Bu çizimi küçültün ve $G_1$'in $x$ noktasındaki bir yüzünün içine koyun. $x$'in iki kopyası aynı noktada olsun. Ortak köşe yoksa $G_1$'in herhangi bir yüzü uygundur. Bu, $G$'nin bir çizimidir ve bir çelişkidir.

Şimdi $G$'nin 2-bağlantılı olduğunu ve bir $\{x, y\}$ ayırıcı kümesi bulunduğunu varsayalım. O zaman $G = G_1 \cup G_2$ olur. Burada $G_1$ ve $G_2$ yalnızca $x$ ve $y$'yi paylaşır ve her birinin $\{x, y\}$ dışında bir köşesi vardır. $H_i = G_i + xy$ olsun. $xy$ ayrıtı yoksa eklenir. $G_2$'nin $\{x, y\}$ dışındaki bir köşesinin derecesi en az 2'dir, bu yüzden $G_2$'nin en az iki ayrıtı vardır ve $H_1$'in $G$'den daha az ayrıtı vardır. Aynısı $H_2$ için de geçerlidir.

$H_1$'in bir $K$ Kuratowski alt çizgesi olsaydı, $G_1$'in Kuratowski alt çizgesi olmadığından $K$, $xy$ ayrıtını kullanırdı. 2-bağlantılılık gereğince $G_2$'de, $\{x, y\}$ dışındaki bir köşeden geçen, $x$'ten $y$'ye giden bir yol vardır. $xy$ yerine bu yolu koyarsak $G$'nin bir Kuratowski alt çizgesini elde ederiz. Böylece $H_1$'in ve aynı biçimde $H_2$'nin Kuratowski alt çizgesi yoktur ve $G$'nin seçimi gereğince ikisi de düzlemseldir. $H_2$'yi, $xy$ dış yüzünde olacak biçimde çizin. Bu çizimi $H_1$'in $xy$ ayrıtındaki bir yüzünün içine, $xy$'nin iki kopyası çakışacak biçimde koyun. $G$, $xy$'yi içermiyorsa sonra $xy$'yi silin. Bu, $G$'nin bir çizimidir ve bir çelişkidir.
:::

## Tümevarım adımı

@lem:kur-three-connected-reduction gereğince $G$ 3-bağlantılıdır. $K_4$ düzlemsel olduğundan $G \ne K_4$ olur. @thm:kcon-contractible-edge gereğince $G$'nin, $G/e$ 3-bağlantılı olacak biçimde bir $e = xy$ ayrıtı vardır. $G/e$ çizgesinin $G$'den daha az ayrıtı vardır ve @lem:kur-contraction gereğince Kuratowski alt çizgesi yoktur. Bu yüzden $G/e$ düzlemseldir. Bir sonraki lemma $G$'nin düzlemsel olduğunu gösterir. Bu, @thm:kur-kuratowski teoremini ispatlayan çelişkidir.

::: lemma lem:kur-extend-embedding (Bir ayrıtı yeniden açmak) {lean="none: needs plane drawings and their faces"}
$G$, Kuratowski alt çizgesi olmayan 3-bağlantılı bir çizge olsun ve $e = xy$, $G/e$ çizgesi 3-bağlantılı ve düzlemsel olacak biçimde bir ayrıt olsun. O zaman $G$ düzlemseldir.
:::

::: proof
$G/e$'yi çizin ve $z$, $e$'nin dönüştüğü köşe olsun. $G/e - z$ çizgesi 2-bağlantılıdır, bu yüzden @prop:kur-face-cycles gereğince $G/e - z$'nin $z$ noktasını içeren yüzü bir $C$ döngüsüyle sınırlanır. $z$'nin bütün komşuları $C$ üzerindedir, çünkü $z$'den onlara giden yaylar bu yüzün içinden geçer. $X$, $x$'in $G$'deki $y$ dışındaki komşularının kümesi, $Y$ de $y$'nin $x$ dışındaki komşularının kümesi olsun. İkisi de $C$ üzerindedir ve $G$'nin en küçük derecesi en az 3 olduğundan $|X|, |Y| \ge 2$ olur.

$x_1, \dots, x_k$, $X$'in köşeleri olsun ve $C$ üzerindeki sıralarıyla dizilsin. Her $i$ için $P_i$, $C$'nin $x_i$'den $x_{i+1}$'e giden ve $X$'in başka köşesini içermeyen yolu olsun. Burada $x_{k+1} = x_1$ alınır. Üç durum ortaya çıkar.

**Durum 1: $Y$'nin tamamı aynı $P_i$ yolu üzerindedir.** $z$'den $Y \setminus X$ köşelerine giden yayları silin ve $z$'ye artık $x$ deyin. Geriye kalan çizimde $x$'ten $x_i$'ye ve $x_{i+1}$'e giden yaylar ile $P_i$ yolu bir $F$ yüzünü sınırlar. $y$'yi $F$ içinde $x$'e yakın bir yere koyun ve onu $x$'e kısa bir doğru parçasıyla bağlayın. Her $u \in Y$ için $yu$ ayrıtını, $z$'den $u$'ya giden eski yay boyunca, ona yakın ve $F$ içinde çizin. @fig:kur-thomassen içindeki resim bunu gösteriyor. $G$'nin bir çizimini elde ederiz.

**Durum 2: $X$ ve $Y$'nin üç ortak köşesi $u_1, u_2, u_3$ vardır.** $C$ döngüsü, bu köşeler arasındaki üç yolun birleşimidir. Bu yollar, $x$'ten ve $y$'den $u_1, u_2, u_3$'e giden ayrıtlar ve $xy$ ayrıtıyla birlikte, $x, y, u_1, u_2, u_3$ dal köşeleriyle $K_5$'in bir altbölüntüsünü oluşturur.

**Durum 3: $y_1, y_2 \in Y$ ve $x_i, x_j \in X$ vardır; bunlar dört farklı köşedir ve $C$ çevresinde $y_1, x_i, y_2, x_j$ sırasındadır.** $C$'nin bu köşeler arasındaki dört yolunu ve $x x_i$, $x x_j$, $y y_1$, $y y_2$ ve $xy$ ayrıtlarını alın. Bunlar, $\{x, y_1, y_2\}$ ve $\{y, x_i, x_j\}$ parçalarıyla $K_{3,3}$'ün bir altbölüntüsünü oluşturur.

$G$'nin Kuratowski alt çizgesi olmadığı için 2. ve 3. durumlar olamaz. @fig:kur-thomassen-cases içindeki resim bu iki alt çizgeyi gösteriyor. Geriye üç durumdan birinin her zaman geçerli olduğunu göstermek kalıyor. 1. durumun sağlanmadığını varsayalım. $Y$'nin $X$ içinde olmayan bir $y_1$ köşesi varsa, bu köşe bir $P_i$ yolunun uç noktaları dışındaki bir yerinde bulunur. 1. durum sağlanmadığından $Y$'nin bir $y_2$ köşesi $P_i$ üzerinde değildir ve $y_1, x_{i+1}, y_2, x_i$ 3. durumdur. $Y \subseteq X$ ve $|Y| \ge 3$ ise 2. durum geçerlidir. $Y = \{x_a, x_b\} \subseteq X$ ise, 1. durum sağlanmadığından bu iki köşe $X$ içinde ardışık değildir. Bu yüzden $C$'nin bu iki köşe arasındaki iki yolunun her biri $X$'in bir köşesini içerir ve bu iki köşeyle 3. duruma ulaşırız.
:::

::: figure fig:kur-thomassen {fig=d3-kur-thomassen width=1.0}
@lem:kur-extend-embedding lemmasının 1. durumu. (a) $G/e$'nin çizimi: $C$ döngüsünün içinde $z$ köşesi, $x$'in komşuları $x_1, \dots, x_4$ (noktalar) ve $y$'nin komşuları (kareler); $y$'nin komşularının hepsi $x_1$'den $x_2$'ye giden $P_1$ yolu üzerindedir. (b) $G$'nin çizimi: $x$, $z$'nin yerini alır; $y$, $x_1$ ve $x_2$'ye giden yayların arasında durur ve $P_1$'e giden yaylarını korur.
:::

::: figure fig:kur-thomassen-cases {fig=d3-kur-thomassen-cases width=1.0}
@lem:kur-extend-embedding lemmasının kalın çizilmiş diğer iki durumu. (a) $x$ ve $y$'nin $C$ üzerindeki üç ortak komşusu $u_1, u_2, u_3$, $K_5$'in bir altbölüntüsünü verir. (b) $y_1, x_i, y_2, x_j$ komşuları $C$ çevresinde dönüşümlü sırada olduğunda $K_{3,3}$'ün bir altbölüntüsü elde edilir.
:::

Bu, @thm:kur-kuratowski teoreminin ispatını tamamlar. İspat, kılık değiştirmiş bir algoritmadır: ayrıtları $K_4$'e inene kadar daraltır, geri dönerken ya çizimi genişletir ya da bir Kuratowski alt çizgesi bulur.

## Wagner teoremi

K. Wagner teoremi 1937'de minörlerle ifade etti [@wagner1937].

::: theorem thm:kur-wagner (Wagner teoremi) {lean="none: rests on Kuratowski's theorem and graph minors"}
Bir çizge ancak ve ancak minör olarak ne $K_5$'i ne de $K_{3,3}$'ü içeriyorsa düzlemseldir.
:::

::: proof
@thm:kur-k5-k33-minor gereğince $G$'nin ancak ve ancak bir Kuratowski alt çizgesi varsa bir $K_5$ ya da $K_{3,3}$ minörü vardır. @thm:kur-kuratowski gereğince bu, ancak ve ancak $G$ düzlemsel değilse olur.
:::

Wagner biçimi, düzlemsel çizgelerin minör-kapalı ailesine (@thm:kur-minor-closed) uyar: aile, içinde olmayan iki çizgeyle betimlenir ve minör olarak bunların hiçbirini içermeyen her çizgeyi kapsar. Notlar bu fikrin ne kadar ileri gittiğini anlatır.

Petersen çizgesi düzlemsel değildir: onda @fig:kur-minor içindeki $K_5$ minörü ve @fig:kur-subdivision içindeki $K_{3,3}$ altbölüntüsü vardır.

::: check chk:kur-kuratowski
1. @lem:kur-three-connected-reduction ispatının hangi adımı, $H_2$ çiziminin dış yüzünde $xy$ ayrıtının bulunmasını gerektirir?
2. $X$'in ardışık köşeleri için $Y = \{x_i, x_{i+1}\}$ olduğunda @lem:kur-extend-embedding lemmasının hangi durumu geçerlidir?
3. @lem:kur-extend-embedding ispatı, $G/e$'nin yalnızca düzlemsel değil 3-bağlantılı olduğunu nerede kullanır?
:::
