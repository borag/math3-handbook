---
title: Çözümler
source: content/S16-euclidean-geometry/12-coordinate-proofs/solutions.md
source_hash: "284dd6b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cop-axes
1. $\left( \frac{-3 + 7}{2}, \frac{5 - 1}{2} \right) = (2, 2)$.
2. @eq:cop-section ile $m = 2$ ve $n = 1$ için: $\left( \frac{0 + 2 \cdot 9}{3}, \frac{0 + 2 \cdot 6}{3} \right) = (6, 4)$.
3. Dikme ayakları @thm:pll-perpendicular-exists teoreminden gelir. @thm:cop-coordinates teoreminin ispatı paralellik aksiyomunu @cor:pll-perp-to-parallel üzerinden kullanır: $y$ eksenine dik olan bir doğru her düşey doğruyu keser ve ona diktir.
:::

::: answer chk:cop-lines
1. Eğim $\frac{-4 - 4}{3 - (-1)} = -2$'dir ve doğru $y - 4 = -2(x + 1)$, yani $y = -2x + 2$'dir.
2. İkinci doğru $y = -\frac32 x + \frac52$'dir. Eğimlerin çarpımı $\frac23 \cdot \left( -\frac32 \right) = -1$'dir, bu yüzden doğrular birbirine diktir.
3. $m_1 = m_2$ ise doğrular paraleldir ya da çakışıktır ve kesişmeleri gerekmez. İspat için ortak bir $P$ noktası gerekir.
:::

::: answer chk:cop-choosing
1. Eksenler seçildikten sonra bir dikdörtgen iki komşu kenarıyla belirlenir, bu yüzden 2 harf gerekir, örneğin $A = (0, 0)$, $B = (a, 0)$, $C = (a, c)$, $D = (0, c)$. Bir kare için 1 harf yeterlidir.
2. Yerleşimde yalnızca 2 harf vardır ve $A$'da bir dik açı vardır. Yani öğrenci bu özelliği yalnızca dikdörtgenler için ispatlamıştır.
3. @eq:cop-median ile $AD^2 = \frac{2 \cdot 16 + 2 \cdot 36 - 64}{4} = 10$, yani $AD = \sqrt{10} \approx 3.16$.
4. $p = 4$, $q = 1$, $u = 1$, $v = 3$, bu yüzden alan $\frac12 |12 - 1| = \frac{11}{2}$'dir.
:::

::: answer chk:cop-centres
1. $\left( \frac{-2 + 4 + 1}{3}, \frac{1 - 3 + 8}{3} \right) = (1, 2)$.
2. $H = \left( 0, -\frac{(-1) \cdot 4}{2} \right) = (0, 2)$, $O = \left( \frac32, \frac{4 - 4}{4} \right) = \left( \frac32, 0 \right)$ ve $G = \left( 1, \frac23 \right)$. Sonra $\frac13 (0 + 3) = 1$ ve $\frac13 (2 + 0) = \frac23$. Burada $H = A$ ve $O$, $BC$'nin orta noktasıdır: üçgenin $A$'da bir dik açısı vardır.
3. $BC$ doğrusu $x$ eksenidir, bu yüzden $A$'dan ona çizilen dikme, $A$'dan geçen düşey doğrudur, yani $y$ eksenidir.
:::

::: answer chk:cop-circles
1. $(x + 4)^2 + (y - 1)^2 = 16 + 1 - 8 = 9$, yani merkez $(-4, 1)$ ve yarıçap 3'tür.
2. @eq:cop-tangent gereğince teğet $x - 3y = 10$ doğrusudur.
3. $y = 4 - x$ koyun: $x^2 + (4 - x)^2 = 4$ denkleminden $x^2 - 4x + 6 = 0$ çıkar ve diskriminant $16 - 24 < 0$'dır. Yani doğru çemberi kesmez.
:::

