---
title: Çözümler
source: content/A1-linear-algebra/12-symmetric/solutions.md
source_hash: "3705d4ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sym-real
1. Karakteristik polinom $(1 - \lambda)^2 - 9$ olup kökleri 4 ve $-2$'dir. Özvektörler 4 için $(1, 1)$, $-2$ için $(1, -1)$'dir ve $(1, 1) \cdot (1, -1) = 0$.
2. $\bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = |1 + i|^2 + |2i|^2 = 2 + 4 = 6$.
3. Özdeğerler farklıdır, bu yüzden özvektörler @thm:symmetric-real-eigenvalues teoreminin 2. maddesine göre ortogonaldir: $2 + 2a - 2 = 0$, yani $a = 0$.
:::

::: answer chk:sym-spectral
1. $Q = \frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ ve $\Lambda = \begin{bmatrix} 4 & 0 \\ 0 & -2 \end{bmatrix}$.
2. $2\mathbf{e}_1\mathbf{e}_1^{\mathsf T} + 5\mathbf{e}_2\mathbf{e}_2^{\mathsf T}$. Burada $P_1 = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ ve $P_2 = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$ iki eksene izdüşümlerdir.
3. $2\mathbf{q}_1\mathbf{q}_1^{\mathsf T} - \mathbf{q}_2\mathbf{q}_2^{\mathsf T} = \frac{2}{25}\begin{bmatrix} 9 & 12 \\ 12 & 16 \end{bmatrix} - \frac{1}{25}\begin{bmatrix} 16 & -12 \\ -12 & 9 \end{bmatrix} = \frac{1}{25}\begin{bmatrix} 2 & 36 \\ 36 & 23 \end{bmatrix}$.
:::

::: answer chk:sym-principal
1. $A = \begin{bmatrix} 3 & -1 \\ -1 & 3 \end{bmatrix}$ matrisinin özdeğeri $(1, -1)/\sqrt2$ boyunca 4, $(1, 1)/\sqrt2$ boyunca 2'dir. Eğri $4u^2 + 2v^2 = 1$ olup bir elipstir. Yarı eksenleri $(1, -1)/\sqrt2$ boyunca $\tfrac12$, $(1, 1)/\sqrt2$ boyunca $1/\sqrt2$'dir.
2. İlk matris $\begin{bmatrix} 1 & 3 \\ 3 & 2 \end{bmatrix}$ olup determinantı $-7 < 0$'dır. Bu yüzden özdeğerlerin işaretleri zıttır ve eğri bir hiperboldür. İkinci matris $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ olup determinantı 3, izi 4'tür. Bu yüzden iki özdeğer de pozitiftir ve eğri bir elipstir.
3. $A = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 2 & -1 \\ 2 & -1 & -1 \end{bmatrix}$. Her karışık $c\,x_ix_j$ terimi, $(i, j)$ ve $(j, i)$ olmak üzere iki elemana $c/2$ yazar.
:::

::: answer chk:sym-tests
1. İlk eleman 4 pozitiftir ve $36 - b^2$ determinantı ancak ve ancak $|b| < 6$ ise pozitiftir.
2. Yok etme $(1, 2, 0)$, $(0, 1, 3)$ ve $(0, 0, 1)$ satırlarını verir. Pivotlar $1, 1, 1$'dir ve matris pozitif tanımlıdır. Enerji $(x_1 + 2x_2)^2 + (x_2 + 3x_3)^2 + x_3^2$'dir.
3. Determinant 0, iz 5'tir. Bu yüzden özdeğerler 5 ve 0'dır. Matris pozitif yarı tanımlıdır ve $(2, -1)$ vektörünün enerjisi 0'dır.
:::

::: answer chk:sym-cholesky
1. $l_{11} = 3$, $l_{21} = 1$ ve $l_{22} = \sqrt{5 - 1} = 2$. Böylece $L = \begin{bmatrix} 3 & 0 \\ 1 & 2 \end{bmatrix}$.
2. $l_{11} = 1$ ve $l_{21} = 2$. $j = 2$ için $d = 3 - 4 = -1$ negatiftir, bu yüzden algoritma 3. adımda durur. Matris pozitif tanımlı değildir. Determinantı $-1$ olduğundan belirsizdir.
3. Dört çarpma: 2. adımda $l_{21}^2$, $l_{31}^2$ ve $l_{32}^2$ kareleri ile 5. adımda $l_{31}l_{21}$ çarpımı. Ayrıca üç bölme ve üç karekök vardır.
:::

