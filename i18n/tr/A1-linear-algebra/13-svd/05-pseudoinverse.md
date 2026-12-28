---
title: Sözde ters
source: content/A1-linear-algebra/13-svd/05-pseudoinverse.md
source_hash: "2442beaf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kare olmayan ya da kare ama tekil olan bir matrisin tersi yoktur. Yine de yalnızca pozitif tekil değerleri tersine çevirirsek @eq:svd-inverse formülü anlamını korur. Sonuç, ters yerine kullanılabilecek en iyi matristir ve her türden en küçük kareler problemini çözer.

::: definition def:pseudoinverse (Sözde ters)
$A = U\Sigma V^{\mathsf T}$, rankı $r$ olan $m \times n$ boyutlu $A$ matrisinin bir tekil değer ayrışımı olsun. $A$'nın **sözde ters**i (pseudoinverse), şu $n \times m$ boyutlu matristir:
$$ A^{+} = V\Sigma^{+}U^{\mathsf T} = \frac{1}{\sigma_1}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} + \dots + \frac{1}{\sigma_r}\mathbf{v}_r\mathbf{u}_r^{\mathsf T} , $$ {#eq:pinv}
Burada $\Sigma^{+}$, köşegeninde $1/\sigma_1, \dots, 1/\sigma_r$ bulunan ve başka yerlerde sıfır olan $n \times m$ boyutlu matristir.
:::

::: lean def:pseudoinverse
:::

Sözde ters, $A$'nın etkisini yapabildiği yerde geri alır. $i \le r$ için $\mathbf{u}_i$ vektörünü $\mathbf{v}_i/\sigma_i$ vektörüne geri gönderir ve sol sıfır uzayını sıfıra gönderir. Böylece $i \le r$ için $A^{+}A\mathbf{v}_i = \mathbf{v}_i$ ve $i > r$ için $A^{+}A\mathbf{v}_i = \mathbf{0}$ olur. Yani $A^{+}A$, satır uzayı üzerine ortogonal izdüşümdür ve aynı biçimde $AA^{+}$ da sütun uzayı üzerine ortogonal izdüşümdür. Satır uzayında ve sütun uzayında $A$ ile $A^{+}$ birbirinin tersidir.

Tanım, tek olmayan $U$ ve $V$ seçimine bağlı görünür. Bağlı değildir: @thm:pseudoinverse teoremi $A^{+}\mathbf{b}$ vektörünü ayrışım kullanmadan betimler, bu yüzden her seçim aynı matrisi verir.

::: theorem thm:pseudoinverse (Sözde ters en küçük kareler problemini çözer)
$\mathbb{R}^m$ içindeki her $\mathbf{b}$ için $\mathbf{x}^{+} = A^{+}\mathbf{b}$ vektörü $\lVert A\mathbf{x} - \mathbf{b} \rVert$ değerini minimum yapar. Bunu minimum yapan bütün vektörler arasında $\mathbf{x}^{+}$ uzunluğu en küçük olan tek vektördür ve $A$'nın satır uzayında bulunan tek vektördür.
:::

::: proof
$\mathbf{y} = V^{\mathsf T}\mathbf{x}$ ve $\mathbf{c} = U^{\mathsf T}\mathbf{b}$ alalım. Ortogonal matrisler uzunlukları korur, bu yüzden
$$ \lVert A\mathbf{x} - \mathbf{b} \rVert^2 = \lVert U^{\mathsf T}(U\Sigma V^{\mathsf T}\mathbf{x} - \mathbf{b}) \rVert^2 = \lVert \Sigma\mathbf{y} - \mathbf{c} \rVert^2 = \sum_{i=1}^{r} (\sigma_iy_i - c_i)^2 + \sum_{i=r+1}^{m} c_i^2 . $$
Son toplam $\mathbf{y}$'ye bağlı değildir. İlk toplam, ancak ve ancak $i \le r$ için $y_i = c_i/\sigma_i$ olduğunda sıfırdır ve $y_{r+1}, \dots, y_n$ serbesttir. Dolayısıyla minimum yapan vektörler, bu $y_1, \dots, y_r$ değerleriyle ve diğer elemanları keyfî olan $\mathbf{x} = V\mathbf{y}$ vektörleridir. $\lVert \mathbf{x} \rVert = \lVert \mathbf{y} \rVert$ olduğundan en kısa vektörde $y_{r+1} = \dots = y_n = 0$ olur. Bu vektör $\mathbf{x} = \sum_{i \le r} (c_i/\sigma_i)\mathbf{v}_i = \sum_{i \le r} \mathbf{v}_i(\mathbf{u}_i^{\mathsf T}\mathbf{b})/\sigma_i = A^{+}\mathbf{b}$ vektörüdür. Minimum yapan vektörler arasında $\mathbf{v}_1, \dots, \mathbf{v}_r$ vektörlerinin gerdiği uzayda bulunan tek vektör budur; bu uzay, @thm:svd-rank gereğince satır uzayıdır.
:::

::: lean thm:pseudoinverse
:::

@fig:pseudoinverse-geometry içindeki resim teoremi tekil bir $2 \times 2$ matris için gösteriyor. $\mathbb{R}^m$ içinde $\mathbf{b}$ vektörü sütun uzayında değildir ve ulaşabileceğimiz en iyi nokta onun $\mathbf{p}$ izdüşümüdür. $\mathbb{R}^n$ içinde $A\mathbf{x} = \mathbf{p}$ denkleminin bütün çözümleri, sıfır uzayına paralel bir doğru oluşturur. Sözde ters, bu doğrunun orijine en yakın noktasını seçer. Bu nokta, doğrunun satır uzayını kestiği yerdir.

::: figure fig:pseudoinverse-geometry {fig=a1-pseudoinverse-geometry width=0.9}
$A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ ve $\mathbf{b} = (3, 1)$ için sözde ters. Sağda, $\mathbb{R}^m$ içinde: sütun uzayı $(1, 2)$ noktasından geçen doğrudur ve $\mathbf{p} = (1, 2)$, $\mathbf{b}$'nin izdüşümüdür. Solda, $\mathbb{R}^n$ içinde: $A\mathbf{x} = \mathbf{p}$ denkleminin çözümleri sıfır uzayına paralel bir doğru oluşturur. Bu doğrunun satır uzayındaki noktası, en kısa çözüm olan $\mathbf{x}^{+} = A^{+}\mathbf{b} = (0.2, 0.4)$ noktasıdır.
:::

::: example ex:pinv-rank-one
$\mathbf{w} = (1, 2)$ için $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} = \mathbf{w}\mathbf{w}^{\mathsf T}$ matrisinin indirgenmiş tekil değer ayrışımı tek terimlidir: $\sigma_1 = 5$ ve $\mathbf{u}_1 = \mathbf{v}_1 = (1, 2)/\sqrt5$. Bu yüzden
$$ A^{+} = \frac{1}{5}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} = \frac{1}{25}\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} = \frac{A}{25} . $$
$\mathbf{b} = (3, 1)$ için bu, $\mathbf{x}^{+} = (3 + 2, 6 + 4)/25 = (0.2, 0.4)$ verir ve resimdeki gibi $A\mathbf{x}^{+} = (1, 2) = \mathbf{p}$ olur.
:::

