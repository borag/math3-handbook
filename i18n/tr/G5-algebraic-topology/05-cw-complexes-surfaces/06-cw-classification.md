---
title: "Yüzeylerin sınıflandırılması"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/06-cw-classification.md
source_hash: "d374b321"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, her kapalı yüzeyin bir küre, simitlerin bir bağlantılı toplamı ya da projektif düzlemlerin bir bağlantılı toplamı olduğunu ve bunlardan hiçbir ikisinin homeomorf olmadığını ispatlar. İspat üç parçadan oluşur. İspatsız ifade ettiğimiz Radó teoremi yüzeyi üçgenlere böler. Üçgenler yapıştırılarak tek bir çokgen olur. Sonra kesme ve yapıştırma, çokgenin kelimesini bir normal biçime getirir.

## Üçgenlemeler

::: theorem thm:cw-rado (Radó teoremi) {lean="none: the proof needs the Schoenflies theorem, which Mathlib does not have"}
Her kapalı $S$ yüzeyi, uzunluğu $3$ olan kelimelerden oluşan bir $W$ ailesinin $X_W$ yüzeyine homeomorftur.
:::

$W$ ailesi $S$'nin bir *üçgenlemesidir*: yüzey sonlu sayıda üçgene bölünür ve bir üçgenin her kenarı tek bir başka kenara yapıştırılır. Radó teoremi 1925'te ispatladı [@rado1925]. İspat uzundur ve Schoenflies teoremine dayanır: düzlemdeki basit bir kapalı eğri bir kapalı diski sınırlar. Moise tam bir ispat verir [@moise1977], Thomassen ise çizge teorisiyle daha kısa bir ispat verir [@thomassen1992]. Bu cildin bütün yüzeyleri açıkça yazılmış kelimelerle gelir, bu yüzden onlar için teoreme hiçbir zaman ihtiyacımız yoktur.

Bir köşegen boyunca kesilmiş $a b a^{-1} b^{-1}$ karesi zaten tek köşeli, iki üçgenlik bir ailedir. Radó'nun üçgenlemeleri daha sıkıdır: farklı iki ayrıtın uç çiftleri farklıdır ve farklı iki üçgenin köşe kümeleri farklıdır. @fig:cw-triangulation, simidin yalnızca $7$ köşeli böyle bir üçgenlemesini gösterir. Onun için $V - E + F = 7 - 21 + 14 = 0$'dır; bu, simit karesinin değeridir. Köşelerin $\binom{7}{2} = 21$ çiftinin her biri bir ayrıttır. Aslında simidin hiçbir sıkı üçgenlemesinin köşe sayısı bundan az değildir. @cor:cw-distinct-surfaces sonucunun bir değişmez yaptığı $\chi = 0$ ve $3F = 2E$ ile $E = 3V$ elde ederiz ve $E \le \binom{V}{2}$ eşitsizliği $V \ge 7$ olmasını zorunlu kılar.

::: figure fig:cw-triangulation {fig=g5-cw-triangulation width=0.6}
Simidin, $a b a^{-1} b^{-1}$ karesi üzerinde çizilmiş, $7$ köşeli, $21$ ayrıtlı ve $14$ üçgenli bir üçgenlemesi. Köşeler $0, 1, \ldots, 6$'dır ve üçgenler, $7$ modülünde $i$ için $\{ i, i + 1, i + 3 \}$ ve $\{ i, i + 2, i + 3 \}$'tür. Her köşe çiftini bir ayrıt birleştirir.
:::

::: lemma lem:cw-one-polygon (Tek bir çokgen) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
$W$, $X_W$ yüzeyi bağlantılı olan bir kelime ailesi olsun. O zaman yapıştırma, $X_w \cong X_W$ ve $\chi(w) = \chi(W)$ olan tek bir $w$ kelimesi verir.
:::

::: proof
$W$'nin $F \ge 2$ kelimesi olsun. Hiçbir harfin iki farklı kelimede geçmediğini varsayın. O zaman bir kelimenin çokgeni, yapıştırmanın ötekilere hiç birleştirmediği bir küme oluşturur. Demek ki $X_W$, boş olmayan iki kapalı kümenin, yani iki parçanın görüntülerinin ayrık birleşimidir; bu, bağlantılılıkla çelişir. Böylece bir $u$ harfi iki kelimede geçer. Gerekirse birinin yerine tersini koyun; böylece kelimeler, devirli bir kaydırma farkıyla, $u X$ ve $u^{-1} Y$ olur. Bunları @lem:cw-cut-paste lemmasının 1. maddesiyle yapıştırın. Bu, $\chi$'yi korur ve $F$'yi bir azaltır. $F - 1$ adımdan sonra tek bir kelime kalır.
:::

