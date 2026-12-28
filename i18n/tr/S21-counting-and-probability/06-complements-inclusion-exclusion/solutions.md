---
title: Çözümler
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/solutions.md
source_hash: "f4e71844"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:inx-complement
1. İçinde 0 ve 1 olmayan kodlarda her rakam için 8 seçenek vardır, bu yüzden bunlardan $8^4 = 4096$ tane vardır. O hâlde $10\,000 - 4096 = 5904$ kodda 0 veya 1 vardır.
2. $29^5 - 21^5 = 20\,511\,149 - 4\,084\,101 = 16\,427\,048$.
3. $\binom{22}{5} - \binom{10}{5} = 26\,334 - 252 = 26\,082$.
4. İki kızdan ve bir erkekten oluşan bir takım, örneğin Ayşe, Bea ve Cal, iki kez sayılır: bir kez ilk kız Ayşe iken, bir kez de ilk kız Bea iken. Üç kızdan oluşan bir takım üç kez sayılır. Doğru cevap $\binom{10}{3} - \binom{5}{3} = 120 - 10 = 110$'dur.
:::

::: answer chk:inx-two
1. $32 + 21 - 10 = 43$ kişinin kedisi veya köpeği vardır, bu yüzden $50 - 43 = 7$ kişinin ne kedisi ne köpeği vardır. Bölgelerde 22 (yalnızca kedi), 10 (ikisi de), 11 (yalnızca köpek) ve 7 (hiçbiri) kişi vardır.
2. 4'ün 50 katı ve 6'nın 33 katı vardır. Bir sayı ancak ve ancak 12'ye bölünüyorsa hem 4'e hem 6'ya bölünür ve 12'nin 16 katı vardır. O hâlde $50 + 33 - 16 = 67$.
3. $|A \cap B| = |A| + |B| - |A \cup B| = 12 + 9 - 17 = 4$.
4. Ünlüler 8 tanedir. $8 \cdot 29 \cdot 29 = 6728$ dizgi ünlü harfle başlar, 6728 dizgi ünlü harfle biter ve $8 \cdot 29 \cdot 8 = 1856$ dizgi ikisini birden yapar. O hâlde $6728 + 6728 - 1856 = 11\,600$.
:::

::: answer chk:inx-three
1. 2, 3 ve 5'in sırasıyla 60, 40 ve 24 katı, 6, 10 ve 15'in sırasıyla 20, 12 ve 8 katı, 30'un ise 4 katı vardır. O hâlde $60 + 40 + 24 - 20 - 12 - 8 + 4 = 88$ sayı 2'ye, 3'e veya 5'e bölünür ve $120 - 88 = 32$ sayı hiçbirine bölünmez.
2. $30 + 25 + 20 - 10 - 8 - 6 + 3 = 54$ kişi en az bir dil konuşur, bu yüzden $60 - 54 = 6$ kişi hiçbirini konuşmaz.
3. $3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 = 81 - 48 + 3 = 36$.
4. $|A \cup B \cup C \cup D| = |A| + |B| + |C| + |D| - |A \cap B| - |A \cap C| - |A \cap D| - |B \cap C| - |B \cap D| - |C \cap D| + |A \cap B \cap C| + |A \cap B \cap D| + |A \cap C \cap D| + |B \cap C \cap D| - |A \cap B \cap C \cap D|$. Bunda $4 + 6 + 4 + 1 = 15$ terim vardır.
:::

::: answer chk:inx-derange
1. $D_6 = 720 - 720 + 360 - 120 + 30 - 6 + 1 = 265$.
2. Sıralamalar 1 2 3, 1 3 2, 2 1 3, 2 3 1, 3 1 2 ve 3 2 1'dir. Yalnızca 2 3 1 ve 3 1 2 her nesneyi yerinden oynatır.
3. Öğrenciyi 6 yolla seçin. Diğer 5 sınav kâğıdı bir düzensiz sıralama oluşturur, bu da $D_5 = 44$ yolla olur. O hâlde $6 \cdot 44 = 264$ yol vardır.
4. @thm:inx-derange içindeki parantezli toplam $\frac{1}{e}$ değerine yakındır, bu yüzden $D_n$ sayısı $\frac{n!}{e}$ değerine yakındır. Burada $\frac{720}{e} \approx 264.87$ olur ve $D_6 = 265$ ona en yakın doğal sayıdır.
:::

