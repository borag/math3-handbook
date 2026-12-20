---
title: Simetrik matrisler ve spektral teorem
source: content/A1-linear-algebra/12-symmetric/index.md
source_hash: "2e6e3ff9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$ matrisini alın ve birim çemberin her noktasına uygulayın. Görüntü, @fig:symmetric-opening ile gösterildiği gibi bir elipstir. Uzun ekseni $(1, 1)$ boyunca, kısa ekseni $(-1, 1)$ boyunca uzanır ve bu iki yön birbirine diktir. Uzun eksen üzerindeki bir nokta kendisinin dört katına, kısa eksen üzerindeki bir nokta kendisinin iki katına gider. Diğer her nokta hem uzar hem de döner: $\mathbf{x} = (1, 0)$ noktası $(3, 1)$ noktasına gider ve bu nokta $\mathbf{x}$'in doğrusu üzerinde değildir.

::: figure fig:symmetric-opening {fig=a1-symmetric-opening width=0.95}
Simetrik bir matris düzlemi birbirine dik iki yön boyunca uzatır. (a) Birim çember, $S = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$ matrisinin $\mathbf{q}_1 = (1, 1)/\sqrt2$ ve $\mathbf{q}_2 = (-1, 1)/\sqrt2$ birim özvektörleri ve $\mathbf{x} = (1, 0)$ vektörü. (b) Çemberin görüntüsü, yarı eksenleri $4\mathbf{q}_1$ ve $2\mathbf{q}_2$ olan bir elipstir. $S\mathbf{x} = (3, 1)$ vektörü $\mathbf{x}$'in doğrusu üzerinde değildir. Gri çember, (b) ölçeğindeki birim çemberdir.
:::

Bu iki yön $S$'nin özvektörleridir ve 4 ile 2 uzatma çarpanları onun özdeğerleridir. Bölüm 8, birçok matrisin birbirine dik olmayan özvektörlere sahip olduğunu ve bazı gerçek matrislerin hiç gerçek özdeğerinin olmadığını gösterdi. Simetrik bir matriste bu iki sorun da yoktur. Özdeğerleri gerçektir ve birbirine dik özvektörlerden oluşan eksiksiz bir takımı vardır. Bu, bölümün ana sonucu olan spektral teoremdir. Teorem, uygun ortonormal tabanda simetrik bir matrisin köşegen matris olduğunu söyler.

Teoremin birçok kullanımı vardır ve bu bölüm dördünü ele alır. $5x^2 + 4xy + 2y^2$ gibi kuadratik bir ifadeyi kareler toplamına çevirir ve böylece $5x^2 + 4xy + 2y^2 = 6$ eğrisini belirler. Enerjisi $\mathbf{x}^{\mathsf T}A\mathbf{x}$ her zaman pozitif olan matrisler, yani fizikte, istatistikte ve optimizasyonda ortaya çıkan minimum problemlerinin matrisleri için beş test verir. Bu matrislerde yok etme, $LU$'nun yarı maliyetine mal olan $A = LL^{\mathsf T}$ Cholesky ayrışımına dönüşür. Son olarak Rayleigh bölümü en büyük ve en küçük özdeğeri bir maksimum ve bir minimum olarak bulur, Jacobi yöntemi de bir dönme dizisiyle bütün özdeğerleri hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- gerçek bir simetrik matrisin özdeğerlerinin gerçek olduğunu ve farklı özdeğerlere ait özvektörlerinin birbirine dik olduğunu ispatlamak;
- bir simetrik matrisi, bir özdeğer tekrar ettiğinde de, bir ortogonal matrisle köşegenleştirmek: $A = Q\Lambda Q^{\mathsf T}$;
- bir simetrik matrisi, her özdeğer için bir tane olmak üzere, rankı bir olan izdüşümlerin toplamı olarak yazmak;
- bir kuadratik formun esas eksenlerini bulmak ve düzlemdeki $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$ eğrisini adlandırmak;
- bir simetrik matrisin pozitif tanımlı olup olmadığına beş denk testle karar vermek ve hangi testin ne zaman kullanılacağını söylemek;
- Cholesky ayrışımını elle ve Go ile hesaplamak ve bir sistemi çözmek için kullanmak;
- özdeğerleri Rayleigh bölümüyle sınırlamak ve Jacobi yöntemini çalıştırmak.

## Ön koşullar

Bölüm 3'ten [[symmetric-matrix|simetrik matrisleri]] ve [[transpose|devriği]] bilmeniz gerekir. Özellikle @eq:transpose-dot içindeki $(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y})$ kuralını, ayrıca yok etmenin [[lu-factorization|LU ayrışımını]] ve [[pivot|pivotlarını]] bilmelisiniz. Bölüm 7'den [[determinant|determinantı]] ve çarpım kuralını bilmeniz gerekir. Bölüm 8'den özdeğerleri, özvektörleri ve karakteristik polinomu, Bölüm 10'dan ortonormal tabanları, ortogonal matrisleri ve Gram-Schmidt yöntemini bilmelisiniz. @sec:real-eigenvalues kısmı $a + bi$ karmaşık sayılarını ve $a - bi$ eşleniklerini kullanır, gereken bilgiyi de hatırlatır. Bölüm, ispatlar üzerine yazılmış eşlik eden ciltten tümevarımla ispatları kullanır.
