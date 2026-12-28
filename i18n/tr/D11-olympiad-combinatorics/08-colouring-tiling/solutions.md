---
title: Çözümler
source: content/D11-olympiad-combinatorics/08-colouring-tiling/solutions.md
source_hash: "b062d997"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tile-chessboard
1. $(0, 0)$ hücresi koyu, $(0, 7)$ hücresi açık renklidir, bu yüzden @thm:tile-gomory gereğince ilk tahta döşenebilir. $(2, 6)$ hücresi $(0, 0)$ gibi koyudur. İkinci tahtada 30 koyu ve 32 açık hücre vardır, bu yüzden @prop:tile-balance gereğince döşenemez.
2. Yol $c_0 = (0, 0)$, $c_1 = (1, 0)$ diye gider ve $c_7 = (7, 0)$ hücresine ulaşır, sonra $c_8 = (7, 1)$ ve $c_9 = (6, 1)$ gelir. Çıkarılan hücreler $c_{13} = (2, 1)$ ve $c_{38} = (5, 5)$ olduğundan $i = 13$ ve $j = 38$ olur. Kapalı yolun iki parçasında $38 - 13 - 1 = 24$ ve $64 - 24 - 2 = 38$ hücre vardır, ikisi de çifttir.
3. Renkler yol boyunca dönüşümlü gelir, bu yüzden aynı renkli iki hücre için $j - i$ çifttir. O zaman parçalarda $j - i - 1$ ve $64 - (j - i) - 1$ hücre vardır, ikisi de tek sayıdır ve tek sayıda hücreli bir yol dominolara kesilemez.
:::

::: answer chk:tile-more-colours
1. $6 \times 10$ tahtası: 4'lü çubuklarla döşenemez, çünkü 4 ne 6'yı ne de 10'u böler. Ama 6'lı çubuklarla döşenebilir, çünkü 6, 6'yı böler. $8 \times 9$ tahtası: 4'lü çubuklarla döşenebilir, çünkü 4, 8'i böler. Ama 6'lı çubuklarla döşenemez. $10 \times 15$ tahtası: hiçbiriyle döşenemez.
2. Köşede $0 \le u \le 2$ ve $0 \le v \le 1$ olan $(u, v)$ hücreleri vardır. $r - 1 = 1$ rengi $(1, 0)$ ve $(0, 1)$ hücrelerinde, $t = 3$ rengi ise yalnızca $(2, 1)$ hücresindedir.
3. Hayır. @cor:tile-bricks gereğince 8'in 12'yi ya da 15'i bölmesi gerekirdi, oysa ikisini de bölmez.
:::

::: answer chk:tile-polyominoes
1. Çubuk, kare, L ve S'nin her biri 2 koyu hücre kaplar. T, yerine göre 3 ya da 1 koyu hücre kaplar.
2. Çıkarılan $(3, 0)$ hücresi sağ alt çeyrektedir. Merkezdeki tromino, öteki üç çeyreğin merkeze bakan hücrelerini kaplar: $(1, 1)$, $(1, 2)$ ve $(2, 2)$.
3. $4 \times 6$ tahtasında 24 hücre vardır ve 8, 24'ü bölmez, bu yüzden koşulu sağlamaz. $4 \times 8$ tahtası koşulu sağlar ve döşenebilir: onu iki $4 \times 4$ tahtasına kesin ve @fig:tile-t-tetromino ile gösterilen döşemeyi kullanın. $6 \times 8$ tahtası koşulu sağlar, ama Walkup teoremi gereğince döşenemez, çünkü 4, 6'yı bölmez.
:::

