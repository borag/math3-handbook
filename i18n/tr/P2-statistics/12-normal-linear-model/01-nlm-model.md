---
title: Normal doğrusal model
source: content/P2-statistics/12-normal-linear-model/01-nlm-model.md
source_hash: "61dd8cf0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10, normal hataları yalnızca sonda, $t$ istatistiklerinin dağılımlarını bulmak için kullandı. Bu bölüm normal dağılımı modele en başından koyar. Böylece modelin bir yoğunluğu olur, olabilirlik fonksiyonunu yazabiliriz ve bölümün her kestiricisinin ve testinin her örneklem büyüklüğü için kesin bir dağılımı vardır.

## Model

::: definition def:nlm-normal-linear-model (Normal doğrusal model)
$X$, rankı $p$ olan ve $p < n$ koşulunu sağlayan, bilinen bir $n \times p$ matris olsun. Şu modele **normal doğrusal model** (normal linear model) denir:
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad \boldsymbol{\varepsilon} \sim \mathcal{N}_n(\mathbf{0}, \sigma^2 I_n) , $$
burada $\boldsymbol{\beta} \in \mathbb{R}^p$ ve $\sigma^2 > 0$ bilinmeyen parametrelerdir. Denk olarak, $\mathbf{Y} \sim \mathcal{N}_n(X\boldsymbol{\beta}, \sigma^2 I_n)$.
:::

::: lean def:nlm-normal-linear-model
:::

Bu, @def:ols-linear-model içindeki [[linear-regression-model|doğrusal regresyon modelinin]] normal hatalı hâlidir. [[design-matrix|Tasarım matrisi]] $X$ sabittir. Regresörler bir anketteki gibi rastgeleyse gözlenen değerleri üzerinden koşullu olarak çalışırız ve bölümün bütün ifadeleri $X$ verildiğinde geçerlidir.

Model hatalar hakkında üç şey söyler: ortalamaları $\mathbf{0}$'dır, kovaryansları $\sigma^2 I_n$'dir ve dağılımları normaldir. @sec:nlm-gauss-markov içindeki Gauss-Markov teoremi için yalnızca ilk ikisi gerekir. Normal dağılım, @sec:nlm-cochran ve @sec:nlm-f-test içindeki kesin dağılımlar için gereklidir. @sec:nlm-robustness, üçüncü ya da ikinci koşul bozulduğunda geriye ne kaldığını sorar.

$\mathbf{Y}$'nin $\mathbf{y}$ noktasındaki yoğunluğu şudur:
$$ f(\mathbf{y}; \boldsymbol{\beta}, \sigma^2) = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\lVert \mathbf{y} - X\boldsymbol{\beta} \rVert^2}{2\sigma^2} \Big) , $$
çünkü koordinatlar $\sigma^2$ varyansıyla bağımsızdır. Üsteki ifade en küçük karelerin kareler toplamını içerir. Gauss'un 1809'da kullandığı, normal dağılım ile en küçük kareler arasındaki bağ budur [@gauss1809].

## En çok olabilirlik

$\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$ [[least-squares-estimator|en küçük kareler kestirimi]] olsun ve $\operatorname{RSS} = \lVert \mathbf{y} - X\hat{\boldsymbol{\beta}} \rVert^2$ olsun. Artık vektörü $\mathbf{y} - X\hat{\boldsymbol{\beta}}$, $X$'in sütunlarına ortogonaldir (@thm:normal-equations). Bu yüzden her $\mathbf{b} \in \mathbb{R}^p$ için Pisagor teoremi şunu verir:
$$ \lVert \mathbf{y} - X\mathbf{b} \rVert^2 = \operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T} X^{\mathsf T}X (\hat{\boldsymbol{\beta}} - \mathbf{b}) . $$ {#eq:nlm-split}
İkinci terim, $\hat{\boldsymbol{\beta}} - \mathbf{b}$ üzerinde, [[positive-definite|pozitif tanımlı]] $X^{\mathsf T}X$ matrisiyle yazılmış bir [[quadratic-form|kuadratik formdur]]. Yalnızca $\mathbf{b} = \hat{\boldsymbol{\beta}}$ noktasında sıfırdır. Bu özdeşlik @sec:nlm-ellipsoids içinde yeniden kullanılır ve orada seviye kümeleri elipsoitlere dönüşür.

::: proposition prop:nlm-mle (Normal doğrusal modelde en çok olabilirlik)
@def:nlm-normal-linear-model içindeki modelde $\operatorname{RSS} > 0$ olsun. [[maximum-likelihood-estimator|En çok olabilirlik kestiricileri]] şunlardır:
$$ \hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y} , \qquad \hat{\sigma}^2 = \frac{\operatorname{RSS}}{n} , $$
Log-olabilirliğin maksimumu $-\frac{n}{2}\big(\ln(2\pi\hat{\sigma}^2) + 1\big)$ değerindedir.
:::

