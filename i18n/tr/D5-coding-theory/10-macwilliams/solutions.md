---
title: "Çözümler"
source: content/D5-coding-theory/10-macwilliams/solutions.md
source_hash: "5f3fe7b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:macw-opening
1. Kelimeler $000, 110, 101, 011$'dir, dolayısıyla $W = x^3 + 3xy^2$.
2. Yalnızca $\{0\}$ için. $0 < p < 1$ iken sıfırdan farklı her kod kelimesi pozitif bir olasılıkla hata olarak ortaya çıkar.
3. Ağırlığı $i \ge d$ olan sıfırdan farklı bir kod kelimesi $p^i (1 - p)^{n-i} \le p^d$ olasılıkla hatadır ve bunlardan $|C| - 1$ tane vardır.
:::

::: answer chk:macw-characters
1. $\chi(4) = \omega^{8} = \omega^3$. $\mathbb{F}_5$'te $2x = 1$'den $x = 3$ elde ederiz.
2. 8 tane vardır ve $p = 2$ olduğu için bütün değerler 1 ya da $-1$'dir.
3. 110 kelimesi dual koddadır, dolayısıyla toplam 2'dir. 100 için toplam $1 - 1 = 0$'dır.
:::

::: answer chk:macw-identity
1. $W_{C^{\perp}} = \frac{1}{2}((x + y)^n + (x - y)^n)$. Bunlar $(x + y)^n$'nin, $y$'nin üssü çift sayı olan terimleridir, dolayısıyla $C^{\perp}$ ağırlığı çift sayı olan bütün kelimelerin kodudur.
2. $W_C = (x^2 + y^2)^2$'dir ve özdeşlik $\frac{1}{4}(2x^2 + 2y^2)^2$, yani aynı polinomu verir. Burada $C$ öz-dual olmak zorundadır: $\operatorname{wt}(a) = 2$ olmak üzere $\{0000, a, a + 1111, 1111\}$'dir ve bu kelimelerin bütün çarpımları 0'dır.
3. @prop:macw-code-sum önermesinde: $v \notin C^{\perp}$ için $u \cdot v$ çarpımları bütün değerleri eşit sayıda alır.
:::

::: answer chk:macw-krawtchouk
1. Hayır. $K_1(0) = 4$ ve $K_1(3) = -2$'dir, dolayısıyla $A'_1 = (4 - 6)/4$ negatiftir.
2. $i = n/2$ için. Demek ki $A'_1 = K_1(0)/2 = n/2$. Bunlar, $u$'nun 0 olduğu $n/2$ konumdaki, ağırlığı 1 olan kelimelerdir.
3. Burada $d = 3$'tür, dolayısıyla $A_3 = 4(q - 1)$ ve $A_4 = (q^2 - 1) - 4(q - 1) = (q - 1)(q - 3)$.
:::

::: answer chk:macw-gleason
1. Burada $m = 0$'dır, dolayısıyla $W = \varphi^2$.
2. $d \le 4 \cdot 1 + 4 = 8$.
3. $W = x^2 + y^2$'dir ve $\tau$ onu $x^2 - y^2$'ye dönüştürür. $\sigma$ değişken değişimi onu değiştirmez.
:::

::: answer chk:macw-lp
1. Üç ikilinin uzaklıkları 1, 2 ve 1'dir. Her ikili iki kez sayılır, dolayısıyla dağılım $(1, \frac{4}{3}, \frac{2}{3}, 0)$'dır.
2. @ex:macw-plotkin örneğindeki gibi $\beta = 1 + K_1/(2d - n)$. 0'daki değeri $1 + n/(2d - n)$'dir.
3. Henüz hiçbir şeyi, çünkü bir sertifika için $\beta_k \ge 0$ gerekir. Önce kesin kesirlerle doğru bir $\beta$ bulmak gerekir.
:::

## Alıştırmalar

::: solution exr:macw-repetition
$\mathbb{F}_2$ üzerinde $W = x^3 + y^3$'tür. Dual kodunki $\frac{1}{2}((x + y)^3 + (x - y)^3) = x^3 + 3xy^2$'dir ve kelimeleri $000, 110, 101, 011$'dir. $\mathbb{F}_3$ üzerinde $W = x^3 + 2y^3$'tür. Dual kodunki $\frac{1}{3}((x + 2y)^3 + 2(x - y)^3) = x^3 + 6xy^2 + 2y^3$'tür.
:::

::: solution exr:macw-even-four
Ağırlığı 2 olan 6 kelime ve ağırlığı 4 olan bir kelime vardır, dolayısıyla $P_{\mathrm{ud}} = 6p^2(1 - p)^2 + p^4$. $p = 1/2$ için bu $7/16$'dır.
:::

