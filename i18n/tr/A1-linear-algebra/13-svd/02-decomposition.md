---
title: Ayrışım
source: content/A1-linear-algebra/13-svd/02-decomposition.md
source_hash: "364c5da4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:ellipse içindeki vektörler, kare olsun ya da olmasın, tersinir olsun ya da olmasın, her matris için vardır. Yalnızca sayıları değişir: rankı $r$ olan bir matrisin $r$ tane pozitif tekil değeri vardır ve diğer yönler $\mathbf{0}$'a gider.

::: definition def:singular-vectors (Tekil vektörler)
$A$ gerçek bir $m \times n$ matris ve $\sigma > 0$ onun tekil değerlerinden biri olsun. $\mathbb{R}^n$ içindeki $\mathbf{v}$ ve $\mathbb{R}^m$ içindeki $\mathbf{u}$ birim vektörleri için
$$ A\mathbf{v} = \sigma\mathbf{u} \qquad\text{ve}\qquad A^{\mathsf T}\mathbf{u} = \sigma\mathbf{v} $$
ise $\mathbf{v}$ vektörü $A$'nın $\sigma$ için bir **sağ tekil vektör**ü (right singular vector), $\mathbf{u}$ vektörü de bir **sol tekil vektör**üdür (left singular vector).
:::

::: lean def:singular-vectors
:::

İki denklem birlikte $A^{\mathsf T}A\mathbf{v} = \sigma A^{\mathsf T}\mathbf{u} = \sigma^2\mathbf{v}$ ve $AA^{\mathsf T}\mathbf{u} = \sigma^2\mathbf{u}$ verir. Yani sağ tekil vektörler $A^{\mathsf T}A$ matrisinin, sol tekil vektörler $AA^{\mathsf T}$ matrisinin özvektörleridir; ikisinde de özdeğer $\sigma^2$'dir. @sec:circle-to-ellipse kısmındaki örnekte $A^{\mathsf T}\mathbf{u}_1 = (3 + 12, 15)/\sqrt{10} = 15(1, 1)/\sqrt{10} = 3\sqrt5\,\mathbf{v}_1$ olur; tanımın istediği de budur.

