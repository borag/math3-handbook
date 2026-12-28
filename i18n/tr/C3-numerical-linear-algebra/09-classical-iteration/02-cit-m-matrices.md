---
title: M-matrisler
source: content/C3-numerical-linear-algebra/09-classical-iteration/02-cit-m-matrices.md
source_hash: "ad032c53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

5 noktalı matrisin köşegeni pozitiftir, köşegen dışındaki elemanları $\le 0$'dır ve tersinin elemanları pozitiftir. Bu işaret bilgileri, Jacobi ve Gauss-Seidel yöntemlerinin yakınsadığını ispatlamak için yeterlidir. Her $i, j$ için $b_{ij} \ge c_{ij}$ olduğunda $B \ge C$ yazarız. $x$ vektörünün her elemanı pozitif olduğunda $x > 0$ yazarız.

## Negatif olmayan matrisler

A2'deki Perron-Frobenius teoremi (@thm:man-perron-frobenius) indirgenemez matrisler içindir. Bütün negatif olmayan matrisler için üç daha zayıf bilgiye ihtiyacımız var.

::: lemma lem:cit-nonnegative (Negatif olmayan matrisler) {lean="none: the three parts are the theorem of Perron and Frobenius for nonnegative matrices and its consequences, and Mathlib has no Perron-Frobenius theorem"}
$B \ge 0$ bir kare matris olsun.

1. $\rho(B)$, $B$'nin bir özdeğeridir ve bu özdeğere ait bir özvektör $v \ge 0$, $v \ne 0$ biçimindedir.
2. $0 \le B \le C$ ise $\rho(B) \le \rho(C)$ olur.
3. $x > 0$ ise ve bir $s$ sayısı için $Bx < sx$ ise $\rho(B) < s$ olur.
:::

::: proof
1. $E$, birlerden oluşan matris olsun. $\varepsilon > 0$ için $B + \varepsilon E$ matrisi pozitiftir, bu yüzden indirgenemezdir. Bu matrisin $\rho(B + \varepsilon E)$ için elemanlarının toplamı 1 olan bir $x_\varepsilon > 0$ özvektörü vardır. Bu vektörler kompakt bir kümede yer alır, bu yüzden $\varepsilon_j \to 0$ olan bir dizi için $x_{\varepsilon_j} \to v$ olur ve $v \ge 0$ olup elemanlarının toplamı 1'dir. Özdeğerler elemanlara sürekli olarak bağlıdır, bu yüzden $\rho(B + \varepsilon_j E) \to \rho(B)$ olur. Özdeğer denklemlerinin limiti $Bv = \rho(B) v$ denklemidir.

2. $0 \le B \le C$ olduğundan $0 \le B^{k} \le C^{k}$ elde ederiz, dolayısıyla $\lVert B^{k} \rVert_\infty \le \lVert C^{k} \rVert_\infty$ olur. Gelfand formülünde (@thm:man-gelfand) $k$-uncu kökleri alın ve $k \to \infty$ yapın.

3. $X$, elemanları $x$'in elemanları olan köşegen matris olsun. $X^{-1} B X \ge 0$ matrisinin satır toplamları $(Bx)_i / x_i < s$ olur, dolayısıyla $\lVert X^{-1} B X \rVert_\infty < s$ olur. Benzer matrisler aynı spektral yarıçapa sahiptir ve $\rho \le \lVert \cdot \rVert_\infty$ olur.
:::

## Z-matrisler ve M-matrisler

::: definition def:cit-m-matrix (M-matris)
Her $i \ne j$ için $a_{ij} \le 0$ ise gerçek bir $A$ kare matrisine **Z-matris** (Z-matrix) denir. $B \ge 0$ ve $s > \rho(B)$ olmak üzere $A = sI - B$ ise **M-matris** (M-matrix) denir.
:::

::: lean def:cit-m-matrix
:::

Her M-matris bir Z-matristir. 5 noktalı matris $4I - B$ biçimindedir. Burada $B$'nin her komşu çifti için bir 1'i vardır ve @eq:cit-jacobi-eig ile $\rho(B) = 4 \cos \pi h < 4$ olur. Dolayısıyla bu matris bir M-matristir.

::: theorem thm:cit-m-matrix (Bir M-matrisin üç biçimi) {lean="none: the proof uses the Perron-Frobenius facts of lem:cit-nonnegative, which Mathlib does not have, and they are also not stated here"}
Bir $A$ Z-matrisi için aşağıdakiler denktir.

1. $A$ bir M-matristir.
2. $A$ tersinirdir ve $A^{-1} \ge 0$ olur.
3. $Ax > 0$ olacak şekilde bir $x > 0$ vektörü vardır.
:::

::: proof
(1)'den (2) çıkar. $A = s(I - B/s)$ yazın; burada $\rho(B/s) < 1$ olur. Neumann serisi (@prop:man-neumann) $A^{-1} = s^{-1} \sum_{k \ge 0} (B/s)^{k}$ verir. Bu, negatif olmayan matrislerin bir toplamıdır.

