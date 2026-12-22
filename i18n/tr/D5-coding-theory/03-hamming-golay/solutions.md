---
title: "Çözümler"
source: content/D5-coding-theory/03-hamming-golay/solutions.md
source_hash: "fd7e7aa8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hgol-opening
1. 6 uzunluğu mümkün değildir, çünkü $1 + 6 = 7$, $2^6$'yı bölmez. 31 uzunluğu için yuvarlarda 32 kelime vardır ve sonraki kısmın $\operatorname{Ham}(5, 2)$ kodu böyle bir koddur. $2^{31}/2^5 = 2^{26}$ kelimesi vardır.
2. $2 V_2(9, t) = 2^9$, $V_2(9, t) = 256$ verir; bu, uzayın yarısıdır, dolayısıyla $t = 4$ ve $d = 9$'dur. Kod, tekrar koduna denktir.
3. $t$ tane 0, $t$ tane 1 harfi ve bir tane 2 harfi alın. $t \ge 1$ olduğu için hiçbir harf $t$'den çok kez geçmez. Demek ki kelime her $aa \dots a$'dan en az $t + 1$ yerde farklıdır.
:::

::: answer chk:hgol-hamming
1. $\operatorname{Ham}(2, 7)$ bir $[8, 6, 3]_7$ kodudur ve bir yuvarda $1 + 8 \cdot 6 = 49$ kelime vardır. $\operatorname{Ham}(5, 2)$ bir $[31, 26, 3]$ kodudur ve bir yuvarda 32 kelime vardır.
2. $15 \cdot 14/6 = 35$.
3. Sendrom $(2 + 0 + 1 + 0, \ 0 + 0 + 1 + 0) = (0, 1)$'dir. Bu, $a = 1$ ile ikinci sütundur, dolayısıyla 2. konumdaki 0 harfinden 1 çıkarılır. Sonuç $2210$'dur. Bunun sendromu $(2 + 0 + 1, \ 2 + 1) = (0, 0)$'dır.
:::

::: answer chk:hgol-modify
1. $[6, 1, 6]$ ve $[4, 1, 4]$. Kısaltılmış kod $\{0000\}$'dır ve $k = 1$ olduğu için en küçük uzaklığı yoktur.
2. Bir $[16, 7, 6]$ kodu.
3. 3\. konumda kelimeler $00$ ve $11$ olur, dolayısıyla boyut 1'e düşer, çünkü $001$ ağırlığı 1 olan bir kod kelimesidir. 1\. konumda $00$, $01$, $10$, $11$ olurlar ve boyut 2 kalır.
:::

::: answer chk:hgol-simplex
1. $[13, 3, 9]_3$. Bu kod $4$ hatayı düzeltir.
2. $aH = (1, 1, 2, 0)$'ın ağırlığı $3 = q^{r-1}$'dir.
3. Bir $[6, 3, 3]$ kodu. O konumda 1 olan dört kelimenin ağırlığı 3 olur, öteki üçü 4 ağırlığını korur, dolayısıyla kod eş uzaklıklı değildir.
:::

::: answer chk:hgol-golay
1. $j - 2$ kalanları $D$'de olmalıdır. Demek ki $j = 2, 3, 5, 6, 7$ ve $j \equiv 11$, yani $j = 2, 3, 5, 6, 7, 11$.
2. $2^{12} = 4096$, yani kod kelimelerinin sayısı.
3. $\operatorname{wt}(u) = 3$ ve $\operatorname{wt}(v) = 1$ için birinci matris, $B$'nin üç satırlık bütün kümelerinin toplamlarını gerektirirdi. İkinci matriste $c$ bir tek satırdır.
:::

::: answer chk:hgol-ternary
1. $1 \cdot 1 + 0 \cdot 1 + 1 \cdot 0 + 2 \cdot 1 + 2 \cdot 2 + 1 \cdot 2 = 9 = 0$.
2. Toplam $(1, 1, 0, 0, 0, 0 \mid 1, 1, 2, 0, 0, 2)$'dir ve ağırlığı 6'dır.
3. $3^5 = 243$. Sıfır sendromu hiçbir hatayı adlandırmaz, 22 sendrom ağırlığı 1 olan bir hatayı, 220 sendrom ağırlığı 2 olan bir hatayı adlandırır.
:::

