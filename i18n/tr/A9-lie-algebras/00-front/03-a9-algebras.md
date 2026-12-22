---
title: "Bu kitabın cebirleri"
source: content/A9-lie-algebras/00-front/03-a9-algebras.md
source_hash: "d59c8b17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu sayfanın cebirleri kitap boyunca geri gelir. Her bölüm bir teorem ifade etmeden önce bu cebirlerle karşılaşır ve her teorem bunlar üzerinde kontrol edilir. Bu sayfa her cebiri boyutuyla, parantezleriyle, $Z(L)$ merkeziyle, $[L, L]$ türetilmiş cebiriyle, $\kappa$ Killing formuyla ve onu kullanan bölümlerle verir. `examples/A9/algebras` Go paketi, bu sayfadaki her sayıyı matrislerden yeniden hesaplar. @fig:a9-root-systems içindeki resim, kitabın en çok kullandığı, rankı 2 olan üç kök sistemini çizer.

| Cebir | Boyut | $Z(L)$ | $[L, L]$ | $\kappa$ |
| --- | --- | --- | --- | --- |
| $[x, y] = y$ | 2 | 0 | $\langle y \rangle$ | dejenere |
| $\mathfrak{b}_2$ | 3 | skalerler | $\langle E_{12} \rangle$ | dejenere |
| Heisenberg | 3 | $\langle z \rangle$ | $\langle z \rangle$ | 0 |
| $\mathfrak{so}_3$ | 3 | 0 | $\mathfrak{so}_3$ | $-2\, u \cdot v$ |
| $\mathfrak{sl}_2$ | 3 | 0 | $\mathfrak{sl}_2$ | $4 \operatorname{tr}(xy)$ |
| $\mathfrak{gl}_n$ | $n^2$ | skalerler | $\mathfrak{sl}_n$ | $2n \operatorname{tr}(xy) - 2 \operatorname{tr} x \operatorname{tr} y$ |
| $\mathfrak{sl}_3$ | 8 | 0 | $\mathfrak{sl}_3$ | $6 \operatorname{tr}(xy)$ |
| $\mathfrak{so}_4$ | 6 | 0 | $\mathfrak{so}_4$ | $2 \operatorname{tr}(xy)$ |
| $\mathfrak{sp}_4$ | 10 | 0 | $\mathfrak{sp}_4$ | $6 \operatorname{tr}(xy)$ |
| $\mathfrak{so}_5$ | 10 | 0 | $\mathfrak{so}_5$ | $3 \operatorname{tr}(xy)$ |

## $[x, y] = y$ olan iki boyutlu cebir

Cebirin tabanı $x, y$'dir ve yalnız bir parantezi vardır: $[x, y] = y$. Bu, $x = E_{11}$ ve $y = E_{12}$ olmak üzere $\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix}$ matrislerinin cebiridir. Merkezi 0'dır ve türetilmiş cebiri $y$'nin gerdiği doğrudur. $x, y$ tabanında $\operatorname{ad} x$ dönüşümü $\operatorname{diag}(0, 1)$'dir; dolayısıyla $\kappa(x, x) = 1$'dir ve $\kappa$, $y$'nin bulunduğu her ikilide sıfırdır. Bölüm 1, değişmeli olmayan 2 boyutlu her Lie cebirinin bu cebir olduğunu gösterir. Cebir çözülebilirdir ve nilpotent değildir; Bölüm 1, 3 ve 4 onu kullanır.

## $\mathfrak{b}_2$ üst üçgen cebiri

$\mathfrak{b}_2$, tabanı $E_{11}$, $E_{22}$ ve $E_{12}$ olan üst üçgen $2 \times 2$ matrislerin cebiridir. Parantezleri $[E_{11}, E_{12}] = E_{12}$, $[E_{22}, E_{12}] = -E_{12}$ ve $[E_{11}, E_{22}] = 0$'dır. Merkezi birim matrisin gerdiği doğru, türetilmiş cebiri $E_{12}$'nin gerdiği doğrudur. Killing formu $\kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22})$'dir. Bu cebir, merkezi ile $E_{11}$ ve $E_{12}$'nin gerdiği idealin direkt toplamıdır; bu ideal önceki kısmın cebiridir. Bölüm 1, 3, 4 ve 5 onu kullanır.