## Bir kelimeyi okumak

Bir kelimenin iki verisi yüzeyini belirler: Euler karakteristiği ve türü. İlk adım bunları hesaplamaktır.

::: algorithm alg:cw-word (Bir kelimeyi okumak)
1. girdi: her harfin iki kez geçtiği, uzunluğu $k$ olan bir $w$ kelimesi
2. $i$. kenar $v_i$'den $v_{i+1}$'e gidecek biçimde köşeleri $v_0, \ldots, v_{k-1}$ diye numaralayın; indisler $k$ modülündedir
3. $i$. kenarın oku, üssü $+1$ ise $v_i$'de, $-1$ ise $v_{i+1}$'de başlar
4. kenarları $i$ ve $j$ olan her harf için okların iki başlangıcını ve iki bitişini bir birleştir-bul yapısında birleştirin
5. $V$ sınıfların sayısı, $E = k/2$ ve $\chi = V - E + 1$ olsun
6. hiçbir harf aynı üsle iki kez geçmiyorsa kelime yönlendirilebilirdir
7. $V$'yi, $\chi$'yi, türü ve adı döndürün: $\chi = 2$ için $S^2$, $g = (2 - \chi)/2$ ile $M_g$ ya da $h = 2 - \chi$ ile $N_h$
:::

`examples/G5/surfaces/surfaces.go` dosyasındaki `Classes`, `Euler`, `Orientable` ve `Classify` fonksiyonları bu algoritmayı izler. Testleri @sec:cw-surfaces kısmındaki kelimeleri kontrol eder: $a b a^{-1} b^{-1}$, $\chi = 0$ olan simittir, $a b a b$, $\chi = 1$ olan $\mathbb{R}P^2$'dir, $a b a b^{-1}$ ve $a a b b$ ise $\chi = 0$ olan Klein şişesidir. Algoritmanın son adımını, yani adı, aşağıdaki teorem haklı çıkarır.

## Hamleler

İspat bir kelimeyi dört hamleyle indirger. Birincisini @lem:cw-twisted verdi. Öteki üçü şunlardır.

::: lemma lem:cw-moves (Bir kelime üzerindeki hamleler) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
$A$, $P$, $Q$, $R$, $S$, $U$, $U_1$, $U_2$ alt kelimeleri göstersin ve $c$ ve $d$ yeni harfler olsun.

1. Sadeleştirme: $A$ boş değilse $X_{x x^{-1} A} \cong X_A$ olur.
2. Kulp: $X_{a P b Q a^{-1} R b^{-1} S} \cong X_{c d c^{-1} d^{-1} R Q P S}$ olur.
3. Köşe hamlesi: kelime, $a$ ve $b$ farklı harfler olmak üzere $a b U$ olsun; böylece $a$'nın öteki kenarı $U$'dadır. $U = U_1 a^{-1} U_2$ ise $X_{a b U} \cong X_{b c^{-1} U_2 c U_1}$ olur. $U = U_1 a U_2$ ise $X_{a b U} \cong X_{U_2 c U_1 c b^{-1}}$ olur.
:::

::: proof
Madde 1 için çokgeni $H = \{ z \in \mathbb{C} : |z| \le 1, \ \operatorname{Im} z \ge 0 \}$ kapalı üst yarım diski olarak alın. $x$'i $-1$'den $0$'a giden doğru parçasına, $x^{-1}$'i $0$'dan $1$'e giden doğru parçasına koyun; böylece iki ok da $0$'ı gösterir. Çifti yapıştırmak $-s$ ile $s$'yi özdeşleştirir. $A$'nın kenarlarını yarım çembere koyun. $z \mapsto z^2$ dönüşümü $H$'yi $D^2$ kapalı birim diski üzerine gönderir ve tam olarak $-s$ ile $s$'yi yapıştırır. Demek ki, @lem:cw-recognize lemmasındaki gibi, çifti yapıştırılmış $H$, sınır çemberi iki ucu birleştirilmiş yarım çember olan $D^2$ diskidir. $-1$ ve $1$ uçları, iki okun başlangıçları olarak, $X_{x x^{-1} A}$'da da yapıştırılır. Demek ki iki yüzey de $A$ sınır kelimesi yapıştırılmış $D^2$'dir.

