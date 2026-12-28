---
title: Cholesky ayrışımı
source: content/A1-linear-algebra/12-symmetric/05-cholesky.md
source_hash: "18f8d51e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:positive-definite-tests ispatında, $D$ köşegeninde pozitif pivotlar bulunan $A = LDL^{\mathsf T}$ ayrışımını bulmuştuk. $D$'yi iki karekökün çarpımı olarak yazın, $D = \sqrt D\sqrt D$, ve birini her tarafa verin: $A = (L\sqrt D)(L\sqrt D)^{\mathsf T}$. $L\sqrt D$ matrisi alt üçgendir ve köşegeninde pivotların karekökleri bulunur.

::: definition def:cholesky-factorization (Cholesky ayrışımı)
Bir kare $A$ matrisinin **Cholesky ayrışımı** (Cholesky factorization), $L$'nin köşegeni pozitif elemanlardan oluşan bir alt üçgen matris olduğu $A = LL^{\mathsf T}$ ayrışımıdır.
:::

::: lean def:cholesky-factorization
:::

::: theorem thm:cholesky (Cholesky ayrışımı)
Gerçek simetrik bir matrisin ancak ve ancak pozitif tanımlıysa bir Cholesky ayrışımı vardır ve bu durumda ayrışım tektir.
:::

::: proof
$L$'nin köşegeni pozitif olmak üzere $A = LL^{\mathsf T}$ ise $L$ tersinirdir. Bu yüzden devriği $R = L^{\mathsf T}$ matrisinin sütunları bağımsızdır ve @thm:positive-definite-tests teoreminin 3. testine göre $A = R^{\mathsf T}R$ pozitif tanımlıdır. Tersine, pozitif tanımlı bir $A$ için @eq:ldlt gereğince pozitif pivotlu $A = LDL^{\mathsf T}$ vardır ve $L\sqrt D$ bir Cholesky çarpanıdır.

Teklik için, köşegenleri pozitif iki alt üçgen çarpanla $LL^{\mathsf T} = MM^{\mathsf T}$ olsun. O zaman $M^{-1}L = M^{\mathsf T}(L^{\mathsf T})^{-1}$ olur. Sol taraf alt üçgen, sağ taraf üst üçgendir. Bu yüzden ikisi de aynı $E$ köşegen matrisine eşittir ve $L = ME$ olur. O zaman $MM^{\mathsf T} = LL^{\mathsf T} = ME^2M^{\mathsf T}$ olduğundan $E^2 = I$ bulunur. $E$'nin köşegen elemanları $l_{kk}/m_{kk} > 0$ olduğundan $E = I$ ve $L = M$ olur.
:::

::: lean thm:cholesky
:::

## Çarpanı hesaplamak

$L$'yi hesaplamak için önce $LDL^{\mathsf T}$'ye ihtiyacımız yoktur. $A$ ile $LL^{\mathsf T}$'nin alt üçgendeki elemanlarını karşılaştırın. $i \ge j$ için $LL^{\mathsf T}$'nin $(i, j)$ elemanı, $L$'nin $i$. ve $j$. satırlarının iç çarpımıdır ve $j$. satır $j$. sütunda biter:
$$ a_{jj} = l_{j1}^2 + \dots + l_{jj}^2 , \qquad a_{ij} = l_{i1}l_{j1} + \dots + l_{ij}l_{jj} \quad (i > j) . $$
$L$'nin sütunlarını soldan sağa doğru dolaşın. $j$. sütunda birinci denklem, $j$. satırın daha önce bulunan elemanlarından $l_{jj}$'yi verir. İkinci denklem ise onun altındaki her $l_{ij}$'yi verir.

