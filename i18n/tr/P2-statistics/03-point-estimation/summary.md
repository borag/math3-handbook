---
title: Özet
source: content/P2-statistics/03-point-estimation/summary.md
source_hash: "6ab29d24"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İstatistiksel model, veri için bir $\{P_\theta : \theta \in \Theta\}$ dağılımlar ailesidir (@def:pest-model). Farklı parametreler farklı dağılımlar veriyorsa model tanımlanabilirdir (@def:pest-identifiable). Bir kestirici hakkındaki her sonuç yalnızca model altında geçerlidir (@pit:pest-model-assumption).
- Kestirici, $g(\theta)$ değerini kestiren bir $T = t(X)$ istatistiğidir (@def:pest-estimator). Yanlılığı $E_\theta T - g(\theta)$ olur ve yanlılık her $\theta$ için 0 ise kestirici yansızdır (@def:pest-bias).
- Hata kareler ortalaması, varyans ile yanlılığın karesinin toplamıdır (@def:pest-mse, @thm:pest-bias-variance). Normal bir örneklemde yanlı $\hat\sigma_n^2$, yansız $S_n^2$'den daha iyidir (@prop:pest-s2-mse). Seri numaralarında maksimum, ortalamadan daha iyidir (@prop:pest-uniform-max). Formül olmadığında simülasyon iki hatayı da ölçer (@alg:pest-mse).
- Bir kestirici, her $P_\theta$ altında $g(\theta)$ değerine olasılıkta yakınsıyorsa tutarlıdır (@def:pest-consistent). 0'a yakınsayan bir hata kareler ortalaması bunun için yeterlidir (@prop:pest-mse-consistent) ve sürekli fonksiyonlar tutarlılığı korur (@lem:pest-continuous-map).
- Momentler yöntemi, modelin momentlerini örneklem momentleriyle eşitler (@def:pest-method-of-moments). Moment dönüşümünün sürekli bir tersi varsa yöntem güçlü tutarlıdır (@thm:pest-moments-consistent).
- Verinin bir istatistik verildiğindeki koşullu dağılımı $\theta$'ya bağlı değilse, bu istatistik yeterlidir (@def:pest-sufficient). Çarpanlara ayırma teoremi yeterli istatistikleri bulur (@thm:pest-factorization) ve üstel ailelerde toplamlar yeterli istatistiktir (@def:pest-exponential-family, @prop:pest-expfam-sufficient).
- Yeterli bir istatistiğe koşullamak yanlılığı korur ve hatayı artırmaz (@thm:pest-rao-blackwell). Tam ve yeterli bir istatistiğin yansız bir fonksiyonu, en küçük varyanslı yansız kestiricidir (@def:pest-complete, @thm:pest-lehmann-scheffe).
- Hata eğrileri kesişir, bu yüzden hiçbir kestirici her $\theta$ için en iyi değildir. Göreli etkinlik iki kestiriciyi hatalarına göre karşılaştırır ve ağır kuyruklarda ortanca, ortalamadan daha iyidir (@prop:pest-median-efficiency).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat{\theta}$ | $\theta$ parametresinin bir kestiricisi | @sec:pest-estimators |
| $b_T(\theta)$ | $T$ kestiricisinin $E_\theta T - g(\theta)$ yanlılığı | @sec:pest-estimators |
| $\operatorname{MSE}_T(\theta)$ | $T$ kestiricisinin $E_\theta (T - g(\theta))^2$ hata kareler ortalaması | @sec:pest-estimators |
