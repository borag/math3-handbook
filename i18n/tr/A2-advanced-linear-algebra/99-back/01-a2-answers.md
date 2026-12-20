---
title: Testin cevapları
source: content/A2-advanced-linear-algebra/99-back/01-a2-answers.md
source_hash: "40f924c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:a2-are-you-ready kısmındaki testin cevaplarıdır. Her cevabın ardından parantez içinde, o beceriyi öğreten A1 ya da F1 kısmı belirtilir. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. İkinci denklemden birinci denklemin iki katını çıkarın: $x_3 = 2$. Sonra $x_1 + 2x_2 = -1$ olur. $x_2 = t$ değişkeni serbesttir ve çözümler her gerçek $t$ için $(x_1, x_2, x_3) = (-1 - 2t, t, 2)$'dir. (A1, Kısım 2.3 ve 2.4.)
2. Determinant $2 \cdot 3 - 1 \cdot 5 = 1$'dir, bu yüzden ters matris $\begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}$'dir. $\begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix} \begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}$ çarpımı birim matristir. (A1, Kısım 3.3.)
3. Sıfır polinomu $W$ içindedir. $p(1) = 0$ ve $q(1) = 0$ ise $(p + q)(1) = 0$ ve $(cp)(1) = c \cdot 0 = 0$ olur, bu yüzden $W$ bir alt uzaydır. $x - 1$, $x^2 - 1$ ve $x^3 - 1$ polinomları $W$ içindedir ve dereceleri farklı olduğu için bağımsızdır. $\mathcal{P}_3$'ten $\mathbb{R}$'ye giden $p \mapsto p(1)$ dönüşümü örtendir ve çekirdeği $W$'dir, bu yüzden $\dim W = 4 - 1 = 3$ olur ve üç polinom bir tabandır. (A1, Kısım 4.3, 5.3 ve 6.3.)
4. Hayır. $(1, 2, 3) - 2(4, 5, 6) + (7, 8, 9) = (0, 0, 0)$. (A1, Kısım 5.1.)
5. Sütun uzayının ve satır uzayının boyutu, rank olan 3'tür. Sıfır uzayının boyutu $6 - 3 = 3$'tür, $A^T$'nin sıfır uzayının boyutu ise $4 - 3 = 1$'dir. (A1, Kısım 5.6.)
6. $T(1) = 0$, $T(x) = 1$ ve $T(x^2) = 2x$ olduğundan matris $\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$'dir. Çekirdek sabit polinomlardan oluşur, görüntü ise derecesi en çok 1 olan polinomlar, yani $\mathcal{P}_1$'dir. (A1, Kısım 6.2 ve 6.4.)
7. $V$ sonlu boyutlu olmak üzere $T : V \to W$ doğrusal dönüşümü için $\dim V = \dim \ker T + \dim \operatorname{im} T$ olur. Burada görüntü $\mathbb{R}^3$'tür, bu yüzden çekirdeğin boyutu $5 - 3 = 2$'dir. (A1, Kısım 6.3.)
8. $B - \lambda I = P^{-1} A P - \lambda P^{-1} P = P^{-1}(A - \lambda I)P$. Çarpım kuralına göre $\det(B - \lambda I) = \det(P^{-1}) \det(A - \lambda I) \det(P) = \det(A - \lambda I)$. (A1, Kısım 7.6 ve 8.2.)
9. Karakteristik polinom $(2 - \lambda)^2 - 1 = (\lambda - 1)(\lambda - 3)$'tür. 3 özdeğerinin özvektörü $(1, 1)$, 1 özdeğerinin özvektörü $(1, -1)$'dir. Böylece $P = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ ve $D = \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix}$ olur. (A1, Kısım 8.1 ile 8.4 arası.)
10. İlk matrisin tek özdeğeri 1'dir ve özuzayı $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ matrisinin sıfır uzayı, yani $(1, 0)$ doğrusudur. Tek bir doğru, $\mathbb{R}^2$ için özvektörlerden oluşan bir taban vermez, bu yüzden matris köşegenleştirilebilir değildir. İkinci matrisin karakteristik polinomu $\lambda^2 + 1$'dir, bu yüzden özdeğerleri $i$ ve $-i$'dir. (A1, Kısım 8.5 ve 8.6.)
11. İzdüşüm $\frac{a \cdot b}{a \cdot a} a = \frac{6}{3}(1, 1, 1) = (2, 2, 2)$'dir. Gram-Schmidt yöntemi $q_1 = \frac{1}{\sqrt{2}}(1, 1, 0)$ verir. Sonra $(1, 0, 1) - \frac{1}{2}(1, 1, 0) = \frac{1}{2}(1, -1, 2)$ olur ve $q_2 = \frac{1}{\sqrt{6}}(1, -1, 2)$'dir. (A1, Kısım 10.4 ve 10.5.)
12. Gerçek bir simetrik matrisin özdeğerleri gerçektir ve özvektörlerden oluşan bir ortonormal tabanı vardır, bu yüzden $Q$ ortogonal ve $D$ köşegen olmak üzere $A = Q D Q^T$ olur. Matrisin izi 1, determinantı $-6$'dır, bu yüzden özdeğerleri 3 ve $-2$'dir. Bir özdeğer negatiftir, bu yüzden matris pozitif tanımlı değildir. Örneğin $(1, -2)$, kuadratik formun değerini $2 - 8 - 4 = -10 < 0$ olarak verir. (A1, Kısım 12.2 ve 12.4.)
13. $84 = 2 \cdot 30 + 24$, $30 = 1 \cdot 24 + 6$ ve $24 = 4 \cdot 6$ olduğundan $d = 6$'dır. İkinci satırdan geriye giderek $6 = 30 - 24 = 30 - (84 - 2 \cdot 30) = 3 \cdot 30 - 84$ bulunur, yani $u = -1$ ve $v = 3$'tür. 7'nin 11 modülündeki tersi 8'dir, çünkü $7 \cdot 8 = 56 = 5 \cdot 11 + 1$. (F1, Kısım 8.4, 8.5 ve 9.5.)
14. 5, $a - a = 0$'ı böler, bu yüzden $a \sim a$. 5, $a - b$'yi bölüyorsa $b - a = -(a - b)$'yi de böler. 5, $a - b$'yi ve $b - c$'yi bölüyorsa toplamları $a - c$'yi de böler. Beş denklik sınıfı, 5'e bölündüğünde kalanı 0, 1, 2, 3 ve 4 olan tam sayıların kümeleridir. (F1, Kısım 6.3 ve 9.4.)
15. Her $n$ için $\{0, 1, \dots, n\}$ kümesinin alt kümeleri sonlu bir küme oluşturur. $\mathbb{N}$'nin sonlu alt kümelerinin kümesi, sayılabilir sayıda olan bu sonlu kümelerin birleşimidir, bu yüzden sayılabilirdir. Cantor'un köşegen yöntemi $\mathbb{R}$'nin sayılabilir olmadığını gösterir. (F1, Kısım 10.3, 10.4 ve 10.5.)
