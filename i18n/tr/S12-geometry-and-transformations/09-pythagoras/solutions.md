---
title: Çözümler
source: content/S12-geometry-and-transformations/09-pythagoras/solutions.md
source_hash: "0aee08bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:pyth-squares
1. Hipotenüs, $Q$ köşesindeki dik açının karşısındaki $PR$'dir. Dik kenarlar $PQ$ ve $QR$'dir.
2. Onu çevreleyen karenin kenarı $1 + 3 = 4$, alanı 16'dır. Dört üçgenin her birinin alanı $\frac{1}{2} \cdot 1 \cdot 3 = 1.5$'tir, hepsi birlikte 6 eder. Böylece eğik karenin alanı $16 - 6 = 10$ olur ve $10 = 1^2 + 3^2$'dir.
3. Alan $1 + 1 = 2$ olduğu için hipotenüs $\sqrt{2}$'dir. Bu, @prop:irr-diagonal ile uyumludur: hipotenüs, kenarı 1 olan bir karenin köşegenidir.
:::

::: answer chk:pyth-proof
1. Büyük karenin alanı $(2 + 5)^2 = 49$'dur. Dört üçgenin alanı $4 \cdot \frac{1}{2} \cdot 2 \cdot 5 = 20$'dir. İç karenin alanı $49 - 20 = 29$'dur ve $29 = 2^2 + 5^2$'dir.
2. Eşkenar dörtgenin dört kenarı eşit uzunluktadır ama açıları dik değilse alanı $c^2$'den küçüktür. İspat için $c^2$ alanı gerekir, bu yüzden dik açılar da gerekir.
3. $\sqrt{12^2 + 5^2} = \sqrt{144 + 25} = \sqrt{169} = 13$ cm.
:::

::: answer chk:pyth-finding
1. $\sqrt{49 + 576} = \sqrt{625} = 25$.
2. $\sqrt{169 - 144} = \sqrt{25} = 5$.
3. $\sqrt{1 + 9} = \sqrt{10} \approx 3.16$.
4. 13 en uzun kenardır, bu yüzden hipotenüstür. 5 ve 12 olan dik kenarların kareleri toplamı 13'ün karesine eşittir: $25 + 144 = 169$. Öğrenci hipotenüsü bir dik kenarın yerine koymuş, $25 + 169 = 194$ ise 144 değildir.
:::

::: answer chk:pyth-converse
1. Evet. $9^2 + 40^2 = 81 + 1600 = 1681 = 41^2$ olduğundan @thm:pyth-converse gereği 41 olan kenarın karşısındaki açı dik açıdır.
2. En uzun kenar 6'dır. $4^2 + 5^2 = 41$, $6^2 = 36$'dan büyük olduğu için 6 olan kenarın karşısındaki açı dar açıdır. Diğer iki açı da dardır, bu yüzden üçgen dar açılıdır.
3. Öğrenci dik açı olmadığı konusunda haklıdır. Ama $13 < 16$ olduğundan @thm:pyth-angle-test gereği 4 olan kenarın karşısındaki açı geniş açıdır. Üçgen dar açılı değil, geniş açılıdır.
:::

::: answer chk:pyth-triples
1. Evet. $20^2 + 21^2 = 400 + 441 = 841 = 29^2$.
2. $b = \frac{169 - 1}{2} = 84$ ve $c = 85$. Kontrol edin: $169 + 7056 = 7225 = 85^2$.
3. 1 ve 3 olan dik kenarlar, çünkü $1 + 9 = 10$. Sarmal $\sqrt{10}$'a ulaşmak için 9 üçgen ister, bu yol ise yalnızca bir üçgen. 8 üçgen kazandırır.
4. Hayır. @prop:pyth-shortest gereği musluktan çite giden en kısa yol dikmedir ve 6 m'dir. Çitin her noktası musluğa en az 6 m uzaklıktadır ve 6 m, 5 m'den fazladır.
:::

::: solution exr:pyth-name-sides
1. Hipotenüs $KL$'dir. Dik kenarlar $KM$ ve $LM$'dir.
2. $Z$ köşesindeki açı $180^\circ - 35^\circ - 55^\circ = 90^\circ$'dir. Bu yüzden hipotenüs $XY$'dir, dik kenarlar $XZ$ ve $YZ$'dir.
3. Hipotenüs $EF$'dir. Dik kenarlar $DE$ ve $DF$'dir.
:::

::: solution exr:pyth-hypotenuse
1. $\sqrt{36 + 64} = \sqrt{100} = 10$.
2. $\sqrt{81 + 144} = \sqrt{225} = 15$.
3. $\sqrt{2} \approx 1.41$.
4. $\sqrt{4 + 25} = \sqrt{29} \approx 5.39$.
5. $\sqrt{0.09 + 0.16} = \sqrt{0.25} = 0.5$.
:::

::: solution exr:pyth-leg
1. $\sqrt{169 - 25} = \sqrt{144} = 12$.
2. $\sqrt{625 - 49} = \sqrt{576} = 24$.
3. $\sqrt{36 - 9} = \sqrt{27} \approx 5.20$.
4. $\sqrt{1 - 0.36} = \sqrt{0.64} = 0.8$.
:::