::: answer chk:cop-compare
1. Birçok cevap mümkündür. Örneğin Varignon teoremi koordinatlarla daha iyidir, çünkü ispat iki satırdır ve bütün dörtgenleri kapsar. Çevre açı teoremi ise sentetik yolla daha iyidir, çünkü açılarla ilgilidir.
2. Bu bölümün araçları, eğimlerle yalnızca bir açının dik açı olup olmadığını sınayabilir. Dik açı olmayan iki açıyı karşılaştıramaz.
3. Bölüm 3. Bu bölüm onu @thm:cop-coordinates teoreminin ispatında @cor:pll-perp-to-parallel üzerinden kullandı, dolayısıyla sonraki her sonuçta kullandı.
:::

## Alıştırmalar

::: solution exr:cop-midpoints
(a) $(2, 1)$.

(b) $AB = \sqrt{8^2 + 4^2} = \sqrt{80} = 4\sqrt5 \approx 8.94$.

(c) $AP = \frac14 AB$, yani @prop:cop-section önermesinde $t = \frac14$ alınır: $P = (-2 + 2, 3 - 1) = (0, 2)$.
:::

::: solution exr:cop-slopes-classify
(a) İkinci doğru $y = 3x - \frac72$'dir. İki eğim de 3'tür, bu yüzden doğrular paraleldir.

(b) Eğimlerin çarpımı $-1$'dir, bu yüzden doğrular birbirine diktir.

(c) Eğimler $-\frac23$ ve $\frac32$'dir, çarpımları $-1$'dir, bu yüzden doğrular birbirine diktir.

(d) Eğimler $2$ ve $-2$'dir, çarpımları $-4$'tür. Doğrular ne paraleldir ne de diktir.
:::

::: solution exr:cop-circle-centre
(a) $(x + 1)^2 + (y - 2)^2 = 9$.

(b) $x^2 + (y - 5)^2 = 25$: merkez $(0, 5)$ ve yarıçap 5'tir.

(c) Çember $(x - 2)^2 + (y + 1)^2 = 9$'dur. $(4, 1)$ için sol taraf $4 + 4 = 8 < 9$'dur, yani nokta merkeze 3'ten daha yakındır ve çemberin içindedir.
:::

::: solution exr:cop-right-check
$P = (1, 1)$, $Q = (5, 3)$ ve $R = (3, 7)$ olsun. O zaman $PQ^2 = 16 + 4 = 20$, $QR^2 = 4 + 16 = 20$ ve $PR^2 = 4 + 36 = 40$. $PQ^2 + QR^2 = PR^2$ olduğundan @thm:pyt-converse, $Q$'da bir dik açı verir. Eğimlerle: $PQ$'nun eğimi $\frac{2}{4} = \frac12$, $QR$'nin eğimi $\frac{4}{-2} = -2$'dir ve çarpımları $-1$'dir (@thm:cop-perpendicular). $PQ = QR$ olduğundan üçgen ikizkenardır da.
:::

::: solution exr:cop-tangent-line
@eq:cop-tangent ile $(3, -4)$ noktasında $3x - 4y = 25$, $(-5, 0)$ noktasında $-5x = 25$, yani $x = -5$.
:::

::: solution exr:cop-centroid-numbers
(a) $(2, 3)$.

(b) $x_C = 3 \cdot 1 - 2 + 1 = 2$ ve $y_C = 3 \cdot 2 - 5 - 1 = 0$, yani $C = (2, 0)$.
:::

::: solution exr:cop-parallelogram-fourth
$AC$ ve $BD$ köşegenlerinin orta noktası aynıdır, bu yüzden $x_D = x_A + x_C - x_B = 2$ ve $y_D = y_A + y_C - y_B = 6$: $D = (2, 6)$. Kontrol: $AB$ ve $DC$'nin eğimi $\frac14$, $BC$ ve $AD$'nin eğimi 4'tür.
:::

