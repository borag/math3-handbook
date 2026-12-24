---
title: Kestiricinin ortalaması ve kovaryansı
source: content/P2-statistics/10-least-squares-regression/04-ols-moments.md
source_hash: "02f492f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın deneyini aynı yüklerle yineleyin: okumalar değişir, bu yüzden uydurulan doğru da değişir. @fig:ols-sampling bir modelin otuz uydurmasını gösteriyor. Doğrular gerçek doğrunun çevresinde dağılır, uçlarda ortadakinden daha fazla. Bu kısımda $\hat{\boldsymbol{\beta}}$ için ortalamayı ve kovaryans matrisini hesaplıyoruz ve $\sigma^2$ için yansız bir kestirici buluyoruz.

## Ortalama ve kovaryans

Bir $\mathbf{Z}$ rastgele vektörü ve sabit bir $A$ matrisi için iki kural kullanırız: $E(A\mathbf{Z}) = A\,E\mathbf{Z}$ ve $\operatorname{Cov}(A\mathbf{Z}) = A \operatorname{Cov}(\mathbf{Z}) A^{\mathsf T}$. İkisi de beklenen değerin doğrusallığından, eleman eleman çıkar.

::: theorem thm:ols-moments (En küçük kareler kestiricisinin ortalaması ve kovaryansı)
@def:ols-linear-model içindeki modelde,
$$ E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} , \qquad \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 (X^{\mathsf T}X)^{-1} . $$
Ayrıca $E\mathbf{e} = \mathbf{0}$ ve $\operatorname{Cov}\mathbf{e} = \sigma^2(I - H)$ olur, dolayısıyla $\operatorname{Var} e_i = \sigma^2(1 - h_{ii})$ eşitliği geçerlidir. Burada $h_{ii}$, $H$'nin $(i, i)$ elemanıdır.
:::

::: proof
$A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$ olsun. O zaman $AX = I_p$ olur, dolayısıyla şu bulunur:
$$ \hat{\boldsymbol{\beta}} = A(X\boldsymbol{\beta} + \boldsymbol{\varepsilon}) = \boldsymbol{\beta} + A\boldsymbol{\varepsilon} . $$
Buradan $E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta} + A\,E\boldsymbol{\varepsilon} = \boldsymbol{\beta}$ olur ve kovaryans şudur:
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = A(\sigma^2 I)A^{\mathsf T} = \sigma^2 (X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1} = \sigma^2(X^{\mathsf T}X)^{-1} . $$
Artıklar için $(I - H)X = 0$ eşitliği $\mathbf{e} = (I - H)\mathbf{Y} = (I - H)\boldsymbol{\varepsilon}$ verir. Böylece $E\mathbf{e} = \mathbf{0}$ ve @prop:ols-hat-properties gereğince $\operatorname{Cov}\mathbf{e} = \sigma^2(I - H)(I - H)^{\mathsf T} = \sigma^2(I - H)$ olur.
:::

::: lean thm:ols-moments
:::

Demek ki $\hat{\boldsymbol{\beta}}$, $\boldsymbol{\beta}$ için yansız kestiricidir (@def:pest-bias). Kovaryans matrisi, tasarıma $(X^{\mathsf T}X)^{-1}$ aracılığıyla, gürültüye de $\sigma^2$ aracılığıyla bağlıdır. Artıkların varyansları eşit değildir: büyük bir $h_{ii}$ değerine sahip bir noktanın artığının varyansı küçüktür. @sec:ols-diagnostics bu olguya geri döner.

## Varyans için yansız bir kestirici

$\sigma^2$ varyansı, $\varepsilon_i^2$'nin ortalamasıdır. Hataları gözlemleyemeyiz, bu yüzden artıkları kullanırız. Artıkların kareleri ortalama olarak daha küçüktür, çünkü uydurma doğruyu noktalara doğru çeker.

::: proposition prop:ols-rss-expectation (Artık kareler toplamının ortalaması)
@def:ols-linear-model içindeki modelde $E\operatorname{RSS} = (n - p)\sigma^2$ olur. Dolayısıyla şu istatistik
$$ s^2 = \frac{\operatorname{RSS}}{n - p} $$
$\sigma^2$ için yansız bir kestiricidir.
:::

::: proof
@thm:ols-moments ispatına göre $\mathbf{e} = (I - H)\boldsymbol{\varepsilon}$ olur. $I - H$ simetrik ve idempotent olduğundan $\operatorname{RSS} = \boldsymbol{\varepsilon}^{\mathsf T}(I - H)\boldsymbol{\varepsilon} = \sum_{i,j} (I - H)_{ij} \varepsilon_i \varepsilon_j$ yazılır. Şimdi $E\varepsilon_i\varepsilon_j$, $i = j$ ise $\sigma^2$, değilse 0'dır. Böylece şu bulunur:
$$ E\operatorname{RSS} = \sigma^2 \sum_i (I - H)_{ii} = \sigma^2 \operatorname{tr}(I - H) = (n - p)\sigma^2 , $$
Son adımda @prop:ols-hat-properties kullanılmıştır.
:::

::: lean prop:ols-rss-expectation
:::

$n - p$ böleni, uydurma $p$ boyutu kullandıktan sonra artıklara kalan boyutları sayar. $p = 1$ ve $X = \mathbf{1}$ için uyum değerlerinin hepsi $\bar Y$'dir ve $s^2$, böleni $n - 1$ olan örneklem varyansıdır. $s$ karekökü $\sigma$'yı kestirir ve ona artıkların standart hatası diyoruz. $\hat\beta_j$'nin standart hatası $\operatorname{se}_j = s\sqrt{c_{jj}}$'dir. Burada $c_{jj}$, $(X^{\mathsf T}X)^{-1}$'in $(j, j)$ elemanıdır.

