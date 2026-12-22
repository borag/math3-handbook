---
title: En küçük kareler kestiricisi
source: content/P2-statistics/10-least-squares-regression/03-ols-estimator.md
source_hash: "f53b81e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ols-line içindeki en küçük kareler doğrusu bir kareler toplamını en küçük yapar. Aynı fikir her tasarım matrisi için işler. Matris biçiminde kareler toplamı bir vektörün uzunluğunun karesidir ve minimum, A1'deki gibi bir ortogonal izdüşümdür. Bu kısım kestiriciyi yazar, izdüşümün matrisine ad verir ve onun özelliklerini sıralar.

## Kestirici

::: definition def:ols-estimator (En küçük kareler kestiricisi)
@def:ols-linear-model içindeki modelde, $\boldsymbol{\beta}$ için **en küçük kareler kestiricisi** (least squares estimator), şu ifadeyi en küçük yapan $\hat{\boldsymbol{\beta}}$ vektörüdür:
$$ S(\mathbf{b}) = \lVert \mathbf{Y} - X\mathbf{b} \rVert^2 = \sum_{i=1}^n (Y_i - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2 , \qquad \mathbf{b} \in \mathbb{R}^p . $$
:::

::: lean def:ols-estimator
:::

Tanım bir minimum ister. Aşağıdaki teorem bu minimumun var olduğunu, tek olduğunu ve nasıl hesaplanacağını söyler.

::: theorem thm:ols-estimator-formula (En küçük kareler kestiricisi)
$X$, rankı $p$ olan $n \times p$ boyutlu bir matris olsun. Her $\mathbf{Y}$ için $S$ fonksiyonunun tek bir minimumu vardır ve bu minimum şu noktadadır:
$$ \hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y} . $$ {#eq:ols-estimator}
$X\hat{\boldsymbol{\beta}}$ vektörü, $\mathbf{Y}$'nin $C(X)$ sütun uzayı üzerindeki ortogonal izdüşümüdür ve $X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = \mathbf{0}$ olur.
:::

::: proof
$X^{\mathsf T}X$ matrisi @thm:ata-invertible gereğince tersinirdir, bu yüzden $\hat{\boldsymbol{\beta}}$ tanımlıdır. Bu vektör $X^{\mathsf T}X\hat{\boldsymbol{\beta}} = X^{\mathsf T}\mathbf{Y}$ normal denklemlerini sağlar, dolayısıyla $X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = \mathbf{0}$ olur. $\mathbf{b} \in \mathbb{R}^p$ olsun. $\mathbf{Y} - X\mathbf{b} = (\mathbf{Y} - X\hat{\boldsymbol{\beta}}) + X(\hat{\boldsymbol{\beta}} - \mathbf{b})$ yazın. Uzunluğun karesindeki çapraz terim şudur:
$$ 2(\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}X^{\mathsf T}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}) = 0 , $$
Dolayısıyla şu bulunur:
$$ S(\mathbf{b}) = S(\hat{\boldsymbol{\beta}}) + \lVert X(\hat{\boldsymbol{\beta}} - \mathbf{b}) \rVert^2 \ge S(\hat{\boldsymbol{\beta}}) . $$
Eşitlik ancak ve ancak $X(\hat{\boldsymbol{\beta}} - \mathbf{b}) = \mathbf{0}$ olduğunda geçerlidir. $X$'in sütunları bağımsız olduğundan bu, $\mathbf{b} = \hat{\boldsymbol{\beta}}$ demektir. $\mathbf{Y} - X\hat{\boldsymbol{\beta}}$ vektörü $X$'in her sütununa ortogonaldir, bu yüzden $X\hat{\boldsymbol{\beta}}$, $\mathbf{Y}$'nin $C(X)$ üzerindeki ortogonal izdüşümüdür (@prop:lsq-projection).
:::

::: lean thm:ols-estimator-formula
:::