::: algorithm alg:cholesky (Cholesky ayrışımı)
1. $j = 1, 2, \dots, n$ için
2. | $d = a_{jj} - (l_{j1}^2 + \dots + l_{j,j-1}^2)$ olsun
3. | $d \le 0$ ise durun: $A$ pozitif tanımlı değildir
4. | $l_{jj} = \sqrt d$ olsun
5. | $i = j + 1, \dots, n$ için $l_{ij} = \bigl(a_{ij} - (l_{i1}l_{j1} + \dots + l_{i,j-1}l_{j,j-1})\bigr) / l_{jj}$ olsun
6. $L$'yi döndürün
:::

2\. adımdaki $d$ sayısı yok etme işleminin $d_j$ pivotudur ve 3. adım @thm:positive-definite-tests teoreminin 5. testidir. Böylece algoritma $A$'nın pozitif tanımlı olup olmadığına karar verir ve bu, karar vermenin en ucuz yoludur.

::: example ex:sym-cholesky (Bir Cholesky ayrışımı)
$A = \begin{bmatrix} 4 & 2 & 2 \\ 2 & 5 & 3 \\ 2 & 3 & 6 \end{bmatrix}$ olsun. 1. sütun: $l_{11} = \sqrt4 = 2$, $l_{21} = 2/2 = 1$, $l_{31} = 2/2 = 1$. 2. sütun: $l_{22} = \sqrt{5 - 1^2} = 2$ ve $l_{32} = (3 - 1 \cdot 1)/2 = 1$. 3. sütun: $l_{33} = \sqrt{6 - 1^2 - 1^2} = 2$. Böylece
$$ \begin{bmatrix} 4 & 2 & 2 \\ 2 & 5 & 3 \\ 2 & 3 & 6 \end{bmatrix} = \begin{bmatrix} 2 & 0 & 0 \\ 1 & 2 & 0 \\ 1 & 1 & 2 \end{bmatrix} \begin{bmatrix} 2 & 1 & 1 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{bmatrix} . $$
$A$'nın pivotları, $L$ köşegeninin kareleri olan $4, 4, 4$'tür. $A\mathbf{x} = (8, 10, 11)$ denklemini çözmek için önce $L\mathbf{y} = (8, 10, 11)$ denklemini yukarıdan başlayarak çözün: $\mathbf{y} = (4, 3, 2)$. Sonra $L^{\mathsf T}\mathbf{x} = \mathbf{y}$ denklemini aşağıdan başlayarak çözün: $\mathbf{x} = (1, 1, 1)$.
:::

Aşağıdaki Go fonksiyonu @alg:cholesky algoritmasını satır satır izler. $A$'nın yalnızca alt üçgenini okur.

```go file=examples/A1/chol/chol.go region=cholesky
n := len(a)
l := make(Matrix, n)
for i := range l {
    l[i] = make([]float64, n)
}
for j := 0; j < n; j++ {
    d := a[j][j] // the pivot: a_jj less the squares in row j of L
    for k := 0; k < j; k++ {
        d -= l[j][k] * l[j][k]
    }
    if d <= 0 {
        return nil, ErrNotPositive
    }
    l[j][j] = math.Sqrt(d)
    for i := j + 1; i < n; i++ { // column j of L below the diagonal
        s := a[i][j]
        for k := 0; k < j; k++ {
            s -= l[i][k] * l[j][k]
        }
        l[i][j] = s / l[j][j]
    }
}
return l, nil
```

$A\mathbf{x} = \mathbf{b}$ denklemini çözmek, @ex:sym-cholesky örneğindeki gibi iki üçgensel çözüm ister: $L$ ile ileri, $L^{\mathsf T}$ ile geri.

```go file=examples/A1/chol/chol.go region=solve
n := len(l)
y := make([]float64, n)
for i := 0; i < n; i++ { // L y = b
    s := b[i]
    for k := 0; k < i; k++ {
        s -= l[i][k] * y[k]
    }
    y[i] = s / l[i][i]
}
x := make([]float64, n)
for i := n - 1; i >= 0; i-- { // L^T x = y: column i of L is row i of L^T
    s := y[i]
    for k := i + 1; k < n; k++ {
        s -= l[k][i] * x[k]
    }
    x[i] = s / l[i][i]
}
return x
```

