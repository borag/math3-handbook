---
title: Tanılama
source: content/P2-statistics/10-least-squares-regression/06-ols-diagnostics.md
source_hash: "2a17feeb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son iki kısmın formülleri model doğru olduğunda geçerlidir. Veri, modelin ne zaman yanlış olduğunu söyleyebilir, ama yalnızca ona bakarsak. Bu kısım, aynı sayıları ve farklı resimleri veren dört veri kümesiyle başlar, sonra bir uyumun hangi noktalara bağlı olduğunu bulan araçları kurar.

## Tek doğrulu dört veri kümesi

Anscombe, her biri on bir noktadan oluşan dört veri kümesi oluşturdu [@anscombe1973]. Dördünde de $x$'in ortalaması 9, $y$'nin ortalaması $7.50$, korelasyon $0.816$, en küçük kareler doğrusu $y = 3.00 + 0.500x$ ve iki ondalığa kadar $R^2 = 0.67$'dir. @fig:ols-anscombe, dört kümenin başka hiçbir ortak yanı olmadığını gösteriyor.

::: figure fig:ols-anscombe {fig=p2-ols-anscombe width=1}
Anscombe'un dört veri kümesi ve ortak en küçük kareler doğrusu $y = 3.00 + 0.500x$. (a) Bir doğru çevresinde bir bulut. (b) Pürüzsüz bir eğri. (c) Doğrudan uzakta tek bir noktası olan bir doğru; nokta daire içine alınmıştır. (d) $x$'in tek bir değerinde on nokta ve çok sağda bir nokta; nokta daire içine alınmıştır.
:::

Küme 1 modele uyar. Küme 2, @ex:ols-anscombe-two ile gösterildiği gibi, bir kare terime ihtiyaç duyar. Küme 3'te on nokta tam olarak daha küçük eğimli bir doğru üzerindedir ve bir nokta uyumu yukarı çeker. Küme 4'te eğimi tek bir nokta belirler: o olmadan on $x$ değeri eşittir ve hiçbir eğim kestirilemez. Herhangi bir aralıktan önce veriyi ve artıkları uyum değerlerine karşı çizin.

## Şapka değerleri

$\hat Y_i = \sum_j h_{ij}Y_j$ uyum değeri, yanıtların ağırlıklı bir toplamıdır. $Y_i$'nin bu toplamdaki ağırlığı, $i$ noktasının uyumu kendine doğru ne kadar çektiğini ölçer.

::: definition def:ols-hat-value (Şapka değeri)
$i$ gözleminin **şapka değeri** (hat value), $H$ şapka matrisinin köşegen elemanı $h_{ii}$'dir.
:::

::: lean def:ols-hat-value
:::

Birçok kitap ve program $h_{ii}$'ye noktanın kaldıraç etkisi (leverage) der. $h_{ii} = \frac{\partial \hat Y_i}{\partial Y_i}$ olduğundan, $Y_i$'deki 1'lik bir değişiklik uyum değerini $h_{ii}$ kadar oynatır. Şapka değeri yalnızca $X$'e bağlıdır, yanıtlara bağlı değildir.

::: proposition prop:ols-hat-value-bounds (Şapka değerleri için sınırlar)
$X$, sabit terim sütunu olan ve rankı $p$ olan $n \times p$ boyutlu bir matris olsun. O zaman
$$ \frac1n \le h_{ii} \le 1 \quad \text{şu değerlerin her biri için: } i , \qquad \sum_{i=1}^n h_{ii} = p . $$
:::

::: proof
Toplam, @prop:ols-hat-properties gereğince $\operatorname{tr} H = p$'dir. $H$ simetrik ve idempotent olduğundan $h_{ii} = (H^2)_{ii} = \sum_j h_{ij}^2 \ge h_{ii}^2$ olur, yani $0 \le h_{ii} \le 1$. Aynı argüman $H - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$ simetrik idempotent matrisine uygulanırsa $h_{ii} \ge \frac1n$ elde edilir (@exr:ols-line-hat-values).
:::

::: lean prop:ols-hat-value-bounds
:::

Şapka değerlerinin ortalaması $\frac pn$'dir. Yaygın bir pratik kural, $h_{ii} > \frac{2p}{n}$ olan noktayı işaretler. Bir doğru için @prop:ols-simple-formulas gereğince $h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}}$ olur, yani büyük bir şapka değeri, diğerlerinden uzak bir $x_i$ demektir. Anscombe'un 4. kümesinde on şapka değeri $0.1$'dir ve $x = 19$ noktasında $h_{ii} = 1$'dir: $y$ değeri ne olursa olsun doğru ondan geçer.

Büyük bir şapka değeri bir uyarıdır, bir kusur değildir. @fig:ols-hat-value, Anscombe'un ilk kümesine iki farklı yükseklikte $h = 0.68$ olan bir nokta ekler. Doğrunun üzerinde nokta uyumu doğrular ve eğimi daha kesin yapar. Doğrunun dışında nokta uyumu kendine doğru çevirir.

