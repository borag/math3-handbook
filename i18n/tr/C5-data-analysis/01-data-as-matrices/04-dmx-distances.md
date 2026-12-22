---
title: "Uzaklıklar ve benzerlikler"
source: content/C5-data-analysis/01-data-as-matrices/04-dmx-distances.md
source_hash: "ea772161"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu cildin birçok yöntemi iki nesnenin birbirine ne kadar yakın olduğunu sorar. Bunların her biri $X$'in satırları arasında bir uzaklığa ihtiyaç duyar ve uzaklığın seçimi modelin bir parçasıdır.

## Üç uzaklık

$x$ ve $y$, $X$'in $\mathbb{R}^p$ içinde vektör olarak yazılmış iki satırı olsun. Öklid uzaklığı $\lVert x - y \rVert_2$ [[euclidean-norm|Öklid normu]], Manhattan uzaklığı ise $\lVert x - y \rVert_1 = \sum_j \lvert x_j - y_j \rvert$'dir. Sıfırdan farklı $x$ ve $y$ için **kosinüs benzerliği** (cosine similarity) şudur:
$$ \cos(x, y) = \frac{x^{\mathsf T} y}{\lVert x \rVert_2 \lVert y \rVert_2} . $$
Bu, iki vektör arasındaki açının kosinüsüdür, bu yüzden $[-1, 1]$ içindedir ve $x$'i ya da $y$'yi pozitif bir sayıyla çarptığımızda değişmez.

Dosyadaki ilk iki penguen $x = (39.1, 18.7, 181, 3750)$ ve $y = (39.5, 17.4, 186, 3800)$'dür. Öklid uzaklıkları 50.27, Manhattan uzaklıkları 56.7'dir ve ikisinde de neredeyse hepsi 50 g'lık kütleden gelir. Kosinüs benzerlikleri $0.9999997$'dir, çünkü iki vektör de, bütün penguenlerinki gibi, neredeyse kütle ekseni boyunca yönelir. Standartlaştırmadan sonra Öklid uzaklığı 0.754'tür ve dört ölçümün hepsi katkıda bulunur.

## Mahalanobis uzaklığı

Standartlaştırma her sütunu kendi yayılımına böler, ama korelasyonları göz ardı eder. Korelasyonlu iki sütun kısmen aynı şeyi ölçer ve ikisini toplayan bir uzaklık bu ortak parçayı iki kez sayar. Çözüm, kovaryans matrisinin tamamını kullanmaktır.

::: definition def:dmx-mahalanobis (Mahalanobis uzaklığı)
$S \in \mathbb{R}^{p \times p}$ simetrik ve pozitif tanımlı olsun. $x, y \in \mathbb{R}^p$ noktalarının $S$ için **Mahalanobis uzaklığı** (Mahalanobis distance) şudur:
$$ d_M(x, y) = \sqrt{(x - y)^{\mathsf T} S^{-1} (x - y)} . $$
$S$, $X$'in örneklem kovaryans matrisi olduğunda $d_M$'ye verinin Mahalanobis uzaklığı deriz.
:::

::: lean def:dmx-mahalanobis
:::

$S$ örneklem kovaryansıysa ve yalnızca köşegeni $D_s^2$'yi tutarsak, $d_M$ standartlaştırılmış verinin Öklid uzaklığıdır. $S = I$ ise Öklid uzaklığıdır. $d_M(x, \bar{x}) = r$ olan $x$ noktalarının kümesi, ortalamanın çevresinde bir elipsoittir; eksenleri $S$'nin özvektörleri boyuncadır ve yarı eksenleri $r \sqrt{\lambda_k}$'dir. Kovaryansı $S$ olan bir [[multivariate-normal-distribution|çok değişkenli normal dağılım]]dan gelen veri için bu elipsoitler yoğunluğun eş düzey yüzeyleridir (@prop:sdist-mvn-density).

