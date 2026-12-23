---
title: Normal hatalarla çıkarım
source: content/P2-statistics/10-least-squares-regression/05-ols-inference.md
source_hash: "21972666"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Standart hata, bir kestirimin gerçek değerden ne kadar uzak olma eğiliminde olduğunu söyler. Bunu bilinen bir kapsama olasılığına sahip bir aralığa dönüştürmek için kestiricinin yalnızca varyansına değil, dağılımına da ihtiyacımız var. Hatalar normal olduğunda bu dağılımlar her $n$ için kesindir. Bu kısım onları Bölüm 2'deki izdüşüm teoremiyle ispatlar ve üç tür aralık kurar.

## Kestiricilerin dağılımları

::: theorem thm:ols-normal-inference (Normal doğrusal modelde çıkarım)
@def:ols-linear-model modelini normal hatalarla kabul edin ve $c_{jj}$, $(X^{\mathsf T}X)^{-1}$ matrisinin $(j, j)$ elemanı olsun. O zaman

1. $\hat{\boldsymbol{\beta}} \sim \mathcal{N}_p\big(\boldsymbol{\beta}, \sigma^2(X^{\mathsf T}X)^{-1}\big)$;
2. $\frac{(n - p)s^2}{\sigma^2} = \frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$;
3. $\hat{\boldsymbol{\beta}}$ ve $s^2$ bağımsızdır;
4. her $j$ için $T_j = \frac{\hat\beta_j - \beta_j}{s\sqrt{c_{jj}}} \sim t(n - p)$.
:::

::: proof
$\mathbf{Z} = \frac{\boldsymbol{\varepsilon}}{\sigma}$ olsun. Bu, $\mathbb{R}^n$ içinde standart normal bir vektördür.

1. $\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} + A\boldsymbol{\varepsilon}$ kestiricisi, $A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$ olmak üzere, normal bir vektörün afin görüntüsüdür. @thm:sdist-mvn-affine gereğince normaldir ve ortalaması ile kovaryansı @thm:ols-moments içindeki gibidir.
2. Şapka matrisi, boyutu $p$ olan $C(X)$ alt uzayı üzerine izdüşüm matrisidir ve $1 \le p < n$ olur. @prop:ols-rss-expectation ispatına göre $\frac{\operatorname{RSS}}{\sigma^2} = \lVert (I - H)\mathbf{Z} \rVert^2$ olur. $P = H$ alınırsa @thm:sdist-projection-chi-squared gereğince bunun dağılımı $\chi^2(n - p)$ olur.
3. $X^{\mathsf T}H = X^{\mathsf T}$ olduğundan $A = AH$ olur. Böylece $\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} = \sigma A H\mathbf{Z}$, $H\mathbf{Z}$ vektörünün bir fonksiyonudur. Ayrıca $s^2$, $(I - H)\mathbf{Z}$ vektörünün bir fonksiyonudur. Aynı teorem $H\mathbf{Z}$ ile $(I - H)\mathbf{Z}$ vektörlerinin bağımsız olduğunu söyler, bu yüzden bunların fonksiyonları da bağımsızdır.
4. Madde 1 gereğince $U = \frac{\hat\beta_j - \beta_j}{\sigma\sqrt{c_{jj}}} \sim \mathcal{N}(0, 1)$ olur. $V = \frac{(n - p)s^2}{\sigma^2}$ olsun. O zaman $T_j = \frac{U}{\sqrt{V/(n - p)}}$ olur. Madde 3 gereğince $U$ ve $V$ bağımsızdır, madde 2 gereğince $V \sim \chi^2(n - p)$ olur. Bu, @def:sdist-t içindeki $t$ dağılımıdır.
:::

::: lean thm:ols-normal-inference
:::

Madde 4, normal bir örneklemin studentlaştırılmış ortalamasının (@cor:sdist-t-normal-sample) regresyon biçimidir. Bilinmeyen $\sigma$ sadeleşir. Bunun bedeli $t(n - p)$ dağılımının daha ağır kuyruklarıdır.

## Bir katsayı için aralıklar ve testler