::: figure fig:ols-hat-value {fig=p2-ols-hat-value width=0.8}
Anscombe'un ilk veri kümesi ve $x = 24$ noktasında, şapka değeri $0.68$ olan on ikinci bir nokta. Kesikli çizgi bu nokta olmadan yapılan uyum, düz çizgi bu noktayla yapılan uyumdur. (a) Nokta kesikli doğru üzerindedir ve iki uyum örtüşür. (b) Nokta onun altındadır ve uyum $y = 6.26 + 0.109x$ doğrusuna döner.
:::

## Standartlaştırılmış artıklar

@thm:ols-moments gereğince $\operatorname{Var} e_i = \sigma^2(1 - h_{ii})$'dir. Şapka değeri büyük noktaların artıkları küçüktür, çünkü uyum bu noktaları izler. Artıkları tek bir ölçekte karşılaştırmak için her birini kestirilen standart sapmasına bölün. $i$ gözlemi için şu sayıya **standartlaştırılmış artık** (standardized residual) denir:
$$ r_i = \frac{e_i}{s\sqrt{1 - h_{ii}}} . $$
Model altında $r_i$'lerin çoğu $-2$ ile $2$ arasındadır. Anscombe'un 3. kümesinde $(13, 12.74)$ noktası için $h_{ii} = 0.236$ ve $r_i = 3.00$'dır.

## Cook uzaklığı

Bir nokta, o olmadan uyum çok değiştiğinde önemlidir. $\hat{\boldsymbol{\beta}}_{(i)}$, $i$ gözlemi olmadan verilerden elde edilen en küçük kareler kestirimi olsun.

::: definition def:ols-cooks-distance (Cook uzaklığı)
$i$ gözlemi için şu sayıya **Cook uzaklığı** (Cook's distance) denir:
$$ D_i = \frac{\lVert X\hat{\boldsymbol{\beta}} - X\hat{\boldsymbol{\beta}}_{(i)} \rVert^2}{p s^2} . $$
:::

::: lean def:ols-cooks-distance
:::

Bu, nokta silindiğinde bütün uyum değerlerinin $s^2$ biriminde ne kadar oynadığını ölçer. R. Dennis Cook, onu 1977'de her noktanın kestirime katkısının bir ölçüsü olarak önerdi [@cook1977]. Tanım $n$ uyum gerektirir. Sonraki lemma bunları bire indirir.

::: lemma lem:ols-delete-one (Bir gözlemi silmek)
$i$. satırı çıkarılmış $X$ matrisinin rankı hâlâ $p$ olsun. O zaman $h_{ii} < 1$ olur ve şu eşitlikler geçerlidir:
$$ \hat{\boldsymbol{\beta}} - \hat{\boldsymbol{\beta}}_{(i)} = \frac{(X^{\mathsf T}X)^{-1}\mathbf{x}_i e_i}{1 - h_{ii}} , \qquad Y_i - \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)} = \frac{e_i}{1 - h_{ii}} . $$
:::

::: proof
$\hat y_{(i)} = \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)}$ olsun ve $\mathbf{y}^*$, $Y_i$'nin yerine $\hat y_{(i)}$ konmuş veri vektörü olsun. $\mathbf{y}^*$'nin kareler toplamı $\sum_{j \ne i}(Y_j - \mathbf{x}_j^{\mathsf T}\mathbf{b})^2 + (\hat y_{(i)} - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2$'dir. $\mathbf{b} = \hat{\boldsymbol{\beta}}_{(i)}$ noktasında ilk toplam en küçük değerindedir ve son terim 0'dır. Yani $\hat{\boldsymbol{\beta}}_{(i)}$, $\mathbf{y}^*$ için en küçük kareler kestirimidir; dolayısıyla şu bulunur:
$$ \hat{\boldsymbol{\beta}} - \hat{\boldsymbol{\beta}}_{(i)} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}(\mathbf{Y} - \mathbf{y}^*) = (X^{\mathsf T}X)^{-1}\mathbf{x}_i(Y_i - \hat y_{(i)}) . $$
$\mathbf{x}_i^{\mathsf T}$ ile çarpınca $\hat Y_i - \hat y_{(i)} = h_{ii}(Y_i - \hat y_{(i)})$ bulunur. Sonra $Y_i - \hat y_{(i)} = e_i + (\hat Y_i - \hat y_{(i)}) = e_i + h_{ii}(Y_i - \hat y_{(i)})$ olur, yani $(1 - h_{ii})(Y_i - \hat y_{(i)}) = e_i$. $h_{ii} = 1$ ise @prop:ols-hat-value-bounds ispatı gereğince $j \ne i$ için $h_{ij} = 0$ olur ve $i$. satırın birim vektörü $\mathbf{u}$ için $H\mathbf{u} = \mathbf{u}$ olur. Yani $\mathbf{u} \in C(X)$ olur ve $i$. satırı çıkarılmış $X$'in sütunları bağımlıdır; bu, varsayıma aykırıdır. Dolayısıyla $h_{ii} < 1$ olur ve bölebiliriz.
:::

::: lean lem:ols-delete-one
:::

