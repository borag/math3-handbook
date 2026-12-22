---
title: Özet
source: content/P2-statistics/05-interval-estimation/summary.md
source_hash: "05c0df81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Güven kümesi, $C(X)$ ile gösterilen rastgele bir kümedir. Kapsama olasılığı $\gamma(\theta)$, kümenin gerçek değeri içerme olasılığıdır (@def:cint-confidence-set, @def:cint-coverage). Düzey, yöntemin bir özelliğidir; veriler geldikten sonra parametre için bir olasılık değildir (@pit:cint-probability-of-mu).
- Pivot, verinin ve parametrenin bir fonksiyonudur ve dağılımı parametreye bağlı değildir. Kantilleri kesin aralıklar verir (@def:cint-pivot, @thm:cint-pivot-interval). Normal bir örneklemde $t$ aralığı $\mu$'yü, ki-kare aralığı $\sigma^2$'yi kapsar (@thm:cint-t-interval, @prop:cint-variance-interval). İkisi de normalliğe dayanır, en çok da varyans aralığı (@pit:cint-normality).
- Varyanslar eşitse iki bağımsız örneklem $\mu_1 - \mu_2$ için birleştirilmiş aralığı verir. Varyanslar farklı olabiliyorsa Welch aralığı kullanılır (@thm:cint-two-sample-t, @prop:cint-welch). Eşleştirilmiş veriler için ortalama fark için kurulan aralık gerekir (@prop:cint-paired, @pit:cint-paired-as-independent).
- Bir oran için Wald aralığı, $n$ büyük olsa bile zayıf kapsar (@pit:cint-wald-proportion). Wilson aralığı skor istatistiğini tersine çevirir ve düzeye yakın kapsar (@def:cint-wilson, @prop:cint-wilson-solves). Clopper-Pearson aralığı binom kuyruklarını tersine çevirir ve hiçbir zaman düzeyden az kapsamaz (@def:cint-clopper-pearson, @thm:cint-clopper-pearson-coverage). Kesin kapsama sonlu bir toplamdır (@alg:cint-coverage).
- Düzenli bir modelde en çok olabilirlik kestiricisi, asimptotik düzeyi $1 - \alpha$ olan $\hat\theta_n \pm z_{\alpha/2} / \sqrt{n I(\hat\theta_n)}$ Wald aralığını verir (@thm:cint-wald-asymptotic). Varyans dengeleyici dönüşüm, standart hatayı $\theta$'dan bağımsız yapar (@prop:cint-variance-stabilizing).
- Olabilirlik aralığı, $\ell_n(\theta) \ge \ell_n(\hat\theta_n) - \frac12 \chi^2_{1, \alpha}$ koşulunu sağlayan $\theta$ değerlerini tutar. Asimptotik düzeye sahiptir, olabilirliğin çarpıklığını izler ve her yeniden parametrizasyona uyar (@def:cint-likelihood-interval, @prop:cint-likelihood-asymptotic, @pit:cint-wald-boundary).
- Öngörü aralığı yeni bir gözlemi kapsar ve genişliği, ortalama için güven aralığının genişliğinin yaklaşık $\sqrt{n+1}$ katıdır (@def:cint-prediction-interval, @prop:cint-prediction, @pit:cint-prediction-normality). Bir aralığın genişliği, bir çalışmanın büyüklüğünü belirler (@prop:cint-sample-size).
- Her biri $1 - \alpha$ düzeyinde olan birkaç aralıktan en az birinin ıskalaması, $\alpha$'dan çok daha sık olabilir. Bonferroni kuralı, $k$ aralığın her biri için $1 - \frac\alpha k$ düzeyini kullanır (@prop:cint-bonferroni). Verilere bakıldıktan sonra seçilen aralıklar düzeylerini yitirir (@pit:cint-selected).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C(X)$ | bir güven kümesi, verilerden hesaplanan bir parametre değerleri kümesi | @sec:cint-meaning |
| $\gamma(\theta)$ | bir güven kümesinin $\theta$ parametre değerindeki kapsama olasılığı | @sec:cint-meaning |
| $t_{k, \alpha}$ | $k$ serbestlik dereceli $t$ dağılımının üst $\alpha$ noktası | @sec:cint-pivots |
| $\chi^2_{k, \alpha}$ | $k$ serbestlik dereceli ki-kare dağılımının üst $\alpha$ noktası | @sec:cint-pivots |
| $S_p^2$ | iki örneklemin birleştirilmiş varyansı | @sec:cint-two-samples |
| $F_{m, n, \alpha}$ | $m$ ve $n$ serbestlik dereceli $F$ dağılımının üst $\alpha$ noktası | @sec:cint-two-samples |
| $z_\alpha$ | standart normal dağılımın üst $\alpha$ noktası | @sec:cint-proportion |
| $J_n(\theta)$ | $n$ büyüklüğündeki bir örneklemin gözlenen bilgisi | @sec:cint-wald |
