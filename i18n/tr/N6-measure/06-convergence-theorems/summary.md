---
title: Özet
source: content/N6-measure/06-convergence-theorems/summary.md
source_hash: "c9f972ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kütle limitte üç yolla kaçabilir: bir tümsek kayarak uzaklaşır, bir iğne daha yüksek ve daha ince olur, bir plato yayılır (@sec:mct-escape). Böyle her dizinin $\sup_n |f_n|$ en küçük zarfının integrali $\infty$'dur.
- $0 \le f_1 \le f_2 \le \cdots$ dizisi $f$'ye yakınsıyorsa $\int f_n \to \int f$ olur (@thm:mct-monotone). Bu yüzden $g_k \ge 0$ fonksiyonlarından oluşan bir serinin terim terim integrali alınabilir (@prop:mct-series) ve $\nu(A) = \int_A g \, d\mu$ bir ölçüdür; bu ölçü için $\int f \, d\nu = \int f g \, d\mu$ geçerlidir (@prop:mct-density-measure).
- $f_n \ge 0$ için $\int \liminf_n f_n \le \liminf_n \int f_n$ olur: kütle limitte kaybolabilir ama hiçbir zaman yoktan var olmaz (@thm:mct-fatou).
- Hemen her yerde $f_n \to f$ ise ve $g$ integrallenebilir olmak üzere $|f_n| \le g$ ise $\int |f_n - f| \to 0$ ve $\int f_n \to \int f$ olur (@thm:mct-dominated). Sonlu bir ölçü uzayında sabit bir sınır yeterlidir (@cor:mct-bounded).
- İntegrallenebilir bir zarf varsa parametreli bir integral süreklidir (@thm:mct-parameter-continuity). Türev için bir zarf varsa integral işareti altında türev alabiliriz (@thm:mct-parameter-derivative). Böylece $t > 0$ için $\int_0^\infty e^{-tx} \frac{\sin x}{x} \, dx = \frac{\pi}{2} - \arctan t$ olur (@prop:mct-sinc-laplace) ve gama fonksiyonu türevlenebilirdir.
- $\sup_f \int_{\{|f| > M\}} |f| \to 0$ ise bir aileye düzgün integrallenebilir denir (@def:mct-uniformly-integrable). Sonlu bir ölçü uzayında düzgün integrallenebilirlik ve hemen her yerde yakınsaklık, zarf olmadan $\int |f_n - f| \to 0$ verir (@thm:mct-vitali).
- $\sum_k \int |g_k| < \infty$ olan bir serinin terim terim integrali alınabilir (@cor:mct-series-signed). Bu, $\int_0^1 x^{-x} \, dx = \sum_n n^{-n}$ eşitliğini (@prop:mct-sophomore, @alg:mct-sophomore) ve Borel ve Cantelli'nin birinci lemmasını (@prop:mct-borel-cantelli) verir.
- Beklenen değerler için bu üç teorem kuyruk formülünü, terimlerin her dağılımı için Wald özdeşliğini ve kesikli bir koşul için kule kuralını ispatlar (@sec:mct-link-p1).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $g \cdot \mu$ | $\mu$'ye göre yoğunluğu $g$ olan ölçü | @sec:mct-monotone |
| $\tau(M)$ | bir ailenin kuyruk fonksiyonu $\sup_{f \in \mathcal{F}} \int_{\{\lvert f \rvert > M\}} \lvert f \rvert \, d\mu$ | @sec:mct-uniform-integrability |
| $\varphi_M$ | bir sayının $\pm M$ düzeylerinde kesilmesi | @sec:mct-uniform-integrability |