::: theorem thm:svd (Tekil değer ayrışımı)
$A$, rankı $r$ olan gerçek bir $m \times n$ matris olsun. $m$ mertebeli bir $U$ ortogonal matrisi, $n$ mertebeli bir $V$ ortogonal matrisi ve $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$ sayıları vardır öyle ki şu eşitlikler sağlanır:
$$ A = U\Sigma V^{\mathsf T} , \qquad \Sigma = \begin{bmatrix} \operatorname{diag}(\sigma_1, \dots, \sigma_r) & 0 \\ 0 & 0 \end{bmatrix} \quad (m \times n) . $$ {#eq:svd}
$\sigma_i$ sayıları $A$'nın pozitif tekil değerleridir, $V$'nin $\mathbf{v}_1, \dots, \mathbf{v}_r$ sütunları ve $U$'nun $\mathbf{u}_1, \dots, \mathbf{u}_r$ sütunları bunlar için sağ ve sol tekil vektörlerdir ve $i > r$ için $A\mathbf{v}_i = \mathbf{0}$ olur.
:::

::: proof
$n$ mertebeli $A^{\mathsf T}A$ matrisi simetriktir. @thm:spectral-real gereğince bu matrisin özvektörlerinden oluşan bir $\mathbf{v}_1, \dots, \mathbf{v}_n$ ortonormal tabanı vardır ve bunları özdeğerler azalacak biçimde sıralarız: $\lambda_1 \ge \dots \ge \lambda_n$. @eq:svd-length-squared gereğince her $\lambda_i = \lVert A\mathbf{v}_i \rVert^2 \ge 0$ olur. $s$, pozitif özdeğerlerin sayısı olsun ve $i \le s$ için $\sigma_i = \sqrt{\lambda_i}$ ve $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$ alalım. @eq:svd-images-orthogonal gereğince $\mathbf{u}_1, \dots, \mathbf{u}_s$ vektörleri ortonormaldir ve $i > s$ için $A\mathbf{v}_i = \mathbf{0}$ olur.

@cor:orth-basis-exists gereğince $\mathbf{u}_1, \dots, \mathbf{u}_s$ listesi, $\mathbb{R}^m$ uzayının bir $\mathbf{u}_1, \dots, \mathbf{u}_m$ ortonormal tabanına tamamlanabilir. $U$ ve $V$ sütunları bu tabanlar olan matrisler olsun. O zaman $AV$ matrisinin sütunları $\sigma_1\mathbf{u}_1, \dots, \sigma_s\mathbf{u}_s, \mathbf{0}, \dots, \mathbf{0}$ olur ve $U\Sigma$ matrisinin sütunları da sütun sütun aynıdır. Yani $AV = U\Sigma$ ve $VV^{\mathsf T} = I$ olduğundan $A = U\Sigma V^{\mathsf T}$ olur.

$s = r$ olduğunu göstermek kaldı. $\mathbf{v}_i$ vektörleri $\mathbb{R}^n$ uzayının bir tabanı olduğundan $A\mathbf{v}_1, \dots, A\mathbf{v}_n$ vektörleri $C(A)$ sütun uzayını gerer. Bunlardan $\sigma_1\mathbf{u}_1, \dots, \sigma_s\mathbf{u}_s$ doğrusal bağımsızdır, geri kalanlar sıfırdır. Yani $s = \dim C(A) = r$ olur. Son olarak $A^{\mathsf T}\mathbf{u}_i = A^{\mathsf T}A\mathbf{v}_i/\sigma_i = \sigma_i\mathbf{v}_i$ olduğundan $\mathbf{u}_i$ ve $\mathbf{v}_i$ tekil vektörlerdir.
:::

::: lean thm:svd
:::

::: definition def:svd (Tekil değer ayrışımı)
$A$'nın @eq:svd biçimindeki bir ayrışımına $A$'nın bir **tekil değer ayrışımı** (singular value decomposition) denir; $U$ ve $V$ matrislerinin sütunları bu ayrışımın sol ve sağ tekil vektörleridir. $U$ ve $V$ matrislerinin yalnızca ilk $r$ sütununu tutmak **indirgenmiş tekil değer ayrışımı**nı (reduced singular value decomposition) verir:
$$ A = U_r\Sigma_rV_r^{\mathsf T} = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \sigma_2\mathbf{u}_2\mathbf{v}_2^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T} , $$ {#eq:svd-reduced}
burada $U_r$ matrisinin boyutu $m \times r$, $\Sigma_r = \operatorname{diag}(\sigma_1, \dots, \sigma_r)$ ve $V_r$ matrisinin boyutu $n \times r$'dir.
:::

::: lean def:svd
:::

Ayrışıma çoğu zaman SVD denir. İndirgenmiş biçim, $U$ ve $V$ matrislerinin $\Sigma$ içindeki sıfırlarla çarpılan sütunlarını atar. Bu sütunlar çarpımı değiştirmez ama tabanları tamamlar; @sec:reading-the-svd kısmı onları kullanır. @fig:svd-factors içindeki resim çarpanların biçimlerini gösteriyor. Programlar ince biçimi de kullanır: bu biçimde $U$ ve $V$ matrislerinin $p = \min(m, n)$ sütunu vardır ve $\Sigma$ matrisinin mertebesi $p$'dir. İnce biçim, tam biçimle indirgenmiş biçimin arasında kalır.

::: figure fig:svd-factors {fig=a1-svd-factors width=0.8}
Rankı 3 olan uzun bir matris ($6 \times 4$), kare ve tersinir bir matris ($4 \times 4$) ve rankı 3 olan geniş bir matris ($3 \times 5$) için $A = U\Sigma V^{\mathsf T}$ çarpanlarının biçimleri. $U$'nun koyu sütunları ve $V^{\mathsf T}$'nin koyu satırları indirgenmiş ayrışımı oluşturur. Açık renkliler, $\Sigma$ matrisinin sıfır satırları ve sütunlarıyla çarpılır; $\Sigma$ matrisinin sıfırdan farklı elemanları yalnızca koyu renkli $\sigma_1, \dots, \sigma_r$'dir.
:::

::: example ex:svd-square
$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ için @sec:circle-to-ellipse kısmındaki vektörler şunu verir:
$$ A = U\Sigma V^{\mathsf T} = \frac{1}{\sqrt{10}}\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}\begin{bmatrix} 3\sqrt5 & 0 \\ 0 & \sqrt5 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
Kontrol etmek için çarpın: iki skalerin çarpımı $1/\sqrt{20}$'dir, $\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}\begin{bmatrix} 3\sqrt5 & 3\sqrt5 \\ -\sqrt5 & \sqrt5 \end{bmatrix} = \sqrt5\begin{bmatrix} 6 & 0 \\ 8 & 10 \end{bmatrix}$ olur ve $\sqrt5/\sqrt{20} = \tfrac12$'dir. $U$ ve $V$ ikisi de dönmedir; @fig:svd-opening içindeki resim de bunu gösterir. $\det U = \det V = 1$ olduğundan determinant $\det A = 15 = \sigma_1\sigma_2$ olur.
:::