::: solution exr:macw-k2
Burada $K_2(X) = \frac{1}{2}((4 - 2X)^2 - 4)$'tür ve değerleri $6, 0, -2, 0, 6$'dır. Kod için $A_0 = A_4 = 1$'dir, dolayısıyla $A'_2 = (6 + 6)/2 = 6$.
:::

::: solution exr:macw-undetected-dual
$C^{\perp}$ kodu için özdeşlik $W_C(x, y) = |C^{\perp}|^{-1} W_{C^{\perp}}(x + y, x - y)$'dir. $x = 1 - p$ ve $y = p$ koyun; böylece $x + y = 1$ ve $x - y = 1 - 2p$ olur. O zaman @eq:macw-undetected formülü verir.

Hamming kodunun duali, ağırlığı 64 olan 127 kelimesi bulunan simpleks kodudur. Demek ki
$$ P_{\mathrm{ud}} = \frac{1 + 127(1 - 2p)^{64}}{128} - (1 - p)^{127} . $$
$p = 0.001$ için bu, yaklaşık $2.43 \cdot 10^{-6}$'dır. Bir blok yaklaşık $0.119$ olasılıkla yanlış ulaşır.
:::

::: solution exr:macw-dual-sum
$\operatorname{Tr}(ax) = \operatorname{Tr}(xa)$ olduğu için $\chi_a(x) = \chi_x(a)$'dır. Demek ki toplam $\sum_a \chi_x(a)$'dır ve @prop:macw-character-sum, $\chi_x$ aşikârsa, yani $x = 0$ ise, $q$ verir. Değilse toplam 0'dır.
:::

::: solution exr:macw-coset
$f(w) = x^{n - \operatorname{wt}(w)} y^{\operatorname{wt}(w)}$ olsun ve $S = \sum_{v \in C^{\perp}} \sum_w (-1)^{b \cdot v} (-1)^{v \cdot w} f(w)$'yu iki yoldan hesaplayın. $C^{\perp}$ kodu için @prop:macw-code-sum gereğince $(-1)^{v \cdot (b + w)}$'nun $v$ üzerinden toplamı $b + w \in C$ ise $|C^{\perp}|$, değilse 0'dır. Demek ki $S$, sol tarafın $|C^{\perp}|$ katıdır. $w$ üzerinden toplamı @eq:macw-word-transform verir ve bu, $S$'yi sağ taraftaki toplam yapar.
:::

::: solution exr:macw-symmetry
$i = n$ için @eq:macw-generating eşitliğinin sağ tarafı $(1 - z)^n$'dir, bu da $K_k(n)$'yi verir. $q = 2$ için $n - i$'ye karşılık gelen sağ taraf $(1 + z)^i (1 - z)^{n-i}$'dir. Bu, $i$'ye karşılık gelen sağ taraftır, yalnızca $z$ yerine $-z$ vardır.

$C$, $11\dots1$'i içeriyorsa bu kelimeyi eklemek $A_i = A_{n-i}$ olduğunu gösterir. Demek ki $\sum_i A_i K_k(i) = \sum_i A_i K_k(n - i) = (-1)^k \sum_i A_i K_k(i)$. Tek sayı olan $k$ için toplam 0'dır ve $A'_k = 0$'dır.
:::

::: solution exr:macw-lean
```lean
import Mathlib.Algebra.Group.AddChar
import Mathlib.Analysis.Complex.Basic

theorem sum_character {F : Type*} [Field F] [Fintype F]
    (ψ : AddChar F ℂ) (h : ψ ≠ 0) : ∑ x, ψ x = 0 :=
  AddChar.sum_eq_zero_iff_ne_zero.2 h
```

Mathlib toplamsal karakterlerin grubunu toplamayla yazar, dolayısıyla etkisiz elemanı olan aşikâr karakter 0'dır.
:::

::: solution exr:macw-mds-length
$k \ge 2$ olduğu için $d + 1 = n - k + 2 \le n$'dir. @eq:macw-mds gereğince
$$ A_{d+1} = \binom{n}{d+1} \bigl( (q^2 - 1) - (d + 1)(q - 1) \bigr) = \binom{n}{d+1} (q - 1)(q - d) . $$
Hiçbir $A_i$ negatif değildir, dolayısıyla $d \le q$'dur. $d = n - k + 1$ ile bu, $n \le q + k - 1$ demektir.

Dual kod, boyutu $n - k$ olan bir MDS kodudur (@prop:cbd-mds-dual). $n - k \ge 2$ ise aynı sonuç $n \le q + (n - k) - 1$, yani $k \le q - 1$ verir.
:::

