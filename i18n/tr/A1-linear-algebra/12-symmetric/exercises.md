---
title: Alıştırmalar
source: content/A1-linear-algebra/12-symmetric/exercises.md
source_hash: "23efa894"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sym-diagonalize-two {level=1}
Aşağıdaki matrislerin her biri için bir spektral ayrışım $A = Q\Lambda Q^{\mathsf T}$ bulun ve çarpımı açarak kontrol edin.

1. $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$
2. $\begin{bmatrix} 4 & -2 \\ -2 & 1 \end{bmatrix}$
:::

::: exercise exr:sym-diagonalize-three {level=1}
$A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{bmatrix}$ matrisinin özdeğerlerini ve özvektörlerden oluşan bir ortonormal tabanı bulun. $A$ matrisini @eq:spectral-sum biçiminde bir spektral toplam olarak yazın.
:::

::: exercise exr:sym-classify-forms {level=1}
Her kuadratik formun pozitif tanımlı mı, pozitif yarı tanımlı mı, negatif tanımlı mı yoksa belirsiz mi olduğuna karar verin.

1. $2x^2 + 2xy + y^2$
2. $x^2 - 6xy + y^2$
3. $4x^2 + 4xy + y^2$
4. $-x^2 + 2xy - 3y^2$
:::

::: exercise exr:sym-real-condition {level=1}
$a$ ve $b$ gerçek sayılar olmak üzere $A = \begin{bmatrix} 1 & a \\ b & 1 \end{bmatrix}$ olsun.

1. Hangi $a$, $b$ değerleri için $A$ matrisinin özdeğerleri gerçektir?
2. Hangi $a$, $b$ değerleri için $A$ matrisinin iki ortogonal özvektörü vardır?
:::

::: exercise exr:sym-five-tests {level=2}
$A = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 2 \\ 1 & 2 & 3 \end{bmatrix}$ olsun. @thm:positive-definite-tests teoreminin 4. ve 5. testleriyle $A$ matrisinin pozitif tanımlı olduğunu gösterin. Sonra $A = R^{\mathsf T}R$ olacak şekilde bir $R$ matrisi bulun, $\mathbf{x}^{\mathsf T}A\mathbf{x}$ enerjisini üç karenin toplamı olarak yazın ve özdeğerleri hesaplamadan çarpımlarını ve toplamlarını bulun.
:::

::: exercise exr:sym-conic {level=2}
Esas eksenleri bulun ve her eğriyi adlandırın. Elipsin yarı eksenlerini ve hiperbolün asimptotlarını verin.

1. $3x^2 + 2xy + 3y^2 = 8$
2. $2x^2 - 4xy - y^2 = 6$
:::

::: exercise exr:sym-cholesky-hand {level=2}
1. $A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 8 & 10 \\ 3 & 10 & 22 \end{bmatrix}$ matrisinin Cholesky ayrışımını @alg:cholesky ile bulun.
2. Bunu kullanarak $A\mathbf{x} = (4, 12, 25)$ denklemini çözün.
3. Algoritmayı $\begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 2 \\ 1 & 2 & 3 \end{bmatrix}$ matrisine uygulayın ve nerede durduğunu açıklayın. Bu matris için enerjisi negatif olan bir vektör bulun.
:::

::: exercise exr:sym-spectral-powers {level=2}
@ex:sym-ellipse örneğindeki matris olan $A = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$ verilsin.

1. $A = 6P_1 + P_2$ eşitliğini, $P_k = \mathbf{q}_k\mathbf{q}_k^{\mathsf T}$ izdüşümleriyle, $2 \times 2$ matrisler olarak yazın.
2. $A^m$ için bir formül verin ve spektral toplamdan $A^{-1}$ matrisini bulun.
3. Özdeğerleri pozitif olan ve $B^2 = A$ eşitliğini sağlayan simetrik $B$ matrisini bulun.
:::

::: exercise exr:sym-skew {level=2}
$A$ gerçek bir çarpık simetrik matris olsun, yani $A^{\mathsf T} = -A$.

