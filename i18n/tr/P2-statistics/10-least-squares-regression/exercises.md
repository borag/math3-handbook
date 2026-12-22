---
title: Alıştırmalar
source: content/P2-statistics/10-least-squares-regression/exercises.md
source_hash: "7132293a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ols-five-points {level=1}
Sara, bir bitki sürgününün $y$ uzunluğunu cm cinsinden $x = 0, 1, 2, 3, 4$ günlerinde ölçüyor ve $y = 2, 3, 5, 6, 9$ buluyor.

1. En küçük kareler doğrusunu bulun.
2. Uyum değerlerini ve artıkları bulun. Artıkların toplamının 0 olduğunu ve $\sum_i x_i e_i = 0$ olduğunu kontrol edin.
3. $\operatorname{RSS}$ ve $s^2$ değerlerini bulun.
:::

::: exercise exr:ols-design {level=1}
Her model için, her türden iki gözlemle tasarım matrisini yazın ve rankını bulun.

1. $A$, $B$, $C$ olmak üzere üç grup; bir sabit terim ve $B$ ile $C$ için göstergeler.
2. Aynı gruplar; bir sabit terim ve üç grubun hepsi için göstergeler.
3. Orijinden geçen bir doğru, $Y_i = \beta x_i + \varepsilon_i$, $x = 1, 2, 3, 4, 5, 6$ ile.

Hangi modelin en küçük kareler kestirimi tek değildir?
:::

::: exercise exr:ols-r-squared {level=1}
@exr:ols-five-points alıştırmasındaki verileri kullanın.

1. $\operatorname{TSS}$ ve $R^2$ değerlerini bulun ve $R^2 = r^2$ olduğunu kontrol edin.
2. $\bar R^2$ değerini bulun.
3. Sara $x^2$ sütununu ekliyor ve $\operatorname{RSS}$ değeri $0.457$'ye düşüyor. Yeni $R^2$ ve $\bar R^2$ değerlerini bulun. İkinci ölçüye göre yeni sütun işe yarıyor mu?
:::

::: exercise exr:ols-hat-projection {level=2}
$X$, rankı $p$ olan $n \times p$ boyutlu bir matris ve $H = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}$ olsun.

1. $H^{\mathsf T} = H$, $H^2 = H$, $HX = X$ ve $\operatorname{tr} H = p$ olduğunu gösterin.
2. $I - H$ matrisinin aynı ilk iki özelliğe sahip olduğunu ve $\operatorname{tr}(I - H) = n - p$ olduğunu gösterin.
3. $X^{\mathsf T}\mathbf{e} = \mathbf{0}$ olduğunu gösterin. $X$ bir sabit terim sütununa sahip olduğunda bu ne söyler?
:::

::: exercise exr:ols-covariance {level=2}
@def:ols-linear-model içindeki modeli varsayın.

1. $\operatorname{Cov}(\hat{\boldsymbol{\beta}}, \mathbf{e}) = 0$ olduğunu gösterin.
2. Bir doğru için $\operatorname{Cov}(\hat\beta_0, \hat\beta_1) = -\frac{\bar x \sigma^2}{S_{xx}}$ olduğunu gösterin.
3. $\hat\beta_0$ ve $\hat\beta_1$ ne zaman korelasyonsuzdur? Nedenini @fig:ols-sampling ile açıklayın.
:::

::: exercise exr:ols-rss-mean {level=2}
1. $\mathbf{Y}$ rastgele vektörünün beklenen değeri $\boldsymbol{\mu}$ ve kovaryansı $\Sigma$ ise, sabit bir $A$ matrisi için $E\big(\mathbf{Y}^{\mathsf T}A\mathbf{Y}\big) = \operatorname{tr}(A\Sigma) + \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu}$ olduğunu gösterin.
2. Normallik varsayımı olmadan $E \operatorname{RSS} = (n - p)\sigma^2$ olduğunu çıkarın.
3. $s$, $\sigma$ için bir yansız kestirici midir? Jensen eşitsizliğini kullanın.
:::

::: exercise exr:ols-slope-interval {level=2}
@exr:ols-five-points alıştırmasındaki verileri normal doğrusal modelle kullanın.

1. $\hat\beta_1$ için standart hatayı bulun.
2. $t_{3, 0.025} = 3.182$ ile $\beta_1$ için $\%95$'lik bir güven aralığı bulun.
3. Günde 2 cm'lik bir büyüme verilerle tutarlı mıdır? $\beta_1 = 2$ için $t$ istatistiğini hesaplayın.
:::

::: exercise exr:ols-line-hat-values {level=2}
1. Sabit terimli bir doğru için $h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}}$ olduğunu gösterin.
2. $x = 0, 1, 2, 3, 4$ tasarımının şapka değerlerini bulun ve toplamlarının 2 olduğunu kontrol edin.
3. Sabit terim sütunu olan her tasarım için $h_{ii} \ge \frac1n$ olduğunu gösterin.
:::