## Basit regresyon

Bir doğru için $X^{\mathsf T}X$'in tersi kapalı bir biçimde yazılır ve formüller tasarımın kestirimleri nasıl etkilediğini gösterir.

::: proposition prop:ols-simple-formulas (Basit regresyonun formülleri)
$X$'in satırları $(1, x_i)$ olsun ve $S_{xx} = \sum_i (x_i - \bar x)^2 > 0$ olsun. O zaman
$$ (X^{\mathsf T}X)^{-1} = \begin{bmatrix} \frac1n + \frac{\bar x^2}{S_{xx}} & -\frac{\bar x}{S_{xx}} \\ -\frac{\bar x}{S_{xx}} & \frac{1}{S_{xx}} \end{bmatrix} , \qquad h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}} . $$
Özellikle $\operatorname{Var}\hat\beta_1 = \frac{\sigma^2}{S_{xx}}$, $\operatorname{Var}\hat\beta_0 = \sigma^2\big(\frac1n + \frac{\bar x^2}{S_{xx}}\big)$ ve $\operatorname{Cov}(\hat\beta_0, \hat\beta_1) = -\frac{\sigma^2\bar x}{S_{xx}}$ olur.
:::

::: proof
Burada $X^{\mathsf T}X$ matrisinin elemanları $n$, $\sum x_i = n\bar x$ ve $\sum x_i^2 = S_{xx} + n\bar x^2$'dir. Determinantı $n(S_{xx} + n\bar x^2) - n^2\bar x^2 = nS_{xx}$ olur ve $2 \times 2$ bir matrisin tersi formülü verir. Sonra $h_{ii} = (1, x_i)(X^{\mathsf T}X)^{-1}(1, x_i)^{\mathsf T} = \frac1n + \frac{\bar x^2 - 2x_i\bar x + x_i^2}{S_{xx}}$ bulunur. Varyanslar @thm:ols-moments sonucundan çıkar.
:::

::: lean prop:ols-simple-formulas
:::

Eğimin varyansı $S_{xx}$ büyüdükçe düşer. Bir eğimi iyi ölçmek için $x_i$ değerlerini geniş bir aralığa yayın. $\bar x > 0$ olduğunda sabit terim ile eğim negatif korelasyonludur: fazla dik bir doğru, ortalamalar noktasına yakın geçmek için çok aşağıdan başlamak zorundadır. $x_i$ değerlerini merkezlersek, yani $\bar x = 0$ yaparsak, iki kestirim korelasyonsuz olur.

::: example ex:ols-spring-se (Yay için standart hatalar)
@ex:ols-spring içinde $n = 5$, $p = 2$, $\operatorname{RSS} = 1.9$ olduğundan $s^2 = \frac{1.9}{3} = 0.6333$ ve $s = 0.796$ bulunur. $S_{xx} = 10$ ve $\bar x = 3$ ile standart hatalar şunlardır:
$$ \operatorname{se}(\hat\beta_1) = \sqrt{\frac{0.6333}{10}} = 0.252 , \qquad \operatorname{se}(\hat\beta_0) = \sqrt{0.6333\Big(\frac15 + \frac{9}{10}\Big)} = 0.835 . $$
İki kestirimin korelasyonu $\frac{-0.3}{\sqrt{1.1 \cdot 0.1}} = -0.905$'tir. Şapka değerleri $h_{ii} = 0.2 + \frac{(x_i - 3)^2}{10} = 0.6, 0.3, 0.2, 0.3, 0.6$ olur.
:::

::: figure fig:ols-sampling {fig=p2-ols-sampling width=0.8}
$x = 1, \dots, 10$ ve $\sigma = 1$ olan $Y = 1 + 0.5x + \varepsilon$ modelinden otuz veri kümesi. (a) Otuz uydurma doğru ve gerçek doğru. Ortalamalar noktasının yakınında kesişir ve uçlarda dağılır. (b) Otuz $(\hat\beta_0, \hat\beta_1)$ çifti ve böyle bir çifti $0.95$ olasılıkla içeren elips. İki kestirimin korelasyonu $-0.886$'dır.
:::

::: pitfall pit:ols-moment-conditions (Formüller hatalarla ilgili koşulları ister)
$E\hat{\boldsymbol{\beta}} = \boldsymbol{\beta}$ ortalaması yalnızca $E\boldsymbol{\varepsilon} = \mathbf{0}$ koşulunu ister. $\sigma^2(X^{\mathsf T}X)^{-1}$ kovaryansı ayrıca eşit varyansları ve korelasyonsuzluğu da ister. Zaman içinde toplanan veriler çoğu kez korelasyonludur ve hatalar çoğu kez ortalamayla birlikte büyür. O durumda kestirici yine yansızdır ama bu kısımdaki standart hatalar yanlıştır ve çoğu kez fazla küçüktür.
:::

::: check chk:ols-moments
1. $X = \mathbf{1}$ olan modelde $\hat\beta_0$, varyansı ve $s^2$ nedir?
2. Minh, 0 ile 10 kg arasındaki 10 yükte bir eğimi ölçebiliyor. Yüklerin hangi seçimi $\operatorname{Var}\hat\beta_1$ değerini en küçük yapar?
3. @fig:ols-sampling içindeki uydurma doğrular neden $x = 5.5$ yakınında birbirine en yakındır?
:::
