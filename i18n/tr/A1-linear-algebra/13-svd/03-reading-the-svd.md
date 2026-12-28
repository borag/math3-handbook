---
title: Ayrışımı okumak
source: content/A1-linear-algebra/13-svd/03-reading-the-svd.md
source_hash: "27ed7177"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tekil değer ayrışımı, ilk bölümlerdeki soruların çoğunun cevabını içinde taşır. Rank, dört alt uzayın tabanları, determinant ve ters, üç çarpandan okunabilir.

::: theorem thm:svd-rank (SVD ve dört alt uzay)
$A = U\Sigma V^{\mathsf T}$, $m \times n$ boyutlu $A$ matrisinin, $r$ tane pozitif tekil değeri olan bir tekil değer ayrışımı olsun. O zaman $r$, $A$'nın rankıdır ve

1. $\mathbf{v}_1, \dots, \mathbf{v}_r$, satır uzayı $C(A^{\mathsf T})$'nin bir ortonormal tabanıdır;
2. $\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$, sıfır uzayı $N(A)$'nın bir ortonormal tabanıdır;
3. $\mathbf{u}_1, \dots, \mathbf{u}_r$, sütun uzayı $C(A)$'nın bir ortonormal tabanıdır;
4. $\mathbf{u}_{r+1}, \dots, \mathbf{u}_m$, sol sıfır uzayı $N(A^{\mathsf T})$'nin bir ortonormal tabanıdır.
:::

::: proof
$V$ ortogonal olduğu için $AV = U\Sigma$ eşitliği her $i$ için $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$ verir; burada $i > r$ için $\sigma_i = 0$'dır. Aynı biçimde $A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$ eşitliği $A^{\mathsf T}\mathbf{u}_i = \sigma_i\mathbf{v}_i$ verir; yine $i > r$ için $\sigma_i = 0$'dır.

$A\mathbf{v}_1, \dots, A\mathbf{v}_n$ vektörleri $C(A)$ uzayını gerer. Bu vektörler $\sigma_1\mathbf{u}_1, \dots, \sigma_r\mathbf{u}_r$ ve sıfırlardır. Yani $\mathbf{u}_1, \dots, \mathbf{u}_r$ vektörleri $C(A)$ uzayını gerer ve ortonormal oldukları için doğrusal bağımsızdır. Bu, 3. maddeyi ve $r = \operatorname{rank} A$ eşitliğini ispatlar. Aynı gerekçe $A^{\mathsf T}$ ile uygulanırsa 1. madde ispatlanır.

$\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$ vektörleri $N(A)$ içindedir ve ortonormaldir, bu yüzden doğrusal bağımsızdır. Sayıları $n - r$'dir ve bu, @thm:rank-nullity gereğince $\dim N(A)$'ya eşittir. Dolayısıyla bunlar $N(A)$'nın bir tabanıdır, yani 2. madde doğrudur. 4. madde, sıfır uzayının boyutu $m - r$ olan $A^{\mathsf T}$ için 2. maddedir.
:::

::: lean thm:svd-rank
:::

Teorem dört alt uzayın ortonormal tabanlarını aynı anda verir ve onları eşler. @fig:svd-subspaces içindeki resim, Bölüm 5'teki temel alt uzaylar resminin tabanlar eklenmiş hâlidir. $A$ matrisi, satır uzayının $\mathbf{v}_i$ taban vektörünü, sütun uzayının $\mathbf{u}_i$ taban vektörünün $\sigma_i$ katına gönderir. Bu tabanlarda $A$'nın satır uzayına kısıtlaması $\Sigma_r$ köşegen matrisidir ve $\mathbb{R}^n$'nin geri kalanı sıfıra gider. @prop:fundamental-orthogonality önermesindeki satır uzayı ile sıfır uzayının ortogonalliği, $V$'nin sütunlarının ortogonalliği olarak görünür.

::: figure fig:svd-subspaces {fig=a1-svd-subspaces width=0.9}
@thm:svd-rank içindeki tabanlarla dört alt uzay. Sağ tekil vektörler $\mathbf{v}_1, \dots, \mathbf{v}_r$ satır uzayını, $\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$ sıfır uzayını gerer. Sol tekil vektörler $\mathbb{R}^m$'yi aynı biçimde böler. $A$, $\mathbf{v}_i$'yi $\sigma_i\mathbf{u}_i$'ye götürür, $A^{\mathsf T}$, $\mathbf{u}_i$'yi $\sigma_i\mathbf{v}_i$'ye geri götürür ve ikisi de diğer taban vektörlerini sıfıra gönderir.
:::

::: example ex:svd-subspaces
@ex:svd-tall içindeki uzun $B$ matrisi için rank 2'dir ve $V$'nin iki sütunu da pozitif tekil değerlere ait olduğundan $N(B) = \{\mathbf{0}\}$'dır. Sütun uzayı, $\mathbf{u}_1 = (2, 1, 1)/\sqrt6$ ve $\mathbf{u}_2 = (0, 1, -1)/\sqrt2$ vektörlerinin gerdiği düzlemdir. Sol sıfır uzayı ise $\mathbf{u}_3 = (1, -1, -1)/\sqrt3$ boyunca giden doğrudur. Bir $\mathbf{b}$ vektörü, ancak ve ancak $\mathbf{u}_3 \cdot \mathbf{b} = 0$ olduğunda, yani $b_1 = b_2 + b_3$ olduğunda $C(B)$ içindedir.
:::

## Rankı bir olan parçaların toplamı

