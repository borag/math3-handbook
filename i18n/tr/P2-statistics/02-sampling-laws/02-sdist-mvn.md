---
title: Çok değişkenli normal dağılım
source: content/P2-statistics/02-sampling-laws/02-sdist-mvn.md
source_hash: "1ab0d1be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_1, \ldots, X_n$ örneklemi, $\mathbb{R}^n$ içinde bir $\mathbf{X}$ rastgele vektörüdür. $\overline{X}$ ve $S^2$'yi birlikte incelemek için $\mathbf{X}$'in ortak dağılımına ve onun doğrusal görüntülerinin dağılımına ihtiyacımız var. Normal örneklemlerde bunların hepsini çok değişkenli normal dağılımlar içerir. P1 iki değişkenli durumla tanışmıştı (@def:bivariate-normal). Bu kısım, P1'in $\mathcal{N}(\mu, \sigma^2)$'yi $\mu + \sigma Z$ olarak kurması gibi, genel durumu bağımsız standart normal değişkenlerden kurar.

## Ortalama vektörleri ve kovaryans matrisleri

Vektörler sütundur ve kalın harfle yazılır; $\mathbf{a}^{\mathsf T}$, $\mathbf{a}$'nın devriğidir. $\mathbf{X} = (X_1, \ldots, X_p)^{\mathsf T}$, bileşenlerinin varyansları sonlu olan bir rastgele vektör olsun. Ortalaması, bileşenleri $\mathbb{E}[X_i]$ olan $\mathbb{E}[\mathbf{X}]$ vektörüdür. Şu $p \times p$ matrise $\mathbf{X}$'in **kovaryans matrisi** (covariance matrix) denir:
$$ \operatorname{Cov}(\mathbf{X}) = \mathbb{E}\big[(\mathbf{X} - \mathbb{E}\mathbf{X})(\mathbf{X} - \mathbb{E}\mathbf{X})^{\mathsf T}\big] , $$
bu matrisin $(i, j)$ elemanı $\operatorname{Cov}(X_i, X_j)$'dir (@def:covariance). Köşegende varyanslar bulunur. $\operatorname{Cov}(X_i, X_j) = \operatorname{Cov}(X_j, X_i)$ olduğu için matris simetriktir.