Madde 2 için $a$'nın başlangıcından $a^{-1}$'in bitişine giden bir $c$ yayı boyunca kesin. Parçalar $a P b Q a^{-1} c^{-1}$ ve $c R b^{-1} S$'dir. Bunları $b$ boyunca yapıştırın; bu, $Q a^{-1} c^{-1} a P S c R$ verir. Şimdi $c^{-1}$'in başlangıcından $S$'nin bitişine giden bir $d$ yayı boyunca kesin. Parçalar $c^{-1} a P S d^{-1}$ ve $d c R Q a^{-1}$'dir. Bunları $a$ boyunca yapıştırın; bu, $P S d^{-1} c^{-1} d c R Q$ verir. Devirli bir kaydırma ve $d^{-1}$'i $c$, $c^{-1}$'i $d$ diye adlandırmak iddiayı verir.

Madde 3 için $a$'nın başlangıcından $b$'nin bitişine giden bir $c$ yayı boyunca kesin. Parçalar $a b c^{-1}$ üçgeni ve $c U$'dur. Birinci durumda bunları $a$ boyunca yapıştırın: $a \, b c^{-1}$ ve $a^{-1} U_2 c U_1$ kelimeleri $b c^{-1} U_2 c U_1$ verir. İkinci durumda üçgenin yerine tersini, $c b^{-1} a^{-1}$'i koyun ve $a$ boyunca yapıştırın: $a \, U_2 c U_1$ ve $a^{-1} c b^{-1}$ kelimeleri $U_2 c U_1 c b^{-1}$ verir.
:::

Hamleler $\chi$'yi korur, çünkü kesme ve yapıştırma onu korur. Bir sadeleştirme bir harfi ve bir köşe sınıfını, yani $x$ ile $x^{-1}$ arasındaki köşenin sınıfını kaldırır. Hamleler türü de korur. Bir sadeleştirme bükülmemiş bir çifti kaldırır. Bir kulp hamlesi, bükülmemiş $a$ ve $b$ çiftlerinin yerine bükülmemiş $c$ ve $d$ çiftlerini koyar ve öteki bütün harflerin üslerini korur. Birinci köşe hamlesi, bükülmemiş $a$ çiftinin yerine bükülmemiş $c$ çiftini koyar. İkincisi bükülmüş $a$ çiftiyle başlar ve bükülmüş $c$ çiftiyle biter, bu yüzden kelime önce de sonra da yönlendirilebilir değildir. @lem:cw-twisted lemmasındaki bükülmüş çift hamlesinin iki tarafında da bükülmüş bir çift vardır.

Köşe hamlesi köşeleri değiştirir. $v$, $a$ ile $b$ arasındaki, $C$ sınıfındaki köşe ve $v'$, $b$'den sonraki, bir $C' \neq C$ sınıfındaki köşe olsun. $v$'deki köşe üçgenle birlikte gider ve yapıştırma onu, öteki $a$ kenarının öteki ucundaki, yine $C$'de olan köşeyle birleştirir. Üçgen çokgene $v'$'de yeni bir köşe getirir. Demek ki $C$ sınıfı bir köşe kaybeder, $C'$ sınıfı bir köşe kazanır ve öteki sınıflar köşelerini korur.

## Normal biçim

::: theorem thm:cw-classification (Yüzeylerin sınıflandırılması) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
$w$ bir çokgen kelimesi olsun. O zaman $X_w$; $S^2$, $g \ge 1$ için $M_g$ ve $h \ge 1$ için $N_h$ yüzeylerinden tek bir tanesine homeomorftur. $w$ yönlendirilebilir ise bu, $\chi(w) = 2$ için $S^2$ ve $\chi(w) = 2 - 2g$ için $M_g$'dir. $w$ yönlendirilebilir değilse $\chi(w) = 2 - h$ için $N_h$'dir.
:::

::: proof
$w$'yi @lem:cw-moves ve @lem:cw-twisted lemmalarının hamleleriyle değiştiriyoruz. Bunlar yüzeyi, türü ve $\chi$'yi korur. Demek ki listedeki bir kelimeye ulaşmak yeter.

