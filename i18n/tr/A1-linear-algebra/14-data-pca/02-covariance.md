---
title: Kovaryans matrisi
source: content/A1-linear-algebra/14-data-pca/02-covariance.md
source_hash: "ef1352c3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:pca-variance ile verilen varyans tek bir özelliği anlatır. İki özellik birlikte de değişebilir: iris verisinde, @fig:pca-opening içinde görüldüğü gibi, uzun taç yaprağı olan bir çiçeğin çanak yaprağı da uzun olma eğilimindedir. $j$ ve $k$ özelliklerinin [kovaryans]{.idx}ı bunu ölçer. Kovaryans şudur:
$$ s_{jk} = \frac{1}{N - 1}\sum_{i=1}^{N} (x_{ij} - m_j)(x_{ik} - m_k) , $$ {#eq:pca-covariance-entry}
yani $X_c$'nin $j$. ve $k$. sütunlarının iç çarpımı bölü $N - 1$. Toplamdaki bir terim, örnek iki ortalamaya göre de aynı tarafta yer aldığında pozitif, zıt taraflarda yer aldığında negatiftir. Bu yüzden iki özellik birlikte büyük olma eğiliminde olduğunda $s_{jk} > 0$, biri büyükken öbürü küçük olma eğiliminde olduğunda $s_{jk} < 0$ olur. $j = k$ için kovaryans, $s_j^2$ varyansıdır.

$X_c$ matrisinin sütunlarının bütün iç çarpımları, tek bir matris çarpımının, yani $X_c^{\mathsf T}X_c$ çarpımının elemanlarıdır.

::: definition def:sample-covariance (Örneklem kovaryans matrisi)
$X$, $N \ge 2$ olan $N \times d$ boyutlu bir veri matrisi olsun ve $X_c$ onun merkezlenmiş verisi olsun. $X$ matrisinin **örneklem kovaryans matrisi** (sample covariance matrix), şu $d \times d$ matrisidir:
$$ S = \frac{1}{N - 1}X_c^{\mathsf T}X_c . $$ {#eq:pca-covariance}
$(j, k)$ elemanı $s_{jk}$ kovaryansıdır ve köşegen elemanları $s_1^2, \dots, s_d^2$ varyanslarıdır.
:::

::: lean def:sample-covariance
:::

::: example ex:pca-five-covariance
@ex:pca-five-points içindeki beş nokta için
$$ X_c^{\mathsf T}X_c = \begin{bmatrix} -3 & -1 & 0 & 1 & 3 \\ -3 & -1 & 0 & 3 & 1 \end{bmatrix}\begin{bmatrix} -3 & -3 \\ -1 & -1 \\ 0 & 0 \\ 1 & 3 \\ 3 & 1 \end{bmatrix} = \begin{bmatrix} 20 & 16 \\ 16 & 20 \end{bmatrix} , \qquad S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix} . $$
$4$ kovaryansı pozitiftir: noktalar soldan sağa doğru yükselir.
:::

Özellikler çanak yaprak uzunluğu, çanak yaprak genişliği, taç yaprak uzunluğu, taç yaprak genişliği sırasıyla alındığında iris verisi için
$$ S = \begin{bmatrix} 0.686 & -0.042 & 1.274 & 0.516 \\ -0.042 & 0.190 & -0.330 & -0.122 \\ 1.274 & -0.330 & 3.116 & 1.296 \\ 0.516 & -0.122 & 1.296 & 0.581 \end{bmatrix} . $$ {#eq:pca-iris-covariance}
Çanak yaprak uzunluğunun, taç yaprak uzunluğunun ve taç yaprak genişliğinin birbirleriyle kovaryansları pozitiftir. Çanak yaprak genişliğinin bu üçüyle kovaryansları küçük ve negatiftir.

`Covariance` fonksiyonu, @eq:pca-covariance-entry ile verildiği gibi, $S$ matrisini $X_c$ matrisinden eleman eleman hesaplar:

```go file=examples/A1/pca/pca.go region=covariance
n, d := len(xc), len(xc[0])
s := make(Matrix, d)
for j := range s {
    s[j] = make([]float64, d)
    for k := range s[j] {
        for i := 0; i < n; i++ {
            s[j][k] += xc[i][j] * xc[i][k]
        }
        s[j][k] /= float64(n - 1)
    }
}
return s
```

Maliyeti yaklaşık $Nd^2$ çarpmadır. $s_{kj} = s_{jk}$ olduğu için bunların yarısı gerekli değildir; daha hızlı bir program yalnızca $j \le k$ olan elemanları hesaplar.

## Korelasyon

Bir kovaryansın büyüklüğü, tıpkı bir varyans gibi, birimlere bağlıdır. Birimleri ortadan kaldırmak için iki standart sapmaya bölün. Sonuç [korelasyon]{.idx}dur:
$$ r_{jk} = \frac{s_{jk}}{s_js_k} = \frac{\mathbf{c}_j \cdot \mathbf{c}_k}{\lVert \mathbf{c}_j \rVert\,\lVert \mathbf{c}_k \rVert} , $$
burada $\mathbf{c}_j$ ve $\mathbf{c}_k$, $X_c$ matrisinin sütunlarıdır. Bu, $\mathbb{R}^N$ içinde merkezlenmiş iki sütun arasındaki açının kosinüsüdür. Cauchy-Schwarz eşitsizliğine (@thm:orth-cauchy-schwarz) göre $-1$ ile $1$ arasındadır. Yalnızca merkezlenmiş sütunlardan biri ötekinin katı olduğunda, yani $(x_{ij}, x_{ik})$ noktaları bir doğru üzerinde olduğunda $\pm1$'e eşittir. Beş nokta için $r_{12} = 4/(\sqrt5\sqrt5) = 0.8$ olur. İris verisinin korelasyonları @sec:iris kısmında verilir.

Standartlaştırılmış verinin kovaryans matrisi, bütün korelasyonların matrisidir. Köşegeninde 1 vardır.

## Pozitif yarı tanımlı

Kovaryans matrisi simetriktir, çünkü $(X_c^{\mathsf T}X_c)^{\mathsf T} = X_c^{\mathsf T}X_c$. Bir özelliği daha vardır ve bölümün geri kalanı ona dayanır.

::: theorem thm:covariance-psd (Kovaryans matrisi pozitif yarı tanımlıdır)
$N \times d$ boyutlu bir veri matrisinin örneklem kovaryans matrisi $S$ simetrik ve pozitif yarı tanımlıdır. $S$, ancak ve ancak $X_c$'nin sütunları doğrusal bağımsız ise pozitif tanımlıdır; bunun için de $N \ge d + 1$ gerekir.
:::

::: proof
$\mathbb{R}^d$ içindeki her $\mathbf{w}$ için
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \frac{1}{N - 1}(X_c\mathbf{w})^{\mathsf T}(X_c\mathbf{w}) = \frac{\lVert X_c\mathbf{w} \rVert^2}{N - 1} \ge 0 . $$
Demek ki $S$ pozitif yarı tanımlıdır. Bu değer ancak ve ancak $X_c\mathbf{w} = \mathbf{0}$ olduğunda 0'dır. Bu yüzden ancak ve ancak $X_c$'nin sıfır uzayı $\{\mathbf{0}\}$ ise, yani ancak ve ancak $X_c$'nin sütunları bağımsız ise bütün $\mathbf{w} \ne \mathbf{0}$ için $\mathbf{w}^{\mathsf T}S\mathbf{w} > 0$ olur. Sütunlar, $\mathbb{R}^N$'de toplamı 0 olan vektörlerin alt uzayında yer alır ve bu alt uzayın boyutu $N - 1$'dir. Bu yüzden $d$ bağımsız sütun için $d \le N - 1$ gerekir.
:::

::: lean thm:covariance-psd
:::

Teorem, Bölüm 12'deki @exr:sym-ata alıştırmasının $X_c/\sqrt{N - 1}$ matrisi için yazılmış hâlidir. İspat daha fazlasını verir: $\lVert X_c\mathbf{w} \rVert^2/(N - 1)$ sayısının kendine ait bir anlamı vardır ve @sec:principal-components bunu kullanır.

Pozitif tanımlı bir $S$ matrisinin bir resmi vardır. @cor:principal-axes sonucuna göre, $\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$ olan $\mathbf{x}$ noktalarının kümesi bir elipstir (daha çok boyutta bir elipsoittir). Eksenleri $S$ matrisinin özvektörleri doğrultusundadır ve yarı uzunlukları $S$ matrisinin özdeğerlerinin kareköküdür. Buna [kovaryans elipsi]{.idx} deriz. @fig:covariance-ellipse bu elipsi beş nokta için çizer. Eksenlerinin bulutun yayılımını neden anlattığını @sec:principal-components gösterir.

::: figure fig:covariance-ellipse {fig=a1-covariance-ellipse width=0.6}
Merkezlenmiş beş nokta ve $S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$ için $\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$ elipsi. Uzun ekseni $(1, 1)$ doğrultusundadır ve yarı uzunluğu $\sqrt9 = 3$'tür; kısa ekseni $(-1, 1)$ doğrultusundadır ve yarı uzunluğu $\sqrt1 = 1$'dir.
:::

Bütün özelliklerin varyanslarının toplamına **toplam varyans** (total variance) denir. Bu, $S$ matrisinin izidir:
$$ \operatorname{tr} S = s_1^2 + \dots + s_d^2 = \frac{1}{N - 1}\sum_{i,j} (x_{ij} - m_j)^2 = \frac{\lVert X_c \rVert_F^2}{N - 1} . $$ {#eq:pca-total-variance}
Bu, noktaların ortalamaya uzaklıklarının karelerinin ortalamasıdır; yalnızca $N$ yerine $N - 1$ kullanılır. Beş nokta için $\operatorname{tr} S = 10$, iris verisi için $\operatorname{tr} S = 4.573$ olur.

::: pitfall pit:pca-n-or-n-minus-one
Programlar çarpan konusunda aynı fikirde değildir. `numpy.cov` fonksiyonu varsayılan olarak $N - 1$'e böler, ama `numpy.var` $N$'ye böler ve makine öğrenmesi üzerine birçok kitap kovaryans matrisi için $N$ kullanır. PCA'nın doğrultuları değişmez. Varyanslar $N/(N - 1)$ çarpanıyla değişir ve bu küçük $N$ için önemlidir. İki programdan gelen sayıları karşılaştırmadan önce çarpanı kontrol edin.
:::

::: check chk:pca-covariance
1. @chk:pca-data-matrix içindeki $(2, 0)$, $(4, 1)$, $(6, 5)$ noktalarının kovaryans matrisini ve korelasyonunu bulun.
2. Bir veri kümesinde $N = 3$ örnek ve $d = 3$ özellik var. Kovaryans matrisi pozitif tanımlı olabilir mi?
3. İki özelliğin varyansları 4 ve 9'dur. Kovaryanslarının olabilecek en büyük ve en küçük değerleri nedir?
:::
