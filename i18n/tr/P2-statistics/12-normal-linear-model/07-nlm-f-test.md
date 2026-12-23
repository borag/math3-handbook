---
title: Doğrusal hipotezin F testi
source: content/P2-statistics/12-normal-linear-model/07-nlm-f-test.md
source_hash: "7d2a4a2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün açılışındaki her soru aynı biçimdedir: katsayıların bazı doğrusal bileşimleri sıfırdır. Bu kısım böyle soruları tek bir hipotez olarak yazar, Cochran teoremiyle $F$ istatistiğinin kesin dağılımını bulur ve $F$ testinin olabilirlik oranı testi olduğunu gösterir.

## Doğrusal hipotezler

::: definition def:nlm-linear-hypothesis (Genel doğrusal hipotez)
Normal doğrusal modelde $C$, rankı $q$ olan ve $1 \le q \le p$ koşulunu sağlayan, bilinen bir $q \times p$ matrisi olsun. $H_0 : C\boldsymbol{\beta} = \mathbf{0}$ hipotezine $q$ kısıtlı bir **genel doğrusal hipotez** (general linear hypothesis) denir.
:::

::: lean def:nlm-linear-hypothesis
:::

Üç durum çoğu kullanımı kapsar. $\beta_j = 0$ hipotezinde $q = 1$ ve $C = \mathbf{e}_j^{\mathsf T}$ olur. Sabit terim dışındaki bütün katsayıların sıfır olduğu hipotezde $q = p - 1$ olur. $k$ grup ortalamasının eşit olduğu $\mu_1 = \mu_2 = \dots = \mu_k$ hipotezinde $q = k - 1$ kısıt vardır: $\mu_1 - \mu_i = 0$. $\mathbf{d} \ne \mathbf{0}$ için $C\boldsymbol{\beta} = \mathbf{d}$ hipotezi bu biçime indirgenir: $C\boldsymbol{\beta}_0 = \mathbf{d}$ olacak şekilde bir $\boldsymbol{\beta}_0$ seçin ve $\mathbf{Y}$ yerine $\mathbf{Y} - X\boldsymbol{\beta}_0$ alın.

$H_0$ altında $X\boldsymbol{\beta}$ ortalaması, $X$'in $L$ sütun uzayının $L_0 = \{X\mathbf{b} : C\mathbf{b} = \mathbf{0}\}$ alt uzayında bulunur. $C$'nin sıfır uzayının boyutu $p - q$'dur ve $X$ birebir olduğu için $\dim L_0 = p - q$ olur. İndirgenmiş model yine bir doğrusal modeldir. Tasarım matrisinin $p - q$ sütunu $L_0$'ı gerer. $\operatorname{RSS}_0$, bu modelin artık kareler toplamı olsun; yani $C\mathbf{b} = \mathbf{0}$ olan $\mathbf{b}$ vektörleri üzerinde $\lVert\mathbf{y} - X\mathbf{b}\rVert^2$'nin en küçük değeridir.

## Teorem

$G = (X^{\mathsf T}X)^{-1}$ ve $M = CGC^{\mathsf T}$ yazalım. $M$, $q \times q$ boyutlu bir pozitif tanımlı matristir (@exr:nlm-m-positive).

::: theorem thm:nlm-f-test (Doğrusal hipotezin F testi)
Normal doğrusal modelde $H_0 : C\boldsymbol{\beta} = \mathbf{0}$, $q$ kısıtlı bir genel doğrusal hipotez olsun.

