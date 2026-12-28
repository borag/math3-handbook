---
title: Bir çokgeni başka bir çokgene kesmek
source: content/S16-euclidean-geometry/10-area-of-polygons/06-ara-bolyai.md
source_hash: "ede0f4fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki ikinci soruya dönüyoruz. L şekli, kenarı $\sqrt3$ olan karenin oluşturulacağı parçalara kesilebilir mi?

::: definition def:ara-equidecomposable (Eş parçalanabilir)
$P$ ve $Q$ çokgensel bölgeleri verilsin. $P$, birbiriyle örtüşmeyen $T_1, \dots, T_n$ üçgensel bölgelerine, $Q$ da birbiriyle örtüşmeyen $T_1', \dots, T_n'$ üçgensel bölgelerine ayrılabiliyor ve her $k$ için $T_k \cong T_k'$ oluyorsa $P$ ile $Q$ **eş parçalanabilir**dir.
:::

Sözle: $P$'yi parçalara keseriz, her parçayı bir izometri ile taşırız ve parçaları örtüşmeden birleştirip $Q$'yu elde ederiz. Parçalar yalnızca üçgen olmak zorunda değildir, çokgen de olabilir. Çünkü her çokgensel parça, $P$'de ve $Q$'da aynı biçimde üçgenlere daha da kesilebilir. Aksiyom 7 (b) ve (c) bir yönü hemen verir.

::: proposition prop:ara-equal-area (Eş parçalanabilir bölgelerin alanları eşittir)
$P$ ve $Q$ eş parçalanabilirse $\operatorname{A}(P) = \operatorname{A}(Q)$ olur.
:::

::: proof
Tanımdaki gösterimle, Aksiyom 7 (c) gereği $\operatorname{A}(P) = \operatorname{A}(T_1) + \dots + \operatorname{A}(T_n)$ olur. $T_k'$ ile aynı toplam $\operatorname{A}(Q)$'yu verir. Terimler Aksiyom 7 (b) gereği ikişer ikişer eşittir.
:::

Karşıtı şaşırtıcıdır. Farkas Bolyai ve Paul Gerwien bunu 1830'larda ispatladı [@ciesielska2018].

::: theorem thm:ara-bolyai (Bolyai ve Gerwien)
Alanları eşit olan iki çokgensel bölge eş parçalanabilirdir.
:::

İspat dört adımdan oluşur. İlk üçünü tam olarak ispatlıyoruz, sonuncusunu taslak olarak veriyoruz.

## 1. adım: bir üçgenden bir dikdörtgene

::: lemma lem:ara-triangle-rectangle (Bir üçgenden bir dikdörtgene)
Her üçgen, bir kenarı üçgenin en uzun kenarı, öbür kenarı o kenara ait yüksekliğin yarısı olan bir dikdörtgenle eş parçalanabilirdir.
:::

::: proof
$AB$, $ABC$ üçgeninin en uzun kenarı olsun ve $h$ bu kenara ait yükseklik olsun. $A$ ve $B$ köşelerindeki açılar dardır: $A$'daki açı dik ya da geniş olsaydı, karşısındaki $BC$ kenarı @cor:iso-longest-side gereği $AB$'den uzun olurdu. $M$ ve $N$, sırasıyla $CA$ ve $CB$ kenarlarının orta noktaları olsun. Orta taban teoremi (@thm:pgm-midpoint) gereği $MN \parallel AB$ ve $MN = \tfrac12 AB$ olur. $P$, $C$'den $MN$ doğrusuna indirilen dikmenin ayağı olsun (@fig:ara-triangle-rectangle (a)).

Önce $P$'nin $M$ ile $N$ arasında olduğunu gösterelim. $\angle CMN$, $MN$ ve $AB$ paralelleri üzerindeki yöndeş açılar olarak dar $\angle A$'ya eşittir (@thm:pll-parallel-alternate). Aynı biçimde $\angle CNM = \angle B$ de dardır. $P = N$ ise $\angle CNM$ diktir. $N$, $M$ ile $P$ arasındaysa $CNP$ üçgeninin $P$'de dik açısı vardır, bu yüzden $\angle CNP$ dardır (@cor:pll-one-obtuse) ve onunla komşu bütünler açı olan $\angle CNM$ geniştir. İki durum da $\angle CNM = \angle B$ ile çelişir. $M$ tarafındaki durumlar da aynıdır. Demek ki $CP$ doğru parçası, $CMN$ üçgenini $CMP$ ve $CNP$ dik üçgenlerine ayırır.