Old Faithful'un süresi ölçülmüş 221 püskürmesi, bir püskürmeden önceki bekleme süresinin ve o püskürmenin süresinin, ikisi de dakika cinsinden, $221 \times 2$ bir matrisini verir. Ortalama $\bar{x} = (72.16, 3.49)$'dur ve
$$ S = \begin{bmatrix} 211.51 & -12.19 \\ -12.19 & 1.489 \end{bmatrix} , \qquad r_{12} = -0.687 . $$
@fig:dmx-mahalanobis, veriyi z puanlarıyla, ortalamanın çevresindeki 1 ve 2 Öklid uzaklığındaki çemberlerle ve 1 ve 2 Mahalanobis uzaklığındaki elipslerle birlikte çizer.

::: figure fig:dmx-mahalanobis {fig=c5-dmx-mahalanobis width=0.85}
Old Faithful'un ölçülmüş 221 püskürmesi, bekleme süresinin ve püskürme süresinin z puanlarıyla. Kesikli çemberlerin ortalamaya Öklid uzaklığı 1 ve 2, elipslerin Mahalanobis uzaklığı 1 ve 2'dir. A ve B noktalarının ortalamaya Öklid uzaklığı aynıdır: 2. A korelasyona karşı gider ve Mahalanobis uzaklığı 3.57'dir, B ise korelasyon boyunca gider ve Mahalanobis uzaklığı 1.54'tür.
:::

z puanlarında $A = (\sqrt 2, \sqrt 2)$ ve $B = (\sqrt 2, -\sqrt 2)$ noktalarının ikisi de ortalamadan 2 Öklid uzaklığındadır. Uzun bir beklemenin ardından uzun bir püskürme bu veride alışılmadıktır, uzun bir beklemenin ardından kısa bir püskürme ise yaygındır. Mahalanobis uzaklığı bunu görür: $d_M(A, \bar{x}) = 3.57$ ve $d_M(B, \bar{x}) = 1.54$. $d_M$'ye göre ortalamadan en uzak püskürme, 94 dakikalık bir beklemenin ardından gelen 4.42 dakikalık bir püskürmedir ve $d_M = 2.89$ uzaklığındadır.

221 püskürmenin 47'si ortalamadan en çok 1, 205'i en çok 2 Mahalanobis uzaklığındadır. Düzlemdeki normal veri için en çok $r$ uzaklığında olanların oranı $1 - e^{-r^2/2}$'dir ve bu $\%39$ ile $\%86$ verir. Veride ise bu oranlar $\%21$ ve $\%93$'tür. Püskürmeler iki küme oluşturur ve bunların azı, kümelerin arasındaki ortalamanın yakınındadır. Bölüm 8 bu veriye iki normal dağılımın bir karışımını uydurur.

::: theorem thm:dmx-mahalanobis-invariance (Mahalanobis uzaklığının afin değişmezliği)
$X \in \mathbb{R}^{n \times p}$ matrisinin örneklem kovaryans matrisi $S_X$ pozitif tanımlı olsun. $A \in \mathbb{R}^{p \times p}$ tersinir, $b \in \mathbb{R}^p$ olsun ve $Y$'nin satırları $y_i = A x_i + b$ olsun. O zaman $S_Y = A S_X A^{\mathsf T}$ pozitif tanımlıdır ve bütün $x, x' \in \mathbb{R}^p$ için
$$ d_{M,Y}(A x + b, A x' + b) = d_{M,X}(x, x') . $$
:::

::: proof
$Y$'nin ortalaması $A \bar{x} + b$'dir, dolayısıyla $y_i - \bar{y} = A (x_i - \bar{x})$ ve
$$ S_Y = \frac{1}{n - 1} \sum_i A (x_i - \bar{x})(x_i - \bar{x})^{\mathsf T} A^{\mathsf T} = A S_X A^{\mathsf T} . $$
$v \ne 0$ için $v^{\mathsf T} S_Y v = (A^{\mathsf T} v)^{\mathsf T} S_X (A^{\mathsf T} v) > 0$'dır, çünkü $A^{\mathsf T} v \ne 0$'dır. Demek ki $S_Y$ pozitif tanımlıdır, dolayısıyla tersinirdir ve $S_Y^{-1} = A^{-\mathsf T} S_X^{-1} A^{-1}$'dir. $u = x - x'$ olsun. İki görüntünün farkı $A u$'dur ve
$$ (A u)^{\mathsf T} S_Y^{-1} (A u) = u^{\mathsf T} A^{\mathsf T} A^{-\mathsf T} S_X^{-1} A^{-1} A u = u^{\mathsf T} S_X^{-1} u . $$
Karekök alın.
:::

