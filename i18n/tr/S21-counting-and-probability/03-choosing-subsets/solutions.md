---
title: Çözümler
source: content/S21-counting-and-probability/03-choosing-subsets/solutions.md
source_hash: "7be5aef7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cmb-order
1. Hayır. 4 öğrencilik bir grup, sıra ne olursa olsun aynı gruptur.
2. Evet. Ayşe'nin başkan, Bo'nun başkan yardımcısı olması, Bo'nun başkan, Ayşe'nin başkan yardımcısı olmasından farklıdır.
3. Hayır. Öğrenci aynı 3 soruluk kümeyi cevaplar.
4. Evet. Ziyaretler birbiri ardına yapılır, bu yüzden iki farklı sıra iki farklı plandır.
:::

::: answer chk:cmb-formula
1. $\{A, B, C\}$, $\{A, B, D\}$, $\{A, C, D\}$, $\{B, C, D\}$. Dışarıda bırakılan her harf için bir tane olmak üzere 4 küme vardır.
2. $\binom{8}{3} = \frac{8 \cdot 7 \cdot 6}{6} = 56$ ve $\binom{12}{2} = \frac{12 \cdot 11}{2} = 66$.
3. $\binom{20}{4} = \frac{20 \cdot 19 \cdot 18 \cdot 17}{24} = 4845$.
4. EHHEEH, $\{1, 4, 5\}$ ile eşleşir ve $\{2, 3\}$, HEEHHH ile eşleşir.
:::

::: answer chk:cmb-symmetry
1. $\binom{50}{48} = \binom{50}{2} = 1225$ ve $\binom{15}{12} = \binom{15}{3} = 455$.
2. 7 malzemeyi seçmek, dışarıda bırakacağınız 3 malzemeyi seçmektir. Bu yüzden $\binom{10}{7} = \binom{10}{3} = 120$ yol vardır.
3. $1 + 5 + 10 + 10 + 5 + 1 = 32 = 2^5$.
4. $n = 7$ için $k$ ile $7 - k$ sayılarından biri tek, öteki çifttir ve $\binom{7}{k} = \binom{7}{7 - k}$ olur. Bu yüzden tek sayıda elemanlı alt kümeler, çift sayıda elemanlı alt kümeler kadardır. Hepsi birlikte $2^7 = 128$ tanedir, yani her birinden 64 tane vardır.
:::

::: answer chk:cmb-mixed
1. $\binom{8}{3} \binom{7}{2} = 56 \cdot 21 = 1176$.
2. $\binom{10}{2} = 45$ doğru parçası ve $\binom{10}{3} = 120$ üçgen vardır.
3. İki köşe arasında $\binom{12}{2} = 66$ doğru parçası vardır ve bunların 12'si kenardır. Bu yüzden 54 köşegen vardır.
4. $2 \binom{6}{2} = 2 \cdot 15 = 30$ ve $6 \binom{5}{1} = 6 \cdot 5 = 30$.
:::

::: answer chk:cmb-stars
1. $\binom{5 + 2}{2} = \binom{7}{2} = 21$.
2. $\binom{4}{2} = 6$.
3. $\binom{8 + 3}{3} = \binom{11}{3} = 165$.
4. 10 ekmeği 3 çeşit arasında paylaştırın: $\binom{12}{2} = 66$.
:::

## Alıştırmalar

::: solution exr:cmb-compute
$\binom{7}{3} = 35$, $\binom{9}{0} = 1$, $\binom{11}{9} = \binom{11}{2} = 55$ ve $\binom{20}{1} = 20$.
:::

::: solution exr:cmb-books
(a) Sıra önemli değildir: $\binom{9}{3} = 84$. (b) Raftaki sıra önemlidir: $9 \cdot 8 \cdot 7 = 504$. $504 = 84 \cdot 3!$ olduğuna dikkat edin.
:::

::: solution exr:cmb-choir
$\binom{12}{5} = 792$.
:::

::: solution exr:cmb-handshakes
Bir el sıkışma 2 kişilik bir kümedir, bu yüzden $\binom{20}{2} = 190$ el sıkışma vardır.
:::

::: solution exr:cmb-bits
Bir dizgi, 1 rakamlarının 3 yeriyle belirlenir, bu yüzden $\binom{8}{3} = 56$ dizgi vardır.
:::

::: solution exr:cmb-toppings
Tam 3 malzemeli $\binom{8}{3} = 56$ pizza vardır. En çok 3 malzemeli pizzalar için $\binom{8}{0} + \binom{8}{1} + \binom{8}{2} + \binom{8}{3} = 1 + 8 + 28 + 56 = 93$ olur.
:::

::: solution exr:cmb-committee
$\binom{8}{3} \binom{6}{2} = 56 \cdot 15 = 840$. En az 4 kadın olması için kurul 4 kadın ve 1 erkekten ya da 5 kadından oluşur: $\binom{8}{4} \binom{6}{1} + \binom{8}{5} = 70 \cdot 6 + 56 = 476$.
:::

