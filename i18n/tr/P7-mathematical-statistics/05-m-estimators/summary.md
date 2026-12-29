---
title: Özet
source: content/P7-mathematical-statistics/05-m-estimators/summary.md
source_hash: "05df8ded"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir M-kestirici $P_n m_\theta$'yı neredeyse olabildiğince büyük yapar, bir Z-kestirici ise $P_n \psi_\theta = 0$ denklemini çözer (@def:mzes-estimators). Hedefi, $P$ için aynı noktadır.
- Tutarlılık, düzgün yakınsaklıktan ve ayrılmış bir maksimumdan (@thm:mzes-argmax), kompakt bir kümeden ve yarı süreklilikten (@thm:mzes-wald) ya da dışbükeylikten (@thm:mzes-convex) çıkar.
- Klasik koşullar altında $\sqrt n \, (\hat\theta_n - \theta_0) \Rightarrow N(0, V^{-1} S V^{-\mathsf T})$ olur (@thm:mzes-asymptotic-normal). Bilgi koşullarını sağlayan doğru bir modelde $V = S = I$'dır (@cor:mzes-mle).
- Yanlış bir modelde en çok olabilirlik en yakın dağılımı kestirir ve sandviçi veri verir (@prop:mzes-sandwich-consistent).
- Hatası $1/\sqrt n$ mertebesinde olan bir başlangıçtan Newton yönteminin bir adımı, sıfırla aynı limit dağılımını verir (@thm:mzes-one-step).
- Dışbükey bir ölçütün her $x$'te türevi olması gerekmez (@thm:mzes-convex-normal). Kantiller ve mutlak hatalar buna örnektir.
- Tek bir yanlış değer ortalamayı bozabilir. Ortanca, MAD ve Huber'in kestirimi yanlış verilerin neredeyse yarısına dayanır (@prop:mzes-breakdown). Simetrik kirlenmelar üzerinden en büyük varyansı en küçük olan Huber kestiricisidir (@thm:mzes-huber-minimax).
- Yalnızca sonlu bir varyansla, ortalamaların ortancasının hatası, en az $1 - e^{-K/8}$ olasılıkla, en çok $2 \sigma \sqrt{K/n}$'dir (@thm:mzes-median-of-means).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P f$, $P_n f$, $G_n f$ | $P$ altında ortalama, veri üzerinden ortalama, ölçeklenmiş fark | @sec:mzes-definition |
| $m_\theta$, $\psi_\theta$, $\rho$ | ölçüt, kestirim fonksiyonu, kayıp | @sec:mzes-definition |
| $V$, $S$ | $-P \dot\psi_{\theta_0}$, $P \psi_{\theta_0} \psi_{\theta_0}^{\mathsf T}$ | @sec:mzes-normality |
| $\operatorname{IF}(x)$ | etki fonksiyonu | @sec:mzes-robustness |
| $\mathcal{P}_\varepsilon$ | kirlenme komşuluğu | @sec:mzes-huber |
| $K$ | blokların sayısı | @sec:mzes-heavy-tails |