## Heisenberg cebiri

$\mathfrak{n}_3$ Heisenberg cebiri, kesin üst üçgen $3 \times 3$ matrislerin cebiridir. $x = E_{12}$, $y = E_{23}$ ve $z = E_{13}$ ile yalnızca bir parantezi vardır: $[x, y] = z$. Merkezi de türetilmiş cebiri de $z$'nin gerdiği doğrudur. Nilpotenttir ve Killing formu 0'dır. Türetmeleri 6 boyutlu bir uzay, iç türetmeler ise 2 boyutlu bir alt uzay oluşturur. Bölüm 1, 3, 4 ve 6 onu kullanır.

## $\mathfrak{so}_3$ cebiri ve vektörel çarpım

Vektörel çarpımla birlikte $\mathbb{R}^3$, $[e_1, e_2] = e_3$, $[e_2, e_3] = e_1$ ve $[e_3, e_1] = e_2$ olan bir Lie cebiridir. $u$'yu $v \mapsto u \times v$ dönüşümünün matrisine gönderen dönüşüm onu, gerçek çarpık simetrik $3 \times 3$ matrislerin $\mathfrak{so}_3$ cebiri yapar. Merkezi 0'dır; cebir, türetilmiş cebirine eşittir. Killing formu standart iç çarpımın $-2$ katıdır ve determinantı $-8$'dir; dolayısıyla negatif tanımlıdır. $\mathbb{C}$ üzerinde bu cebir $\mathfrak{sl}_2$ olur. Bölüm 1, 4 ve 5 onu kullanır.

## $\mathfrak{sl}_2$ cebiri

$\mathfrak{sl}_2$, tabanı $e = E_{12}$, $h = E_{11} - E_{22}$ ve $f = E_{21}$ olan, izi 0 olan $2 \times 2$ matrislerin cebiridir. Parantezleri $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$'dir. Merkezi 0'dır; cebir, türetilmiş cebirine eşittir ve karakteristiği 2 olmayan bir cisim üzerinde basittir. $e, h, f$ tabanında $\kappa$'nın matrisi, determinantı $-128$ olan $\begin{pmatrix} 0 & 0 & 4 \\ 0 & 8 & 0 \\ 4 & 0 & 0 \end{pmatrix}$ matrisidir ve $\kappa(x, y) = 4 \operatorname{tr}(xy)$'dir. Her bölüm onu kullanır.

## $\mathfrak{gl}_n$ ve $\mathfrak{sl}_n$ cebirleri

$\mathfrak{gl}_n$, boyutu $n^2$ olan, bütün $n \times n$ matrislerin cebiridir. Merkezi skaler matrislerin doğrusu, türetilmiş cebiri boyutu $n^2 - 1$ olan $\mathfrak{sl}_n$'dir. Killing formu $2n \operatorname{tr}(xy) - 2 \operatorname{tr} x \operatorname{tr} y$'dir; bu form $x$ birim matris olduğunda sıfırdır. $\mathfrak{sl}_n$, $\mathfrak{so}_n$ ve $\mathfrak{sp}_{2n}$ klasik cebirlerinin boyutları $n^2 - 1$, $n(n - 1)/2$ ve $n(2n + 1)$'dir. Killing formları $2n \operatorname{tr}(xy)$, $(n - 2) \operatorname{tr}(xy)$ ve $(2n + 2) \operatorname{tr}(xy)$'dir. Bölüm 1, 4, 5 ve 6 bunları kullanır.

## $\mathfrak{sl}_3$ cebiri

$\mathfrak{sl}_3$'ün boyutu 8, merkezi 0'dır; cebir, türetilmiş cebirine eşittir. Killing formu $6 \operatorname{tr}(xy)$'dir. $i \neq j$ olan altı $E_{ij}$'den, sonra $E_{11} - E_{22}$ ve $E_{22} - E_{33}$'ten oluşan tabanda $\kappa$'nın matrisinin determinantı $-5038848 = -3 \cdot 6^8$'dir. $\mathfrak{sl}_3$'ün her türetmesi bir iç türetmedir. İzi 0 olan köşegen matrisler $E_{ij}$ üzerinde altı $\varepsilon_i - \varepsilon_j$ köküyle etki eder ve bu kökler $A_2$ kök sistemini oluşturur. Bölüm 1, 2, 4, 5, 6, 7, 9, 11 ve 12, $\mathfrak{sl}_3$'ü ve modüllerini kullanır.