Gözlenen $\mathbf{y}$ verisinde $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$ kestirimi, A1'deki anlamda $X\mathbf{b} = \mathbf{y}$ sisteminin en küçük kareler çözümüdür (@thm:least-squares-unique). Burada yeni olan bakış açısıdır. Veriler görülmeden önce $\hat{\boldsymbol{\beta}}$ rastgele bir vektördür, $\boldsymbol{\beta}$'nın bir [[estimator|kestiricisidir]] ve onun dağılımını sorabiliriz. Tanım olasılık kullanmaz: en küçük kareler kestiricisi her veri için tanımlıdır. Model @sec:ols-moments içinde devreye girer ve kestiriciye özelliklerini orada verir.

Basit model için @eq:ols-estimator, @eq:ols-line sonucunu geri verir. Bölüm 12, normal hatalarda en küçük kareler kestiricisinin aynı zamanda $\boldsymbol{\beta}$'nın en çok olabilirlik kestiricisi olduğunu gösterir (@def:mle-mle).

## Şapka matrisi

::: definition def:ols-hat-matrix (Şapka matrisi)
Rankı $p$ olan bir $X$ tasarım matrisinin **şapka matrisi** (hat matrix), $n \times n$ boyutlu şu matristir:
$$ H = X(X^{\mathsf T}X)^{-1}X^{\mathsf T} . $$
:::

::: lean def:ols-hat-matrix
:::

Ad, $\hat{\mathbf{Y}} = H\mathbf{Y}$ formülünden gelir: $H$ matrisi $\mathbf{Y}$'ye şapka takar. Bu, $C(X)$ üzerindeki ortogonal izdüşümün matrisidir ve yalnızca bu alt uzaya bağlıdır (@prop:orth-projection-matrix).

::: definition def:ols-fitted-residual (Uyum değerleri ve artıklar)
$\hat{\mathbf{Y}} = X\hat{\boldsymbol{\beta}} = H\mathbf{Y}$ vektörünün elemanlarına **uyum değeri** (fitted value) denir. Artıklar, $\mathbf{e} = \mathbf{Y} - \hat{\mathbf{Y}} = (I - H)\mathbf{Y}$ vektörünün elemanlarıdır. Artık kareler toplamı $\operatorname{RSS} = \lVert \mathbf{e} \rVert^2 = \sum_i e_i^2$ olarak tanımlanır.
:::

::: lean def:ols-fitted-residual
:::

[[residual|Artıklar]] olan $e_i$ değerleri, $\varepsilon_i$ hataları değildir. Hatalar gerçek doğruya olan uzaklıklardır ve gözlenemez. Artıklar uyum doğrusuna olan uzaklıklardır ve veriden hesaplanır.

::: proposition prop:ols-hat-properties (Şapka matrisinin özellikleri)
$X$, rankı $p$ olan $n \times p$ boyutlu bir matris ve $H$ onun şapka matrisi olsun. O zaman

1. $H^{\mathsf T} = H$ ve $H^2 = H$;
2. $HX = X$ ve $(I - H)X = 0$;
3. $\operatorname{tr} H = p$ ve $\operatorname{tr}(I - H) = n - p$;
4. $X^{\mathsf T}\mathbf{e} = \mathbf{0}$ ve $\hat{\mathbf{Y}}^{\mathsf T}\mathbf{e} = 0$; $X$'in bir sabit terim sütunu varsa artıkların toplamı 0'dır.
:::

::: proof
$X^{\mathsf T}X$ matrisi simetriktir, tersi de simetriktir ve $H^{\mathsf T} = X(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H$ olur. Ayrıca şunlar geçerlidir:
$$ H^2 = X(X^{\mathsf T}X)^{-1}(X^{\mathsf T}X)(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H , \qquad HX = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}X = X . $$
İz için $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ eşitliği $\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T}X)^{-1}X^{\mathsf T}X\big) = \operatorname{tr} I_p = p$ sonucunu verir ve $\operatorname{tr}(I - H) = n - p$ olur. Son olarak $X^{\mathsf T}\mathbf{e} = X^{\mathsf T}(I - H)\mathbf{Y} = \big((I - H)X\big)^{\mathsf T}\mathbf{Y} = \mathbf{0}$ ve $\hat{\mathbf{Y}}^{\mathsf T}\mathbf{e} = \hat{\boldsymbol{\beta}}^{\mathsf T}X^{\mathsf T}\mathbf{e} = 0$ olur. $X$'in ilk sütunu $\mathbf{1}$ ise $X^{\mathsf T}\mathbf{e}$ vektörünün ilk elemanı $\sum_i e_i = 0$ olur.
:::

