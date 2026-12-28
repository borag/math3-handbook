---
title: Çarpım kuralı
source: content/A1-linear-algebra/07-determinants/06-product-rule.md
source_hash: "bd14086b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Determinant toplamlara uymaz (@pit:det-sum) ama çarpımlara uyar. Bunu ispatlamadan önce bölümün ilk sorusunu cevaplayalım: hangi matrislerin determinantı sıfırdan farklıdır?

## Tersinir matrisler

::: theorem thm:det-invertible (Determinant tersinirliği belirler)
Bir kare matris $A$ ancak ve ancak $\det A \neq 0$ olduğunda tersinirdir.
:::

::: proof
Gauss-Jordan yöntemi $A$'yı indirgenmiş basamak biçimi $R$'ye götürür ve @thm:det-elimination gereğince $\det A$, sıfırdan farklı bir sayı çarpı $\det R$'dir. $A$ tersinir ise @thm:invertible-elementary gereğince $R = I$ olur ve $\det A \neq 0$ çıkar. $A$ tersinir değilse $R \neq I$ olur, bu yüzden $R$'nin bir sıfır satırı vardır, $\det R = 0$ olur ve $\det A = 0$ çıkar.
:::

::: lean thm:det-invertible
:::

Bu, @thm:invertible-matrix listesine sekizinci bir önerme ekler: $A$ ancak ve ancak $\det A \neq 0$ olduğunda tersinirdir. $\det A = 0$ olan bir matrise [tekil]{.idx} denir.

$A$'nın satırları ikinci bir okuma verir. $\det A = 0$ ise satırlar üzerine kurulan paralelyüz yassıdır ve $\mathbf{x} \mapsto A\mathbf{x}$ dönüşümü, @fig:singular-flat ile gösterildiği gibi, bütün uzayı daha küçük bir uzaya sıkıştırır. Bölüm 1'in $\mathbb{R}^n$ içindeki $n$ tane $\mathbf{v}_1, \dots, \mathbf{v}_n$ vektörü için vaat ettiği test budur: bu vektörler ancak ve ancak, sütunları bu vektörler olan $A$ matrisi için $\det A \neq 0$ olduğunda $\mathbb{R}^n$'yi gerer. Gerçekten de bu vektörler ancak ve ancak her $\mathbf{b}$ için $A\mathbf{x} = \mathbf{b}$ denkleminin bir çözümü varsa $\mathbb{R}^n$'yi gerer. Kare bir matris için bu ancak ve ancak basamak biçiminin $n$ pivotu varsa, yani $A$ tersinir ise geçerlidir. @prop:det-transpose gereğince test, vektörler satır olarak alındığında da işler.

::: figure fig:singular-flat {fig=a1-singular-flat width=0.95}
Tekil bir matris uzayı düzleştirir. (a) Birim küp. (b) $A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}$ altındaki görüntüsü. Bu matrisin üçüncü sütunu ilk ikisinin toplamıdır, dolayısıyla $\det A = 0$ olur. Küpün görüntüsü, sütunlardan geçen düzlemde yatan, hacmi 0 olan düz bir altıgendir.
:::

## Çarpım kuralı

::: theorem thm:det-product (Çarpım kuralı)
$n \times n$ boyutlu $A$ ve $B$ matrisleri için
$$ \det(AB) = \det A \, \det B . $$
$A$ tersinir ise $\det(A^{-1}) = 1 / \det A$ olur.
:::

::: proof
Önce $A = E$ bir elemanter matris olsun. @prop:row-operation-product gereğince $EB$, $B$'den $E$'nin satır işlemiyle elde edilir. Bu işlem determinantı $-1$, $c$ ya da $1$ ile çarpar. @eq:det-elementary gereğince bu çarpan $\det E$'dir. Yani $\det(EB) = \det E \det B$.

Şimdi $A$ tersinir olsun. @thm:invertible-elementary gereğince $A = E_1 E_2 \cdots E_k$ olur, burada $E_i$ elemanter matrislerdir. İlk durumu $k$ kez uygulayın:
$$ \det(AB) = \det E_1 \det(E_2 \cdots E_k B) = \dots = \det E_1 \cdots \det E_k \det B . $$
Aynı adımlar $B = I$ ile $\det A = \det E_1 \cdots \det E_k$ verir. Böylece $\det(AB) = \det A \det B$ olur.

