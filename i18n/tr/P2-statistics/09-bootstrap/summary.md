---
title: Özet
source: content/P2-statistics/09-bootstrap/summary.md
source_hash: "71f0d25e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İstatistiksel bir fonksiyonel, bir $F$ dağılımını bir sayıya eşler (@def:boot-functional). Yerine koyma ilkesi $T(F)$'yi, aynı fonksiyonelin ampirik dağılım fonksiyonu üzerindeki değeri olan $T(F_n)$ ile kestirir (@def:boot-plug-in). Yerine koyma varyansının yanlılığı $-\frac{\sigma^2}{n}$'dir (@prop:boot-plug-in-variance).
- Bootstrap, bir istatistiğin örnekleme dağılımında $F$ yerine $F_n$ kullanır. Bir bootstrap örneklemi, veriden geri koyarak yapılan $n$ çekilişten oluşur. Bootstrap dağılımı ise veri verildiğinde $\hat\theta^*$'nın dağılımıdır (@def:boot-bootstrap-law). Birbirinden farklı $\binom{2n-1}{n}$ yeniden örneklem vardır (@thm:boot-distinct-resamples).
- $B$ yeniden örneklem, bootstrap dağılımına yaklaşır. Cevap iki hata taşır: $F_n \ne F$ olmasından gelen istatistiksel hata ve $\frac{1}{\sqrt B}$ gibi azalan Monte Carlo hatası (@prop:boot-mc-error).
- Bootstrap standart hatası, kopyaların standart sapmasıdır (@def:boot-standard-error). Ortanca ve korelasyon için de işe yarar (@ex:boot-sleep-median, @ex:boot-correlation). Bunun için yaklaşık 200 yeniden örneklem yeter. Bir aralık için 1000 ile 2000 yeniden örneklem gerekir.
- Yüzdelik aralık, kopyaların kantillerini okur (@def:boot-percentile, @alg:boot-percentile). Temel aralık bu kantilleri $\hat\theta$ etrafında yansıtır. Bootstrap-t aralığı ise studentlaştırılmış bir hatanın bootstrap'ini alır (@def:boot-bootstrap-t, @alg:boot-t). Yüzdelik aralıklar monoton dönüşümlere uyar (@prop:boot-percentile-invariance). Hepsi küçük örneklemlerde başarısız olabilir (@pit:boot-small-n).
- Ortalamanın bootstrap'i tutarlıdır: dağılımı gerçek örnekleme dağılımına düzgün biçimde yaklaşır (@thm:boot-mean-consistent). Düzgün bir örneklemin maksimumu için her $n$'de başarısız olur, çünkü yeniden örneklem en büyük değeri yaklaşık 0.632 olasılıkla korur (@thm:boot-max-fails).
- Parametrik bootstrap, uydurulmuş bir modelden çekiliş yapar (@def:boot-parametric). Modelin bütün varsayımlarını devralır (@pit:boot-parametric-model).
- Jackknife, birer gözlemi dışarıda bırakan $n$ kestirimi kullanır (@def:boot-jackknife, @alg:boot-jackknife). $\frac1n$ mertebesindeki bir yanlılığı giderir (@thm:boot-jackknife-bias), ortalama için $\frac{s^2}{n}$ verir (@prop:boot-jackknife-mean) ve ortanca için başarısız olur (@prop:boot-jackknife-median).
- Bir bootstrap testi, hipotezi sağlayan bir dağılımdan yeniden örnekleme yapar (@pit:boot-null-resampling). Kopyalar değiştirilebilir olduğunda Monte Carlo p-değeri $\frac{1 + \#\{b : T_b^* \ge t\}}{B + 1}$, tam düzeyli bir test verir (@prop:boot-test-level).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P^{*}$ | veriden yeniden örnekleme altındaki olasılık, veri verildiğinde; $E^{*}$ ve $\operatorname{Var}^{*}$ onun ortalaması ve varyansıdır | @sec:boot-idea |
| $\hat{\theta}^{*}$ | bir bootstrap örnekleminden hesaplanan istatistik; $\hat\theta_b^*$, $b$ numaralı yeniden örneklemden gelen kopyadır | @sec:boot-idea |
| $\operatorname{se}_{\mathrm{boot}}$ | ideal bootstrap standart hatası, bootstrap dağılımının standart sapması | @sec:boot-standard-error |
| $\hat{\theta}_{(i)}$ | $x_i$ değeri olmadan hesaplanan kestirim; $\hat\theta_{(\cdot)}$, birer gözlemi dışarıda bırakan $n$ kestirimin ortalamasıdır | @sec:boot-jackknife |