## Alıştırmalar

::: solution exr:inx-codes
(a) $10^5 - 9^5 = 100\,000 - 59\,049 = 40\,951$. (b) Çift rakamı olmayan kodlar yalnızca 1, 3, 5, 7 ve 9 rakamlarını kullanır, bu yüzden bunlardan $5^5 = 3125$ tane vardır ve $100\,000 - 3125 = 96\,875$ kodda çift rakam vardır. (c) Beş rakamı da eşit olan yalnızca 10 kod vardır, bu yüzden $100\,000 - 10 = 99\,990$ kod böyle değildir.
:::

::: solution exr:inx-committee
Toplam $\binom{14}{5} = 2002$ kurul vardır. (a) Hiç kadın olmayan yalnızca $\binom{6}{5} = 6$ kurul vardır, bu yüzden $2002 - 6 = 1996$ kurulda en az bir kadın vardır. (b) Ayrıca hiç erkek olmayan $\binom{8}{5} = 56$ kurul vardır. Bir kurul hem kadınsız hem erkeksiz olamaz, bu yüzden istemediğimiz iki tür kurul kesişmez ve $2002 - 6 - 56 = 1940$ kurulda ikisi de vardır.
:::

::: solution exr:inx-venn-fill
İkisini de okuyanlar: 15. Yalnızca biyoloji: $45 - 15 = 30$. Yalnızca fizik: $38 - 15 = 23$. En az bir ders: $45 + 38 - 15 = 68$, bu yüzden $100 - 68 = 32$ öğrenci iki dersin hiçbirini okumaz. O hâlde 23 öğrenci fizik okur, biyoloji okumaz.
:::

::: solution exr:inx-divisible
3'ün 166 katı, 7'nin 71 katı ve 21'in 23 katı vardır. O hâlde $166 + 71 - 23 = 214$ sayı 3'e veya 7'ye bölünür ve $500 - 214 = 286$ sayı hiçbirine bölünmez.
:::

::: solution exr:inx-three-sets
$|A \cup B \cup C| = 20 + 15 + 12 - 6 - 5 - 4 + 2 = 34$.
:::

::: solution exr:inx-d7
$D_7 = 5040 - 5040 + 2520 - 840 + 210 - 42 + 7 - 1 = 1854$. Kesir $\frac{1854}{5040} \approx 0.367857$ ve $\frac{1}{e} \approx 0.367879$'dur. Aralarındaki fark yaklaşık 0.00002'dir.
:::

::: solution exr:inx-lan
Tam olarak $k$ ası olan bir el alın. Canan'ın ilk adımı bir as seçer ve diğer 4 kart elin geri kalanıdır. Elin $k$ asından her biri ilk as olabilir ve her seçim eli bir kez verir, bu yüzden yöntem eli $k$ kez oluşturur. O hâlde Canan'ın saydığı sayı şudur:
$$ 1 \cdot 778\,320 + 2 \cdot 103\,776 + 3 \cdot 4512 + 4 \cdot 48 = 999\,600. $$
Doğru sayım her eli bir kez alır. Fark $1 \cdot 103\,776 + 2 \cdot 4512 + 3 \cdot 48 = 112\,944$'tür; bu, 2, 3 ve 4 aslı ellerin fazladan kopyalarıdır.
:::

::: solution exr:inx-dice
(a) $216 - 5^3 = 216 - 125 = 91$. (b) $A$, hiç 6 gelmeyen çıktılar ve $B$, hiç 1 gelmeyen çıktılar olsun. O zaman $|A| = |B| = 125$ ve $|A \cap B| = 4^3 = 64$, bu yüzden $|A \cup B| = 125 + 125 - 64 = 186$. Hem 6 hem 1 gelen çıktılar tümleyendir: $216 - 186 = 30$.
:::

