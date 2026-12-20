---
title: QR ile en küçük kareler
source: content/A1-linear-algebra/11-least-squares/04-least-squares-qr.md
source_hash: "879bc48c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu matrisi ve sağ tarafı alın:
$$ A = \begin{bmatrix} 1 & 1 \\ \varepsilon & 0 \\ 0 & \varepsilon \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 2 \\ \varepsilon \\ \varepsilon \end{bmatrix}, \qquad \varepsilon = 10^{-8} . $$
Sütunlar bağımsızdır ve $A\mathbf{x} = \mathbf{b}$ sisteminin kesin çözümü $\mathbf{x} = (1, 1)$'dir. Normal denklemlerin matrisi şudur:
$$ A^{\mathsf T}A = \begin{bmatrix} 1 + \varepsilon^2 & 1 \\ 1 & 1 + \varepsilon^2 \end{bmatrix} , $$
ve $\varepsilon^2 = 10^{-16}$'dır. Çift duyarlıkta $1 + 10^{-16}$ sayısı $1$'e yuvarlanır, çünkü $1$'in yanındaki sayılar ondan en az $2^{-53}$ uzaktadır ve $2^{-53} \approx 1.1 \cdot 10^{-16}$'dır. Bu yüzden bilgisayar $A^{\mathsf T}A$ matrisini dört elemanı de $1$ olan tekil matris olarak saklar ve normal denklemler başarısız olur. Oysa $A$ matrisinin kendisi hiç de sorunlu değildir. Bu matris Peter Läuchli'ye aittir. Bu kısım en küçük kareler problemlerini $A^{\mathsf T}A$ kullanmadan çözer.

## Üçgen sistem