::: lean thm:dmx-mahalanobis-invariance
:::

Teorem, $A$'nın köşegen olduğu birim değişikliğini, ayrıca dönmeleri ve değişkenlerin karışımlarını kapsar. Öklid uzaklığı yalnızca ortogonal $A$ altında, standartlaştırılmış verinin uzaklığı ise yalnızca köşegen $A$ ve permütasyonlar altında değişmezdir.

## Beyazlatma

Bir $S = L L^{\mathsf T}$ [[cholesky-factorization|Cholesky ayrışımı]], Mahalanobis uzaklığını bir Öklid uzaklığına dönüştürür (@thm:cholesky).

::: proposition prop:dmx-whitening (Beyazlatma)
$X$'in ortalaması $\bar{x}$, örneklem kovaryans matrisi ise pozitif tanımlı $S = L L^{\mathsf T}$ olsun; burada $L$ alt üçgendir. $w_i = L^{-1}(x_i - \bar{x})$ olsun ve $W$'nin satırları $w_i^{\mathsf T}$ olsun. O zaman $W$'nin ortalaması 0, örneklem kovaryansı $I$'dır ve
$$ d_M(x_i, x_j) = \lVert w_i - w_j \rVert_2 \quad \text{şu indislerin hepsi için: } i, j . $$
Her ortogonal $Q$ için $Q w_i$ satırları aynı iki özelliği taşır.
:::

::: lean prop:dmx-whitening
:::

$X$'ten $W$'ye giden dönüşüme **beyazlatma** (whitening) denir, çünkü sonucun kovaryansı beyaz gürültünün kovaryansıdır. İspat, @thm:dmx-mahalanobis-invariance teoreminin $A = L^{-1}$ durumudur ve @exr:dmx-whitening bunu ister. Old Faithful için
$$ L = \begin{bmatrix} 14.543 & 0 \\ -0.838 & 0.887 \end{bmatrix} . $$
Beyazlatılmış birinci koordinat, bekleme süresinin z puanıdır. İkincisi, bekleme süresinin öngördüğü parça çıkarıldıktan sonra püskürme süresinden kalandır ve varyansı 1 olacak biçimde ölçeklenmiştir. @fig:dmx-whitening veriyi önceki ve sonraki hâliyle gösterir.

::: figure fig:dmx-whitening {fig=c5-dmx-whitening width=0.85}
Solda, Old Faithful'un ölçülmüş püskürmeleri dakika cinsinden, 2 Mahalanobis uzaklığındaki elipsle birlikte. Sağda, aynı püskürmeler $S$'nin Cholesky çarpanıyla beyazlatıldıktan sonra. Elips yarıçapı 2 olan çembere, örneklem kovaryansı ise birim matrise dönüşür.
:::

Beyazlatma tek değildir, çünkü herhangi bir $Q w_i$ de işe yarar. Cholesky çarpanıyla $Q = I$ seçimi ucuzdur. PCA beyazlatması $S = V \Lambda V^{\mathsf T}$'yi kullanır ve $x_i - \bar{x}$'i $\Lambda^{-1/2} V^{\mathsf T}(x_i - \bar{x})$'e götürür; bu, varyansı 1 olacak biçimde ölçeklenmiş temel bileşen skorlarını verir.

::: algorithm alg:dmx-mahalanobis (Cholesky ile Mahalanobis uzaklığı)
**Girdi:** simetrik ve pozitif tanımlı bir $S \in \mathbb{R}^{p \times p}$ ve $x, y \in \mathbb{R}^p$ noktaları.

