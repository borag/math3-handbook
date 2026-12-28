---
title: Çözümler
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/solutions.md
source_hash: "c812c6cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pyt-similar
1. Hipotenüs $\sqrt{36 + 64} = 10$ cm'dir. $ab = ch$ olduğu için yükseklik $6 \cdot 8 / 10 = 4.8$ cm'dir. Parçalar, 6 uzunluğundaki dik kenarın yanında $36 / 10 = 3.6$ cm ve 8 uzunluğundaki dik kenarın yanında $64 / 10 = 6.4$ cm'dir.
2. $h^2 = 1 \cdot 4 = 4$, bu yüzden $h = 2$ cm.
3. @lem:pyt-foot-between gereğince: hipotenüsün uçlarındaki açılar dardır ve ayak dışarıda olsaydı bir dik açısı ve bir geniş açısı olan bir üçgen elde ederdik.
:::

::: answer chk:pyt-euclid
1. $\triangle NBA$. $B$ etrafında $C$'yi $N$'ye götüren çeyrek dönüş, $D$'yi $A$'ya götürür.
2. $AB = 13$ cm. $A$'nın yanındaki $AHLE$ dikdörtgeninin alanı $CA$ üzerindeki karenin alanına, yani 144 cm²'ye eşittir ve $HBDL$'nin alanı 25 cm²'dir. $AE = 13$ olduğu için $AH = 144 / 13 \approx 11.08$ cm.
3. 4. bilgi (tabanı $AG$, yüksekliği $AC$ olan üçgenin alanı); yükseklik için de @cor:pgm-parallel-segments. 3. bilgi karenin alanını, yani $b^2$'yi verir.
:::

::: answer chk:pyt-garfield
1. Yamuk olarak: $\tfrac12 (3 + 4) \cdot 7 = 24.5$. Üç üçgen olarak: $6 + 6 + \tfrac12 \cdot 25 = 24.5$.
2. $PU$ ve $QV$ kenarlarının ikisi de $PQ$'ya diktir, bu yüzden paraleldirler (@thm:pll-alternate-parallel).
3. Bir yamuğun alanı.
:::

::: answer chk:pyt-converse
1. $64 + 225 = 289 = 17^2$: dik. $36 + 81 = 117 \ne 121$: dik değil. $2.25 + 4 = 6.25 = 2.5^2$: dik. $1 + 1 = 2$: dik.
2. $36 < 16 + 25 = 41$: dar açılı. $49 > 41$: geniş açılı.
3. 2\. satırda, $DE^2 = a^2 + b^2$ eşitliğinden $DE^2 = c^2$ eşitliğine geçmek için.
:::

::: answer chk:pyt-special
1. $s\sqrt2 = 10$, bu yüzden $s = 10 / \sqrt2 = 5\sqrt2 \approx 7.07$ cm.
2. Hipotenüs 14 cm'dir ve diğer dik kenar $7\sqrt3 \approx 12.12$ cm'dir.
3. $(35, 12, 37)$. Bu üçlü ilkeldir: 37 asal sayıdır ve 35'i ya da 12'yi bölmez.
:::

::: answer chk:pyt-distance
1. $\sqrt{6^2 + 8^2} = 10$.
2. Kenarların kareleri $25$, $1 + 4 = 5$ ve $16 + 4 = 20$'dir. $5 + 20 = 25$ olduğu için üçgen dik üçgendir ve dik açı $(1, 2)$ noktasındadır.
3. $\sqrt{1 + 1 + 1} = \sqrt3 \approx 1.73$ m.
:::

## Alıştırmalar

::: solution exr:pyt-missing-side
(a) $c = \sqrt{81 + 144} = 15$. (b) $b = \sqrt{289 - 64} = 15$. (c) $c = \sqrt5 \approx 2.24$. (d) $a = \sqrt{100 - 36} = 8$. (e) $c = \sqrt{50} = 5\sqrt2 \approx 7.07$.
:::

::: solution exr:pyt-altitude-numbers
$AB = 20$. @thm:pyt-altitude gereği $CH^2 = 4 \cdot 16 = 64$, bu yüzden $CH = 8$. $AC^2 = AH \cdot AB = 80$, bu yüzden $AC = 4\sqrt5 \approx 8.94$. $BC^2 = HB \cdot AB = 320$, bu yüzden $BC = 8\sqrt5 \approx 17.89$. Kontrol: $80 + 320 = 400 = 20^2$.
:::

