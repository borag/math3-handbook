---
title: "Özet"
source: content/C5-data-analysis/06-model-selection/summary.md
source_hash: "992db3e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir uyumun eğitim hatası kendi verisi üzerindeki ortalama kaybıdır (@def:msel-training-error), test hatası ise yeni bir çekiliş üzerindeki ortalama kaybıdır (@def:msel-test-error). 50 eğitim otomobili üzerinde polinomların eğitim hatası 25.4'ten 17.2'ye düşer. 342 otomobil üzerindeki test hatası 2. derecede en küçüktür, 19.1'dir ve sonra hızla büyür. Gürültüyü izleyen bir uyumda aşırı uyum vardır.
- Bir noktada beklenen test hatası, gürültü artı yanlılığın karesi artı varyanstır (@thm:msel-bias-variance). Doğrusal bir düzleştirici için iki terimin de kapalı biçimi vardır (@eq:msel-smoother-bv) ve k-en yakın komşu uyumunun varyansı $\sigma^2/k$'dir (@prop:msel-knn-bias-variance).
- Sabit bir tasarım için eğitim hatasının beklenen iyimserliği $\frac2n \sum_i \operatorname{Cov}(\hat y_i, y_i)$'dir (@thm:msel-optimism); doğrusal bir $\hat y = Sy$ düzleştiricisi için $2\sigma^2 \operatorname{tr}(S)/n$'dir (@prop:msel-smoother-optimism). Mallows'un Cp ölçütü bunu eğitim hatasına ekler (@def:msel-cp) ve örneklem içi hata için yansızdır (@thm:msel-cp-unbiased).
- AIC, $-2\ell(\hat\theta)$'ya $2p$ ekler ve beklenen Kullback-Leibler kaybını kestirir (@def:msel-aic, @thm:msel-aic). BIC, $p \log n$ ekler ve log marjinal olabilirliğe yaklaşır (@def:msel-bic). İç içe bir ailede BIC gerçek modeli 1'e yakınsayan bir olasılıkla bulur, AIC bulmaz (@thm:msel-bic-consistent). Otomobiller üzerinde AIC 7. dereceyi, BIC 2. dereceyi seçer.
- k-katlı çapraz doğrulama, her seferinde bir kat olmadan, $k$ kez uydurur (@def:msel-kfold, @alg:msel-kfold). Kuadratik cezalı en küçük kareler için birini dışarıda bırakan artık $(y_i - \hat y_i)/(1 - S_{ii})$'dir (@thm:msel-smoother-loocv, @alg:msel-loocv-smoother); en yakın komşular için böyle değildir. GCV her $S_{ii}$ yerine onların ortalamasını koyar (@def:msel-gcv, @alg:msel-gcv).
- Bir standart hata kuralı, en küçük çapraz doğrulama hatasına bir standart hata uzaklık içindeki en basit modeli seçer. Şaraplarda lasso için yedi ölçüm tutar ve test hatası 0.434'tür.
- Çapraz doğrulamadan önce bütün satırlarla yapılan seçimler onun kestirimini dürüst olmaktan çıkarır: 1000 öznitelikli saf gürültü üzerinde kestirim 0.010'a düşer, oysa gerçek hata 1/2'dir. İç içe çapraz doğrulama, seçimi de içeren bir işlemin hatasını kestirir. Zaman sırası ve gruplar, onlara uyan katlar gerektirir.
- Bir bootstrap örneklemi verilen bir satırı $1 - (1 - 1/n)^n \to 0.632$ olasılığıyla içerir (@prop:msel-bootstrap-distinct), bu yüzden öngörü hatasının yalın bootstrap kestirimi fazla küçüktür. Birini dışarıda bırakan bootstrap ve .632 kestiricisi onu düzeltir ve şaraplar üzerinde çapraz doğrulamayla uyuşur.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\overline{\operatorname{err}}$ | eğitim hatası | @sec:msel-opening |
| $\operatorname{Err}_{\mathcal T}$, $\operatorname{Err}$ | $\mathcal T$ eğitim verisi verildiğinde test hatası ve onun beklenen değeri | @sec:msel-opening |
| $N_k(x_0)$ | $x_0$'a en yakın $k$ tasarım noktası | @sec:msel-bias-variance |
| $\operatorname{Err}_{\text{in}}$ | örneklem içi hata | @sec:msel-optimism |
| $\omega$ | eğitim hatasının beklenen iyimserliği | @sec:msel-optimism |
| $S$ | $\hat y = Sy$ olan düzleştirme matrisi | @sec:msel-optimism |
| $C_p$ | Mallows'un Cp ölçütü | @sec:msel-optimism |
| $\operatorname{AIC}$, $\operatorname{BIC}$ | Akaike ve Bayes bilgi ölçütleri | @sec:msel-criteria |
| $\kappa(i)$ | $i$ satırının bulunduğu kat | @sec:msel-cv |
| $\operatorname{CV}$, $\operatorname{GCV}$ | çapraz doğrulama ve genelleştirilmiş çapraz doğrulama hataları | @sec:msel-cv |
| $\widehat{\operatorname{Err}}^{(1)}$, $\widehat{\operatorname{Err}}^{(.632)}$ | birini dışarıda bırakan bootstrap kestirimi ve .632 kestirimi | @sec:msel-bootstrap |