::: answer chk:sym-rayleigh
1. $R(1, 0) = 2$, $R(1, 1) = 6/2 = 3$ ve $R(1, -1) = 2/2 = 1$. 3 ve 1 değerleri, $(1, 1)$ ve $(1, -1)$ özvektörlerindeki özdeğerlerdir.
2. $R(1, 1, 1) = 12/3 = 4$, yani $\lambda_1 \ge 4$. Sınır keskindir: $(1, 1, 1)$ bir özvektördür ve $\lambda_1 = 4$.
3. $2 \times 2$ bir matris için tek bir dönme, aynı özdeğerlere sahip köşegen bir matris verir. İz 3, determinant $-4$'tür. Bu yüzden özdeğerler 4 ve $-1$'dir ve sonuç $\begin{bmatrix} 4 & 0 \\ 0 & -1 \end{bmatrix}$'dir. Açı en çok $45^\circ$'dir, bu yüzden büyük özdeğer büyük köşegen elemanın yerini alır.
:::

## Alıştırmalar

::: solution exr:sym-diagonalize-two
1. Özdeğerler 3 ve $-1$'dir. Birim özvektörler $(1, 1)/\sqrt2$ ve $(1, -1)/\sqrt2$'dir. Böylece $Q = \frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ ve $\Lambda = \begin{bmatrix} 3 & 0 \\ 0 & -1 \end{bmatrix}$.
2. Determinant 0, iz 5'tir. Bu yüzden özdeğerler 5 ve 0'dır. Birim özvektörler $(2, -1)/\sqrt5$ ve $(1, 2)/\sqrt5$'tir. Böylece $Q = \frac{1}{\sqrt5}\begin{bmatrix} 2 & 1 \\ -1 & 2 \end{bmatrix}$ ve $\Lambda = \begin{bmatrix} 5 & 0 \\ 0 & 0 \end{bmatrix}$. Matris $5\mathbf{q}_1\mathbf{q}_1^{\mathsf T}$'dir ve rankı 1'dir.
:::

::: solution exr:sym-diagonalize-three
$\mathbf{e}_2$ vektörü 1 için bir özvektördür. $x_1$ ve $x_3$ düzleminde matris $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ gibi davranır ve özdeğerleri 2 ve 0'dır. Böylece özdeğerler 2, 1, 0'dır. Ortonormal özvektörler $(1, 0, 1)/\sqrt2$, $(0, 1, 0)$ ve $(1, 0, -1)/\sqrt2$'dir. Spektral toplam şudur:
$$ A = 2 \cdot \tfrac12\begin{bmatrix} 1 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 1 \end{bmatrix} + 1 \cdot \begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix} + 0 \cdot \tfrac12\begin{bmatrix} 1 & 0 & -1 \\ 0 & 0 & 0 \\ -1 & 0 & 1 \end{bmatrix} . $$
:::

::: solution exr:sym-classify-forms
1. $\begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ matrisinin pivotları 2 ve $\tfrac12$'dir: pozitif tanımlı. Enerji $2(x + y/2)^2 + y^2/2$'dir.
2. $\begin{bmatrix} 1 & -3 \\ -3 & 1 \end{bmatrix}$ matrisinin özdeğerleri 4 ve $-2$'dir: belirsiz.
3. Form $(2x + y)^2$'dir ve $\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$ matrisinin özdeğerleri 5 ve 0'dır: pozitif yarı tanımlı.
4. Form $-(x - y)^2 - 2y^2$'dir ve $(0, 0)$ dışında negatiftir: negatif tanımlı.
:::

::: solution exr:sym-real-condition
1. Karakteristik polinom $(1 - \lambda)^2 - ab$'dir ve kökleri $1 \pm \sqrt{ab}$'dir. Bunlar ancak ve ancak $ab \ge 0$ ise gerçektir.
2. Ancak ve ancak $a = b$ ise. $ab > 0$ ise özvektörler $(a, \sqrt{ab})$ ve $(a, -\sqrt{ab})$'dir. İç çarpımları $a^2 - ab = a(a - b)$'dir ve bu yalnızca $a = b$ için 0'dır. $a = b = 0$ ise $A = I$'dır ve ortogonal her vektör çifti işe yarar. $a$ ile $b$'den biri 0, diğeri değilse 1 iki katlı bir özdeğerdir ve $A - I$'nın rankı 1'dir. Bu yüzden yalnızca bir özvektör doğrusu vardır. $ab < 0$ ise gerçek özvektör yoktur.
:::