::: example ex:svd-tall
Rankı 2 olan $B = \begin{bmatrix} 1 & 1 \\ 0 & 1 \\ 1 & 0 \end{bmatrix}$ uzun matrisini alın. O zaman $B^{\mathsf T}B = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ matrisinin özdeğerleri 3 ve 1'dir; özvektörleri $\mathbf{v}_1 = (1, 1)/\sqrt2$ ve $\mathbf{v}_2 = (-1, 1)/\sqrt2$'dir. Yani $\sigma_1 = \sqrt3$ ve $\sigma_2 = 1$ olur ve
$$ \mathbf{u}_1 = \frac{B\mathbf{v}_1}{\sqrt3} = \frac{1}{\sqrt6}\begin{bmatrix} 2 \\ 1 \\ 1 \end{bmatrix} , \qquad \mathbf{u}_2 = \frac{B\mathbf{v}_2}{1} = \frac{1}{\sqrt2}\begin{bmatrix} 0 \\ 1 \\ -1 \end{bmatrix} . $$
İndirgenmiş ayrışım $B = \sqrt3\,\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \mathbf{u}_2\mathbf{v}_2^{\mathsf T}$ olur. Tam ayrışım için $\mathbf{u}_3$, $\mathbf{u}_1$ ve $\mathbf{u}_2$'ye ortogonal bir birim vektördür, örneğin $\mathbf{u}_3 = (1, -1, -1)/\sqrt3$. Bu vektör sol sıfır uzayını gerer: $B^{\mathsf T}\mathbf{u}_3 = \mathbf{0}$.
:::

Ayrışım tek değildir. Her $\mathbf{u}_i$, $\mathbf{v}_i$ çifti birlikte işaret değiştirebilir. Bir tekil değer tekrarlandığında, $A^{\mathsf T}A$ matrisinin ona ait özuzayının her ortonormal tabanı işe yarar; örneğin birim matriste $U = V$ herhangi bir ortogonal matris olabilir. Tekil değerlerin kendileri ise tektir, çünkü $A^{\mathsf T}A$'nın özdeğerlerinden gelirler.

::: pitfall pit:svd-independent-u
$U$ matrisini $AA^{\mathsf T}$ matrisinin özvektörlerinden, $V$ matrisini $A^{\mathsf T}A$ matrisinin özvektörlerinden birbirinden ayrı olarak hesaplamayın. Özvektörler yalnızca işaret farkıyla belirlidir ve yanlış bir işaret çifti $U\Sigma V^{\mathsf T} \neq A$ verir. $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ için $\mathbf{u}_1 = -(1, 3)/\sqrt{10}$ ile $\mathbf{v}_1 = (1, 1)/\sqrt2$ seçimi iki matrisin de özvektörlerinden oluşan bir çifttir ama ilk terimde $-A$ verir. Önce $\mathbf{v}_i$'yi alın, sonra $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$ hesaplayın.
:::

