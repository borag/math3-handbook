---
title: Çözümler
source: content/S13-data-and-chance/07-how-likely/solutions.md
source_hash: "5342d76c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:prb-outcomes
1. M, A, T, H ve S. Beş kart eşittir, bu yüzden beş çıktı eş olasılıklıdır.
2. Hayır. 2 toplamı 36 yolun 1'inde, 7 toplamı ise 6'sında olur.
3. Onu 4 eşit parçaya bölün. O zaman bunların 3'ü beyazdır.
4. 6, hem “büyük” içinde hem de “altı” içinde var, bu yüzden iki kez sayılıyor. Liste 1, 2, 3, 4, 5 ve 6 olmalı ve her sayı bir kez yer almalı.
:::

::: answer chk:prb-ratio
1. 5 ve 6 çıktıları 4'ten büyüktür, bu yüzden olasılık $\tfrac{2}{6} = \tfrac{1}{3}$, yani $\%33\tfrac{1}{3}$'dir.
2. Torbada 10 sayma pulu var. $P(\text{beyaz}) = \tfrac{5}{10} = \tfrac{1}{2}$ ve $P(\text{siyah}) = \tfrac{1}{10}$.
3. $P(\text{mavi}) = \tfrac{4}{8} = 0.5$.
4. Leo kızları erkeklere böldü, bu da parçanın parçaya oranıdır. Sınıfta $12 + 18 = 30$ öğrenci var, bu yüzden $P(\text{kız}) = \tfrac{12}{30} = \tfrac{2}{5}$.
:::

::: answer chk:prb-scale
1. $P(\text{mavi}) = \tfrac{5}{5} = 1$, bu yüzden mavi kesindir. $P(\text{kırmızı}) = \tfrac{0}{5} = 0$, bu yüzden kırmızı imkânsızdır.
2. “6 gelmesi” için $\tfrac{1}{6}$, “1 veya 2 gelmesi” için $\tfrac{2}{6}$, “1'den büyük bir sayı gelmesi” için $\tfrac{5}{6}$ bulunur.
3. @thm:prb-zero-one uyarınca bir olasılık hiçbir zaman 0'dan küçük olmaz. Bir hata yapmış, bu yüzden yeniden saymalı.
4. $\tfrac{2}{5} = \tfrac{14}{35}$ ve $\tfrac{3}{7} = \tfrac{15}{35}$. Kırmızı, 2. çarkta daha olasıdır.
:::

::: answer chk:prb-not
1. $P(\text{siyah değil}) = 1 - \tfrac{2}{7} = \tfrac{5}{7}$.
2. (2, 6), (3, 5), (4, 4), (5, 3) ve (6, 2) ikilileri 8 toplamını verir. Bu yüzden $P(\text{toplam } 8) = \tfrac{5}{36}$ ve $P(\text{toplam 8 değil}) = \tfrac{31}{36}$.
3. Birincisi için evet: “1” ve “2” olaylarının ortak çıktısı yoktur ve $\tfrac{1}{6} + \tfrac{1}{6} = \tfrac{2}{6}$. İkincisi için hayır: iki olay da 1'i içerir. “Tek veya 3'ten küçük” olayı 1, 2, 3 ve 5'i içerir, bu yüzden olasılığı $\tfrac{4}{6}$'tür, ama $\tfrac{3}{6} + \tfrac{2}{6} = \tfrac{5}{6}$.
4. (1, 1), (2, 2), ..., (6, 6) altı ikilisi aynı sayıyı gösterir, bu yüzden olasılık $\tfrac{6}{36} = \tfrac{1}{6}$'dir.
:::

::: solution exr:prb-list
1. 1, 2, 3, 4 ve 5 çıktıları eş olasılıklıdır, çünkü parçalar eşittir.
2. Altı kart eş olasılıklı çıktılardır. Harfler eş olasılıklı değildir: C iki kartta bulunur, bu yüzden H'nin iki katı kadar olasıdır.
3. Çıktılar beyaz, siyah, gri, kırmızı ve mavi gibi renklerdir. Eş olasılıklı değildir: bazı araba renkleri diğerlerinden çok daha yaygındır.
:::