::: solution exr:sym-five-tests
Öncü esas minörler $1$, $2 - 1 = 1$ ve $\det A = 1$'dir, hepsi pozitiftir (4. test). Yok etme $(1, 1, 1)$, $(0, 1, 1)$, $(0, 0, 1)$ satırlarını verir. Pivotlar $1, 1, 1$'dir (5. test). $A$'nın $(i, j)$ elemanı $\min(i, j)$'dir ve birlerden oluşan üst üçgen matris $R = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}$ için $R^{\mathsf T}R = A$'dır. Bu yüzden
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = |R\mathbf{x}|^2 = (x_1 + x_2 + x_3)^2 + (x_2 + x_3)^2 + x_3^2 . $$
Özdeğerlerin çarpımı $\det A = 1$, toplamı iz olan 6'dır.
:::

::: solution exr:sym-conic
1. $A = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$ matrisinin özdeğeri $(1, 1)/\sqrt2$ boyunca 4, $(-1, 1)/\sqrt2$ boyunca 2'dir. Eğri $4u^2 + 2v^2 = 8$, yani $u^2/2 + v^2/4 = 1$'dir: yarı eksenleri $(1, 1)/\sqrt2$ boyunca $\sqrt2$, $(-1, 1)/\sqrt2$ boyunca 2 olan bir elips.
2. $A = \begin{bmatrix} 2 & -2 \\ -2 & -1 \end{bmatrix}$ matrisinin özdeğeri $(2, -1)/\sqrt5$ boyunca 3, $(1, 2)/\sqrt5$ boyunca $-2$'dir. Eğri $3u^2 - 2v^2 = 6$, yani $u^2/2 - v^2/3 = 1$'dir: $u$ eksenini $u = \pm\sqrt2$ noktalarında kesen bir hiperbol. Asimptotlar formun 0 olduğu doğrulardır, $v = \pm\sqrt{3/2}\,u$. Eski koordinatlarda $2x^2 - 4xy - y^2 = 0$ ifadesi $y = (-2 \pm \sqrt6)x$ verir.
:::

::: solution exr:sym-cholesky-hand
1. 1\. sütun: $l_{11} = 1$, $l_{21} = 2$, $l_{31} = 3$. 2. sütun: $l_{22} = \sqrt{8 - 4} = 2$ ve $l_{32} = (10 - 3 \cdot 2)/2 = 2$. 3. sütun: $l_{33} = \sqrt{22 - 9 - 4} = 3$. Böylece $L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 2 & 0 \\ 3 & 2 & 3 \end{bmatrix}$.
2. $L\mathbf{y} = (4, 12, 25)$ denkleminden $\mathbf{y} = (4, 2, 3)$, $L^{\mathsf T}\mathbf{x} = \mathbf{y}$ denkleminden $\mathbf{x} = (1, 0, 1)$ bulunur. Kontrol: $A(1, 0, 1) = (4, 12, 25)$.
3. $l_{11} = 1$, $l_{21} = 1$, $l_{31} = 1$ ve sonra $j = 2$ için $d = 1 - 1 = 0$. Algoritma 3. adımda durur: öncü $2 \times 2$ minör 0'dır, bu yüzden matris pozitif tanımlı değildir. $(1, -2, 1)$ vektörü için $A\mathbf{x} = (0, 1, 0)$ ve enerji $\mathbf{x} \cdot A\mathbf{x} = -2$'dir. Bu yüzden matris belirsizdir.
:::

