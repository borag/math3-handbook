---
title: Çözümler
source: content/P2-statistics/10-least-squares-regression/solutions.md
source_hash: "77b53f81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ols-line
1. $\bar x = 1$, $\bar y = 2$, $S_{xx} = 2$ ve $S_{xy} = 1$, bu yüzden eğim $0.5$, sabit terim $2 - 0.5 = 1.5$ ve doğru $y = 1.5 + 0.5x$'tir.
2. Oğlun, oğulların ortalamasının $0.5 \cdot 14 = 7$ cm üstünde olacağı öngörülür.
3. Sabit terim $\bar y - \hat\beta_1\bar x$'tir, bu yüzden doğru $\bar x$ noktasında $\bar y$ değerini alır.
:::

::: answer chk:ols-model
1. Satırlar $(1, -1, 1)$, $(1, 0, 0)$, $(1, 1, 1)$ ve $(1, 2, 4)$'tür. Rank 3'tür, çünkü birbirinden farklı üç $x$ değeri bir ikinci dereceden polinomu belirler.
2. Uyum değerleri grup ortalamalarıdır: 5, 5, 5, 8, 8, 8.
3. Birincisi değildir, çünkü $\beta_1$'e göre doğrusal değildir. İkincisi doğrusaldır; regresörü $e^{x_i}$'dir.
:::

::: answer chk:ols-estimator
1. $X^{\mathsf T}X = \begin{bmatrix} 5 & 15 \\ 15 & 55 \end{bmatrix}$ ve $X^{\mathsf T}\mathbf{y} = (20, 69)$. Tersi $\frac{1}{50}\begin{bmatrix} 55 & -15 \\ -15 & 5 \end{bmatrix}$ ve $\hat{\boldsymbol{\beta}} = \frac{1}{50}(1100 - 1035, -300 + 345) = (1.3, 0.9)$'dur.
2. $(I - H)^2 = I - 2H + H^2 = I - H$, çünkü $H^2 = H$.
3. $\operatorname{tr} H = 4$, bu yüzden şapka değerlerinin ortalaması $\frac{4}{20} = 0.2$'dir.
:::

::: answer chk:ols-moments
1. $\hat\beta_0 = \bar Y$ ve varyansı $\frac{\sigma^2}{n}$'dir; $s^2$ ise örneklem varyansıdır.
2. 0 kg'da beş, 10 kg'da beş yük; bu $S_{xx} = 250$ değerini en büyük yapar. Bu tasarım, yanıtın aradaki bölgede doğrusal olup olmadığını kontrol edemez.
3. $x$ noktasındaki uyum değerinin varyansı $\sigma^2\big(\frac1n + \frac{(x - \bar x)^2}{S_{xx}}\big)$'dir ve $\bar x = 5.5$ noktasında en küçüktür.
:::

::: answer chk:ols-inference
1. $t_2 = \frac{1.8}{0.6} = 3$ ve serbestlik derecesi $25 - 3 = 22$'dir.
2. $\sigma^2(1 + q_0)$ varyansı, yeni hatanın varyansını uyum değerinin $\sigma^2q_0$ varyansına ekler.
3. Madde 2 ve madde 4, $s^2 = \frac{\operatorname{RSS}}{n - p}$ değerini kullanır. $p = n$ olduğunda uyum her noktadan geçer, $\operatorname{RSS} = 0$ olur ve $\sigma^2$'yi kestirmek için hiçbir şey kalmaz.
:::

::: answer chk:ols-diagnostics
1. $\frac{2p}{n} = 0.2$ ve $0.45 > 0.2$, bu yüzden evet.
2. $D_i = \frac{4}{2} \cdot \frac{0.5}{0.5} = 2$.
3. Bir doğru için $R^2 = r^2$'dir ve korelasyon $x$ ile $y$ bakımından simetriktir.
:::

::: answer chk:ols-ridge
1. $\frac{1}{1 - 0.9} = 10$.
2. $\lambda \to \infty$ iken $\mathbf{0}$'a, $\lambda \to 0$ iken $\hat{\boldsymbol{\beta}}$'ya yakınsar.
3. $\frac{d_j^2}{d_j^2 + \lambda} = \frac{0.01}{1.01} \approx 0.0099$ çarpanıyla: bu bileşen neredeyse yok olur.
:::