::: solution exr:inx-row
Toplam $6! = 720$ yol vardır. (a) Ayşe ve Bao yan yana oturuyorsa onları tek bir blok sayın. Blok ve diğer 4 kişi $5! = 120$ yolla sıralanabilir, blok da 2 sırayla durabilir, bu yüzden böyle 240 yol vardır. O hâlde $720 - 240 = 480$ yol onları ayrı tutar. (b) Ayşe $5! = 120$ yolla ilk sandalyededir, Bao 120 yolla son sandalyededir ve ikisi birden $4! = 24$ yolla olur. O hâlde $120 + 120 - 24 = 216$ yol istenmez ve $720 - 216 = 504$ yol istenir.
:::

::: solution exr:inx-bits
Toplam $2^8 = 256$ dizgi vardır. Bir dizgide hiç 1 rakamı yoktur ve 8 dizgide tam olarak bir 1 rakamı vardır. O hâlde $256 - 1 - 8 = 247$ dizgide en az iki tane vardır.
:::

::: solution exr:inx-coprime
$A_2$, $A_3$, $A_5$ ve $A_7$, 1'den 210'a kadar 2, 3, 5 ve 7'nin katları olsun. O zaman $S_1 = 105 + 70 + 42 + 30 = 247$. İki kümenin kesişimleri 6, 10, 14, 15, 21 ve 35'in katlarıdır, bu yüzden $S_2 = 35 + 21 + 15 + 14 + 10 + 6 = 101$. Üç kümenin kesişimleri 30, 42, 70 ve 105'in katlarıdır, bu yüzden $S_3 = 7 + 5 + 3 + 2 = 17$. Son olarak 210 için $S_4 = 1$. O hâlde birleşimde $247 - 101 + 17 - 1 = 162$ eleman vardır ve $210 - 162 = 48$ sayı bu dört asal sayının hiçbirine bölünmez.
:::

::: solution exr:inx-toys
$A_i$, $i$ numaralı çocuğun hiç oyuncak almadığı yollar olsun. Her oyuncak için toplamda 3 seçenek vardır; verilen bir çocuk hiçbir şey almıyorsa 2 seçenek, verilen iki çocuk hiçbir şey almıyorsa 1 seçenek vardır. O hâlde cevap $3^6 - 3 \cdot 2^6 + 3 \cdot 1^6 - 0 = 729 - 192 + 3 = 540$'tır.
:::

::: solution exr:inx-six-friends
@prop:inx-fixed önermesine göre tam olarak 2 kişinin kendi adını çektiği $\binom{6}{2} D_4 = 15 \cdot 9 = 135$ çekiliş vardır. En az bir kişinin kendi adını çektiği $6! - D_6 = 720 - 265 = 455$ çekiliş vardır.
:::

::: hint exr:inx-recurrence
Bir düzensiz sıralamada 1 numaralı nesne $j \ne 1$ olan bir yere gider. Düzensiz sıralamaları, $j$ nesnesinin 1 numaralı yere gidip gitmemesine göre ayırın.
:::

::: solution exr:inx-recurrence
$1, \dots, n$ nesnelerinin bir düzensiz sıralamasında 1 nesnesi, $n - 1$ yolla, $j \ne 1$ olan bir yere gider. $j$'yi sabitleyin. İki tür düzensiz sıralama vardır.

$j$ nesnesi 1 numaralı yere giderse 1 ile $j$ yer değiştirir. Diğer $n - 2$ nesne diğer $n - 2$ yeri doldurur ve hiçbiri kendi yerinde olmaz. Böyle $D_{n-2}$ düzensiz sıralama vardır.

$j$ nesnesi 1 numaralı yere gitmezse 1 dışındaki $n - 1$ nesne, $j$ dışındaki $n - 1$ yeri doldurur. $i \ne j$ olan her nesne $i$ yerinden kaçınmalı, $j$ nesnesi de 1 numaralı yerden kaçınmalıdır. 1 numaralı yeri $j$'nin kendi yeri sayın. O zaman bunlar $n - 1$ nesnenin düzensiz sıralamalarıdır ve bunlardan $D_{n-1}$ tane vardır.