::: solution exr:sym-spectral-powers
1. $\mathbf{q}_1 = (2, 1)/\sqrt5$ ve $\mathbf{q}_2 = (-1, 2)/\sqrt5$. Bu yüzden
$$ A = \frac65\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix} + \frac15\begin{bmatrix} 1 & -2 \\ -2 & 4 \end{bmatrix} . $$
2. $P_1^2 = P_1$, $P_2^2 = P_2$ ve $P_1P_2 = P_2P_1 = 0$. Böylece $A^m = 6^mP_1 + P_2$. $m = -1$ ile $A^{-1} = \tfrac16P_1 + P_2 = \frac16\begin{bmatrix} 2 & -2 \\ -2 & 5 \end{bmatrix}$ bulunur. Bu, $2 \times 2$ bir matrisin tersi için bilinen formülle uyuşur.
3. $B = \sqrt6\,P_1 + P_2 = \frac15\begin{bmatrix} 4\sqrt6 + 1 & 2\sqrt6 - 2 \\ 2\sqrt6 - 2 & \sqrt6 + 4 \end{bmatrix}$.
:::

::: solution exr:sym-skew
1. $\mathbf{x}^{\mathsf T}A\mathbf{x}$ sayısı kendi devriğine eşittir: $\mathbf{x}^{\mathsf T}A^{\mathsf T}\mathbf{x} = -\mathbf{x}^{\mathsf T}A\mathbf{x}$. Bu yüzden sayı 0'dır.
2. $A\mathbf{x} = \lambda\mathbf{x}$ olsun, $\mathbf{x} \neq \mathbf{0}$ karmaşık olsun ve $z = \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x} = \lambda\,\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$ olsun. $A$ gerçek olduğundan $\bar z = \mathbf{x}^{\mathsf T}A\bar{\mathbf{x}}$'dir ve bu sayı kendi devriğine, $\bar{\mathbf{x}}^{\mathsf T}A^{\mathsf T}\mathbf{x} = -z$'ye eşittir. Böylece $z$'nin gerçek kısmı 0'dır. @eq:sym-complex-length gereğince $\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$ gerçek ve pozitiftir. Bu yüzden $\lambda = z/\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$ değerinin de gerçek kısmı 0'dır.
3. Karakteristik polinom $\lambda^2 + 1$'dir ve kökleri $i$ ve $-i$'dir.
:::

::: solution exr:sym-rayleigh-bounds
$(1, -1, 1)$ noktasında: $K\mathbf{x} = (3, -4, 3)$, yani $R = 10/3 \approx 3.333$, $\lambda_1$ için bir alt sınırdır. $(1, 1.4, 1)$ noktasında: $K\mathbf{x} = (0.6, 0.8, 0.6)$, yani $R = 2.32/3.96 \approx 0.58586$, $\lambda_3$ için bir üst sınırdır. Özdeğerler $2 + \sqrt2 \approx 3.414$, $2$ ve $2 - \sqrt2 \approx 0.58579$'dur. İkinci vektör, yaklaşık $0.005$ açıyla $(1, \sqrt2, 1)$ özvektörüne yakındır ve $R$'deki hata bu açının karesi mertebesindedir. @sec:rayleigh bunu açıklar.
:::

::: solution exr:sym-hessian
1. $H = \begin{bmatrix} 2 & 3 \\ 3 & 2 \end{bmatrix}$ matrisinin determinantı $-5$'tir. Bu yüzden belirsizdir ve $(0, 0)$ bir eyer noktasıdır. $y = -x$ doğrusunda fonksiyon $-x^2$, $y = x$ doğrusunda $5x^2$'dir.
2. $H = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. $x^4$ terimi 0'daki ikinci türevlere bir şey katmaz. $H$ pozitif tanımlıdır, bu yüzden $(0, 0)$ bir yerel minimumdur.
3. $H = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$ matrisinin özdeğerleri $-1$ ve $-3$'tür. Negatif tanımlıdır, bu yüzden $(0, 0)$ bir yerel maksimumdur.
:::

::: solution exr:sym-jacobi-rotation
1. $\tau = (3 - 4)/2 = -\tfrac12$ ve $t = -1/(\tfrac12 + \sqrt{5}/2) = -(\sqrt5 - 1)/2 \approx -0.618$. Sonra $c \approx 0.851$ ve $s \approx -0.526$.
2. $J^{\mathsf T}AJ \approx \begin{bmatrix} 4.618 & 0 & 0.526 \\ 0 & 2.382 & 0.851 \\ 0.526 & 0.851 & 2 \end{bmatrix}$. Dönmeden önce $\operatorname{off}(A)^2 = 2(1^2 + 1^2) = 4$'tür. Sonra $2(0.526^2 + 0.851^2) = 2(s^2 + c^2) = 2$ olur. Düşüş $2a_{12}^2 = 2$'dir.
3. Değer $-s \cdot a_{23} \approx 0.526$'dır. Dönme 1. ve 2. satırları karıştırır ve 2. satırın 3. sütunda sıfırdan farklı $a_{23} = 1$ elemanı vardı. Yöntemin çok sayıda tarama gerektirmesinin nedeni budur.
:::