::: answer chk:hgol-perfect
1. Birincisi $\operatorname{Ham}(3, 3)$ kodununki, üçüncüsü tekrar kodununkidir. İkincide ve dördüncüde $d$ çift sayıdır, dolayısıyla bunlar mükemmel değildir.
2. Yalnızca $r = 2$ için; o zaman uzunluğu 3 olan tekrar kodudur.
3. 759 kelimede $759 \cdot 8 = 6072$ tane 1 vardır ve $6072/24 = 253$'tür.
:::

## Alıştırmalar

::: solution exr:hgol-decode-seven
1'lerin konumlarının sayılarını ikilik tabanda eldesiz toplayın. $1011001$ için $1, 3, 4, 7$ konumları 1 sendromunu verir, dolayısıyla hata 1. konumdadır ve sonuç $0011001$'dir. $0101010$ için $2, 4, 6$ konumları 0 verir, dolayısıyla bu bir kod kelimesidir. $1111110$ için 1-6 konumları 7 verir, dolayısıyla sonuç $1111111$'dir.
:::

::: solution exr:hgol-ham-three-three
Sütunlar $100$; $010$, $110$, $210$; $001$, $101$, $201$, $011$, $111$, $211$, $021$, $121$, $221$'dir. Kodun $3^{10}$ kelimesi vardır, bir yuvarda $1 + 13 \cdot 2 = 27 = 3^3$ kelime vardır ve $3^{10} \cdot 3^3 = 3^{13}$'tür. Kelimenin sendromu $2 \cdot (1, 0, 0) + (2, 2, 1) = (1, 2, 1)$'dir; bu, $a = 1$ ile 12. sütundur. Demek ki 12. konumdaki 0 harfinden 1 çıkarılır ve harf 2 olur.
:::

::: solution exr:hgol-simplex-distribution
Sıfırdan farklı 7 kelimenin hepsinin ağırlığı 4'tür. Ağırlıklar çift sayıdır, dolayısıyla genişletilmiş kod her kelimeye bir 0 ekler ve aynı ağırlıkları taşır. 1\. konumda dört kelimede 1 vardır. Demek ki delinmiş kodun ağırlığı 0 olan bir, ağırlığı 3 olan dört ve ağırlığı 4 olan üç kelimesi vardır. Kısaltılmış kodun ağırlığı 0 olan bir ve ağırlığı 4 olan üç kelimesi vardır.
:::

::: solution exr:hgol-football
$\operatorname{Ham}(2, 3)$ tetrakodunun 9 kelimesi vardır ve 1 yarıçaplı yuvarları $\mathbb{F}_3^4$'ü doldurur. Demek ki gerçek sonuç, bahislerden birinden en çok bir maçta farklıdır. $\operatorname{Ham}(3, 3)$, 13 maç için $3^{10} = 59\,049$ bahis verir. $\mathcal{G}_{11}$, en çok 2 yanlışla 11 maç için $3^6 = 729$ bahis verir.
:::

::: solution exr:hgol-hamming-order
$y$'nin sendromu $s$ olsun. $y$'ye uzaklığı en çok 1 olan kelimeler, $y$ ve $a \ne 0$ olmak üzere $y - a e_j$'dir; sendromları $s$ ve $s - a h_j$'dir. $s = 0$ ise yalnızca $y$ bir kod kelimesidir, çünkü $a h_j \ne 0$'dır. $s \ne 0$ ise sütunların seçimi gereğince tek bir $(j, a)$ ikilisi için $s = a h_j$ olur. Demek ki her kelime tek bir yuvardadır ve kod 1 yarıçapıyla mükemmeldir. Bir yuvarda $1 + n(q - 1) = q^r$ kelime vardır, dolayısıyla $q^{n-r}$ kod kelimesi vardır. $n > r$ olduğu için en az iki tane vardır, dolayısıyla @sec:hgol-opening gereğince $d = 2 \cdot 1 + 1 = 3$'tür.
:::