1. $\operatorname{RSS}_0 - \operatorname{RSS} = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}(C\hat{\boldsymbol{\beta}})$.
2. Aşağıdaki istatistik
$$ F = \frac{(\operatorname{RSS}_0 - \operatorname{RSS})/q}{\operatorname{RSS}/(n - p)} $$ {#eq:nlm-f}
$F(q, n - p, \lambda)$ dağılımına sahiptir. Burada merkezî olmama parametresi $\lambda = \frac{1}{\sigma^2}(C\boldsymbol{\beta})^{\mathsf T}M^{-1}(C\boldsymbol{\beta})$'dir.
3. $H_0$ altında $\lambda = 0$ ve $F \sim F(q, n - p)$ olur. $F > F_{q, n-p, \alpha}$ olduğunda $H_0$'ı reddeden testin düzeyi $\alpha$'dır ve gücü $\mathbb{P}(F(q, n - p, \lambda) > F_{q, n-p, \alpha})$'dır.
:::

::: proof
1. @eq:nlm-split gereğince $\lVert\mathbf{y} - X\mathbf{b}\rVert^2 = \operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \mathbf{b})$ olur. Bu yüzden son terimi $C\mathbf{b} = \mathbf{0}$ koşulu altında en küçük yaparız. $\tilde{\boldsymbol{\beta}} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$ olsun. O zaman $C\tilde{\boldsymbol{\beta}} = C\hat{\boldsymbol{\beta}} - MM^{-1}C\hat{\boldsymbol{\beta}} = \mathbf{0}$ olur. $C\mathbf{b} = \mathbf{0}$ olan herhangi bir $\mathbf{b}$ için $\hat{\boldsymbol{\beta}} - \mathbf{b} = (\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}}) + (\tilde{\boldsymbol{\beta}} - \mathbf{b})$ yazın. Çapraz terim şudur:
$$ (\tilde{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}G^{-1}GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = \big(C(\tilde{\boldsymbol{\beta}} - \mathbf{b})\big)^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = 0 , $$
Böylece en küçük değer $\mathbf{b} = \tilde{\boldsymbol{\beta}}$ noktasındadır ve değeri $(\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}}) = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}CGG^{-1}GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$ olur.
2. $P_0$ ve $H$, $L_0$ ve $L$ üzerine izdüşüm matrisleri olsun. O zaman $\operatorname{RSS} = \mathbf{Y}^{\mathsf T}(I - H)\mathbf{Y}$ ve $\operatorname{RSS}_0 - \operatorname{RSS} = \mathbf{Y}^{\mathsf T}(H - P_0)\mathbf{Y}$ olur. @eq:nlm-three-pieces ayrışımının rankları $p - q$, $q$ ve $n - p$'dir ve toplamları $n$ eder. @eq:nlm-cochran-noncentral gereğince iki form $\sigma^2$'ye bölündüğünde bağımsızdır. $(I - H)X\boldsymbol{\beta} = \mathbf{0}$ olduğu için $\frac{\operatorname{RSS}}{\sigma^2}$, $\chi^2(n - p)$ dağılımına sahiptir ve $\frac{\operatorname{RSS}_0 - \operatorname{RSS}}{\sigma^2} \sim \chi^2(q, \lambda)$ olur; burada $\lambda = \frac{1}{\sigma^2}\lVert(H - P_0)X\boldsymbol{\beta}\rVert^2$'dir. @def:nlm-noncentral-chi-squared gereğince $F \sim F(q, n - p, \lambda)$ olur. Son olarak $\lVert(H - P_0)X\boldsymbol{\beta}\rVert^2 = \lVert X\boldsymbol{\beta} - P_0X\boldsymbol{\beta}\rVert^2$, $\mathbf{y} = X\boldsymbol{\beta}$ verisi için madde 1'deki değerdir. Bu veride $\hat{\boldsymbol{\beta}} = \boldsymbol{\beta}$ ve $\operatorname{RSS} = 0$ olur. Dolayısıyla değer $(C\boldsymbol{\beta})^{\mathsf T}M^{-1}C\boldsymbol{\beta}$'ya eşittir.
3. $H_0$ altında $C\boldsymbol{\beta} = \mathbf{0}$ olduğundan $\lambda = 0$ olur. Gerisi madde 2'den çıkar.
:::

::: lean thm:nlm-f-test
:::

Madde 1 testi tek bir uyumdan hesaplar: pay, $C\hat{\boldsymbol{\beta}}$'nın $\mathbf{0}$'dan ne kadar uzak olduğunu kendi kovaryansı $\sigma^2 M$'nin metriğinde ölçer. Bu form Wald istatistiğidir. Madde 2 aynı sayıyı iki uyumun farkı olarak verir. @fig:nlm-opening resminde pay, dik kenarın karesi $\lVert\hat{\mathbf{y}} - \hat{\mathbf{y}}_0\rVert^2$'dir ve payda, artığın karesi $\lVert\mathbf{y} - \hat{\mathbf{y}}\rVert^2$'den gelir.

## Üç özel durum

::: corollary cor:nlm-t-test (Tek katsayı)
$H_0 : \beta_j = 0$ için @eq:nlm-f istatistiği $T_j^2$'ye eşittir. Burada $T_j = \frac{\hat\beta_j}{\operatorname{se}_j}$, @thm:ols-normal-inference içindeki $t$ istatistiğidir. $H_0$'ın $F$ testi ile iki yönlü $t$ testi aynı veri için reddeder.
:::

::: proof
$C = \mathbf{e}_j^{\mathsf T}$ ile $M = c_{jj}$ olur; bu, $G$'nin $(j, j)$ elemanıdır. @thm:nlm-f-test teoreminin madde 1'i $\operatorname{RSS}_0 - \operatorname{RSS} = \frac{\hat\beta_j^2}{c_{jj}}$ verir, dolayısıyla $F = \frac{\hat\beta_j^2}{s^2c_{jj}} = T_j^2$ olur. $F_{1, n-p, \alpha} = t_{n-p, \alpha/2}^2$ olduğundan (@prop:sdist-t-squared-f) ret bölgeleri aynıdır.
:::

