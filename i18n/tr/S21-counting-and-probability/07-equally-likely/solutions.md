---
title: Çözümler
source: content/S21-counting-and-probability/07-equally-likely/solutions.md
source_hash: "68f7fb58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:eql-space
1. $\Omega = \{\mathrm{TTT}, \mathrm{TTY}, \mathrm{TYT}, \mathrm{TYY}, \mathrm{YTT}, \mathrm{YTY}, \mathrm{YYT}, \mathrm{YYY}\}$, $2^3 = 8$ çıktı vardır.
2. $\{\mathrm{TTY}, \mathrm{TYT}, \mathrm{YTT}\}$, olasılığı $\frac{3}{8}$ olur.
3. $A \cap B = \{(1, 6)\}$. Ayrıca $|A| = 6$ ve $|B| = 6$ olduğundan $|A \cup B| = 6 + 6 - 1 = 11$ olur.
4. “Kırmızı zar bir sayı, mavi zar başka bir sayı gösteriyor.” Olasılığı $\frac{30}{36} = \frac{5}{6}$ olur.
:::

::: answer chk:eql-rules
1. 26 kırmızı kart ve 2 siyah as: $\frac{28}{52} = \frac{7}{13}$.
2. Evet, hiçbir sinek kırmızı değildir. Olasılık $\frac{26 + 13}{52} = \frac{3}{4}$'tür.
3. $P(A \cap B) = 0.6 + 0.5 - 0.8 = 0.3$.
4. $1 - P(\mathrm{YYY}) = 1 - \frac{1}{8} = \frac{7}{8}$.
:::

::: answer chk:eql-counting
1. $\frac{\binom{13}{5}}{\binom{52}{5}} = \frac{1287}{2\,598\,960} \approx 0.0005$.
2. Eş olasılıklı $29 \cdot 28 \cdot 27 = 21\,924$ dizilim vardır ve bunlardan biri KAR dizilimidir. Olasılık $\frac{1}{21\,924}$ olur.
3. $\frac{\binom{5}{2}}{\binom{8}{2}} = \frac{10}{28} = \frac{5}{14}$.
4. $\frac{365 \cdot 364 \cdot 363 \cdot 362}{365^4} \approx 0.984$.
:::

::: answer chk:eql-model
1. 4 çıktı içinden $\{\mathrm{TY}, \mathrm{YT}\}$: $\frac{1}{2}$.
2. Toplamı 4 olan 3 çift vardır, bu yüzden $\frac{3}{36} = \frac{1}{12}$. Toplamı 10, 11 ve 12 olan $3 + 2 + 1 = 6$ çift vardır, bu yüzden $\frac{6}{36} = \frac{1}{6}$.
3. $0.5 + 0.2 = 0.7$.
4. Simetri gereği onuncu kart da birinci kart gibidir: $\frac{13}{52} = \frac{1}{4}$.
:::

## Alıştırmalar

::: solution exr:eql-coin-die
$\Omega = \{(\mathrm{T}, 1), \dots, (\mathrm{T}, 6), (\mathrm{Y}, 1), \dots, (\mathrm{Y}, 6)\}$, $2 \cdot 6 = 12$ çıktı vardır. Olay $\{(\mathrm{T}, 2), (\mathrm{T}, 4), (\mathrm{T}, 6)\}$ kümesidir ve olasılığı $\frac{3}{12} = \frac{1}{4}$ olur.
:::

::: solution exr:eql-banana
$P(\mathrm{A}) = \frac{3}{6} = \frac{1}{2}$, $P(\mathrm{N}) = \frac{2}{6} = \frac{1}{3}$ ve $P(\mathrm{B}) = \frac{1}{6}$. Üç farklı harf eş olasılıklı değildir, bu yüzden cevap $\frac{1}{3}$ değildir. Eş olasılıklı çıktılar altı karttır.
:::

::: solution exr:eql-card-rules
(a) Ayrık olaylar: $\frac{4 + 4}{52} = \frac{2}{13}$. (b) 26 kırmızı kart ve 12 resimli kart vardır, bunların 6'sı kırmızıdır: $\frac{26 + 12 - 6}{52} = \frac{32}{52} = \frac{8}{13}$. (c) $1 - \frac{13}{52} = \frac{3}{4}$. (d) Kupa veya as gelmesinin olasılığı $\frac{13 + 4 - 1}{52} = \frac{16}{52}$ olur, bu yüzden cevap $\frac{36}{52} = \frac{9}{13}$ olur.
:::

