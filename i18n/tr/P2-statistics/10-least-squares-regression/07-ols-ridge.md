---
title: Doğrusal bağlantı ve ridge regresyonu
source: content/P2-statistics/10-least-squares-regression/07-ols-ridge.md
source_hash: "dd7244f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki regresör birlikte hareket ettiğinde veri onların etkilerini birbirinden ayıramaz. Uyum yine iyidir ama katsayılar kararsız hâle gelir: verideki küçük bir değişiklik birini yukarı, ötekini aşağı iter. Bu kısım sorunu ölçer ve tek bir çare verir: hatası daha küçük, yanlı bir kestirici.

## Doğrusal bağlantılı sütunlar

Tasarım matrisinin sütunları doğrusal bağımlıya yakın olduğunda matriste **çoklu doğrusal bağlantı** (multicollinearity) vardır. @def:ols-linear-model içindeki rank koşulu yine sağlanır ama $X^{\mathsf T}X$ tekile yakındır. Bu matrisin tersi, $\sigma^2$ çarpanı farkıyla $\hat{\boldsymbol{\beta}}$'nın kovaryans matrisidir ve büyük elemanlara sahiptir. A1'in diliyle $X$'in en küçük tekil değeri küçüktür ve en büyük tekil değerin en küçüğe oranı, yani @def:condition-number ile verilen koşul sayısı, büyüktür.

@fig:ols-collinear etkiyi gösteriyor. Her iki panelde model $Y = 1 + x_1 + x_2 + \varepsilon$, $n = 20$ ve $\sigma = 1$'dir. Her nokta, simüle edilen bir veri kümesinin $(\hat\beta_1, \hat\beta_2)$ ikilisidir. İki sütunun korelasyonu $0.97$ olduğunda bulut, $\hat\beta_1 + \hat\beta_2 = 2$ doğrusu boyunca uzanan uzun ve ince bir elips olur. İki katsayının toplamı iyi belirlenir ama her biri tek başına belirlenemez. $\hat\beta_1$'in varyansı, korelasyonu $0.32$ olan sütunlardakinin yaklaşık on bir katıdır.

::: figure fig:ols-collinear {fig=p2-ols-collinear width=0.8}
İki tasarım için 200 simüle edilmiş veri kümesinden $(\hat\beta_1, \hat\beta_2)$ kestirimleri ve normal dağılımlarının $\%95$'lik elipsi. (a) Sütunların korelasyonu $0.32$'dir. (b) Sütunların korelasyonu $0.97$'dir ve elips $\hat\beta_1 + \hat\beta_2 = 2$ doğrusu boyunca uzanır.
:::

## Varyans şişmesi

Doğrusal bağlantı tek bir katsayıya neye mal olur? $X$'in $j$. sütununun, sabit terim de dahil diğer sütunlara regresyonunu yapın ve bu uyumun $R^2$ değerine $R_j^2$ deyin. $S_{jj} = \sum_i (x_{ij} - \bar x_j)^2$ olsun.

::: proposition prop:ols-vif (Varyans şişmesi)
@def:ols-linear-model modelinde, sabit terim sütunu varken sabit terim dışındaki her $j$ regresörü için
$$ \operatorname{Var}\hat\beta_j = \frac{\sigma^2}{S_{jj}(1 - R_j^2)} . $$
:::