::: lean cor:nlm-t-test
:::

::: corollary cor:nlm-anova-f (Genel F testi ve tek yönlü düzen)
1. $X$'in ilk sütunu $\mathbf{1}$ ise $\beta_2 = \dots = \beta_p = 0$ testinde $\operatorname{RSS}_0 = \operatorname{TSS}$ olur ve şu geçerlidir:
$$ F = \frac{(\operatorname{TSS} - \operatorname{RSS})/(p - 1)}{\operatorname{RSS}/(n - p)} = \frac{R^2/(p - 1)}{(1 - R^2)/(n - p)} \sim F(p - 1, n - p) \text{ şu hipotez altında: } H_0 . $$
2. @ex:nlm-one-way-cochran içindeki tek yönlü düzende, grup ortalamalarının eşitliği testi şu istatistiği kullanır:
$$ F = \frac{\sum_i n_i(\bar{Y}_i - \bar{Y})^2/(k - 1)}{\sum_{i,j}(Y_{ij} - \bar{Y}_i)^2/(n - k)} \sim F(k - 1, n - k, \lambda) , \qquad \lambda = \frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2 . $$
:::

::: proof
1. İndirgenmiş modelin tek sütunu $\mathbf{1}$'dir, uyumu $\bar y\mathbf{1}$'dir ve artık kareler toplamı $\operatorname{TSS}$'dir. Payı ve paydayı $\operatorname{TSS}$'ye bölün ve $R^2 = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}}$'yi kullanın.
2. İndirgenmiş model $L_0 = \operatorname{span}\{\mathbf{1}\}$'dir ve tam model grup gösterge sütunlarının gerdiği uzaydır. Bu yüzden $p = k$ ve $q = k - 1$ olur. Kareler toplamları ve merkezî olmama parametresi @ex:nlm-one-way-cochran içindekilerdir.
:::

::: lean cor:nlm-anova-f
:::

Madde 2, Bölüm 11'deki varyans analizinin [[f-test|F testidir]] (@thm:anova-f-null). Şimdi her alternatif altındaki dağılımıyla birlikte elimizdedir. @fig:nlm-cochran üç parçasını gösteriyor.

::: example ex:nlm-hooke (Yay Hooke yasasına uyuyor mu?)
Hooke yasası uzamanın yükle orantılı olduğunu söyler, yani doğru orijinden geçer: $H_0 : \beta_0 = 0$. @ex:nlm-spring-mle içindeki tam uyumda $\operatorname{RSS} = 1.9$'dur. $y = \beta_1 x$ indirgenmiş modelinin kestirimi $\frac{\sum x_iy_i}{\sum x_i^2} = \frac{69}{55}$'tir ve $\operatorname{RSS}_0 = \sum y_i^2 - \frac{69^2}{55} = 90 - 86.564 = 3.436$ olur. $q = 1$ ve $n - p = 3$ ile şu bulunur:
$$ F = \frac{3.436 - 1.9}{1.9/3} = 2.426 , $$
@cor:nlm-t-test sonucunun söylediği gibi $\sqrt{2.426} = 1.558 = \frac{1.3}{0.835}$, sabit terimin $t$ istatistiğidir. $p$-değeri $\mathbb{P}(F(1, 3) > 2.426) = 0.217$'dir ve $F_{1, 3, 0.05} = 10.13$'tür. Veriler Hooke yasasıyla uyumludur. $\beta_1 = 0$ genel testi $F = \frac{(10 - 1.9)/1}{1.9/3} = 12.79$ verir; $p$-değeri $0.037$'dir.
:::

## Güç

@thm:nlm-f-test teoreminin madde 2'si, hiçbir veri toplanmadan önce testin gücünü tasarımdan ve $\boldsymbol{\beta}$ ile $\sigma$ için varsayılan değerlerden verir. `linmodel` paketindeki `FPower` fonksiyonu, @prop:nlm-noncentral-mean içindeki Poisson serisiyle $\mathbb{P}(F(q, m, \lambda) > F_{q, m, \alpha})$ değerini hesaplar.