::: solution exr:pyt-euclid-rectangles
$AB = \sqrt{64 + 225} = 17$ cm. @thm:pyt-euclid gereği $A$'nın yanındaki $AHLE$ dikdörtgeninin alanı $CA$ üzerindeki karenin alanına, yani 225 cm²'ye eşittir ve $HBDL$'nin alanı $BC$ üzerindeki karenin alanına, yani 64 cm²'ye eşittir. İki dikdörtgenin de bir kenarı 17 cm'dir, bu yüzden $AH = 225 / 17 \approx 13.24$ cm ve $HB = 64 / 17 \approx 3.76$ cm. Toplamları $289 / 17 = 17$ cm'dir.
:::

::: solution exr:pyt-classify
Her durumda en uzun kenarın karesini, diğer iki karenin toplamıyla karşılaştırırız (@thm:pyt-acute-obtuse).

(a) $81 + 144 = 225$: dik. (b) $36 + 49 = 85 < 100$: geniş açılı. (c) $100 + 576 = 676$: dik. (d) $25 + 36 = 61 > 49$: dar açılı. (e) $4 + 5 = 9$: dik. (f) $0.49 + 5.76 = 6.25$: dik.
:::

::: solution exr:pyt-special-numbers
(a) Her dik kenar $10 / \sqrt2 = 5\sqrt2 \approx 7.07$ cm'dir.

(b) @prop:pyt-special içindeki gösterimle $s\sqrt3 = 6$, bu yüzden $s = 6 / \sqrt3 = 2\sqrt3 \approx 3.46$ cm. Hipotenüs $2s = 4\sqrt3 \approx 6.93$ cm'dir.

(c) Yükseklik $\tfrac{\sqrt3}{2} \cdot 8 = 4\sqrt3 \approx 6.93$ cm'dir ve alan $\tfrac12 \cdot 8 \cdot 4\sqrt3 = 16\sqrt3 \approx 27.7$ cm²'dir.
:::

::: solution exr:pyt-distance-points
(a) $\sqrt{5^2 + 12^2} = 13$ ve $\sqrt{3^2 + 4^2} = 5$.

(b) Kenarların kareleri: $(1, 0)$ ile $(3, 4)$ arası için $2^2 + 4^2 = 20$, $(1, 0)$ ile $(-3, 2)$ arası için $4^2 + 2^2 = 20$, $(3, 4)$ ile $(-3, 2)$ arası için $6^2 + 2^2 = 40$. $20 + 20 = 40$ olduğu için @thm:pyt-converse gereği üçgenin $(1, 0)$ noktasında bir dik açısı vardır. Üçgen aynı zamanda ikizkenardır.

(c) $(x, y)$ noktası, $x^2 + y^2 = 25$ olduğunda çemberin üzerindedir. Bu, $(5, 0)$, $(3, 4)$ ve $(-3, -4)$ için sağlanır, ama $x^2 + y^2 = 32$ olan $(4, 4)$ için sağlanmaz.
:::

::: solution exr:pyt-triples-table
$(5, 1)$ için $(24, 10, 26)$, $(5, 3)$ için $(16, 30, 34)$, $(6, 5)$ için $(11, 60, 61)$ ve $(7, 2)$ için $(45, 28, 53)$ bulunur. Kontrol: $45^2 + 28^2 = 2025 + 784 = 2809 = 53^2$. İlk ikisinin ortak böleni 2'dir, çünkü $m$ ve $n$ ikisi de tek sayıdır. Son ikisi ilkeldir: 61 ve 53 asal sayıdır ve diğer sayıları bölmez.
:::

::: solution exr:pyt-screen
Kenarlar $16k$ ve $9k$ olsun. O zaman $(256 + 81) k^2 = 140^2$, bu yüzden $k = 140 / \sqrt{337} \approx 7.626$ cm. Genişlik yaklaşık 122.0 cm, yükseklik yaklaşık 68.6 cm'dir. İkinci ekran birinciye benzerdir ve alanı iki katıdır, bu yüzden benzerlik oranı $\sqrt2$'dir (@thm:smr-area-ratio). Boyutu $140\sqrt2 \approx 198$ cm'dir.
:::

::: solution exr:pyt-ladder
(a) $\sqrt{5^2 - 1.4^2} = \sqrt{25 - 1.96} = \sqrt{23.04} = 4.8$ m.

(b) Şimdi ayak duvardan 2 m uzaktadır ve üst uç $\sqrt{25 - 4} = \sqrt{21} \approx 4.58$ m yüksekliktedir. Üst uç yaklaşık 0.22 m kayar, bu 0.6 m'den çok azdır. İki dik kenarın değişimleri eşit değildir, çünkü sabit kalan şey kareleri toplamıdır, kendi toplamları değil.
:::