::: solution exr:cop-rhombus-diagonals
$A = (0, 0)$, $B = (a, 0)$, $D = (b, c)$ ve $C = (a + b, c)$ için $AB = AD$ koşulu $a^2 = b^2 + c^2$'dir. $b = a$ ya da $b = -a$ olsaydı $c = 0$ olurdu, bu yanlıştır. Yani $AC$'nin eğimi $\frac{c}{a + b}$, $BD$'nin eğimi $\frac{c}{b - a}$'dır. Çarpım $\frac{c^2}{b^2 - a^2} = \frac{c^2}{-c^2} = -1$'dir, bu yüzden $AC \perp BD$.
:::

::: solution exr:cop-rectangle-diagonals
Aynı yerleşimle $AC^2 = (a + b)^2 + c^2$ ve $BD^2 = (b - a)^2 + c^2$. Bunlar $4ab = 0$ olduğunda eşittir; $a > 0$ olduğundan buradan $b = 0$ çıkar. O zaman $D = (0, c)$ ve $C = (a, c)$. $AB$ ve $DC$ kenarları yatay, $AD$ ve $BC$ kenarları düşeydir, bu yüzden dört açı da diktir (@thm:cop-perpendicular) ve $ABCD$ bir dikdörtgendir. Bu, @thm:pgm-rectangle-rhombus (a) sonucunu yeniden ispatlar.
:::

::: solution exr:cop-parallelogram-law
Aynı yerleşimle $AC^2 + BD^2 = (a + b)^2 + c^2 + (b - a)^2 + c^2 = 2a^2 + 2(b^2 + c^2) = 2\,AB^2 + 2\,AD^2$. İkinci yol: köşegenler $M$'de birbirini ortalar, bu yüzden $AM$, $ABD$ üçgeninin bir kenarortayıdır ve $AM = \frac12 AC$, $BM = \frac12 BD$'dir. @thm:cop-apollonius gereği $AB^2 + AD^2 = 2 \cdot \frac14 AC^2 + 2 \cdot \frac14 BD^2$. İki ile çarpın.
:::

::: solution exr:cop-isosceles-medians
$AC$'nin orta noktası $(b, h)$'dir, bu yüzden $B$'den çıkan kenarortayın karesi $(3b)^2 + h^2$'dir. $AB$'nin orta noktası $(-b, h)$'dir, bu yüzden $C$'den çıkan kenarortayın karesi de $(3b)^2 + h^2$'dir. Yerleşime izin vardır, çünkü teorem yalnızca ikizkenar üçgenlerle ilgilidir. Her ikizkenar üçgen bu biçimde yerleştirilebilir: $BC$'yi $x$ eksenine ve orijini $BC$'nin orta noktasına koyun. O zaman $A$, $BC$'nin orta dikmesi üzerindedir (@thm:iso-perp-bisector) ve bu doğru $y$ eksenidir.
:::

::: solution exr:cop-perp-bisector-equation
Orta nokta $(3, 3)$'tür ve $AB$'nin eğimi $\frac12$'dir. Yani orta dikmenin eğimi $-2$'dir: $y - 3 = -2(x - 3)$, yani $2x + y = 9$. İkinci yol: $(x - 1)^2 + (y - 2)^2 = (x - 5)^2 + (y - 4)^2$ denkleminden $-2x - 4y + 5 = -10x - 8y + 41$ çıkar, yani $8x + 4y = 36$, ya da $2x + y = 9$.
:::

::: solution exr:cop-centres-numbers
Burada $a = 4$, $b = -2$ ve $c = 6$. Yani $H = \left( 0, \frac{12}{4} \right) = (0, 3)$, $O = \left( 2, \frac{16 - 12}{8} \right) = \left( 2, \frac12 \right)$ ve $G = \left( \frac43, \frac43 \right)$. Sonra $OA^2 = 4 + \frac{49}{4}$, $OB^2 = 16 + \frac14$ ve $OC^2 = 16 + \frac14$; üçü de $\frac{65}{4}$'e eşittir. Ayrıca $\frac13 (0 + 4) = \frac43$ ve $\frac13 (3 + 1) = \frac43$.
:::