::: solution exr:hgol-modify-many
Silinen $s$ konumun dışında sıfır olan bir kod kelimesinin ağırlığı en çok $s < d$'dir, dolayısıyla kelime 0'dır. Demek ki silme $C$ üzerinde birebirdir ve boyut $k$ kalır. Sıfırdan farklı bir kelimenin ağırlığı en çok $s$ azalır.

Verilen $s$ konumda sıfır olan kod kelimeleri, $s$ doğrusal denklemin $C$'deki çözümleridir, dolayısıyla boyutları en az $k - s \ge 1$'dir. Silinen harfler 0'dır, dolayısıyla dönüşüm birebirdir ve her ağırlığı korur. Kelimeler $C$'nin kod kelimeleridir, dolayısıyla sıfırdan farklı ağırlıkları en az $d$'dir. $s = 1$ için bunlar @prop:hgol-modify önermesinin ana iddialarıdır. 1\. madde ve eşitlik durumları metindeki gibi elde edilir.
:::

::: solution exr:hgol-simplex-induction
$r = 1$'de $[\, 1 \,]$ matrisiyle başlayın; burada sıfırdan farklı her kelimenin ağırlığı $1 = q^0$'dır. $r + 1$ satırlı matrisin her sınıftan bir sütunu vardır: son elemanı 0 olan bir sınıf birinci türden gelir, başka her sınıfta son elemanı 1 olan tek bir vektör vardır. $a \in \mathbb{F}_q^r$ olmak üzere $(a, b) \ne 0$ olsun. $a \ne 0$ ise birinci tür, tümevarım gereğince $q^{r-1}$ ağırlığını verir. İkinci türde $a \cdot v + b = 0$'ın $q^{r-1}$ tane $v$ çözümü vardır, dolayısıyla bu tür $q^r - q^{r-1}$ ağırlığını verir. Toplam $q^r$'dir. $a = 0$ ise $b \ne 0$'dır, birinci tür 0, ikinci tür $q^r$ verir. Demek ki sıfırdan farklı bütün kelimelerin ağırlığı $q^r$'dir. Özel olarak satırlar bağımsızdır ve boyut $r + 1$'dir.
:::

::: solution exr:hgol-extend-converse
Parite biti her ağırlığı çift sayı yapar ve en çok 1 ekler. Demek ki ağırlığı $d$ tek sayısı olan bir kelimenin ağırlığı $d + 1$ olur; sıfırdan farklı öteki her kelimenin ağırlığı en az $d$'dir ve çift sayıdır, dolayısıyla en az $d + 1$'dir. $d$ çift sayıysa, ağırlığı $d$ olan bir kelime ağırlığını korur. Bu, önermeyi ve iddianın bir yönünü ispatlar. Öteki yön için bir $[n + 1, k, d + 1]$ kodu ve ağırlığı $d + 1$ olan bir kod kelimesi alın. Bu kelimede 1 bulunan bir konumda delin. $d + 1 \ge 2$ olduğu için @prop:hgol-modify gereğince sonuç bir $[n, k, d]$ kodudur.
:::

::: solution exr:hgol-shorten-dual
$x$'in uzunluğu $n - 1$ olsun ve $x^0$, $i$ konumuna bir 0 harfi konmuş $x$ olsun. O zaman $x$, ancak ve ancak her $c \in C$ için $x^0 \cdot c = 0$, yani $x^0 \in C^{\perp}$ ise delinmiş kodun bütün kelimelerine ortogonaldir. Bu, $x$'in $C^{\perp}$'in kısaltılmış kodunda olduğunu söyler. Bunu $C$ yerine $C^{\perp}$ için kullanın ve iki tarafın dualini alın. Bu, ikinci iddiayı verir. Kısaltılmış $[7, 3, 4]$ kodunun sıfırdan farklı üç kelimesinin ağırlığı 4'tür, dolayısıyla bu bir $[6, 2, 4]$ kodudur. Delinmiş $[7, 4]$ kodu bir $[6, 4, 2]$ kodudur ve $2 + 4 = 6$'dır.
:::