::: solution exr:macw-constant-weight
$M = |C|$ ve $N = (q - 1)n$ diyelim. Burada $A'_1 = A'_2 = 0$'dır, dolayısıyla @eq:macw-power-moments şunu verir:
$$ w(M - 1) = \frac{MN}{q} , \qquad w^2 (M - 1) = \frac{MN(N + 1)}{q^2} . $$
İkinci denklemi birinciye bölün: $w = (N + 1)/q$. Bunu birincide yerine koyun: $(N + 1)(M - 1) = MN$, dolayısıyla $M = N + 1$.

$M = q^r$ olsun. $C^{\perp}$'in bir denetim matrisinin $r$ satırı ve $n = (q^r - 1)/(q - 1)$ sütunu vardır. En küçük uzaklık en az 3 olduğu için hiçbir sütun bir başkasının katı değildir. Demek ki $\mathbb{F}_q^r$'de 0'dan geçen her doğru için tek bir sütun vardır ve $C^{\perp}$ bir Hamming kodudur.
:::

::: solution exr:macw-ternary
@thm:macw-mallows-sloane teoreminin ispatını izleyin. $v \in \{0, 1, 2\}$ ile $N = n/4 = 3m + v$ olsun ve $d > 3m + 3$, dolayısıyla $d \ge 3m + 6$ olduğunu varsayın. $x = 1$, $z = y^3$, $f = 1 + 8z$ ve $h = z(1 - z)^3/f^3$ koyun. O zaman $W_C = f^N \sum_{j \le m} c_j h^j = 1 + O(z^{m+2})$'dir, dolayısıyla $f^{-N}$'de $h^{m+1}$'in katsayısı 0'dır. $\phi = f^3 (1 - z)^{-3}$ ile Lagrange tersinmesi gereğince bu katsayı şudur:
$$ -\frac{N}{m + 1} [z^m] \, 8 f^{2-v} (1 - z)^{-3m-3} . $$
Çarpanların hiçbir katsayısı negatif değildir ve sonuncuda $z^m$'nin katsayısı pozitiftir. Demek ki sayı negatiftir, bu da bir çelişkidir. $\mathcal{G}_{12}$ kodu için $n = 12$ ve $d = 6$'dır, dolayısıyla eşitliği sağlar.
:::

::: solution exr:macw-half
$n = 2d$ için $K_1 = 2(d - X)$ ve $K_2 = \frac{1}{2}((2d - 2X)^2 - 2d) = 2(X - d)^2 - d$'dir. Demek ki
$$ \beta = 2(d - X) + \tfrac{2}{d} (X - d)^2 = \tfrac{2}{d} (X - d)(X - 2d) . $$
Bu, $d \le X \le 2d$ için en çok 0'dır ve $\beta_1 = 1$ ve $\beta_2 = 1/d$ sayıları pozitiftir. Demek ki @thm:macw-lp $A_2(2d, d) \le \beta(0) = 4d$ verir. $d = 4$ için $[8, 4, 4]$ genişletilmiş Hamming kodunun $16 = 4d$ kelimesi vardır.
:::

::: solution exr:macw-golay-punctured
1. $\mathcal{G}_{24}$'ün son harfini silmek $\mathcal{G}_{23}$'ü verir. Demek ki ancak ve ancak $(x, 0)$, $\mathcal{G}_{24}$'e ortogonalse, yani $(x, 0) \in \mathcal{G}_{24}$ ise $x \in \mathcal{G}_{23}^{\perp}$ olur. Sıfırdan farklı her ağırlık 8, 12 ve 16 sayılarından biridir ve sıfırdan farklı $2^{11} - 1 = 2047$ kelime vardır. $\mathcal{G}_{23}$ dual kodunun ağırlığı 1 ya da 2 olan kelimesi yoktur. $n = 23$ için $K_1$ ve $K_2$ ile bu şunu verir:
$$ \begin{aligned} A_8 + A_{12} + A_{16} &= 2047 , \\ 23 + 7A_8 - A_{12} - 9A_{16} &= 0 , \\ 253 + 13A_8 - 11A_{12} + 29A_{16} &= 0 . \end{aligned} $$
Çözüm $A_8 = 506$, $A_{12} = 1288$ ve $A_{16} = 253$'tür.

