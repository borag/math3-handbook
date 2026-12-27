---
title: Çözümler
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/solutions.md
source_hash: "98976418"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:dist-two-points
1. Farklar 8 ve 15'tir, bu yüzden uzaklık $\sqrt{64 + 225} = \sqrt{289} = 17$ olur.
2. Farklar $2 - (-3) = 5$ ve $-8 - 4 = -12$'dir, bu yüzden uzaklık $\sqrt{25 + 144} = 13$ olur.
3. $\sqrt{36 + 64} = \sqrt{100} = 10$ ve $\sqrt{4 + 9} = \sqrt{13}$.
4. Öğrenci iki dik kenarı toplamış: $2 + 2 = 4$. Uzaklık $\sqrt{2^2 + 2^2} = \sqrt{8} \approx 2.83$'tür. Bu, iki dik kenar boyunca giden yoldan daha kısadır.
:::

::: answer chk:dist-midpoint
1. $\left(\frac{-4 + 10}{2}, \frac{7 - 1}{2}\right) = (3, 3)$.
2. $\left(\frac{0.5 + 2}{2}, \frac{3 - 3}{2}\right) = (1.25, 0)$.
3. $Q = (2 \cdot 0 - 3, \ 2 \cdot 0 + 7) = (-3, 7)$. $Q$ noktası, $P$ noktasının orijine göre simetriğidir.
:::

::: answer chk:dist-circles
1. $(x + 1)^2 + (y - 3)^2 = 25$.
2. Merkez $(4, 0)$, yarıçap $\sqrt{7}$'dir.
3. $1^2 + (1 + 2)^2 = 1 + 9 = 10$. Bu 9'dan büyüktür, bu yüzden nokta çemberin dışındadır.
:::

::: answer chk:dist-shapes
1. Kenarların kareleri $4^2 + 1^2 = 17$, $(-1)^2 + 4^2 = 17$ ve $3^2 + 5^2 = 34$'tür. $17 + 17 = 34$ olduğundan, en uzun kenarın karşısındaki $(4, 1)$ köşesinde bir dik açı vardır.
2. Kenarlar $6$, $\sqrt{3^2 + 4^2} = 5$ ve $\sqrt{(-3)^2 + 4^2} = 5$'tir. İki kenar eşittir, bu yüzden üçgen ikizkenardır.
3. $PR$ ve $QS$ köşegenlerinin orta noktası aynıdır. $QS$'nin orta noktası $(3, 3.5)$'tir, bu yüzden $R = (2 \cdot 3 - 1, \ 2 \cdot 3.5 - 1) = (5, 6)$ olur.
:::

::: answer chk:dist-space
1. $\sqrt{4 + 36 + 81} = \sqrt{121} = 11$ cm.
2. $4\sqrt{3}$ cm, yaklaşık 6.93 cm.
3. $\sqrt{4 + 100 + 121} = \sqrt{225} = 15$.
:::

::: solution exr:dist-find
1. $\sqrt{9 + 16} = 5$.
2. $\sqrt{64 + 225} = \sqrt{289} = 17$.
3. Noktalar aynı düşey doğru üzerindedir: uzaklık $|9 - (-2)| = 11$'dir.
4. $\sqrt{9 + 4} = \sqrt{13}$.
:::

::: solution exr:dist-mid
1. $(5, 3)$.
2. $(0.5, -1)$.
3. $(-4, -5)$.
:::

::: solution exr:dist-origin-points
$\sqrt{81 + 144} = \sqrt{225} = 15$, sonra $\sqrt{1 + 4} = \sqrt{5}$ ve $\sqrt{0.36 + 0.64} = \sqrt{1} = 1$.
:::

::: solution exr:dist-circle-eq
1. $x^2 + y^2 = 36$.
2. $(x - 3)^2 + (y + 2)^2 = 16$.
3. Merkez $(-1, 6)$, yarıçap 7'dir.
4. Merkez $(0, 3)$, yarıçap $\sqrt{2}$'dir.
:::