::: solution exr:eql-two-dice
(a) Toplamı 2, 3 ve 4 olan $1 + 2 + 3 = 6$ çift vardır: $\frac{6}{36} = \frac{1}{6}$. (b) Hiç altı gelmeyen $5 \cdot 5 = 25$ çift vardır, bu yüzden $1 - \frac{25}{36} = \frac{11}{36}$. (c) Çarpım yalnızca iki sayı da tek olduğunda tektir ve bu $3 \cdot 3 = 9$ çiftte olur. Cevap $1 - \frac{9}{36} = \frac{3}{4}$'tür.
:::

::: solution exr:eql-numbers
(a) $0.45 + 0.3 - 0.1 = 0.65$. (b) $1 - 0.65 = 0.35$. (c) $P(A) - P(A \cap B) = 0.45 - 0.1 = 0.35$; bu, $A \cap B \subseteq A$ olayları için @prop:eql-subset ile bulunur.
:::

::: solution exr:eql-red-hand
(a) $\frac{\binom{26}{5}}{\binom{52}{5}} = \frac{65\,780}{2\,598\,960} \approx 0.025$. (b) Beşinci kart diğer 48 karttan biridir, bu yüzden $\frac{48}{2\,598\,960} \approx 0.000\,018$.
:::

::: solution exr:eql-teachers
Yalnızca öğrenciler: $\frac{\binom{7}{3}}{\binom{12}{3}} = \frac{35}{220} = \frac{7}{44} \approx 0.16$. En az bir öğretmen: $1 - \frac{7}{44} = \frac{37}{44}$.
:::

::: solution exr:eql-full-house
Üç kartın değerini 13 yolla, üç kartı $\binom{4}{3} = 4$ yolla seçin. Sonra çiftin değerini diğer 12 değer arasından, iki kartını da $\binom{4}{2} = 6$ yolla seçin. Böylece $13 \cdot 4 \cdot 12 \cdot 6 = 3744$ full vardır ve olasılık $\frac{3744}{2\,598\,960} \approx 0.0014$'tür.
:::

::: solution exr:eql-two-pairs
İki çiftin değerlerini bir küme olarak $\binom{13}{2} = 78$ yolla, her çiftin iki kartını $\binom{4}{2}^2 = 36$ yolla, beşinci kartı da diğer değerlerin 44 kartı arasından seçin. Bu, $78 \cdot 36 \cdot 44 = 123\,552$ el verir ve olasılık $\frac{123\,552}{2\,598\,960} \approx 0.048$'dir. Soruda verilen sayım bir birinci çift ve bir ikinci çift seçer. İki papaz ve iki beşli olan eli bir kez papazlar önce, bir kez beşliler önce gelecek biçimde sayar, bu yüzden doğru sayının iki katını verir.
:::

::: solution exr:eql-letter
Harfleri hepsi farklı olacak biçimde adlandırın: $6! = 720$ sıralama vardır. $\mathrm{A}_1$ ile $\mathrm{A}_2$'yi bir blokta birleştirin. Blok ve diğer 4 harfin $5!$ sıralaması vardır, bloğun kendi içinde 2 sıralaması vardır, bu yüzden A'ların yan yana olduğu 240 sıralama vardır. Olasılık $\frac{240}{720} = \frac{1}{3}$ olur. Aynı cevap, iki A için 15 yer çiftinden 5'inin yan yana olmasından da çıkar.
:::

::: solution exr:eql-round-table
Önce Ayşe'yi oturtun. Eren diğer 7 sandalyeden birini tutar, her biri eş olasılıklıdır ve bunlardan 2'si Ayşe'nin yanındadır. Olasılık $\frac{2}{7} \approx 0.29$'dur. @ex:eql-seats içindeki 6 koltuklu sırada bu $\frac{1}{3}$ idi. 8 koltuklu bir sırada $\frac{7}{28} = \frac{1}{4}$ olur ve $\frac{2}{7}$'den küçüktür, çünkü yuvarlak bir masada her sandalyenin iki komşusu vardır, ama bir sırada iki uçtaki koltukların yalnızca bir komşusu vardır.
:::

::: solution exr:eql-months
Beş ayın hepsinin farklı olma olasılığı $\frac{12 \cdot 11 \cdot 10 \cdot 9 \cdot 8}{12^5} = \frac{95\,040}{248\,832} \approx 0.382$'dir. Bu yüzden en az ikisinin aynı ayı söylemesinin olasılığı yaklaşık 0.618'dir.
:::

::: solution exr:eql-divisible
$A$, $B$ ve $C$, 2, 3 ve 5'in katları olsun. O zaman $|A| = 50$, $|B| = 33$, $|C| = 20$, $|A \cap B| = 16$, $|A \cap C| = 10$, $|B \cap C| = 6$ ve $|A \cap B \cap C| = 3$ olur. Üç küme için içerme-dışlama ilkesine göre birleşimde $50 + 33 + 20 - 16 - 10 - 6 + 3 = 74$ sayı vardır. Olasılık 0.74'tür.
:::

