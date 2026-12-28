---
title: Spektral teorem
source: content/A1-linear-algebra/12-symmetric/02-spectral-theorem.md
source_hash: "ddb36d4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ortogonal matris (@def:orthogonal-matrix), sütunları ortonormal olan bir kare $Q$ matrisidir. O zaman $Q^{\mathsf T}Q = I$ olur, yani $Q^{-1} = Q^{\mathsf T}$ olur ve $Q$ uzunlukları ile iç çarpımları korur: $(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{y} = \mathbf{x} \cdot \mathbf{y}$. Satırları da ortonormaldir, çünkü $Q^{\mathsf T}$, $Q$'nun tersidir ve dolayısıyla $QQ^{\mathsf T} = I$ olur.

::: definition def:spectral-decomposition (Spektral ayrışım)
Bir $A$ kare matrisinin **spektral ayrışım**ı (spectral decomposition), $Q$ ortogonal ve $\Lambda$ köşegen olmak üzere
$$ A = Q\Lambda Q^{\mathsf T} $$
biçimindeki bir ayrışımdır. $\Lambda$'nın köşegen elemanları $\lambda_1, \dots, \lambda_n$, $A$'nın özdeğerleridir. $Q$'nun sütunları $\mathbf{q}_1, \dots, \mathbf{q}_n$ ise ortonormal özvektörlerdir: $A\mathbf{q}_k = \lambda_k\mathbf{q}_k$.
:::

::: lean def:spectral-decomposition
:::

Son cümle $AQ = Q\Lambda Q^{\mathsf T}Q = Q\Lambda$ eşitliğinden çıkar: $AQ$'nun $k$. sütunu $A\mathbf{q}_k$, $Q\Lambda$'nın $k$. sütunu ise $\lambda_k\mathbf{q}_k$'dir. Tersine, $n$ ortonormal özvektörü $Q$'nun sütunları yapınca $AQ = Q\Lambda$ olur ve dolayısıyla $A = Q\Lambda Q^{\mathsf T}$ bulunur. Spektral ayrışım, Bölüm 8'deki $A = S\Lambda S^{-1}$ köşegenleştirmesinin, özvektörler matrisinin ortogonal olduğu ve bu yüzden tersinin devriğine eşit olduğu durumudur.

## Teorem

::: theorem thm:spectral-real (Spektral teorem)
Gerçek bir $A$ kare matrisinin, $Q$ ve $\Lambda$ gerçek olmak üzere bir $A = Q\Lambda Q^{\mathsf T}$ spektral ayrışımı ancak ve ancak $A$ simetrikse vardır.
:::

::: proof
$A = Q\Lambda Q^{\mathsf T}$ ise $A^{\mathsf T} = (Q^{\mathsf T})^{\mathsf T}\Lambda^{\mathsf T}Q^{\mathsf T} = Q\Lambda Q^{\mathsf T} = A$ olur, çünkü bir köşegen matris kendi devriğine eşittir.

Karşıtı için $n$ boyutu üzerinden tümevarım kullanırız. $1 \times 1$ bir $[a]$ matrisi $[1][a][1]$ biçimindedir. $n \ge 2$ olsun ve boyutu $n - 1$ olan her gerçek simetrik matrisin bir spektral ayrışımı olduğunu varsayalım. $A$, boyutu $n$ olan gerçek simetrik bir matris olsun.

$A$'nın karakteristik polinomunun, cebirin temel teoremine göre, belki karmaşık olan bir kökü vardır. @thm:symmetric-real-eigenvalues gereğince bu $\lambda_1$ kökü gerçektir ve gerçek bir özvektörü vardır. Onu uzunluğuna bölerek bir $\mathbf{q}_1$ birim özvektörü elde edin. $\mathbf{q}_1$'i $\mathbb{R}^n$'nin $\mathbf{q}_1, \mathbf{w}_2, \dots, \mathbf{w}_n$ ortonormal tabanına tamamlayın: bir taban oluşturacak biçimde $n - 1$ vektör ekleyin ve @thm:gram-schmidt içindeki Gram-Schmidt yöntemini uygulayın; bu yöntem ilk vektör olarak $\mathbf{q}_1$'i korur. $Q_1$, sütunları bu vektörler olan ortogonal matris olsun ve $B = Q_1^{\mathsf T}AQ_1$ matrisine bakın.