::: solution exr:sym-cholesky-tridiagonal
1. @eq:pivot-minors gereğince pivotlar $d_k = \det K_k / \det K_{k-1} = (k + 1)/k$'dir, yani $l_{kk} = \sqrt{d_k} = \sqrt{(k + 1)/k}$. Sütunlar üzerinden tümevarımla, $L$'nin $k + 1$. satırında $k$. sütundan önce sıfırlar vardır: $j < k$ için $a_{k+1,j}$ elemanları 0'dır ve @alg:cholesky algoritmasının 5. adımındaki toplamların terimleri sıfırdır. Bu yüzden $l_{k+1,k} = a_{k+1,k}/l_{kk} = -\sqrt{k/(k + 1)}$ ve köşegenin altındaki diğer bütün elemanlar 0'dır.
2. Test $K_{100}$'ü kurar ve $L$'nin her elemanını formülle karşılaştırır.

```go file=examples/A1/chol/chol_test.go region=k100
n := 100
a := make(Matrix, n)
for i := range a {
    a[i] = make([]float64, n)
    a[i][i] = 2
    if i > 0 {
        a[i][i-1], a[i-1][i] = -1, -1
    }
}
l, err := Cholesky(a)
if err != nil {
    t.Fatal(err)
}
for i := range l {
    k := float64(i + 1) // rows and columns count from 1 in the text
    for j := range l[i] {
        want := 0.0
        switch {
        case j == i:
            want = math.Sqrt((k + 1) / k)
        case j == i-1:
            want = -math.Sqrt((k - 1) / k)
        }
        if !near(l[i][j], want, 1e-14) {
            t.Fatalf("L[%d][%d] = %v, want %v", i, j, l[i][j], want)
        }
    }
}
```

Programın 0'dan sayılan $i$. satırı için metinde $k = i + 1$'dir ve köşegenin solundaki eleman $l_{k,k-1} = -\sqrt{(k - 1)/k}$'dir. Test geçer: yuvarlama bu elemanları en çok birkaç son basamak birimi kadar değiştirir.
:::

::: solution exr:sym-ata
1. $\mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x}) \cdot (A\mathbf{x}) = |A\mathbf{x}|^2 \ge 0$ ve $A^{\mathsf T}A$ simetriktir.
2. $|A\mathbf{x}|^2$ enerjisi ancak ve ancak $A\mathbf{x} = \mathbf{0}$ ise 0'dır. Bu yüzden enerji ancak ve ancak $A$'nın sıfır uzayı $\{\mathbf{0}\}$ ise, yani $A$'nın sütunları bağımsızsa her $\mathbf{x} \neq \mathbf{0}$ için pozitiftir.
3. 2\. madde $A$ yerine $A^{\mathsf T}$ ile uygulanırsa, $AA^{\mathsf T}$ ancak ve ancak $A$'nın satırları bağımsızsa pozitif tanımlıdır. İkisi birden yalnızca rank aynı anda $n$ ve $m$ iken pozitif tanımlıdır, yani yalnızca $m = n$ iken.
:::

::: solution exr:sym-sum-pd
1. $\mathbf{x} \neq \mathbf{0}$ için $\mathbf{x}^{\mathsf T}(A + B)\mathbf{x} = \mathbf{x}^{\mathsf T}A\mathbf{x} + \mathbf{x}^{\mathsf T}B\mathbf{x} > 0$.
2. $A^{-1}$ simetriktir. $A = Q\Lambda Q^{\mathsf T}$ ise $A^{-1} = Q\Lambda^{-1}Q^{\mathsf T}$ olur ve pozitif özdeğerleri $1/\lambda_k$'dir.
3. $C^{\mathsf T}AC$ simetriktir ve $\mathbf{x}^{\mathsf T}C^{\mathsf T}AC\mathbf{x} = (C\mathbf{x})^{\mathsf T}A(C\mathbf{x})$'tir. Bu, $C\mathbf{x} \neq \mathbf{0}$ olduğunda pozitiftir. Bu yüzden ifade ancak ve ancak $C$'nin sütunları bağımsızsa her $\mathbf{x} \neq \mathbf{0}$ için pozitiftir.
4. Hayır: $AB = \begin{bmatrix} 2 & 1 \\ 4 & 4 \end{bmatrix}$ simetrik değildir, bu yüzden pozitif tanımlı değildir. Yine de özdeğerleri $3 \pm \sqrt5$ pozitiftir. Bu her zaman olur: @exr:sym-square-root alıştırmasındaki $S^2 = A$ olan pozitif tanımlı $S$ matrisini alın. O zaman $S^{-1}(AB)S = SBS$'dir ve bu, 3. madde gereğince pozitif tanımlıdır. Bu yüzden $AB$, $SBS$'nin pozitif özdeğerlerine sahiptir.
:::