::: answer chk:ols-model-choice
1. $\bar R^2 = 1 - 0.40 \cdot \frac{39}{35} = 0.554$.
2. $\frac{0.3}{1 - 0.9} = 3$.
3. $0 \le h_{ii} < 1$ olduğundan her $\frac{e_i^2}{(1 - h_{ii})^2}$ terimi en az $e_i^2$'dir.
:::

::: answer chk:ols-computing
1. Normal denklemlerle 16 basamağın yaklaşık 12'si kaybolur, çünkü $\kappa(X^{\mathsf T}X) = 10^{12}$'dir; QR ile yaklaşık 6'sı kaybolur.
2. $X^{\mathsf T}X = VD^2V^{\mathsf T}$, bu yüzden tekil değerleri $d_j^2$'dir ve en büyüğün en küçüğe oranı kareye yükselir.
3. $\sum_i h_{ii}$, $Q_1$'in elemanlarının kareleri toplamıdır; bu da $\operatorname{tr}(Q_1^{\mathsf T}Q_1) = \operatorname{tr} I_p = p$'dir.
:::

## Alıştırmalar

::: solution exr:ols-five-points
1. $\bar x = 2$, $\bar y = 5$, $S_{xx} = 10$ ve $S_{xy} = 17$, bu yüzden $\hat\beta_1 = 1.7$, $\hat\beta_0 = 5 - 3.4 = 1.6$ ve doğru $y = 1.6 + 1.7x$'tir.
2. Uyum değerleri $1.6, 3.3, 5.0, 6.7, 8.4$, artıklar $0.4, -0.3, 0, -0.7, 0.6$'dır. Toplamları 0'dır ve $\sum_i x_ie_i = 0 - 0.3 + 0 - 2.1 + 2.4 = 0$'dır.
3. $\operatorname{RSS} = 0.16 + 0.09 + 0 + 0.49 + 0.36 = 1.10$ ve $s^2 = \frac{1.10}{3} = 0.367$'dir.
:::

::: solution exr:ols-design
1. Satırlar iki kez $(1, 0, 0)$, iki kez $(1, 1, 0)$ ve iki kez $(1, 0, 1)$'dir. Rank 3'tür.
2. Satırlar $(1, 1, 0, 0)$, $(1, 0, 1, 0)$ ve $(1, 0, 0, 1)$'dir ve her biri iki kez yer alır. Üç gösterge sütunu toplanınca birinci sütunu verir, bu yüzden rank 4 değil, 3'tür.
3. $(1, 2, 3, 4, 5, 6)$ tek sütunu; rank 1'dir.

Model 2'de @pit:ols-dummy-trap içindeki kukla değişken tuzağı vardır ve kestirim tek değildir.
:::

::: solution exr:ols-r-squared
1. $\operatorname{TSS} = 9 + 4 + 0 + 1 + 16 = 30$ ve $R^2 = 1 - \frac{1.1}{30} = 0.963$. Ayrıca $r = \frac{17}{\sqrt{10 \cdot 30}} = 0.981$ ve $r^2 = 0.963$'tür.
2. $\bar R^2 = 1 - \frac{1.1/3}{30/4} = 0.951$.
3. $R^2 = 1 - \frac{0.457}{30} = 0.985$ ve $\bar R^2 = 1 - \frac{0.457/2}{30/4} = 0.970$. İkinci ölçü de artar, bu yüzden eğriyi tercih eder. Beş noktayla bu zayıf bir kanıttır.
:::

::: solution exr:ols-hat-projection
1. $(X^{\mathsf T}X)^{-1}$ simetriktir, bu yüzden $H^{\mathsf T} = H$. $H^2 = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}X(X^{\mathsf T}X)^{-1}X^{\mathsf T} = H$ ve $HX = X$ aynı biçimde bulunur. $\operatorname{tr} H = \operatorname{tr}\big((X^{\mathsf T}X)^{-1}X^{\mathsf T}X\big) = \operatorname{tr} I_p = p$.
2. $(I - H)^{\mathsf T} = I - H$, $(I - H)^2 = I - 2H + H^2 = I - H$ ve $\operatorname{tr}(I - H) = n - p$.
3. $X^{\mathsf T}\mathbf{e} = X^{\mathsf T}(I - H)\mathbf{Y} = (X - HX)^{\mathsf T}\mathbf{Y} = \mathbf{0}$. Sabit terim sütunu varsa artıkların toplamı 0'dır.
:::