$B$'nin ilk sütunu $Q_1^{\mathsf T}A\mathbf{q}_1 = \lambda_1 Q_1^{\mathsf T}\mathbf{q}_1 = \lambda_1\mathbf{e}_1$'dir, çünkü $Q_1^{\mathsf T}$'nin satırları $Q_1$'in ortonormal sütunlarıdır. $B$ simetriktir: $B^{\mathsf T} = Q_1^{\mathsf T}A^{\mathsf T}Q_1 = B$. Bu yüzden ilk satırı da $\lambda_1\mathbf{e}_1^{\mathsf T}$'dir ve
$$ Q_1^{\mathsf T}AQ_1 = \begin{bmatrix} \lambda_1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & C \end{bmatrix} $$
olur; burada $C$, boyutu $n - 1$ olan gerçek simetrik bir matristir. Tümevarım hipotezine göre $C = Q_2\Lambda_2Q_2^{\mathsf T}$ olur. Şunları alın:
$$ Q = Q_1\begin{bmatrix} 1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & Q_2 \end{bmatrix}, \qquad \Lambda = \begin{bmatrix} \lambda_1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & \Lambda_2 \end{bmatrix} . $$
Blok matrisin sütunları ortonormaldir ve ortogonal matrislerin çarpımı ortogonaldir, çünkü $(Q_1P)^{\mathsf T}(Q_1P) = P^{\mathsf T}Q_1^{\mathsf T}Q_1P = I$. Blokları çarpınca $Q^{\mathsf T}AQ = \Lambda$ bulunur, yani $A = Q\Lambda Q^{\mathsf T}$ olur.
:::

::: lean thm:spectral-real
:::

İspat bir özvektör bulur, onu ayırır ve ona ortogonal olan uzayda işlemi yineler. Simetri iki iş yaptı: özdeğeri gerçek yaptı ve $B$'nin ilk satırını ilk elemanından sonra sıfır yaptı, böylece $n - 1$ boyutlu problem yine bir simetrik problem oldu.

İşte üç sonuç. Her simetrik matris, bir özdeğer tekrar etse bile, köşegenleştirilebilirdir. Karakteristik polinomun $m$ katlı kökü olan bir özdeğer, $\Lambda$'nın köşegeninde $m$ kez görünür ve bu yüzden $Q$'nun sütunları arasında $m$ ortonormal özvektörü vardır. Farklı özdeğerlere ait özuzaylar da @thm:symmetric-real-eigenvalues gereğince birbirine ortogonaldir. $Q$'yu elle bulmak için her özuzayın bir ortonormal tabanını alın; özuzayın boyutu 2 ya da daha fazlaysa Gram-Schmidt yöntemini kullanın.