::: solution exr:sym-square-root
Varlık: $A = Q\Lambda Q^{\mathsf T}$ ise $B = Q\sqrt\Lambda Q^{\mathsf T}$ pozitif yarı tanımlıdır ve $B^2 = A$'dır.

Teklik: $C$, $C^2 = A$ olan pozitif yarı tanımlı bir matris olsun ve $\mu_k \ge 0$ olmak üzere $C = \sum_k \mu_k\mathbf{p}_k\mathbf{p}_k^{\mathsf T}$ yazılsın. O zaman $A\mathbf{p}_k = C^2\mathbf{p}_k = \mu_k^2\mathbf{p}_k$. Böylece her $\mathbf{p}_k$, $\lambda = \mu_k^2$ için $A$'nın özuzayındadır ve $\mu_k \ge 0$ olduğundan $C\mathbf{p}_k = \sqrt\lambda\,\mathbf{p}_k$'dir. $A$'nın bir özuzayındaki $\mathbf{p}_k$ vektörleri onu gerer, çünkü ortonormaldirler ve $A$'nın özuzayları toplamda $\mathbb{R}^n$'yi verir. Böylece $A$'nın $\lambda$ için her özuzayında $C$, $\sqrt\lambda$ ile çarpar. Aynısı $B$ için de geçerlidir. Bu yüzden $B$ ve $C$, $\mathbb{R}^n$'nin bir tabanı üzerinde aynı biçimde etki eder ve $B = C$.
:::

::: solution exr:sym-courant-fischer
$V$'nin boyutu $k$ olsun ve $W$, $\mathbf{q}_k, \dots, \mathbf{q}_n$ vektörlerinin gerdiği, boyutu $n - k + 1$ olan alt uzay olsun. Boyutların toplamı $n + 1$'dir, bu yüzden $V \cap W$ içinde sıfırdan farklı bir $\mathbf{x}$ vektörü vardır. Özvektörler tabanında $\mathbf{x} = c_k\mathbf{q}_k + \dots + c_n\mathbf{q}_n$ olur ve
$$ R(\mathbf{x}) = \frac{\lambda_kc_k^2 + \dots + \lambda_nc_n^2}{c_k^2 + \dots + c_n^2} \le \lambda_k . $$
Böylece $R$'nin $V$ üzerindeki minimumu en çok $\lambda_k$'dir. $V$, $\mathbf{q}_1, \dots, \mathbf{q}_k$ vektörlerinin gerdiği uzay ise aynı hesap $V$ üzerinde $R(\mathbf{x}) \ge \lambda_k$ verir ve eşitlik $\mathbf{q}_k$'de sağlanır. Bu yüzden bütün $V$ alt uzayları üzerindeki maksimum $\lambda_k$'dir.

Pertürbasyon için $\rho$, $E$'nin en büyük $|\lambda|$ değeri olsun. @thm:rayleigh gereğince $|\mathbf{x}^{\mathsf T}E\mathbf{x}| \le \rho\,\mathbf{x}^{\mathsf T}\mathbf{x}$'tir. Bu yüzden $A + E$'nin Rayleigh bölümü her $\mathbf{x}$ için $A$'nınkinin $\rho$ fazlasından büyük değildir. $V$ üzerinde minimumu, sonra $V$ üzerinde maksimumu alın: $\lambda_k(A + E) \le \lambda_k(A) + \rho$. $A = (A + E) + (-E)$ yazılarak aynı akıl yürütme $\lambda_k(A) \le \lambda_k(A + E) + \rho$ verir.
:::