::: exercise exr:ols-compute {level=2 compute=true}
`examples/P2/regress` paketini kullanın.

1. @ex:ols-ill-conditioned içindeki tasarımı `Poly` ile kurun, $\mathbf{y} = X\mathbf{1}$ alın ve `Fit` ile `NormalEquations` kestirimlerini gerçek $\mathbf{1}$ ile karşılaştırın.
2. $x$'in kuvvetleri yerine $t = \frac{x - \bar x}{s_x}$ değerinin kuvvetleriyle, ve yeni $X_t$ tasarımı için $\mathbf{y} = X_t\mathbf{1}$ ile tekrarlayın.
3. $\sigma = 0.1$ olan normal gürültü ekleyin ve sabit bir tohum kullanın. 1 ile 6 arasındaki dereceler için `LOOCV` ile `BruteLOOCV` sonuçlarını karşılaştırın. Hangi derecenin CV değeri en küçüktür?
:::

::: exercise exr:ols-delete-one-sm {level=3}
Bu alıştırma @lem:ols-delete-one sonucunu ikinci bir yolla ispatlar. $A = X^{\mathsf T}X$ olsun.

1. Sherman-Morrison formülünü gösterin: $A$ tersinir ve $1 - \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x} \ne 0$ ise $(A - \mathbf{x}\mathbf{x}^{\mathsf T})^{-1} = A^{-1} + \frac{A^{-1}\mathbf{x}\mathbf{x}^{\mathsf T}A^{-1}}{1 - \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$.
2. Lemmanın ilk formülünü elde etmek için $\hat{\boldsymbol{\beta}}_{(i)} = (A - \mathbf{x}_i\mathbf{x}_i^{\mathsf T})^{-1}(X^{\mathsf T}\mathbf{Y} - \mathbf{x}_iY_i)$ eşitliğini kullanın.
3. @thm:ols-loocv-shortcut sonucunu çıkarın.
:::

::: exercise exr:ols-inference-rotation {level=3}
Bu alıştırma @thm:ols-normal-inference sonucunu bir dönmeyle ispatlar. $X = Q_1R$ olsun ve $Q_1$'i bir ortogonal matris olan $Q = [Q_1 \ Q_2]$ matrisine tamamlayın. Hataların normal olduğunu varsayın ve $\mathbf{W} = Q^{\mathsf T}\mathbf{Y}$ alın.

1. $\mathbf{W}$'nin elemanlarının bağımsız ve varyansı $\sigma^2$ olan normal değişkenler olduğunu gösterin ve ortalamalarını bulun.
2. $\hat{\boldsymbol{\beta}} = R^{-1}Q_1^{\mathsf T}\mathbf{Y}$ ve $\operatorname{RSS} = \lVert Q_2^{\mathsf T}\mathbf{Y}\rVert^2$ olduğunu gösterin.
3. Teoremin 1'den 3'e kadar olan maddelerini çıkarın.
:::

::: exercise exr:ols-indicator-t {level=3}
Büyüklükleri $n_1$ ve $n_2$ olan iki grup, sabit terim sütunu ve 2. grubun göstergesini alın.

1. $\hat\beta_0 = \bar y_1$ ve $\hat\beta_1 = \bar y_2 - \bar y_1$ olduğunu gösterin.
2. $s^2$ değerinin birleştirilmiş varyans $\frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}$ olduğunu gösterin.
3. $t_1$ değerinin iki örneklem $t$ istatistiği $\frac{\bar y_2 - \bar y_1}{s\sqrt{1/n_1 + 1/n_2}}$ olduğunu gösterin. @ex:ols-indicator ile kontrol edin.
:::

::: exercise exr:ols-ridge-svd {level=3}
$X = UDV^{\mathsf T}$, $d_1 \ge \dots \ge d_p > 0$ olan ince bir tekil değer ayrışımı olsun.

1. $\hat{\boldsymbol{\beta}}_\lambda$ kestiriminin, $\begin{bmatrix} X \\ \sqrt\lambda I \end{bmatrix}$ tasarımı ve $(\mathbf{Y}, \mathbf{0})$ yanıtı için en küçük kareler kestirimi olduğunu gösterin.
2. Ridge uyum değerleri, $S_\lambda = X(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}$ olmak üzere $S_\lambda\mathbf{Y}$ ile verilir. $\operatorname{tr} S_\lambda = \sum_j \frac{d_j^2}{d_j^2 + \lambda}$ olduğunu gösterin ve $\lambda \to 0$ ile $\lambda \to \infty$ için limitlerini bulun.
:::

::: exercise exr:ols-add-column {level=3}
$X_1$ bir tasarım matrisi ve $X_2 = [X_1 \ \mathbf{z}]$ bir sütun fazla olan bir tasarım matrisi olsun.

