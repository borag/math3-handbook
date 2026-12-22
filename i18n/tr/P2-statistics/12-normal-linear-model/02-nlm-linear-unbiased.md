---
title: Doğrusal yansız kestiriciler
source: content/P2-statistics/12-normal-linear-model/02-nlm-linear-unbiased.md
source_hash: "0c88339c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En küçük kareler, $\boldsymbol{\beta}$'yı kestirmenin yollarından yalnızca biridir. Başka birçok yol vardır: iki uç noktadan geçen bir doğru, iki grup ortalamasından geçen bir doğru, eğimlerin bir ortancası. En küçük karelerin en iyi olduğunu söyleyebilmek için önce rakip sınıfını ve kalite ölçüsünü belirlemeliyiz. Bu kısmın sınıfı doğrusal yansız kestiricilerdir, ölçüsü ise varyanstır.

## Sınıf

Bu kısımda ve bir sonrakinde, @def:nlm-normal-linear-model tanımının yalnızca ilk iki koşulu kullanılır: $E\boldsymbol{\varepsilon} = \mathbf{0}$ ve $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$. Hataların normal olması gerekmez. Tek bir doğrusal fonksiyonu kestiriyoruz: $\theta = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$. Bu fonksiyon bir katsayı, iki katsayının farkı ya da yeni bir satırdaki ortalama yanıt $\mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$ olabilir.

::: definition def:nlm-linear-unbiased (Doğrusal yansız kestirici)
$\theta = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ için bir kestirici, sabit bir $\mathbf{c} \in \mathbb{R}^n$ vektörüyle $\mathbf{c}^{\mathsf T}\mathbf{Y}$ biçiminde yazılabiliyorsa doğrusaldır. Buna ek olarak her $\boldsymbol{\beta} \in \mathbb{R}^p$ için $E\,\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ ise bu kestiriciye **doğrusal yansız kestirici** (linear unbiased estimator) denir.
:::

::: lean def:nlm-linear-unbiased
:::

