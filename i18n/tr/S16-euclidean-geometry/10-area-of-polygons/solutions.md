---
title: Çözümler
source: content/S16-euclidean-geometry/10-area-of-polygons/solutions.md
source_hash: "cb5baf4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ara-axioms
1. Aksiyom 7 (d) 16 cm² ve 12 cm² alanlarını verir, parçalar çakışmadığı için (c) bunları toplar: 28 cm².
2. Evet. Her üçgen bir üçgensel bölgedir ve ikisi en çok bir ortak köşede buluşur.
3. Eşlik, Bölüm 2'de üçgenler için tanımlandı. Eş iki çokgen için eşit alanlar şuradan çıkar: aynı üçgenlere ayırma ikisinde de işe yarar, gerisini (b) ve (c) yapar.
:::

::: answer chk:ara-formulas
1. Alan $10 \cdot 4 = 40$ cm²'dir ve 6 cm'lik kenara ait yükseklik $40 / 6 \approx 6.67$ cm'dir.
2. $\tfrac12 (7 + 13) h = 60$ olduğundan $h = 6$ cm'dir.
3. $A$ ve $D$, @lem:pgm-convex ve @lem:pgm-diagonals gereği $BC$ doğrusunun zıt taraflarında yer alır.
:::

::: answer chk:ara-same-base
1. Üçgenin tabanı $AB$'dir ve yüksekliği $P$'nin $AB$ doğrusuna uzaklığıdır. Bu da paralelkenarın $h$ yüksekliğidir. Dolayısıyla alanı $\tfrac12 \cdot AB \cdot h$'dir.
2. $PQ \parallel AB$ ya da $P = Q$ (@thm:ara-same-base-converse).
3. (c) kısmı: $BD$ köşegeni dışbükey dörtgeni çakışmayan iki üçgene ayırır.
:::

::: answer chk:ara-proofs
1. Her biri 15 cm² (@prop:ara-median).
2. @prop:ara-common-angle gereği $\tfrac13 \cdot \tfrac12 = \tfrac16$.
3. @prop:ara-viviani gereği $9 - 2 - 3 = 4$ cm.
:::

::: answer chk:ara-polygons
1. $8 - 2 = 6$ üçgen.
2. $\tfrac12 \cdot 30 \cdot 4 = 60$ cm² (@prop:ara-inradius).
3. Köşeleri $(0, 0)$ ve $(4, 4)$ olan karenin alanı 16'dır. $(0, 4)$ noktasındaki dik kenarları 1 ve 4 olan üçgeni ve $(4, 4)$ noktasındaki dik kenarları 3 ve 1 olan üçgeni çıkarın: $16 - 2 - 1.5 = 12.5$.
:::

::: answer chk:ara-bolyai
1. Dikdörtgeni uzun kenarına dik olarak keserek kenarları 4 cm ve 2 cm olan iki dikdörtgen elde edin ve birini ötekinin üstüne koyun. Karenin kenarı 4 cm olur.
2. 10 cm ve 3 cm.
3. 4 cm² ve 5 cm² alanları farklıdır ve eş parçalanabilir bölgelerin alanları eşittir (@prop:ara-equal-area).
:::

## Alıştırmalar

::: solution exr:ara-numbers
(a) $12 \cdot 5 = 60$ cm². (b) $\tfrac12 \cdot 9 \cdot 4 = 18$ cm². (c) $\tfrac12 (8 + 14) \cdot 6 = 66$ cm². (d) @prop:ara-diagonals gereği $\tfrac12 \cdot 10 \cdot 24 = 120$ cm². Eşkenar dörtgenin köşegenleri birbirini dik açıyla ikiye böler, bu yüzden kenar $\sqrt{5^2 + 12^2} = 13$ cm'dir ve yükseklik $120 / 13 \approx 9.23$ cm'dir.
:::

