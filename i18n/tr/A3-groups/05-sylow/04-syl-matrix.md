---
title: Matris gruplarının Sylow alt grupları
source: content/A3-groups/05-sylow/04-syl-matrix.md
source_hash: "0f8548cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu cisimler üzerindeki genel doğrusal gruplar, açıkça yazabileceğiniz Sylow alt grupları verir. Bir $p$ asalı için $\mathbb{F}_p$, sınıfların toplamı ve çarpımıyla birlikte $\mathbb{Z}/p$ olsun. Bu bir cisimdir: aritmetik kuralları tam sayılar için geçerli olduğundan sınıflar için de geçerlidir ve sıfırdan farklı her sınıfın bir tersi vardır, çünkü sıfırdan farklı her sınıf $U(p)$ içinde yer alır (@def:grp-units-mod-n). A1'deki $\mathbb{F}_2$ cismi $p = 2$ durumudur. $\mathbb{F}_p$ üzerinde doğrusal cebir, $\mathbb{R}$ üzerindeki gibi işler: bir matris ancak ve ancak sütunları doğrusal bağımsız ise tersinirdir (@thm:invertible-matrix, aynı ispatla) ve $\mathbb{F}_p^n$ uzayında $p^n$ vektör vardır.

## GL_n(F_p) grubunun mertebesi

::: proposition prop:syl-gl-order (Genel doğrusal grubun mertebesi)
$p$ asalı ve $n \geq 1$ için,
$$ |\mathrm{GL}_n(\mathbb{F}_p)| = (p^n - 1)(p^n - p)(p^n - p^2) \cdots (p^n - p^{n-1}) . $$ {#eq:syl-gl-order}
:::

::: proof
Bir matris ancak ve ancak $n$ sütunu doğrusal bağımsız ise tersinirdir. Sütunları birer birer seçmenin yollarını sayarız. İlk $i$ sütunun $\mathbf{v}_1, \dots, \mathbf{v}_i$ bağımsız olduğunu varsayalım. O zaman $c_1 \mathbf{v}_1 + \dots + c_i \mathbf{v}_i$ bileşimleri, farklı ağırlıklar için farklıdır. Bu yüzden bunların germesinde tam olarak $p^i$ vektör vardır. $\mathbf{v}_1, \dots, \mathbf{v}_{i+1}$ sütunları ancak ve ancak $\mathbf{v}_{i+1}$ bu germenin dışında kalıyorsa bağımsızdır. Demek ki 0'dan $n - 1$'e kadar her $i$ için $i + 1$. sütun için $p^n - p^i$ seçenek vardır.
:::

::: lean prop:syl-gl-order
:::

Örneğin Bölüm 1'deki gibi $|\mathrm{GL}_2(\mathbb{F}_2)| = 3 \cdot 2 = 6$ olur; ayrıca şu eşitlikler geçerlidir:
$$ |\mathrm{GL}_2(\mathbb{F}_3)| = 8 \cdot 6 = 48, \qquad |\mathrm{GL}_3(\mathbb{F}_2)| = 7 \cdot 6 \cdot 4 = 168, \qquad |\mathrm{GL}_2(\mathbb{F}_5)| = 24 \cdot 20 = 480 . $$

Her terimde $p^i$ çarpanını dışarı alın: $p^n - p^i = p^i (p^{n-i} - 1)$. İkinci çarpan $p$'nin katı değildir, bu yüzden $|\mathrm{GL}_n(\mathbb{F}_p)|$ sayısını bölen en büyük $p$ kuvveti şudur:
$$ p^{0 + 1 + \dots + (n - 1)} = p^{n(n-1)/2} . $$
Bu, bir Sylow $p$-alt grubunun mertebesidir. Bu kadar elemanlı bir alt grup arayın: $n \times n$ bir matrisin köşegeninin üstünde $n(n-1)/2$ eleman vardır.

## Birim üçgensel grup

::: definition def:syl-unitriangular (Birim üçgensel matrisler)
Köşegenin altındaki elemanları 0 ve köşegen üzerindeki elemanları 1 olan $n \times n$ matrise birim üst üçgensel matris denir. Bir $\mathbb{F}$ cismi üzerindeki birim üst üçgensel $n \times n$ matrislerin matris çarpımıyla oluşturduğu kümeye **birim üçgensel grup** (unitriangular group) $U_n(\mathbb{F})$ denir.
:::

::: lean def:syl-unitriangular
:::

::: proposition prop:syl-unitriangular ($\mathrm{GL}_n$ grubunun bir Sylow alt grubu)
$U_n(\mathbb{F})$, $\mathrm{GL}_n(\mathbb{F})$ grubunun bir alt grubudur. $\mathbb{F}_p$ üzerinde $p^{n(n-1)/2}$ elemanı vardır, bu yüzden $\mathrm{GL}_n(\mathbb{F}_p)$ grubunun bir Sylow $p$-alt grubudur.
:::

::: proof
$A$ ve $B$ birim üst üçgensel olsun. $(AB)_{ij} = \sum_l a_{il} b_{lj}$ elemanının sıfırdan farklı bir terimi yalnızca $i \leq l \leq j$ olduğunda vardır. Bu yüzden $i > j$ iken bu eleman 0'dır, $i = j$ iken $a_{ii} b_{ii} = 1$ olur. Dolayısıyla $AB$ birim üst üçgenseldir. $A = I + N$ yazın; burada $N$'nin köşegen üzerindeki ve altındaki elemanları sıfırdır. Terimlerin aynı sayımıyla, $l \geq i + j$ değilse $(N^j)_{il}$ elemanı 0'dır, bu yüzden $N^n = 0$ olur. Dolayısıyla
$$ (I + N)(I - N + N^2 - \dots + (-1)^{n-1} N^{n-1}) = I + (-1)^{n-1} N^n = I , $$
yani $A$ tersinirdir ve tersi olan $I - N + N^2 - \dots + (-1)^{n-1} N^{n-1}$ birim üst üçgenseldir. Demek ki $U_n(\mathbb{F})$ bir alt gruptur. $\mathbb{F}_p$ üzerinde, köşegenin üstündeki $n(n-1)/2$ elemanın her biri $p$ değer alır.
:::

@thm:syl-second ile $\mathrm{GL}_n(\mathbb{F}_p)$ grubunun her Sylow $p$-alt grubu, $g U_n(\mathbb{F}_p) g^{-1}$ biçiminde bir eşleniktir. A1'in diliyle bu, $g$'nin sütunlarının verdiği tabanda birim üçgensel olan matrislerin kümesidir.

$n = 3$ ve $p = 3$ için $U_3(\mathbb{F}_3)$ grubunun 27 elemanı
$$ M(a, b, c) = \begin{bmatrix} 1 & a & c \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix} , \qquad a, b, c \in \mathbb{F}_3 , $$
biçimindedir ve bunları 3'e 3'e 3'lük bir kutunun noktaları olarak çizebilirsiniz (@fig:syl-heisenberg). Bu, @exr:act-heisenberg alıştırmasındaki gruptur. Merkezi, üç $M(0, 0, c)$ matrisinin kümesidir.