::: proof
$X_{-j}$, $X$'ten $\mathbf{x}_j$ sütunu çıkarılmış matris, $H_{-j}$ onun şapka matrisi ve $\mathbf{u} = (I - H_{-j})\mathbf{x}_j$ olsun. Bu, $\mathbf{x}_j$'nin öteki sütunlara regresyonunun artığıdır. $X$'in rankı $p$ olduğundan $\mathbf{u} \ne \mathbf{0}$'dır. Ayrıca $\mathbf{u}$, $C(X)$ içinde yer alır ve $C(X_{-j})$'ye ortogonaldir. $X\hat{\boldsymbol{\beta}} = X_{-j}\boldsymbol{\gamma} + \hat\beta_j\mathbf{x}_j$ yazın. $\mathbf{e}$, $C(X)$'e ortogonal olduğundan $\mathbf{u}^{\mathsf T}\mathbf{Y} = \mathbf{u}^{\mathsf T}X\hat{\boldsymbol{\beta}} = \hat\beta_j\mathbf{u}^{\mathsf T}\mathbf{x}_j = \hat\beta_j\lVert\mathbf{u}\rVert^2$ olur. Böylece $\hat\beta_j = \frac{\mathbf{u}^{\mathsf T}\mathbf{Y}}{\lVert\mathbf{u}\rVert^2}$ ve $\operatorname{Var}\hat\beta_j = \frac{\sigma^2}{\lVert\mathbf{u}\rVert^2}$ bulunur. Son olarak $\lVert\mathbf{u}\rVert^2$, $\mathbf{x}_j$'nin $X_{-j}$'ye regresyonunun artık kareler toplamıdır ve @prop:ols-r2-decomposition gereğince $S_{jj}(1 - R_j^2)$'ye eşittir.
:::

::: lean prop:ols-vif
:::

$j$. sütun merkezlemeden sonra ötekilere ortogonal olsaydı $R_j^2$ sıfır olurdu ve varyans, bir doğruda olduğu gibi $\frac{\sigma^2}{S_{jj}}$ olurdu. Şu çarpana $j$ regresörünün **varyans şişirme faktörü** (variance inflation factor) denir:
$$ \operatorname{VIF}_j = \frac{1}{1 - R_j^2} $$
10 değeri, doğrusal bağlantının varyansı 10 ile, standart hatayı ise yaklaşık $3.2$ ile çarptığı anlamına gelir. @fig:ols-collinear içinde (b) panelinde $R_1^2 = 0.97^2$ olduğundan çarpan yaklaşık 20'dir.

Verinin aralığı içindeki öngörüde doğrusal bağlantı zarar vermez. Ayrı ayrı katsayılar için, $x_1$ ile $x_2$'nin birlikte hareket etmediği satırlar yardımcı olur. Bir başka seçenek de küçük bir yanlılığı kabul etmektir.

## Ridge regresyonu

::: definition def:ols-ridge (Ridge kestiricisi)
$\lambda > 0$ olsun. Şu kestiriciye **ridge regresyonu** (ridge regression) kestiricisi denir:
$$ \hat{\boldsymbol{\beta}}_\lambda = (X^{\mathsf T}X + \lambda I_p)^{-1}X^{\mathsf T}\mathbf{Y} . $$
Bu kestirici, $\lVert\mathbf{Y} - X\mathbf{b}\rVert^2 + \lambda\lVert\mathbf{b}\rVert^2$ ifadesinin tek minimum noktasıdır.
:::

::: lean def:ols-ridge
:::

$X^{\mathsf T}X + \lambda I$ matrisi pozitif tanımlıdır, bu yüzden $X$'in rankı daha küçük olsa bile tersinirdir. $\lambda\lVert\mathbf{b}\rVert^2$ cezası katsayıları 0'a doğru çeker. Ceza sütunların birimlerine bağlıdır. Bu yüzden uygulamada $\mathbf{Y}$'yi ve sütunları merkezleriz, her sütunu aynı uzunluğa ölçekleriz ve sabit terimi cezanın dışında bırakırız. Bunu 1970'te Arthur Hoerl ve Robert Kennard önerdi [@hoerl1970].

Tekil değer ayrışımı cezanın ne yaptığını gösterir. $X = UDV^{\mathsf T}$ olsun. Burada $U$, ortonormal $\mathbf{u}_j$ sütunlarına sahip $n \times p$ boyutlu bir matris, $V$ sütunları $\mathbf{v}_j$ olan ortogonal bir matris ve $D = \operatorname{diag}(d_1, \dots, d_p)$, $d_1 \ge \dots \ge d_p > 0$ biçimindedir (@thm:svd).