::: answer chk:tile-weights
1. $k = 4$ için $\omega = i$ olur ve $i^6 = -1$'dir. Ağırlık $(-1 - 1)^2 / (i - 1)^2 = 4 / (-2i) = 2i$ olur ve bu 0 değildir. Bu yüzden @fig:tile-strips ile gösterildiği gibi $6 \times 6$ tahtası $1 \times 4$ çubuklarla döşenemez.
2. $G([0, 0.3]) = 0.3$ ve $G([0, 0.8]) = 0.5 - 0.3 = 0.2$ olduğundan $D = 0.3 \cdot 0.2 = 0.06$ olur. $[0.25, 1.25]$ aralığının uzunluğu 1'dir, bu yüzden $G = 0$ ve $D = 0$ olur.
3. Bir dikdörtgeni taşımak kenar uzunluklarını değiştirmez. Taşımadan sonra da her karonun bir kenarının uzunluğu tam sayıdır ve ispatın ikinci paragrafı onun için $D = 0$ verir.
:::

::: answer chk:tile-moves
1. $4 \times 4$ bloğunda $x + y$ toplamı, $0, 1, \dots, 6$ değerlerini sırasıyla $1, 2, 3, 4, 3, 2, 1$ hücrede alır. Böylece $a_0 = 1 + 4 + 1 = 6$, $a_1 = 2 + 3 = 5$ ve $a_2 = 3 + 2 = 5$ olur. Burada $a_0 - a_1$ tek sayı, $a_1 - a_2$ çift sayıdır. $1, 0, 0$ son konumunda pariteler aynıdır, bu yüzden boyama tek taşa inmeyi yasaklamaz. Boyama, son taşın 0 renkli bir hücrede durduğunu gösterir ve $(3, 3)$ bu renktedir.
2. $(0, 0)$ hücresinden $(2, 0)$ hücresine sıçrama $(1, 0)$ taşını kaldırır ve $(2, 0)$, $(0, 1)$, $(1, 1)$ taşlarını bırakır. $(0, 1)$ hücresinden $(2, 1)$ hücresine sıçrama $(1, 1)$ taşını kaldırır ve $(2, 0)$ ile $(2, 1)$ taşlarını bırakır. $(2, 1)$ hücresinden $(2, -1)$ hücresine sıçrama $(2, 0)$ taşını kaldırır ve $(2, -1)$ hücresinde tek bir taş bırakır.
3. Dış satırdaki bir at yine bir iç satıra iner. Ama $2n$ dış ve $3n$ iç hücre vardır, bu yüzden dış hücrelerin ardılları, $3n$ iç hücrenin yalnızca $2n$ tanesidir. Bazı iç hücrelerin ardılları iç hücrelerdir ve dış ile iç hücrelerin dönüşümlü gelmesi gerekmez.
:::

::: answer chk:tile-counting
1. $T(2, 7) = F_8 = 21$. $T(3, 4) = 11$ ve $T(3, 6) = 41$ değerlerinden $T(3, 8) = 4 \cdot 41 - 11 = 153$ bulunur.
2. Boş hücreler 0 ve 2. satırlardır ve komşu değildirler. Bu yüzden her biri yatay bir dominonun sol yarısını taşır ve geriye kalan tek profil $\{0, 2\}$ olur.
3. $m = n = 2$ için tek bir çarpan vardır: $4 \cos^2 \frac{\pi}{3} + 4 \cos^2 \frac{\pi}{3} = 1 + 1 = 2$. Gerçekten de $2 \times 2$ tahtasının iki döşemesi vardır.
:::

## Alıştırmalar

::: solution exr:tile-two-cells
(a) Evet. $(0, 0)$ hücresi koyu, $(3, 4)$ hücresi açıktır, çünkü $3 + 4$ tek sayıdır, bu yüzden @thm:tile-gomory uygulanır. (b) Hayır. İkisi de koyudur, çünkü $3 + 5$ çifttir, bu yüzden 30 koyu ve 32 açık hücre kalır ve @prop:tile-balance döşemeyi yasaklar. (c) Hayır. $7 \times 7$ tahtasında 25 koyu ve 24 açık hücre vardır ve $(0, 1)$ hücresi açıktır. Böylece 25 koyu ve 23 açık hücre kalır.
:::