::: solution exr:hgol-hats
Oyuncuları $\operatorname{Ham}(r, 2)$ kodunun konumlarıyla numaralayın. Şapkalar bir $y$ kelimesi oluşturur. Kendi şapkasının iki değerinden biri $y$'yi bir kod kelimesi yapacaksa oyuncu öteki değeri söyler. Yoksa oyuncu pas geçer. $y$ bir kod kelimesi değilse, 1 uzaklığında tek bir kod kelimesi vardır, dolayısıyla tek bir oyuncu konuşur ve haklıdır. $y$ bir kod kelimesiyse hepsi yanılır. Grup $2^{n-r}/2^n = 1/(n + 1)$ olasılıkla kaybeder.

Herhangi bir strateji için, konuşan bir oyuncunun şapkası dışında aynı olan kelimeleri ikişer ikişer eşleyin. Oyuncu ikisi için de aynı şeyi söyler ve bunların birinde haklıdır. Demek ki bütün kelimeler üzerinden doğru yanıtların sayısı yanlış yanıtların sayısına eşittir. $W$ kelime kazansın. Bunlarda en az $W$ doğru yanıt, öteki kelimelerde en çok $n(2^n - W)$ yanlış yanıt vardır. Demek ki $W \le n (2^n - W)$ ve $W/2^n \le n/(n + 1)$.
:::

::: solution exr:hgol-golay-from-eight
*Boyut.* Kelime 0 ise $x = a \in A \cap A'$ ve $x = b$ olur, dolayısıyla $a + b = 0$ ve $x = a + b + x = 0$'dır. Demek ki $a = b = x = 0$'dır, dönüşüm birebirdir ve boyut $4 + 4 + 4 = 12$'dir.

*Ağırlıklar.* $(a, 0, a)$, $(0, b, b)$ ve $(x, x, x)$ kelimeleri kodu üretir. Ağırlıkları $2 \operatorname{wt}(a)$, $2 \operatorname{wt}(b)$ ve $3 \operatorname{wt}(x)$'tir ve hepsi 4'e bölünür. İki üretecin çarpımları, $A$'daki ya da $A'$'daki çarpımların toplamlarıdır ya da iki kez alınmış $a \cdot x$'tir. Demek ki hepsi 0'dır. Kod öz-dualdir ve @prop:lcod-even-weights gereğince bütün ağırlıklar 4'e bölünür.

*Ağırlığı 4 olan kelime yoktur.* Üç parçanın ağırlıkları çift sayıdır, dolayısıyla ağırlığı 4 olan bir kelimede bir parça 0'dır. $a + x = 0$, $b + x = 0$ ya da $a + b + x = 0$ ise $x \in A$'dır, dolayısıyla $x$ ya 0'dır ya da $11 \dots 1$'dir. O zaman üç parçanın hepsi $A$'dadır ve ağırlıkları 0, 4 ya da 8'dir. Demek ki iki parça 0'dır ve birinin ağırlığı 4'tür. Ama üç parçanın toplamı $x$'tir ve ağırlığı 0 ya da 8'dir. Bu bir çelişkidir. $\operatorname{wt}(a) = 4$ olan $(a, 0, a)$ kelimesinin ağırlığı 8'dir, dolayısıyla $d = 8$'dir.
:::

::: solution exr:hgol-golay-cover
$y \in \mathbb{F}_2^{24}$ olsun. Son harfi olmadan, $\mathcal{G}_{23}$'ün bir kelimesine uzaklığı en çok 3'tür, dolayısıyla $y$'nin $\mathcal{G}_{24}$'ün bir kelimesine uzaklığı en çok 4'tür. Bütün kod kelimelerinin ağırlığı çift sayıdır, dolayısıyla $y$'den uzaklıkların paritesi $\operatorname{wt}(y)$'ninkidir. Ağırlık tek sayıysa uzaklık en çok 3'tür ve $d = 8$ olduğu için yalnızca bir kod kelimesi bu kadar yakındır.

