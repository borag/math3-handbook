---
title: Hesaplama
source: content/P2-statistics/10-least-squares-regression/09-ols-computing.md
source_hash: "7557c74e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$ formülü bir program önerir: $X^{\mathsf T}X$ matrisini kurun ve normal denklemleri çözün. Bazı veri kümeleri için bu yol, hiçbir uyarı vermeden tek bir doğru basamağı bile olmayan sayılar döndürür. Bu kısım bunun nedenini gösterir ve uyumu, istatistik programlarının yaptığı gibi, bunun yerine Householder QR ile hesaplar.

## Aynı kestirime giden iki yol

Birinci yol $X^{\mathsf T}X$ ve $X^{\mathsf T}\mathbf{y}$ değerlerini kurar ve normal denklemleri Cholesky yöntemiyle çözer, çünkü $X^{\mathsf T}X$ pozitif tanımlıdır. İkinci yol $X = Q_1R$ ayrışımını yapar. Burada $Q_1$, sütunları ortonormal olan $n \times p$ boyutlu bir matristir ve $R$ üst üçgen bir matristir. Sonra $R\hat{\boldsymbol{\beta}} = Q_1^{\mathsf T}\mathbf{y}$ sistemini geriye doğru yerine koyma ile çözer (@thm:least-squares-qr). Kesin aritmetikte ikisi de aynı sonucu verir, çünkü $R^{\mathsf T}R = X^{\mathsf T}X$ olur.

Kayan noktalı aritmetikte ise farklıdırlar. $A$ matrisli bir sistemin çözücüsü, çift duyarlığın yaklaşık 16 ondalık basamağından yaklaşık $\log_{10}\kappa(A)$ kadarını kaybedebilir. Burada $\kappa$, @def:condition-number içindeki koşul sayısıdır. $X^{\mathsf T}X$ matrisinin tekil değerleri, $X$ matrisinin tekil değerlerinin karesidir, bu yüzden şu eşitlik geçerlidir:
$$ \kappa(X^{\mathsf T}X) = \kappa(X)^2 . $$
Normal denklemler, daha başlamadan kaybedilen basamak sayısını iki katına çıkarır. QR yolu $X$ ile çalışır ve küçük artıklı bir uyum için hatası $\kappa(X)$ ile belirlenir.

::: example ex:ols-ill-conditioned (Kısa bir aralıkta polinom)
$x_i = 10 + \frac{i}{29}$, $i = 0, \dots, 29$ olan 30 noktayı, $1, x, x^2, x^3, x^4$ sütunlarını, hepsi 1'e eşit katsayıları ve gürültüsüz $\mathbf{y} = X\boldsymbol{\beta}$ değerini alın. Sütunlar neredeyse paraleldir, çünkü $[10, 11]$ aralığında $x^4$, daha düşük kuvvetlerin bir bileşiminden pek farklı değildir. Burada $\kappa(X) = 3.0 \cdot 10^{10}$ ve $\kappa(X^{\mathsf T}X) = 3.1 \cdot 10^{19}$ olur. Bu sayı, makine duyarlığının tersi olan $4.5 \cdot 10^{15}$ değerinden büyüktür. Paketin `TestIllConditioned` testi problemi iki yolla da çözer. Householder QR, $\hat{\boldsymbol{\beta}}$ değerini $9.6 \cdot 10^{-7}$ göreli hatayla döndürür. Normal denklemler, göreli hatası 45 olan bir vektör döndürür: tek bir basamak bile doğru değildir. 5. derece için $\kappa(X^{\mathsf T}X) = 4.3 \cdot 10^{21}$ olur ve Cholesky yöntemi durur, çünkü hesaplanan $X^{\mathsf T}X$ pozitif tanımlı değildir.
:::

Koşul sayıları dereceyle birlikte hızla büyür: 2 ile 5 arasındaki dereceler için $\kappa(X)$ sırasıyla $1.6 \cdot 10^5$, $6.8 \cdot 10^7$, $3.0 \cdot 10^{10}$ ve $1.3 \cdot 10^{13}$ olur. Bunun büyük kısmı kendi yarattığımız bir sorundur. Kuvvetleri kurmadan önce $x$ yerine $t = \frac{x - \bar x}{s_x}$ alın. O zaman 4. dereceden tasarımın $\kappa$ değeri $14.7$ olur. Uyum değerleri aynı kalır, çünkü sütunlar aynı uzayı gerer.

## Householder QR

Bir Householder yansıması olan $I - 2\frac{\mathbf{v}\mathbf{v}^{\mathsf T}}{\mathbf{v}^{\mathsf T}\mathbf{v}}$, seçilmiş bir vektörü $\mathbf{e}_1$'in bir katına gönderir (@def:householder-reflection). Bu tür yansımalar $X$'in sütunlarına birer birer uygulanınca $X$ üst üçgen olur. Her yansıma ortogonal olduğu için uzunlukları korur ve koşul sayısını artırmaz. Alston Householder bu üçgenleştirmeyi 1958'de ortaya koydu [@householder1958]. Gene Golub da 1965'te en küçük kareler problemlerini normal denklemlerin matrisi olmadan çözmek için bu yöntemi kullandı [@golub1965b].

::: algorithm alg:ols-qr (Householder QR ile en küçük kareler)
Girdi: $n \ge p$ olan $n \times p$ boyutlu bir $X$ matrisi ve $\mathbf{y} \in \mathbb{R}^n$. Çıktı: $\hat{\boldsymbol{\beta}}$ ya da sütunların bağımlı olduğunu bildiren bir rapor.