::: solution exr:pyth-sum-error
Birinci öğrenci uzunlukları toplamış. Bağıntı uzunlukları değil, kareleri toplar (@pit:pyth-sum). Ayrıca üçgen eşitsizliği gereği $c < 5 + 12$ olduğundan 17 doğru olamaz. İkinci öğrenci 12 hipotenüsmüş gibi çıkarma yapmış. Oysa dik kenarlar 5 ve 12'dir ve hipotenüs en uzun kenardır. Doğru cevap $c = \sqrt{25 + 144} = \sqrt{169} = 13$'tür.
:::

::: solution exr:pyth-right-test
1. Evet: $64 + 225 = 289 = 17^2$. Dik açı 8 ve 15 olan kenarların arasındadır.
2. Hayır: $49 + 64 = 113$ ve $11^2 = 121$.
3. Evet: $144 + 256 = 400 = 20^2$. Dik açı 12 ve 16 olan kenarların arasındadır. Bu, 3, 4, 5'in 4 ile çarpılmış hâlidir.
4. Evet: $4 + 9 = 13 = (\sqrt{13})^2$. Dik açı 2 ve 3 olan kenarların arasındadır.
5. Hayır: $100 + 576 = 676 = 26^2$ ve $25^2 = 625$. Üçgen dar açılıdır.
:::

::: solution exr:pyth-kind
1. Dar açılı: $25 + 49 = 74 > 64$.
2. Geniş açılı: $36 + 49 = 85 < 100$.
3. Dik: $121 + 3600 = 3721 = 61^2$.
:::

::: solution exr:pyth-rectangles
1. $\sqrt{400 + 441} = \sqrt{841} = 29$ cm.
2. $7\sqrt{2} \approx 9.90$ m.
3. Kapının köşegeni $\sqrt{4 + 0.81} = \sqrt{4.81}$ m'dir. $2.19^2 = 4.7961 < 4.81$ olduğundan köşegen 2.19 m'den uzundur. Bu yüzden 2.1 m'lik tahta geçer.
:::

::: solution exr:pyth-walk
Yürüyüşün iki parçası bir dik üçgenin dik kenarlarıdır. Düz çizgi $\sqrt{49 + 576} = \sqrt{625} = 25$ km'dir. Yürüyüş $7 + 24 = 31$ km'dir, yani düz çizgi 6 km daha kısadır.
:::

::: solution exr:pyth-grid
1. $\sqrt{9 + 1} = \sqrt{10} \approx 3.16$.
2. $\sqrt{4 + 4} = \sqrt{8} = 2\sqrt{2} \approx 2.83$.
3. $\sqrt{16 + 9} = 5$.
4. $\sqrt{144 + 25} = 13$.

3 ve 4'teki uzunluklar doğal sayıdır.
:::

::: solution exr:pyth-isosceles
Üçgene $ABC$ deyin: $AB = AC = 10$ ve $BC = 12$ olsun. $H$, $A$'dan inen yüksekliğin ayağı olsun ve $AH = h$ olsun.

1. $AHB$ ve $AHC$ üçgenlerinin $H$'de dik açısı ve 10 olan hipotenüsü vardır. Bu yüzden $BH^2 = 100 - h^2 = CH^2$ olur ve @thm:sqr-one-root gereği $BH = CH$'dir. $BC$ doğrusunun $B$'ye ve $C$'ye eşit uzaklıktaki tek noktası orta noktadır. Böylece $BH = CH = 6$'dır.
2. $h^2 = 100 - 36 = 64$, yani $h = 8$. Alan $\frac{1}{2} \cdot 12 \cdot 8 = 48$'dir.
:::

::: solution exr:pyth-equilateral
1. Yüksekliğin ayağı kenarı, uzunluğu 1 olan iki eş parçaya böler. Bu yüzden yükseklik $\sqrt{4 - 1} = \sqrt{3} \approx 1.73$'tür.
2. Alan $\frac{1}{2} \cdot 2 \cdot \sqrt{3} = \sqrt{3} \approx 1.73$'tür.
3. $h$ yüksekliği, hipotenüsü $s$ ve diğer dik kenarı $\frac{s}{2}$ olan bir dik üçgenin dik kenarıdır. Bu yüzden $h^2 = s^2 - \frac{s^2}{4} = \frac{3s^2}{4}$ olur ve @thm:sqr-product gereği $h = \frac{\sqrt{3} \cdot s}{2}$'dir.
:::

::: solution exr:pyth-rhombus
Köşegenler eşkenar dörtgeni dik kenarları 3 cm ve 4 cm olan dört dik üçgene böler. Her kenar bir hipotenüstür: $\sqrt{9 + 16} = 5$ cm. Çevre uzunluğu $4 \cdot 5 = 20$ cm'dir.
:::

::: solution exr:pyth-box
1. $\sqrt{9 + 16} = 5$ dm.
2. Dik kenarlar tabanın köşegeni olan 5 dm ve düşey ayrıt olan 12 dm'dir. Çubuk $\sqrt{25 + 144} = \sqrt{169} = 13$ dm'dir.
:::