2. $(x, 0) \in \mathcal{G}_{24}$ ise $x \in \mathcal{G}_{23}$'tür. Demek ki $\mathcal{G}_{23}$, madde 1'deki $2^{11}$ kelimeyi içerir. Ağırlığı tek sayı olan $11\dots1$'i de içerir, dolayısıyla bunların tümleyenlerini de içerir. Bunlar $2^{12}$ kelimenin hepsidir. $0, 7, 8, 11, 12, 15, 16, 23$ ağırlıkları $1, 253, 506, 1288, 1288, 506, 253, 1$ kez ortaya çıkar.

3. Aynı yolla $\mathcal{G}_{11}^{\perp}$'in, ağırlıkları 0, 6 ve 9 olan $3^5$ kelimesi vardır. Burada $A_6 + A_9 = 242$ ve $22 + 4A_6 - 5A_9 = 0$'dır, dolayısıyla $A_6 = 132$ ve $A_9 = 110$. Dönüşüm $\mathcal{G}_{11}$'i verir: $0, 5, 6, 8, 9, 11$ ağırlıkları $1, 132, 132, 330, 110, 24$ kez ortaya çıkar.
:::

::: solution exr:macw-lloyd
1. $\mathbb{F}_q^n$ kodu için @prop:macw-code-sum gereğince $\chi(v \cdot w)$'nun bütün $w$'ler üzerinden toplamı 0'dır. $C$ mükemmel olduğu için her $w$, tek bir $c \in C$ ve ağırlığı en çok $t$ olan tek bir $e$ ile $c + e$'dir. $\chi(v \cdot c) = 1$ olduğu için @eq:macw-sphere-sum şunu verir:
$$ 0 = \sum_{c \in C} \; \sum_{\operatorname{wt}(e) \le t} \chi(v \cdot (c + e)) = |C| \, L_t(\operatorname{wt}(v)) . $$

2. $L_t$ polinomunun derecesi $t$'dir, dolayısıyla en çok $t$ sıfırı vardır. $[90, 78, 5]$ kodu için yarıçapı 2 olan yuvarlarda $1 + 90 + 4005 = 2^{12}$ kelime vardır, dolayısıyla kod mükemmel olurdu. Ama $L_2(X) = 2(X^2 - 91X + 2048)$'dir ve $91^2 - 4 \cdot 2048 = 89$ bir kare değildir. Demek ki $L_2$'nin tam sayı sıfırı yoktur, oysa $C^{\perp}$'in sıfırdan farklı kelimeleri vardır.
:::

::: solution exr:macw-compute
Programımız (`weights` paketindeki @alg:macw-lp) şu tam kısımları verir.

| $d$ | $n$ | $n$, $n + 1$, $\dots$ için sınırın tam kısmı |
|:--|:--|:--|
| 4 | 4-24 | 2, 2, 4, 8, 16, 25, 42, 85, 170, 292, 512, 1024, 2048, 3640, 6553, 13 107, 26 214, 47 662, 87 381, 174 762, 349 525 |
| 6 | 6-24 | 2, 2, 3, 4, 6, 12, 24, 40, 64, 128, 256, 425, 682, 1289, 2373, 4443, 7723, 13 775, 24 107 |
| 8 | 8-24 | 2, 2, 2, 3, 4, 5, 8, 16, 32, 50, 81, 145, 290, 571, 1024, 2048, 4096 |

$d = 4$ ve $n \le 9$ için yalnızca $n = 9$, 20 yerine 25 ile, @fig:cbd-opening içindekinden farklıdır. Brouwer'ın tablosu $n = 6$'da başlar. Orada sınır şu durumlarda en iyi üst sınıra eşittir: $d = 4$ ve $n = 6, 7, 8, 14, 15, 16$ için, $d = 6$ ve $n = 6, 7, 9, 10, 11, 12, 14, 15, 16$ için ve $d = 8$ ve $n = 8, 9, 10, 12, 14, 15, 16, 22, 23, 24$ için.
:::

::: hint exr:macw-paper
Madde 1 için: $C_T$, $C$ ile $T$ üzerinde 0 olan bütün kelimelerin uzayının kesişimidir. $(U \cap V)^{\perp} = U^{\perp} + V^{\perp}$ eşitliğini ve boyutları kullanın. Madde 2 için: $|C_T|$ ve $|D_T|$'yi $r$ elemanlı bütün $T$'ler üzerinden toplayın. Ağırlığı $i$ olan bir kelime $\binom{n-i}{r}$ tane $T$ kümesi için $C_T$'dedir. Madde 3 için: $t^r$ ile çarpın ve $r$ üzerinden toplayın. Sol taraf $W_C(1 + t, 1)$, sağ taraf $|C^{\perp}|^{-1} W_{C^{\perp}}(q + t, t)$ olur. Bu, $C^{\perp}$ kodu için $y = 1$'deki özdeşliktir.
:::
