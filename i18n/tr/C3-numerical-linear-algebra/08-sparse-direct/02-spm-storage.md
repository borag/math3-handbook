---
title: Depolama
source: content/C3-numerical-linear-algebra/08-sparse-direct/02-spm-storage.md
source_hash: "c59512f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir seyrek program yalnızca sıfırdan farklı olabilecek elemanları depolar. Bu elemanların $(i, j)$ konumlarının kümesi matrisin **seyreklik deseni** (sparsity pattern) olur ve $\operatorname{nnz}(A)$ bunların sayısıdır. Depolanan bir eleman yine de 0 değerini tutabilir.

## Üç biçim

Koordinat biçimi ya da [üçlü biçim]{.idx}, uzunluğu $\operatorname{nnz}(A)$ olan `Row`, `Col` ve `Val` adlı üç diziyi herhangi bir sırada depolar. Oluşturması en kolay biçimdir, çünkü bir sonlu elemanlar programı her katkıyı yeni bir üçlü olarak ekler. Ama bir satırı ya da bir sütunu bulmanın hızlı bir yolu yoktur.

::: definition def:spm-csr (Sıkıştırılmış seyrek satır biçimi)
$A$, satırları ve sütunları 0'dan başlayarak sayılan $n \times n$ bir matris olsun. $A$'nın **sıkıştırılmış seyrek satır biçimi** (compressed sparse row format) üç dizidir. `Val`, depolanan değerleri satır satır tutar ve `Col[p]`, `Val[p]` değerinin sütunudur. `RowPtr` dizisinin uzunluğu $n + 1$'dir, `RowPtr[0]` $= 0$'dır ve $i$ satırının elemanları $\mathrm{RowPtr}[i] \le p < \mathrm{RowPtr}[i + 1]$ koşulunu sağlayan elemanlardır. Böylece `RowPtr[n]` $= \operatorname{nnz}(A)$ olur. Her satırda sütunlar artan sıradadır.
:::

::: lean def:spm-csr
:::

Kısa adı CSR'dir. @fig:spm-csr içindeki resim, 5 mertebeli bir matrisin dizilerini gösterir.

::: figure fig:spm-csr {fig=c3-spm-csr width=0.95}
13 sıfırdan farklı elemanı olan 5 mertebeli bir matris ve onun 0'dan başlayarak sayılan sıkıştırılmış seyrek satır biçimi. `Col` ve `Val` dizileri elemanları satır satır sıralar. `RowPtr` $= (0, 2, 4, 7, 11, 13)$ dizisinden çıkan oklar her satırın ilk elemanını gösterir ve son gösterici eleman sayısıdır.
:::

Örnek: @fig:spm-csr içindeki resimde 3. satır $(1, 0, 2, 7, 3)$'tür. Bu satır dizilerin 7, 8, 9 ve 10 numaralı elemanlarıdır: 0, 2, 3, 4 sütunlarındaki 1, 2, 7, 3 değerleri.

**Sıkıştırılmış seyrek sütun biçimi** (compressed sparse column format) ya da CSC, matrisi aynı şekilde sütun sütun depolar ve `ColPtr`, `Row` ile `Val` dizilerini kullanır. Bu, $A^{\mathsf T}$'nin CSR biçimidir. Bir program, her sütunun elemanlarını sayarak bir biçimi diğerine $O(n + \operatorname{nnz}(A))$ işlemde dönüştürür (@exr:spm-transpose). Seyrek Cholesky programları $A$'nın alt üçgenini ve $L$ çarpanını sütun sütun depolar.

## Vektörle çarpım

$y = Ax$ çarpımı, bir seyrek matris üzerindeki en sık işlemdir. Bölüm 9-13'teki yinelemeli yöntemleri $A$'dan başka hiçbir şey istemez.

::: algorithm alg:spm-csr-matvec (Sıkıştırılmış seyrek satır biçiminde y = Ax çarpımı)
1. $i = 0, \dots, n - 1$ için
2. | $s \leftarrow 0$
3. | $p = \mathrm{RowPtr}[i], \dots, \mathrm{RowPtr}[i + 1] - 1$ için
4. | | $s \leftarrow s + \mathrm{Val}[p] \cdot x[\mathrm{Col}[p]]$
5. | $y[i] \leftarrow s$
:::

