---
title: Model seçimi
source: content/P2-statistics/10-least-squares-regression/08-ols-model-choice.md
source_hash: "683b0db7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Daha büyük bir model eldeki veriye her zaman daha iyi uyar. $n - 1$ dereceli bir polinom $n$ noktanın hepsinden geçer ve hiç artığı kalmaz. Ama bir model yeni veri içindir ve eski verinin gürültüsünü izleyen bir model yeni veriyi kötü öngörür. Bu kısım, yeni veri olmadan bu hatayı ölçer.

## Eğitim hatası düşer

$X$'e bir sütun eklemek sütun uzayını büyütür ve daha büyük bir uzaya yapılan izdüşüm $\mathbf{Y}$'ye en az o kadar yakındır. Bu yüzden bir sütun eklendiğinde RSS hiçbir zaman artmaz (@exr:ols-add-column) ve $R^2$ hiçbir zaman azalmaz. Ortalama kare artık $\frac{\operatorname{RSS}}{n}$ eğitim hatası olarak adlandırılır ve bir modelin büyüklüğü için zayıf bir kılavuzdur.

@fig:ols-overfit, $\sin(\pi x)$ eğrisinden alınan ve standart sapması $0.3$ olan gürültü içeren 15 simüle edilmiş noktayı gösterir. Noktalara 0 ile 9 arasındaki derecelerde polinomlar uydurulmuştur. Eğitim hatası, 0. derecede $0.48$ iken 9. derecede $0.011$'e düşer. 9. dereceden polinom tek tek noktaları izlemek için kıvrılır ve noktaların arasında eğriden çok uzağa savrulur. Gürültüyü bu biçimde izlemeye aşırı uyum (overfitting) denir.

::: figure fig:ols-overfit {fig=p2-ols-overfit width=0.8}
$y = \sin(\pi x) + 0.3z$ ile üretilmiş on beş simüle edilmiş nokta. (a) 1, 3 ve 9. dereceden en küçük kareler polinomları. (b) Dereceye göre eğitim hatası $\frac{\operatorname{RSS}}{n}$ ve birini dışarıda bırakan hata CV. Eğitim hatası düşer; CV en küçük değerini 3. derecede alır.
:::

## Düzeltilmiş R kare

Bir düzeltme, her kareler toplamını kendi serbestlik derecesine böler. Şu niceliğe **düzeltilmiş R kare** (adjusted R squared) denir:
$$ \bar R^2 = 1 - \frac{\operatorname{RSS}/(n - p)}{\operatorname{TSS}/(n - 1)} = 1 - (1 - R^2)\frac{n - 1}{n - p} . $$
Pay, model doğru olduğunda $\sigma^2$'nin yansız kestiricisi olan $s^2$'dir. Payda ise $Y_i$'lerin örneklem varyansıdır. Yeni bir sütun, $\bar R^2$'yi yalnızca $s^2$'yi düşürürse yükseltir. @fig:ols-overfit içindeki veri için $\bar R^2$, 1. derecede $0.744$, 3. derecede $0.937$'dir. Ama 8. derecede $0.948$'e ulaşır, yani burada aşırı uyuma karşı koruma sağlamaz. Bir model tek tek noktaları izleyebildiğinde $\frac{n-1}{n-p}$ cezası fazla zayıftır.

## Birini dışarıda bırakan çapraz doğrulama

Bir modeli yeni veride test etmenin doğrudan bir yolu, verinin bir kısmını ayırmaktır. Bir noktayı dışarıda bırakın, modeli kalan $n - 1$ noktaya uydurun ve dışarıda bırakılan noktayı öngörün. Bunu her nokta için yapın.

::: definition def:ols-loocv (Birini dışarıda bırakan çapraz doğrulama)
$\hat y_{(i)} = \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}_{(i)}$, $i$ numaralı gözlem olmadan yapılan uyumun $Y_i$ için öngörüsü olsun. Modelin birini dışarıda bırakan **çapraz doğrulama** (cross-validation) hatası şudur:
$$ \operatorname{CV} = \frac1n\sum_{i=1}^n \big(Y_i - \hat y_{(i)}\big)^2 . $$
:::

::: lean def:ols-loocv
:::

Her öngörü hatası dürüsttür: $i$ noktası kendi öngörüsüne katılmamıştır. Mervyn Stone 1974'te çapraz doğrulamayı hem bir öngörücü seçmek hem de onu değerlendirmek için inceledi [@stone1974]. Tanım $n$ uyum ister, ama en küçük kareler için tek bir uyum yeter.

::: theorem thm:ols-loocv-shortcut (Birini dışarıda bırakan çapraz doğrulama için kısayol)
Tek satırı atılmış her tasarım matrisinin rankı hâlâ $p$ ise şu eşitlikler geçerlidir:
$$ Y_i - \hat y_{(i)} = \frac{e_i}{1 - h_{ii}} , \qquad \operatorname{CV} = \frac1n\sum_{i=1}^n \Big(\frac{e_i}{1 - h_{ii}}\Big)^2 . $$
:::

::: proof
İlk formül, @lem:ols-delete-one içindeki ikinci eşitliktir. Karesini alın, $i$ üzerinden toplayın ve $n$'ye bölün.
:::