::: solution exr:dist-box-diag
1. $\sqrt{36 + 36 + 49} = \sqrt{121} = 11$ cm.
2. $\sqrt{1 + 4 + 4} = \sqrt{9} = 3$ m.
3. $\sqrt{100 + 100 + 25} = \sqrt{225} = 15$ dm.
:::

::: solution exr:dist-error
Öğrenci $9 - (-3)$ yerine $9 - 3$ yazmış. Farklar $12$ ve $-5$'tir, bu yüzden uzaklık $\sqrt{144 + 25} = \sqrt{169} = 13$ olur.
:::

::: solution exr:dist-on-circle
Her noktanın $(-2, 3)$ noktasına uzaklığının karesini $13^2 = 169$ ile karşılaştırın.

- $(3, 15)$: $25 + 144 = 169$, çember üzerinde.
- $(10, -2)$: $144 + 25 = 169$, çember üzerinde.
- $(4, 10)$: $36 + 49 = 85$, içinde.
- $(9, 13)$: $121 + 100 = 221$, dışında.
- $(-2, -10)$: $0 + 169 = 169$, çember üzerinde.
:::

::: solution exr:dist-triangle-kind
1. $AB^2 = 36 + 4 = 40$, $BC^2 = 4 + 16 = 20$ ve $AC^2 = 16 + 36 = 52$.
2. En uzun kenar $AC$'dir. $52 < 40 + 20 = 60$ olduğundan, @thm:pyth-angle-test gereğince $B$ köşesindeki açı dar açıdır. Diğer iki açı daha kısa kenarların karşısındadır, bu yüzden onlar da dar açıdır. Üçgen dar açılıdır.
3. $\sqrt{40} + \sqrt{20} + \sqrt{52} \approx 6.32 + 4.47 + 7.21 = 18.0$.
:::

::: solution exr:dist-unknown
Karelerden $3^2 + (5 - k)^2 = 25$ elde edilir, bu yüzden $(5 - k)^2 = 16$ olur. O zaman $5 - k = 4$ ya da $5 - k = -4$ olur ve $k = 1$ ya da $k = 9$ bulunur. $(4, 5)$ noktasına uzaklığı 5 olan noktalar, yarıçapı 5 olan bir çember oluşturur. $x = 1$ düşey doğrusu bu çemberi iki noktada keser: $(1, 1)$ ve $(1, 9)$.
:::

::: solution exr:dist-other-end
1. $B = (2 \cdot 2 - 6, \ 2 \cdot 3 + 1) = (-2, 7)$.
2. $B = (1.5, -4)$.
:::

::: solution exr:dist-rhombus
1. $AB^2 = 16 + 9 = 25$, $BC^2 = 25 + 0 = 25$, $CD^2 = 16 + 9 = 25$ ve $DA^2 = 25$. Dört kenarın hepsi 5'tir.
2. $AC = \sqrt{81 + 9} = \sqrt{90} \approx 9.49$ ve $BD = \sqrt{1 + 9} = \sqrt{10} \approx 3.16$. İki köşegenin de orta noktası $(4.5, 1.5)$'tir.
:::

::: solution exr:dist-three-points
$P(x, y)$ yazın. $PO^2 = PA^2$ eşitliğinden $x^2 + y^2 = (x - 8)^2 + y^2$ bulunur, bu yüzden $16x = 64$ ve $x = 4$ olur. $PO^2 = PB^2$ eşitliğinden $x^2 + y^2 = x^2 + (y - 6)^2$ bulunur, bu yüzden $12y = 36$ ve $y = 3$ olur. Böylece $P = (4, 3)$ ve $PO = 5$'tir. Çember $(x - 4)^2 + (y - 3)^2 = 25$'tir. $P$ noktası $AB$'nin orta noktasıdır ve $AB = 10$ bir çaptır.
:::

::: solution exr:dist-on-a-line
1. @thm:sqr-product gereğince $AB = \sqrt{4 + 16} = \sqrt{20} = 2\sqrt{5}$, $BC = \sqrt{9 + 36} = \sqrt{45} = 3\sqrt{5}$ ve $AC = \sqrt{25 + 100} = \sqrt{125} = 5\sqrt{5}$ olur.
2. $2\sqrt{5} + 3\sqrt{5} = 5\sqrt{5}$. $B$ noktası $AC$ doğrusu üzerinde olmasaydı $ABC$ bir üçgen olurdu ve @thm:ruc-triangle-inequality $AC < AB + BC$ verirdi. Bu yüzden $B$ noktası $AC$ doğrusu üzerindedir.
:::