1. Cholesky ile $S = L L^{\mathsf T}$ ayrışımını bulun. Bir pivot pozitif değilse durun: $S$ pozitif tanımlı değildir.
2. $L u = x - y$ sistemini ileri yerine koymayla çözün.
3. $\lVert u \rVert_2$ değerini döndürün.

**Çıktı:** $d_M(x, y)$. Ayrışımın maliyeti bir kez $O(p^3)$'tür, sonra her uzaklığın maliyeti $O(p^2)$'dir.
:::

Algoritma $S^{-1}$'i hiçbir zaman kurmaz. $u^{\mathsf T} u = (x - y)^{\mathsf T} L^{-\mathsf T} L^{-1} (x - y) = (x - y)^{\mathsf T} S^{-1} (x - y)$ olduğundan, $u$'nun normu uzaklıktır.

```go file=examples/C5/describe/describe.go region=mahalanobis
d := make([]float64, len(x))
for j := range x {
    d[j] = x[j] - y[j]
}
z := forward(L, d) // L z = x - y, so z^T z = (x - y)^T S^-1 (x - y)
s := 0.0
for _, v := range z {
    s += v * v
}
return math.Sqrt(s)
```

## Gram matrisi ve uzaklıklar matrisi

Bazı yöntemler nesnelerin yalnızca iç çarpımlarını ya da aralarındaki uzaklıkları kullanır, koordinatları ise hiç kullanmaz.

::: definition def:dmx-gram (Gram matrisi ve uzaklık kareleri matrisi)
$X \in \mathbb{R}^{n \times p}$ matrisinin satırları $x_1^{\mathsf T}, \ldots, x_n^{\mathsf T}$ olsun. Satırların Gram matrisi, $g_{ij} = x_i^{\mathsf T} x_j$ olmak üzere $G = X X^{\mathsf T} \in \mathbb{R}^{n \times n}$'dir. Uzaklık kareleri matrisi, $d_{ij} = \lVert x_i - x_j \rVert_2^2$ olan $D \in \mathbb{R}^{n \times n}$'dir. Daha genel olarak, elemanları negatif olmayan ve köşegeni sıfır olan simetrik bir matrise **benzemezlik matrisi** (dissimilarity matrix) denir.
:::

::: lean def:dmx-gram
:::

Gram matrisi pozitif yarı tanımlıdır, çünkü $v^{\mathsf T} G v = \lVert X^{\mathsf T} v \rVert_2^2 \ge 0$'dır. Bir benzemezlik matrisi herhangi bir yerden gelebilir: şehirler arasındaki yolculuk sürelerinden ya da bir arkadaşlık çizgesinde bir kulübün üyeleri arasındaki adım sayısından. Bölüm 3, böyle bir matrisin ne zaman noktaların uzaklıklarının karelerini tuttuğunu sorar.