::: example ex:pinv-tall
@ex:svd-tall içindeki, $\sigma_1 = \sqrt3$ ve $\sigma_2 = 1$ olan uzun $B$ matrisi için
$$ B^{+} = \frac{1}{\sqrt3}\,\frac{1}{\sqrt2}\begin{bmatrix} 1 \\ 1 \end{bmatrix}\frac{1}{\sqrt6}\begin{bmatrix} 2 & 1 & 1 \end{bmatrix} + \frac{1}{\sqrt2}\begin{bmatrix} -1 \\ 1 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 0 & 1 & -1 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 1 & -1 & 2 \\ 1 & 2 & -1 \end{bmatrix} . $$
Kontrol edin: $B$'nin sütunları doğrusal bağımsız olduğundan $B^{+}B$, 2. mertebeden birim matristir.
:::

İki özel durum, sözde tersi önceki bölümlerle bağlar. $A$ kare ve tersinir ise $r = m = n$, $\Sigma^{+} = \Sigma^{-1}$ ve $A^{+} = A^{-1}$ olur. $A$'nın sütunları doğrusal bağımsız ise $A^{\mathsf T}A$, @prop:orth-gram-invertible gereğince tersinirdir ve
$$ A^{+} = (A^{\mathsf T}A)^{-1}A^{\mathsf T} , $$ {#eq:pinv-full-column-rank}
olur, çünkü $(A^{\mathsf T}A)^{-1}A^{\mathsf T} = V(\Sigma^{\mathsf T}\Sigma)^{-1}V^{\mathsf T}V\Sigma^{\mathsf T}U^{\mathsf T} = V(\Sigma^{\mathsf T}\Sigma)^{-1}\Sigma^{\mathsf T}U^{\mathsf T}$ ve $(\Sigma^{\mathsf T}\Sigma)^{-1}\Sigma^{\mathsf T} = \Sigma^{+}$ eşitlikleri geçerlidir. Bu, @eq:orth-normal-equations normal denklemlerinin matrisidir. Sütunlar doğrusal bağımlı olduğunda normal denklemlerin birçok çözümü vardır ve sözde ters, @ex:lsq-normal-dependent içindeki gibi en kısa olanı seçer.

::: algorithm alg:pinv (SVD ile sözde ters)
1. $A = U\Sigma V^{\mathsf T}$ ayrışımını hesaplayın
2. bir tolerans seçin ve $\sigma_i \le \text{tol} \cdot \sigma_1$ koşulunu sağlayan her $\sigma_i$ değerini sıfır sayın
3. diğer $\sigma_i$ değerleri üzerinden $\mathbf{v}_i\mathbf{u}_i^{\mathsf T}/\sigma_i$ toplamını döndürün
:::

Go ile:

```go file=examples/A1/svd/pinv.go region=pinv
u, sigma, v, _ := SVD(a)
m, n := len(a), len(a[0])
x := zeros(n, m)
for k, s := range sigma {
    if s <= tol*sigma[0] {
        break // the values are sorted, so the rest count as zero too
    }
    for i := 0; i < n; i++ { // add v_k u_k^T / σ_k
        for j := 0; j < m; j++ {
            x[i][j] += v[i][k] * u[j][k] / s
        }
    }
}
return x
```

Tolerans önemlidir. Kayan noktalı hesapta $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ gibi rankı 1 olan bir matriste $\sigma_2$, 0 yerine $10^{-16}$ çıkabilir ve $1/\sigma_2 = 10^{16}$ sonucu bozardı. Sözde ters, $A$'nın sürekli bir fonksiyonu değildir: $\operatorname{diag}(1, \varepsilon)$ matrislerinin sözde tersleri $\operatorname{diag}(1, 1/\varepsilon)$ matrisleridir ve bunlar $\varepsilon \to 0$ iken $\operatorname{diag}(1, 0)^{+} = \operatorname{diag}(1, 0)$ matrisine yaklaşmaz. $10^{-12}$ gibi bir tolerans bir seçim yapar: bunun altındaki tekil değerler gürültü sayılır. Paketin testleri sonucu kontrol etmek için bir sonraki nottaki dört koşulu kullanır.

::: remark rem:penrose
Penrose 1955'te, $X = A^{+}$ matrisinin
$$ AXA = A , \qquad XAX = X , \qquad (AX)^{\mathsf T} = AX , \qquad (XA)^{\mathsf T} = XA $$
koşullarını sağlayan tek matris olduğunu gösterdi [@penrose1955]. Bu dört denklem, hiçbir ayrışım kullanmadan $A^{+}$ matrisini tanımlar. @exr:svd-penrose, $A^{+}$ matrisinin bunları sağladığını kontrol etmenizi ister.
:::

::: check chk:svd-pinv
1. $m \times n$ boyutlu sıfır matrisinin sözde tersi nedir?
2. $A = \operatorname{diag}(2, 0, -5)$ için $A^{+}$ matrisini bulun.
3. @ex:svd-tall içindeki $B$ ve $\mathbf{b} = (2, 1, 1)$ için $B^{+}\mathbf{b}$ vektörünü hesaplayın ve $B\mathbf{x}^{+} = \mathbf{b}$ olduğunu kontrol edin.
:::