::: solution exr:pyt-rhombus
Eşkenar dörtgen bir paralelkenardır, bu yüzden köşegenleri birbirini ortalar (@thm:pgm-properties) ve birbirine diktir (@thm:pgm-rectangle-rhombus). Köşegenler onu dik kenarları 5 cm ve 12 cm olan dört dik üçgene böler. Bu yüzden kenar $\sqrt{25 + 144} = 13$ cm'dir ve alan $4 \cdot \tfrac12 \cdot 5 \cdot 12 = 120$ cm²'dir. Bu, köşegenlerin çarpımının yarısıdır.
:::

::: solution exr:pyt-isosceles-height
(a) Tepeden inen yükseklik tabanı orta noktasında keser (@prop:iso-apex-line). Üçgeni hipotenüsü 13 ve dik kenarı 5 olan iki dik üçgene böler, bu yüzden yükseklik 12'dir ve alan $\tfrac12 \cdot 10 \cdot 12 = 60$'tır.

(b) Alan aynı zamanda bir yan kenarın yarısı ile o kenara inen yüksekliğin çarpımıdır: $\tfrac12 \cdot 13 \cdot h = 60$, bu yüzden $h = 120 / 13 \approx 9.23$.

(c) En büyük açılar 13 uzunluğundaki kenarların karşısındadır: $169 < 169 + 100$, bu yüzden dardır. Tepe açısı 10 uzunluğundaki kenarın karşısındadır: $100 < 169 + 169$, bu yüzden dardır. Üçgen dar açılıdır.
:::

::: solution exr:pyt-rhs-again
$ABC$ ve $DEF$ üçgenlerinin dik açıları $C$ ve $F$'de olsun ve $AB = DE$, $AC = DF$ olsun. Pisagor bağıntısıyla $BC^2 = AB^2 - AC^2 = DE^2 - DF^2 = EF^2$, bu yüzden $BC = EF$. O zaman KKK eşlik kuralı (@thm:cgr-sss) $\triangle ABC \cong \triangle DEF$ sonucunu verir. İspat kısır döngü değildir, çünkü @thm:pyt-similar ispatı DHK kuralını kullanmaz. İç açılar toplamını, AA benzerlik kuralını ve temel orantı teoremini kullanır. Bunların Bölüm 3, 5 ve 6'daki ispatları da bu kuralı kullanmaz.
:::

::: solution exr:pyt-thirty-converse
$ABC$ üçgeninin $C$'de bir dik açısı olsun ve $BC = \tfrac12 AB$ olsun. @prop:pyt-special ispatındaki gibi, $CB$'nin zıt ışını üzerinde $CD = CB$ olacak şekilde $D$'yi seçin. KAK eşlik kuralıyla $\triangle ACB \cong \triangle ACD$, bu yüzden $AD = AB$. Ayrıca $BD = 2BC = AB$. Böylece $ABD$ üçgeni eşkenardır ve $\angle B = 60^\circ$ olur (@cor:pll-angle-facts). $ABC$'nin dar açıları toplamı $90^\circ$ eder, bu yüzden $\angle A = 30^\circ$ olur ve bu açı $BC$'nin karşısındaki açıdır.
:::

::: solution exr:pyt-rearrange
İki şekilde de üçgenin dört kopyası, kenarı $a + b$ olan karenin içinde üst üste binmeden durur. Bu yüzden örtülmeyen kısımların alanı aynıdır: $(a + b)^2 - 2ab$. @fig:pyt-garfield (b) içinde örtülmeyen kısım kenarı $c$ olan bir karedir, yeni şekilde ise kenarı $a$ olan bir kare ile kenarı $b$ olan bir karedir. Bu yüzden $c^2 = a^2 + b^2$. Resim, @fig:pyt-garfield (b) içinde örtülmeyen kısmın bir kare olduğunu göstermez: dört açısı dik açıdır, çünkü üçgenin iki dar açısı toplamı $90^\circ$ eder (@pit:pyt-picture-proof).
:::

::: solution exr:pyt-midpoint-hypotenuse
Orta nokta $M = (\tfrac{b}{2}, \tfrac{a}{2})$'dir. @cor:pyt-distance ile
$$ MA^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2, \quad MB^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2, \quad MC^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2 . $$
Bu yüzden $MA = MB = MC = \tfrac12 \sqrt{a^2 + b^2} = \tfrac{c}{2}$. Çapı $AB$ olan çemberin merkezi $M$, yarıçapı $\tfrac{c}{2}$'dir, bu yüzden $C$'den geçer: dik açının köşesi, hipotenüsü çap olan çemberin üzerindedir.
:::