İlk formülü tanıma koyun. $\mathbf{x}_i^{\mathsf T}(X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1}\mathbf{x}_i = h_{ii}$ olduğundan şu bulunur:
$$ D_i = \frac{e_i^2 h_{ii}}{p s^2 (1 - h_{ii})^2} = \frac{r_i^2}{p} \cdot \frac{h_{ii}}{1 - h_{ii}} . $$ {#eq:ols-cook-formula}
Standartlaştırılmış artığı ya da şapka değeri büyük olan bir noktanın uzaklığı büyüktür. Yaygın bir pratik kural $D_i > 1$'i büyük sayar.

::: example ex:ols-spring-diagnostics (Yay için tanılama)
Yay için $s = 0.796$'dır ve şapka değerleri $0.6, 0.3, 0.2, 0.3, 0.6$'dır. Standartlaştırılmış artıklar $-0.40, -0.15, 1.41, -1.35, 0.40$'tır ve @eq:ols-cook-formula, Cook uzaklıkları olarak $0.12, 0.005, 0.25, 0.39, 0.12$ değerlerini verir. En büyük artık üçüncü noktadadır, ama şapka değeri daha büyük olduğu için daha büyük uzaklık dördüncü noktadadır. Hiçbir nokta öne çıkmaz.
:::

@fig:ols-cooks, Anscombe'un 1. ve 3. kümelerini karşılaştırır. 1. kümede en büyük uzaklık $0.49$'dur. 3. kümede $(13, 12.74)$ noktası için $D = 1.39$'dur ve diğerlerinin hepsi $0.31$'in altındadır. 4. kümede $x = 19$ noktası için $h_{ii} = 1$'dir ve uzaklığı tanımsızdır: o olmadan doğru yoktur.

::: figure fig:ols-cooks {fig=p2-ols-cooks width=0.8}
Anscombe'un 1. ve 3. kümelerinin Cook uzaklıkları, verideki nokta numarasına karşı. (a) Hiçbir nokta öne çıkmaz. (b) $(13, 12.74)$ noktası olan 3. nokta için $D = 1.39$'dur.
:::

## R karenin ayrışımı

$\operatorname{TSS} = \sum_i (Y_i - \bar Y)^2$ toplam kareler toplamı ve $\operatorname{ESS} = \sum_i (\hat Y_i - \bar Y)^2$ uyumun açıkladığı kareler toplamı olsun.

::: proposition prop:ols-r2-decomposition (Kareler toplamlarının ayrışımı)
$X$'in bir sabit terim sütunu varsa $\operatorname{TSS} = \operatorname{ESS} + \operatorname{RSS}$ olur. Dolayısıyla şu oran $[0, 1]$ aralığındadır:
$$ R^2 = \frac{\operatorname{ESS}}{\operatorname{TSS}} = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}} $$
Bir doğru için $R^2 = r^2$'dir; bu, $x$ ile $y$ korelasyonunun karesidir.
:::

::: proof
$\mathbf{Y} - \bar Y\mathbf{1} = (\hat{\mathbf{Y}} - \bar Y\mathbf{1}) + \mathbf{e}$ yazın. Birinci vektör, $\mathbf{1}$ de olduğu için $C(X)$ içindedir ve $\mathbf{e}$, @prop:ols-hat-properties gereğince $C(X)$'e ortogonaldir. Pisagor teoremi bu eşitliği verir. Bir doğru için $\hat Y_i - \bar Y = \hat\beta_1(x_i - \bar x)$ olduğundan $\operatorname{ESS} = \hat\beta_1^2 S_{xx} = \frac{S_{xy}^2}{S_{xx}}$ ve $\frac{\operatorname{ESS}}{\operatorname{TSS}} = \frac{S_{xy}^2}{S_{xx}S_{yy}} = r^2$ olur.
:::

::: lean prop:ols-r2-decomposition
:::

Yay için $\operatorname{TSS} = 10$ ve $\operatorname{RSS} = 1.9$'dur, dolayısıyla $R^2 = 0.81 = 0.9^2$'dir: uyum, uzama miktarlarının değişiminin $\%81$'ini açıklar.

::: pitfall pit:ols-r-squared (Yüksek bir R kare model hakkında hiçbir şey ispatlamaz)
Anscombe'un dört kümesinin hepsinde $R^2 = 0.67$'dir ve yalnızca biri modele uyar. Bir doğru uydurulan bir eğride $R^2 = 0.99$ olabilir ve artıklar yine de belirgin bir kemer çizebilir. Ayrıca bir sütun eklenince $R^2$ asla düşmez (@exr:ols-add-column), bu yüzden daha büyük bir model bu ölçüye göre her zaman daha iyi görünür. @sec:ols-model-choice modelleri karşılaştırmak için daha iyi yollar verir.
:::

::: check chk:ols-diagnostics
1. $n = 30$ satırlı ve $p = 3$ sütunlu bir tasarımda bir şapka değeri $0.45$'tir. Pratik kurala göre büyük müdür?
2. $p = 2$ olan bir modelde bir nokta için $r_i = 2$ ve $h_{ii} = 0.5$'tir. $D_i$'yi bulun.
3. $y$'nin $x$ üzerine regresyonu ile $x$'in $y$ üzerine regresyonu için $R^2$ neden aynıdır?
:::
