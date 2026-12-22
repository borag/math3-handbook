---
title: "Üçgen matrislerin parantezleri"
source: content/A9-lie-algebras/03-nilpotent-solvable/01-nsol-opening.md
source_hash: "1fcd57f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm boyunca $k$ bir cisim, her Lie cebiri $k$ üzerinde sonlu boyutlu bir Lie cebiri ve $V$, $k$ üzerinde sonlu boyutlu bir vektör uzayıdır. $i$ satırında ve $j$ sütununda $1$, başka her yerde $0$ olan matris için $E_{ij}$ yazarız. Bölüm 1'deki gibi $\mathfrak{b}_n$ üst üçgen $n \times n$ matrislerin, $\mathfrak{n}_n$ ise kesin üst üçgen olanların Lie cebiridir; dolayısıyla $\dim \mathfrak{b}_n = n(n + 1)/2$ ve $\dim \mathfrak{n}_n = n(n - 1)/2$'dir.

$\mathbb{Q}$ üzerinde $\mathfrak{b}_3$'ün iki matrisiyle başlayın:

$$
x = \begin{pmatrix} 1 & 2 & 0 \\ 0 & 3 & 4 \\ 0 & 0 & 5 \end{pmatrix}, \qquad y = \begin{pmatrix} 2 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad [x, y] = xy - yx = \begin{pmatrix} 0 & -2 & -4 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}.
$$

$xy$'nin de $yx$'in de köşegeni $(2, 3, 5)$'tir, dolayısıyla parantezde köşegenler birbirini götürür. Bu, bütün üst üçgen matrisler için geçerlidir: $xy$'nin ve $yx$'in $(i, i)$ elemanı $x_{ii} y_{ii}$'dir.

$E_{ij} E_{kl}$, $j = k$ iken $E_{il}$, değilse $0$ olduğundan

$$
[E_{ij}, E_{kl}] = \delta_{jk} E_{il} - \delta_{li} E_{kj},
$$

olur; burada $\delta_{jk}$, $j = k$ için $1$, değilse $0$'dır. $j - i$ sayısına $E_{ij}$'nin düzeyi deyin; böylece köşegenin düzeyi $0$'dır ve kesin üst üçgen birimlerin düzeyi en az $1$'dir. Düzeyleri $a$ ve $b$ olan birimlerin çarpımı ya $0$'dır ya da düzeyi $a + b$ olan bir birimdir. $a \ge 0$ için $N_a$, düzeyi en az $a$ olan birimlerin gerdiği uzay olsun. O zaman $N_a N_b \subseteq N_{a + b}$, dolayısıyla $[N_a, N_b] \subseteq N_{a + b}$ olur. Burada $N_0 = \mathfrak{b}_n$ ve $N_1 = \mathfrak{n}_n$'dir.

::: example ex:nsol-b3-derived ($\mathfrak{b}_3$'ün türetilmiş cebirleri)
$6$ boyutlu $L = \mathfrak{b}_3$'ü alın. Yukarıdaki kural gereğince $[L, L] \subseteq N_1 = \mathfrak{n}_3$'tür. Eşitlik geçerlidir, çünkü $E_{12} = [E_{11}, E_{12}]$, $E_{23} = [E_{22}, E_{23}]$ ve $E_{13} = [E_{12}, E_{23}]$'tür. Demek ki $[L, L] = \mathfrak{n}_3$'ün boyutu $3$'tür.

Sonra, $[\mathfrak{n}_3, \mathfrak{n}_3] \subseteq N_2$'dir; $N_2$, $E_{13}$'ün gerdiği doğrudur ve $[\mathfrak{n}_3, \mathfrak{n}_3]$, $E_{13} = [E_{12}, E_{23}]$'ü içerir. Demek ki bu terim, $1$ boyutlu $k E_{13}$ doğrusudur. $E_{13}$'ün kendisiyle parantezi $0$'dır, dolayısıyla sonraki terim $0$'dır. Boyutlar $6, 3, 1, 0$'dır.
:::

Bunun yerine her seferinde bütün $L$ ile parantez alırsak $\mathfrak{b}_3$'ün terimleri $\mathfrak{n}_3$'te durur, çünkü $[\mathfrak{b}_3, \mathfrak{n}_3]$; $E_{12}$, $E_{23}$ ve $E_{13}$'ü içerir. $\mathfrak{n}_n$ için bu ikinci yol da $0$'a ulaşır.

::: example ex:nsol-n4-lower ($\mathfrak{n}_4$ ile parantezler)
$6$ boyutlu $L = \mathfrak{n}_4$'ü alın; onu düzeyi $1$ olan $E_{12}, E_{23}, E_{34}$, düzeyi $2$ olan $E_{13}, E_{24}$ ve düzeyi $3$ olan $E_{14}$ gerer. Önce, $[L, L] \subseteq N_2$'dir ve $[L, L]$; $E_{13} = [E_{12}, E_{23}]$, $E_{24} = [E_{23}, E_{34}]$ ve $E_{14} = [E_{12}, E_{24}]$'ü içerir. Demek ki $[L, L] = N_2$'dir ve boyutu $3$'tür.

Sonra, $[L, N_2] \subseteq N_3 = k E_{14}$'tür ve $E_{14} = [E_{12}, E_{24}]$ onun içindedir. Demek ki $[L, [L, L]] = k E_{14}$'tür ve boyutu $1$'dir. Son olarak $[L, k E_{14}] \subseteq N_4 = 0$ olur. Boyutlar $6, 3, 1, 0$'dır.
:::

Sonraki iki kısım bu iki yolu tanımlara dönüştürür: çözülebilir Lie cebirleri ve nilpotent Lie cebirleri.

::: check chk:nsol-opening
1. $\mathfrak{b}_3$'te $[E_{11} + E_{23}, E_{12} + E_{33}]$'ü bulun ve köşegeninin $0$ olduğunu kontrol edin.
2. $\mathfrak{n}_4$'ün içinde $[N_1, N_2]$ nedir? Bir taban verin.
3. $k E_{13}$ doğrusu $\mathfrak{b}_3$'ün bir ideali midir?
:::