1. En küçük kareler tanımından $\operatorname{RSS}_2 \le \operatorname{RSS}_1$ olduğunu gösterin.
2. Eşitliğin ancak ve ancak $X_1$'in artık vektörü, $\mathbf{z}$'nin $C(X_1)$'e ortogonal olan kısmına ortogonal ise sağlandığını gösterin.
3. Bir sütun eklendiğinde $R^2$ değerinin hiçbir zaman düşmediğini çıkarın. $\bar R^2$ düşebilir mi?
:::

::: exercise exr:ols-legendre {level=4 source=legendre1805}
Adrien-Marie Legendre en küçük kareler yöntemini 1805'te, kuyruklu yıldızların yörüngeleri üzerine bir kitabın ekinde yayımladı [@legendre1805]. Aritmetik ortalamanın ve ağırlık merkezinin özel hâller olduğunu belirtti. 1809'da Carl Friedrich Gauss yönteme olasılıksal bir gerekçe verdi ve onu 1795'ten beri kullandığını söyledi [@gauss1809; @stigler1981].

1. $y_i = \mu + \varepsilon_i$ modelinde $\mu$'nün en küçük kareler kestiriminin $\bar y$ olduğunu gösterin.
2. $\mathbb{R}^3$ içindeki $\mathbf{p}_1, \dots, \mathbf{p}_n$ noktaları için $\sum_i \lVert\mathbf{p}_i - \mathbf{c}\rVert^2$ ifadesini en küçük yapan $\mathbf{c}$ noktasının bu noktaların ağırlık merkezi olduğunu gösterin.
3. Normal doğrusal model altında $\boldsymbol{\beta}$'nın en çok olabilirlik kestiricisinin (@def:mle-mle) en küçük kareler kestiricisi olduğunu gösterin. $\sigma^2$'nin en çok olabilirlik kestiricisini bulun ve $s^2$ ile karşılaştırın.
:::

::: exercise exr:ols-galton {level=4 source=galton1886}
Galton şunu buldu: “yavrunun boy sapması, ortalama olarak, orta ebeveynin boy sapmasının üçte ikisidir” [@galton1886]. Orta ebeveyn, iki ebeveynin boylarının ortalamasıdır. Babanın, annenin ve çocuğun aynı $\sigma$ standart sapmasına sahip olduğunu, ebeveynlerin bağımsız olduğunu ve çocuğun her ebeveynle $\rho$ korelasyonuna sahip olduğunu varsayın.

1. Çocuğun orta ebeveyne regresyonunun eğiminin $2\rho$ olduğunu gösterin. Hangi $\rho$ Galton'un üçte ikisini verir?
2. Orta ebeveynin çocuğa regresyonunun eğimini bulun.
3. Çocuğun orta ebeveynle korelasyonunu bulun. Bu, $\rho$'dan büyük müdür?
:::

::: exercise exr:ols-cook {level=4 source=cook1977}
R. Dennis Cook ölçüsünü $\boldsymbol{\beta}$ için güven elipsoitleri üzerine kurdu [@cook1977]. Normal doğrusal modeli varsayın.

1. $F \sim F(p, n - p)$ için $P(F > F_{p, n-p, \alpha}) = \alpha$ olmak üzere, $\{\mathbf{b} : (\mathbf{b} - \hat{\boldsymbol{\beta}})^{\mathsf T}X^{\mathsf T}X(\mathbf{b} - \hat{\boldsymbol{\beta}}) \le p s^2 F_{p, n-p, \alpha}\}$ kümesinin $1 - \alpha$ düzeyinde bir güven kümesi olduğunu gösterin. @thm:ols-normal-inference sonucunu kullanın.
2. $\hat{\boldsymbol{\beta}}_{(i)}$ noktasının ancak ve ancak $D_i = F_{p, n-p, \alpha}$ ise $1 - \alpha$ düzeyindeki elipsoidin sınırında olduğunu gösterin.
3. Yay için $F_{2, 3, 0.5} = 0.881$ değerini alın. Hangi noktalar $\hat{\boldsymbol{\beta}}$ değerini $\%50$'lik elipsoidin dışına çıkarır?
:::

## Konuşalım

- Daha uzun uyuyan çocuklar daha iyi not alıyor. Uykunun yardımcı olduğuna inanmadan önce hangi sütunları eklerdiniz?
- Ridge regresyonu daha küçük bir hata kareler ortalaması için yansızlıktan vazgeçer. Yanlı bir kestiriciyi ne zaman kabul edersiniz, ne zaman etmezsiniz?
- Bir meslektaşınız bir polinomun derecesini çapraz doğrulamayla seçiyor ve sonra seçilen uyumun güven aralıklarını bildiriyor. Ona @pit:ols-select-then-test uyarısını açıklayın ve daha iyi bir plan önerin.