::: solution exr:ara-which-part
(a) Aksiyom 7 (b). (b) Aksiyom 7 (d). (c) Aksiyom 7 (c), parçalar için (d) ile birlikte. (d) @thm:ara-triangle. (e) @thm:ara-same-base.
:::

::: solution exr:ara-heights
Alan $\tfrac12 \cdot 14 \cdot 12 = 84$ cm²'dir. @cor:ara-heights gereği 13'e ait yükseklik $168 / 13 \approx 12.92$ cm'dir ve 15'e ait yükseklik $168 / 15 = 11.2$ cm'dir.
:::

::: solution exr:ara-grid
Köşeleri $(1, 1)$ ve $(7, 6)$ olan dikdörtgenin alanı 30'dur. Dörtgenin dışında şu üçgenler kalır: altta dik kenarları 6 ve 1, sağda 4 ve 1, üstte 4 ve 1, solda 1 ve 4 olan üçgenler ve $(1, 5)$ noktasındaki birim kare. Bunların alanı $3 + 2 + 2 + 2 + 1 = 10$'dur, bu yüzden dörtgenin alanı 20'dir. Kontrol edin: $(1, 1)$ noktasından $(6, 6)$ noktasına giden köşegen, alanları 12.5 ve 7.5 olan üçgenleri verir. Örneğin @exr:ara-shoelace ile deneyebilirsiniz.
:::

::: solution exr:ara-perimeter
(a) Örneğin $1 \times 11$, $3 \times 9$ ve $5 \times 7$; alanları 11, 27 ve 35 cm²'dir. Kenarlar $x$ ve $12 - x$'tir ve $x (12 - x) = 36 - (x - 6)^2$ olduğundan kenarı 6 cm olan kare en büyük alana sahiptir: 36 cm².

(b) Örneğin $0.24 \times 100$: alan 24 cm²'dir ve çevre uzunluğu 200.48 cm'dir.
:::

::: solution exr:ara-parallelogram-point
$h$, paralelkenarın $AB$ tabanına ait yüksekliği olsun. $P$'den $AB$ doğrusuna çizilen dikme $AB$ ve $DC$ doğrularını keser ve $P$ bunların arasında yer alır. Bu yüzden $P$'nin bu doğrulara uzaklıkları $x$ ve $y$ için $x + y = h$ olur. $PAB$ ve $PCD$ üçgenlerinin tabanları $AB = CD$ ve yükseklikleri $x$ ile $y$'dir. Dolayısıyla alanlarının toplamı $\tfrac12 \cdot AB \cdot (x + y) = \tfrac12 \cdot AB \cdot h$ olur, yani paralelkenarın alanının yarısıdır.
:::

::: solution exr:ara-butterfly
$ABD$ ve $ABC$ üçgenlerinin tabanı aynı $AB$'dir ve $D$ ile $C$, $AB$'ye paralel bir doğru üzerinde yer alır. @thm:ara-same-base gereği alanları eşittir. Birincisi $ABO$ ve $AOD$'dan, ikincisi $ABO$ ve $BOC$'dan oluşur. $ABO$'nun alanını çıkarın (@prop:ara-parts).
:::

::: solution exr:ara-varignon
$ABD$ üçgeninde $DP$ bir kenarortaydır, bu yüzden $\operatorname{area}(APD) = \tfrac12 \operatorname{area}(ABD)$. $APD$ üçgeninde $PS$ bir kenarortaydır, bu yüzden $\operatorname{area}(APS) = \tfrac12 \operatorname{area}(APD) = \tfrac14 \operatorname{area}(ABD)$. Aynı biçimde $\operatorname{area}(CRQ) = \tfrac14 \operatorname{area}(CDB)$ olur. $BD$ köşegeni $ABCD$'yi $ABD$ ve $CDB$'ye ayırdığından, $A$ ve $C$ köşelerindeki iki köşe parçası birlikte $\operatorname{area}(ABCD)$'nin dörtte birini alır. $AC$ köşegeni aynısını $B$ ve $D$ köşeleri için verir. Dört köşe parçası alanın yarısını alır, bu yüzden $PQRS$ öbür yarıyı alır.
:::