::: solution exr:cop-enlargement
(a) Görüntünün bir $(X, Y)$ noktası, $y = 2x + 1$ olmak üzere $(3x, 3y)$'dir. Buradan $\frac{Y}{3} = 2 \cdot \frac{X}{3} + 1$, yani $Y = 2X + 3$ bulunur. Görüntü, birinci doğruya paralel olan $y = 2x + 3$ doğrusudur.

(b) Aynı biçimde $\left( \frac{X}{3} \right)^2 + \left( \frac{Y}{3} \right)^2 = 4$, bu yüzden görüntü yarıçapı 6 olan $x^2 + y^2 = 36$ çemberidir.
:::

::: solution exr:cop-line-circle
(a) $x^2 + (2x - 5)^2 = 10$ denkleminden $5x^2 - 20x + 15 = 0$, yani $x^2 - 4x + 3 = 0$ çıkar. Demek ki $x = 1$ ya da $x = 3$ ve noktalar $(1, -3)$ ile $(3, 1)$'dir.

(b) $x^2 + (2x + k)^2 = 5$ denkleminden $5x^2 + 4kx + k^2 - 5 = 0$ çıkar. Diskriminant $16k^2 - 20(k^2 - 5) = 100 - 4k^2$'dir. $k = 5$ ya da $k = -5$ olduğunda 0'dır. Kontrol: @exr:cop-distance-line ile orijinden $2x - y = -k$ doğrusuna uzaklık $\frac{|k|}{\sqrt5} = \sqrt5$'tir ve bu yarıçaptır.
:::

::: solution exr:cop-trapezoid-midsegment
$a > 0$, $h \ne 0$ ve $b > c$ olmak üzere $A = (0, 0)$, $B = (2a, 0)$, $D = (2c, 2h)$ ve $C = (2b, 2h)$ alın. O zaman $DC$ yataydır, yani $DC \parallel AB$. Orta noktalar $M = (c, h)$ ve $N = (a + b, h)$'dir. Yani $MN$ yataydır, $AB$'ye paraleldir ve $MN = a + b - c = \frac12 (2a + (2b - 2c)) = \frac12 (AB + DC)$. Yerleşimde 4 harf var: 4 nokta için $2 \cdot 4 - 3 = 5$ gerekir ve $AB \parallel DC$ koşulu birini eler.
:::

::: solution exr:cop-shoelace
(a) $p = 5$, $q = 2$, $u = 2$, $v = 7$, bu yüzden alan $\frac12 |35 - 4| = \frac{31}{2}$'dir.

(b) $x_i y_{i+1} - x_{i+1} y_i$ olan dört sayı $2 - 7 = -5$, $42 - 12 = 30$, $30 - 12 = 18$ ve $2 - 5 = -3$'tür. Toplamları 40'tır, yani alan 20'dir.
:::

::: solution exr:cop-thales-converse
$P = (x, y)$ olsun. O zaman $P \ne A$ ve $P \ne B$. $PA$ düşey olsaydı @thm:cop-perpendicular gereği $PB$ yatay olurdu, yani $y = 0$ ve $x = -r$ olurdu ve $P = A$ olurdu, bu yanlıştır. Yani $PA$ düşey değildir ve aynı biçimde $PB$ de düşey değildir. @thm:cop-perpendicular ile
$$ \frac{y}{x + r} \cdot \frac{y}{x - r} = -1 , $$
yani $y^2 = r^2 - x^2$ ve $x^2 + y^2 = r^2$.
:::

::: hint exr:cop-outside
(a) @eq:cop-distance ile $AP = t \cdot AB$, $BP = (t - 1) \cdot AB$ ve böylece $AB + BP = AP$ bulun. Noktalar, @prop:cop-line önermesindeki $AB$ doğrusunun denklemini sağlar. Sonra @def:prf-between kullanın. (b) $P = (1 + 3 \cdot 2, 1 + 3 \cdot 1) = (7, 4)$.
:::