$B$, $q \times p$ boyutlu bir matris ve $\mathbf{c}$, $\mathbb{R}^q$ içinde bir vektör olsun. Beklenen değer doğrusaldır, bu yüzden $\mathbb{E}[B\mathbf{X} + \mathbf{c}] = B \, \mathbb{E}[\mathbf{X}] + \mathbf{c}$ olur. $B\mathbf{X} + \mathbf{c}$ vektöründen ortalamasını çıkarırsak $B(\mathbf{X} - \mathbb{E}\mathbf{X})$ kalır, dolayısıyla
$$ \operatorname{Cov}(B\mathbf{X} + \mathbf{c}) = \mathbb{E}\big[B(\mathbf{X} - \mathbb{E}\mathbf{X})(\mathbf{X} - \mathbb{E}\mathbf{X})^{\mathsf T} B^{\mathsf T}\big] = B \operatorname{Cov}(\mathbf{X}) \, B^{\mathsf T} . $$ {#eq:sdist-cov-rule}
Tek satırlık $B = \mathbf{a}^{\mathsf T}$ için kural $\operatorname{Var}(\mathbf{a}^{\mathsf T}\mathbf{X}) = \mathbf{a}^{\mathsf T} \operatorname{Cov}(\mathbf{X}) \, \mathbf{a}$ verir. Varyans hiçbir zaman negatif olmadığından bir kovaryans matrisi pozitif yarı tanımlıdır (@def:positive-semidefinite). A1'deki örneklem kovaryans matrisi de böyledir (@thm:covariance-psd). Matris, bir $\mathbf{a}^{\mathsf T}\mathbf{X}$ bileşiminin varyansı 0 olduğunda, yani $\mathbf{X}$ olasılık 1 ile bir hiperdüzlem içinde kaldığında tekildir.

## Tanım

$\mathbb{R}^k$ içinde standart normal vektör, bağımsız standart normal değişkenlerden oluşan bir $\mathbf{Z} = (Z_1, \ldots, Z_k)^{\mathsf T}$ vektörüdür. Ortalaması $\mathbf{0}$, kovaryans matrisi birim matris $I_k$'dir.

::: definition def:sdist-mvn (Çok değişkenli normal dağılım)
$\mathbf{X}$, $\mathbb{R}^p$ içinde bir rastgele vektör olsun. $\mathbb{R}^p$ içinde bir $\boldsymbol{\mu}$ vektörü, $p \times k$ boyutlu bir $A$ matrisi ve $\mathbb{R}^k$ içinde bir standart normal $\mathbf{Z}$ vektörü için $\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$ ise, $\mathbf{X}$'in dağılımına **çok değişkenli normal dağılım** (multivariate normal distribution) denir. $\Sigma = AA^{\mathsf T}$ olmak üzere $\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$ yazarız.
:::

::: lean def:sdist-mvn
:::

@eq:sdist-cov-rule gereğince $\boldsymbol{\mu}$, $\mathbf{X}$'in ortalamasıdır ve $\Sigma = A I_k A^{\mathsf T}$ kovaryans matrisidir. Birçok $A$ matrisi aynı $\Sigma$'yı verir. Dağılımın yalnızca $\boldsymbol{\mu}$ ve $\Sigma$'ya bağlı olduğunu moment üreten fonksiyon gösterir. Bir rastgele vektör için bu fonksiyon, $\mathbb{R}^p$ içindeki $\mathbf{t}$ için $M_{\mathbf{X}}(\mathbf{t}) = \mathbb{E}[e^{\mathbf{t}^{\mathsf T}\mathbf{X}}]$'dir. $\mathbf{s} = A^{\mathsf T}\mathbf{t}$ alın, böylece $\mathbf{t}^{\mathsf T} A \mathbf{Z} = \mathbf{s}^{\mathsf T}\mathbf{Z} = \sum_j s_j Z_j$ olur. $Z_j$'ler bağımsızdır ve $\mathbb{E}[e^{sZ_j}] = e^{s^2/2}$'dir (@prop:mgf-normal). Buradan
$$ M_{\mathbf{X}}(\mathbf{t}) = e^{\mathbf{t}^{\mathsf T}\boldsymbol{\mu}} \prod_{j=1}^k e^{s_j^2 / 2} = \exp\Big(\mathbf{t}^{\mathsf T}\boldsymbol{\mu} + \frac12 \mathbf{t}^{\mathsf T}\Sigma\mathbf{t}\Big) , $$ {#eq:sdist-mvn-mgf}
çünkü $\sum_j s_j^2 = \mathbf{s}^{\mathsf T}\mathbf{s} = \mathbf{t}^{\mathsf T}AA^{\mathsf T}\mathbf{t}$. Moment üreten fonksiyon yalnızca $\boldsymbol{\mu}$ ve $\Sigma$'ya bağlıdır. Teklik teoremi (@thm:mgf-uniqueness) rastgele vektörler için de geçerlidir: moment üreten fonksiyonları $\mathbf{0}$ yakınında sonlu ve eşit olan iki vektörün dağılımı aynıdır. Bunu ispatsız kullanıyoruz. İspat, $\mathbb{R}^p$ üzerindeki karakteristik fonksiyonlardan geçer [@billingsley1995]. Böylece $\mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$ dağılımı iyi tanımlıdır.

Her pozitif yarı tanımlı $\Sigma$ matrisi, bir normal vektörün kovaryans matrisidir. Spektral teorem (@thm:spectral-real), $Q$ ortogonal ve $\Lambda$, elemanları $\lambda_i \ge 0$ olan köşegen bir matris olmak üzere $\Sigma = Q\Lambda Q^{\mathsf T}$ yazar. $\Lambda^{1/2}$'nin köşegeninde $\sqrt{\lambda_i}$ elemanları bulunan $A = Q\Lambda^{1/2}$ matrisi için $AA^{\mathsf T} = \Sigma$ olur.

## Afin dönüşümler

::: theorem thm:sdist-mvn-affine (Normal vektörlerin afin görüntüleri)
$\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$ olsun, $B$ bir $q \times p$ matrisi ve $\mathbf{c}$, $\mathbb{R}^q$ içinde bir vektör olsun. O zaman
$$ B\mathbf{X} + \mathbf{c} \sim \mathcal{N}_q(B\boldsymbol{\mu} + \mathbf{c}, \, B\Sigma B^{\mathsf T}) . $$
Özel olarak her $X_i$ bileşeni $\mathcal{N}(\mu_i, \Sigma_{ii})$'dir ve her $\mathbf{a}^{\mathsf T}\mathbf{X}$ bileşimi $\mathcal{N}(\mathbf{a}^{\mathsf T}\boldsymbol{\mu}, \mathbf{a}^{\mathsf T}\Sigma\mathbf{a})$'dır.
:::

::: proof
$AA^{\mathsf T} = \Sigma$ olmak üzere $\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$ yazın. O zaman $B\mathbf{X} + \mathbf{c} = (B\boldsymbol{\mu} + \mathbf{c}) + (BA)\mathbf{Z}$ olur. Bu, $BA$ matrisiyle @def:sdist-mvn içindeki biçimdedir. Kovaryans matrisi $BA(BA)^{\mathsf T} = BAA^{\mathsf T}B^{\mathsf T} = B\Sigma B^{\mathsf T}$'dir. Özel durumlar için $B$ yerine $\mathbf{e}_i^{\mathsf T}$ satırını ya da $\mathbf{a}^{\mathsf T}$ satırını alın ve $\mathbf{c} = \mathbf{0}$ yazın.
:::

::: lean thm:sdist-mvn-affine
:::

Teorem, ailenin afin dönüşümler altında kapalı olduğunu ve parametrelerin @eq:sdist-cov-rule eşitliğindeki kurallarla değiştiğini söyler. $p = 1$ için bu, $a X + b$'nin normal olduğu kuralıdır (@thm:normal-affine).

::: example ex:sdist-two-tests (Hangi test daha yüksek?)
Bir öğrencinin iki testteki puanları $(X_1, X_2) \sim \mathcal{N}_2(\boldsymbol{\mu}, \Sigma)$'dır. Burada $\boldsymbol{\mu} = (60, 65)^{\mathsf T}$, standart sapmalar 10 ve 12, korelasyon 0.6'dır. Yani $\Sigma$'nın satırları $(100, 72)$ ve $(72, 144)$'tür. Rastgele seçilen bir öğrencinin, örneğin Minh'in, ikinci testten daha yüksek puan alma olasılığı nedir? Fark, $\mathbf{a} = (-1, 1)^{\mathsf T}$ için $X_2 - X_1 = \mathbf{a}^{\mathsf T}\mathbf{X}$'tir. @thm:sdist-mvn-affine gereğince bu fark normaldir; ortalaması $65 - 60 = 5$, varyansı da şudur:
$$ \mathbf{a}^{\mathsf T}\Sigma\mathbf{a} = 100 - 2 \cdot 72 + 144 = 100 . $$
Dolayısıyla $\mathbb{P}(X_2 > X_1) = \mathbb{P}(\mathcal{N}(5, 100) > 0) = \Phi(0.5) \approx 0.691$.
:::

## Yoğunluk

$\Sigma$ tekilse $\mathbf{X}$, $\mathbb{R}^p$'nin has bir afin alt uzayında yaşar ve yoğunluğu yoktur. $\Sigma$ pozitif tanımlıysa yoğunluk vardır.

::: proposition prop:sdist-mvn-density (Bir normal vektörün yoğunluğu) {lean="none: Mathlib has no density of the multivariate Gaussian law; the change of variables by a square root of the covariance matrix is long"}
$\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$ olsun ve $\Sigma$ pozitif tanımlı olsun. O zaman $\mathbf{X}$'in yoğunluğu şudur:
$$ f(\mathbf{x}) = \frac{1}{(2\pi)^{p/2} \sqrt{\det \Sigma}} \exp\Big(-\frac12 (\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu})\Big) , \qquad \mathbf{x} \in \mathbb{R}^p . $$ {#eq:sdist-mvn-density}
:::

::: proof
Dağılım yalnızca $\boldsymbol{\mu}$ ve $\Sigma$'ya bağlı olduğundan, kare ve tersinir bir $A$ ile, örneğin Cholesky çarpanıyla, $\mathbf{X} = \boldsymbol{\mu} + A\mathbf{Z}$ alabiliriz. Böylece $k = p$ olur. $\mathbf{Z}$'nin yoğunluğu $(2\pi)^{-p/2} e^{-\mathbf{z}^{\mathsf T}\mathbf{z}/2}$'dir. $\mathbf{z} \mapsto \boldsymbol{\mu} + A\mathbf{z}$ dönüşümü $\mathbb{R}^p$'nin birebir örten bir dönüşümüdür. Tersi $\mathbf{x} \mapsto A^{-1}(\mathbf{x} - \boldsymbol{\mu})$'dür ve Jacobi matrisi $A^{-1}$'dir. Değişken değiştirme (@thm:change-of-variables) ile, $p$ değişken için @thm:jd-change-of-variables biçiminde, $\mathbf{X}$'in yoğunluğu şudur:
$$ f(\mathbf{x}) = (2\pi)^{-p/2} \exp\Big(-\frac12 \lVert A^{-1}(\mathbf{x} - \boldsymbol{\mu}) \rVert^2\Big) \, |\det A^{-1}| . $$
Şimdi $\lVert A^{-1}\mathbf{y} \rVert^2 = \mathbf{y}^{\mathsf T}(A^{-1})^{\mathsf T}A^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}(AA^{\mathsf T})^{-1}\mathbf{y} = \mathbf{y}^{\mathsf T}\Sigma^{-1}\mathbf{y}$ ve $\det \Sigma = (\det A)^2$'dir, bu yüzden $|\det A^{-1}| = (\det \Sigma)^{-1/2}$ olur.
:::

$p = 2$ için @eq:sdist-mvn-density, P1'deki iki değişkenli normal yoğunluktur (@def:bivariate-normal). Yoğunluk, $(\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu})$ kuadratik formunun sabit olduğu kümelerde sabittir. $\Sigma = Q\Lambda Q^{\mathsf T}$ ile bu kümeler, merkezi $\boldsymbol{\mu}$ olan ve eksenleri $\Sigma$'nın özvektörleri boyunca uzanan elipsoitlerdir. Yarı uzunlukları $\sqrt{\lambda_i}$ ile orantılıdır. @fig:sdist-mvn-contours içindeki resim bunları düzlemde çizer.

::: figure fig:sdist-mvn-contours {fig=p2-sdist-mvn-contours width=1}
Düzlemde üç normal yoğunluğun eş düzey eğrileri. Her biri $(\mathbf{x} - \boldsymbol{\mu})^{\mathsf T}\Sigma^{-1}(\mathbf{x} - \boldsymbol{\mu}) = 1, 4, 9$ düzeylerinde çizilmiştir. Doğru parçaları elipslerin eksenleridir: $\Sigma$'nın $\sqrt{\lambda_i}$ ile ölçeklenmiş özvektörleri. Solda: $\Sigma = I$, çemberler. Ortada: köşegen elemanları 2 ve 0.5 olan köşegen $\Sigma$. Sağda: varyansları 1 ve korelasyonu 0.8 olan $\Sigma$. Özdeğerleri 1.8 ve 0.2'dir, eksenler köşegenler boyuncadır.
:::

## Korelasyonsuz bileşenler bağımsızdır

Herhangi rastgele değişkenler için bağımsızlık sıfır kovaryansı gerektirir, karşıtı doğru değildir. Bir normal vektörün bileşenleri için karşıtı da doğrudur.

::: theorem thm:sdist-mvn-independence (Bir normal vektörün korelasyonsuz blokları bağımsızdır)
$\mathbf{X} \sim \mathcal{N}_p(\boldsymbol{\mu}, \Sigma)$ olsun ve $\mathbf{X}$'i $\mathbb{R}^{p_1}$ içinde $\mathbf{X}_1$ ve $\mathbb{R}^{p_2}$ içinde $\mathbf{X}_2$ olmak üzere iki bloğa ayırın. $\Sigma$ da aynı biçimde $\Sigma_{11}$, $\Sigma_{12}$, $\Sigma_{21}$ ve $\Sigma_{22}$ bloklarına ayrılsın. O zaman $\mathbf{X}_1$ ve $\mathbf{X}_2$, ancak ve ancak $\Sigma_{12} = 0$ ise, yani $\mathbf{X}_1$'in her bileşeni $\mathbf{X}_2$'nin her bileşeniyle korelasyonsuz ise bağımsızdır. İkiden fazla blok için de aynısı geçerlidir.
:::

::: proof
Bloklar bağımsızsa, bir bloğun bir bileşeninin öbür bloğun bir bileşeniyle kovaryansı 0'dır (@thm:expectation-product-independent). Tersine, $\Sigma_{12} = 0$ olsun. O zaman $\Sigma_{21} = \Sigma_{12}^{\mathsf T} = 0$ olur. $\mathbf{t}$'yi $\mathbf{t}_1$ ve $\mathbf{t}_2$ olarak ayırın. @eq:sdist-mvn-mgf içindeki kuadratik formda çapraz terim yoktur: $\mathbf{t}^{\mathsf T}\Sigma\mathbf{t} = \mathbf{t}_1^{\mathsf T}\Sigma_{11}\mathbf{t}_1 + \mathbf{t}_2^{\mathsf T}\Sigma_{22}\mathbf{t}_2$. Dolayısıyla
$$ M_{\mathbf{X}}(\mathbf{t}) = \exp\Big(\mathbf{t}_1^{\mathsf T}\boldsymbol{\mu}_1 + \frac12 \mathbf{t}_1^{\mathsf T}\Sigma_{11}\mathbf{t}_1\Big) \exp\Big(\mathbf{t}_2^{\mathsf T}\boldsymbol{\mu}_2 + \frac12 \mathbf{t}_2^{\mathsf T}\Sigma_{22}\mathbf{t}_2\Big) . $$
@thm:sdist-mvn-affine gereğince $\mathbf{X}_1 \sim \mathcal{N}_{p_1}(\boldsymbol{\mu}_1, \Sigma_{11})$ ve $\mathbf{X}_2 \sim \mathcal{N}_{p_2}(\boldsymbol{\mu}_2, \Sigma_{22})$'dir. $\mathbf{Y}_1$ ve $\mathbf{Y}_2$, bu iki dağılıma sahip bağımsız vektörler olsun. $(\mathbf{Y}_1, \mathbf{Y}_2)$ çiftinin moment üreten fonksiyonu, ikisinin moment üreten fonksiyonlarının çarpımıdır ve bu yukarıdaki sağ taraftır. Teklik gereğince $\mathbf{X}$'in iki bloğu bağımsızdır.
:::

::: lean thm:sdist-mvn-independence
:::

Teorem, ortak dağılımın normal olmasını ister: kovaryansı 0 olan iki normal değişken bağımsız olmak zorunda değildir.

::: check chk:sdist-mvn
1. $\mathbf{X} \sim \mathcal{N}_3(\mathbf{0}, I_3)$ olsun. $X_1 + X_2 + X_3$'ün dağılımını ve $(X_1 + X_2, X_1 - X_2)$ çiftinin dağılımını verin. Çiftin iki bileşeni bağımsız mıdır?
2. Satırları $(1, 2)$ ve $(2, 1)$ olan matris bir rastgele vektörün kovaryans matrisi olabilir mi?
3. $\mathbf{X} \sim \mathcal{N}_2(\mathbf{0}, \Sigma)$ olsun. Varyanslar 4 ve 9, kovaryans 3'tür. $X_2 - bX_1$'in $X_1$'den bağımsız olduğu $b$ sayısını bulun.
:::
