---
title: Çözümler
source: content/S12-geometry-and-transformations/08-root-two/solutions.md
source_hash: "daf40cc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:irr-diagonal
1. $5\sqrt{2}$ cm, yaklaşık $7.1$ cm.
2. $\sqrt{8}$. Bu, @fig:irr-meno (c) içindeki eğik karenin kenarıdır ve kenarı 2 olan bir karenin köşegenidir. Böylece $\sqrt{8} = 2\sqrt{2} \approx 2.83$.
3. $1.414^2 = 1.999396 < 2 < 2.002225 = 1.415^2$, bu yüzden $1.414 < \sqrt{2} < 1.415$.
:::

::: answer chk:irr-search
1. $p = 4$, çünkü $\frac{4}{3} \approx 1.33$ sayısı $\frac{5}{3} \approx 1.67$ sayısından daha yakındır. O zaman $p^2 - 2q^2 = 16 - 18 = -2$.
2. $\left(\frac{7}{5}\right)^2 = \frac{49}{25} = 1.96$, yani 2'den küçüktür.
3. Öğrenci 1000'den büyük paydaları denemedi. Bunlardan biri işe yarayabilir. Bir arama bütün doğal sayıları deneyemez.
:::

::: answer chk:irr-proof
1. Tek, çünkü 15 tek sayıdır. Bu, @prop:irr-odd-square önermesidir.
2. Her kesrin, değeri aynı olan bir en sade biçimi vardır: pay ile paydayı en büyük ortak bölenlerine bölün. Bu yüzden $\sqrt{2}$ bir kesirse, en sade biçimde de bir kesirdir.
3. $2q - p = 7$ ve $p - q = 5$. O zaman $(2q - p)^2 = 49$ ve $2(p - q)^2 = 50$. Bunlar eşit değildir, çünkü $17^2 = 289$ sayısı $2 \cdot 12^2 = 288$ sayısına eşit değildir. Resim, eşit alanları yalnızca tam bir çözüm için verir.
:::

::: answer chk:irr-other-roots
1. $\sqrt{49} = 7$ ve $\sqrt{121} = 11$ rasyoneldir. $\sqrt{50}$ ve $\sqrt{200}$ irrasyoneldir, çünkü $50 = 2 \cdot 5^2$ ve $200 = 2^3 \cdot 5^2$ sayılarında 2'nin üssü tek sayıdır.
2. İrrasyoneldir. $\sqrt{3}$ sayısı @thm:irr-whole-root ile irrasyoneldir ve 5 rasyoneldir, bu yüzden $5 + \sqrt{3}$ sayısı @prop:irr-sum ile irrasyoneldir.
3. $\sqrt{3}$ ve $\sqrt{3}$. Başka bir çift $\sqrt{6}$ ve $\frac{\sqrt{6}}{2}$ çiftidir, çünkü $\sqrt{6} \cdot \sqrt{6} = 6$.
:::

::: answer chk:irr-real-line
1. 0 ile 1 arasındaki doğru parçası üzerine kenarı 1 olan bir kare çizin. Pergelin iğnesini 0'a koyun ve karşı köşeye kadar açın. Sağa doğru aşağı çevirerek $\sqrt{2}$'yi, sola doğru aşağı çevirerek $-\sqrt{2}$'yi işaretleyin.
2. Ortalama: $\frac{1}{2}\left(\frac{41}{29} + \frac{3}{2}\right) = \frac{1}{2} \cdot \frac{82 + 87}{58} = \frac{169}{116}$.
3. Rasyonel olanlar: $0.75 = \frac{3}{4}$, $\sqrt{16} = 4$ ve $0.\overline{12} = \frac{4}{33}$. İrrasyonel olanlar: 17 tam kare olmadığı için $\sqrt{17}$ ve @prop:irr-sum ile $2\pi$.
:::

::: solution exr:irr-diagonals
1. $3\sqrt{2} \approx 4.24$ cm.
2. $10\sqrt{2} \approx 14.14$ m.
3. $0.5\sqrt{2} \approx 0.71$ m.
:::

::: solution exr:irr-even-odd
1. Tek. 2. Çift. 3. Tek. 4. Evet: $n^2$ çifttir, bu yüzden $n$ de @prop:irr-odd-square ile çifttir. Aslında $n = 12$.
:::