::: theorem thm:dmx-gram-distance (Gram matrisinden uzaklıklar)
$G = X X^{\mathsf T}$, $g \in \mathbb{R}^n$ de $G$'nin köşegeni olsun; $D$, $X$'in satırlarının uzaklık kareleri matrisi olsun. O zaman
$$ D = g \mathbf{1}^{\mathsf T} + \mathbf{1} g^{\mathsf T} - 2 G . $$ {#eq:dmx-gram-distance}
:::

::: proof
Kareyi açın: $d_{ij} = (x_i - x_j)^{\mathsf T}(x_i - x_j) = x_i^{\mathsf T} x_i + x_j^{\mathsf T} x_j - 2 x_i^{\mathsf T} x_j = g_i + g_j - 2 g_{ij}$. $g \mathbf{1}^{\mathsf T}$ matrisinin $i$ satırındaki ve $j$ sütunundaki elemanı $g_i$, $\mathbf{1} g^{\mathsf T}$'ninki ise $g_j$'dir.
:::

::: lean thm:dmx-gram-distance
:::

Eşitlik öteki yönde de okunabilir. $J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$, bir vektörü merkezleyen matris olsun. O zaman $-\frac12 J D J = X_c X_c^{\mathsf T}$, yani merkezlenmiş satırların Gram matrisidir (@exr:dmx-gram-distance). Demek ki uzaklıklar, merkezlenmiş noktaların iç çarpımlarını, dolayısıyla noktaları bir ortogonal dönüşüm (bir dönme ya da bir yansıma) ve bir öteleme farkıyla belirler.

::: algorithm alg:dmx-gram-distance (Gram matrisi yoluyla uzaklıkların kareleri)
**Girdi:** bir $X \in \mathbb{R}^{n \times p}$ matrisi.

1. $G = X X^{\mathsf T}$'nin $j \le i$ olan elemanlarını hesaplayın ve onları köşegenin öteki yanına kopyalayın.
2. Bütün $i, j$ için $d_{ij} = g_{ii} + g_{jj} - 2 g_{ij}$ alın.
3. $d_{ii} = 0$ alın.

**Çıktı:** $D$ matrisi. Maliyet $O(n^2 p)$'dir ve 1. adım bir matris çarpımıdır.
:::

```go file=examples/C5/describe/describe.go region=gram
n := len(X)
G := make([][]float64, n)
for i := range G {
    G[i] = make([]float64, n)
    for j := 0; j <= i; j++ {
        for k := range X[i] {
            G[i][j] += X[i][k] * X[j][k]
        }
        G[j][i] = G[i][j]
    }
}
D := make([][]float64, n)
for i := range D {
    D[i] = make([]float64, n)
    for j := range D[i] {
        D[i][j] = G[i][i] + G[j][j] - 2*G[i][j]
    }
    D[i][i] = 0 // exact on the diagonal
}
```

$X X^{\mathsf T}$ çarpımı günümüz makinelerinde hızlı çalışır; kütüphanelerin uzaklıkları bu yolla hesaplamasının nedeni budur. Bedeli sadeleşmedir. Noktalar orijinden uzaktaysa $g_{ii}$, $g_{jj}$ ve $2 g_{ij}$ büyük, farkları ise küçüktür. Önce $X$'i merkezlemek bu kaybın çoğunu giderir. Iris verisinde testler sonucu doğrudan hesaplanan $\sum_k (x_{ik} - x_{jk})^2$ toplamlarıyla karşılaştırır ve en büyük fark $5.5 \times 10^{-14}$'tür.

## Noktaları olmayan bir benzemezlik matrisi

Bir merkezi ve üç yaprağı olan yıldızı alın ve iki köşenin benzemezliği, aralarındaki yolun ayrıt sayısı olsun. Merkez her yaprağa 1 uzaklığında, herhangi iki yaprak birbirine 2 uzaklığındadır. Bu bir metriktir, ama hiçbir Öklid uzayındaki hiçbir dört nokta bu uzaklıklara sahip değildir. @exr:dmx-star bunu üçgen eşitsizliğiyle ispatlar. Başka bir test kareleri kullanır: yol uzunluklarının karelerinin $D$ matrisi için $-\frac12 J D J$ matrisinin özdeğerleri $2$, $2$, $0$ ve $-\frac14$'tür. Bir Gram matrisinin negatif özdeğeri yoktur, bu yüzden $D$ noktaların bir uzaklık kareleri matrisi değildir. Schoenberg teoremi bu testin kesin olduğunu söyler (@exr:dmx-schoenberg). Bölüm 3 onu ispatlar ve 20 şehri aralarındaki uzaklıklardan çizmek için kullanır.

::: check chk:dmx-distances
1. $x = (1, 2, 2)$ ve $y = (2, 0, 1)$ için Öklid, Manhattan ve kosinüs değerlerini bulun.
2. $S = \operatorname{diag}(4, 9)$ için $d_M((2, 3), (0, 0))$ kaçtır?
3. Üç nokta için $g = (1, 1, 2)$ ve $g_{12} = 0$'dır. $d_{12}$ kaçtır?
:::