Şimdi $CMP$ üçgenine $M$ etrafında yarım dönüş yaptırın. $M'$, $MP$'nin zıt ışını üzerinde $MM' = MP$ olan nokta olsun. $CMP$ ve $AMM'$ üçgenlerinde $CM = AM$, $MP = MM'$ ve $M$'deki ters açılar eşittir. Bu yüzden KAK eşlik kuralı ile eştirler (@def:cgr-axiom-sas) ve $\angle AM'M = \angle CPM = 90^\circ$ olur. Aynı biçimde, $NP$'nin zıt ışını üzerinde $NN' = NP$ olan $N'$ noktası, $N'$'de dik açısı olan $\triangle CNP \cong \triangle BNN'$ eşliğini verir.

$AM'$ ve $BN'$ doğru parçalarının ikisi de $MN$ doğrusuna diktir, bu yüzden paraleldir. $M'N'$ ise $AB$'ye paralel olan $MN$ doğrusu üzerindedir. Demek ki $ABN'M'$, $M'$ ve $N'$'de dik açıları olan bir paralelkenardır, yani bir dikdörtgendir ve $M'N'$ kenarı $AB$'ye eşittir. Öbür kenarı $AM' = CP$'dir. $CP$ doğrusu $AB$'ye de diktir (@cor:pll-perp-to-parallel), bu yüzden $AB$'yi yüksekliğin ayağı $H$'de keser ve $CH = CP + PH$ olur. Burada @cor:pgm-parallel-segments gereği $PH = AM'$'dir, çünkü ikisi de $MN$ ve $AB$ doğruları arasındaki dik doğru parçalarıdır. Böylece $h = 2 CP$ olur ve dikdörtgenin kenarları $AB$ ve $\tfrac12 h$'dir.

$ABC$ üçgeni, $ABNM$ yamuğundan ve $CMP$ ile $CNP$ üçgenlerinden oluşur. $ABN'M'$ dikdörtgeni ise aynı yamuktan ve $CMP$ ile $CNP$'ye eş olan $AMM'$ ve $BNN'$ üçgenlerinden oluşur. Demek ki iki bölge eş parçalanabilirdir.
:::

::: figure fig:ara-triangle-rectangle {fig=s16-ara-triangle-rectangle width=0.8}
(a) $ABC$ üçgeni, $MN$ orta tabanı ve $CP$ dikmesi boyunca üç parçaya kesilir. (b) $M$ etrafında bir yarım dönüş ve $N$ etrafında bir yarım dönüş iki küçük üçgeni taşır ve parçalar $ABN'M'$ dikdörtgenini oluşturur.
:::

Lemma, @thm:ara-triangle için üçüncü bir ispat verir: dikdörtgenin alanı $AB \cdot \tfrac12 h$'dir ve üçgenin alanı @prop:ara-equal-area gereği aynıdır.

## 2. adım: bir paralelkenardan bir dikdörtgene

::: lemma lem:ara-shear (Aynı tabandaki paralelkenarlar)
Aynı taban üzerinde ve aynı paralel doğrular arasındaki iki paralelkenar eş parçalanabilirdir.
:::

::: proof
$ABCD$ ve $ABEF$ paralelkenarlar olsun ve $C$, $D$, $E$, $F$ noktaları $AB$'ye paralel bir $m$ doğrusu üzerinde olsun. $m$ üzerindeki $DC$ ve $FE$ kenarlarının ikisinin de uzunluğu $AB$'dir.

*1. durum: üst kenarlar $DC$ ve $FE$ ortak bir noktayı paylaşıyor.* Paralelkenarları, @fig:ara-shear (a) içindeki gibi $F$ noktası $DC$ doğru parçası üzerinde olacak biçimde adlandırın. O zaman $ABCD$ paralelkenarı $ADF$ üçgeninden ve $ABCF$ yamuğundan oluşur. $ABEF$ paralelkenarı ise aynı yamuktan ve $BCE$ üçgeninden oluşur. $ADF$ ve $BCE$ üçgenleri KKK eşlik kuralı ile eştir: $AD = BC$ ve $AF = BE$ iki paralelkenarın karşılıklı kenarlarıdır ve $DF = DC - FC = FE - FC = CE$ olur. Demek ki iki paralelkenar eş parçalanabilirdir. $F = C$ ise yamuk $ABC$ üçgenidir ve akıl yürütme aynıdır.