::: proposition prop:ols-ridge-svd (Tekil koordinatlarda ridge regresyonu)
Bu ayrışımla şu eşitlikler geçerlidir:
$$ \hat{\boldsymbol{\beta}} = \sum_{j=1}^p \frac{\mathbf{u}_j^{\mathsf T}\mathbf{Y}}{d_j}\,\mathbf{v}_j , \qquad \hat{\boldsymbol{\beta}}_\lambda = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} \cdot \frac{\mathbf{u}_j^{\mathsf T}\mathbf{Y}}{d_j}\,\mathbf{v}_j . $$
:::

::: proof
Burada $X^{\mathsf T}X = VD^2V^{\mathsf T}$ ve $X^{\mathsf T}X + \lambda I = V(D^2 + \lambda I)V^{\mathsf T}$ olur, dolayısıyla $(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}\mathbf{Y} = V(D^2 + \lambda I)^{-1}DU^{\mathsf T}\mathbf{Y}$ bulunur. Bunu sütun sütun okuyun. $\hat{\boldsymbol{\beta}}$ için $\lambda = 0$ koyun.
:::

::: lean prop:ols-ridge-svd
:::

Demek ki ridge regresyonu, $\hat{\boldsymbol{\beta}}$'nın $\mathbf{v}_j$ yönündeki bileşenini $\frac{d_j^2}{d_j^2 + \lambda}$ çarpanıyla çarpar. Bu çarpan büyük bir $d_j$ için 1'e, küçük bir $d_j$ için 0'a yakındır. Küçük tekil değerler, verinin az şey söylediği ve $\hat{\boldsymbol{\beta}}$'nın büyük varyansa sahip olduğu yönlerdir. Bu yüzden ridge regresyonu en çok gürültülü yönleri küçültür.

## Yanlılığa karşı varyans

Küçültmek, getirdiği yanlılığa değer mi? $\boldsymbol{\beta}$'nın bir $\mathbf{T}$ kestiricisini, elemanlarının hata kareler ortalamalarının toplamı olan toplam hata kareler ortalaması $E\lVert\mathbf{T} - \boldsymbol{\beta}\rVert^2$ ile ölçün (@def:pest-mse). $\hat{\boldsymbol{\beta}}$ için bu değer $\sigma^2\operatorname{tr}(X^{\mathsf T}X)^{-1} = \sigma^2\sum_j d_j^{-2}$'dir ve bir $d_j$ küçükse büyüktür.

::: theorem thm:ols-ridge-mse (Ridge regresyonu en küçük kareleri geçebilir)
@def:ols-linear-model modelinde $\boldsymbol{\theta} = V^{\mathsf T}\boldsymbol{\beta}$ olsun. Ridge kestiricisinin toplam hata kareler ortalaması şudur:
$$ M(\lambda) = E\lVert\hat{\boldsymbol{\beta}}_\lambda - \boldsymbol{\beta}\rVert^2 = \sum_{j=1}^p \frac{\sigma^2 d_j^2 + \lambda^2\theta_j^2}{(d_j^2 + \lambda)^2} , \qquad \lambda \ge 0 . $$
Öyle bir $\lambda_0 > 0$ vardır ki her $0 < \lambda < \lambda_0$ için $M(\lambda) < M(0) = E\lVert\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}\rVert^2$ olur.
:::