::: solution exr:tile-odd-tour
(a) Her adım komşu bir hücreye gider ve rengi değiştirir. $N$ hücrenin her birini bir kez ziyaret eden kapalı bir yürüyüşün $N$ adımı vardır ve $N$ renk değişiminden sonra başlangıcının rengine döner. Bu yüzden $N$ çifttir. (b) Bir at hamlesi $x + y$ değerini 1 ya da 3 değiştirir, yani rengi de değiştirir. Aynı argüman, kapalı bir turun çift sayıda hücre içerdiğini gösterir ve $5 \times 5 = 25$ tek sayıdır.
:::

::: solution exr:tile-ten-by-ten
(a) Hayır, @thm:tile-bars gereğince, çünkü 4, 10'u bölmez. (b) Hayır. Bir döşemede $100 / 4 = 25$ karo olurdu; 25 tek sayıdır ve @prop:tile-t-tetromino çift sayı ister. (c) Evet. 10 satırı 2 satırlık 5 şeride kesin ve her şeridi 2 satır ve 4 sütunluk 3 tuğlaya kesin.
:::

::: solution exr:tile-five-tetrominoes
$4 \times 5$ tahtasında 10 koyu ve 10 açık hücre vardır. Çubuk, kare, L ve S'nin her biri 2 koyu hücre kaplar, T ise 3 ya da 1 koyu hücre kaplar. Böylece beş karo $8 + 3 = 11$ ya da $8 + 1 = 9$ koyu hücre kaplar, hiçbir zaman 10 kaplamaz.
:::

::: solution exr:tile-two-by-ten
Değerler $1, 2, 3, 5, 8, 13, 21, 34, 55, 89$ olur. Düşey domino içermeyen bir döşemede her $2j, 2j + 1$ sütun çiftinde iki yatay domino vardır ve böyle tek bir döşeme vardır. Tam iki düşey domino içeren bir döşemede kalan 8 sütun, iki yatay dominoluk 4 bloğa ayrılır. Bu, ikisi düşey domino olan 6 bloktan oluşan bir dizidir, yani $\binom{6}{2} = 15$ tanedir.
:::

::: solution exr:tile-tromino-four
$(1, 2)$ hücresi sol üst çeyrektedir. Merkezdeki tromino, öteki çeyreklerin merkeze bakan hücrelerini kaplar: $(1, 1)$, $(2, 1)$ ve $(2, 2)$. O zaman bir hücresi eksik her çeyrek tek bir tromino olur. Beş tromino şunlardır: $\{(1, 1), (2, 1), (2, 2)\}$, $\{(0, 0), (1, 0), (0, 1)\}$, $\{(2, 0), (3, 0), (3, 1)\}$, $\{(3, 2), (2, 3), (3, 3)\}$ ve $\{(0, 2), (0, 3), (1, 3)\}$.
:::

::: solution exr:tile-three-table
$n = 0, 1, \dots, 10$ için $f(n)$ değerleri $1, 0, 3, 0, 11, 0, 41, 0, 153, 0, 571$ olur. $n = 1, \dots, 10$ için $g(n)$ değerleri $1, 0, 4, 0, 15, 0, 56, 0, 209, 0$ olur. Tam tahtada $3n$ hücre vardır ve $n$ tek sayı olduğunda bu sayı da tek sayıdır, bu yüzden $f(n) = 0$ olur. Bir hücresi eksik tahtada $3n - 1$ hücre vardır ve $n$ çift olduğunda bu sayı tek sayıdır, bu yüzden $g(n) = 0$ olur.
:::

::: solution exr:tile-five-by-five
Tahtada 13 koyu ve 12 açık hücre vardır. Çıkarılan hücre açıksa 13 koyu ve 11 açık hücre kalır ve döşeme yoktur.

