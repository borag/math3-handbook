---
title: Özet
source: content/P2-statistics/04-maximum-likelihood/summary.md
source_hash: "a80967ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Olabilirlik fonksiyonu, gözlenen verinin olasılığının ya da yoğunluğunun parametrenin fonksiyonu olarak yazılmış hâlidir. Log-olabilirlik ise onun logaritmasıdır (@def:mle-likelihood). Yalnızca olabilirlik oranlarının bir anlamı vardır ve olabilirlik, $\theta$'nın yoğunluğu değildir (@pit:mle-not-probability).
- En çok olabilirlik kestiricisi olabilirliği en büyük yapar (@def:mle-mle). Bir sınırda olabilir (@ex:mle-uniform), var olmayabilir (@pit:mle-may-not-exist) ve parametrenin her fonksiyonuyla yer değiştirir (@prop:mle-invariance). Üstel ailede yeterli istatistiğin ortalamasını eşitleyen değerdir (@prop:mle-expfam).
- Skor, log-olabilirliğin türevidir ve gerçek değerde ortalaması 0'dır (@def:mle-score, @prop:mle-score-mean-zero). Fisher bilgisi onun varyansıdır ve ortalama eğriliğe eşittir (@def:mle-fisher-information, @thm:mle-information-identity). Bağımsız gözlemler üzerinde toplanır (@prop:mle-information-additive).
- $\frac{g'(\theta)^2}{nI(\theta)}$ Cramér-Rao alt sınırı, düzenli bir modelde her yansız kestiricinin varyansını sınırlar (@thm:mle-cramer-rao). Bu sınıra ulaşan kestirici etkindir ve bu, üstel aileyi zorunlu kılar (@def:mle-efficient, @cor:mle-efficiency). Düzenlilik koşulları olmadan sınır geçersiz olabilir (@pit:mle-cr-regularity).
- Kullback-Leibler ıraksaması negatif değildir ve yalnızca eşit dağılımlar için 0'dır (@def:mle-kl, @thm:mle-gibbs). Ortalama log-olabilirlik, tepe noktası gerçek değerde olan bir fonksiyona yakınsar. Böylece en çok olabilirlik kestiricisi tutarlıdır: sonlu bir parametre uzayı için (@prop:mle-consistency-finite) ve içbükey bir log-olabilirlik için (@thm:mle-consistency).
- Düzenli bir modelde $\sqrt n(\hat\theta_n - \theta_0)$ ifadesi $\mathcal N(0, \frac{1}{I(\theta_0)})$ dağılımına yakınsar (@def:mle-asymptotic-normal, @thm:mle-asymptotic-normal). Normal limit, kuyruklarda zayıf olabilir (@pit:mle-asymptotic-tails).
- Newton yöntemi ve Fisher skorlama yöntemi, bir formül olmadığında en çok olabilirlik kestiricisini hesaplar (@alg:mle-newton). Üstel ailede ikisi aynı sonucu verir (@prop:mle-fisher-scoring). Skorun bir kökü, global olmayan bir yerel maksimum olabilir (@ex:mle-cauchy, @pit:mle-local-maximum).
- Standart hata $\frac{1}{\sqrt{I_n(\hat\theta)}}$ ya da $\frac{1}{\sqrt{J_n(\hat\theta)}}$ ile verilir. Burada $J_n$ gözlenen bilgidir (@def:mle-observed-information). Profil olabilirlik, bozucu parametreleri ele alır ve olabilirliğin çarpıklığını izleyen aralıklar verir (@def:mle-profile).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L_n(\theta)$ | $n$ büyüklüğündeki bir örneklemin olabilirliği; verinin ortak yoğunluğu ya da kütle fonksiyonu, parametrenin fonksiyonu olarak | @sec:mle-likelihood |
| $\ell_n(\theta)$ | $n$ büyüklüğündeki bir örneklemin log-olabilirliği; olabilirliğin logaritması | @sec:mle-likelihood |
| $S_n(\theta)$ | $n$ büyüklüğündeki bir örneklemin skoru; log-olabilirliğin parametreye göre türevi | @sec:mle-information |
| $I(\theta)$ | tek bir gözlemin Fisher bilgisi; skorunun varyansı | @sec:mle-information |
| $I_n(\theta)$ | $n$ büyüklüğündeki bir örneklemin Fisher bilgisi; tek gözlemin bilgisinin $n$ katı | @sec:mle-information |
| $D(f \,\|\, g)$ | bir $g$ yoğunluğunun ya da kütle fonksiyonunun $f$'den Kullback-Leibler ıraksaması | @sec:mle-consistency |
| $J_n(\theta)$ | $n$ büyüklüğündeki bir örneklemin gözlenen bilgisi; log-olabilirliğin ikinci türevinin eksilisi | @sec:mle-standard-errors |
| $\ell_p(\psi)$ | tek bir parametrenin profil log-olabilirliği; diğer parametreler üzerinden en büyük log-olabilirlik | @sec:mle-standard-errors |