::: solution exr:ara-midpoint-triangle
$CF$ kenarortayı $\operatorname{area}(AFC) = \tfrac12 \operatorname{area}(ABC)$ verir. $AFC$ üçgeninde $FE$ bir kenarortaydır, bu yüzden $\operatorname{area}(AFE) = \tfrac14 \operatorname{area}(ABC)$. Aynı biçimde $BDF$ ve $CED$ üçgenlerinin her biri alanın dörtte birini alır. Dört üçgen $ABC$'yi çakışmadan doldurur, bu yüzden $DEF$ kalan dörtte biri alır.
:::

::: solution exr:ara-dart
$BD$ doğrusu $AC$'yi $O$ noktasında kessin. Girinti $D$ köşesinde olduğundan $D$ noktası $ABC$ üçgeninin içinde ve $B$ ile $O$ arasındadır. Dörtgen, $ABC$ üçgeninden $ADC$ üçgeninin çıkarılmasıyla elde edilir. Bu yüzden @prop:ara-parts gereği alanı $\tfrac12 \cdot AC \cdot BO - \tfrac12 \cdot AC \cdot DO = \tfrac12 \cdot AC \cdot BD$ olur.
:::

::: solution exr:ara-divide
(a) Üçgenlerin $A$'dan inen yüksekliği aynıdır, bu yüzden alanları $2 : 3$ oranındadır (@lem:smr-same-height).

(b) Küçük üçgen alanın yarısına sahiptir, bu yüzden @thm:smr-area-ratio gereği $(AD / AB)^2 = \tfrac12$ olur ve $AD = 10 / \sqrt2 = 5\sqrt2 \approx 7.07$ cm'dir.

(c) $(AD / AB)^2 = \tfrac13$ olduğundan $AD = AB / \sqrt3 \approx 0.577 \cdot AB$'dir.
:::

::: solution exr:ara-pentagon
$D$'den $CE$ köşegenine bir paralel çizin ve bu paralel $BC$ doğrusunu $C$'nin ötesinde $F$ noktasında kessin. $CDE$ ve $CFE$ üçgenlerinin tabanı aynı $CE$'dir ve üst köşeleri ona paralel bir doğru üzerindedir, bu yüzden alanları eşittir (@thm:ara-same-base). Böylece beşgenin alanı $ABFE$ dörtgeninin alanına eşit olur. Şimdi @ex:ara-quad-to-triangle içindeki adımı $ABFE$'ye uygulayın: $F$'den $BE$'ye bir paralel çizin ve bu paralel $AB$ doğrusunu $G$ noktasında kessin. $AGE$ üçgeninin alanı beşgenin alanına eşittir.
:::

::: solution exr:ara-hexagon
Kenarı 6 cm olan her eşkenar üçgenin yüksekliği $\sqrt{36 - 9} = 3\sqrt3$ cm ve alanı $\tfrac12 \cdot 6 \cdot 3\sqrt3 = 9\sqrt3$ cm²'dir. Altıgenin alanı $54\sqrt3 \approx 93.5$ cm²'dir. $O$'nun her kenara uzaklığı $3\sqrt3$ cm'lik yüksekliktir ve @prop:ara-inradius $\tfrac12 \cdot 36 \cdot 3\sqrt3 = 54\sqrt3$ cm² verir.
:::