Şimdi çıkarılan hücrenin koyu olduğunu varsayın. Hücreleri yol boyunca $c_0, c_1, \dots, c_{24}$ diye numaralayın: 0. satır soldan sağa, 1. satır sağdan sola, böyle devam eder. Ardışık hücreler komşudur, bu yüzden renkler yol boyunca dönüşümlü gelir ve $c_0 = (0, 0)$ koyudur. Yani koyu hücreler $i$ çift olan $c_i$ hücreleridir. $i$ çift olacak biçimde $c_i$ hücresini çıkarın. $c_0, \dots, c_{i-1}$ hücreleri $i$ hücrelik bir yol, $c_{i+1}, \dots, c_{24}$ hücreleri $24 - i$ hücrelik bir yol oluşturur. İki sayı da çifttir, bu yüzden her yol, boyunca ardışık ikişer hücre alınarak dominolara kesilir.
:::

::: solution exr:tile-monomino-build
$(2, 2)$ hücresi çıkarılmış $5 \times 5$ bloğunu merkez etrafında dönen $2 \times 3$ hücrelik dört dikdörtgene kesin: $x \le 2$, $y \le 1$ olan hücreler; $x \ge 3$, $y \le 2$ olan hücreler; $x \ge 2$, $y \ge 3$ olan hücreler ve $x \le 1$, $y \ge 2$ olan hücreler. Bu dört küme ayrıktır ve birlikte bloğun $(2, 2)$ dışındaki 24 hücresinin hepsini içerir. Her dikdörtgen 3'lü iki çubuktur. 5, 6, 7. sütunlar 3 sütun ve 8 satırlık bir tahta oluşturur; bu tahta satırlar boyunca duran 8 çubuktan oluşur. $x \le 4$ ve $y \ge 5$ olan hücreler 5 sütun ve 3 satırlık bir tahta oluşturur; bu tahta sütunlar boyunca duran 5 çubuktan oluşur. Bu, $8 + 8 + 5 = 21$ çubuk verir.

Tahtanın orta doğrulara göre yansımaları $(2, 2)$ hücresini $(5, 2)$, $(2, 5)$ ve $(5, 5)$ hücrelerine götürür ve bir döşemeyi bir döşemeye götürür. Bu yüzden öteki üç yer de işe yarar.
:::

::: solution exr:tile-replace
$x$ ve $y$ ikisi de çiftse hücreye çift hücre diyelim. Bir $2 \times 2$ karesi $x \in \{a, a + 1\}$ ve $y \in \{b, b + 1\}$ olan hücreleri kaplar ve bunlardan tam olarak biri çifttir. $y$ satırındaki bir $1 \times 4$ çubuğu, $y$ tekken hiçbir çift hücre, $y$ çiftken iki çift hücre kaplar. Bir sütundaki çubuk da aynı biçimde davranır. Bu yüzden zeminin bir döşemesi $s$ kare kullanıyorsa, zeminin çift hücre sayısı $N$, $s$ artı bir çift sayıdır ve $s \equiv N \pmod 2$ olur. Bu, zeminin her döşemesi için geçerlidir. Değiştirme $s$ sayısını 1 değiştirir, bu yüzden yeni döşeme $s \pm 1 \equiv N$ verirdi ve bu yanlıştır.
:::

::: solution exr:tile-l-tetromino
Bir döşemede $mn / 4$ karo vardır, bu yüzden 4, $mn$ sayısını böler ve $m$ ya da $n$ çifttir. Sütun sayısı $n$ çift olsun, değilse satırları kullanın. $x$ çiftse $x$ sütununu koyu boyayın. Çubuğu bir sütunda duran bir L-tetromino, bir renkten üç hücre kaplar ve dördüncü hücresi öbür renkli bir sonraki sütundadır. Çubuğu bir satırda duran bir L-tetromino $x$, $x + 1$, $x + 2$ sütunlarını kaplar, yani $x$ renginden iki hücre ve öbür renkten bir hücre kaplar. Dördüncü hücresi $x$ ya da $x + 2$ sütunundadır, yani $x$ rengindedir. Böylece her karo bir renkten üç, öbüründen bir hücre kaplar.