::: solution exr:pyt-acute-range
(a) Üçgen eşitsizliğiyle (@thm:iso-triangle-inequality) $12 - 5 < x < 12 + 5$, bu yüzden $x$, $8, 9, \ldots, 16$ sayılarından biridir.

(b) $x \le 12$ ise en uzun kenar 12'dir ve karşısındaki açı, $144 < 25 + x^2$ olduğunda, yani $x^2 > 119$ olduğunda dardır. Bu, $x = 11$ ve $x = 12$ için geçerlidir. 119 bir kare olmadığı için açı hiçbir zaman dik değildir. $x \ge 13$ ise en uzun kenar $x$'tir ve $x^2$'yi $169$ ile karşılaştırırız: $x = 13$ için dik açılı, $x = 14$, 15 ve 16 için geniş açılı. Yani üçgen $x = 13$ için dik açılıdır, $x = 11$ ve 12 için dar açılıdır, $x = 8$, 9, 10, 14, 15 ve 16 için geniş açılıdır.
:::

::: hint exr:pyt-bhaskara
Bir üçgenin uzun dik kenarından ($b$) sonraki üçgenin kısa dik kenarı ($a$) kadar bir parça çıkarılırsa küçük karenin bir kenarı kalır. Küçük karenin açıları için üçgenlerin dik açılarını kullanın.
:::

::: solution exr:pyt-bhaskara
(a) Her üçgenin uzun dik kenarı boyunca, büyük karenin aynı köşesinden başlayarak sonraki üçgenin kısa dik kenarı uzanır, çünkü o köşedeki açılar toplamı $90^\circ$ eder. Uzun dik kenarın kalan kısmı, uzunluğu $b - a$ olan, küçük karenin bir kenarıdır. Açıları diktir, çünkü her biri bir üçgenin dik açısının ya ters açısıdır ya da onunla komşu bütünler açıdır.

(b) $c^2 = 2ab + b^2 - 2ab + a^2 = a^2 + b^2$.

(c) Küçük kare bir noktaya iner ve dört üçgen büyük kareyi doldurur. O zaman $c^2 = 2a^2$ olur. Bu, @prop:pyt-special (a) içindeki sonuçtur.
:::

::: hint exr:pyt-parallelogram-law
\(a) için $A = (0, 0)$, $B = (p, 0)$ ve $D = (q, r)$ alın. (b) için kenarortayı orta noktanın ötesine kendi uzunluğu kadar uzatın.
:::

::: solution exr:pyt-parallelogram-law
(a) $A = (0, 0)$, $B = (p, 0)$ ve $D = (q, r)$ ile dördüncü köşe $C = (p + q, r)$'dir. @cor:pyt-distance ile
$$ AC^2 + BD^2 = (p + q)^2 + r^2 + (q - p)^2 + r^2 = 2p^2 + 2q^2 + 2r^2 . $$
Burada $AB^2 = p^2$ ve $BC^2 = AD^2 = q^2 + r^2$, bu yüzden toplam $2AB^2 + 2BC^2$'dir.

(b) Üçgen $PQR$ olsun, $PQ = c$, $QR = a$, $RP = b$ olsun ve $M$, $PQ$'nun orta noktası olsun, yani $RM = m$. $MR$'nin zıt ışını üzerinde $MS = MR$ olacak şekilde $S$'yi seçin. $PRQS$ dörtgeninin $PQ$ ve $RS$ köşegenleri birbirini ortalar, bu yüzden bir paralelkenardır (@thm:pgm-tests). Kenarları $a$ ve $b$, köşegenleri $c$ ve $2m$'dir. (a) gereğince $c^2 + 4m^2 = 2a^2 + 2b^2$ olur.
:::

::: hint exr:pyt-flag
Dikdörtgeni eksenlere yerleştirin: $A = (0, 0)$, $B = (w, 0)$, $C = (w, h)$, $D = (0, h)$ ve $P = (x, y)$.
:::

::: solution exr:pyt-flag
@cor:pyt-distance ile
$$ PA^2 + PC^2 = x^2 + y^2 + (x - w)^2 + (y - h)^2, \qquad PB^2 + PD^2 = (x - w)^2 + y^2 + x^2 + (y - h)^2 . $$
İki toplamda da aynı dört terim vardır.
:::

::: hint exr:pyt-perp-diagonals
Köşegenler dörtgeni, ortak köşesi $O$ olan dört dik üçgene böler.
:::