::: figure fig:syl-heisenberg {fig=a3-syl-heisenberg width=0.55}
$U_3(\mathbb{F}_3)$ grubunun 27 $M(a, b, c)$ matrisi, bir kutunun noktaları olarak. $a = b = 0$ düşey doğrusu üzerindeki üç büyük nokta merkezi oluşturur. $U_3(\mathbb{F}_3)$, mertebesi $26 \cdot 24 \cdot 18 = 11232 = 27 \cdot 416$ olan $\mathrm{GL}_3(\mathbb{F}_3)$ grubunun bir Sylow 3-alt grubudur.
:::

::: example ex:syl-gl-counts (Matris gruplarının Sylow alt gruplarını saymak)
1. $\mathrm{GL}_2(\mathbb{F}_3)$ grubunun mertebesi $48 = 16 \cdot 3$'tür ve $U_2(\mathbb{F}_3)$, $\begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$ matrislerinden oluşan, mertebesi 3 olan alt gruptur. Bu matrisler, $(1, 0)$ noktasından geçen doğrunun her vektörünü sabit tutar. Bir Sylow 3-alt grubu $gU_2g^{-1}$, $g$'nin ilk sütunundan geçen doğrunun vektörlerini sabit tutar ve farklı doğrular farklı alt gruplar verir. $\mathbb{F}_3^2$ uzayında orijinden geçen $8/2 = 4$ doğru vardır, yani $n_3 = 4$. Gerçekten de $4$ sayısı 16'yı böler ve $4 \equiv 1 \pmod 3$.
2. $\mathrm{GL}_3(\mathbb{F}_2)$ grubunun mertebesi $168 = 8 \cdot 3 \cdot 7$'dir. @sec:syl-conjugacy kısmındaki program, bu grubun $\mathbb{F}_2^3$ uzayının 7 sıfırdan farklı vektörü üzerindeki etkisine uygulandığında $n_2 = 21$, $n_3 = 28$ ve $n_7 = 8$ bulur. Bunları @thm:syl-third ile kontrol edin: $21$ sayısı 21'i böler ve tek sayıdır, $28$ sayısı 56'yı böler ve $28 \equiv 1 \pmod 3$, $8$ sayısı 24'ü böler ve $8 \equiv 1 \pmod 7$.
:::

İkinci örnekteki $n_7$ sayısı mertebesi 7 olan $8 \cdot 6 = 48$ eleman verir, çünkü mertebesi 7 olan iki alt grup yalnızca $e$ elemanında kesişir. @sec:syl-not-simple bu türden sayımları kullanır.

::: check chk:syl-matrix
1. $|\mathrm{GL}_2(\mathbb{F}_7)|$ sayısını ve Sylow 7-alt gruplarının mertebesini bulun.
2. $U_2(\mathbb{F}_p)$ grubunun $\mathbb{Z}/p$ ile izomorf olduğunu gösterin.
3. $\mathrm{GL}_4(\mathbb{F}_2)$ grubunun bir Sylow 2-alt grubunun mertebesi kaçtır?
:::