::: hint exr:cop-varignon-line
$P$'den $Q$'ya adım, $A$'dan $C$'ye adımın yarısıdır ve $Q$'dan $R$'ye adım, $B$'den $D$'ye adımın yarısıdır. $P \ne Q$ olan üç $P$, $Q$, $R$ noktası, ancak ve ancak iki adım düşeyse ya da eğimleri aynıysa bir doğru üzerindedir (@prop:cop-line). Örnek için $A = (0, 0)$, $B = (0, 1)$, $C = (1, 0)$ ve $D = (1, 1)$ alın: o zaman $P$, $Q$, $R$, $S$ noktalarının hepsi $y = \frac12$ doğrusu üzerindedir.
:::

::: hint exr:cop-distance-line
(a) $F$'nin $\ell$ denklemini sağladığını ve $OF \perp \ell$ olduğunu kontrol edin: $p$ ve $q$ 0 değilse eğimler $\frac{q}{p}$ ve $-\frac{p}{q}$'dir. Sonra $OF^2 = \frac{(p^2 + q^2) r^2}{(p^2 + q^2)^2}$. @thm:iso-shortest gereği $OF$ uzaklıktır. (b) Orijini $(x_0, y_0)$'a alan ve yönleri aynı olan eksenlerde yeni koordinatlar $X = x - x_0$ ve $Y = y - y_0$'dır ve $\ell$ doğrusu $pX + qY = r - p x_0 - q y_0$ olur. @ex:cop-foot için $2x - y = 1$ doğrusu ve $(6, 1)$ noktası $\frac{|12 - 1 - 1|}{\sqrt5} = 2\sqrt5$ verir.
:::

::: hint exr:cop-line-points
$X_t$, $\ell$ üzerindedir, çünkü $tv = m \cdot tu$. Sonra $P X_t^2 = t^2 (u^2 + v^2) = t^2$. $\ell$ üzerinde $x$ koordinatı $x$ olan nokta $t = \frac{x - p}{u}$ için $X_t$'dir ve başka hiçbir $t$ için değildir.
:::

::: hint exr:cop-euler-isosceles
$AB^2 = a^2 + b^2$ ve $AC^2 = a^2 + c^2$'dir ve $b \ne c$ iken $b^2 = c^2$ ise $c = -b$ olur. O zaman $x_O = x_G = x_H = 0$. Euler doğrusu üçgenin simetri eksenidir, yani $A$ ile $BC$'nin orta noktasından geçen doğrudur.
:::

::: hint exr:cop-incentre
(a) $(x, y)$ noktasının $x$ eksenine uzaklığı $|y|$, $y$ eksenine uzaklığı $|x|$'tir. Üçüncü kenar $3x + 4y = 12$ doğrusudur, bu yüzden $\frac{|7s - 12|}{5} = s$. $I$ üçgenin içinde olduğundan $7s < 12$ ve $s = 1$. (b) $a = 5$, $b = 3$, $c = 4$ ve $\frac{5 \cdot (0, 0) + 3 \cdot (4, 0) + 4 \cdot (0, 3)}{12} = (1, 1)$. Genel olarak $a$, $b$ ve $c$ uzaklık formülüyle karekök olur ve onlarla hesap uzundur.
:::

::: hint exr:cop-nine-point
(a) $y_H = -\frac{2bc}{2a}$ ile $O$ ve $H$'nin koordinatlarının ortalamasını alın. (b) Üç nokta $D = \left( \frac{b + c}{2}, 0 \right)$, $(0, 0)$ ve $\left( 0, \frac{a^2 - bc}{2a} \right)$'dır. Her biri için $N$'den koordinat farkları $\pm\frac{b + c}{4}$ ve $\pm\frac{a^2 - bc}{4a}$'dır. (c) $R^2 - 4\,ND^2 = \frac{(c - b)^2 - (b + c)^2}{4} + \frac{(a^2 + bc)^2 - (a^2 - bc)^2}{4a^2} = -bc + bc = 0$ olduğunu gösterin. (d) $N$ noktası ve $R$ sayısı eksenlere bağlı değildir. Kenarları sırayla $x$ eksenine koyun.
:::