::: lean prop:ols-hat-properties
:::

Böylece veri vektörü iki ortogonal parçaya ayrılır: $\mathbf{Y} = \hat{\mathbf{Y}} + \mathbf{e}$. Burada $\hat{\mathbf{Y}}$, $C(X)$ içindedir ve $\mathbf{e}$ ona ortogonaldir. Pisagor teoremi gereğince şu eşitlik geçerlidir:
$$ \lVert \mathbf{Y} \rVert^2 = \lVert \hat{\mathbf{Y}} \rVert^2 + \lVert \mathbf{e} \rVert^2 . $$ {#eq:ols-pythagoras}
$H$'nin rankı, $C(X)$'in boyutu olan $p$'dir ve $I - H$'nin rankı $n - p$'dir. Bu iki sayı @sec:ols-inference içinde serbestlik derecesi olarak geri gelir.

::: example ex:ols-three-points (Uzayda üç nokta)
$n = 3$ alın; sütunlar $\mathbf{1} = (1, 1, 1)$ ve $\mathbf{x} = (1, 2, 3)$, ayrıca $\mathbf{y} = (1, 3, 2)$ olsun. O zaman şunlar bulunur:
$$ X^{\mathsf T}X = \begin{bmatrix} 3 & 6 \\ 6 & 14 \end{bmatrix} , \qquad (X^{\mathsf T}X)^{-1} = \frac16 \begin{bmatrix} 14 & -6 \\ -6 & 3 \end{bmatrix} , \qquad X^{\mathsf T}\mathbf{y} = \begin{bmatrix} 6 \\ 13 \end{bmatrix} , $$
Dolayısıyla $\hat{\boldsymbol{\beta}} = \frac16 (84 - 78, \, -36 + 39) = (1, 0.5)$ olur. Uyum değerleri $\hat{\mathbf{y}} = (1.5, 2, 2.5)$ ve artıklar $\mathbf{e} = (-0.5, 1, -0.5)$ olur. Artıkların toplamı 0'dır ve $\mathbf{e} \cdot \mathbf{x} = -0.5 + 2 - 1.5 = 0$ olur. Uzunlukların kareleri $14 = 12.5 + 1.5$ eşitliğini sağlar, tıpkı @eq:ols-pythagoras ifadesinin söylediği gibi. $H$'nin köşegeni $(\frac56, \frac13, \frac56)$ ve toplamı $2 = p$'dir.
:::

@fig:ols-geometry bu örneği $\mathbb{R}^3$ içinde çiziyor. $X$'in sütunları bir düzlem gerer. Uyum vektörü, $\mathbf{y}$'den düzleme inen dikmenin ayağıdır ve artık dikmenin kendisidir.

::: figure fig:ols-geometry {fig=p2-ols-geometry width=0.8}
@ex:ols-three-points için $\mathbb{R}^3$ içinde en küçük kareler. Düzlem, $X$'in $\mathbf{1}$ ve $\mathbf{x}$ tarafından gerilen sütun uzayıdır. $\hat{\mathbf{y}} = H\mathbf{y}$ uyum vektörü düzlemin içindedir ve $\mathbf{e}$ artığı ona diktir.
:::

::: pitfall pit:ols-inverse (Tersi hesaplamayın)
@eq:ols-estimator formülü ispatlar içindir. $X^{\mathsf T}X$ matrisini oluşturup tersini alan bir program, gerekenin yaklaşık iki katı kadar basamak kaybeder. @sec:ols-computing bunun nedenini açıklar ve daha iyi bir yöntem verir.
:::

::: check chk:ols-estimator
1. @ex:ols-spring içindeki yay için $X^{\mathsf T}X$ ve $X^{\mathsf T}\mathbf{y}$ değerlerini hesaplayın ve @eq:ols-estimator formülünün $(1.3, 0.9)$ verdiğini kontrol edin.
2. $(I - H)^2 = I - H$ eşitliği neden doğrudur?
3. Bir tasarım matrisinin 20 satırı ve 4 sütunu var. $\operatorname{tr} H$ ve $H$'nin köşegen elemanlarının ortalaması kaçtır?
:::