## Ayrışımı hesaplamak

İspat bir yöntem önerir: $A^{\mathsf T}A$ matrisini kurun, özdeğerlerini ve özvektörlerini bulun, karekök alın. Kesin aritmetikte bu doğrudur. Kayan noktalı aritmetikte ise küçük tekil değerlerin bütün basamaklarını kaybedebilir. Nedeni, $A^{\mathsf T}A$ matrisini kurmanın tekil değerlerin karesini almasıdır. $10^{-9}$ tekil değeri $10^{-18}$ özdeğerine dönüşür ve bu, 1'e eklendiğinde kaybolur, çünkü bir `float64` yaklaşık 16 basamak tutar.

::: example ex:svd-lauchli
Läuchli matrisinin,
$$ A = \begin{bmatrix} 1 & 1 \\ \varepsilon & 0 \\ 0 & \varepsilon \end{bmatrix} , \qquad A^{\mathsf T}A = \begin{bmatrix} 1 + \varepsilon^2 & 1 \\ 1 & 1 + \varepsilon^2 \end{bmatrix} , $$
tekil değerleri $\sqrt{2 + \varepsilon^2}$ ve $\varepsilon$'dur, çünkü $A^{\mathsf T}A$ matrisinin özdeğerleri $2 + \varepsilon^2$ ve $\varepsilon^2$'dir. $\varepsilon = 10^{-9}$ için hesaplanan $1 + \varepsilon^2$ elemanı tam olarak 1'dir. Hesaplanan $A^{\mathsf T}A$, $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ tekil matrisidir ve yöntem hiçbir doğru basamak olmadan $\sigma_2 = 0$ verir. $A$ matrisinin kendisi ise bu anlamda tekil olmaktan uzaktır: iki sütunu doğrusal bağımsızdır ve aralarındaki açı yaklaşık $10^{-9}$ radyandır.
:::

İyi bir yöntem $A$'nın kendisi üzerinde çalışır ve onu yalnızca ortogonal matrislerle değiştirir. Bunlar uzunlukları korur, dolayısıyla yuvarlama hatalarını büyütmez. Go paketinin yöntemi, Hestenes'in tek taraflı Jacobi yöntemidir [@hestenes1958]. $A$'nın sütunlarına, sütunlar birbirine ortogonal olana kadar düzlem dönmeleri uygular. $AV = W$ matrisinin $\mathbf{w}_1, \dots, \mathbf{w}_n$ sütunları ortogonalse ve $V$ ortogonal bir matrisse, $\sigma_i = \lVert \mathbf{w}_i \rVert$ olur, $\mathbf{u}_i = \mathbf{w}_i/\sigma_i$ sütunları ortonormaldir ve $A = W V^{\mathsf T} = U\Sigma V^{\mathsf T}$ olur.