::: lean thm:ols-loocv-shortcut
:::

Kısayol, çapraz doğrulamanın aşırı uyumu nasıl cezalandırdığını gösterir. Şapka değeri büyük olan bir noktada artık $e_i$ küçüktür, çünkü uyum o noktayı izler. $\frac{1}{1 - h_{ii}}$ çarpanı bunu geri alır. Yüksek dereceli bir polinomda uçlardaki şapka değerleri 1'e yaklaşır. @fig:ols-overfit içinde en büyük şapka değeri 3. derecede $0.55$, 9. derecede $0.999$'dur.

::: algorithm alg:ols-loocv (Kısayolla birini dışarıda bırakan çapraz doğrulama)
Girdi: rankı $p$ olan bir $X$ tasarım matrisi ve bir $\mathbf{y}$ yanıtı. Çıktı: CV hatası.

1. $X = Q_1R$ ayrışımını Householder QR ile bulun (@alg:ols-qr) ve $R\hat{\boldsymbol{\beta}} = Q_1^{\mathsf T}\mathbf{y}$ sistemini çözün.
2. $e_i = y_i - \mathbf{x}_i^{\mathsf T}\hat{\boldsymbol{\beta}}$ artıklarını ve $Q_1$ satırlarının uzunluklarının karesi olan $h_{ii}$ şapka değerlerini hesaplayın.
3. $\frac1n\sum_i \big(\frac{e_i}{1 - h_{ii}}\big)^2$ değerini döndürün.
:::

`examples/P2/regress` paketinde `Fit` ilk iki adımı yapar, uydurulmuş modelin `LOOCV` metodu de üçüncüyü yapar:

```go file=examples/P2/regress/regress.go region=loocv
sum := 0.0
for i, e := range m.Resid {
    d := e / (1 - m.Hat[i]) // the error of the fit without point i
    sum += d * d
}
return sum / float64(m.N)
```

Paketin bir testi bunu, modeli $n$ kez yeniden uyduran `BruteLOOCV` ile karşılaştırır.

::: example ex:ols-spring-cv (Yay için çapraz doğrulama)
Yay için artıklar $-0.2, -0.1, 1.0, -0.9, 0.2$ ve şapka değerleri $0.6, 0.3, 0.2, 0.3, 0.6$'dır. Her nokta dışarıda bırakıldığında öngörü hataları $-0.5, -0.143, 1.25, -1.286, 0.5$ olur ve $\operatorname{CV} = 0.747$ bulunur. Eğitim hatası $\frac{1.9}{5} = 0.38$'dir, yani yaklaşık yarısı kadardır. Uç noktaların artıkları küçük ama öngörü hataları büyüktür, çünkü doğru onları izler.
:::

@fig:ols-overfit içinde CV en küçük değeri olan $0.045$'e 3. derecede düşer ve 9. derecede $0.87$'ye çıkar. Düzenli olarak yükselmez: 8. derecede $0.107$'dir. Bu, CV'nin kendisinin de gürültülü bir kestirim olduğunu hatırlatır. Çapraz doğrulama, ridge regresyonunun $\lambda$ değerini de seçer. Bunun için $H$ yerine $X(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}$ şapka matrisi kullanılır.

## Yeniden örnekleme

Hatalar normal olmadığında yeniden örnekleme, $\hat{\boldsymbol{\beta}}$'nın dağılımını veriden kestirir. Çiftlerin bootstrap'inde $(X, \mathbf{y})$'nin $n$ satırı geri koyarak rastgele çekilir, model yeniden uydurulur ve bu çok kez yinelenir. Yeniden uydurulan katsayıların yayılımı, standart hatalarını kestirir. Artıkların bootstrap'inde $X$ sabit tutulur ve $\hat{\mathbf{y}} + \mathbf{e}^*$ biçiminde yeni yanıtlar oluşturulur. Burada $\mathbf{e}^*$, artıklardan geri koyarak çekilen $n$ değerdir. İlk yöntem eşit olmayan varyanslara izin verir; ikincisi eşit varyans ister. Bölüm 9 bootstrap'i genel olarak ele alır.

::: pitfall pit:ols-select-then-test (Model seçildikten sonra aralıklar fazla kısa olur)
Bir modelin sütunlarını veriye bakarak seçtiğimizi düşünün. Sonra @sec:ols-inference içindeki aralıkları, model önceden sabitlenmiş gibi hesaplarsak aralıklar fazla kısa olur. Arama, katsayıları rastlantıyla büyük görünen sütunları zaten öne çıkarmıştır. Modelin nasıl seçildiğini bildirin ya da modeli, seçimde kullanılmayan veri üzerinde test edin.
:::

::: check chk:ols-model-choice
1. Bir modelde $n = 40$, $p = 5$ ve $R^2 = 0.60$ var. $\bar R^2$ değerini bulun.
2. Bir noktanın artığı $0.3$, şapka değeri $0.9$. Bu nokta dışarıda bırakıldığında öngörü hatası nedir?
3. CV neden her zaman en az $\frac{\operatorname{RSS}}{n}$ eğitim hatası kadardır?
:::