::: solution exr:pyt-perp-diagonals
$AOB$, $BOC$, $COD$ ve $DOA$ üçgenlerinin $O$'da dik açıları vardır. Pisagor bağıntısıyla $AB^2 = OA^2 + OB^2$, $BC^2 = OB^2 + OC^2$, $CD^2 = OC^2 + OD^2$ ve $DA^2 = OD^2 + OA^2$. Bu yüzden
$$ AB^2 + CD^2 = OA^2 + OB^2 + OC^2 + OD^2 = BC^2 + DA^2 . $$
:::

::: hint exr:pyt-lunes
Uzunluğu $s$ olan bir doğru parçası üzerindeki yarım dairenin alanı $\tfrac{\pi}{8} s^2$'dir. (b) için üçgenden ve iki küçük yarım daireden oluşan şeklin alanını iki yolla hesaplayın.
:::

::: solution exr:pyt-lunes
(a) Yarım dairelerin alanları $\tfrac{\pi}{8} a^2$, $\tfrac{\pi}{8} b^2$ ve $\tfrac{\pi}{8} c^2$'dir ve Pisagor bağıntısıyla $\tfrac{\pi}{8} a^2 + \tfrac{\pi}{8} b^2 = \tfrac{\pi}{8} c^2$.

(b) $T$ üçgenin alanı, $L$ iki hilalin alanı olsun. Üçgen ile iki küçük yarım daire, büyük yarım daire ile iki hilalin oluşturduğu şeklin aynısıdır. Bu yüzden $T + \tfrac{\pi}{8} a^2 + \tfrac{\pi}{8} b^2 = \tfrac{\pi}{8} c^2 + L$ ve (a) ile $L = T$. Sakızlı Hipokrates, MÖ beşinci yüzyılda ikizkenar dik üçgen için böyle bir hilalin alanını buldu. Böylece çember yaylarıyla sınırlanan bir bölgenin alanı ilk kez tam olarak bulunmuş oldu [@oconnor1999hc]. İbn el-Heysem, yaklaşık MS 1000 yılında bu tür hilallerin alanları hakkında yazdı ve her dik üçgen için olan ifade çoğu zaman ona atfedilir [@oconnor1999ah].
:::

::: hint exr:pyt-even-leg
\(b) için $x$ ve $y$ ikisi de tek sayıysa, $x^2 + y^2$ sayısının 4'e bölümünden kalan nedir?
:::

::: solution exr:pyt-even-leg
(a) $(2k + 1)^2 = 4(k^2 + k) + 1$ ve $(2k)^2 = 4k^2$.

(b) $x$ ve $y$ ikisi de tek sayıysa, $x^2 + y^2$ sayısının 4'e bölümünden kalan 2'dir. (a) ile hiçbir kare böyle değildir. Bu yüzden $x$ ya da $y$ çifttir.

(c) $x$ ve $y$ ikisi de çiftse $z^2$ çifttir, bu yüzden $z$ çifttir ve 2 ortak bölendir. İlkel bir üçlüde bu olamaz, bu yüzden (b) ile $x$ ile $y$'den yalnızca biri çifttir. O zaman $z^2 = x^2 + y^2$ sayısının 4'e bölümünden kalan 1'dir, bu yüzden $z$ tek sayıdır.
:::

::: hint exr:pyt-spider
İki yüzü tek bir dikdörtgene açmanın, yolun geçtiği ayrıta göre üç yolu vardır. Her birinde yol bir dikdörtgenin köşegenidir.
:::

::: solution exr:pyt-spider
Yol bir yüzden komşu bir yüze geçer. İki yüzü tek bir dikdörtgene açın. En kısa yol onun köşegenidir. Olası üç dikdörtgen $6 \times (4 + 3)$, $4 \times (6 + 3)$ ve $3 \times (6 + 4)$'tür ve köşegenleri $\sqrt{36 + 49} = \sqrt{85} \approx 9.22$ m, $\sqrt{16 + 81} = \sqrt{97} \approx 9.85$ m ve $\sqrt{9 + 100} = \sqrt{109} \approx 10.44$ m'dir. En kısa yol yaklaşık 9.22 m'dir: zeminden geçip uzun duvara tırmanan yol. Cisim köşegeni $\sqrt{36 + 16 + 9} = \sqrt{61} \approx 7.81$ m'dir.
:::

::: hint exr:pyt-all-triples
$y^2 = (z - x)(z + x)$ yazın. $z - x$ ve $z + x$ sayılarının çift olduğunu ve $\tfrac{z + x}{2}$ ile $\tfrac{z - x}{2}$ sayılarının ortak böleni olmadığını gösterin. Çarpımları $(\tfrac{y}{2})^2$ karesidir, bu yüzden her biri bir karedir: $\tfrac{z + x}{2} = m^2$ ve $\tfrac{z - x}{2} = n^2$.
:::
