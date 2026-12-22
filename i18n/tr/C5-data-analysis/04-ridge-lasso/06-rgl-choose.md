---
title: "Ağırlığı seçmek"
source: content/C5-data-analysis/04-ridge-lasso/06-rgl-choose.md
source_hash: "b500c5ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki yöntemin de verinin seçmesi gereken bir ağırlığı vardır. Bu kısım iki yol boyunca test hatalarını karşılaştırır ve karşılaştırmanın neyi gösterip neyi gösteremeyeceğini söyler.

## Yollar boyunca test hatası

@fig:rgl-test-error içindeki resim, ridge regresyonunun $k = -40, \dots, 120$ olmak üzere $10^{k/20}$ biçimindeki 161 ağırlıkta, lassonun ise @sec:rgl-coordinate kısmındaki 100 ağırlıkta @eq:rgl-test-error test hatasını verir.

::: figure fig:rgl-test-error {fig=c5-rgl-test-error width=1}
400 test şarabı üzerindeki test hatası, ağırlığa karşı, sağa doğru azalan logaritmik ölçeklerde. Solda: ridge regresyonu, en küçük değer $\lambda = 224$'te. Sağda: lasso, en küçük değer $\lambda = 0.0298$'de. Noktalı çizgiler en küçük karelerin 0.436 değerini gösterir.
:::

Ridge regresyonunun en küçük test hatası 0.430'dur ve $\operatorname{df}(\lambda) = 8.07$ olan $\lambda = 10^{2.35} = 224$ ağırlığındadır. Lassonun en küçük test hatası 0.432'dir ve $\lambda = 0.0298$ ağırlığındadır; orada altı katsayı sıfırdan farklıdır: uçucu asitlik, klorürler, toplam kükürt dioksit, pH, sülfatlar ve alkol. Attığı beş ölçüm, @fig:rgl-opening içinde çubukları 0'ı kesen beş ölçümün ta kendisidir. En küçük karelerin hatası 0.436, $\bar y$ öngörüsününki 0.635'tir.

## Karşılaştırma ne gösterir

Bu kazançlar gerçek mi? Her test şarabı için en küçük karelerin hatasının karesinden öteki yöntemin hatasının karesini çıkarın. 400 farkın ortalaması ridge regresyonu için, 0.0060 standart hatayla, 0.0062; lasso için, 0.0074 standart hatayla, 0.0037'dir. İki kazanç da 0'dan yaklaşık bir standart hata uzaklık içindedir. Test kümesi üç yöntemi birbirinden ayırt edemez.

Burada beklememiz gereken de budur. 1199 şarap ve orta düzeyde korelasyonlu on bir ölçümle en küçük karelerin varyansı küçüktür ve küçültmeyle kazanılacak az şey vardır. Küçültme, @sec:rgl-recovery kısmındaki gibi, sütun sayısı satır sayısına göre büyük olduğunda karşılığını verir. Lasso şaraplarda yine de bir şey sağlar: altı ölçümlü olup on bir ölçümlü model kadar iyi öngören bir model.

0.430 ve 0.432 hataları ayrıca gereğinden iyidir. Her biri birçok test hatasının en küçüğüdür, yani test kümesi üzerinde seçilmiş bir ağırlığın test hatasıdır. Dürüst bir işlem $\lambda$'yı yalnızca eğitim şaraplarıyla, örneğin [[cross-validation|çapraz doğrulama]] ile seçer ve sonra seçilen uyumu test kümesinde bir kez ölçer. Bölüm 6 çapraz doğrulamayı geliştirir. @exr:rgl-wine-seed seçimi başka bir ayırmayla yineler ve lasso o zaman on ölçüm tutar.

## Lassonun serbestlik derecesi

$y$'nin kovaryansı $\sigma^2 I$ olmak üzere, $y$'yi $\hat y$'ye dönüştüren herhangi bir uydurma kuralı için serbestlik derecesi $\sum_i \operatorname{Cov}(\hat y_i, y_i) / \sigma^2$'dir. Sabit bir şapka matrisi için $\hat y = H y$ ve toplam $\operatorname{tr} H$'dir; dolayısıyla ridge regresyonu için bu, @def:rgl-effective-df içindeki $\operatorname{df}(\lambda)$'dır. Lasso $y$'ye göre doğrusal değildir, çünkü aktif kümesi $y$'ye bağlıdır. Yine de H. Zou, T. Hastie ve R. Tibshirani, normal gürültü için, sıfırdan farklı katsayıların sayısının lassonun serbestlik derecesinin yansız bir kestirimi olduğunu gösterdi [@zou2007]. Demek ki sıfırdan farklı altı katsayısı olan lasso, onları seçmek için on bir ölçümün hepsi üzerinde arama yapmış olsa da, yaklaşık altı parametre harcar. Böyle bir kestirim, C. Mallows'un $C_p$ ölçütünün $\lambda$'yı test kümesi olmadan seçmesini sağlar. Bu ölçüt, eğitim hatasına parametreler için bir bedel ekler:
$$ C_p(\lambda) = \frac{1}{n} \lVert y - X\hat\beta_\lambda \rVert^2 + \frac{2\hat\sigma^2}{n} \operatorname{df}(\lambda) . $$
Lasso için buradaki $\operatorname{df}(\lambda)$, sıfırdan farklı katsayıların sayısıdır. Eğitim şaraplarında, en küçük karelerden gelen $\hat\sigma^2 = 0.416$ ile $C_p$, lasso için $\lambda = 0.00148$'i seçer; bu ağırlıkta sıfırdan farklı on katsayı vardır ve test hatası 0.436'dır. Ridge regresyonu için $\lambda = 10^{1.55} = 35.5$'i seçer; orada $\operatorname{df}(\lambda) = 10.2$ ve test hatası 0.433'tür. İki seçim de, eşleştirilmiş farkların düşündürdüğü gibi, en küçük karelere yakın kalır.

::: check chk:rgl-choose
1. Bir yol boyunca en küçük test hatası, seçilen uyumun hatasının neden iyimser bir kestirimidir?
2. Bir yöntem 400 test gözlemi üzerinde, 0.007 standart hatayla, hata kareler ortalamasında 0.004 kazanıyor. Daha iyi öngördüğünü bildirir miydiniz?
3. $\hat y = \bar y \mathbf{1}$ uyumunun serbestlik derecesi nedir?
:::