::: solution exr:ols-covariance
1. $\operatorname{Cov}(\hat{\boldsymbol{\beta}}, \mathbf{e}) = (X^{\mathsf T}X)^{-1}X^{\mathsf T}(\sigma^2I)(I - H) = \sigma^2(X^{\mathsf T}X)^{-1}(X - HX)^{\mathsf T} = 0$.
2. Bir doğru için $(X^{\mathsf T}X)^{-1} = \frac{1}{nS_{xx}}\begin{bmatrix} \sum x_i^2 & -\sum x_i \\ -\sum x_i & n \end{bmatrix}$ ve $(1, 2)$ elemanının $\sigma^2$ ile çarpımı $-\frac{\bar x\sigma^2}{S_{xx}}$'dir.
3. Ancak ve ancak $\bar x = 0$ ise. @fig:ols-sampling içinde $\bar x = 5.5 > 0$'dır: doğrular $x = 5.5$ yakınındaki bir noktanın etrafında döner, bu yüzden daha dik bir doğru $x = 0$ eksenini daha aşağıda keser.
:::

::: solution exr:ols-rss-mean
1. $\mathbf{Y}^{\mathsf T}A\mathbf{Y} = \operatorname{tr}(A\mathbf{Y}\mathbf{Y}^{\mathsf T})$ ve $E\,\mathbf{Y}\mathbf{Y}^{\mathsf T} = \Sigma + \boldsymbol{\mu}\boldsymbol{\mu}^{\mathsf T}$.
2. $A = I - H$, $\Sigma = \sigma^2I$ ve $\boldsymbol{\mu} = X\boldsymbol{\beta}$ alın. O zaman $\operatorname{tr}(A\Sigma) = (n - p)\sigma^2$ ve $(I - H)X\boldsymbol{\beta} = \mathbf{0}$'dır.
3. Hayır. Karekök kesin içbükeydir, bu yüzden $s$ sabit değilse $E s < \sqrt{E s^2} = \sigma$'dır.
:::

::: solution exr:ols-slope-interval
1. $s = \sqrt{0.367} = 0.606$ ve $\operatorname{se}_1 = \frac{s}{\sqrt{S_{xx}}} = \frac{0.606}{\sqrt{10}} = 0.192$.
2. $1.7 \pm 3.182 \cdot 0.192 = 1.7 \pm 0.61$, yani $[1.09, 2.31]$.
3. $t = \frac{1.7 - 2}{0.192} = -1.57$ ve $|t| < 3.182$. 2 değeri aralığın içindedir, bu yüzden veriyle uyumludur.
:::

::: solution exr:ols-line-hat-values
1. @exr:ols-covariance içindeki ters matrisle $h_{ii} = \frac{\sum_j x_j^2 - 2x_i\sum_j x_j + nx_i^2}{nS_{xx}}$. Formülü elde etmek için $\sum_j x_j^2 = S_{xx} + n\bar x^2$ yazın.
2. $h_{ii} = 0.2 + \frac{(x_i - 2)^2}{10}$ formülü $0.6, 0.3, 0.2, 0.3, 0.6$ değerlerini verir; toplam 2'dir.
3. $C(X)$, $\mathbf{1}$'i içerir, bu yüzden $H - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$, $C(X)$'in $\mathbf{1}$'e ortogonal kısmı üzerine ortogonal izdüşümdür. Köşegen elemanları $h_{ii} - \frac1n$ uzunlukların karesidir, bu yüzden en az 0'dır.
:::

