---
title: Çözümler
source: content/D2-combinatorics/06-transfer-matrix/solutions.md
source_hash: "264f8c67"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tfm-rational
1. $n^2 (-1)^n$, periyodu 2 olan bir yarı polinomdur. $\lfloor n/3 \rfloor$ ise periyodu 3 olan bir yarı polinomdur ve $n \equiv i \pmod 3$ olduğunda $(n - i)/3$ değerine eşittir. $2^n$ dizisi bir yarı polinom değildir, çünkü her polinomdan daha hızlı büyür.
2. 5'lik $j$ madenî parayla, $j = 0, 1, 2$ için kalan $12 - 5j$ tutarı sırasıyla $7$, $4$ ve $2$ yolla ödenir. Böylece $c(12) = 13$ olur ve $16^2/20 = 12.8$ sayısı 13'e en yakındır.
3. $p_3(9) = 12$, yani $144/12$ sayısına en yakın tam sayıdır. Bölüntüler $9$, $8 + 1$, $7 + 2$, $6 + 3$, $5 + 4$, $7 + 1 + 1$, $6 + 2 + 1$, $5 + 3 + 1$, $5 + 2 + 2$, $4 + 4 + 1$, $4 + 3 + 2$ ve $3 + 3 + 3$'tür.
:::

::: answer chk:tfm-walks
1. $\det(I - xA) = (1 - 2x)^2 - x^2 = 1 - 4x + 3x^2$ olur, bu yüzden $A^n$ matrisinin her elemanı $a_n = 4a_{n-1} - 3a_{n-2}$ bağıntısını sağlar.
2. @prop:tfm-cramer-entries ile seri $(1 - 2x)/(1 - 4x + 3x^2)$ olur ve katsayıları $1, 2, 5, 14$'tür.
3. $q_1 = -\operatorname{tr} A$ ve $q_2 = -\frac12 \bigl( \operatorname{tr}(A^2) + q_1 \operatorname{tr} A \bigr) = \frac12 \bigl( (\operatorname{tr} A)^2 - \operatorname{tr}(A^2) \bigr)$ olur, bu da $\det A$ değeridir.
:::

::: answer chk:tfm-method
1. Matris, boyutu 3 olan $J - I$ matrisidir; köşegeninde 0, başka yerlerde 1 vardır. Uzunluğu 4 olan $3 \cdot 2^3 = 24$ kelime vardır.
2. @eq:tfm-cycle-colourings ile $3^6 + 3 = 732$ bulunur.
3. Öbek uzunluklarının listeleri $1 + 3$, $3 + 1$ ve $1 + 1 + 1 + 1$'dir. Her listenin iki olası ilk harfi vardır: 0111, 1000, 0001, 1110, 0101 ve 1010.
:::

::: answer chk:tfm-tilings
1. Üç yatay domino $0, 7, 0$ yürüyüşünü verir. Her sütunda 0 ve 1. satırlarda dik bir domino ve 2. satırda yatay bir domino varsa $0, 4, 0$ yürüyüşü elde edilir. Her sütunda 0. satırda yatay bir domino ve onun altında dik bir domino varsa $0, 1, 0$ yürüyüşü elde edilir.
2. $t_8 = 4 \cdot 41 - 11 = 153$ ve $t_{10} = 4 \cdot 153 - 41 = 571$.
3. $k = 2$ olan çarpanlarda $\cos(\pi/2) = 0$ olur, bu yüzden çarpım $(1 + 2)(1 + 0) = 3 = F_4$ eder.
:::

::: answer chk:tfm-automata
1. Yalnızca 3 kaydırması işe yarar, bu yüzden $c(x) = 1 + x^3$ olur ve üreteç fonksiyon $(1 + x^3)/(1 - 2x + x^3 - x^4)$ olur. Bu, 0110 için bulunanla aynıdır.
2. 111 için $8 + 4 + 2 = 14$ atış gerekir. 101 için $c(x) = 1 + x^2$ olur ve $8 + 2 = 10$ atış gerekir.
3. $A = 000$ ve $B = 100$ için $AA = 7$, $AB = 0$, $BB = 4$ ve $BA = 3$ olur. Bu yüzden 100 önce gelir ve bahis oranı $7 : 1$'dir.
:::

::: answer chk:tfm-growth
1. Matris, boyutu 3 olan $J - I$ matrisidir. En büyük özdeğeri 2'dir ve sayı $3 \cdot 2^{n-1}$ olur.
2. Hayır. $(0, \text{tek})$ ve $(1, \text{çift})$ durumlarını bir tarafa, diğer ikisini öbür tarafa koyun. Her ayrıt bir taraftan diğerine gider, bu yüzden her kapalı yürüyüşün uzunluğu çifttir ve tek sayı olan $n$ için $A^n$ matrisinin köşegeni 0'dır.
3. 0101'in büyüme hızı daha büyüktür, bu yüzden büyük $n$ için ondan kaçınan kelime sayısı daha fazladır. $n = 20$ için sayılar 0101 için 374 140 ve 0011 için 266 079'dur.
:::

## Alıştırmalar

