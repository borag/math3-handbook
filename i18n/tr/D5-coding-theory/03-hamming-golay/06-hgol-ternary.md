---
title: "Üçlü Golay kodu"
source: content/D5-coding-theory/03-hamming-golay/06-hgol-ternary.md
source_hash: "58128fc1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkinci istisnai sayım, üç harfli alfabe üzerindedir:
$$ V_3(11, 2) = 1 + 11 \cdot 2 + 55 \cdot 4 = 1 + 22 + 220 = 243 = 3^5 . $$ {#eq:hgol-ball-11}
Demek ki $d = 5$ olan $3^6$ kod kelimesi $\mathbb{F}_3^{11}$'i doldururdu. Kuruluşun adımları ikili durumdakilerle aynıdır.

## 5 modülündeki karelerden bir matris

5 modülünde sıfırdan farklı kareler 1 ve 4'tür. Kalanlara $\chi(0) = 0$, $\chi(1) = \chi(4) = 1$ ve $\chi(2) = \chi(3) = -1$ işaretlerini verin. $S$, satırları ve sütunları $0, \dots, 5$ diye numaralanmış $6 \times 6$ matris olsun; $s_{00} = 0$ ve $i, j \ge 1$ için $s_{0j} = s_{i0} = 1$ ve $s_{ij} = \chi(j - i)$'dir. $\mathbb{F}_3$'te $-1 = 2$'dir, dolayısıyla
$$ S = \begin{bmatrix} 0 & 1 & 1 & 1 & 1 & 1 \\ 1 & 0 & 1 & 2 & 2 & 1 \\ 1 & 1 & 0 & 1 & 2 & 2 \\ 1 & 2 & 1 & 0 & 1 & 2 \\ 1 & 2 & 2 & 1 & 0 & 1 \\ 1 & 1 & 2 & 2 & 1 & 0 \end{bmatrix} . $$ {#eq:hgol-ternary-matrix}

::: definition def:hgol-ternary-golay (Üçlü Golay kodları)
$\mathbb{F}_3$ üzerinde üreteç matrisi $[\, I_6 \mid S \,]$ olan koda **genişletilmiş üçlü Golay kodu** (extended ternary Golay code) denir ve bu kod $\mathcal{G}_{12}$ ile gösterilir. $\mathcal{G}_{12}$'nin 12. konumda delinmiş kodu olan $\mathcal{G}_{11}$'e **üçlü Golay kodu** (ternary Golay code) denir.
:::

::: lean def:hgol-ternary-golay
:::

::: proposition prop:hgol-ternary-self-dual (Genişletilmiş üçlü Golay kodu öz-dualdir)
$S$ matrisi simetriktir ve $\mathbb{F}_3$ üzerinde $S S^{\mathsf T} = -I_6$'dır. $\mathcal{G}_{12}$ kodu bir öz-dual $[12, 6]_3$ kodudur ve bütün ağırlıkları 3'e bölünür.
:::

::: proof
Matris simetriktir, çünkü 5 modülünde her $a$ için $\chi(-a) = \chi(a)$'dır.

Satırların çarpımlarını $0, 1, -1$ elemanlarıyla, tam sayı olarak hesaplayın. Her satırın sıfırdan farklı beş elemanı vardır, dolayısıyla kendisiyle çarpımı 5'tir. 0 numaralı satırın bir $i \ge 1$ satırıyla çarpımı $\chi(0) + \dots + \chi(4) = 0$'dır. $i, i' \ge 1$ olan iki $i \ne i'$ satırı için birinci sütun 1 verir. Geri kalanı, $a = i - i'$ olmak üzere $\sum_x \chi(x) \chi(x + a)$ verir. $\chi(0), \dots, \chi(4)$ değerleri $0, 1, -1, -1, 1$'dir. $a = 1$ için toplam $0 - 1 + 1 - 1 + 0 = -1$'dir. $a = 2$ için $0 - 1 - 1 + 0 + 1 = -1$'dir. $a = 4$ ve $a = 3$ için toplamlar, $x \mapsto x - a$ gereğince, bunlarla aynıdır. Demek ki satırların çarpımı $1 - 1 = 0$'dır. Hepsi birlikte $S S^{\mathsf T} = 5 I$ verir ve $\mathbb{F}_3$'te $5 = -1$'dir.

Demek ki $G = [\, I \mid S \,]$ üreteç matrisi için $G G^{\mathsf T} = I + S S^{\mathsf T} = 0$ ve $k = 6 = 12/2$'dir. Kod öz-dualdir. Sıfırdan farklı her harfin $\mathbb{F}_3$'teki karesi 1'dir, dolayısıyla $c \cdot c$, 3 modülünde $\operatorname{wt}(c)$'dir. Bu 0'dır, dolayısıyla 3, ağırlığı böler.
:::

::: lean prop:hgol-ternary-self-dual
:::

## 6 ve 5 uzaklıkları

::: theorem thm:hgol-ternary-perfect (Üçlü Golay kodları)
$\mathcal{G}_{12}$ bir $[12, 6, 6]_3$ kodudur. $\mathcal{G}_{11}$ bir $[11, 6, 5]_3$ kodudur ve 2 yarıçapıyla mükemmeldir.
:::

::: proof
$\mathcal{G}_{12}$'nin bütün ağırlıkları 3'e bölünür ve $G$'nin her satırının ağırlığı $1 + 5 = 6$'dır. Demek ki 3 ağırlığını dışlamalıyız. $S S^{\mathsf T} = -I$ ve $S$ simetrik olduğu için $-S \, [\, I \mid S \,] = [\, -S \mid I \,]$ olur ve $-S$ tersinirdir. Demek ki kod kelimeleri $(u, uS)$ kelimeleri, aynı zamanda da $(-vS, v)$ kelimeleridir. $c = (u, v)$ ağırlığı 3 olan bir kod kelimesi olsun.

- $\operatorname{wt}(u) = 0$, $v = uS = 0$ ve $c = 0$ verir.
- $\operatorname{wt}(u) = 1$ ise $c$, $[\, I \mid S \,]$'nin bir satırının sıfırdan farklı bir katıdır ve ağırlığı 6'dır.
- $\operatorname{wt}(u) = 2$, $\operatorname{wt}(v) = 1$ verir; dolayısıyla $c$, $[\, -S \mid I \,]$'nın bir satırının sıfırdan farklı bir katıdır ve ağırlığı 6'dır.
- $\operatorname{wt}(u) = 3$, $v = 0$ verir; dolayısıyla $u = -vS = 0$ ve $c = 0$'dır.

Her durum bir çelişkidir, dolayısıyla $d = 6$'dır. $G$'nin birinci satırı olan $(1, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1)$'in ağırlığı 6'dır ve bu satır 12. konumda sıfırdan farklıdır. Demek ki @prop:hgol-modify gereğince $\mathcal{G}_{11}$ bir $[11, 6, 5]_3$ kodudur. @eq:hgol-ball-11 gereğince $3^6 \cdot V_3(11, 2) = 3^6 \cdot 3^5 = 3^{11}$'dir; bu, $t = 2$ ile @eq:hgol-perfect-count eşitliğidir.
:::

::: lean thm:hgol-ternary-perfect
:::

## Ağırlıklar

@alg:hgol-weights, $p = 3$ ile her iki kodun $3^6 = 729$ kelimesinin hepsinden geçer. Sayılar burada programın sonucudur ve Bölüm 10 onları ispatlar.

| ağırlık | 0 | 5 | 6 | 8 | 9 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathcal{G}_{12}$ | 1 | | 264 | | 440 | | 24 |
| $\mathcal{G}_{11}$ | 1 | 132 | 132 | 330 | 110 | 24 | |

::: example ex:hgol-ternary-extend (6 uzaklığını veren denetim)
$\mathcal{G}_{12}$'nin bir kelimesinin son harfi öteki on bir harfle belirlenir, dolayısıyla $\mathcal{G}_{12}$, $\mathcal{G}_{11}$'e bir denetim harfi ekler. Bu harf $-(c_1 + \dots + c_{11})$ değildir. Program $\mathcal{G}_{11}$'i bu düz toplamla genişletir ve sonucun, ağırlığı 5 olan 30 kelimesi vardır. Demek ki burada, @pit:hgol-extend-q tuzağındaki gibi, $\widehat{d} = d = 5$'tir. $\mathcal{G}_{12}$'nin denetimi, örneğin, kendi birinci satırıdır: $c_1 + c_8 + c_9 + c_{10} + c_{11} + c_{12} = 0$.
:::

::: pitfall pit:hgol-signs (İşaretler önemlidir)
$\mathbb{F}_3$ üzerinde $S$'nin 2 olan elemanlarının yerine 1 konamaz. @eq:hgol-ternary-matrix matrisinin 2 olan bütün elemanları 1 olursa, 0 ve 1 numaralı satırların çarpımı $4 = 1$ olur ve kod öz-dual değildir.
:::

::: check chk:hgol-ternary
1. @eq:hgol-ternary-matrix matrisinin 1 ve 2 numaralı satırlarının çarpımının $\mathbb{F}_3$'te 0 olduğunu elle kontrol edin.
2. $[\, I_6 \mid S \,]$'nin ilk iki satırının toplamının ağırlığını bulun.
3. $\mathcal{G}_{11}$'in kaç sendromu vardır ve bunlar ağırlığı 1 olan ve ağırlığı 2 olan kaçar hatayı adlandırır?
:::