::: figure fig:a9-root-systems {fig=a9-front-root-systems width=0.95}
Düzlemde, rankı 2 olan kök sistemleri, aynı ölçekte: (a) $A_2$, (b) $B_2$ ve (c) $G_2$. $\alpha_1$ ve $\alpha_2$ basit kökleri renkli, öteki pozitif kökler siyah, negatif kökler gri çizilmiştir. Kısa köklerin uzunluğu 1'dir; uzun köklerin uzunluğu $B_2$'de $\sqrt{2}$, $G_2$'de $\sqrt{3}$'tür.
:::

## $\mathfrak{so}_4$, $\mathfrak{so}_5$ ve $\mathfrak{sp}_4$ cebirleri

$\mathbb{C}$ üzerinde, 6 boyutlu $\mathfrak{so}_4$ cebiri $\mathfrak{sl}_2 \times \mathfrak{sl}_2$'dir. Dört kökü olan $\pm(\varepsilon_1 - \varepsilon_2)$ ve $\pm(\varepsilon_1 + \varepsilon_2)$ birbirine ortogonal iki çift, yani $A_1 \times A_1$ kök sistemini oluşturur. Demek ki $\mathfrak{so}_4$ yarı basittir ve basit değildir. $\mathfrak{sp}_4$ ve $\mathfrak{so}_5$ cebirlerinin her ikisinin de boyutu $10 = 2 + 8$'dir ve sekiz kökü vardır. $\mathfrak{sp}_4$'ün kökleri, uzun olan $\pm 2\varepsilon_1$ ve $\pm 2\varepsilon_2$ ile kısa olan $\pm \varepsilon_1 \pm \varepsilon_2$'dir. $\mathfrak{so}_5$'in kökleri, kısa olan $\pm \varepsilon_1$ ve $\pm \varepsilon_2$ ile uzun olan $\pm \varepsilon_1 \pm \varepsilon_2$'dir. 45 derecelik bir dönme ve bir ölçek değişikliği bir kümeyi ötekine taşır. Demek ki $B_2$ ve $C_2$ tipleri aynıdır ve Bölüm 9'daki izomorfizma teoremi gereğince $\mathfrak{sp}_4$ ve $\mathfrak{so}_5$ cebirleri izomorftur. Bölüm 1, 4, 5, 6, 7, 9, 11 ve 12 bu cebirlerden birini ya da birkaçını kullanır.

## Rankı 2 olan kök sistemleri, $G_2$ ve $E_8$

Bourbaki'nin numaralamasında $A_2$, $B_2$ ve $G_2$'nin Cartan matrisleri $\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$, $\begin{pmatrix} 2 & -2 \\ -1 & 2 \end{pmatrix}$ ve $\begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix}$'dir; determinantları 3, 2 ve 1'dir. Üç sistemin 6, 8 ve 12 kökü vardır. Weyl grupları, mertebeleri 6, 8 ve 12 olan dihedral gruplardır. En yüksek kökler $\alpha_1 + \alpha_2$, $\alpha_1 + 2\alpha_2$ ve $3\alpha_1 + 2\alpha_2$'dir.

$G_2$ tipindeki basit Lie cebirinin boyutu 2 olan bir Cartan alt cebiri ve on iki kökü vardır, dolayısıyla boyutu $2 + 12 = 14$'tür. $\mathbb{R}^8$ içindeki $E_8$ kök sisteminin 240 kökü vardır ve $E_8$ tipindeki basit cebirin boyutu $8 + 240 = 248$'dir. $E_8$'in Weyl grubunun mertebesi 696729600'dür. Bölüm 9 her iki cebiri de Serre teoreminden elde eder; Bölüm 6, 7, 8, 9, 11 ve 12, düzlemdeki en zor örnekleri olarak $G_2$'yi kullanır.