::: solution exr:ara-opposite-sides
$AB$ tabanı üzerindeki eşit alanlar eşit yükseklikler verir: $PP' = QQ'$. Burada $P'$ ve $Q'$, $AB$ doğrusu üzerindeki dikme ayaklarıdır. $PQ$ doğru parçası $AB$ doğrusunu bir $K$ noktasında keser (Aksiyom 3). $P' = K$ ise $PK$, $AB$'ye diktir, dolayısıyla $Q' = K$ olur ve $PK = QK$ çıkar. Değilse $PP'K$ ve $QQ'K$ dik üçgenlerinin $K$'daki ters açıları eşittir ve $PP' = QQ'$ olur, bu yüzden bu üçgenler AAK eşlik kuralıyla eştir (@thm:pll-aas) ve $PK = QK$ olur.
:::

::: hint exr:ara-equal-thirds
$PCA$ ve $PCB$ üçgenlerinin ortak kenarı $CP$'dir. @exr:ara-opposite-sides alıştırmasını $CP$ tabanıyla kullanın.
:::

::: solution exr:ara-equal-thirds
$CP$ doğrusu üçgenin içindeki $P$ noktasından geçer, bu yüzden $A$'yı $B$'den ayırır. $CPA$ ve $CPB$ üçgenlerinin tabanı $CP$'dir ve alanları eşittir. Bu yüzden @exr:ara-opposite-sides gereği $CP$ doğrusu $AB$'yi ikiye böler: $AB$'nin orta noktasından geçer. Böylece $P$, $C$'den inen kenarortay üzerinde yer alır. Aynı biçimde $A$ ve $B$'den inen kenarortaylar üzerinde de yer alır.
:::

::: hint exr:ara-fractions
İki tarafı da 12 paydasıyla yazın ve birim kareyi kenarı $\tfrac1{12}$ olan karelere kesin.
:::

::: solution exr:ara-fractions
Birim kare, kenarı $\tfrac1{12}$ olan 144 eş kareden oluşur. (b) ve (c) gereği bunların alanları eşittir ve toplamları 1'dir, bu yüzden her birinin alanı $\tfrac1{144}$'dir. Kenarları $\tfrac8{12}$ ve $\tfrac{15}{12}$ olan dikdörtgen bunlardan $8 \cdot 15 = 120$ tanesinden oluşur, bu yüzden (c) gereği alanı $\tfrac{120}{144} = \tfrac56$'tır.
:::

::: hint exr:ara-heron
$c = AB$ olsun, $C$'den inen $h$ yüksekliğinin ayağı $H$ olsun ve $x = AH$ olsun; $H$, $A$'nın öbür tarafındaysa $x$ negatif sayılır. İki dik üçgende Pisagor bağıntısı $b^2 - x^2 = h^2 = a^2 - (c - x)^2$ verir. $x$'i çözün, sonra $4c^2h^2$'yi iki kez iki karenin farkı olarak yazın.
:::

::: solution exr:ara-heron
$b^2 - x^2 = a^2 - (c - x)^2$ eşitliğinden $x = \frac{b^2 + c^2 - a^2}{2c}$ bulunur. Sonra
$$ 4c^2 h^2 = 4b^2c^2 - (b^2 + c^2 - a^2)^2 = (2bc - b^2 - c^2 + a^2)(2bc + b^2 + c^2 - a^2) = \bigl(a^2 - (b - c)^2\bigr)\bigl((b + c)^2 - a^2\bigr) , $$
bu da $(a - b + c)(a + b - c)(b + c - a)(a + b + c) = 16 (s - b)(s - c)(s - a) s$ eder. Alanın karesi $\tfrac14 c^2 h^2 = s(s - a)(s - b)(s - c)$'dir. 13, 14, 15 için: $s = 21$ ve $\sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84$, tıpkı @exr:ara-heights içindeki gibi.
:::

::: hint exr:ara-cut-parallelogram
Üst kenar her adımda 2 birim sola kayar.
:::

::: solution exr:ara-cut-parallelogram
(a) Üst kenarlar sırasıyla $(5, 1)$ ile $(7, 1)$ arası, sonra $(3, 1)$ ile $(5, 1)$ arası, sonra $(1, 1)$ ile $(3, 1)$ arasıdır. Sonuncusu, $(1, 1)$ ile $(2, 1)$ arasındaki parçayı dikdörtgenin $(0, 1)$ ile $(2, 1)$ arasındaki üst kenarıyla paylaşır. Böylece zincirde üç paralelkenar vardır ve Durum 1'in üç adımı dikdörtgene götürür.