1. $X$'i $R$ içine kopyalayın. $k = 1, \dots, p$ için:
2. $\mathbf{a}$, $R$'nin $k$. sütununun $k, \dots, n$ elemanları olsun. $\lVert\mathbf{a}\rVert$, küçük bir toleransın $X$'in büyüklüğüyle çarpımından küçükse durun: $k$. sütun önceki sütunların gerdiği uzaydadır.
3. $\alpha = -\operatorname{sign}(a_1)\lVert\mathbf{a}\rVert$ ve $\mathbf{v} = \mathbf{a} - \alpha\mathbf{e}_1$ olsun. $\mathbf{v}$ vektörünün yansımasını $R$'nin $k, \dots, p$ sütunlarının $k, \dots, n$ satırlarına uygulayın ve $\mathbf{v}$'yi saklayın.
4. Saklanan $p$ yansımayı sırayla $\mathbf{y}$'ye uygulayın ve $\mathbf{c}$, sonucun ilk $p$ elemanı olsun.
5. $R$'nin üstteki $p \times p$ bloğuyla $R\hat{\boldsymbol{\beta}} = \mathbf{c}$ üçgensel sistemini geriye doğru yerine koyma ile çözün.
:::

$\alpha$'nın işareti $a_1$'in işaretinin tersidir, böylece $a_1 - \alpha$ aynı işaretli iki sayının toplamı olur ve hiçbir basamak sadeleşmez. Program problemi çözmek için $Q_1$'i kurmaz. $\mathbf{v}$ vektörlerini saklar ve yansımaları $\mathbf{y}$'ye uygular. `HouseholderQR` içindeki 3. adım şöyledir:

```go file=examples/P2/regress/regress.go region=householder
norm := colNorm(R, k, k) // the length of the column below row k
if norm <= 1e-13*scale {
    return nil, ErrRank // column k is in the span of the others
}
alpha := -math.Copysign(norm, R[k][k])
v := make([]float64, n-k)
for i := k; i < n; i++ {
    v[i-k] = R[i][k]
}
v[0] -= alpha // v = a - alpha e_1, with no cancellation
vv := dot(v, v)
for j := k; j < p; j++ { // apply H = I - 2 v v^T / (v^T v)
    s := 0.0
    for i := k; i < n; i++ {
        s += v[i-k] * R[i][j]
    }
    s *= 2 / vv
    for i := k; i < n; i++ {
        R[i][j] -= s * v[i-k]
    }
}
```

`scale` değişkeni $X$'in en büyük sütun uzunluğudur. 2. adımdaki test, @pit:ols-dummy-trap içindeki kukla değişken tuzağı gibi rank eksiği olan bir tasarımı `ErrRank` hatasıyla yakalar. Ayrışımın maliyeti yaklaşık $2np^2 - \frac23p^3$ işlemdir ve bu, $X^{\mathsf T}X$'i kurmanın maliyetinin en çok iki katıdır.

## Ayrışımdan elde edilen tanılar

Ayrışım, bölümün öbür niceliklerini $X^{\mathsf T}X$'i kurmadan verir. $X = Q_1R$ ve $Q_1^{\mathsf T}Q_1 = I$ eşitliklerinden şunlar bulunur:
$$ H = Q_1R(R^{\mathsf T}R)^{-1}R^{\mathsf T}Q_1^{\mathsf T} = Q_1Q_1^{\mathsf T} , \qquad (X^{\mathsf T}X)^{-1} = R^{-1}R^{-\mathsf T} . $$
Yani $h_{ii}$ şapka değeri, $Q_1$'in $i$. satırının uzunluğunun karesidir ve standart hatalar için yalnızca $R$ üçgen matrisinin tersi gerekir. `Fit`, katsayıları, artıkları, şapka değerlerini, $s^2$'yi, standart hataları ve $t$ istatistiklerini bu yolla hesaplar. Uydurulmuş modelin metotları öbür tanıları, bir katsayı için aralıkları ve yeni bir satırdaki standart hataları verir. `Ridge`, ridge problemini, $\begin{bmatrix} X \\ \sqrt\lambda I \end{bmatrix}$ yığılmış matrisinin ve $(\mathbf{y}, \mathbf{0})$ yanıtının en küçük kareler problemi olarak, yine QR ile çözer. Her sütunu cezalandırır, bu yüzden ona sabit terimi olmayan, merkezlenmiş ve ölçeklenmiş sütunlar verin.

::: pitfall pit:ols-raw-powers (Ham kuvvetler kötü bir tasarım oluşturur)
0'dan uzak bir değişkenin $x, x^2, x^3, \dots$ kuvvetleri, @ex:ols-ill-conditioned ile gösterildiği gibi, neredeyse paraleldir. Önce değişkeni merkezleyin ve ölçekleyin ya da ortogonal polinomlar kullanın. Model ve uyum değerleri değişmez ama koşul sayısı birçok mertebe düşebilir.
:::

::: check chk:ols-computing
1. Bir tasarımda $\kappa(X) = 10^6$. Normal denklemler yaklaşık kaç basamak kaybedebilir? QR kaç basamak kaybeder?
2. $\kappa(X^{\mathsf T}X) = \kappa(X)^2$ neden doğrudur? Tekil değer ayrışımını kullanın.
3. $X = Q_1R$ için $Q_1^{\mathsf T}Q_1 = I$ eşitliğinden $\sum_i h_{ii} = p$ olduğunu gösterin.
:::
