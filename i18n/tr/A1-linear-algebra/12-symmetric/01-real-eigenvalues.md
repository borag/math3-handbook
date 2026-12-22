---
title: Gerçek özdeğerler ve dik özvektörler
source: content/A1-linear-algebra/12-symmetric/01-real-eigenvalues.md
source_hash: "ea579d94"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:eigenvalue tanımını hatırlayın: $A\mathbf{x} = \lambda\mathbf{x}$ eşitliğini sağlayan bir $\mathbf{x} \neq \mathbf{0}$ vektörü varsa $\lambda$, $A$ kare matrisinin bir özdeğeridir. Özdeğerler, $\det(A - \lambda I)$ karakteristik polinomunun kökleridir. İki örnek, simetrik olmayan bir matriste nelerin ters gidebileceğini gösteriyor.

$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ dönmesi her vektörü $90^\circ$ döndürür, bu yüzden hiçbir gerçek vektör yönünü korumaz. Karakteristik polinomu $\lambda^2 + 1$'dir ve kökleri $i$ ile $-i$'dir. $A = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ matrisinin gerçek özdeğerleri 2 ve 1'dir, özvektörleri $(1, 0)$ ve $(-1, 1)$'dir. Bu iki vektör $135^\circ$'lik bir açı yapar, dolayısıyla gerdikleri doğrular $45^\circ$ ile kesişir.

Şimdi $S = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ simetrik matrisini alın. Karakteristik polinomu $(2 - \lambda)^2 - 1 = (\lambda - 3)(\lambda - 1)$'dir. 3 özdeğerinin özvektörü $(1, 1)$, 1 özdeğerinin özvektörü $(-1, 1)$'dir. İç çarpımları $-1 + 1 = 0$'dır: özvektörler diktir. @fig:orthogonal-eigenvectors iki durumu yan yana koyuyor.

::: figure fig:orthogonal-eigenvectors {fig=a1-orthogonal-eigenvectors width=0.95}
İki matrisin özvektör doğruları. (a) Simetrik $S$ için $(1, 1)$ ve $(-1, 1)$ özvektörlerinin doğruları dik açıyla kesişir. (b) Simetrik olmayan $A$ için $(1, 0)$ ve $(-1, 1)$ doğruları $45^\circ$ ile kesişir.
:::

Bu örnekteki iki olgu, her gerçek simetrik matris için geçerlidir. İlkinin ispatı karmaşık sayıları kullanır, çünkü başlangıçta karakteristik polinomun bir kökünün karmaşık olmadığını bilmiyoruz.

## Karmaşık vektörler

Bir karmaşık sayı, $a$, $b$ gerçek ve $i^2 = -1$ olmak üzere $z = a + bi$ biçimindedir. [Eşlenik]{.idx} sayı $\bar z = a - bi$'dir. $\bar z z = a^2 + b^2 = |z|^2$ gerçek ve en az 0'dır; $|z|^2 = 0$ yalnızca $z = 0$ için olur. Bir çarpımın eşleniği, eşleniklerin çarpımıdır ve $z$ ancak ve ancak $\bar z = z$ olduğunda gerçektir.

Karmaşık bir $\mathbf{x} = (x_1, \dots, x_n)$ vektörünün elemanları karmaşıktır ve $\bar{\mathbf{x}}$, bu elemanların eşleniklerinden oluşan vektördür. O zaman
$$ \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = \bar x_1 x_1 + \dots + \bar x_n x_n = |x_1|^2 + \dots + |x_n|^2 , $$ {#eq:sym-complex-length}
$\mathbf{x} \neq \mathbf{0}$ olduğunda pozitif olan gerçek bir sayıdır. Gerçek bir vektör için bu, uzunluğun karesi $\|\mathbf{x}\|^2$'dir. Yok etme, karmaşık sayılarla gerçek sayılardakiyle aynı biçimde çalışır. Bu yüzden $\det(A - \lambda I)$'nın karmaşık bir $\lambda$ kökü için, $A\mathbf{x} = \lambda \mathbf{x}$ eşitliğini sağlayan karmaşık bir $\mathbf{x} \neq \mathbf{0}$ özvektörü vardır.

## İki olgu

::: theorem thm:symmetric-real-eigenvalues (Simetrik bir matrisin özdeğerleri ve özvektörleri)
$A$, gerçek simetrik bir $n \times n$ matrisi olsun.

1. $A$'nın karakteristik polinomunun her kökü gerçek sayıdır. Her özdeğer için gerçek bir özvektör vardır.
2. İki farklı özdeğere ait özvektörler ortogonaldir: $\lambda \neq \mu$ olmak üzere $A\mathbf{x} = \lambda\mathbf{x}$ ve $A\mathbf{y} = \mu\mathbf{y}$ ise $\mathbf{x} \cdot \mathbf{y} = 0$'dır.
:::

::: proof
1. $\lambda$ bir kök olsun ve $\mathbf{x} \neq \mathbf{0}$, $A\mathbf{x} = \lambda\mathbf{x}$ eşitliğini sağlayan karmaşık bir vektör olsun. Her elemanın eşleniğini alın. $A$ gerçek olduğu için $A\bar{\mathbf{x}} = \bar\lambda\bar{\mathbf{x}}$ olur. Şimdi $\bar{\mathbf{x}}^{\mathsf T}A\mathbf{x}$ sayısını iki yolla hesaplayın. Birincisi, $\bar{\mathbf{x}}^{\mathsf T}(A\mathbf{x}) = \lambda\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$. İkincisi, $A^{\mathsf T} = A$ ile,
$$ \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x} = (A^{\mathsf T}\bar{\mathbf{x}})^{\mathsf T}\mathbf{x} = (A\bar{\mathbf{x}})^{\mathsf T}\mathbf{x} = \bar\lambda\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} . $$
Böylece $(\lambda - \bar\lambda)\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = 0$ olur. @eq:sym-complex-length gereğince ikinci çarpan pozitiftir, bu yüzden $\bar\lambda = \lambda$ ve $\lambda$ gerçektir. O zaman $A - \lambda I$ tekil olan gerçek bir matristir. Gerçek sayılarla yok etme, bu matrisin sıfır uzayında gerçek bir $\mathbf{x} \neq \mathbf{0}$ vektörü bulur ve bu vektör gerçek bir özvektördür.