$a$ karo üç koyu hücre, $b$ karo bir koyu hücre kaplasın. Tahtada $3a + b$ koyu ve $a + 3b$ açık hücre vardır. $n$ çift olduğundan bu sayılar eşittir, yani $a = b$ olur. Tahtada $4(a + b) = 8a$ hücre vardır ve 8, $mn$ sayısını böler.
:::

::: solution exr:tile-seven-monomino
(a) $(x + y) \bmod 3$ rengi 17 hücrede 0, 16'şar hücrede 1 ve 2 değerini alır. 16 çubuk her renkten 16 hücre kaplar, bu yüzden tek hücre için $x + y \equiv 0 \pmod 3$ olur. $(x, y) \mapsto (6 - x, y)$ yansıması döşemeyi bir döşemeye götürür, bu yüzden ayrıca $6 - x + y \equiv 0$, yani $x - y \equiv 0 \pmod 3$ olur. O zaman $2x \equiv 0$, dolayısıyla $x \equiv 0$ ve $y \equiv 0 \pmod 3$ olur ve $x, y \in \{0, 3, 6\}$ bulunur.

(b) $(0, 0)$ için: iki çubuk tek hücrenin üstündeki 0. sütunu kaplar ve 1'den 6'ya kadar olan sütunlar 6 sütun ve 7 satırlık bir tahta oluşturur, her satırda iki çubuk vardır. Bu, $2 + 14 = 16$ çubuk verir. $(3, 3)$ için: $4 \times 3$ hücrelik dört dikdörtgen merkez etrafında döner, yani $x \le 3$, $y \le 2$ olan hücreler; $x \ge 4$, $y \le 3$ olan hücreler; $x \ge 3$, $y \ge 4$ olan hücreler ve $x \le 2$, $y \ge 3$ olan hücreler. Bunlar $(3, 3)$ dışındaki bütün hücreleri içerir ve her biri dört çubuktur.
:::

::: solution exr:tile-four-by-n
Program, $n = 0, \dots, 10$ için $T(4, n)$'nin şu değerlerini verir:

$$ 1, 1, 5, 11, 36, 95, 281, 781, 2245, 6336, 18061 . $$

Örneğin $11 + 5 \cdot 5 + 1 - 1 = 36$ ve $6336 + 5 \cdot 2245 + 781 - 281 = 18\,061$. Program ayrıca $T(5, 10) = 185\,921$, $T(6, 6) = 6728$ ve $T(8, 8) = 12\,988\,816$ değerlerini verir. @eq:tile-kasteleyn çarpımı kayan noktayla hesaplanıp yuvarlandığında son iki sayıyı aynı biçimde verir.
:::

::: solution exr:tile-three-closed
$x^2 - 4x + 1$ karakteristik polinomunun kökleri $2 \pm \sqrt3$ olduğundan $t_k = A (2 + \sqrt3)^k + B (2 - \sqrt3)^k$ olur. $t_0 = 1$ değerinden $A + B = 1$, $t_1 = 3$ değerinden $2(A + B) + \sqrt3 (A - B) = 3$ bulunur, yani $A - B = 1/\sqrt3 = \sqrt3/3$. O zaman $A = (3 + \sqrt3)/6$ ve $B = (3 - \sqrt3)/6$ olur. $k = 2$ için $(3 + \sqrt3)(7 + 4\sqrt3) = 33 + 19\sqrt3$ olur ve eşlenik terimle toplam $66/6 = 11$ eder. $0 < 2 - \sqrt3 < 1$ olduğundan ikinci terim 0 ile $(3 - \sqrt3)/6 < 0.22$ arasındadır. Böylece $t_k$, birinci terim artı $\frac12$'den küçük pozitif bir sayıdır ve birinci terime en yakın tam sayıdır.
:::