::: solution exr:cmb-two-pairs
İki çiftin aynı rolü olduğu için çiftlerin iki değeri bir küme oluşturur: $\binom{13}{2} = 78$ yol. Her çift, kendi değerindeki 4 kartın 2'sini alır: $6 \cdot 6 = 36$ yol. Son kart, diğer 11 değerin $52 - 8 = 44$ kartından herhangi biridir. Bu yüzden $78 \cdot 36 \cdot 44 = 123\,552$ el vardır.
:::

::: solution exr:cmb-points
İki noktadan geçen her doğru üçüncü bir nokta içermez, bu yüzden doğrular nokta çiftleriyle eşleşir: $\binom{12}{2} = 66$. Üç noktalık her küme bir üçgenin köşeler kümesidir: $\binom{12}{3} = 220$.
:::

::: solution exr:cmb-diagonals
İki köşe arasında $\binom{n}{2} = \frac{n (n - 1)}{2}$ doğru parçası vardır ve bunların $n$ tanesi kenardır. Bu yüzden $\frac{n (n - 1)}{2} - n = \frac{n (n - 3)}{2}$ köşegen vardır. $n (n - 3) = 70 = 10 \cdot 7$ eşitliğinden $n = 10$ buluruz.
:::

::: solution exr:cmb-pairs
Adı alfabede ilk gelen kişinin eş seçmek için 5 seçeneği vardır. Geriye kalan 4 kişiden adı ilk gelenin 3 seçeneği vardır. Son iki kişi son çifti oluşturur. Bu yüzden $5 \cdot 3 \cdot 1 = 15$ yol vardır.
:::

::: solution exr:cmb-sweets
Önce her çocuğa 2 şeker verin. Sonra kalan 4 şekeri 4 çocuk arasında serbestçe paylaştırın: $\binom{4 + 3}{3} = \binom{7}{3} = 35$ yol.
:::

::: hint exr:cmb-gaps
Alt kümeyi $a < b < c$ olarak yazın. $a$, $b - 1$ ve $c - 2$ sayılarına bakın.
:::

::: solution exr:cmb-gaps
$a < b < c$, ardışık iki sayı içermeyen bir alt küme olsun, yani $b \ge a + 2$ ve $c \ge b + 2$. O zaman $a < b - 1 < c - 2$, 1'den 8'e kadar olan sayılardan üç farklı sayıdır. Tersine, 1'den 8'e kadar $x < y < z$ üç sayısı için $x$, $y + 1$, $z + 2$ sayıları uygun türden bir alt küme oluşturur. Bu eşleştirme birebirdir, bu yüzden cevap $\binom{8}{3} = 56$'dır.
:::

::: hint exr:cmb-boys-girls
Bir öğrenci çifti iki erkekten, iki kızdan ya da bir erkek ve bir kızdan oluşur.
:::

::: solution exr:cmb-boys-girls
Sınıfta $m + n$ öğrenci vardır, bu yüzden $\binom{m + n}{2}$ çift vardır. Çiftleri üç duruma ayırın. İki erkekten oluşan $\binom{m}{2}$ çift ve iki kızdan oluşan $\binom{n}{2}$ çift vardır. Bir erkek ve bir kızdan oluşan çift, erkekle ($m$ yol) ve kızla ($n$ yol) belirlenir, bu yüzden böyle $mn$ çift vardır. Durumlar çakışmaz, bu yüzden @thm:mpr-addition gereğince iki sayım aynı sonucu verir.
:::

::: hint exr:cmb-dice
Bir sonuç, kaç zarın 1, kaç zarın 2 geldiği ve böyle 6'ya kadar devam eden sayılarla belirlenir.
:::

::: solution exr:cmb-dice
Bir sonuç, toplamı 3 olan $x_j \ge 0$ doğal sayılarından oluşan $(x_1, \dots, x_6)$ listesidir. Burada $x_j$, $j$ sayısını gösteren zarların sayısıdır. $n = 3$ ve $k = 6$ ile @thm:cmb-stars gereğince $\binom{8}{5} = 56$ sonuç vardır.
:::

::: hint exr:cmb-weighted-sum
Bir kulübün $n$ üyesi var. Bir üyesi başkan olan, her büyüklükteki kurulları sayın. @prop:cmb-chair önermesini kullanın ya da önce başkanı seçin.
:::

::: solution exr:cmb-weighted-sum
(Kurul, başkan) çiftlerini sayın. Kurul, $n$ üyenin $k \ge 1$ elemanlı bir alt kümesidir ve başkan onun üyelerinden biridir. Her $k$ için böyle $k \binom{n}{k}$ çift vardır, bu yüzden toplam soldaki toplamdır. Şimdi başkanı önce seçin, $n$ yolla. Kurulun diğer üyeleri, diğer $n - 1$ kişinin herhangi bir alt kümesidir ve @thm:mpr-subsets gereğince $2^{n - 1}$ alt küme vardır. Bu yüzden toplam aynı zamanda $n \cdot 2^{n - 1}$'dir.
:::