Ağırlık çift sayı olsun. Bir kod kelimesinin uzaklığı en çok 2 ise böyle başka bir kod kelimesi yoktur ve bütün ötekilerin uzaklığı en az 6'dır. Yoksa 4 uzaklığında bazı $c$ kod kelimeleri vardır. $y - c$ kelimelerinin ağırlığı 4'tür ve herhangi ikisinin uzaklığı en az 8'dir, dolayısıyla 1'leri ayrık konumlardadır. Demek ki bunlardan en çok $24/4 = 6$ tane vardır. Böyle $2^{23} - 2^{12}(1 + 276) = 7\,254\,016$ tane $y$ kelimesi ve uzaklığı 4 olan $2^{12} \binom{24}{4} = 43\,524\,096 = 6 \cdot 7\,254\,016$ tane $(y, c)$ ikilisi vardır. Demek ki ortalama sayı 6'dır ve her $y$ için tam olarak 6 tane vardır.
:::

::: solution exr:hgol-golay-size
Kelimelerin sayısı $2^{23}/V_2(23, 3) = 2^{23}/2^{11} = 2^{12}$'dir. $0 \in C$ olsun. $d = 7$'dir, dolayısıyla bütün öteki kelimelerin ağırlığı en az 7'dir. Ağırlığı 4 olan bir $z$ kelimesi 0'ın yuvarında değildir, dolayısıyla tek bir $c \ne 0$ kod kelimesine uzaklığı en çok 3'tür. O zaman $\operatorname{wt}(c) \le 7$'dir, dolayısıyla $\operatorname{wt}(c) = 7$ olur ve $z$'nin bütün 1'leri $c$'nin 1'lerinin yerlerindedir. Tersine, ağırlığı 7 olan bir kod kelimesi, altındaki, ağırlığı 4 olan $\binom{7}{4} = 35$ kelimeye 3 uzaklığındadır. Demek ki ağırlığı 7 olan $\binom{23}{4}/35 = 8855/35 = 253$ kod kelimesi vardır.
:::

::: hint exr:hgol-golay-note
1. Arama yalnızca $t = 2$ için $n = 90$'ı ve $t = 3$ için $n = 23$'ü bulur.
2. Denetim matrisinin 12 satırı vardır ve satırları bağımsızdır, dolayısıyla $2^{12}$ sendromun yarısının ağırlığı tek sayıdır. Kod mükemmel olurdu, dolayısıyla her sendrom, ağırlığı en çok 2 olan bir hataya aittir. İki sütunun toplamının ağırlığı, ancak ve ancak yalnızca birinin ağırlığı tek sayıysa tek sayıdır. Demek ki $\rho + \rho(90 - \rho) = 2^{11}$, yani $\rho(91 - \rho) = 2^{11}$. İki çarpandan biri tek sayıdır, dolayısıyla 1'dir ve çarpım 90'dır. Bu bir çelişkidir.
3. 23 uzunluğu için denklem $\rho + \rho(23 - \rho) + \binom{\rho}{3} + \rho \binom{23 - \rho}{2} = 2^{10}$'dur. Çözümleri 8, 12 ve 16'dır.
:::

::: solution exr:hgol-golay-words
`examples/D5/golay` içindeki `BinaryWeights(Golay24(), 24)` ve `BinaryWeights(Golay23(), 23)`, @sec:hgol-golay kısmındaki tablonun sayılarını yazdırır. Alıştırmanın son parçası için, ağırlığı 8 olan 759 kelimenin her birinin beş konumluk 56 kümesinden geçin ve her kümeyi bir eşlem tablosunda sayın. Tablonun 42 504 anahtarı vardır ve her sayı 1'dir.
:::

::: solution exr:hgol-lean-ball
```lean
import Mathlib.Algebra.BigOperators.Group.Finset.Basic
import Mathlib.Data.Nat.Choose.Basic

/-- The ball of radius 3 in the binary words of length 23, by evaluation. -/
example : ∑ i ∈ Finset.range 4, Nat.choose 23 i = 2 ^ 11 := by decide

/-- The same sum, term by term: 1 + 23 + 253 + 1771 = 2048. -/
example : ∑ i ∈ Finset.range 4, Nat.choose 23 i = 2 ^ 11 := by
  rw [Finset.sum_range_succ, Finset.sum_range_succ, Finset.sum_range_succ,
    Finset.sum_range_one]
  rfl
```
:::