*2. durum: üst kenarların ortak noktası yok.* Üst kenar $DC$'yi $m$ boyunca $FE$'ye doğru $AB$ uzunluğunda adımlarla kaydırın. Bu, $m$ üzerinde $D_k C_k$ doğru parçalarını verir: $D_0 C_0 = DC$, her birinin uzunluğu $AB$'dir ve her biri bir sonrakiyle bir uç noktayı paylaşır. $AB C_k D_k$ paralelkenarlarının hepsi aynı paraleller arasındadır. $FE$'nin de uzunluğu $AB$ olduğu için, belli sayıda adımdan sonra $D_k C_k$ üst kenarı $FE$ ile bir nokta paylaşır (@fig:ara-shear (b)). 1. durum, bu zincirdeki her komşu çifte ve zincirin son paralelkenarı ile $ABEF$ çiftine uygulanır. Aşağıdaki 4. adım, eş parçalanabilirliğin bir zincir boyunca geçtiğini gösterir. Bu yüzden $ABCD$ ve $ABEF$ eş parçalanabilirdir.
:::

::: figure fig:ara-shear {fig=s16-ara-shear width=0.95}
(a) Üst kenarlar kısmen örtüştüğünde, boyalı $ADF$ üçgeni $BCE$'ye taşınır. (b) Örtüşmediğinde, aynı tabanlı, her biri $AB$ kadar daha ileride olan paralelkenarlardan oluşan bir zincir ikisini birleştirir.
:::

Dikdörtgen bir paralelkenardır, bu yüzden her paralelkenar, aynı taban üzerinde ve aynı paraleller arasındaki dikdörtgenle eş parçalanabilirdir.

## 3. adım: bir kenarı verilen dikdörtgen

::: lemma lem:ara-given-side (Verilen bir kenarlı dikdörtgen)
$c > 0$ olsun. Her dikdörtgen, bir kenarı $c$ olan bir dikdörtgenle eş parçalanabilirdir.
:::

::: proof
Dikdörtgenin kenarları $x$ ve $y$ olsun. $y > c$ ise onu kenarları $x$ ve $\tfrac12 y$ olan iki yarıya kesin ve yarıları yan yana koyarak kenarları $2x$ ve $\tfrac12 y$ olan bir dikdörtgen elde edin (@fig:ara-given-side (a)). İki yarı eş dikdörtgenlerdir, bu yüzden bu bir kesme ve taşımadır. Kısa kenar $y$, $c$'yi aşmayana kadar tekrarlayın.

Şimdi $ABCD$, $AB = x$ ve $BC = y \le c$ olan dikdörtgen olsun. $DC$ doğrusu üzerinde $DF = \sqrt{c^2 - y^2}$ olan $F$ noktasını işaretleyin. Pisagor bağıntısı gereği $AF^2 = AD^2 + DF^2 = c^2$ olur, yani $AF = c$'dir. $E$, $DC$ doğrusu üzerinde $D$'den $C$'ye doğru $FE = DC$ olan nokta olsun. O zaman $ABEF$, $AF = c$ kenarlı bir paralelkenardır ve dikdörtgenle aynı $AB$ tabanı üzerinde, aynı paraleller arasındadır. Bu yüzden @lem:ara-shear gereği ikisi eş parçalanabilirdir (@fig:ara-given-side (b)). Şimdi $ABEF$ paralelkenarını, $AF$ ve $BE$ paralel doğruları arasında $AF$ tabanıyla okuyun. @lem:ara-shear yeniden uygulanırsa, bu paralelkenar aynı doğrular arasında $AF$ tabanı üzerindeki dikdörtgenle eş parçalanabilirdir. Bu dikdörtgenin bir kenarı $c$'dir (@fig:ara-given-side (c)). 4. adım gereği ilk dikdörtgen son dikdörtgenle eş parçalanabilirdir.
:::

::: figure fig:ara-given-side {fig=s16-ara-given-side width=0.95}
(a) Ortadan kesilip yeniden dizilen bir dikdörtgen: iki kat uzun, yarı yükseklikte. (b) $ABCD$ dikdörtgeni ve $AF = c$ kenarlı $ABEF$ paralelkenarı. (c) $AF$ tabanıyla okunan $ABEF$ paralelkenarı ve bu taban üzerinde $c$ kenarlı dikdörtgen.
:::

## 4. adım: ispatın geri kalanı