::: solution exr:tile-kasteleyn-two
$n = 1$ için: $\cos \frac{\pi}{2} = 0$ ve çarpım 1'dir. $n = 2$ için: $4 \cos^2 \frac{\pi}{3} = 1$ ve çarpım 2'dir. $n = 3$ için: $4 \cos^2 \frac{\pi}{4} = 2$ ve $\cos \frac{\pi}{2} = 0$ olur, çarpım $3 \cdot 1 = 3$ eder. $n = 4$ için: $4 \cos^2 \frac{\pi}{5} = \frac{(1 + \sqrt5)^2}{4} = \frac{3 + \sqrt5}{2}$ ve $4 \cos^2 \frac{2\pi}{5} = \frac{3 - \sqrt5}{2}$. Çarpım $\frac{5 + \sqrt5}{2} \cdot \frac{5 - \sqrt5}{2} = \frac{20}{4} = 5$ olur. $1, 2, 3, 5$ değerleri $F_2, \dots, F_5$ sayılarıdır.
:::

::: solution exr:tile-gomory-general
Satırları $0, \dots, m - 1$ ve sütunları $0, \dots, n - 1$ diye numaralayın. $(0, 0)$ hücresinden başlayın ve 0. satır boyunca $(n - 1, 0)$ hücresine yürüyün. Sonra yalnızca 1'den $n - 1$'e kadar olan sütunlarda 1'den $m - 1$'e kadar olan satırlardan geçin: 1. satır sağdan sola, 2. satır soldan sağa, böyle devam eder. $m - 1$ tek sayı olduğundan $m - 1$ numaralı satır sağdan sola gider ve $(1, m - 1)$ hücresinde biter. $(0, m - 1)$ hücresine adım atın, 0. sütunda $(0, 1)$ hücresine inin ve $(0, 0)$ hücresine geri adım atın. Bu kapalı yol her hücreyi bir kez ziyaret eder. $n = 2$ için 1'den $m - 1$'e kadar olan satırların her biri 1. sütunun yalnızca bir hücresidir ve yol yine işe yarar.

Şimdi @thm:tile-gomory ispatını yineleyin. Renkler kapalı yol boyunca dönüşümlü gelir. Bir koyu ve bir açık hücreyi çıkarmak yolu iki yola keser ve çıkarılan iki hücre $c_i$ ve $c_j$ için $j - i$ tek sayıdır. Böylece iki yolda $j - i - 1$ ve $mn - (j - i) - 1$ hücre vardır, $mn$ çift olduğundan ikisi de çifttir. Her yolu boyunca dominolara kesin.
:::

::: solution exr:tile-tromino-five
İki koordinatı da çift olan hücreye çift hücre diyelim. 9 çift hücre vardır. Bir L-tromino bir $2 \times 2$ bloğunun içinde yer alır ve her $2 \times 2$ bloğunda tek bir çift hücre vardır, bu yüzden her tromino en çok bir çift hücre kaplar. Bir hücresi eksik tahtanın döşemesinde 8 tromino vardır ve bunlar en çok 8 çift hücre kaplar. Bu yüzden çıkarılan hücre çifttir.

Tahtanın döndürmeleri ve yansımaları çift hücreleri $(0, 0)$ köşesine, bir kenarın ortası $(2, 0)$ hücresine ya da merkez $(2, 2)$ hücresine götürür. Merkez için, $(2, 2)$ hücresi çıkarılmış tahtayı @exr:tile-monomino-build içindeki gibi merkez etrafında $2 \times 3$ hücrelik dört dikdörtgene kesin ve her dikdörtgeni iki L-trominoya kesin. Köşe için şu sekiz tromino işe yarar: $\{(1, 0), (2, 0), (2, 1)\}$, $\{(3, 0), (4, 0), (4, 1)\}$, $\{(0, 1), (0, 2), (1, 1)\}$, $\{(3, 1), (3, 2), (4, 2)\}$, $\{(1, 2), (1, 3), (2, 2)\}$, $\{(0, 3), (0, 4), (1, 4)\}$, $\{(2, 3), (2, 4), (3, 3)\}$ ve $\{(3, 4), (4, 3), (4, 4)\}$. Bir kenarın ortası için şu sekiz tromino işe yarar: $\{(0, 0), (1, 0), (1, 1)\}$, $\{(3, 0), (4, 0), (4, 1)\}$, $\{(0, 1), (0, 2), (1, 2)\}$, $\{(2, 1), (2, 2), (3, 1)\}$, $\{(3, 2), (4, 2), (4, 3)\}$, $\{(0, 3), (0, 4), (1, 3)\}$, $\{(1, 4), (2, 3), (2, 4)\}$ ve $\{(3, 3), (3, 4), (4, 4)\}$.
:::