::: solution exr:eql-lower-bound
@thm:eql-union teoremine göre $P(A \cap B) = P(A) + P(B) - P(A \cup B)$ ve $P(A \cup B) \le 1$ olur. Bu yüzden $P(A \cap B) \ge P(A) + P(B) - 1$ olur. Anket için en az $0.7 + 0.6 - 1 = 0.3$ olur, yani öğrencilerin en az $\%30$'u ikisini de sever. Bu mümkündür: bütün öğrenciler müziği veya sporu seviyorsa tam $\%30$'u ikisini de sever.
:::

::: hint exr:eql-socks
Tümleyeni sayın: dört farklı renkten dört çorap. Önce dört rengi, sonra her renkten bir çorabı seçin.
:::

::: solution exr:eql-socks
4 çorabın $\binom{12}{4} = 495$ kümesi vardır. Hiç çift olmaması için 6 renkten 4'ünü $\binom{6}{4} = 15$ yolla, her rengin 2 çorabından birini $2^4 = 16$ yolla seçin: 240 küme. Bu yüzden en az bir çift olmasının olasılığı $1 - \frac{240}{495} = \frac{255}{495} = \frac{17}{33} \approx 0.52$'dir.
:::

::: hint exr:eql-your-birthday
Diğer $n$ kişiyle, hiç kimsenin sizin doğum gününüzde olmamasının olasılığı $\left(\frac{364}{365}\right)^n$ olur. Hesap makinesiyle $n$ değerlerini deneyin.
:::

::: solution exr:eql-your-birthday
$1 - \left(\frac{364}{365}\right)^n > \frac{1}{2}$ olmalıdır, yani $\left(\frac{364}{365}\right)^n < \frac{1}{2}$. Hesap makinesi $\left(\frac{364}{365}\right)^{252} \approx 0.5009$ ve $\left(\frac{364}{365}\right)^{253} \approx 0.4995$ verir, bu yüzden başka $n = 253$ kişi gerekir. Doğum günü probleminde herhangi iki kişi aynı doğum gününü paylaşabilir ve 23 kişi 253 çift eder. Burada yalnızca sizi içeren çiftler sayılır ve bunlardan 253 tane gerekir. Her iki durumda da bir eşleşme için yaklaşık 253 şansa ihtiyacımız var.
:::

::: hint exr:eql-ranks
5 farklı değeri bir küme olarak seçin, sonra her değerin 4 kartından birini seçin.
:::

::: solution exr:eql-ranks
5 değerin $\binom{13}{5} = 1287$ kümesi vardır ve her değerden bir kart seçmenin $4^5 = 1024$ yolu vardır. Böylece $1287 \cdot 1024 = 1\,317\,888$ elde 5 farklı değer bulunur. Bu, $2\,598\,960$'ın yarısından fazladır, çünkü $2 \cdot 1\,317\,888 = 2\,635\,776 > 2\,598\,960$. Olasılık yaklaşık 0.507'dir.
:::

::: hint exr:eql-more-heads
Ayşe'nin Bob'dan bir madenî parası fazladır. “Ayşe'nin tura sayısı Bob'unkinden fazla” ve “Ayşe'nin yazı sayısı Bob'unkinden fazla” olaylarından tam birinin gerçekleştiğini gösterin. Sonra bütün madenî paralarda yazı ile turayı değiştirin.
:::

::: solution exr:eql-more-heads
Ayşe'nin $a$, Bob'un $b$ turası olsun. O zaman Ayşe'nin $n + 1 - a$, Bob'un $n - b$ yazısı vardır. Ayşe'nin yazısı ancak ve ancak $n + 1 - a > n - b$ olduğunda, yani $a \le b$ olduğunda daha fazladır. Bu yüzden “daha çok tura” ($a > b$) ve “daha çok yazı” ($a \le b$) birbirinin tümleyenidir: tam biri gerçekleşir. Şimdi $2n + 1$ madenî paranın hepsinde her turayı yazıyla, her yazıyı turayla değiştirin. Bu, çıktıları birebir eşleştirir ve madenî paralar hilesiz olduğundan eşleşen çıktıların olasılıkları aynıdır. Ayşe'nin daha çok tura attığı her çıktıyı daha çok yazı attığı bir çıktıya götürür ve tersini de yapar. Bu yüzden iki olayın olasılığı aynıdır ve olaylar tümleyen olduğundan her birinin olasılığı $\frac{1}{2}$ olur.
:::