::: solution exr:dist-space-points
1. Farklar 2, 3 ve 6'dır, bu yüzden uzaklık $\sqrt{4 + 9 + 36} = 7$ olur.
2. $\sqrt{40^2 + 30^2 + 120^2} = \sqrt{1600 + 900 + 14\,400} = \sqrt{16\,900} = 130$ m.
:::

::: hint exr:dist-ant
İki yüzü $6$ cm × $(3 + 2)$ cm, yani $6$ cm × $5$ cm boyutlarında bir dikdörtgen olacak şekilde açarsanız, üst yüzden ve ön yüzden geçen yol tek bir doğru parçası olur.
:::

::: solution exr:dist-ant
1. Cisim köşegeni $\sqrt{36 + 9 + 4} = \sqrt{49} = 7$ cm'dir. Bu köşegen kutunun içinden geçer, karınca ise dışarıda kalır.
2. Açılan üç dikdörtgen $6 \times (3 + 2)$, $3 \times (6 + 2)$ ve $2 \times (6 + 3)$ boyutlarındadır. Köşegenleri $\sqrt{36 + 25} = \sqrt{61} \approx 7.81$, $\sqrt{9 + 64} = \sqrt{73} \approx 8.54$ ve $\sqrt{4 + 81} = \sqrt{85} \approx 9.22$'dir. En kısa yol $\sqrt{61} \approx 7.81$ cm'dir. Bu yol, olması gerektiği gibi cisim köşegeninden daha uzundur.
:::

::: hint exr:dist-mid-segment
@thm:dist-midpoint ispatındaki gibi, $M$'den $N$'ye koordinat farklarını bulun.
:::

::: solution exr:dist-mid-segment
@thm:dist-midpoint gereğince $M = \left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$ ve $N = \left(\frac{x_1 + x_3}{2}, \frac{y_1 + y_3}{2}\right)$'tür. $M$'den $N$'ye koordinatlar $\frac{x_3 - x_2}{2}$ ve $\frac{y_3 - y_2}{2}$ kadar değişir. Bunlar, $B$'den $C$'ye değişimlerin yarısıdır. Bu yüzden @thm:dist-formula gereğince
$$
MN = \frac{1}{2}\sqrt{(x_3 - x_2)^2 + (y_3 - y_2)^2} = \frac{1}{2} BC .
$$
Deneme: $M = (4, 1)$ ve $N = (1, 3)$, bu yüzden $MN = \sqrt{9 + 4} = \sqrt{13}$. Ayrıca $BC = \sqrt{36 + 16} = \sqrt{52} = 2\sqrt{13}$.
:::

::: hint exr:dist-whole-points
$x^2$ ve $y^2$ sayılarının ikisi de 50'den büyük olmayan tam kare sayılardır. 0, 1, 4, 9, 16, 25, 36 ve 49 tam kare sayılarını sıralayın ve toplamı 50 olan çiftleri bulun.
:::

::: solution exr:dist-whole-points
$x^2 \le 50$ olduğundan $x$ sayısı $-7$ ile $7$ arasındadır. $x^2 = 0, 1, 4, 9, 16, 25, 36, 49$ için geriye kalan $50 - x^2$ değerleri $50, 49, 46, 41, 34, 25, 14, 1$'dir. Bunlardan yalnızca 49, 25 ve 1 tam karedir. Bu yüzden $x^2$ değeri 1, 25 ya da 49, $y^2$ değeri de buna göre 49, 25 ya da 1'dir. Noktalar, işaretlerin her seçimiyle $(\pm 1, \pm 7)$, $(\pm 5, \pm 5)$ ve $(\pm 7, \pm 1)$ noktalarıdır. Toplam $4 + 4 + 4 = 12$ nokta vardır.
:::