(b) Üst kenarı $(1, 1)$ ile $(3, 1)$ arasında olan paralelkenar, sağ ucunda köşeleri $B$, $(2, 1)$ ve $(3, 1)$ olan üçgeni kaybeder. 2 birim sola kaydırılınca bu üçgen, köşeleri $A$, $(0, 1)$ ve $(1, 1)$ olan üçgeni doldurur ve parçalar dikdörtgeni oluşturur.
:::

::: hint exr:ara-two-squares
Köşeleri $(0, 0)$, $(4, 0)$, $(7, 0)$ noktalarına koyun, böylece $P = (3, 0)$ olsun. Kesilen her dik üçgeni üst köşesi etrafında çeyrek tur döndürün.
:::

::: solution exr:ara-two-squares
(a) Toplam alan $9 + 16 = 25$ cm²'dir, bu yüzden @thm:ara-bolyai gereği iki kare, kenarı 5 cm olan kareyle eş parçalanabilirdir.

(b) Büyük karenin köşeleri $(0, 0)$ ve $(4, 4)$, küçük karenin köşeleri $(4, 0)$ ve $(7, 3)$'tür. Kesikler $P = (3, 0)$ noktasından $G = (0, 4)$ ve $K = (7, 3)$ noktalarına gider ve Pisagor bağıntısı gereği ikisinin de uzunluğu 5'tir. Bu kesikler, dik kenarları 3 ve 4 olan $(0, 0)$, $P$, $G$ dik üçgenini ve dik kenarları 4 ve 3 olan $P$, $(7, 0)$, $K$ dik üçgenini keser. $G$ etrafında çeyrek tur birincisini $G$, $(4, 4)$, $(4, 7)$ üçgenine götürür. $K$ etrafında çeyrek tur ikincisini $K$, $(4, 3)$, $(4, 7)$ üçgenine götürür. Orta parçayla birlikte bunlar $P K (4, 7) G$ dörtgenini doldurur. Dört kenarının uzunluğu 5'tir ve $P$ noktasından $(4, 7)$ noktasına giden köşegenin uzunluğu $\sqrt{50}$'dir, bu yüzden Pisagor bağıntısının karşıtı gereği $K$ ve $G$ köşelerindeki açıları diktir (@thm:pyt-converse). Bir açısı dik olan eşkenar dörtgen karedir.
:::

::: hint exr:ara-shoelace
Üçgen, köşeleri $(0, 0)$ ve $(x_1, y_2)$ olan dikdörtgenin içinde yer alır. Üç dik üçgeni çıkarın. İkinci kısım için önce üçgeni, bir köşesi orijinde olacak biçimde kaydırın.
:::

::: solution exr:ara-shoelace
$OPQ$'nun dışındaki üç dik üçgenin alanları $\tfrac12 x_1 y_1$, $\tfrac12 x_2 y_2$ ve $\tfrac12 (x_1 - x_2)(y_2 - y_1)$'dir. Böylece
$$ \operatorname{area}(OPQ) = x_1 y_2 - \tfrac12 x_1 y_1 - \tfrac12 x_2 y_2 - \tfrac12 (x_1 y_2 - x_1 y_1 - x_2 y_2 + x_2 y_1) = \tfrac12 (x_1 y_2 - x_2 y_1) . $$
Üçgeni $(-2, -1)$ kadar kaydırınca köşeleri $(0, 0)$, $(5, 2)$ ve $(2, 7)$ olan eş bir üçgen elde edilir (KKK) ve bu üçgen koşullara uyar. Alanı $\tfrac12 (35 - 4) = 15.5$'tir.
:::
