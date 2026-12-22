---
title: SVD ile PCA
source: content/A1-linear-algebra/14-data-pca/04-pca-svd.md
source_hash: "350571d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kovaryans matrisi $S = X_c^{\mathsf T}X_c/(N - 1)$ ile verilir. Bölüm 13, $A^{\mathsf T}A$ matrisinin özvektörlerini $A$'nın SVD'sinde bulmuştu. Bu yüzden temel doğrultular merkezlenmiş verinin SVD'sinden gelir ve $S$'ye gerek yoktur.

::: theorem thm:pca-svd (SVD ile PCA)
$X_c$, $N \times d$ boyutlu bir veri matrisinin merkezlenmiş verisi olsun. Tekil değer ayrışımı $X_c = U\Sigma W^{\mathsf T}$ ve tekil değerleri $\sigma_1 \ge \sigma_2 \ge \dots$ olsun. O zaman:

1. $W$'nin $\mathbf{w}_1, \dots, \mathbf{w}_d$ sütunları verinin temel doğrultularıdır;
2. $\mathbf{w}_k$ boyunca varyans $\lambda_k = \sigma_k^2/(N - 1)$ olur; $k > \min(N, d)$ için $\sigma_k = 0$'dır;
3. skorların matrisi $Z = X_cW = U\Sigma$ olur, yani $k$. doğrultudaki skorlar $\mathbf{z}_k = \sigma_k\mathbf{u}_k$ ile verilir.
:::

::: proof
$U^{\mathsf T}U = I$ olduğundan
$$ S = \frac{1}{N - 1}W\Sigma^{\mathsf T}U^{\mathsf T}U\Sigma W^{\mathsf T} = W\Bigl(\frac{1}{N - 1}\Sigma^{\mathsf T}\Sigma\Bigr)W^{\mathsf T} . $$
Parantez içindeki matris köşegendir ve köşegen elemanları $\sigma_k^2/(N - 1)$ azalan sıradadır. $W$ ise ortogonaldir. Bu yüzden bu, $S$'nin bir spektral ayrışımıdır ve 1. ile 2. maddeler buradan çıkar. 3. madde için $X_cW = U\Sigma W^{\mathsf T}W = U\Sigma$ olur ve $U\Sigma$'nın $k$. sütunu $\sigma_k\mathbf{u}_k$'dir.
:::

::: lean thm:pca-svd
:::

Teorem, pozitif varyanslı doğrultuların sayısına da bir sınır koyar. $X_c$'nin rankı en çok $d$'dir ve en çok $N - 1$'dir, çünkü $d$ sütunu, $\mathbb{R}^N$'de toplamı 0 olan vektörlerin alt uzayında yer alır. Bu yüzden $\lambda_k$'lerden en çok $\min(N - 1, d)$ tanesi pozitiftir. İki noktanın pozitif varyanslı tek bir doğrultusu vardır: bir noktadan ötekine giden doğrultu.

::: example ex:pca-five-svd
Beş nokta için @ex:pca-five-directions, $\lambda_1 = 9$ ve $\lambda_2 = 1$ verir. Bu yüzden $\sigma_1 = \sqrt{4 \cdot 9} = 6$ ve $\sigma_2 = \sqrt{4 \cdot 1} = 2$ olur. Sol tekil vektörler, skorların tekil değerlere bölünmesiyle bulunur:
$$ \mathbf{u}_1 = \frac{\mathbf{z}_1}{6} = \frac{1}{3\sqrt2}(-3, -1, 0, 2, 2), \qquad \mathbf{u}_2 = \frac{\mathbf{z}_2}{2} = \frac{1}{\sqrt2}(0, 0, 0, 1, -1) . $$
İkisinin de uzunluğu 1'dir ve $X_c = 6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + 2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$ olur.
:::

## Algoritma

::: algorithm alg:pca (Temel bileşenler analizi)
Girdi: $N \ge 2$ olan, $N \times d$ boyutlu bir veri matrisi $X$.