::: solution exr:irr-sort
1. Rasyonel: $\sqrt{25} = 5$.
2. İrrasyonel: 26 tam kare değildir.
3. Rasyonel: $\sqrt{0.36} = 0.6$.
4. Rasyonel: bir kesirdir.
5. İrrasyonel: $8 = 2^3$ sayısında üs tek sayıdır.
6. İrrasyonel: $\sqrt{5}$ irrasyoneldir, bu yüzden $2 + \sqrt{5}$ sayısı @prop:irr-sum ile irrasyoneldir.
:::

::: solution exr:irr-closest
$q = 4$ için: $p = 6$ ve $36 - 32 = 4$. $q = 6$ için: $p = 8$ ve $64 - 72 = -8$. $q = 8$ için: $p = 11$ ve $121 - 128 = -7$. Hiçbiri 0 değildir.
:::

::: solution exr:irr-squeeze-three
$1.7^2 = 2.89$ ve $1.8^2 = 3.24$, bu yüzden $1.7 < \sqrt{3} < 1.8$. Sonra $1.73^2 = 2.9929$ ve $1.74^2 = 3.0276$, bu yüzden $1.73 < \sqrt{3} < 1.74$.
:::

::: solution exr:irr-on-line
$\sqrt{2}$ ve $-\sqrt{2}$ sayılarını @alg:irr-compass ve @chk:irr-real-line içindeki gibi işaretleyin. $1 + \sqrt{2}$ için pergelin iğnesini 1'e koyun ve 1 ile 2 arasındaki doğru parçası üzerindeki kenarı 1 olan karenin karşı köşesine kadar açın. Sağa doğru aşağı çevirin.
:::

::: solution exr:irr-root-three
Her doğal sayı $3k$, $3k + 1$ ya da $3k + 2$ biçimindedir. Kareleri $(3k + 1)^2 = 3(3k^2 + 2k) + 1$ ve $(3k + 2)^2 = 3(3k^2 + 4k + 1) + 1$ olur. İkisi de 3'ün katı değildir. Bu yüzden $p^2$ sayısı 3'ün katıysa $p$ de 3'ün katıdır. Şimdi $\frac{p}{q}$ en sade biçimde olsun ve $p^2 = 3q^2$ olsun. O zaman $p^2$ sayısı 3'ün katıdır, bu yüzden $p = 3m$. Sonra $9m^2 = 3q^2$, yani $q^2 = 3m^2$ ve $q$ da 3'ün katıdır. Bu, en sade biçimle çelişir.
:::

::: solution exr:irr-factors
$12 = 2^2 \cdot 3$, $48 = 2^4 \cdot 3$, $50 = 2 \cdot 5^2$ ve $1000 = 2^3 \cdot 5^3$ sayılarında tek sayı olan üsler vardır, bu yüzden karekökleri irrasyoneldir. $225 = 3^2 \cdot 5^2$ ve $1764 = 2^2 \cdot 3^2 \cdot 7^2$ sayılarında yalnızca çift üsler vardır, bu yüzden $\sqrt{225} = 15$ ve $\sqrt{1764} = 2 \cdot 3 \cdot 7 = 42$ rasyoneldir.
:::

::: solution exr:irr-half
$\sqrt{\frac{9}{4}} = \frac{3}{2}$ rasyoneldir. $\frac{\sqrt{2}}{2}$ sayısı 0 ya da pozitiftir ve $\left(\frac{\sqrt{2}}{2}\right)^2 = \frac{2}{4} = \frac{1}{2}$. Böylece $\sqrt{\frac{1}{2}} = \frac{\sqrt{2}}{2} = \frac{1}{2} \cdot \sqrt{2}$. $r = \frac{1}{2}$ ile @prop:irr-sum uygulanınca bu sayı irrasyoneldir.
:::

::: solution exr:irr-meno-three
Kenarı 6 olan bir karenin içine kenarı 3 olan dört kare çizin ve dört köşegen üzerine eğik kareyi çizin. Eğik kare, alanı 9 olan dört yarım kare içerir, bu yüzden alanı 18'dir. Kenarı $\sqrt{18} = 3\sqrt{2} \approx 4.24$ olur.
:::

::: solution exr:irr-next
Kesirler şunlardır: $\frac{3}{2}$, $\frac{7}{5}$, $\frac{17}{12}$, $\frac{41}{29}$ ve $\frac{99}{70}$. $p^2 - 2q^2$ sayıları $\frac{1}{1}$ için $-1$, sonra $1, -1, 1, -1, 1$ olur. İşaret her adımda değişir ve mutlak değer 1 kalır. Bu yüzden kesirler sırayla $\sqrt{2}$'nin sağında ve solundadır.
:::

