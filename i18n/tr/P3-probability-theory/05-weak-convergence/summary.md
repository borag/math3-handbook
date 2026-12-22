---
title: Özet
source: content/P3-probability-theory/05-weak-convergence/summary.md
source_hash: "ff5e5587"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir metrik uzay üzerindeki $\mu_n$ dağılımları, sınırlı ve sürekli her $f$ için $\int f \, d\mu_n \to \int f \, d\mu$ ise $\mu$'ye zayıf yakınsar; bu $\mu_n \Rightarrow \mu$ diye yazılır (@def:wconv-weak). Doğru üzerinde bu, dağılımda yakınsaklıktır: $F$'nin süreklilik noktalarında $F_n(x) \to F(x)$ (@prop:wconv-cdf). Standartlaştırılmış binom dağılımları, kafesler üzerinde olsalar da normal dağılıma yakınsar.
- Portmanteau teoremi (@thm:wconv-portmanteau) beş denk biçim verir: sınırlı sürekli fonksiyonlar, sınırlı Lipschitz fonksiyonlar, kapalı $F$ için $\limsup_n \mu_n(F) \le \mu(F)$, açık $G$ için $\liminf_n \mu_n(G) \ge \mu(G)$ ve $\mu(\partial A) = 0$ olan $A$ süreklilik kümeleri için $\mu_n(A) \to \mu(A)$.
- Sürekli dönüşüm teoremi (@thm:wconv-mapping): $X_n \Rightarrow X$ ise ve $h$, $X$'in dağılımına göre kütlesi $0$ olan bir kümenin dışında sürekliyse, $h(X_n) \Rightarrow h(X)$ olur. Bir ikilinin fonksiyonları için koordinatların yakınsaması yetmez.
- Helly seçim teoremi (@thm:wconv-helly): dağılım fonksiyonlarının her dizisinin, bir eksik dağılım fonksiyonunun süreklilik noktalarında yakınsayan bir alt dizisi vardır. $\delta_n$ ve $N(0, n)$ için olduğu gibi kütle sonsuza kaçabilir.
- Tek bir kompakt küme her dağılımın kütlesinin en fazla $\varepsilon$ kadarı dışında hepsini taşıyorsa aile sıkıdır (@def:wconv-tight). Prokhorov teoremi (@thm:wconv-prokhorov): sıkı aileler göreli kompakttır ve bir Polonya uzayında bunun karşıtı da doğrudur.
- Skorokhod temsili: doğru üzerinde $X_n = F_n^{-1}(U)$ ve $X = F^{-1}(U)$ için $X_n \to X$ hemen hemen kesin olarak sağlanır (@prop:wconv-skorokhod-real); aynısı bir Polonya uzayında da geçerlidir (@thm:wconv-skorokhod). Bununla, $X_n \Rightarrow X$ ve düzgün integrallenebilirlik $\mathbb{E}[X_n] \to \mathbb{E}[X]$ sonucunu verir (@prop:wconv-ui-means).
- Slutsky lemması (@thm:wconv-slutsky): $X_n \Rightarrow X$ ise ve $Y_n$ olasılıkta $c$'ye yakınsıyorsa $X_n + Y_n \Rightarrow X + c$, $X_n Y_n \Rightarrow cX$ ve $c \ne 0$ için $X_n / Y_n \Rightarrow X / c$ olur. Varyansı sonlu her dağılım için t istatistiği dağılımda normal dağılıma yakınsar.
- Lévy uzaklığı (@def:wconv-levy-distance) doğru üzerinde zayıf yakınsaklığı metrikleştirir; Lévy-Prokhorov uzaklığı da ayrılabilir bir metrik uzayda aynısını yapar (@prop:wconv-metric). Kolmogorov uzaklığı bunu yapmaz, çünkü $\delta_{1/n}$, $\delta_0$'dan hep $1$ uzaklıkta kalır. Standartlaştırılmış binom sayısı için iki uzaklık da $1/\sqrt{n}$ gibi azalır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu_n \Rightarrow \mu$, $X_n \Rightarrow X$ | dağılımların zayıf yakınsaması ve dağılımda yakınsama | @sec:wconv-histograms |
| $\mathcal{B}(S)$ | bir $S$ metrik uzayının Borel σ-cebiri | @sec:wconv-histograms |
| $C_b(S)$ | $S$ üzerindeki sınırlı sürekli fonksiyonlar | @sec:wconv-histograms |
| $\partial A$ | bir $A$ kümesinin sınırı | @sec:wconv-portmanteau |
| $L(F, G)$ | iki dağılım fonksiyonunun Lévy uzaklığı | @sec:wconv-slutsky |
| $A^\varepsilon$ | $A$'ya uzaklığı $\varepsilon$'dan küçük olan noktalar | @sec:wconv-slutsky |
| $\pi(\mu, \nu)$ | iki dağılımın Lévy-Prokhorov uzaklığı | @sec:wconv-slutsky |