::: solution exr:prb-die
$P(\text{3}) = \tfrac{1}{6}$, $P(\text{tek sayı}) = \tfrac{3}{6} = \tfrac{1}{2}$, $P(\text{2'den büyük sayı}) = \tfrac{4}{6} = \tfrac{2}{3}$ ve $P(\text{9}) = 0$.
:::

::: solution exr:prb-bag
Torbada 10 sayma pulu var. $P(\text{kırmızı}) = \tfrac{5}{10} = \tfrac{1}{2} = 0.5 = \%50$, $P(\text{yeşil}) = \tfrac{3}{10} = 0.3 = \%30$ ve $P(\text{sarı}) = \tfrac{2}{10} = \tfrac{1}{5} = 0.2 = \%20$.
:::

::: solution exr:prb-cards
5'in katları 5, 10, 15 ve 20'dir, bu yüzden olasılık $\tfrac{4}{20} = \tfrac{1}{5}$'dir. Asal sayılar 2, 3, 5, 7, 11, 13, 17 ve 19'dur, bu yüzden olasılık $\tfrac{8}{20} = \tfrac{2}{5}$'dir. 16'dan 20'ye kadar olan sayılar 15'ten büyüktür, bu yüzden olasılık $\tfrac{5}{20} = \tfrac{1}{4}$'dir.
:::

::: solution exr:prb-line
$P(\text{mavi}) = \tfrac{4}{8} = \tfrac{1}{2}$, $P(\text{beyaz}) = \tfrac{3}{8}$, $P(\text{siyah}) = \tfrac{1}{8}$, $P(\text{kırmızı}) = 0$ ve $P(\text{kırmızı değil}) = 1$. Doğru üzerinde kırmızı 0'da, siyah $\tfrac{1}{8}$'de, beyaz $\tfrac{3}{8}$'te, mavi $\tfrac{1}{2}$'de ve “kırmızı değil” 1'dedir.
:::

::: solution exr:prb-not1
1. $P(\text{değil } A) = 1 - 0.35 = 0.65$.
2. $P(B) = 1 - \tfrac{3}{8} = \tfrac{5}{8}$.
3. $\%100 - \%70 = \%30$.
:::

::: solution exr:prb-shares
Payda 6 olacak şekilde: $\tfrac{1}{2} = \tfrac{3}{6}$, $\tfrac{1}{3} = \tfrac{2}{6}$ ve $\tfrac{1}{6}$. Çarkı 6 eşit parçaya bölün: kırmızı 3, mavi 2 ve beyaz 1 parça alır. Bu yüzden $P(\text{kırmızı}) = \tfrac{3}{6}$, $P(\text{mavi}) = \tfrac{2}{6}$ ve $P(\text{beyaz}) = \tfrac{1}{6}$ olur ve $\tfrac{3}{6} + \tfrac{2}{6} + \tfrac{1}{6} = 1$.
:::

::: solution exr:prb-compare
Ondalık gösterimle: $\tfrac{7}{20} = 0.35$, $\tfrac{9}{25} = 0.36$ ve $\tfrac{4}{12} \approx 0.333$. Kazanma olasılığı en büyük olan kutu 2. kutudur.
:::

::: solution exr:prb-word
Harfler P, R, O, B, A, B, I, L, I, T ve Y'dir. B 2 kartta bulunur, bu yüzden $P(\text{B}) = \tfrac{2}{11}$. Ünlüler O, A, I ve I'dır ve 4 kartta bulunur, bu yüzden $P(\text{ünlü}) = \tfrac{4}{11}$ ve $P(\text{ünlü değil}) = 1 - \tfrac{4}{11} = \tfrac{7}{11}$.
:::

::: solution exr:prb-sums
6 toplamı (1, 5), (2, 4), (3, 3), (4, 2) ve (5, 1) ikililerinden gelir, bu yüzden $P(\text{toplam } 6) = \tfrac{5}{36}$. 10, 11 ve 12 toplamları sırasıyla 3, 2 ve 1 ikiliden gelir, bu yüzden $P(\text{toplam } 10 \text{ veya daha fazla}) = \tfrac{6}{36} = \tfrac{1}{6}$. Bir zarın tek, ötekinin çift olduğu durumda toplam tektir. Bu, ilk zarın tek olduğu $3 \times 3 = 9$ ikilide ve ilk zarın çift olduğu 9 ikilide olur, bu yüzden $P(\text{tek toplam}) = \tfrac{18}{36} = \tfrac{1}{2}$.
:::

::: solution exr:prb-difference
Tabloda 0 farkı 6 kez, 1 farkı 10 kez, 2 farkı 8 kez, 3 farkı 6 kez, 4 farkı 4 kez ve 5 farkı 2 kez görünür. Kontrol edin: $6 + 10 + 8 + 6 + 4 + 2 = 36$. Bu yüzden olasılıklar $\tfrac{6}{36}$, $\tfrac{10}{36}$, $\tfrac{8}{36}$, $\tfrac{6}{36}$, $\tfrac{4}{36}$ ve $\tfrac{2}{36}$'dir. En olası fark 1'dir ve olasılığı $\tfrac{10}{36} = \tfrac{5}{18}$'tir.
:::

::: solution exr:prb-add-red
1. 2 kırmızı sayma pulu ekleyin. O zaman torbada 10 pulun 5'i kırmızıdır ve $\tfrac{5}{10} = \tfrac{1}{2}$ olur.
2. $x$ tane daha kırmızı pulla $P(\text{kırmızı}) = \dfrac{3 + x}{8 + x}$ olur. $4 \times (3 + x) = 3 \times (8 + x)$ olmalıdır, bu yüzden $12 + 4x = 24 + 3x$ ve $x = 12$. Kontrol edin: 20 pulun 15'i kırmızı olunca $\tfrac{15}{20} = \tfrac{3}{4}$ bulunur.
:::

::: solution exr:prb-missing
$P(\text{yeşil}) = 1 - \tfrac{1}{4} - \tfrac{1}{3} = \tfrac{12}{12} - \tfrac{3}{12} - \tfrac{4}{12} = \tfrac{5}{12}$. Yani 10 pul torbanın $\tfrac{5}{12}$'idir ve torbanın $\tfrac{1}{12}$'i 2 puldur. Torbada 24 pul var: 6 kırmızı, 8 mavi ve 10 yeşil.
:::

::: solution exr:prb-two-coins
Leo'nun üç çıktısı eş olasılıklı değildir. Bir kırmızı ve bir mavi madenî parayla dört çıktı HH, HT, TH ve TT'dir ve ilk harf kırmızı paraya aittir. Bu dördü eş olasılıklıdır. Bir tura ve bir yazı bunlardan ikisinde, HT ve TH'de olur. Bu yüzden $P(\text{iki tura}) = \tfrac{1}{4}$, $P(\text{iki yazı}) = \tfrac{1}{4}$ ve $P(\text{bir tura ve bir yazı}) = \tfrac{2}{4} = \tfrac{1}{2}$.
:::

::: solution exr:prb-class
$30 - 14 - 9 = 7$ öğrenci arabayla gelir, bu yüzden $P(\text{araba}) = \tfrac{7}{30}$. $P(\text{yürüyerek değil}) = 1 - \tfrac{14}{30} = \tfrac{16}{30} = \tfrac{8}{15}$. $P(\text{otobüs veya araba}) = \tfrac{9}{30} + \tfrac{7}{30} = \tfrac{16}{30} = \tfrac{8}{15}$. Son iki olay aynı olaydır.
:::

::: solution exr:prb-or-not
@prop:prb-or uyarınca $P(A \text{ veya } B) = 0.3 + 0.45 = 0.75$. “Ne A ne B” olayı “değil (A veya B)” olayıdır, bu yüzden @thm:prb-not uyarınca olasılığı $1 - 0.75 = 0.25$'tir.
:::

::: solution exr:prb-design
Parçalar $360^\circ$'nin $\tfrac{1}{2}$'i, $\tfrac{1}{3}$'i ve $\tfrac{1}{6}$'idir: kırmızı $180^\circ$, mavi $120^\circ$ ve yeşil $60^\circ$. Torba için kesirleri en küçük ortak payda 6 ile yazın: $\tfrac{3}{6}$, $\tfrac{2}{6}$ ve $\tfrac{1}{6}$. En küçük torbada 3 kırmızı, 2 mavi ve 1 yeşil sayma pulu vardır.
:::

::: hint exr:prb-seven
Bir $s$ toplamı için birinci zar $a$, ikinci zarı $s - a$ olarak belirler. İki zarın da 1 ile 6 arasında olduğu $a$ değerlerini bulun.
:::

::: solution exr:prb-seven
Bir $(a, b)$ ikilisinin toplamı, $b = s - a$ olduğunda $s$'dir. Bu yüzden $s - a$ değerinin de 1 ile 6 arasında olduğu, 1'den 6'ya kadar $a$ değerlerini sayarız.

$s$, 2 ile 7 arasında olsun. O zaman $a$, $1, 2, \ldots, s - 1$ olabilir, çünkü bu durumda $b = s - a$, 1 ile $s - 1$ arasındadır ve $s - 1 \leq 6$'dır. Daha büyük bir $a$, $b \leq 0$ verir. Yani $s - 1$ ikili vardır.

$s$, 7 ile 12 arasında olsun. $s - a \leq 6$ olmalıdır, yani $a \geq s - 6$, ve $a \leq 6$. Bu yüzden $a$, $s - 6, s - 5, \ldots, 6$ sayılarından biridir ve bunların sayısı $6 - (s - 6) + 1 = 13 - s$'dir. Her biri için $b = s - a$, $s - 6$ ile 6 arasındadır, yani bir zarın yüzüdür.

$s \leq 7$ için $s - 1$ en çok 6'dır ve $s \geq 7$ için $13 - s$ en çok 6'dır. İkisi de yalnızca $s = 7$ için 6'dır. Yani en çok ikili 7 toplamını verir ve en olası toplam 7'dir.
:::

::: hint exr:prb-pour
Her eşitsizlikte iki yanı paydalarla çarpıp kesirlerden kurtulun. İki eşitsizlik de $a \times m < b \times n$ olur.
:::

::: solution exr:prb-pour
Bütün sayılar sayarak bulunmuştur ve $n$ ile $m$ pozitiftir. $\tfrac{a}{n} < \tfrac{b}{m}$ koşulu, iki yanı $n \times m$ ile çarptıktan sonra $a \times m < b \times n$ demektir.

Yeni torbada $n + m$ pulun $a + b$ tanesi kırmızıdır. $\dfrac{a}{n} < \dfrac{a + b}{n + m}$ eşitsizliği $a \times (n + m) < (a + b) \times n$ demektir, yani $a \times n + a \times m < a \times n + b \times n$. Bu, doğru olan $a \times m < b \times n$ eşitsizliğidir.

$\dfrac{a + b}{n + m} < \dfrac{b}{m}$ eşitsizliği $(a + b) \times m < b \times (n + m)$ demektir, yani $a \times m + b \times m < b \times n + b \times m$. Bu yine doğru olan $a \times m < b \times n$ eşitsizliğidir.
:::

::: hint exr:prb-share
A ve B'nin ikisinde birden hiçbir çıktı olmadığını varsayın ve @prop:prb-or ile @thm:prb-zero-one kullanın.
:::

::: solution exr:prb-share
A ve B'nin ikisinde birden hiçbir çıktı olmadığını varsayın. O zaman @prop:prb-or, $P(A \text{ veya } B) = P(A) + P(B)$ verir ve bu 1'den büyüktür. Ama “A veya B” bir olaydır, bu yüzden @thm:prb-zero-one uyarınca olasılığı en çok 1'dir. Bu imkânsızdır. Yani bir çıktı hem A'dadır hem B'dedir.
:::