1. Her gerçek $\mathbf{x}$ vektörü için $\mathbf{x}^{\mathsf T}A\mathbf{x} = 0$ olduğunu gösterin.
2. @thm:symmetric-real-eigenvalues teoreminin ispatını uyarlayarak $A$ matrisinin her özdeğerinin, $b$ gerçek olmak üzere $bi$ biçiminde olduğunu gösterin.
3. 2\. maddeyi $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ matrisi üzerinde kontrol edin.
:::

::: exercise exr:sym-rayleigh-bounds {level=2}
$K$, @ex:sym-second-difference örneğindeki matris olsun. Rayleigh bölümünü $\mathbf{x} = (1, -1, 1)$ ve $\mathbf{x} = (1, 1.4, 1)$ noktalarında hesaplayın. Bu iki sayı $K$ matrisinin özdeğerleri hakkında ne söylüyor? Gerçek özdeğerlerle karşılaştırın ve ikinci tahminin neden bu kadar yakın olduğunu açıklayın.
:::

::: exercise exr:sym-hessian {level=2}
$f$ fonksiyonunun birinci türevleri orijinde sıfırsa, orijin yakınında $f(\mathbf{x}) \approx f(\mathbf{0}) + \tfrac12 \mathbf{x}^{\mathsf T}H\mathbf{x}$ olur. Burada $H$, orijindeki ikinci türevlerin simetrik matrisidir. Aşağıdaki her fonksiyonun birinci türevleri $(0, 0)$ noktasında sıfırdır. $H$ matrisini kullanarak $(0, 0)$ noktasının yerel minimum mu, yerel maksimum mu yoksa eyer noktası mı olduğuna karar verin.

1. $f(x, y) = x^2 + 3xy + y^2$
2. $g(x, y) = x^2 + xy + y^2 + x^4$
3. $h(x, y) = -x^2 + xy - y^2$
:::

::: exercise exr:sym-jacobi-rotation {level=2}
$A = \begin{bmatrix} 4 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$ olsun.

1. $(1, 2)$ elemanını sıfır yapan dönme için @eq:jacobi-angle içindeki $\tau$, $t$, $c$ ve $s$ değerlerini bulun.
2. $J^{\mathsf T}AJ$ matrisini üç ondalık basamakla hesaplayın ve $\operatorname{off}(A)^2$ değerinin 4'ten 2'ye düştüğünü kontrol edin.
3. $(1, 3)$ elemanı dönmeden önce sıfırdı. Dönmeden sonra kaçtır ve neden değişti?
:::

::: exercise exr:sym-cholesky-tridiagonal {level=2 compute=true}
$K_n$, köşegeninde 2, köşegenin yanında $-1$ bulunan $n \times n$ ikinci fark matrisi olsun.

1. Cholesky çarpanının yalnızca iki sıfırdan farklı köşegeni olduğunu ve $l_{kk} = \sqrt{(k + 1)/k}$, $l_{k+1,k} = -\sqrt{k/(k + 1)}$ olduğunu gösterin. @eq:pivot-minors eşitliğini ve $\det K_k = k + 1$ sonucunu kullanın.
2. $K_{100}$ matrisini ayrıştıran ve bu elemanları ve sıfırları kontrol eden, `chol` paketi için bir Go testi yazın.
:::

::: exercise exr:sym-ata {level=3 lean=true}
$A$, $m \times n$ boyutlu gerçek bir matris olsun.

1. $A^{\mathsf T}A$ matrisinin pozitif yarı tanımlı olduğunu gösterin.
2. $A^{\mathsf T}A$ matrisinin ancak ve ancak $A$'nın sütunları bağımsızsa pozitif tanımlı olduğunu gösterin.
3. $AA^{\mathsf T}$ ne zaman pozitif tanımlıdır? $m \neq n$ iken $A^{\mathsf T}A$ ve $AA^{\mathsf T}$ matrislerinin ikisi birden pozitif tanımlı olabilir mi?
:::

::: exercise exr:sym-sum-pd {level=3 lean=true}
$A$ ve $B$, $n \times n$ boyutlu pozitif tanımlı matrisler olsun.