Adım 1. Kelimenin uzunluğu en az $4$ olduğu sürece, devirli olarak komşu olan $x x^{-1}$ çiftlerini sadeleştirin. Kelime $x x^{-1}$ olursa $X_w \cong S^2$ olur ve dururuz.

Adım 2. $V \ge 2$ olsun. Tek bir $v$ köşesi olan bir köşe sınıfı, $v$'deki iki kenarın $x$ ve $x^{-1}$ olduğu anlamına gelir. Gerçekten, @prop:cw-word-surface önermesinin ispatı gereğince, $v$'ye varan kenar $v$'den ayrılan kenara, $v$ köşesi yine $v$'ye gelecek biçimde yapıştırılır. Demek ki adım 1'e göre her sınıfın en az iki köşesi vardır. Bütün köşeleri içermeyen bir $C$ sınıfı seçin. $C$'nin bir $v$ köşesinden sonra, $C$'nin dışında bir $v'$ köşesi gelir. $a$ ve $b$, $v$'den önceki ve sonraki kenarlar olsun. Bunlar farklı harflerdir: $a = b^{-1}$ bir sadeleştirmeye izin verirdi, $a = b$ ise $v$ ile $v'$'yü aynı sınıfa koyardı. Bir köşe hamlesi uygulayın. $C$ sınıfı bir köşe kaybeder, bu yüzden sonlu sayıda hamleden sonra tek bir köşesi olur ve bir sadeleştirme onu kaldırır. Kelime $x x^{-1}$ ise ya da olursa, adım 1'deki gibi $X_w \cong S^2$ olur ve dururuz. Aksi hâlde $V$ bir azalır. $V = 1$ olana kadar tekrarlayın. O zaman hiçbir sadeleştirme mümkün değildir, çünkü sadeleştirme tek köşeli bir sınıf gerektirirdi.

Adım 3. $x$, iki kenarı komşu olmayan bükülmüş bir çift olsun. @lem:cw-twisted lemmasını uygulayın. Bu, $y y$ bloğunu oluşturur ve önceki her $z z$ bloğu ya $A$'nın ya da $B$'nin içindedir, bu yüzden, belki $z^{-1} z^{-1}$ olarak, bir blok kalır. Hamle $\chi$'yi ve $E$'yi korur, bu yüzden $V$, $1$ olarak kalır. Bütün bükülmüş çiftler blok olana kadar tekrarlayın.

Adım 4. $a$, bir $c d c^{-1} d^{-1}$ bloğunun parçası olmayan bükülmemiş bir çift olsun. Kelimeyi $a P a^{-1} Q$ olarak yazın. Blokların dışındaki bir bükülmemiş $b$ çiftinin bir kenarı $P$'de, bir kenarı $Q$'dadır. Öyle olmasaydı, $P$'nin her harfinin iki kenarı da $P$'de olurdu, çünkü bloklar hiçbir zaman $a$'yı içermez. O zaman $a$'nın bitişinden $a^{-1}$'in başlangıcına kadar olan köşeler, $P$'nin kenarları ve $a$ çifti tarafından, yalnızca kendi aralarında yapıştırılırdı. Demek ki $a$'nın başlangıcını içermeyen bir sınıf oluştururlardı; bu, $V = 1$ ile çelişir. $a$ ve $b$'ye kulp hamlesini uygulayın. Bu, bir $c d c^{-1} d^{-1}$ bloğu oluşturur ve önceki bloklar $P$, $Q$, $R$ ya da $S$'nin içindedir, bu yüzden blok kalırlar. Bütün çiftler bloklarda olana kadar tekrarlayın.

Adım 5. Artık kelime, $x x$ ve $c d c^{-1} d^{-1}$ bloklarının devirli bir listesidir. İki tür de bulunuyorsa bükülmüş bir blok, ikinci türden bir bloğun yanındadır. Gerekirse kelimenin yerine tersini koyun; böylece kelime, devirli bir kaydırma farkıyla, $x x a b a^{-1} b^{-1} R$ olur. @prop:cw-three-crosscaps önermesinin ispatındaki dört hamle, üç bükülmüş bloklu ve $R$ ya da $R^{-1}$'li bir kelime verir; bu yine blokların bir listesidir. Demek ki ikinci türden blokların sayısı bir azalır. Yalnızca bir tür kalana kadar tekrarlayın.