::: solution exr:pyth-even-rule
1. $(b + 2)^2 = b^2 + 4b + 4$. Bu yüzden $a^2 + b^2 = (b + 2)^2$ ancak ve ancak $a^2 = 4b + 4$ olduğunda sağlanır.
2. $a = 2m$ yazın. O zaman $\frac{a^2}{4} = m^2$ olur, bu yüzden $b = m^2 - 1$ bir doğal sayıdır ve $m \ge 2$ olduğundan $b \ge 3$'tür. Ayrıca $4b + 4 = a^2$ olduğundan 1. madde gereği $a$, $b$, $b + 2$ sayıları bir üçlüdür.
3. Tablo:

| $a$ | 4 | 6 | 8 | 10 | 12 |
| --- | --- | --- | --- | --- | --- |
| $b$ | 3 | 8 | 15 | 24 | 35 |
| $b + 2$ | 5 | 10 | 17 | 26 | 37 |

6, 8, 10 üçlüsü 3, 4, 5'in 2 ile çarpılmış hâlidir, 10, 24, 26 üçlüsü de 5, 12, 13'ün 2 ile çarpılmış hâlidir. 4, 3, 5 ile 8, 15, 17 ve 12, 35, 37 üçlüleri daha küçük bir üçlünün katı değildir.
:::

::: hint exr:pyth-trapezoid
1\. madde için bağıntıyı $GDF$ ve $FEK$ üçgenlerinde kullanın. 2. madde için $EFK$ açısının $DGF$ açısına eşit olduğunu gösterin ve $GDF$ üçgeninin iç açıları toplamını kullanın.
:::

::: solution exr:pyth-trapezoid
1. $GDF$ üçgeninin $D$'de dik açısı vardır ve dik kenarları $DF = a$ ile $DG = b$'dir. Bu yüzden $GF^2 = a^2 + b^2 = c^2$ ve $GF = c$'dir. Aynı şekilde $FEK$ üçgeninin dik kenarları $FE = b$ ve $EK = a$'dır, bu yüzden $FK = c$'dir.
2. $GDF$ ve $FEK$ üçgenlerinin üç kenarı da $a$, $b$ ve $c$'dir, bu yüzden @thm:cng-sss gereği eştirler. $DGF$ açısı birinci üçgende $a$ kenarının karşısındadır, $EFK$ açısı da ikinci üçgende $a$ kenarının karşısındadır. Bu yüzden bu açılar eşittir. $GDF$ üçgeninde $DFG$ ve $DGF$ açılarının toplamı $90^\circ$'dir. Böylece $DFG$ ve $EFK$ açılarının toplamı $90^\circ$ olur. $D$, $F$, $E$ noktaları bir doğru üzerindedir, bu yüzden $GFK$ açısı $180^\circ - 90^\circ = 90^\circ$'dir.
3. Yamuğun alanı $\frac{1}{2}(a + b)(a + b) = \frac{1}{2}(a + b)^2$'dir. Aynı zamanda üç dik üçgenin alanları toplamıdır: $\frac{1}{2}ab + \frac{1}{2}ab + \frac{1}{2}c^2$. Bu yüzden $\frac{1}{2}(a^2 + 2ab + b^2) = ab + \frac{1}{2}c^2$ olur. 2 ile çarpın ve $2ab$ çıkarın: $a^2 + b^2 = c^2$.
:::

::: hint exr:pyth-odd-legs
Bir tek sayıyı $2k + 1$ olarak yazın ve karesinin 4'e bölümünden kalanı bulun. Aynısını bir çift sayı $2j$ için yapın.
:::

::: solution exr:pyth-odd-legs
$a$ ve $b$ ikisi de tek sayı olsun. Tek sayının karesi $(2k + 1)^2 = 4k^2 + 4k + 1 = 4(k^2 + k) + 1$'dir, yani 4'e bölününce kalan 1'dir. Bu yüzden $c^2 = a^2 + b^2$ sayısının kalanı 2'dir. O zaman $c^2$ çifttir, dolayısıyla $c$ çifttir (@prop:irr-odd-square). $c = 2j$ yazın. O zaman $c^2 = 4j^2$ sayısının kalanı 2 değil, 0'dır. Bu imkânsızdır. Demek ki $a$ ve $b$ ikisi birden tek sayı değildir.
:::

::: hint exr:pyth-bamboo
$x$, kırılma noktasının yüksekliği olsun. Kırık parçanın uzunluğu $10 - x$'tir ve dik kenarları $x$ ile 3 olan bir dik üçgenin hipotenüsüdür.
:::

::: solution exr:pyth-bamboo
Bağıntı gereği $x^2 + 3^2 = (10 - x)^2 = 100 - 20x + x^2$. İki taraftan $x^2$ çıkarın: $9 = 100 - 20x$, yani $20x = 91$ ve $x = 4.55$. Bambu 4.55 chi yükseklikte kırılmıştır. Kontrol edin: $4.55^2 + 9 = 29.7025 = 5.45^2$.
:::