## Maliyet ve doğruluk

5\. adımın iç döngüleri, $j$. sütunda köşegenin altındaki $n - j$ elemanın her biri için yaklaşık $j$ çarpma yapar. $j$ üzerinden toplam yaklaşık $\sum_j j(n - j) \approx n^3/6$ çarpma ve bir o kadar toplama, yani toplamda yaklaşık $n^3/3$ işlem eder. $LU$ için yok etme yaklaşık $\tfrac23 n^3$ işleme mal olur. Cholesky bunun yarısını kazandırır, çünkü simetri sayesinde yalnızca bir üçgeni hesaplar.

Ayrıca satır değiştirmeye de gerek yoktur. @sec:lu kısmında kısmi pivotlama, yuvarlama hatasının büyümesini önlemek için çarpanların büyüklüğünü en çok 1'de tutuyordu. Pozitif tanımlı bir matris için yukarıdaki birinci denklem $l_{j1}^2 + \dots + l_{jj}^2 = a_{jj}$ verir. Bu yüzden işlemlerin sırası ne olursa olsun, $L$'nin $j$. satırındaki hiçbir eleman $\sqrt{a_{jj}}$'den büyük olamaz. Elemanlar büyüyemez ve hesaplanan çarpan pivotlama olmadan da doğrudur [@higham2002, Bölüm 10].

Mühendislikteki sonlu elemanlar yönteminin matrisleri gibi büyük pozitif tanımlı matrisler çoğunlukla sıfırlardan oluşur. $L$ çarpanı, $A$'nın bir sıfırını yalnızca bazı konumlarda korur. @fig:cholesky-pattern, bilinmeyenlerin sırasına ne kadar şey bağlı olduğunu gösteriyor. Dolu bir satırı ve sütunu başta olan bir matris, dolu bir $L$ verir. Aynı matris, o satır ve sütun sona taşındığında, yeni sıfırdan farklı eleman içermeyen bir $L$ verir. Büyük seyrek matrisler için yazılan programlar, önce $L$'yi seyrek tutan bir bilinmeyen sırası seçer [@golubvanloan2013, Kısım 11.1].

::: figure fig:cholesky-pattern {fig=a1-cholesky-pattern width=0.95}
$8 \times 8$ pozitif tanımlı bir matrisin ve onun Cholesky çarpanının sıfırdan farklı elemanları. (a) İlk satırı ve ilk sütunu dolu olan ok biçiminde bir matris. (b) Çarpanı $L$ doludur: açık renkli hücreler, $A$'da sıfır olup $L$'de sıfır olmayan 21 elemandır. (c) Aynı matris, bilinmeyenler ters sırada alınmış hâliyle. (d) Çarpanı, $A$'nın sıfırlarını korur.
:::

::: pitfall pit:sym-cholesky-not-symmetric
Fonksiyon yalnızca alt üçgeni okur. Simetrik olmayan bir matris verilirse, hata vermeden, o alt üçgene sahip simetrik matrisin çarpanını döndürür. Fonksiyonu çağırmadan önce simetriyi kontrol edin ya da matrisi $R^{\mathsf T}R$ gibi onu simetrik yapan bir biçimde oluşturun.
:::

::: check chk:sym-cholesky
1. $\begin{bmatrix} 9 & 3 \\ 3 & 5 \end{bmatrix}$ matrisinin Cholesky çarpanını bulun.
2. @alg:cholesky algoritmasını $\begin{bmatrix} 1 & 2 \\ 2 & 3 \end{bmatrix}$ üzerinde çalıştırın. Nerede durur ve bu, matris hakkında ne söyler?
3. @alg:cholesky algoritması $n = 3$ için kaç çarpma yapar? @ex:sym-cholesky içinde sayın.
:::