::: theorem thm:least-squares-qr (QR ile en küçük kareler)
$A$, sütunları bağımsız olan $m \times n$ boyutlu bir matris olsun. $A = QR$ olsun; burada $Q$, sütunları ortonormal olan $m \times n$ boyutlu bir matris, $R$ ise üst üçgen ve tersinir bir matristir. $A\mathbf{x} = \mathbf{b}$ sisteminin en küçük kareler çözümü, şu üçgen sistemin çözümüdür:
$$ R\,\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b} . $$ {#eq:lsq-qr}
:::

::: proof
$Q^{\mathsf T}Q = I$ olduğundan @eq:lsq-normal-equations ile verilen normal denklemler $R^{\mathsf T}Q^{\mathsf T}QR\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$ olur, yani $R^{\mathsf T}R\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$. $R^{\mathsf T}$ matrisi tersinirdir, bu yüzden bu eşitlik ancak ve ancak $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ olduğunda sağlanır.
:::

::: lean thm:least-squares-qr
:::

@sec:householder kısmındaki Householder yöntemi daha fazlasını verir: $m \times m$ boyutlu bir ortogonal matris $Q$ ve üstteki $n \times n$ bloğu $R_1$ üst üçgen, diğer satırları 0 olan $m \times n$ boyutlu bir matris. Bu, ikinci bir ispat sağlar ve artığın büyüklüğünü gösterir. Ortogonal bir matris uzunlukları korur (@prop:orthogonal-matrix), bu yüzden her $\mathbf{x}$ için
$$ \lVert \mathbf{b} - A\mathbf{x} \rVert^2 = \lVert Q^{\mathsf T}\mathbf{b} - Q^{\mathsf T}A\mathbf{x} \rVert^2 = \left\lVert \begin{bmatrix} \mathbf{c}_1 \\ \mathbf{c}_2 \end{bmatrix} - \begin{bmatrix} R_1\mathbf{x} \\ \mathbf{0} \end{bmatrix} \right\rVert^2 = \lVert \mathbf{c}_1 - R_1\mathbf{x} \rVert^2 + \lVert \mathbf{c}_2 \rVert^2 , $$ {#eq:lsq-qr-split}
olur. Burada $\mathbf{c}_1$, $Q^{\mathsf T}\mathbf{b}$ vektörünün ilk $n$ elemanını, $\mathbf{c}_2$ ise kalan $m - n$ elemanını içerir. İkinci terim $\mathbf{x}$'e bağlı değildir. Birinci terim, $R_1\mathbf{x} = \mathbf{c}_1$ sisteminin çözümü için 0'dır, diğer her $\mathbf{x}$ için pozitiftir. Böylece en küçük kareler çözümü $R_1\hat{\mathbf{x}} = \mathbf{c}_1$ sistemini çözer ve hata karelerinin en küçük toplamı $\lVert \mathbf{c}_2 \rVert^2$'dir. Bunun için artığı hesaplamaya gerek yoktur.

::: example ex:lsq-qr-line (QR ile yay)
@eq:lsq-four-points içindeki dört nokta için $\mathbf{1} = (1, 1, 1, 1)$ ve $\mathbf{t} = (0, 1, 2, 3)$ sütunlarına Gram-Schmidt uygulamak şunu verir.

1. $r_{11} = \lVert \mathbf{1} \rVert = 2$ ve $\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$.
2. $r_{12} = \mathbf{q}_1 \cdot \mathbf{t} = 3$ ve $\mathbf{v}_2 = \mathbf{t} - 3\mathbf{q}_1 = (-1.5, -0.5, 0.5, 1.5)$.
3. $r_{22} = \lVert \mathbf{v}_2 \rVert = \sqrt5$ ve $\mathbf{q}_2 = \mathbf{v}_2/\sqrt5$.
4. $\mathbf{b} = (1, 2, 2, 4)$ için $Q^{\mathsf T}\mathbf{b} = (\mathbf{q}_1 \cdot \mathbf{b}, \mathbf{q}_2 \cdot \mathbf{b}) = (4.5, 4.5/\sqrt5)$.
5. $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ sistemi $2c + 3d = 4.5$ ve $\sqrt5\,d = 4.5/\sqrt5$ olur. Geriye doğru yerine koyma $d = 0.9$ ve $c = (4.5 - 2.7)/2 = 0.9$ verir.

Bu, @ex:lsq-regression içindeki doğrudur. $\mathbf{q}_2$ vektörü, $\mathbf{t} - \bar t\,\mathbf{1}$ vektörünün uzunluğuna bölünmüş hâlidir. Bu yüzden @eq:lsq-regression-line formülü, QR'nin başka sözcüklerle ifadesidir.
:::

## İki algoritma

::: algorithm alg:lsq-normal (Normal denklemlerle en küçük kareler)
1. $G \leftarrow A^{\mathsf T}A$ ve $\mathbf{c} \leftarrow A^{\mathsf T}\mathbf{b}$
2. $G\hat{\mathbf{x}} = \mathbf{c}$ sistemini yok etme ile çözün (ya da Bölüm 12'deki Cholesky ayrışımı ile)
3. $\hat{\mathbf{x}}$ vektörünü döndürün
:::

::: algorithm alg:lsq-qr (QR ile en küçük kareler)
1. $A = QR$ ayrışımını Householder yansımalarıyla bulun (@alg:householder-qr)
2. $i = 1, \dots, n$ için:
3. | $c_i \leftarrow \mathbf{q}_i \cdot \mathbf{b}$
4. $R\hat{\mathbf{x}} = \mathbf{c}$ sistemini geriye doğru yerine koyma ile çözün
5. $\hat{\mathbf{x}}$ vektörünü döndürün
:::

`lsq` paketindeki `Normal` ve `QR` Go fonksiyonları bu iki algoritmayı izler. Bölüm 10'daki `qr` paketinin matrislerini ve `Householder` fonksiyonunu kullanırlar. `Solve` fonksiyonu satır değiştirmeli yok etme yapar ve bir sütunda sıfırdan farklı pivot yoksa `ErrSingular` bildirir.

```go file=examples/A1/lsq/lsq.go region=normal
at := qr.Transpose(a)
g := qr.Mul(at, a) // the n by n matrix A^T A
c := make([]float64, len(at))
for i := range at {
    c[i] = qr.Dot(at[i], b) // entry i of A^T b
}
return Solve(g, c)
```

```go file=examples/A1/lsq/lsq.go region=qr
c := make([]float64, n)
for i := 0; i < n; i++ {
    c[i] = qr.Dot(qr.Column(q, i), b) // entry i of Q^T b
}
return BackSubstitute(r, c) // R x = c, with the top n rows of R
```

Kesin aritmetikte ikisi de aynı $\hat{\mathbf{x}}$ vektörünü verir. Maliyetleri birbirine yakındır. $A^{\mathsf T}A$ matrisini oluşturmak, simetrik olduğu için yaklaşık $mn^2$ işlem alır, $n \times n$ sistemi çözmek ise yaklaşık $\tfrac13 n^3$ işlem ekler. Householder QR yaklaşık $2mn^2 - \tfrac23 n^3$ işlem alır. Satır sayısı sütun sayısından çok büyük olan bir matris için normal denklemler yaklaşık yarı kadar iş ister.

Doğrulukları birbirine yakın değildir. Testler her iki yöntemi Läuchli matrisi üzerinde çalıştırır. `Normal` fonksiyonu, bu kısmın başında verilen nedenle `ErrSingular` döndürür. `QR` fonksiyonu $(1, 1)$ çözümünü $10^{-7}$'nin altında bir hatayla döndürür. Bu fonksiyonun ilk yansıması, $(1, 10^{-8}, 0)$ ilk sütununu yuvarlama hatası farkıyla $(-1, 0, 0)$'a gönderir. Küçük $\varepsilon$ elemanları $R$ içinde ve $Q^{\mathsf T}\mathbf{b}$ içinde kalır ve cevabı belirleyen onlardır. İkinci bir test, $[0, 1]$ aralığındaki 21 noktaya, bilinen bir polinomdan alınan verilerle, 10. dereceden bir polinom uydurur. QR katsayıları yaklaşık $10^{-11}$ bağıl hatayla bulur, normal denklemler ise yaklaşık $10^{-3}$ hatayla.

Nedeni $A^{\mathsf T}A$ içindeki kare almadır. $A$ matrisinin elemanları $\varepsilon$ büyüklüğünde bilgi taşır ve $A^{\mathsf T}A$ içinde bu bilgi $\varepsilon^2$ büyüklüğüne iner. Kayan noktalı sayılar, en büyük elemanlara göre sabit sayıda basamak tutar. Bu yüzden bilgisayar bilgiyi iki kat daha çabuk kaybeder. @sec:conditioning bunu koşul sayısı ile ölçer. Ayrışım $A$ matrisinin kendisi üzerinde çalışır ve hataların büyümesine yol açmayan ortogonal matrisler kullanır.

::: pitfall pit:lsq-qqt
$m > n$ olmak üzere, sütunları ortonormal olan $m \times n$ boyutlu bir $Q$ matrisi için $Q^{\mathsf T}Q = I_n$ olur ama $QQ^{\mathsf T} \neq I_m$ olur. Bu yüzden $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ eşitliğini soldan $Q$ ile çarpıp $A\hat{\mathbf{x}} = \mathbf{b}$ sonucuna varamazsınız. Elde ettiğiniz $A\hat{\mathbf{x}} = QQ^{\mathsf T}\mathbf{b}$ eşitliğidir ve $QQ^{\mathsf T}$, $C(A)$ üzerine izdüşüm matrisidir. Doğru cevap budur: uydurulan vektör $\mathbf{b}$ değil, $\mathbf{b}$'nin izdüşümüdür.
:::

::: pitfall pit:lsq-form-q
Bir yazılımın $Q$ matrisini matris olarak oluşturmasına gerek yoktur. $A$'yı ayrıştırırken yansımaları $\mathbf{b}$'ye de uygulayabilir, sanki $\mathbf{b}$ bir sütun daha imiş gibi. O zaman $Q^{\mathsf T}\mathbf{b}$ sonda ortaya çıkar. Go kodumuz kısa olduğu için $Q$ matrisini oluşturur. Büyük bir problemde $Q$'yu oluşturmak boşuna zaman ve bellek harcar.
:::

::: check chk:least-squares-qr
1. $A = QR$ olsun; $Q = \tfrac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \\ 1 & 1 \\ 1 & -1 \end{bmatrix}$ ve $R = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ ise $\mathbf{b} = (1, 0, 1, 2)$ için en küçük kareler çözümünü bulun.
2. @eq:lsq-qr-split içinde, $\mathbf{b}$ vektörü $C(A)$ içindeyse $\lVert \mathbf{c}_2 \rVert$ kaçtır?
3. Bir bilgisayar $1 + 10^{-16}$ sayısını neden $1$ olarak saklar, ama $1 + 10^{-8}$ sayısını $1$'den farklı bir sayı olarak saklar?
:::