::: example ex:sym-three-spectral (Tekrar eden özdeğerli bir spektral ayrışım)
@ex:sym-three-eigen örneğine devam edin. 4 özdeğeri $\mathbf{q}_1 = (1, 1, 1)/\sqrt3$ verir. 1 özdeğerinin özuzayı $x_1 + x_2 + x_3 = 0$ düzlemidir. Bu düzlemden $\mathbf{w} = (1, -1, 0)$ ile başlayın ve $\mathbf{q}_2 = (1, -1, 0)/\sqrt2$ alın. Düzlemin $\mathbf{q}_2$'ye ortogonal ikinci bir vektörü $x_1 + x_2 + x_3 = 0$ ve $x_1 - x_2 = 0$ koşullarını sağlar; örneğin $(1, 1, -2)$, yani $\mathbf{q}_3 = (1, 1, -2)/\sqrt6$. O zaman
$$ A = \begin{bmatrix} \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt2} & \tfrac{1}{\sqrt6} \\ \tfrac{1}{\sqrt3} & -\tfrac{1}{\sqrt2} & \tfrac{1}{\sqrt6} \\ \tfrac{1}{\sqrt3} & 0 & -\tfrac{2}{\sqrt6} \end{bmatrix} \begin{bmatrix} 4 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt3} \\ \tfrac{1}{\sqrt2} & -\tfrac{1}{\sqrt2} & 0 \\ \tfrac{1}{\sqrt6} & \tfrac{1}{\sqrt6} & -\tfrac{2}{\sqrt6} \end{bmatrix} . $$
Düzlemdeki başka bir ortonormal ikili de işe yarar, bu yüzden burada $Q$ tek değildir. $n$ farklı özdeğeri olan bir matriste $Q$, sütunlarının sırası ve işaretleri dışında tektir.
:::

::: pitfall pit:sym-repeated
Tekrar eden bir özdeğerde, yok etme ile bulunan özvektörler genel olarak ortogonal değildir: @ex:sym-three-eigen örneğinde iç çarpımı 1 olan $(1, -1, 0)$ ve $(1, 0, -1)$ bulundu. Vektörleri $Q$'ya koymadan önce her özuzayın içinde ortogonalleştirin. Farklı özuzaylardan gelen vektörler için iş gerekmez; onlar zaten ortogonaldir.
:::

## İzdüşümlerin toplamı

$Q\Lambda Q^{\mathsf T}$ çarpımını sütunlar çarpı satırlar biçiminde açın. $Q\Lambda$'nın $k$. sütunu $\lambda_k\mathbf{q}_k$, $Q^{\mathsf T}$'nin $k$. satırı $\mathbf{q}_k^{\mathsf T}$'dir.