Ortalama $E\,\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{c}^{\mathsf T}X\boldsymbol{\beta}$'dır. Bu ortalama, her $\boldsymbol{\beta}$ için $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$'ya ancak ve ancak iki doğrusal fonksiyon çakışırsa eşittir, yani şu eşitlik sağlanırsa:
$$ X^{\mathsf T}\mathbf{c} = \mathbf{a} . $$ {#eq:nlm-unbiased}
Varyans $\operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \mathbf{c}^{\mathsf T}(\sigma^2 I_n)\mathbf{c} = \sigma^2\lVert \mathbf{c} \rVert^2$'dir. Demek ki doğrusal yansız kestiricileri karşılaştırmak bir geometri problemidir: @eq:nlm-unbiased koşulunu sağlayan $\mathbf{c}$ vektörleri arasında en kısa olanı bulun.

::: definition def:nlm-blue (En iyi doğrusal yansız kestirici)
$\mathbf{c}_*^{\mathsf T}\mathbf{Y}$, $\theta$'nın bir doğrusal yansız kestiricisi olsun. $\theta$'nın her $\mathbf{c}^{\mathsf T}\mathbf{Y}$ doğrusal yansız kestiricisi için ve $\boldsymbol{\beta}$ ile $\sigma^2$'nin her değerinde $\operatorname{Var}\mathbf{c}_*^{\mathsf T}\mathbf{Y} \le \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y}$ ise bu kestiriciye **en iyi doğrusal yansız kestirici** (best linear unbiased estimator) denir.
:::

::: lean def:nlm-blue
:::

Kısa adı BLUE'dur. Sınıftaki bütün kestiriciler yansız olduğu için en küçük varyans, sınıftaki en küçük [[mean-squared-error|hata kareler ortalaması]] da olur.

::: example ex:nlm-weighted-means (Beş okumanın ağırlıklı ortalamaları)
$X = \mathbf{1}$ alın; böylece $Y_i$'lerin ortak ortalaması $\mu$ olur ve $\theta = \mu$'dür. @eq:nlm-unbiased koşulu $\sum_i c_i = 1$ der: ağırlıkları toplamı 1 olan her ağırlıklı ortalama yansızdır. $\mathbf{c} = \frac{1}{n}\mathbf{1} + \mathbf{d}$ yazın; burada $\sum_i d_i = 0$'dır. $\mathbf{1}$ ve $\mathbf{d}$ vektörleri ortogonal olduğundan şu eşitlik geçerlidir:
$$ \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\Big(\frac{1}{n} + \lVert \mathbf{d} \rVert^2\Big) . $$
$n = 5$ için beş okumanın ortalamasının varyansı $0.2\sigma^2$, üç okumanın ortalamasının varyansı $\frac{1}{3}\sigma^2$, iki okumanın ortalamasının varyansı $0.5\sigma^2$, tek bir okumanın varyansı ise $\sigma^2$'dir. Eşit ağırlıklar en iyisidir ve her başka seçim $\sigma^2\lVert\mathbf{d}\rVert^2$ kadar fazladan bir bedel öder.
:::

Aynı resim her doğrusal modelde geçerlidir ve @sec:nlm-gauss-markov bunu ispatlar. En iyi $\mathbf{c}$ vektörü $X$'in sütun uzayında yatar. Yansız olan her başka $\mathbf{c}$ ise yalnızca varyansı artıran ortogonal bir parça ekler.

::: example ex:nlm-slopes (Yayın eğimi için üç kestirici)
Yay örneğinde $i = 1, \dots, 5$ için $x_i = i$ olsun. $\beta_1$ eğimi için üç doğrusal yansız kestirici şunlardır. Uç noktalardan geçen doğru $\frac{Y_5 - Y_1}{4}$ verir; burada $\mathbf{c} = \frac{1}{4}(-1, 0, 0, 0, 1)$ ve varyans $\frac{2}{16}\sigma^2 = 0.125\sigma^2$'dir. İlk iki noktanın ortalaması ile son iki noktanın ortalamasından geçen doğru $\frac{(Y_4 + Y_5) - (Y_1 + Y_2)}{6}$ verir; varyansı $\frac{4}{36}\sigma^2 = 0.111\sigma^2$'dir. En küçük kareler $\frac{\sigma^2}{S_{xx}} = 0.1\sigma^2$ verir. Her $\mathbf{c}$ için $\sum_i c_i = 0$ ve $\sum_i c_i x_i = 1$ sağlanır; bu, $\mathbf{a} = (0, 1)$ için @eq:nlm-unbiased koşuludur.
:::

## Kestirilebilir fonksiyonlar

$X$'in rankı $p$ olduğunda her $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ doğrusal fonksiyonunun bir doğrusal yansız kestiricisi vardır; örneğin $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$. Bazı tasarımlar, verinin ayırt edebileceğinden daha fazla katsayıyla yazılır. Yalnızca bu alt kısım için $X$'in rankı $r < p$ olsun.

::: definition def:nlm-estimable (Kestirilebilir fonksiyon)
Bir $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ doğrusal fonksiyonunun en az bir doğrusal yansız kestiricisi varsa bu fonksiyona **kestirilebilir fonksiyon** (estimable function) denir.
:::

::: lean def:nlm-estimable
:::

::: proposition prop:nlm-estimable (Hangi fonksiyonlar kestirilebilir)
$X$, herhangi bir ranka sahip $n \times p$ boyutlu bir matris olsun.

1. $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ fonksiyonu ancak ve ancak $\mathbf{a}$, $X$'in [[row-space|satır uzayında]] ise kestirilebilirdir.
2. $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ kestirilebilirse, $\mathbf{a}^{\mathsf T}\mathbf{b}$ değeri, $X^{\mathsf T}X\mathbf{b} = X^{\mathsf T}\mathbf{y}$ [[normal-equations|normal denklemlerinin]] her $\mathbf{b}$ çözümü için aynıdır.
:::

::: proof
1. @eq:nlm-unbiased gereğince yansız bir $\mathbf{c}$ ancak ve ancak bir $\mathbf{c}$ için $\mathbf{a} = X^{\mathsf T}\mathbf{c}$ ise vardır, yani $\mathbf{a}$, $X$'in satırlarının bir bileşimi ise.
2. $\mathbf{a} = X^{\mathsf T}\mathbf{c}$ yazın. O zaman $\mathbf{a}^{\mathsf T}\mathbf{b} = \mathbf{c}^{\mathsf T}X\mathbf{b}$ olur. Normal denklemlerin her $\mathbf{b}$ çözümü aynı $X\mathbf{b}$ vektörünü verir; bu vektör $\mathbf{y}$'nin sütun uzayına ortogonal izdüşümüdür (@prop:lsq-projection). Bu yüzden $\mathbf{a}^{\mathsf T}\mathbf{b}$, $\mathbf{b}$'nin seçimine bağlı değildir.
:::

::: lean prop:nlm-estimable
:::

::: example ex:nlm-two-groups (Katsayısı fazla iki grup)
İki gözlem grubu $i = 1, 2$ için $Y_{ij} = \mu + \alpha_i + \varepsilon_{ij}$ biçiminde yazılır. $X$'in satırları grup 1 için $(1, 1, 0)$, grup 2 için $(1, 0, 1)$'dir; yani $p = 3$ ve $r = 2$'dir. $\mu + \alpha_1$ ve $\mu + \alpha_2$ grup ortalamaları kestirilebilir; farkları $\alpha_1 - \alpha_2$ de öyledir ve $\mathbf{a} = (0, 1, -1) = (1, 1, 0) - (1, 0, 1)$'dir. $\mu$ fonksiyonu ise kestirilebilir değildir: $s(1, 1, 0) + t(1, 0, 1) = (1, 0, 0)$ eşitliği $s = t = 0$ olmasını gerektirir, o zaman da $s + t = 1$ olur ve bu bir çelişkidir. Veri, $\mu$ hakkında, $\alpha_1$ ve $\alpha_2$ hakkında da söylemediği hiçbir şey söylemez.
:::

::: pitfall pit:nlm-not-estimable (Kestirilebilir olmayan katsayılar için yazılım çıktısı)
Rankı $r < p$ olan bir tasarımla karşılaşan bir program, onu kendi yöntemiyle tam ranklı hâle getirir. Bir program son gösterge sütununu atar, bir başkası $\sum_i \alpha_i = 0$ kısıtını ekler. Bildirilen “$\alpha_1$ kestirimi” de programdan programa değişir. Yalnızca grup ortalamalarının farkları gibi kestirilebilir fonksiyonların kestirimi her seçimde aynıdır. Bir katsayıyı, programın hangi kısıtı kullandığını öğrendikten sonra yorumlayın.
:::

Bundan sonra, bir ifade aksini söylemedikçe $X$'in rankı yine $p$'dir.

::: check chk:nlm-linear-unbiased
1. $X = \mathbf{1}$ ve $n = 3$ iken $\frac{Y_1 + 2Y_2 + Y_3}{4}$, $\mu$'nün bir doğrusal yansız kestiricisi midir? Varyansını bulun.
2. @ex:nlm-slopes içinde $\mathbf{c} = \frac{1}{6}(-1, -1, 0, 1, 1)$ vektörünün @eq:nlm-unbiased koşulunu sağladığını kontrol edin.
3. @ex:nlm-two-groups içinde $2\mu + \alpha_1 + \alpha_2$ kestirilebilir mi?
:::