::: example ex:nlm-power (Üç grubun karşılaştırmasını planlamak)
Bir çalışma üç işlemi, her birinde 5 denekle karşılaştıracak. Planlayanlar $0$, $1.5$ ve $3$ grup ortalamalarını ve $\sigma = 2$ hata standart sapmasını bekler. @cor:nlm-anova-f gereğince $\lambda = \frac{5(1.5^2 + 0^2 + 1.5^2)}{4} = 5.625$ olur ve $0.05$ düzeyindeki test $F > F_{2, 12, 0.05} = 3.885$ olduğunda reddeder. Güç $\mathbb{P}(F(2, 12, 5.625) > 3.885) = 0.449$'dur. Grup başına 10 denekle $\lambda = 11.25$ ve güç $0.817$ olur. 20 denekle $\lambda = 22.5$ ve güç $0.990$ olur.
:::

Gücü $0.449$ olan bir test, gerçek bir farkı bulduğundan daha sık kaçırır. @fig:nlm-f-power nedenini gösteriyor: merkezî olmayan dağılım sağa kaymıştır ama büyük bölümü hâlâ kritik değerin altındadır.

::: figure fig:nlm-f-power {fig=p2-nlm-f-power width=1}
@ex:nlm-power tasarımı için $F(2, 12)$ ve $F(2, 12, 5.625)$ yoğunlukları. Gölgeli $F > 3.885$ bölgesinin olasılığı birinci dağılım altında $0.05$, ikinci dağılım altında $0.449$'dur.
:::

## F testi olabilirlik oranı testidir

::: proposition prop:nlm-f-lrt (F testi olabilirlik oranı testidir)
Normal doğrusal modelde $H_0 : C\boldsymbol{\beta} = \mathbf{0}$ hipotezinin [[likelihood-ratio-test|olabilirlik oranı]] $\Lambda$ (@def:hyt-lrt) şunu sağlar:
$$ \Lambda = \Big(\frac{\operatorname{RSS}}{\operatorname{RSS}_0}\Big)^{n/2} , \qquad F = \frac{n - p}{q}\big(\Lambda^{-2/n} - 1\big) . $$
Böylece $F$, $\Lambda$'nın azalan bir fonksiyonudur ve $\alpha$ düzeyindeki $F$ testi, $\alpha$ düzeyindeki olabilirlik oranı testidir.
:::

::: proof
@prop:nlm-mle gereğince tam modelin en büyük log-olabilirliği $-\frac n2(\ln(2\pi\frac{\operatorname{RSS}}{n}) + 1)$'dir. İndirgenmiş model, $L_0$ tasarımlı bir normal doğrusal modeldir; bu yüzden en büyük log-olabilirliği, $\operatorname{RSS}_0$ ile aynı ifadedir. Fark $\ln\Lambda = -\frac n2\ln\frac{\operatorname{RSS}_0}{\operatorname{RSS}}$ verir. Sonra $\Lambda^{-2/n} = \frac{\operatorname{RSS}_0}{\operatorname{RSS}}$ olur ve @eq:nlm-f gereğince $F = \frac{n - p}{q}(\frac{\operatorname{RSS}_0}{\operatorname{RSS}} - 1)$ bulunur.
:::

::: lean prop:nlm-f-lrt
:::

Bölüm 6, olabilirlik oranı testine yaklaşık bir ki-kare dağılımı vermek için [[wilks-theorem|Wilks teoremini]] kullandı. Normal doğrusal modelde dağılım kesindir. Büyük $n$ için $-2\ln\Lambda = n\ln(1 + \frac{qF}{n - p})$ değeri $qF$'ye yakındır ve $qF(q, n - p)$ dağılımı $\chi^2(q)$'ya yakındır, dolayısıyla iki cevap uyuşur.

## Hesaplama

`linmodel` paketindeki `FTest` fonksiyonu, iki modeli de @alg:ols-qr ile uydurur ve @eq:nlm-f değerini hesaplar; $p$-değerini eksik beta fonksiyonundan alır.

`WaldF` fonksiyonu aynı istatistiği, teoremin madde 1'ine göre tek bir uyumdan hesaplar; $M^{-1}$ yerine $M$'nin bir Cholesky çarpanını kullanır. Testler şunları kontrol eder: ikisi uyuşur, yay için $F = T_0^2$ olur ve $H_0$ altında simülasyonla üretilen 4000 $F$ değeri, Kolmogorov-Smirnov sınırı içinde $F(2, 12)$ dağılımını izler.

::: check chk:nlm-f-test
1. $n = 30$ ve $p = 5$ olan bir modelde $\operatorname{RSS} = 50$'dir. Son iki sütunu olmayan modelde $\operatorname{RSS}_0 = 62$'dir. $F$'yi ve serbestlik derecelerini bulun.
2. $\operatorname{RSS}_0 \ge \operatorname{RSS}$ neden her zaman geçerlidir?
3. @ex:nlm-power içinde grup büyüklüklerini iki katına çıkarmak $\lambda$'yı neden iki katına çıkarır?
:::