1. $A + B$ matrisinin pozitif tanımlı olduğunu gösterin.
2. $A^{-1}$ matrisinin pozitif tanımlı olduğunu gösterin.
3. $C$, $n \times k$ boyutlu olsun. $C^{\mathsf T}AC$ matrisinin ancak ve ancak $C$'nin sütunları bağımsızsa pozitif tanımlı olduğunu gösterin.
4. $AB$ pozitif tanımlı mıdır? $A = \begin{bmatrix} 1 & 0 \\ 0 & 4 \end{bmatrix}$ ve $B = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ ile deneyin.
:::

::: exercise exr:sym-square-root {level=3}
$A$ pozitif yarı tanımlı olsun. $B^2 = A$ eşitliğini sağlayan pozitif yarı tanımlı tek bir $B$ matrisi olduğunu gösterin.
:::

::: exercise exr:sym-courant-fischer {level=4 source=hornjohnson2013}
$A$ simetrik olsun, özdeğerleri $\lambda_1 \ge \dots \ge \lambda_n$ ve ortonormal özvektörleri $\mathbf{q}_1, \dots, \mathbf{q}_n$ olsun. Courant ve Fischer'in minimaks ilkesini ispatlayın:
$$ \lambda_k = \max_{\dim V = k} \; \min_{\mathbf{x} \in V, \, \mathbf{x} \neq \mathbf{0}} R(\mathbf{x}) , $$
burada $V$, $\mathbb{R}^n$ içindeki $k$ boyutlu alt uzaylar üzerinde dolaşır. $k = 1$ için bu, @thm:rayleigh teoremidir. $E$ simetrik olduğunda $A + E$ matrisinin özdeğerlerinin $A$ matrisinin özdeğerlerinden en fazla $E$ matrisinin en büyük $|\lambda|$ değeri kadar farklı olduğunu göstermek için bunu kullanın.
:::

::: exercise exr:sym-sylvester-semidefinite {level=4 source=hornjohnson2013}
$A$ matrisinin bir [esas minör]{.idx}ü, satırları ve sütunları $i_1 < \dots < i_k$ olan alt matrisin determinantıdır. İndisler herhangi bir biçimde seçilebilir.

1. Pozitif yarı tanımlı bir matrisin bütün esas minörlerinin en az 0 olduğunu gösterin.
2. Pozitif yarı tanımlı olmayan ama bütün öncü esas minörleri en az 0 olan simetrik bir $3 \times 3$ matris bulun.
3. 1\. maddenin karşıtını ispatlayın. $\det(tI + A) = t^n + E_1t^{n-1} + \dots + E_n$ eşitliğini kullanın. Burada $E_k$, $k$ boyutlu esas minörlerin toplamıdır.
:::

## Konuşalım

- Simetrik bir matrisin neden bir iç çarpımın bir yanından öbür yanına geçebildiğini ve bu tek kuralın @thm:symmetric-real-eigenvalues teoreminin iki maddesini nasıl verdiğini bir arkadaşınıza açıklayın. Sonra simetrik olmayan ama yine de ortogonal özvektörleri olan bir matris bulmaya çalışın.
- Bir arkadaşınızla, @fig:conic-classification içindeki birkaç $(a, c)$ noktası için $ax^2 + 2xy + cy^2 = 1$ eğrilerini çizin. Biriniz noktayı seçsin, öbürünüz hesaplamadan önce eğriyi tahmin etsin.
- @thm:positive-definite-tests teoremindeki beş testten hangisini $2 \times 2$ bir matris için, elle $10 \times 10$ bir matris için ve bilgisayarda 1000 mertebeli bir matris için kullanacağınızı tartışın.
- Küçük bir proje: Go dilindeki `Cholesky` fonksiyonunun ve Bölüm 3'teki yok etme yönteminin süresini, 200, 400 ve 800 mertebeli aynı pozitif tanımlı matrisler üzerinde ölçün. Sürelerin oranını işlem sayılarının oranıyla karşılaştırın.