(2)'den (3) çıkar. $e$ birlerden oluşan vektör olsun ve $x = A^{-1} e \ge 0$ alın. $x_i = 0$ ise $A^{-1} \ge 0$ matrisinin $i$. satırı sıfırdır ve bu, tersinir bir matris için olanaksızdır. Dolayısıyla $x > 0$ olur ve $Ax = e > 0$ olur.

(3)'ten (1) çıkar. $s$, $A$'nın en büyük köşegen elemanı olsun ve $B = sI - A$ alın. $A$ bir Z-matris olduğundan $B \ge 0$ olur. $Ax > 0$ koşulu $Bx < sx$ demektir ve @lem:cit-nonnegative ile $\rho(B) < s$ elde edilir.
:::

Kontrol etmesi en kolay olan, 3. maddedeki koşuldur. Köşegeni pozitif ve kesin olarak köşegen baskın bir Z-matris için birlerden oluşan vektör $Ax > 0$ verir (@exr:cit-dominant-m). 5 noktalı matris yalnızca zayıf biçimde baskındır: $A e$ vektörünün iç satırlarındaki eleman 0'dır. Elemanları $\sin(i\pi h) \sin(j\pi h)$ olan $x$ vektörü işe yarar, çünkü @prop:itm-laplacian-eigen ile bu vektör bir özvektördür ve $Ax = (8 \sin^{2}(\pi h/2)) x > 0$ olur.

Teoremin 2. maddesi bir ayrık maksimum ilkesidir: $Au = f$ ve $f \ge 0$ ise $u \ge 0$ olur. Poisson denklemi için negatif olmayan bir kaynak, negatif olmayan bir çözüm verir.

::: proposition prop:cit-five-point-m (5 noktalı matris) {lean="none: the proof needs the M-matrix test of thm:cit-m-matrix and the irreducibility of the 5-point matrix, and neither is stated here"}
$m \times m$ ızgarasının 5 noktalı matrisi bir M-matristir ve tersinin her elemanı pozitiftir.
:::

::: proof
$A = 4I - B$ ve $\rho(B) < 4$ olduğunu gördük. @thm:cit-m-matrix ispatına göre $A^{-1} = \frac{1}{4} \sum_{k} (B/4)^{k}$ olur. $(B^{k})_{ij}$ elemanı, ızgara ayrıtları boyunca $i$ noktasından $j$ noktasına uzunluğu $k$ olan yürüyüşlerin sayısıdır. Izgara bağlantılıdır, bu yüzden her $i, j$ için bir kuvvette $(B^{k})_{ij} > 0$ olur.
:::

@fig:cit-m-matrix, $m = 3$ için $A$ ve $A^{-1}$ matrislerini gösteriyor.

::: figure fig:cit-m-matrix {fig=c3-cit-m-matrix width=0.85}
$3 \times 3$ ızgarasının 5 noktalı matrisi, $n = 9$. (a) İşaret deseni: köşegende 4 (vurgulu) ve komşuların 24 elemanı için $-1$ (gri). (b) Tersin ısı haritası: her eleman pozitiftir, $3/224 \approx 0.013$ değerinden merkezdeki $3/8$ değerine kadar.
:::

Örnek olmayan durum: $\begin{pmatrix} 1 & -2 \\ -2 & 1 \end{pmatrix}$ Z-matrisi bir M-matris değildir. Tersi $\frac{1}{3} \begin{pmatrix} -1 & -2 \\ -2 & -1 \end{pmatrix}$ matrisidir ve $x > 0$ için $Ax = (x_1 - 2x_2, x_2 - 2x_1)$ vektörünün iki elemanı birden pozitif olamaz.

## A2'deki negatif olmayan matrisler {#sec:cit-link-a2 link=A2}

A2, [[irreducible-matrix|indirgenemez]] matrisler (@def:man-irreducible) için Perron-Frobenius teoremini ispatlar ve [[perron-root|Perron kökü]] için pozitif bir özvektör verir. @lem:cit-nonnegative bunun bütün negatif olmayan matrisler için limit hâlidir: özvektör sıfır elemanlar içerebilir. Lemmanın 3. maddesi, Collatz ve Wielandt sınırlarının (@cor:man-collatz-wielandt) bir yarısıdır. $B$ indirgenemez olmak üzere $sI - B$ M-matrisinin tersi, @prop:cit-five-point-m ispatındaki gibi bir argümanla pozitif elemanlara sahiptir.

::: check chk:cit-m-matrices
1. $\begin{pmatrix} 3 & -1 \\ -2 & 3 \end{pmatrix}$ bir M-matris midir? $s$, $B$ ve $\rho(B)$ değerlerini verin.
2. Bir M-matrisin köşegeni neden pozitiftir?
3. Bir M-matrisin tersinin her elemanı her zaman pozitif midir?
:::