::: solution exr:irr-four
$4m^2 = 4q^2$ eşitliğinden $m^2 = q^2$ bulunur, yani $m = q$ ve $p = 2q$. $q$'nün çift olduğunu söyleyen hiçbir şey yoktur, bu yüzden bir çelişki çıkmaz. En sade biçimde $q = 1$ ve $p = 2$ olur. İspat burada durmak zorundadır, çünkü $\sqrt{4} = \frac{2}{1}$ bir kesirdir ve doğru bir ispat yanlış bir cümleyi ispatlayamaz.
:::

::: solution exr:irr-paper-a0
Kısa kenar $s$ metre olsun. Uzun kenar $\sqrt{2}\,s$ olur, bu yüzden alan $\sqrt{2}\,s^2 = 1$ eder. O zaman $s^2 = \frac{1}{\sqrt{2}} \approx 0.7071$ ve $s \approx 0.8409$ m, yani yaklaşık 841 mm. Uzun kenar $\sqrt{2}\,s \approx 1.1892$ m, yani yaklaşık 1189 mm. Her katlama uzun kenarı iki eş parçaya böler: A1 yaklaşık 594 mm × 841 mm, A2 yaklaşık $420 \times 594$, A3 yaklaşık $297 \times 420$ ve A4 yaklaşık $210 \times 297$ olur.
:::

::: hint exr:irr-pell
İki karenin ikisini de açın ve terimleri toplayın.
:::

::: solution exr:irr-pell
$(p + 2q)^2 - 2(p + q)^2 = p^2 + 4pq + 4q^2 - 2p^2 - 4pq - 2q^2 = -(p^2 - 2q^2)$. Böylece $1$ sayısı $-1$ olur, $-1$ sayısı $1$ olur. Yeni payda $p + q$, $q$'den büyüktür. $p^2 - 2q^2 = \pm 1$ ise $\left(\frac{p}{q}\right)^2 - 2 = \pm\frac{1}{q^2}$ olur. Yani kesrin karesi 2'den $\frac{1}{q^2}$ kadar farklıdır ve bu fark her adımda küçülür.
:::

::: hint exr:irr-cube-root
@thm:irr-root-two ispatını $p^3 = 2q^3$ ile izleyin. Tek sayının küpü tek sayıdır.
:::

::: solution exr:irr-cube-root
$\frac{p}{q}$ en sade biçimde olsun ve $\left(\frac{p}{q}\right)^3 = 2$ olsun. O zaman $p^3 = 2q^3$, bu yüzden $p^3$ çifttir. Tek sayının küpü üç tek sayının çarpımıdır, bu yüzden tek sayıdır. Demek ki $p$ çifttir, $p = 2m$. Sonra $8m^3 = 2q^3$, yani $q^3 = 4m^3$ çifttir ve $q$ da çifttir. Bu, en sade biçimle çelişir.
:::

::: hint exr:irr-two-roots
$\sqrt{2} + \sqrt{3} = s$ sayısının rasyonel olduğunu varsayın ve $s^2$ değerini hesaplayın.
:::

::: solution exr:irr-two-roots
$\sqrt{2} + \sqrt{3} = s$ sayısının rasyonel olduğunu varsayın. O zaman @thm:sqr-product ile $s^2 = 2 + 2\sqrt{2}\sqrt{3} + 3 = 5 + 2\sqrt{6}$. Bu yüzden $\sqrt{6} = \frac{s^2 - 5}{2}$ rasyoneldir. Ama 6 tam kare değildir, bu yüzden $\sqrt{6}$ sayısı @thm:irr-whole-root ile irrasyoneldir. Bu bir çelişkidir.
:::

::: hint exr:irr-between
Önce $0 < \frac{\sqrt{2}}{2} < 1$ olduğunu gösterin. Sonra @prop:irr-sum önermesini iki kez kullanın.
:::

::: solution exr:irr-between
$1 < 2 < 4$ olduğu için $1 < \sqrt{2} < 2$ olur, bu yüzden $0 < \frac{\sqrt{2}}{2} < 1$. Sonra $0 < (b - a) \cdot \frac{\sqrt{2}}{2} < b - a$ olur, yani sayı $a$ ile $b$ arasındadır. $\frac{b - a}{2}$ sayısı rasyoneldir ve 0 değildir, bu yüzden $\frac{b - a}{2} \cdot \sqrt{2}$ sayısı @prop:irr-sum ile irrasyoneldir. Sonra $a$ ile bu sayının toplamı, yine @prop:irr-sum ile irrasyoneldir.
:::