::: lemma lem:ara-chain (Eş parçalanabilirlik geçişlidir)
$P$, $Q$ ile ve $Q$, $R$ ile eş parçalanabilirse $P$, $R$ ile eş parçalanabilirdir.
:::

::: proof
Fikri taslak olarak veriyoruz. $Q$ bölgesi iki farklı biçimde üçgenlere ayrılmıştır: biri $P$'den, öbürü $R$'den gelir. İki kesimi aynı anda çizin. Birinci kesimin her üçgeni, ikinci kesimin her üçgeniyle bir dışbükey çokgende kesişir ya da hiç kesişmez. Bu küçük dışbükey çokgenler $Q$'yu, iki kesimi de daha ince bölen parçalara ayırır. Her küçük çokgeni üçgenlere kesin. Her küçük üçgen birinci kesimin tek bir üçgeninin içindedir. Bu üçgen $P$'nin bir üçgeninin taşınmış kopyasıdır, bu yüzden küçük üçgenin $P$'de bir kopyası vardır. Aynı biçimde $R$'de de bir kopyası vardır. Bu kopyalar $P$'yi ve $R$'yi birbirine karşılık gelen eş üçgenlere keser.
:::

::: proof
Şimdi @thm:ara-bolyai için ispat. $P$ ve $Q$ aynı $S$ alanına sahip olsun. $P$'yi üçgenlere kesin. 1. ve 3. adım gereği her üçgen, bir kenarı 1 olan bir dikdörtgenle eş parçalanabilirdir ve bu dikdörtgenin öbür kenarı, @prop:ara-equal-area gereği üçgenin alanına eşittir. Bu dikdörtgenleri üst üste yığın: kenarları 1 ve $S$ olan bir dikdörtgen oluştururlar. Bütün üçgenlerin kesimlerini bir araya getirip @lem:ara-chain kullanınca, $P$'nin kenarları 1 ve $S$ olan dikdörtgenle eş parçalanabilir olduğunu görürüz. Aynı şey $Q$ için, aynı dikdörtgenle geçerlidir. @lem:ara-chain bir kez daha, $P$'den dikdörtgene, oradan $Q$'ya doğru okunarak kullanılınca ispat biter.
:::

Demek ki açılış sorusunun cevabı evettir. L şeklinin ve kenarı $\sqrt3$ olan karenin alanları eşittir, bu yüzden L'nin sonlu sayıda üçgene ayrılan bir kesimi, kareyi oluşturan parçaları verir. İspat parçaları nasıl bulacağımızı bile söyler ama çok sayıda parça kullanır. Bulmaca yapımcıları birçok şekil çifti için az parçalı kesimler bulmuştur.

::: remark rem:ara-hilbert-third (Hilbert'in üçüncü problemi)
Aynı şey uzayda da geçerli mi? Düz yüzlerden oluşan ve hacimleri eşit olan iki cisimden biri, her zaman öbürünü oluşturan sonlu sayıda parçaya kesilebilir mi? David Hilbert, 1900'de yeni yüzyıl için hazırladığı 23 problemlik listede bu soruyu üçüncü sıraya koydu [@hilbert1902b]. Cevabın hayır olmasını bekliyordu. Öğrencisi Max Dehn bunu aynı yıl ispatladı [@oconnor2014d; @dehn1901]. Hacimleri eşit bir küp ve bir düzgün dörtyüzlü eş parçalanabilir değildir. Dehn her cisme, ayrıtlarının uzunluklarından ve yüzleri arasındaki açılardan kurulan ikinci bir sayı bağladı. Bu sayı kesmekle ve taşımakla değişmez. Küp için sıfırdır, dörtyüzlü için sıfır değildir. Demek ki uzayda hacim yalnızca kesme ve taşımayla kurulamaz ve bir piramidin hacmi için bir limit ya da ek bir aksiyom gerekir.
:::

::: check chk:ara-bolyai
1. Kenarları 8 cm ve 2 cm olan bir dikdörtgen, bir kare oluşturan iki yarıya kesiliyor. Hangi kesim yapılır ve karenin kenarı kaçtır?
2. @lem:ara-triangle-rectangle içinde üçgenin en uzun kenarı 10 cm ve bu kenara ait yükseklik 6 cm'dir. Dikdörtgenin kenarları kaçtır?
3. Kenarı 2 cm olan bir kare, alanı 5 cm² olan bir üçgenle neden eş parçalanabilir değildir?
:::
