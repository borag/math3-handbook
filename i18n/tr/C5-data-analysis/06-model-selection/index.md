---
title: "Model seçimi ve çapraz doğrulama"
source: content/C5-data-analysis/06-model-selection/index.md
source_hash: "b4f5b9cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Beygir gücünün hangi polinomu bir otomobilin yakıt ekonomisini en iyi öngörür? Burada 50 otomobile polinomlar uyduruyor ve her uyumu öteki 342 otomobil üzerinde ölçüyoruz (@fig:msel-opening). 50 otomobil üzerindeki hata her dereceyle birlikte düşer. Yeni otomobiller üzerindeki hata 2. derecede en küçüktür, sonra hızla büyür.

::: figure fig:msel-opening {fig=c5-msel-opening width=0.85}
Yakıt ekonomisinin beygir gücüne göre 1 ile 12 arası dereceli polinom uyumlarının eğitim hatası ve test hatası, 10'un kuvvetlerinden oluşan bir ölçekte. Uyumlar 50 eğitim otomobilini kullanır ve öteki 342 otomobil üzerinde ölçülür. Test hatası 2. derecede en küçüktür, 19.1'dir; 8. derecede 5268'e, 12. derecede $6.6 \cdot 10^{8}$'e ulaşır.
:::

Demek ki eldeki veri üzerinde en iyi olan uyum en iyi model değildir. Bu bölüm test hatasını gürültüye, yanlılığa ve varyansa ayırır ve onu eğitim verisinden üç yolla kestirir: eğitim hatasına eklenen bir cezayla, çapraz doğrulamayla ve bootstrap ile. Ayrıca, model kestirimden önce seçildiğinde dürüst bir kestirimin nasıl dürüst olmaktan çıktığını gösterir.

Programlar `examples/C5/selection/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- eğitim hatasını test hatasından ayırt etmek ve ikisinin karmaşıklığa karşı grafiğinde aşırı uyumu görmek;
- test hatasının bir noktadaki yanlılık-varyans ayrışımını ispatlamak ve terimlerini doğrusal düzleştiriciler ve en yakın komşular için hesaplamak;
- eğitim hatasının iyimserliğinin bir kovaryanslar toplamı olduğunu ispatlamak ve Mallows'un $C_p$ ölçütünü, AIC'yi ve BIC'yi kullanmak;
- k-katlı çapraz doğrulamayı, cezalı en küçük kareler için birini dışarıda bırakma kısayolunu ve genelleştirilmiş çapraz doğrulamayı hesaplamak;
- bir ağırlığı çapraz doğrulamayla ve bir standart hata kuralıyla seçmek ve her seçimi katların içinde tutmak;
- bir öngörü hatasını bootstrap ile kestirmek ve yalın bootstrap kestiriminin neden fazla küçük olduğunu söylemek.

## Ön koşullar

P2'den [[mean-squared-error|hata kareler ortalaması]] ve onun varyans ile yanlılığın karesine ayrılması (@thm:pest-bias-variance) gerekir. Ayrıca [[maximum-likelihood-estimator|en çok olabilirlik kestiricisi]] (@def:mle-mle), onun asimptotik dağılımı (@thm:mle-asymptotic-normal) ve [[kullback-leibler-divergence|Kullback-Leibler ıraksaması]] (@def:mle-kl) gerekir. P2 ayrıca [[hat-matrix|şapka matrisini]], birini dışarıda bırakan [[cross-validation|çapraz doğrulamayı]] ve onun kısayolunu (@def:ols-loocv, @thm:ols-loocv-shortcut), [[ridge-regression|ridge regresyonunu]] (@def:ols-ridge) ve [[bootstrap-sample|bootstrap örneklemini]] (@def:boot-bootstrap-law) verir. A1'den [[trace|iz]] gerekir. Bölüm 2'den otomobiller ve polinom [[basis-expansion|taban açılımı]] (@def:linm-basis-expansion, @sec:linm-basis) gerekir. Bölüm 4'ten şaraplar, [[effective-degrees-of-freedom|etkin serbestlik derecesi]] (@def:rgl-effective-df, @thm:rgl-effective-df) ve [[lasso|lasso]] yolu (@alg:rgl-lasso-cd) gerekir.