::: proposition prop:spectral-sum (Spektral toplam)
$A = Q\Lambda Q^{\mathsf T}$ ve $Q$'nun sütunları $\mathbf{q}_1, \dots, \mathbf{q}_n$ ise
$$ A = \lambda_1\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + \lambda_2\mathbf{q}_2\mathbf{q}_2^{\mathsf T} + \dots + \lambda_n\mathbf{q}_n\mathbf{q}_n^{\mathsf T} , \qquad A\mathbf{x} = \sum_{k=1}^n \lambda_k\, (\mathbf{q}_k \cdot \mathbf{x})\, \mathbf{q}_k . $$ {#eq:spectral-sum}
Her $P_k = \mathbf{q}_k\mathbf{q}_k^{\mathsf T}$ simetriktir, rankı 1'dir, $P_k^2 = P_k$ ve $j \neq k$ için $P_jP_k = 0$ koşullarını sağlar ve $P_1 + \dots + P_n = I$ olur.
:::

::: proof
Sütunları $\mathbf{c}_k$ olan $n \times n$ bir matrisle satırları $\mathbf{r}_k^{\mathsf T}$ olan $n \times n$ bir matrisin çarpımı, Bölüm 3'teki çarpımın sütun çarpı satır biçimine göre $\sum_k \mathbf{c}_k\mathbf{r}_k^{\mathsf T}$'dir. $\mathbf{c}_k = \lambda_k\mathbf{q}_k$ ve $\mathbf{r}_k = \mathbf{q}_k$ ile bu, ilk formüldür. İkincisi için bunu $\mathbf{x}$'e uygulayın ve $\mathbf{q}_k^{\mathsf T}\mathbf{x} = \mathbf{q}_k \cdot \mathbf{x}$ kullanın. Sonra $P_jP_k = \mathbf{q}_j(\mathbf{q}_j^{\mathsf T}\mathbf{q}_k)\mathbf{q}_k^{\mathsf T}$ olur ve $\mathbf{q}_j^{\mathsf T}\mathbf{q}_k$, $j = k$ için 1, aksi durumda 0'dır. $P_k$'lerin toplamı $QIQ^{\mathsf T} = I$'dır.
:::

::: lean prop:spectral-sum
:::

$P_k$ matrisi $\mathbf{x}$'i $(\mathbf{q}_k \cdot \mathbf{x})\mathbf{q}_k$'ye gönderir; bu, $\mathbf{x}$'in $\mathbf{q}_k$ doğrusu üzerine Bölüm 1'deki ortogonal izdüşümüdür. Böylece @eq:spectral-sum, $A$'nın nasıl etki ettiğini söyler: $\mathbf{x}$'i özvektör doğruları boyunca parçalara ayırın, her parçayı özdeğeriyle uzatın ve toplayın. @fig:spectral-rank-one bunu @fig:symmetric-opening içindeki $S$ matrisi için yapıyor.

::: figure fig:spectral-rank-one {fig=a1-spectral-rank-one width=0.95}
$S = 4\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + 2\mathbf{q}_2\mathbf{q}_2^{\mathsf T}$ ve $\mathbf{x} = (1, 0)$ için spektral toplamla $S\mathbf{x}$. (a) $\mathbf{x}$'in iki özvektör doğrusu üzerindeki $\mathbf{p}_1 = (\tfrac12, \tfrac12)$ ve $\mathbf{p}_2 = (\tfrac12, -\tfrac12)$ parçaları. (b) Parçalar $4\mathbf{p}_1 = (2, 2)$ ve $2\mathbf{p}_2 = (1, -1)$ olacak biçimde uzatılır. (c) Toplamları $S\mathbf{x} = (3, 1)$'dir.
:::

Spektral toplam, $A$'nın fonksiyonlarını kolaylaştırır. $P_jP_k = 0$ ve $P_k^2 = P_k$ olduğundan
$$ A^2 = \sum_k \lambda_k^2 P_k , \qquad A^m = Q\Lambda^mQ^{\mathsf T} = \sum_k \lambda_k^m P_k , $$
olur ve hiçbir özdeğer 0 değilse $A^{-1} = \sum_k \lambda_k^{-1}P_k$ olur. Bütün özdeğerler en az 0 ise $\sum_k \sqrt{\lambda_k}\, P_k$ matrisi simetriktir ve karesi $A$'dır. @exr:sym-square-root, bunun, özdeğerleri en az 0 olan bu türden tek karekök olduğunu gösterir.

Teorem, @sec:rayleigh kısmında kullanılan bir olguyu da verir. Simetrik bir matrisin bütün elemanlarının karelerinin toplamı, $A^{\mathsf T}A = A^2 = Q\Lambda^2Q^{\mathsf T}$ matrisinin köşegen elemanlarının toplamıdır. $Q\Lambda^2Q^{\mathsf T}$'nin $i$. köşegen elemanı $\sum_k q_{ik}^2\lambda_k^2$'dir ve $i$ üzerinden toplam $\sum_k \lambda_k^2$'dir, çünkü $Q$'nun her sütununun uzunluğu 1'dir. Böylece
$$ \sum_{i,j} a_{ij}^2 = \lambda_1^2 + \lambda_2^2 + \dots + \lambda_n^2 . $$ {#eq:sym-sum-squares}

::: check chk:sym-spectral
1. $\begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}$ matrisinin bir spektral ayrışımını bulun.
2. $\begin{bmatrix} 2 & 0 \\ 0 & 5 \end{bmatrix}$ matrisini bir spektral toplam olarak yazın. $P_1$ ve $P_2$ izdüşümleri nelerdir?
3. Simetrik bir matrisin özdeğerleri 2 ve $-1$, birim özvektörleri $\mathbf{q}_1 = (3, 4)/5$ ve $\mathbf{q}_2 = (-4, 3)/5$'tir. Matrisi bulun.
:::