Son olarak $A$ tekil olsun. O zaman $AB$ de tekildir: $AB$'nin bir tersi $C$ olsaydı $A(BC) = I$ olurdu ve @thm:one-sided-inverse gereğince $A$ tersinir olurdu. @thm:det-invertible gereğince kuralın iki tarafı da 0'dır.

Ters için $\det A \det A^{-1} = \det(AA^{-1}) = \det I = 1$ yazılır.
:::

::: lean thm:det-product
:::

Resimlerle söylersek kural, ölçek çarpanlarının çarpıldığını söyler. $B$ dönüşümü her alanı $|\det B|$ ile çarpar, sonra $A$ her alanı $|\det A|$ ile çarpar. Yani “önce $B$, sonra $A$”, yani @thm:product-composition gereğince $AB$, her alanı $|\det A| \, |\det B|$ ile çarpar. @fig:product-rule bunu düzlemin iki dönüşümü için gösteriyor. @sec:volume-scaling, bir matrisin her alanı aynı $|\det A|$ çarpanıyla çarptığını ispatlar ve bu okumayı kesin hâle getirir. İşaretler de çarpılır: düzlemi ters çeviren iki dönüşüm, düzlemi ters çevirmeyen bir dönüşüm verir.

::: figure fig:product-rule {fig=a1-product-rule width=1.0}
Ölçek çarpanları çarpılır. (a) Alanı 1 olan birim kare. (b) $B = \begin{bmatrix} 1 & 0.5 \\ 0 & 2 \end{bmatrix}$ altındaki görüntüsü, alanı $\det B = 2$. (c) Bunun $A = \begin{bmatrix} 1.5 & 0 \\ 0.5 & 1 \end{bmatrix}$ altındaki görüntüsü, alanı $\det A \det B = 1.5 \cdot 2 = 3$, yani $\det(AB)$.
:::

## Sonuçlar

Kural birkaç olguyu bir arada verir.

1. Her $k \ge 1$ için $\det(A^k) = (\det A)^k$ olur. $A$ tersinir ise negatif $k$ için de geçerlidir.
2. Genel olarak $AB \neq BA$ olsa da $\det(AB) = \det(BA)$ olur.
3. Her tersinir $S$ için $\det(S^{-1}AS) = \det A$ olur. @thm:change-of-basis gereğince $S^{-1}AS$, aynı dönüşümün başka bir tabandaki matrisidir. Yani determinant tabana değil, dönüşüme aittir.
4. $PA = LU$ ise $\det P \det A = \det L \det U$ olur. Burada $L$, köşegeninde birler olan üçgen bir matris olduğu için $\det L = 1$ ve $\det P = \pm 1$ olur. Bu, @sec:by-elimination yönteminin yeniden ortaya çıkmasıdır.
5. $Q^{\mathsf T}Q = I$ ise $(\det Q)^2 = \det Q^{\mathsf T} \det Q = 1$ olur, dolayısıyla $\det Q = \pm 1$ çıkar. Dönmeler için $\det = 1$, yansımalar için $\det = -1$ olur.

Örneğin $A^2 = 0$ olan bir matriste $(\det A)^2 = 0$ olur, yani matris tekildir. $A^2 = A$ olan bir matriste $\det A = 0$ ya da $1$ olur.

::: pitfall pit:product-square
Çarpım kuralı aynı boyutlu kare matrisler içindir. $A$, $2 \times 3$ ve $B$, $3 \times 2$ ise $AB$ matrisi $2 \times 2$, $BA$ matrisi $3 \times 3$ olur ve iki determinant farklı olabilir. $BA$ matrisinin rankı en çok 2'dir, bu yüzden $\det(BA) = 0$ olur. $\det(AB)$ ise herhangi bir sayı olabilir. $A$'nın da $B$'nin de determinantı yoktur.
:::

::: check chk:product-rule
1. İki $4 \times 4$ matris için $\det A = 3$ ve $\det B = -2$ olsun. $\det(AB)$, $\det(A^{-1}B)$, $\det(A^{\mathsf T}B^2)$ ve $\det(2A)$ değerlerini bulun.
2. Her kare matris $A$ için $\det(A^{\mathsf T}A) \ge 0$ olduğunu gösterin.
3. $A^2 = -I$ olan gerçek bir $3 \times 3$ matris var mı? Determinantı kullanın.
:::