::: proof
$s > 0$ için log-olabilirlik $\ell(\mathbf{b}, s) = -\frac{n}{2}\ln(2\pi s) - \frac{1}{2s}\lVert \mathbf{y} - X\mathbf{b} \rVert^2$ biçimindedir. Sabit her $s$ için @eq:nlm-split, $\ell$'nin en büyük değerini $\mathbf{b} = \hat{\boldsymbol{\beta}}$ noktasında aldığını gösterir ve bu nokta $s$'ye bağlı değildir. Bu yüzden @def:mle-profile içindeki gibi profili maksimize ederiz: $\ell(\hat{\boldsymbol{\beta}}, s) = -\frac{n}{2}\ln(2\pi s) - \frac{\operatorname{RSS}}{2s}$. Türevi $-\frac{n}{2s} + \frac{\operatorname{RSS}}{2s^2}$, $s < \frac{\operatorname{RSS}}{n}$ için pozitif, sonrasında negatiftir. Böylece maksimum $s = \frac{\operatorname{RSS}}{n}$ noktasındadır ve oradaki değer $-\frac{n}{2}\ln(2\pi\hat{\sigma}^2) - \frac{n}{2}$ olur.
:::

::: lean prop:nlm-mle
:::

$\boldsymbol{\beta}$'nın kestiricisi Bölüm 10'dakiyle aynıdır: normal hatalarda en küçük kareler, en çok olabilirliktir. $\sigma^2$'nin kestiricisi $s^2 = \frac{\operatorname{RSS}}{n - p}$ değil, $\hat{\sigma}^2 = \frac{\operatorname{RSS}}{n}$'dir. @prop:ols-rss-expectation gereğince $E\operatorname{RSS} = (n - p)\sigma^2$ olduğundan şu bulunur:
$$ E\hat{\sigma}^2 = \frac{n - p}{n}\sigma^2 . $$
Yanlılık $-\frac{p}{n}\sigma^2$'dir. Uyum, veriyi izlemek için $\mathbb{R}^n$'in $p$ yönünü kullanır ve artıklar öbür $n - p$ yönde yaşar, bu yüzden hatalardan daha küçüktürler.

::: example ex:nlm-spring-mle (Yay örneği, en çok olabilirlikle)
@ex:ols-spring içindeki yayda, $x = 1, \dots, 5$ yükleri ve $y = 2, 3, 5, 4, 6$ uzunlukları için en küçük kareler $\hat{\boldsymbol{\beta}} = (1.3, 0.9)$ ve $\operatorname{RSS} = 1.9$ verir. Böylece $\hat{\sigma}^2 = \frac{1.9}{5} = 0.38$ olurken $s^2 = \frac{1.9}{3} = 0.633$ olur. Log-olabilirliğin maksimumu $-2.5\,(\ln(2\pi \cdot 0.38) + 1) = -4.676$'dır. Beş nokta ve iki katsayı olduğunda, $\sigma^2$'nin en çok olabilirlik kestirimi yansız kestirimden $\%40$ daha küçüktür.
:::

## Yeterlilik

Yoğunluğun üssündeki ifadeyi @eq:nlm-split ile $\mathbf{b} = \boldsymbol{\beta}$ için açın:
$$ f(\mathbf{y}; \boldsymbol{\beta}, \sigma^2) = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})}{2\sigma^2} \Big) . $$
Veri yalnızca $\hat{\boldsymbol{\beta}}$ ve $\operatorname{RSS}$ üzerinden girer. Çarpanlara ayırma teoremi (@thm:pest-factorization) gereğince $(\hat{\boldsymbol{\beta}}, \operatorname{RSS})$ ikilisi $(\boldsymbol{\beta}, \sigma^2)$ için yeterlidir. Yoğunluk aynı zamanda $X^{\mathsf T}\mathbf{y}$ ve $\lVert \mathbf{y} \rVert^2$ istatistiklerinde tam ranklı bir üstel ailedir (@def:pest-exponential-family), bu yüzden ikili tamdır. @sec:nlm-gauss-markov bunu, en küçük kareleri yalnızca doğrusal olanlarla değil, bütün yansız kestiricilerle karşılaştırmak için kullanır.

@thm:ols-normal-inference bu iki istatistiğin dağılımlarını verdi: $\hat{\boldsymbol{\beta}} \sim \mathcal{N}_p(\boldsymbol{\beta}, \sigma^2(X^{\mathsf T}X)^{-1})$ ve $\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$, ve ikisi bağımsızdır. İspatta tek bir izdüşüm kullanıldı. $F$ testi birkaç izdüşüme aynı anda ihtiyaç duyar ve genel aracı @sec:nlm-cochran verir.

::: pitfall pit:nlm-mle-variance (p/n büyük olduğunda en çok olabilirlik varyansı fazla küçüktür)
$\frac{n - p}{n}$ yanlılık çarpanı, yalnızca $p$ değeri $n$'e göre küçükken 1'e yakındır. $n = 20$ gözlemli ve $p = 10$ katsayılı bir modelde $E\hat{\sigma}^2 = \frac{\sigma^2}{2}$ olur. O zaman $\hat{\sigma}^2$ ile kurulan her aralık fazla kısa çıkar. Aralıklar ve testler için $s^2$ kullanın. $p$, $n$ ile sabit bir oranda büyüdüğünde $\hat{\sigma}^2$'nin yanlılığı kaybolmaz.
:::

::: check chk:nlm-model
1. Bir normal doğrusal modelde $n = 12$, $p = 4$ ve $\operatorname{RSS} = 24$ olsun. $\hat{\sigma}^2$ ve $s^2$ değerlerini bulun.
2. $\boldsymbol{\beta}$'nın en çok olabilirlik kestirimi neden $\sigma^2$'ye bağlı değildir?
3. @eq:nlm-split içinde $2(\mathbf{y} - X\hat{\boldsymbol{\beta}})^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \mathbf{b})$ çapraz terimi neden sıfırdır?
:::