Bir dönme iki sütuna, $\mathbf{w}_p$ ve $\mathbf{w}_q$ sütunlarına etki eder. Bu, @sec:rayleigh kısmındaki Jacobi yönteminin dönmesidir; $W^{\mathsf T}W$ matrisinin $p$ ve $q$ indislerine ait $2 \times 2$ parçasına uygulanır:
$$ \begin{bmatrix} \alpha & \gamma \\ \gamma & \beta \end{bmatrix} = \begin{bmatrix} \mathbf{w}_p \cdot \mathbf{w}_p & \mathbf{w}_p \cdot \mathbf{w}_q \\ \mathbf{w}_p \cdot \mathbf{w}_q & \mathbf{w}_q \cdot \mathbf{w}_q \end{bmatrix} . $$
Yeni sütunlar $c\,\mathbf{w}_p - s\,\mathbf{w}_q$ ve $s\,\mathbf{w}_p + c\,\mathbf{w}_q$'dur ve iç çarpımları $cs(\alpha - \beta) + (c^2 - s^2)\gamma$'dır. @eq:jacobi-angle denkleminde olduğu gibi, $\zeta = (\beta - \alpha)/(2\gamma)$ olmak üzere bu iç çarpım $t = s/c$ için sıfırdır:
$$ t = \frac{\operatorname{sign}\zeta}{|\zeta| + \sqrt{\zeta^2 + 1}} , \qquad c = \frac{1}{\sqrt{t^2 + 1}} , \qquad s = tc . $$ {#eq:svd-jacobi-angle}
Aynı dönme, birim matrisle başlayan $V$'nin $p$ ve $q$ sütunlarına da etki eder.

::: algorithm alg:svd-jacobi (Tek taraflı Jacobi yöntemi)
1. $W = A$ ve $V = I$ olsun
2. $W$ matrisinin hiçbir sütun çifti dönme gerektirmeyene kadar taramaları yineleyin
3. | her $p < q$ çifti için
4. | | $\mathbf{w}_p$ ve $\mathbf{w}_q$ ortogonal değilse $c$, $s$ değerlerini @eq:svd-jacobi-angle ile bulun
5. | | $W$'nin ve $V$'nin $p$, $q$ sütunlarına dönmeyi uygulayın
6. $\sigma_j = \lVert \mathbf{w}_j \rVert$ ve $\sigma_j > 0$ için $\mathbf{u}_j = \mathbf{w}_j/\sigma_j$ olsun
7. $\sigma_j$ değerlerini $U$ ve $V$ sütunlarıyla birlikte azalan sıraya dizin
:::

Go kodunda dönme üç iç çarpımı hesaplar ve iki sütunu döndürür. $|\gamma| \le \text{tol}\sqrt{\alpha\beta}$ ise ya da $\gamma$ bütün matrisin yuvarlama hataları düzeyindeyse çift ortogonal sayılır: yuvarlama hataları dışında zaten sıfır olan sütunlar için daha fazla işe gerek yoktur.

```go file=examples/A1/svd/svd.go region=rotate
alpha, beta, gamma := 0.0, 0.0, 0.0 // the entries pp, qq, pq of U^T U
for i := range u {
    alpha += u[i][p] * u[i][p]
    beta += u[i][q] * u[i][q]
    gamma += u[i][p] * u[i][q]
}
if math.Abs(gamma) <= tol*math.Sqrt(alpha*beta) || math.Abs(gamma) <= floor {
    return false
}
zeta := (beta - alpha) / (2 * gamma)
t := 1 / (math.Abs(zeta) + math.Sqrt(zeta*zeta+1))
if zeta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
for i := range u {
    uip, uiq := u[i][p], u[i][q]
    u[i][p], u[i][q] = c*uip-s*uiq, s*uip+c*uiq
}
for i := range v {
    vip, viq := v[i][p], v[i][q]
    v[i][p], v[i][q] = c*vip-s*viq, s*vip+c*viq
}
return true
```

`SVD` fonksiyonu, en az sütun sayısı kadar satırı olan bir matris üzerinde çalışır. Geniş bir matris için $A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$ ayrışımını hesaplar ve $U$ ile $V$'nin rollerinin yerini değiştirir. Bütün bir tarama hiç dönme yapmayana kadar taramaları sürdürür, sonra tekil değerleri sütunların uzunlukları olarak okur.

```go file=examples/A1/svd/svd.go region=sweep
m, n := len(a), len(a[0])
u, v = clone(a), zeros(n, n)
for i := range v {
    v[i][i] = 1
}
tol := float64(m) * 1e-16
floor := 0.0 // (tol times the Frobenius norm of a), squared
for i := range a {
    for j := range a[i] {
        floor += a[i][j] * a[i][j]
    }
}
floor *= tol * tol
for sweeps = 1; sweeps <= 40; sweeps++ {
    rotated := false
    for p := 0; p < n-1; p++ { // one sweep: every pair p < q once
        for q := p + 1; q < n; q++ {
            if rotate(u, v, p, q, tol, floor) {
                rotated = true
            }
        }
    }
    if !rotated {
        break
    }
}
sigma = make([]float64, n)
for j := range sigma { // the lengths of the columns are the singular values
    for i := 0; i < m; i++ {
        sigma[j] += u[i][j] * u[i][j]
    }
    sigma[j] = math.Sqrt(sigma[j])
    for i := 0; i < m && sigma[j] > 0; i++ {
        u[i][j] /= sigma[j]
    }
}
sortColumns(u, sigma, v)
return u, sigma, v, sweeps
```

Läuchli matrisinde ilk dönmede $\alpha = \beta = 1$ ve $\gamma = 1$ olur, yani $\zeta = 0$, $t = 1$ ve $c = s = 1/\sqrt2$. Yeni ilk sütun $(\mathbf{w}_1 - \mathbf{w}_2)/\sqrt2 = (0, \varepsilon, -\varepsilon)/\sqrt2$'dir ve uzunluğu tam olarak $\varepsilon$'dur. $1 - 1$ çıkarması kesindir ve $\varepsilon$'un hiçbir basamağı kaybolmaz. Paketin testi iki yolu da ölçer:

```go file=examples/A1/svd/svd_test.go region=lauchli
const eps = 1e-9
a := Matrix{{1, 1}, {eps, 0}, {0, eps}}
// The way through A^T A: its entries are 1 + eps², 1, 1, 1 + eps².
ata := mul(Transpose(a), a)
if ata[0][0] != 1 { // 1 + 1e-18 rounds to 1
    t.Fatalf("A^T A = %v", ata)
}
// The eigenvalues of [[p, 1], [1, p]] are p + 1 and p - 1.
lambda2 := ata[0][0] - ata[0][1]
if lambda2 != 0 {
    t.Fatalf("lambda2 = %g", lambda2)
}
// The way through one-sided Jacobi, on A itself.
_, sigma, _, _ := SVD(a)
if math.Abs(sigma[1]-eps) > 1e-15*eps {
    t.Fatalf("sigma2 = %g, want %g", sigma[1], eps)
}
```

Test geçer: $A^{\mathsf T}A$ üzerinden giden yol $\sigma_2 = 0$ verir, tek taraflı Jacobi yöntemi ise $\sigma_2 = 10^{-9}$ değerini $10^{15}$'te bir bağıl hatayla verir. Diğer testler, çeşitli biçimlerdeki rastgele matrislerde $A = U\Sigma V^{\mathsf T}$, $U^{\mathsf T}U = I$ ve $V^{\mathsf T}V = I$ eşitliklerini kontrol eder. Bir tarama, her biri yaklaşık $7m + 4n$ çarpma olan $n(n - 1)/2$ dönme yapar. Rastgele bir matris için birkaç tarama yeter, çünkü yakınsama, simetrik Jacobi yönteminde olduğu gibi karesel hâle gelir. @sec:image-compression kısmındaki $128 \times 128$ resim 13 tarama ister.

LAPACK gibi kütüphaneler, Golub ve Kahan'ın bulduğu farklı bir yöntem kullanır [@golub1965]. Önce $A$'yı, @sec:householder kısmında olduğu gibi, Householder yansımalarıyla iki köşegenli bir matrise indirger, sonra iki köşegenli matrisin tekil değerlerini QR algoritmasının bir biçimiyle bulur. Büyük matrisler için daha hızlıdır ve o da $A^{\mathsf T}A$ matrisini hiç kurmaz [@golubvanloan2013, Bölüm 8]. Tek taraflı Jacobi yöntemi daha yavaştır ama kısadır ve küçük tekil değerleri yüksek bağıl doğrulukla bulur.

::: check chk:svd-decomposition
1. $A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ matrisinin SVD'sini tam ve indirgenmiş biçimde bulun.
2. $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ ve $\sigma_2 = \sqrt5$ için $\mathbf{u}_2 = (-3, 1)/\sqrt{10}$ ve $\mathbf{v}_2 = (-1, 1)/\sqrt2$ vektörlerinin @def:singular-vectors içindeki iki denklemi de sağladığını kontrol edin.
3. Bir matrisin tekil değerlerinden biri $10^{-10}$, biri 1'dir. $A^{\mathsf T}A$ matrisinin hangi özdeğerleri vardır ve küçük olana `float64` içinde ne olur?
:::