2. @eq:transpose-dot ve $A^{\mathsf T} = A$ gereğince,
$$ \lambda\, (\mathbf{x} \cdot \mathbf{y}) = (A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y}) = \mathbf{x} \cdot (A\mathbf{y}) = \mu\, (\mathbf{x} \cdot \mathbf{y}) . $$
Böylece $(\lambda - \mu)(\mathbf{x} \cdot \mathbf{y}) = 0$ olur ve $\lambda \neq \mu$ olduğundan $\mathbf{x} \cdot \mathbf{y} = 0$ çıkar.
:::

::: lean thm:symmetric-real-eigenvalues
:::

2\. maddenin ispatı yalnızca $(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A\mathbf{y})$ kuralını kullandı. Sözle: simetrik bir matris, bir iç çarpımın bir yanından öbür yanına geçebilir. Bu bölümdeki her şeyin nedeni bu tek kuraldır.

::: example ex:sym-three-eigen (3 çarpı 3 simetrik bir matrisin özdeğerleri)
$A = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$ olsun. Her satırın toplamı 4'tür, bu yüzden $A(1, 1, 1) = 4(1, 1, 1)$ olur ve 4 bir özdeğerdir. $A - I$ matrisinin bütün elemanları 1'dir, dolayısıyla rankı 1'dir ve sıfır uzayı $x_1 + x_2 + x_3 = 0$ düzlemidir. Yani 1 bir özdeğerdir ve bu düzlemin sıfırdan farklı her vektörü onun özvektörüdür. Karakteristik polinom $(4 - \lambda)(1 - \lambda)^2$'dir ve 1. maddenin söylediği gibi kökleri gerçektir. Düzlemin her vektörü, 2. maddenin söylediği gibi $(1, 1, 1)$'e ortogonaldir.
:::

Bu örnekteki 1 özdeğeri tekrar ediyor ve teorem, aynı özdeğere ait iki özvektör hakkında bir şey söylemiyor. $(1, -1, 0)$ ve $(1, 0, -1)$ vektörlerinin ikisi de düzlemdedir ve iç çarpımları 1'dir, yani ortogonal değildirler. Sonraki kısım, her zaman ortogonal olanları seçebileceğimizi gösteriyor.

::: pitfall pit:sym-real-not-symmetric
Gerçek özdeğerler bir matrisi simetrik yapmaz. $\begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ matrisinin özdeğerleri gerçektir (2 ve 1) ve özvektörleri ortogonal değildir. Gerçek özdeğerler için simetri yeterlidir, gerekli değildir. @exr:sym-real-condition, gerçek özdeğerli bütün $\begin{bmatrix} 1 & a \\ b & 1 \end{bmatrix}$ matrislerini bulur.
:::

::: check chk:sym-real
1. $\begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}$ matrisinin özdeğerlerini ve özvektörlerini bulun ve özvektörlerin ortogonal olduğunu kontrol edin.
2. $\mathbf{x} = (1 + i, 2i)$ için $\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$ değerini hesaplayın.
3. Simetrik bir $3 \times 3$ matrisin $\lambda = 5$ için özvektörü $(1, 2, 2)$, $\lambda = 2$ için özvektörü $(2, a, -1)$'dir. $a$'yı bulun.
:::