```go file=examples/C3/sparse/sparse.go region=csr-matvec
for i := 0; i < A.N; i++ {
    s := 0.0
    for p := A.RowPtr[i]; p < A.RowPtr[i+1]; p++ {
        s += A.Val[p] * x[A.Col[p]]
    }
    y[i] = s
}
```

::: proposition prop:spm-csr-matvec (Çarpımın maliyeti) {lean="none: a count of flops and of stored numbers, and the book has no model of the cost of an algorithm in Lean"}
@alg:spm-csr-matvec, $y = Ax$ değerini hesaplar. Depolanan her elemanı bir kez okur ve $2 \operatorname{nnz}(A)$ flop tutar. Sıkıştırılmış seyrek satır biçimi $\operatorname{nnz}(A)$ sayı, $\operatorname{nnz}(A)$ sütun indisi ve $n + 1$ gösterici alır.
:::

::: proof
$\mathrm{RowPtr}[i] \le p < \mathrm{RowPtr}[i + 1]$ aralıkları, $0, \dots, \operatorname{nnz}(A) - 1$ indislerini her satır için bir tane olmak üzere ayrık parçalara böler. Böylece iç döngü depolanan her elemanı kendi satırı için bir kez ziyaret eder ve $a_{ij} x_j$ değerini ekler. Satırın öbür elemanları 0'dır, bu yüzden $s = (Ax)_i$ olur. Her ziyaret bir çarpma ve bir toplama tutar.
:::

$x$'e erişim `Col` üzerinden yapılır, bu yüzden her flop için bellekten bir değer ve bir indis gerekir. Bu, çarpımı flop başına yoğun işlemlerden çok daha yavaş yapar.

## Bir desenin resmi

Bir matrisin **spy grafiği** (spy plot), depolanan her eleman için $(i, j)$ konumuna bir nokta koyar ve $i$ satırı yukarıdan başlayarak sayılır. @fig:spm-opening içindeki resim bir örnektir. Bant, bloklar ya da yoğun satırlar gibi yapıyı gösterir ama değerleri göstermez.

En basit yapı bir banttır. $\lvert i - j \rvert > \beta$ için $a_{ij} = 0$ olan simetrik bir matriste $\beta$'ya yarı bant genişliği deriz (@def:dls-band). Cholesky bandı korur (@prop:dls-band-lu), bu yüzden çarpan $n(\beta + 1)$ sayıya sığar ve yaklaşık $n \beta^{2}$ flop tutar.

Örnek: doğal sıradaki $k \times k$ ızgaranın 5 noktalı matrisinde $\beta = k$ olur, çünkü $v$ noktasının altındaki komşu $v + k$'dır (@exr:spm-half-bandwidth). Bant Cholesky yaklaşık $k^{3}$ sayı depolar ve yaklaşık $k^{4}$ flop tutar. Ama $A$'nın bir satırında, bandın $2k + 1$ yeri arasında yalnızca 5 sıfırdan farklı eleman vardır. Bölümün geri kalanı, bandın hangi elemanlarının dolduğunu ve başka sıralamaların nasıl daha iyi sonuç verdiğini sorar.

::: pitfall pit:spm-insert
Bir CSR matrisini elemanları tek tek ekleyerek oluşturmayın. Her ekleme sonraki bütün elemanları kaydırır, bu yüzden $\operatorname{nnz}(A)$ ekleme $O(\operatorname{nnz}(A)^{2})$ işlem tutabilir. Üçlüleri biriktirin ve sonda bir kez dönüştürün.
:::

::: check chk:spm-storage
1. $\operatorname{diag}(1, 2, 3)$ köşegen matrisinin CSR dizilerini 0'dan başlayarak yazın.
2. $10^{6}$ mertebeli bir matrisin her satırında 7 sıfırdan farklı eleman vardır. Her sayı ve her indis için 8 bayt alınırsa CSR biçimi kaç bayt tutar?
3. 5\. sütunun bütün elemanlarını bulmak için üç biçimden hangisini kullanırsınız? Yeni bir eleman eklemek için hangisini?
:::