::: solution exr:sym-sylvester-semidefinite
1. $P$, sütunları $\mathbf{e}_{i_1}, \dots, \mathbf{e}_{i_k}$ olan $n \times k$ matris olsun. Alt matris $P^{\mathsf T}AP$'dir ve $\mathbf{y}^{\mathsf T}P^{\mathsf T}AP\mathbf{y} = (P\mathbf{y})^{\mathsf T}A(P\mathbf{y}) \ge 0$. Bu yüzden alt matris pozitif yarı tanımlıdır, özdeğerleri en az 0'dır ve özdeğerlerin çarpımı olan determinantı en az 0'dır.
2. $A = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -1 \end{bmatrix}$ matrisinin öncü esas minörleri $0, 0, 0$'dır ve $\mathbf{e}_3$'ün enerjisi $-1$'dir. 3. satır ve sütunun esas minörü $-1$'dir.
3. Bütün esas minörler en az 0 olsun. O zaman her $E_k \ge 0$'dır, bu yüzden her $t > 0$ için $\det(tI + A) \ge t^n > 0$. $A$'nın $\lambda < 0$ olan bir özdeğeri olsaydı, $t = -\lambda > 0$ için $\det(tI + A) = \det(A - \lambda I) = 0$ olurdu. Bu yüzden bütün özdeğerler en az 0'dır ve $A$ pozitif yarı tanımlıdır.
:::

::: hint exr:sym-real-condition
$1 + \sqrt{ab}$ ve $1 - \sqrt{ab}$ için özvektörleri bulun ve iç çarpımlarını alın. $ab = 0$ durumlarını ayrı ele alın.
:::

::: hint exr:sym-five-tests
$A$'nın elemanlarına bakın: $(i, j)$ elemanı $i$ ile $j$'den küçük olanıdır. Sıfırdan farklı bütün elemanları 1 olan üçgen bir $R$ deneyin.
:::

::: hint exr:sym-skew
$z = \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x}$ sayısını, @thm:symmetric-real-eigenvalues teoreminin 1. maddesinin ispatındaki gibi eşleniğiyle karşılaştırın.
:::

::: hint exr:sym-jacobi-rotation
Yalnızca 1. ve 2. satır ve sütunlar değişir. $AJ$'nin 3. sütunu $A$'nın 3. sütunudur ve sonra $J^{\mathsf T}(AJ)$'nin 1. satırı, 1. satırın $c$ katından 2. satırın $s$ katının çıkarılmasıdır.
:::

::: hint exr:sym-cholesky-tridiagonal
1\. madde için, $L$'nin $j$. sütununun yalnızca $j$ ve $j + 1$. satırlarda sıfırdan farklı elemanları olduğunu $j$ üzerinden tümevarımla gösterin. 2. madde için, pakette karşılaştırma için hazır bir `near` yardımcısı vardır.
:::

::: hint exr:sym-ata
$A^{\mathsf T}A$'nın $\mathbf{x}$'teki enerjisi, bir vektörün uzunluğunun karesidir.
:::

::: hint exr:sym-sum-pd
4\. madde için çarpımı hesaplayın ve devriğine bakın.
:::

::: hint exr:sym-square-root
İkinci bir kökü $C = \sum_k \mu_k\mathbf{p}_k\mathbf{p}_k^{\mathsf T}$ olarak yazın ve $A = C^2$'nin her $\mathbf{p}_k$ üzerinde nasıl etki ettiğini sorun.
:::

::: hint exr:sym-courant-fischer
$\mathbb{R}^n$ içinde boyutu $k$ olan bir alt uzay ile boyutu $n - k + 1$ olan bir alt uzay her zaman sıfırdan farklı ortak bir vektör içerir. İkincisini, son $n - k + 1$ özvektörün gerdiği uzay olarak seçin.
:::

::: hint exr:sym-sylvester-semidefinite
1\. madde için, bir esas alt matris, sütunları bazı $\mathbf{e}_i$ vektörleri olan bir $P$ matrisi için $P^{\mathsf T}AP$'dir. 3. madde için, $A$'nın $\lambda < 0$ olan bir özdeğeri, $\det(tI + A)$ ifadesini pozitif bir $t$'de sıfır yapar.
:::