Artık kelime ya $g$ tane $c d c^{-1} d^{-1}$ bloğunun bir listesidir ve adlar değiştirildikten sonra $M_g$'dir, ya da $h$ tane $x x$ bloğunun bir listesidir ve $N_h$'dir. $\chi = 2 - 2g$ ya da $\chi = 2 - h$ değeri $g$'yi ya da $h$'yi belirler. Son olarak, @cor:svk-abelianization-distinguishes gereğince listedeki yüzeylerden hiçbir ikisi homeomorf değildir.
:::

@fig:cw-surface-list listenin ilk yüzeylerini çizer.

::: figure fig:cw-surface-list {fig=g5-cw-surface-list width=1}
Listenin yüzeyleri. (a) $S^2$ küresi, kelimesi $a a^{-1}$. (b) $M_1$ simidi, kelimesi $a b a^{-1} b^{-1}$. (c) Cinsi $2$ olan $M_2$ yüzeyi. (d) $N_1$ projektif düzlemi, kelimesi $a a$; antipodal sınır noktaları yapıştırılmış bir disk olarak çizilmiştir. (e) $N_2$ Klein şişesi, kelimesi $a b a b^{-1}$; kendi içinden geçen bir tüp olarak çizilmiştir ve $\mathbb{R}^3$'e hiçbir gömme bundan kaçınamaz.
:::

İspat bir algoritmadır; `examples/G5/surfaces/surfaces.go` dosyasındaki `NormalForm` bunu yürütür.

::: algorithm alg:cw-normal-form (Bir kelimenin normal biçimi)
1. girdi: bir $w$ çokgen kelimesi
2. komşu bir $x x^{-1}$ çifti bulunduğu ve uzunluk en az $4$ olduğu sürece onu sadeleştirin
3. uzunluk $2$ ve kelime $x x^{-1}$ ise $S^2$ döndürün
4. $V \ge 2$ olduğu sürece, köşe sayısı en az olan bir sınıfın bir köşesine bir köşe hamlesi uygulayın ve yeniden sadeleştirin
5. blok olmayan bükülmüş bir çift olduğu sürece bükülmüş çift hamlesini uygulayın
6. blokta olmayan bükülmemiş bir çift olduğu sürece kulp hamlesini, onu ayıran bir çiftle uygulayın
7. bükülmüş bir blok bir kulp bloğunun yanında durduğu sürece ikisinin yerine üç bükülmüş blok koyun
8. adları $a_1 b_1 a_1^{-1} b_1^{-1} \cdots$ ya da $a_1 a_1 a_2 a_2 \cdots$ olacak biçimde değiştirilmiş kelimeyi döndürün
:::

Testler algoritmayı, harfleri ilk kez alfabe sırasıyla ve $+1$ üssüyle geçen, $4$ çiftli $1680$ kelimenin hepsi üzerinde çalıştırır. Her sonucun normal biçimde olduğunu ve her adımın @alg:cw-word algoritmasının verdiği adı koruduğunu kontrol ederler. Örneğin $a b c b a c$ altıgeni $N_3$'tür. Onda üç çiftin hepsi bükülmüştür ve adım 5 onu $x x y y z z$'ye dönüştürür.

Her adım bir ölçüyü azaltır. Köşe hamleleri seçilen sınıftaki köşelerin sayısını azaltır, bükülmüş çift hamleleri ve kulp hamleleri blokların sayısını artırır, adım 7 ise kulp bloklarının sayısını azaltır. Demek ki algoritma durur.

## Yüzeyler farklıdır

Radó teoremiyle birlikte @thm:cw-classification, **yüzeyler için sınıflandırma teoremi**ni (classification theorem for surfaces), yani aşağıdaki @cor:cw-distinct-surfaces sonucunu verir. Bu sonuç türü ve Euler karakteristiğini, kelimenin değil yüzeyin özellikleri yapar.

::: proposition prop:cw-surface-groups (Yüzeylerin grupları) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
$w$ bir çokgen kelimesi olsun. $\pi_1(X_w)$ grubunun $2 - \chi(w)$ üreteçli ve bir bağıntılı bir sunumu vardır. Değişmelileştirmesi, $w$ yönlendirilebilir ise $\mathbb{Z}^{2 - \chi(w)}$, değilse $\mathbb{Z}^{1 - \chi(w)} \oplus \mathbb{Z}/2$'dir.
:::