$T \sim t(k)$ için $P(T > t_{k, \alpha/2}) = \frac\alpha2$ olacak şekilde $t_{k, \alpha/2}$ noktasını alın. Madde 4, $P\big(|T_j| \le t_{n-p, \alpha/2}\big) = 1 - \alpha$ verir ve bunu $\beta_j$ için çözmek şu [[confidence-interval|güven aralığını]] verir:
$$ \hat\beta_j \pm t_{n-p, \alpha/2} \, \operatorname{se}_j , \qquad \operatorname{se}_j = s\sqrt{c_{jj}} , $$ {#eq:ols-coef-interval}
Bu aralık $\beta_j$ değerini $1 - \alpha$ olasılığıyla kapsar.

Diğer regresörler verilmişken $j$ regresörünün herhangi bir etkisi olup olmadığını test etmek için $t_j = \frac{\hat\beta_j}{\operatorname{se}_j}$ değerini $t_{n-p, \alpha/2}$ ile karşılaştırın. $\beta_j = 0$ [[null-hypothesis|hipotezi]], ancak ve ancak 0 değeri @eq:ols-coef-interval aralığının dışında kalıyorsa $\alpha$ [[significance-level|düzeyinde]] reddedilir. Regresyon programları her katsayının yanında $t_j$ değerini ve $T \sim t(n - p)$ için $2P(T > |t_j|)$ olan [[p-value|p-değerini]] yazdırır. Aralıklar ve testler Bölüm 5 ve Bölüm 6'da genel olarak ele alınır.

::: example ex:ols-spring-interval (Yay orijinden geçen bir doğruya mı uyar?)
Yay için $n - p = 3$ ve $t_{3, 0.025} = 3.182$ olur. @ex:ols-spring-se içindeki standart hatalarla eğim için $\%95$ aralığı $0.9 \pm 3.182 \cdot 0.252 = [0.10, 1.70]$, sabit terim için $1.3 \pm 3.182 \cdot 0.835 = [-1.36, 3.96]$ olur. Sabit terim aralığı 0'ı içerir, bu yüzden beş okuma Hooke yasasıyla uyuşur. Eğim aralığı geniştir: beş okuma azdır.
:::

## Ortalama yanıt ve yeni bir yanıt

Yeni bir $\mathbf{x}_0$ satırında model, $\mu_0 = \mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$ ortalama yanıtını ve $Y_0 = \mu_0 + \varepsilon_0$ yeni gözlemini verir. İkisi de $\hat y_0 = \mathbf{x}_0^{\mathsf T}\hat{\boldsymbol{\beta}}$ ile kestirilir, ama ikincisi daha geniş bir aralık ister. $q_0 = \mathbf{x}_0^{\mathsf T}(X^{\mathsf T}X)^{-1}\mathbf{x}_0$ yazın.

::: proposition prop:ols-mean-response (Ortalama yanıt için bir aralık)
Normal hatalı modelde $\hat y_0 \sim \mathcal{N}(\mu_0, \sigma^2 q_0)$ olur ve şu geçerlidir:
$$ \frac{\hat y_0 - \mu_0}{s\sqrt{q_0}} \sim t(n - p) . $$
Böylece $\hat y_0 \pm t_{n-p, \alpha/2} \, s\sqrt{q_0}$ aralığı $\mu_0$ değerini $1 - \alpha$ olasılığıyla kapsar.
:::

::: proof
$\hat y_0 = \mathbf{x}_0^{\mathsf T}\hat{\boldsymbol{\beta}}$ sayısı, normal bir vektörün doğrusal fonksiyonudur. @thm:sdist-mvn-affine gereğince ortalaması $\mathbf{x}_0^{\mathsf T}\boldsymbol{\beta}$, varyansı $\sigma^2\mathbf{x}_0^{\mathsf T}(X^{\mathsf T}X)^{-1}\mathbf{x}_0$ olur. $s^2$ ile bağımsızdır ve @thm:ols-normal-inference teoreminin 4. maddesindeki akıl yürütme uygulanır.
:::

::: lean prop:ols-mean-response
:::

::: proposition prop:ols-prediction-interval (Yeni bir yanıt için bir aralık)
$Y_0 = \mathbf{x}_0^{\mathsf T}\boldsymbol{\beta} + \varepsilon_0$ olsun. Burada $\varepsilon_0 \sim \mathcal{N}(0, \sigma^2)$ değişkeni $\boldsymbol{\varepsilon}$ vektöründen bağımsızdır. O zaman şu geçerlidir:
$$ \frac{Y_0 - \hat y_0}{s\sqrt{1 + q_0}} \sim t(n - p) , $$
Ayrıca $\hat y_0 \pm t_{n-p, \alpha/2} \, s\sqrt{1 + q_0}$ aralığı $Y_0$ değerini $1 - \alpha$ olasılığıyla kapsar.
:::

::: proof
$Y_0 - \hat y_0 = \varepsilon_0 - (\hat y_0 - \mu_0)$ farkı, ortalaması 0 olan iki bağımsız normal değişkenin toplamıdır. Bu yüzden normaldir ve varyansı $\sigma^2 + \sigma^2 q_0$ olur. $\varepsilon_0$ ve $\hat{\boldsymbol{\beta}}$ ikisi de $s^2$ ile bağımsız olduğundan fark da bağımsızdır. $\sigma\sqrt{1 + q_0}$ ile bölün ve daha önceki gibi ilerleyin.
:::

::: lean prop:ols-prediction-interval
:::

Yeni bir yanıt için aralık bir [[prediction-interval|öngörü aralığıdır]]. Fazladan gelen 1 terimi, yeni hatanın varyansıdır. $n$ büyüdükçe $q_0$ sıfıra yakınsar, bu yüzden ortalama için aralık bir noktaya küçülür, ama öngörü aralığı en az $\pm t_{n-p, \alpha/2} s$ kadar geniş kalır. Bir doğru için @prop:ols-simple-formulas gereğince $q_0 = \frac1n + \frac{(x_0 - \bar x)^2}{S_{xx}}$ olur: iki aralık da $\bar x$ noktasında en dardır.

::: example ex:ols-anscombe-bands (Anscombe'un birinci veri kümesi için bantlar)
Anscombe'un birinci veri kümesinde $n = 11$, $\bar x = 9$, $S_{xx} = 110$, doğru $\hat y = 3.0001 + 0.5001x$ ve $s = 1.2366$ olur. $x_0 = 10$ için $\hat y_0 = 8.001$ ve $q_0 = \frac{1}{11} + \frac{1}{110} = 0.1$ bulunur. $t_{9, 0.025} = 2.262$ ile ortalama yanıt için $\%95$ aralığı $8.001 \pm 2.262 \cdot 1.2366\sqrt{0.1} = 8.001 \pm 0.885$, öngörü aralığı $8.001 \pm 2.262 \cdot 1.2366\sqrt{1.1} = 8.001 \pm 2.934$ olur. Eğimin standart hatası $0.118$, aralığı $[0.233, 0.767]$ olur.
:::

@fig:ols-bands iki aralığı her $x_0$ için çizer. İç bant doğru hakkındadır, dış bant ise noktalar hakkındadır.

::: figure fig:ols-bands {fig=p2-ols-bands width=0.8}
Anscombe'un birinci veri kümesi, en küçük kareler doğrusu, ortalama yanıt için $\%95$ bandı (iç) ve yeni bir yanıt için $\%95$ bandı (dış). İki bant da $\bar x = 9$ noktasında en dardır. On bir noktanın hepsi dış bandın içindedir.
:::

::: pitfall pit:ols-extrapolation (Aralıklar yanlış bir modele karşı koruma sağlamaz)
Aralıklar, modelin $\mathbf{x}_0$ noktasında geçerli olduğunu varsayar. Verinin aralığından çok uzakta gerçek ortalama bir doğru olmayabilir ve hiçbir formül bunu gösteremez. $q_0$ formülü, $x_0$ değeri $\bar x$ noktasından uzaklaştıkça bantları genişletir, ama bu yalnızca $\hat{\boldsymbol{\beta}}$ içindeki gürültüyü ölçer, modelin hatasını ölçmez.
:::

::: pitfall pit:ols-normality (Öngörü aralıkları normal hatalar ister)
Büyük $n$ için merkezî limit teoremi, hatalar normal olmasa bile $\hat{\boldsymbol{\beta}}$ değerini normale yakın yapar ve @eq:ols-coef-interval aralıkları doğruya yakın kalır. Öngörü aralığının böyle bir koruması yoktur, çünkü tek bir $\varepsilon_0$ hatasını içerir. Çarpık hatalarda iki kuyruğunun olasılıkları her $n$ için yanlıştır.
:::

::: check chk:ols-inference
1. $n = 25$ ve $p = 3$ olan bir regresyon $\hat\beta_2 = 1.8$ ve $\operatorname{se}_2 = 0.6$ verir. $t_2$ değerini ve serbestlik derecesini bulun.
2. Öngörü aralığı neden her zaman ortalama yanıt aralığından daha geniştir?
3. @thm:ols-normal-inference içinde hangi madde $p < n$ koşulunu ister?
:::