::: solution exr:tfm-state-matrices
1. Son harf durum olarak alınırsa 0'dan sonra yalnızca 1 gelebilir, bu yüzden $A$ matrisinin satırları $(0, 1)$ ve $(1, 1)$ olur. Uzunluğu 3 olan kelimeler 010, 011, 101, 110 ve 111'dir, yani toplam beş tanedir.
2. $a$ için satır $(1, 0, 1)$, $b$ ve $c$ için satır $(1, 1, 1)$'dir. Birlerden oluşan vektörden başlayınca $A$ önce $(2, 3, 3)$, sonra $(5, 8, 8)$ verir, yani 21 kelime vardır. 27 kelimenin 3'ü başta, 3'ü sonda $ab$ içerir ve hiçbiri ikisini birden içermez, bu yüzden yine $27 - 6 = 21$ bulunur.
:::

::: solution exr:tfm-pay-twenty
1. 5'lik $j$ madenî parayla kalan $20 - 5j$ tutarı 1'lik ve 2'lik madenî paralarla $\lfloor (20 - 5j)/2 \rfloor + 1$ yolla ödenir; bu sayılar $11, 8, 6, 3, 1$'dir. Toplam 29'dur.
2. $24^2/20 = 28.8$ olur ve ona en yakın tam sayı 29'dur.
:::

::: solution exr:tfm-domino-two-six
1. @prop:tfm-domino-2n ile $F_7 = 13$.
2. Bir döşeme, dik dominolardan ve yatay domino çiftlerinden oluşan bir listedir; genişlikleri 1 ve 2'dir ve toplamları 6'dır. Genişliği 1 olan ikisi varsa genişliği 2 olan da ikisi vardır ve bunlar $\binom{4}{2} = 6$ sırayla dizilir.
3. Yürüyüş $0, 3, 0, 0, 0, 0, 0$ olur.
:::

::: solution exr:tfm-no-three-ones
1. 0 harfi 0 durumuna götürür. 1 harfi ise $j < 2$ için $j$ durumundan $j + 1$ durumuna götürür. Böylece $A$ matrisinin satırları $(1, 1, 0)$, $(1, 0, 1)$ ve $(1, 0, 0)$ olur.
2. $f_j$, $j$ durumundan sonra gelebilecek kelimelerin sayısı olsun. O zaman $f_2 = 1 + x f_0$ ve $j < 2$ için $f_j = 1 + x f_0 + x f_{j+1}$ olur. $f_2$'yi $f_1$'de, $f_1$'i de $f_0$'da yerine koyunca $f_0 (1 - x - x^2 - x^3) = 1 + x + x^2$ elde edilir. Sayılar $1, 2, 4, 7, 13, 24, 44, 81$'dir.
:::

::: solution exr:tfm-cyclic-words
1. Devirli bir kelime, @fig:tfm-state-graph içindeki çizgede uzunluğu $n$ olan, $a_1$ başlangıcı işaretli bir $a_1, a_2, \dots, a_n, a_1$ kapalı yürüyüşüdür ve koşul, $n$ adımının her birinin bir ayrıt olmasıdır.
2. Burada $Q(x) = 1 - x - x^2$ olur ve $-xQ'(x)/Q(x) = (x + 2x^2)/(1 - x - x^2)$ bulunur. Katsayıları $L_1 = 1$ ve $L_2 = 3$ ile $L_n = L_{n-1} + L_{n-2}$ bağıntısını sağlar. $A$ matrisinin özdeğerleri $\varphi$ ve $-1/\varphi$'dir, bu yüzden $\operatorname{tr}(A^n) = \varphi^n + (-1/\varphi)^n$ olur.
:::

::: solution exr:tfm-multiples-of-three
1. Yeni bir $a$ basamağı $v$ sayısını $2v + a$ sayısına çevirir, bu yüzden $\delta(r, a) = 2r + a \bmod 3$ olur. Başlangıç durumu 0'dır ve kabul eden tek durum da 0'dır.
2. Matrisin satırları $(1, 1, 0)$, $(1, 0, 1)$ ve $(0, 1, 1)$'dir. Matris simetriktir, satır toplamları 2'dir, izi 2'dir ve determinantı $-2$'dir, bu yüzden özdeğerleri $2$, $1$ ve $-1$'dir. Dolayısıyla $(A^n)_{00} = 2^n/3 + c + d(-1)^n$ olur ve $n = 0, 1$ için $c = 1/2$ ve $d = 1/6$ bulunur. Bu, çift $n$ için $(2^n + 2)/3$, tek $n$ için $(2^n + 1)/3$ eder.
:::

::: solution exr:tfm-short-patterns
1. $c_{010}(x) = 1 + x^2$ ve $c_{011}(x) = 1$.
2. @eq:tfm-pattern-avoid ile $(1 + x^2)/(1 - 2x + x^2 - x^3)$ bulunur ve katsayıları $1, 2, 4, 7, 12, 21, 37, 65$'tir. Ayrıca $1/(1 - 2x + x^3)$ bulunur ve katsayıları $1, 2, 4, 7, 12, 20, 33, 54$'tür.
3. $1 - 2x + x^3 = (1 - x)(1 - x - x^2)$ olur, bu yüzden katsayılar $F_1 + F_2 + \dots + F_{n+1}$ toplamlarıdır; bunlar da $F_{n+3} - 1$ eder.
:::