::: proof
$V$ ortogonal bir matristir, bu yüzden $\lVert\hat{\boldsymbol{\beta}}_\lambda - \boldsymbol{\beta}\rVert^2 = \sum_j (\mathbf{v}_j^{\mathsf T}\hat{\boldsymbol{\beta}}_\lambda - \theta_j)^2$ olur. @prop:ols-ridge-svd gereğince $\mathbf{v}_j^{\mathsf T}\hat{\boldsymbol{\beta}}_\lambda = \frac{d_j}{d_j^2 + \lambda}\mathbf{u}_j^{\mathsf T}\mathbf{Y}$'dir. $\mathbf{u}_j^{\mathsf T}X\boldsymbol{\beta} = d_j\theta_j$ olduğundan $\mathbf{u}_j^{\mathsf T}\mathbf{Y}$ sayısının ortalaması $d_j\theta_j$, varyansı $\sigma^2$'dir. Böylece $j$. bileşenin varyansı $\frac{\sigma^2 d_j^2}{(d_j^2 + \lambda)^2}$, yanlılığı $\frac{d_j^2\theta_j}{d_j^2 + \lambda} - \theta_j = -\frac{\lambda\theta_j}{d_j^2 + \lambda}$ olur. Varyansı ve yanlılığın karesini toplayın (@thm:pest-bias-variance) ve $j$ üzerinden toplayın. $M$ fonksiyonu $[0, \infty)$ üzerinde türevlenebilirdir. Varyans teriminin $\lambda = 0$'daki türevi $-\frac{2\sigma^2}{d_j^4}$'tür. Yanlılık teriminin türevi ise $\lambda^2$ çarpanı yüzünden 0'dır. Dolayısıyla $M'(0) = -2\sigma^2\sum_j d_j^{-4} < 0$ olur ve $M$, bir $(0, \lambda_0)$ aralığında $M(0)$'dan küçüktür.
:::

::: lean thm:ols-ridge-mse
:::

Teorem, her $\boldsymbol{\beta}$ ve $\sigma^2$ için en küçük kareleri geçen bir ridge kestiricisinin bulunduğunu söyler ama en iyi $\lambda$ bunlara bağlıdır. @fig:ols-ridge-path, ikisinin korelasyonu $0.97$ olan üç regresörlü bir durumu gösteriyor. En küçük kareler $1.11$ toplam hata kareler ortalamasına sahiptir. $\lambda = 5$ civarındaki en iyi ridge kestiricisinin değeri ise $0.10$'dur. Uygulamada $\lambda$'yı veriden, örneğin çapraz doğrulama ile seçeriz (@sec:ols-model-choice). Ridge regresyonu, Bölüm 12'deki Gauss-Markov teoremiyle çelişmez, çünkü o teorem yalnızca yansız kestiricileri karşılaştırır.

::: figure fig:ols-ridge-path {fig=p2-ols-ridge-path width=0.8}
Ölçeklenmiş üç regresörlü, ikisi güçlü biçimde korelasyonlu, $\boldsymbol{\beta} = (1, 1, 1)$ ve $\sigma = 1$ olan simüle edilmiş bir tasarım için ridge regresyonu. (a) Bir veri kümesinin ridge kestirimleri, $\log_{10}\lambda$'ya karşı. Solda bunlar en küçük kareler kestirimleridir. $\lambda$ büyüdükçe üçü de 0'a küçülür. (b) İki parçasıyla birlikte kesin toplam hata kareler ortalaması.
:::

::: pitfall pit:ols-ridge-scale (Ridge regresyonu birimlere bağlıdır)
En küçük kareler, santimetrede ve metrede aynı uyum değerlerini verir. Ridge regresyonu vermez: metreyle ölçülen bir sütunun katsayısı santimetreyle ölçülenin katsayısının 100 katıdır ve ceza onu farklı ele alır. Uyumdan önce sütunları merkezleyin ve ölçekleyin, sonra katsayıları özgün birimlerde bildirin.
:::

::: check chk:ols-ridge
1. Bir regresör için $R_j^2 = 0.9$'dur. Varyans şişirme faktörü kaçtır?
2. $\lambda \to \infty$ olduğunda $\hat{\boldsymbol{\beta}}_\lambda$ nedir? $\lambda \to 0$ olduğunda nedir?
3. Tekil koordinatlarda bir yönde $d_j = 0.1$ ve $\lambda = 1$'dir. Ridge regresyonu $\hat{\boldsymbol{\beta}}$'nın o bileşenini hangi çarpanla çarpar?
:::