İndirgenmiş biçim @eq:svd-reduced, $A$'yı rankı bir olan $r$ matrisin toplamı olarak yazar:
$$ A = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \sigma_2\mathbf{u}_2\mathbf{v}_2^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T} . $$ {#eq:svd-rank-one-sum}
Her $\mathbf{u}_i\mathbf{v}_i^{\mathsf T}$ parçası iki birim vektörün dış çarpımıdır, bu yüzden bütün elemanlarının büyüklüğü en çok 1'dir ve $\sigma_i$ çarpanı parçanın ne kadar ağır bastığını söyler. Parçalar birbirine iki yönden ortogonaldir: sütunları $\mathbf{u}_i$'lerden geçen ortogonal doğrular üzerindedir, satırları ise $\mathbf{v}_i$'lerden geçen ortogonal doğrular üzerindedir.

Sürekli kullandığımız örnek için iki parça şunlardır:
$$ \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix} = 3\sqrt5\,\frac{1}{\sqrt{20}}\begin{bmatrix} 1 & 1 \\ 3 & 3 \end{bmatrix} + \sqrt5\,\frac{1}{\sqrt{20}}\begin{bmatrix} 3 & -3 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 1.5 & 1.5 \\ 4.5 & 4.5 \end{bmatrix} + \begin{bmatrix} 1.5 & -1.5 \\ -0.5 & 0.5 \end{bmatrix} . $$
İlk parça daha büyüktür. İkinciyi atarsak rankı bir olan bir matris elde ederiz. @sec:low-rank kısmında gösterileceği gibi, bu iki normda $\sqrt5$ büyüklüğünde bir hata verir.

$A_k = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{v}_k^{\mathsf T}$ kısmi toplamları rankı $k$ olan matrislerdir. @fig:rank-one-sum içindeki resim bunları, sıfırlardan ve birlerden oluşan $8 \times 8$ boyutlu ve bir pencere resmi gibi çizilmiş bir matris için gösteriyor. Satırlarında yalnızca üç örüntü vardır, bu yüzden rankı 3'tür ve üç parça onu tam olarak yeniden kurar. İlk parça kaba biçimi şimdiden verir. @sec:image-compression kısmındaki resim sıkıştırmanın arkasındaki fikir budur.

::: figure fig:rank-one-sum {fig=a1-rank-one-sum width=0.95}
Üst satır: rankı 3 olan $8 \times 8$ boyutlu bir $A$ matrisinin üç parçası $\sigma_i\mathbf{u}_i\mathbf{v}_i^{\mathsf T}$; büyük elemanlar koyu olacak şekilde resim olarak çizilmiştir. Alt satır: $A_1$, $A_2$ ve $A_3 = A$ kısmi toplamları. Her parça bir dış çarpım olduğundan, aynı satır ya da sütun örüntüsünün çizgileri boyunca sabittir.
:::

## Determinant, ters ve kuvvetler

Kare bir $A = U\Sigma V^{\mathsf T}$ matrisi için determinant $\det A = \det U \det\Sigma \det V$'dir ve $\det U$ ile $\det V$ değerleri $\pm 1$'dir. Dolayısıyla
$$ |\det A| = \sigma_1\sigma_2\cdots\sigma_n . $$ {#eq:svd-det}
Dönmeler ve yansımalar hacmi değiştirmediği için @fig:svd-opening içindeki resimde hacim çarpanı, uzatmaların çarpımıdır. Sürekli kullandığımız örnek için $\det A = 15 = 3\sqrt5 \cdot \sqrt5$'tir.

$n$ tekil değerin hepsi pozitifse $A$ matrisi tersinirdir ve bu durumda
$$ A^{-1} = V\Sigma^{-1}U^{\mathsf T} = \frac{1}{\sigma_1}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} + \dots + \frac{1}{\sigma_n}\mathbf{v}_n\mathbf{u}_n^{\mathsf T} . $$ {#eq:svd-inverse}
$\mathbf{u}$ ile $\mathbf{v}$'nin rolleri yer değiştirir ve $A^{-1}$'in en büyük uzatması $1/\sigma_n$'dir. $A$'nın küçük bir tekil değeri, büyük bir ters demektir. @sec:norms bunu bir duyarlılık ölçüsüne dönüştürür, @sec:pseudoinverse ise formülü bütün matrislere genişletir.

SVD, kuvvetleri spektral ayrışımın verdiği gibi vermez: $A^2 = U\Sigma V^{\mathsf T}U\Sigma V^{\mathsf T}$'dir ve $V^{\mathsf T}U$ genel olarak birim matris değildir. Buna karşılık $A^{\mathsf T}A = V\Sigma^{\mathsf T}\Sigma V^{\mathsf T}$ ve $AA^{\mathsf T} = U\Sigma\Sigma^{\mathsf T}U^{\mathsf T}$ çarpımlarını verir. Bunlar, özdeğerleri $\sigma_i^2$ ve sıfırlar olan iki simetrik matrisin spektral ayrışımlarıdır.

::: check chk:svd-reading
1. $5 \times 3$ boyutlu bir matrisin tekil değerleri 4, 2, 0'dır. Dört alt uzayının boyutları nedir?
2. @ex:svd-tall içinde $U$ ve $V$'nin hangi sütunları $B$'nin sol sıfır uzayının tabanını, hangileri sıfır uzayının tabanını verir?
3. $3 \times 3$ boyutlu bir matrisin tekil değerleri 5, 2, 0.1'dir. $|\det A|$ kaçtır ve $A^{-1}$'in en büyük tekil değeri kaçtır?
:::