::: proof
@prop:cw-word-surface gereğince $X_w$; $V$ köşesi, $E$ ayrıtı ve bir $2$-hücresi olan bir CW kompleksidir. $1$-iskeletin bir maksimal ağacının $V - 1$ ayrıtı vardır. Demek ki @prop:cw-presentation, $E - V + 1 = 2 - \chi(w)$ üreteç ve bir bağıntı verir. Değişmelileştirme için @thm:cw-classification, $X_w$'yi $S^2$, $M_g$ ya da $N_h$ ile özdeşleştirir. @cor:svk-abelianization-distinguishes gereğince değişmelileştirmeler $0$, $\mathbb{Z}^{2g}$ ve $\mathbb{Z}^{h-1} \oplus \mathbb{Z}/2$'dir. $\chi = 2$, $2 - 2g$ ve $2 - h$ ile bunlar belirtilen gruplardır.
:::

::: corollary cor:cw-distinct-surfaces (Kapalı yüzeyleri iki değişmez belirler) {lean="none: the proof needs the classification of surfaces, which this library has not stated yet"}
Her kapalı $S$ yüzeyi $S^2$, $M_g$ ve $N_h$ yüzeylerinden tek bir tanesine homeomorftur. $S$ ve $S'$ kapalı yüzeyleri için şunlar denktir.

1. $S$ ve $S'$ homeomorftur.
2. $S$ ve $S'$ aynı homotopi tipine sahiptir.
3. $\pi_1(S)$ ve $\pi_1(S')$'nün değişmelileştirmeleri izomorftur.
4. $S$ ve $S'$'nün kelimelerinin türü ve Euler karakteristiği aynıdır.
:::

::: proof
@thm:cw-rado ve @lem:cw-one-polygon gereğince $S$, bir $w$ kelimesi için $X_w$'ye homeomorftur ve @thm:cw-classification onu listeye yerleştirir. Homeomorf uzayların homotopi tipi aynıdır, bu yüzden 1, 2'yi gerektirir; @thm:fgrp-homotopy-invariance gereğince de 2, 3'ü gerektirir. @prop:cw-surface-groups gereğince değişmelileştirme türü burulma kısmından, $\chi$'yi de rankından verir. Demek ki 3, 4'ü gerektirir. @thm:cw-classification gereğince tür ve $\chi$ listedeki adı verir, bu yüzden 4, 1'i gerektirir.
:::

Demek ki kapalı bir yüzeyin $\chi(S)$ Euler karakteristiği iyi tanımlıdır: $S$'nin her kelimesi ve her üçgenlemesi aynı sayıyı verir. Kapalı bir yüzey, $S^2$'ye ya da bir $M_g$'ye homeomorf ise *yönlendirilebilir* diye adlandırılır. $S \cong M_g$ için $g$ sayısı $S$'nin *cinsidir*; $S^2$'nin cinsi $0$'dır ve $\chi(S) = 2 - 2g$ olur. $S \cong N_h$ için $h$ sayısı çapraz başlıkların sayısıdır ve $\chi(S) = 2 - h$ olur. Örneğin $T^2 \# \mathbb{R}P^2$ yönlendirilebilir değildir ve $\chi = -1$'dir, bu yüzden, @prop:cw-three-crosscaps önermesinin hamlelerle bulduğu gibi, $N_3$'tür. @prop:cw-sum-words gereğince $M_g \# M_{g'} \cong M_{g + g'}$ ve $N_h \# N_{h'} \cong N_{h + h'}$ olur; @exr:cw-handle-crosscap ise $M_g \# N_h \cong N_{2g + h}$ olduğunu gösterir. Her durumda $\chi(S \# S') = \chi(S) + \chi(S') - 2$ olur.

::: check chk:cw-classification
1. $a b c a^{-1} b^{-1} c^{-1}$ kelimesinin yüzeyini @alg:cw-word ile, sonra hamlelerle bulun.
2. $M_2 \# \mathbb{R}P^2$ hangi yüzeydir? $N_3 \# T^2$ hangi yüzeydir?
3. Kapalı bir yüzeyin grubunun değişmelileştirmesi $\mathbb{Z}^3 \oplus \mathbb{Z}/2$'dir. Bu hangi yüzeydir ve Euler karakteristiği nedir?
:::