O hâlde her $j$ için $D_{n-1} + D_{n-2}$ düzensiz sıralama vardır ve toplamda $(n - 1)(D_{n-1} + D_{n-2})$ olur. Kontrol: $D_5 = 4(9 + 2) = 44$ ve $D_6 = 5(44 + 9) = 265$.
:::

::: hint exr:inx-exactly-one
İfadenin, kümelerden tam olarak birinde, ikisinde ya da üçünde bulunan bir elemanı kaç kez saydığını bulun.
:::

::: solution exr:inx-exactly-one
Tam olarak bir kümede olan bir eleman $|A| + |B| + |C|$ içinde bir kez sayılır ve hiçbir kesişimde yoktur, bu yüzden 1 kez sayılır. Tam olarak iki kümede olan bir eleman ilk toplamda 2 kez sayılır ve iki kümenin bir kesişimindedir, bu yüzden $2 - 2 \cdot 1 = 0$ kez sayılır. Üç kümede de olan bir eleman $3 - 2 \cdot 3 + 3 \cdot 1 = 0$ kez sayılır. O hâlde ifade tam olarak bir kümede olan elemanları sayar.
:::

::: hint exr:inx-squares-cubes
Hem kare hem küp olan bir sayı, bir altıncı kuvvettir.
:::

::: solution exr:inx-squares-cubes
Kareler $1^2, \dots, 31^2$'dir, çünkü $31^2 = 961$ ve $32^2 = 1024$: 31 sayı. Küpler $1^3, \dots, 10^3$'tür: 10 sayı. Hem kare hem küp olan bir sayı altıncı kuvvettir ve 1000'e kadar altıncı kuvvetler 1, 64 ve 729'dur. O hâlde $31 + 10 - 3 = 38$ sayı kare veya küptür ve $1000 - 38 = 962$ sayı ne kare ne küptür.
:::

::: hint exr:inx-couples
$A_i$, $i$ numaralı çiftin yan yana oturduğu oturma düzenleri olsun. Böyle her çifti tek bir blok olarak yapıştırın ve bir bloğun içindeki iki sırayı unutmayın.
:::

::: solution exr:inx-couples
Yan yana oturan verilmiş $k$ çift için her birini bir blok olarak yapıştırın. O zaman $8 - k$ blok ve kişi bir sırada $(8 - k)!$ yolla oturur ve her bloğun 2 sırası vardır. Böylece $N_k = 2^k (8 - k)!$ olur. İçerme-dışlama ilkesine göre, en az bir çiftin yan yana oturduğu oturma düzenlerinin sayısı şudur:
$$ 4 \cdot 2 \cdot 5040 - 6 \cdot 4 \cdot 720 + 4 \cdot 8 \cdot 120 - 1 \cdot 16 \cdot 24 = 40\,320 - 17\,280 + 3840 - 384 = 26\,496. $$
Toplam $8! = 40\,320$ oturma düzeni vardır, bu yüzden $40\,320 - 26\,496 = 13\,824$ oturma düzeninde her çift ayrı oturur.
:::

::: hint exr:inx-parity
\(a) için, $n$ değerindeki @thm:inx-derange toplamı, $n - 1$ değerindeki toplamla bir terim fazlasının toplamıdır. (b) için (a)'yı ve $n$ üzerinde tümevarımı kullanın.
:::

::: solution exr:inx-parity
(a) @thm:inx-derange teoremine göre şunu buluruz:
$$ D_n = n \cdot (n - 1)!\left(1 - \frac{1}{1!} + \dots + (-1)^{n-1}\frac{1}{(n-1)!}\right) + n!\,(-1)^n\frac{1}{n!} = n D_{n-1} + (-1)^n. $$

(b) $n = 1$ için $D_1 = 0$ çifttir. İddianın $n - 1$ için doğru olduğunu varsayın. $n$ çiftse $n D_{n-1}$ çifttir, bu yüzden $D_n = n D_{n-1} + 1$ tektir. $n$ tekse $n - 1$ çifttir, bu yüzden $D_{n-1}$ tektir, $n D_{n-1}$ tektir ve $D_n = n D_{n-1} - 1$ çifttir. Tümevarımla iddia her $n \ge 1$ için doğrudur.
:::
