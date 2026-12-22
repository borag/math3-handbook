---
title: Özet
source: content/P2-statistics/10-least-squares-regression/summary.md
source_hash: "1e3911d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- En küçük kareler doğrusu, dikey hataların karelerinin toplamını en küçük yapar. Eğimi $\frac{S_{xy}}{S_{xx}} = r\frac{s_y}{s_x}$ olduğu için, öngörülen $y$ değeri $x$'ten daha az standart sapma kadar hareket eder: regresyon etkisi (@eq:ols-line, @pit:ols-regression-fallacy).
- Doğrusal regresyon modeli $\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$ biçimindedir. Burada tasarım matrisi bilinir ve rankı $p$'dir, hatalar korelasyonsuzdur ve varyansları $\sigma^2$'dir (@def:ols-linear-model, @def:ols-design-matrix).
- En küçük kareler kestiricisi $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y}$ ifadesidir. Uyum değerleri $H\mathbf{Y}$, verinin sütun uzayı üzerine ortogonal izdüşümüdür (@thm:ols-estimator-formula, @prop:ols-hat-properties).
- $\hat{\boldsymbol{\beta}}$ yansızdır ve kovaryansı $\sigma^2(X^{\mathsf T}X)^{-1}$'dir. $s^2 = \frac{\operatorname{RSS}}{n - p}$ ise $\sigma^2$ için yansızdır (@thm:ols-moments, @prop:ols-rss-expectation).
- Hatalar normal olduğunda $\frac{\hat\beta_j - \beta_j}{\operatorname{se}_j}$ ifadesi $t(n - p)$ dağılımına sahiptir. Bu, katsayılar, ortalama yanıt ve yeni bir yanıt için aralıklar verir (@thm:ols-normal-inference, @prop:ols-mean-response, @prop:ols-prediction-interval). Aralıklar modeli varsayar (@pit:ols-extrapolation).
- Şapka değeri $h_{ii}$, $[0, 1]$ aralığındadır ve $i$ satırının diğer satırlardan ne kadar uzak olduğunu ölçer. Cook uzaklığı onu artıkla birleştirir ve noktayı sildiğimizde uyumun kayma miktarına eşittir (@def:ols-hat-value, @def:ols-cooks-distance, @lem:ols-delete-one).
- Neredeyse bağımlı sütunlar varyansları $\operatorname{VIF}_j = \frac{1}{1 - R_j^2}$ katına çıkarır (@prop:ols-vif). Ridge regresyonu kestirimi küçültür, yanlılık ekler ve uygun bir $\lambda$ için en küçük karelerden daha küçük bir hata kareler ortalamasına sahiptir (@def:ols-ridge, @thm:ols-ridge-mse).
- Sütun eklendikçe eğitim hatası her zaman düşer. Birini dışarıda bırakan çapraz doğrulama, tek bir uyum maliyetiyle, $\frac1n\sum_i\big(\frac{e_i}{1 - h_{ii}}\big)^2$ kestirme yoluyla öngörü hatasını kestirir (@def:ols-loocv, @thm:ols-loocv-shortcut).
- Uyumu normal denklemlerle değil, Householder QR ile hesaplayın, çünkü $\kappa(X^{\mathsf T}X) = \kappa(X)^2$ olur (@alg:ols-qr, @ex:ols-ill-conditioned).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_{xx}$ | $x$ değerlerinin ortalamasından sapmalarının kareleri toplamı | @sec:ols-line |
| $\hat{\boldsymbol{\beta}}$ | bir doğrusal regresyon modelinin katsayı vektörünün en küçük kareler kestiricisi | @sec:ols-estimator |
| $H$ | şapka matrisi $X(X^{\mathsf T} X)^{-1}X^{\mathsf T}$ | @sec:ols-estimator |
| $\operatorname{RSS}$ | artık kareler toplamı, artıkların kareleri toplamı | @sec:ols-estimator |
| $s^2$ | artık varyansı $\operatorname{RSS}/(n - p)$, hata varyansı için yansız bir kestirici | @sec:ols-moments |
| $h_{ii}$ | $i$ gözleminin şapka değeri, şapka matrisinin $(i, i)$ köşegen elemanı | @sec:ols-diagnostics |
| $r_i$ | $i$ gözleminin standartlaştırılmış artığı | @sec:ols-diagnostics |
| $\hat{\boldsymbol{\beta}}_{(i)}$ | $i$ gözlemi olmadan verilerden elde edilen en küçük kareler kestirimi | @sec:ols-diagnostics |
| $D_i$ | $i$ gözleminin Cook uzaklığı | @sec:ols-diagnostics |
| $\operatorname{TSS}$ | toplam kareler toplamı, yanıtların ortalamasından sapmalarının kareleri toplamı | @sec:ols-diagnostics |
| $R^2$ | belirlilik katsayısı $1 - \operatorname{RSS}/\operatorname{TSS}$ | @sec:ols-diagnostics |
| $\operatorname{VIF}_j$ | $j$ regresörünün varyans şişirme faktörü | @sec:ols-ridge |
| $\hat{\boldsymbol{\beta}}_\lambda$ | $\lambda$ cezalı ridge regresyonu kestiricisi | @sec:ols-ridge |
| $\bar R^2$ | düzeltilmiş R kare, $1 - \frac{\operatorname{RSS}/(n - p)}{\operatorname{TSS}/(n - 1)}$ | @sec:ols-model-choice |
| $\operatorname{CV}$ | bir modelin birini dışarıda bırakan çapraz doğrulama hatası | @sec:ols-model-choice |