::: hint exr:ols-compute
1. `Fit` için yaklaşık $10^{-6}$, `NormalEquations` için 1'in üstünde bir göreli hata bekleyin; bu, @ex:ols-ill-conditioned içindeki gibidir.
2. $\kappa = 14.7$ olduğundan iki yöntem de yaklaşık 14 doğru basamak verir.
3. İki CV sütunu yuvarlama hatası dışında aynıdır. Bizim denemelerimizde en küçük CV genellikle gerçek derece olan 4'te değil, 3. derecededir: $[10, 11]$ üzerinde bir üçüncü dereceden polinom $x^4$ ile $0.008$ içinde uyuşur ve bu, gürültünün çok altındadır.
:::

::: solution exr:ols-delete-one-sm
1. $A - \mathbf{x}\mathbf{x}^{\mathsf T}$ matrisini sağ tarafla çarpın ve $\mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}$'in bir sayı olduğunu kullanın.
2. $h = \mathbf{x}_i^{\mathsf T}A^{-1}\mathbf{x}_i$ olsun ve $X^{\mathsf T}\mathbf{Y} = A\hat{\boldsymbol{\beta}}$ eşitliğini kullanın. Çarpım $\hat{\boldsymbol{\beta}} - A^{-1}\mathbf{x}_iY_i + \frac{A^{-1}\mathbf{x}_i(\hat Y_i - hY_i)}{1 - h} = \hat{\boldsymbol{\beta}} - \frac{A^{-1}\mathbf{x}_i(Y_i - \hat Y_i)}{1 - h}$ olur.
3. $\mathbf{x}_i^{\mathsf T}$ ile çarpın: $Y_i - \hat y_{(i)} = e_i + \frac{h_{ii}e_i}{1 - h_{ii}} = \frac{e_i}{1 - h_{ii}}$. Karesini alın, toplayın ve $n$'ye bölün.
:::

::: solution exr:ols-inference-rotation
1. @thm:sdist-mvn-affine gereğince $\mathbf{W} \sim \mathcal{N}_n(Q^{\mathsf T}X\boldsymbol{\beta}, \sigma^2Q^{\mathsf T}Q) = \mathcal{N}_n(Q^{\mathsf T}X\boldsymbol{\beta}, \sigma^2I)$. $Q_1^{\mathsf T}X = R$ ve $Q_2^{\mathsf T}X = 0$ olduğundan ortalamalar önce $R\boldsymbol{\beta}$, sonra $n - p$ tane sıfırdır.
2. $X^{\mathsf T}X = R^{\mathsf T}R$ ve $X^{\mathsf T}\mathbf{Y} = R^{\mathsf T}Q_1^{\mathsf T}\mathbf{Y}$. Ayrıca $H = Q_1Q_1^{\mathsf T}$, bu yüzden $I - H = Q_2Q_2^{\mathsf T}$ ve $\lVert(I - H)\mathbf{Y}\rVert = \lVert Q_2^{\mathsf T}\mathbf{Y}\rVert$.
3. $\hat{\boldsymbol{\beta}}$, $\mathbf{W}$'nin ilk $p$ elemanına, $\operatorname{RSS}$ ise son $n - p$ elemanına bağlıdır; bunlar bağımsızdır. $\frac{\operatorname{RSS}}{\sigma^2}$, $n - p$ tane standart normal değişkenin karelerinin toplamıdır.
:::

::: solution exr:ols-indicator-t
1. $n = n_1 + n_2$ olsun. $X^{\mathsf T}X = \begin{bmatrix} n & n_2 \\ n_2 & n_2 \end{bmatrix}$ ve $X^{\mathsf T}\mathbf{y} = (\sum_i y_i, \sum_{\text{grup 2}} y_i)$. Çözmek sonucu verir.
2. Uyum değerleri grup ortalamalarıdır, bu yüzden $\operatorname{RSS} = (n_1 - 1)s_1^2 + (n_2 - 1)s_2^2$ ve serbestlik derecesi $n - 2$'dir.
3. $(X^{\mathsf T}X)^{-1}$ matrisinin $(2, 2)$ elemanı $\frac{n}{n_1n_2} = \frac{1}{n_1} + \frac{1}{n_2}$'dir. @ex:ols-indicator içinde $s = 1$ ve $t_1 = \frac{3}{\sqrt{2/3}} = 3.67$'dir.
:::