::: hint exr:tile-integer-side-complex
$\int_a^b e^{2\pi i x} \, dx = \frac{e^{2\pi i b} - e^{2\pi i a}}{2\pi i}$ integralini hesaplayın. Bu integral ancak ve ancak $e^{2\pi i (b - a)} = 1$ ise, yani $b - a$ bir tam sayıysa 0'dır. $f$ fonksiyonunun $[a, b] \times [c, d]$ üzerindeki integrali, bu integralle aynı integralin $[c, d]$ üzerindeki değerinin çarpımıdır. Böylece her karonun integrali 0 olur, büyük dikdörtgenin integrali toplam olarak 0 olur ve iki çarpanından biri 0'dır.
:::

::: solution exr:tile-bars-box
$k = 1$ için ispatlanacak bir şey yoktur, bu yüzden $k \ge 2$ olsun ve $\omega$, @sec:tile-weights içindeki gibi olsun. $(x, y, z)$ küpüne $\omega^{x + y + z}$ ağırlığını verin. Üç yönden herhangi birindeki bir çubuğun ağırlığı $\omega^{x + y + z}(1 + \omega + \dots + \omega^{k-1}) = 0$ olur, burada $(x, y, z)$ çubuğun ilk küpüdür. Kutunun ağırlığı şudur:
$$ \frac{(\omega^a - 1)(\omega^b - 1)(\omega^c - 1)}{(\omega - 1)^3}, $$
yani üç geometrik toplamın çarpımı. Üç boyutta aynı ispatla geçerli olan @prop:tile-weights gereğince bu ağırlık 0'dır. Bu yüzden $\omega^a$, $\omega^b$, $\omega^c$ sayılarından biri 1'dir ve $k$, $a$, $b$ ya da $c$ sayısını böler.
:::

::: solution exr:tile-l-tetromino-sufficient
Gereklilik @exr:tile-l-tetromino ile gösterildi. Yeterlilik için iki küçük döşemeye ihtiyacımız var. 4 sütun ve 2 satırlık $2 \times 4$ tahtası, $\{(0, 0), (1, 0), (2, 0), (0, 1)\}$ ve $\{(1, 1), (2, 1), (3, 1), (3, 0)\}$ olmak üzere iki karodur. 8 sütun ve 3 satırlık $3 \times 8$ tahtası şu altı karodur: $\{(0, 0), (0, 1), (0, 2), (1, 2)\}$, $\{(1, 0), (2, 0), (3, 0), (1, 1)\}$, $\{(4, 0), (5, 0), (6, 0), (6, 1)\}$, $\{(7, 0), (7, 1), (7, 2), (6, 2)\}$, $\{(2, 2), (3, 2), (4, 2), (2, 1)\}$ ve $\{(3, 1), (4, 1), (5, 1), (5, 2)\}$.

Şimdi 8, $mn$ sayısını bölsün. Bir kenar çift, öbürü 4'e bölünebiliyorsa tahta, gerektiğinde döndürülmüş $2 \times 4$ tahtalarına kesilir. Değilse bir kenar tek sayıdır, diyelim $m$ tek sayıdır ve o zaman 8, $n$ sayısını böler. $m \ge 3$ olduğundan $m = 3 + 2j$ yazın. Tahtayı 3 satırlık bir şeride ve 2 satırlık $j$ şeride kesin. 3 satırlık şeridi $3 \times 8$ tahtalarına, 2 satırlık her şeridi $2 \times 4$ tahtalarına kesin.
:::