::: solution exr:tfm-path-walks
1. $\det(I - xA) = 1 - 2x^2$. $(1, 3)$ elemanı, $I - xA$ matrisinden 3. satır ve 1. sütun silindiğinde kalan determinantın $(-1)^{4}$ katıdır ve bu determinant $x^2$'dir. Böylece seri $x^2/(1 - 2x^2)$ olur.
2. Çift $n \ge 2$ için $2^{n/2 - 1}$ yürüyüş vardır, diğer durumlarda hiç yoktur.
:::

::: solution exr:tfm-kasteleyn-small
1. $3 \times 4$ için çarpım 11, $4 \times 4$ için 36'dır.
2. `Domino` bu iki tahta için 11 ve 36, $6 \times 6$ tahta için ise 6728 verir; bunlar @eq:tfm-kasteleyn ile aynıdır.
:::

::: hint exr:tfm-converse
$1/(1 - y)$ üzerine $y \, d/dy$ işlemini $j$ kez uygulayın. $i$ kalanı için $f(Nm + i)$ değerleri, derecesi en çok $d$ olan, $m$'nin bir polinomudur. Bu yüzden $\deg R_i \le d$ olmak üzere $\sum_m f(Nm + i) x^{Nm + i} = x^i R_i(x^N)/(1 - x^N)^{d+1}$ olur. Bunu $i < N$ üzerinden toplayın.
:::

::: hint exr:tfm-domino-three-formula
$y = x^2$ koyun ve $\alpha = 2 + \sqrt 3$ ve $\beta = 2 - \sqrt 3$ için $(1 - y)/\bigl( (1 - \alpha y)(1 - \beta y) \bigr)$ ifadesini basit kesirlere ayırın. $1/(1 - \alpha y)$ teriminin katsayısı $(\alpha - 1)/(\alpha - \beta) = (3 + \sqrt 3)/6$'dır. İkinci terim her $k$ için $1/2$'den küçüktür.
:::

::: hint exr:tfm-waiting-bounds
Bekleme süresi $c_0 = 1$ olmak üzere $\sum_{c_i = 1} 2^{k - i}$ toplamıdır. Alt sınır için $0 \cdots 01$ gibi kendi üzerine binmeyen bir örüntü gerekir. Üst sınır için $c_1 = 1$ gerekir; böylece örüntünün periyodu 1 olur. Uzunluk 3 için süreler 8, 10 ve 14'tür ve 12 için $c(x) = 1 + x$ gerekirdi.
:::

::: hint exr:tfm-frobenius
Madde 1 için $i \equiv n b^{-1}$ (mod $b$) alın. Madde 3 için $ab - a - b = (b - 1)a - b$ sayısında $j = -1$ olur. $n > ab - a - b$ için, $i \le b - 1$ olmak üzere $n - ia$ değeri $-b$'den büyüktür ve $b$'nin katıdır.
:::

::: hint exr:tfm-penney-replies
Bahis oranları 000 ve 111'e karşı $7 : 1$, 001 ve 110'a karşı $3 : 1$, diğer dördüne karşı $2 : 1$'dir. Her örüntü kendi yanıtı tarafından yenilir, bu yüzden hiçbir örüntü diğerlerinin hepsini yenemez.
:::

::: hint exr:tfm-overlaps
Madde 1 doğrudur, çünkü @eq:tfm-pattern-avoid yalnızca $c_w$'ye bağlıdır. Madde 2 için, $Q(x)$ paydasında $Q(1/2) = 2^{-k}$ ve $Q'(1/2) \approx -2c_w(1/2)$ olur. Bu yüzden $1/2$ yakınındaki kökü, $c_w(1/2)$ büyüdükçe $1/2$'ye daha çok yaklaşır. Guibas ve Odlyzko bu kökün en küçük kök olduğunu gösterir ve hatayı denetler.
:::

::: hint exr:tfm-kasteleyn-entropy
Toplamın $n^2$ terimi, $[0, \pi/2]^2$ karesinde adımı yaklaşık $\pi/(2n)$ olan bir ızgaranın $(j\pi/(2n + 1), k\pi/(2n + 1))$ noktalarındadır. Madde 2 için, $T_4 = 12\,988\,816$ olduğundan $T_4^{1/64} \approx 1.292$ bulunur; bu değer $e^{G/\pi} \approx 1.3385$ değerinin altındadır, çünkü kenara yakın karelerin seçenekleri daha azdır.
:::

::: hint exr:tfm-cospectral
Özdeğerler üzerinden $\operatorname{tr}(A^n) = \sum \lambda^n$ eşitliğini kullanın. İki karakteristik polinom da $\lambda^3 (\lambda^2 - 4)$'tür. Uzunluğu 2 olan yürüyüşlerin sayısı $\sum_v \deg(v)^2$'dir: yıldız için 20, diğer çizge için 16.
:::