1. $\mathbf{m} \leftarrow$ $X$'in satırlarının ortalaması; $X_c \leftarrow X - \mathbf{1}\mathbf{m}^{\mathsf T}$
2. ince SVD'yi hesaplayın: $X_c = U\Sigma W^{\mathsf T}$
3. her $k$ için $\lambda_k \leftarrow \sigma_k^2/(N - 1)$
4. $Z \leftarrow U\Sigma$, skorlar
5. $\mathbf{m}$'yi, $W$ doğrultularını, $\lambda_k$ varyanslarını ve $Z$ skorlarını döndürün
:::

Go'da `PCA` fonksiyonu algoritmayı izler. `Centre` fonksiyonunu ve Bölüm 13'teki `examples/A1/svd` paketinin `SVD` fonksiyonunu çağırır. `SVD` fonksiyonu ince SVD'yi @alg:svd-jacobi içindeki tek taraflı Jacobi yöntemiyle hesaplar:

```go file=examples/A1/pca/pca.go region=svd
mean, xc := Centre(x)
u, sigma, w, _ := svd.SVD(xc) // xc = U Σ W^T
n := float64(len(x))
variances := make([]float64, len(sigma))
for k, s := range sigma {
    variances[k] = s * s / (n - 1)
}
```

Sonra @pit:pca-sign içinde anlatıldığı gibi işaretleri sabitler ve skorları hesaplar:

```go file=examples/A1/pca/pca.go region=scores
scores := make(Matrix, len(u))
for i := range u {
    scores[i] = make([]float64, len(sigma))
    for k, s := range sigma {
        scores[i][k] = u[i][k] * s // the row i of U Σ
    }
}
```

Paketin testleri `PCA` fonksiyonunu beş nokta üzerinde çalıştırır ve $(4, 5)$ ortalamasını, 9 ve 1 varyanslarını, $(1, 1)/\sqrt2$ doğrultusunu ve @ex:pca-five-directions içindeki skorları kontrol eder.

## Neden kovaryans matrisi değil

$S$'yi `Covariance` ile hesaplayıp Bölüm 12'deki Jacobi yöntemi gibi bir özdeğer programına da verebilirsiniz. Orta büyüklükteki veride ve birbirine yakın büyüklükte varyanslarda iki yol aynı sayıları verir. SVD yolu iki durumda daha iyidir.

Birinci durum doğruluktur. $S$'nin özdeğerlerinin $\lambda_1/\lambda_d$ oranı, $X_c$'nin tekil değerlerinin $\sigma_1/\sigma_d$ oranının karesidir. @sec:conditioning bunu normal denklemler için bulmuştu. En büyük varyansın yaklaşık $10^{-16}$ katı olan bir varyans, $S$'nin elemanlarındaki yuvarlama hatalarının düzeyindedir. Bu yüzden $S$'ye uygulanan bir özdeğer programı onun tek bir doğru basamağını bile vermez. @ex:svd-lauchli bunu küçük bir matriste gösterir. $X_c$'nin SVD'si karekökler olan $\sigma_k$ ile çalışır ve aynı küçük varyansı birkaç doğru basamakla bulur. Küçük varyanslar, birbirine bağlı özellikleri ararken önemlidir: 0'a yakın bir varyans, özelliklerin bir bileşiminin neredeyse sabit olduğunu söyler.

İkinci durum biçimdir. $64 \times 64$ piksellik $N = 100$ resimden oluşan bir kümede $d = 4096$ özellik vardır. Bu durumda $S$'nin yaklaşık $1.7 \cdot 10^7$ elemanı olur ve onu oluşturmak yaklaşık $Nd^2 \approx 1.7 \cdot 10^9$ çarpma ister. $X_c$'nin ince SVD'si yalnızca 100 tekil vektöre ihtiyaç duyar ve Jacobi yöntemi uzunluğu 4096 olan 100 sütun üzerinde çalışır. @exr:pca-eigenfaces bunu kullanır.

::: check chk:pca-svd
1. 11 örneğin merkezlenmiş verisinin tekil değerleri 10, 5 ve 0'dır. Temel doğrultular boyunca varyansları ve toplam varyansı bulun.
2. Bir veri matrisinde $N = 3$ ve $d = 5$'tir. Pozitif varyanslı en çok kaç temel doğrultu vardır?
3. @ex:pca-five-svd içinde $6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + 2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$ matrisinin 4. satırının $(1, 3)$ olduğunu kontrol edin.
:::