::: solution exr:ols-ridge-svd
1. Yığılmış tasarımın Gram matrisi $X^{\mathsf T}X + \lambda I$'dır ve yanıtla çarpımı $X^{\mathsf T}\mathbf{Y}$'dir.
2. $S_\lambda = UD(D^2 + \lambda I)^{-1}DU^{\mathsf T}$ ve $\operatorname{tr}(UMU^{\mathsf T}) = \operatorname{tr} M$. Limitler $p$ ve 0'dır: iz, etkin parametre sayısını sayar.
:::

::: solution exr:ols-add-column
1. Her $X_1\mathbf{b}$, $X_2(\mathbf{b}, 0)$'a eşittir, bu yüzden daha büyük küme üzerindeki minimum daha büyük değildir.
2. $\tilde{\mathbf{z}} = (I - H_1)\mathbf{z} \ne \mathbf{0}$ olsun. O zaman $C(X_2)$, $C(X_1)$ ile ona ortogonal olan $\tilde{\mathbf{z}}$ doğrusunun toplamıdır ve $\operatorname{RSS}_2 = \operatorname{RSS}_1 - \frac{(\mathbf{e}_1^{\mathsf T}\tilde{\mathbf{z}})^2}{\lVert\tilde{\mathbf{z}}\rVert^2}$.
3. $R^2 = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}}$ azalmaz. $\bar R^2$ azalabilir, çünkü $\frac{n - 1}{n - p}$ çarpanı $p$ ile büyür.
:::

::: solution exr:ols-legendre
1. $\sum_i(y_i - \mu)^2$ ifadesinin türevi $-2\sum_i(y_i - \mu)$'dür ve $\bar y$ noktasında 0'dır.
2. $\mathbf{c}$ yönündeki gradyan $-2\sum_i(\mathbf{p}_i - \mathbf{c})$'dir ve noktaların ortalamasında $\mathbf{0}$'dır.
3. $\ell(\boldsymbol{\beta}, \sigma^2) = -\frac n2\ln(2\pi\sigma^2) - \frac{\lVert\mathbf{y} - X\boldsymbol{\beta}\rVert^2}{2\sigma^2}$. Her $\sigma^2$ için $\hat{\boldsymbol{\beta}}$'da en büyüktür. Sonra $\hat\sigma^2 = \frac{\operatorname{RSS}}{n} = \frac{n - p}{n}s^2$ olur ve bu aşağı yönde yanlıdır.
:::

::: solution exr:ols-galton
1. $P$ ebeveyn ortalaması, $C$ çocuk olsun. $\operatorname{Var} P = \frac{\sigma^2}{2}$ ve $\operatorname{Cov}(C, P) = \rho\sigma^2$, bu yüzden eğim $2\rho$'dur ve $\rho = \frac13$ için $\frac23$ bulunur.
2. $\frac{\operatorname{Cov}(C, P)}{\operatorname{Var} C} = \rho = \frac13$.
3. $\frac{\rho\sigma^2}{\sigma \cdot \sigma/\sqrt2} = \sqrt2\rho \approx 0.47$ ve bu $\rho$'dan büyüktür: iki ebeveynin ortalaması, tek ebeveynden daha iyi öngörür.
:::

::: solution exr:ols-cook
1. @thm:ols-normal-inference içindeki madde 1 ve @thm:sdist-projection-chi-squared gereğince $\frac{1}{\sigma^2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}) \sim \chi^2(p)$. Madde 2 ve madde 3 gereğince bu ifade $\frac{(n - p)s^2}{\sigma^2} \sim \chi^2(n - p)$'den bağımsızdır. Oranları, $\frac{n - p}{p}$ ile ölçeklenince $F(p, n - p)$ dağılımına sahiptir.
2. $D_i$, eşitsizliğin sol tarafının $\mathbf{b} = \hat{\boldsymbol{\beta}}_{(i)}$ noktasındaki değerinin $ps^2$'ye bölünmüş hâlidir.
3. Hiçbiri: en büyük $D_i$ değeri $0.39 < 0.881$'dir.
:::
