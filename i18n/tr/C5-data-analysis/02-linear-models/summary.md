---
title: "Özet"
source: content/C5-data-analysis/02-linear-models/summary.md
source_hash: "2c8a7192"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- 392 otomobilin yakıt ekonomisinin ağırlığa göre en küçük kareler doğrusu, $x$ 1000 libre cinsinden olmak üzere, $\hat y = 46.217 - 7.647\, x$'tir ve $R^2 = 0.693$'tür. Artık vektörü sütun uzayına ortogonaldir.
- Yakın bir uyum için QR'nin hatası $u\,\kappa$ mertebesindedir; normal denklemler ise $\kappa$'nın karesini alır. Kaydırmalar arasında en küçük koşul sayısını merkezleme verir (@thm:linm-centring).
- Bir taban açılımı modeli $\beta$'ya göre doğrusal tutar. Ham kuvvetler, $\lvert x_i \rvert \ge m \ge 1$ için $\kappa_2 \ge m^d$, $[-1, 1]$ üzerinde ise $\kappa_2 \ge 2^{d-1}$ verir (@prop:linm-vandermonde).
- $K$ düğümlü $k$. dereceden spline'lar, boyutu $k + 1 + K$ olan bir uzay oluşturur (@prop:linm-spline-dimension). B-spline'lar bu uzayın yerel, negatif olmayan ve iyi koşullu bir tabanıdır.
- Nitel bir öngörücü modele göstergelerle girer ve bir etkileşim terimi eğimin düzeye göre farklı olmasını sağlar. Göstergeler varken uyum, her düzeyin ayrı doğrusudur (@prop:linm-interaction).
- Artık grafikleri otomobillerdeki bükülmeyi ve büyüyen yayılımı gösterir. Şapka değerleri ve Cook uzaklıkları, uyumu en çok çeken otomobilleri bulur.
- En küçük kareler tek bir kötü noktayla çöker, ortanca ise verinin yarısına direnir (@thm:linm-breakdown). Huber kaybı dışbükeydir ve türevi sınırlıdır (@prop:linm-huber-convex); IRLS, onun amaç fonksiyonunu her adımda düşürür (@thm:linm-irls-descent).
- $\rho_\tau$ kontrol kaybının minimum noktaları örneklem kantilleridir (@thm:linm-quantile-minimizer). Kantil regresyonu, $p$ noktadan geçen optimal bir uyumu olan bir doğrusal programdır (@thm:linm-quantile-lp).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\kappa_2(X)$ | tasarımın koşul sayısı | @sec:linm-computing |
| $B_{j,k}(x)$ | $t_j$ düğümünde başlayan $k$. dereceden B-spline | @sec:linm-basis |
| $\varepsilon^*$ | bir kestiricinin sonlu örneklem çöküş noktası | @sec:linm-robust |
| $\rho_c$ | eşiği $c$ olan Huber kaybı | @sec:linm-robust |
| $\psi_c$ | Huber kaybının türevi, $\max(-c, \min(c, r))$ | @sec:linm-robust |
| $w_i$ | yinelemeli yeniden ağırlıklandırılmış en küçük karelerin bir adımında $i$ gözleminin $\min(1, c/\lvert r_i \rvert)$ ağırlığı | @sec:linm-robust |
| $\rho_\tau$ | $\tau$ düzeyindeki kontrol kaybı | @sec:linm-quantile |
| $F_\tau$ | $\tau$ düzeyindeki kantil regresyonunun amaç fonksiyonu | @sec:linm-quantile |
