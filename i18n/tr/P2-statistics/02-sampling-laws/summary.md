---
title: Özet
source: content/P2-statistics/02-sampling-laws/summary.md
source_hash: "d01ea9f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İstatistik, örneklemin bilinmeyen parametre içermeyen bir fonksiyonudur; dağılımı, örnekleme dağılımıdır (@def:sdist-statistic, @def:sdist-sampling-distribution). Her b.a.d. örneklem için $\mathbb{E}[\overline{X}_n] = \mu$, $\operatorname{Var}(\overline{X}_n) = \frac{\sigma^2}{n}$ ve $\mathbb{E}[S_n^2] = \sigma^2$ olur (@prop:sdist-mean-of-mean, @prop:sdist-unbiased-s2).
- Normal vektör $\boldsymbol\mu + A\mathbf{Z}$ biçimindedir. Dağılımı $\mathcal{N}_p(\boldsymbol\mu, \Sigma)$ yalnızca $\boldsymbol\mu$ ve $\Sigma = AA^{\mathsf T}$ matrisine bağlıdır (@def:sdist-mvn). Normal vektörlerin afin görüntüleri normaldir ve korelasyonsuz bloklar bağımsızdır (@thm:sdist-mvn-affine, @thm:sdist-mvn-independence).
- Ortogonal dönüşümler standart normal dağılımı korur, bu yüzden ortogonal alt uzaylara izdüşümler bağımsızdır (@prop:sdist-orthogonal-invariance, @cor:sdist-independent-projections).
- $\chi^2(k)$, $\mathbb{R}^k$ içinde $\lVert \mathbf{Z} \rVert^2$ değişkeninin dağılımıdır. Ortalaması $k$, varyansı $2k$'dır. Rankı $r$ olan bir $P$ izdüşüm matrisi için $\mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(r)$ olur (@prop:sdist-chi-squared-mgf, @thm:sdist-projection-chi-squared). Dağılım fonksiyonu $P(\frac k2, \frac x2)$ ile verilir (@alg:sdist-incomplete-gamma).
- Normal bir örneklem için $\overline{X}_n$ ve $S_n^2$ bağımsızdır, $\overline{X}_n \sim \mathcal{N}(\mu, \frac{\sigma^2}{n})$ ve $\frac{(n - 1)S_n^2}{\sigma^2} \sim \chi^2(n - 1)$ olur (@thm:sdist-normal-sample).
- $\frac{Z}{\sqrt{V/k}} \sim t(k)$ olur ve normal bir örneklemin studentlaştırılmış ortalaması $t(n - 1)$ dağılımına sahiptir (@def:sdist-t, @cor:sdist-t-normal-sample). $\frac{U/m}{V/n} \sim F(m, n)$ olur ve $T^2 \sim F(1, k)$ olur (@def:sdist-f, @prop:sdist-t-squared-f). Bunların dağılım fonksiyonları $I_x(a, b)$ değerleridir (@alg:sdist-incomplete-beta) ve noktaları @alg:sdist-quantile ile bulunur.
- Slutsky teoremi, varyansı sonlu olan her örneklemin studentlaştırılmış ortalamasını yaklaşık normal yapar (@thm:sdist-slutsky, @cor:sdist-studentized-mean). $\sqrt n(Y_n - \theta) \xrightarrow{d} \mathcal{N}(0, \tau^2)$ ise delta yöntemi $\sqrt n(g(Y_n) - g(\theta)) \xrightarrow{d} \mathcal{N}(0, g'(\theta)^2\tau^2)$ sonucunu verir (@prop:sdist-delta-method).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{N}_p(\boldsymbol\mu, \Sigma)$ | $\mathbb{R}^p$ üzerindeki normal dağılım | @sec:sdist-mvn |
| $\Sigma$ | bir rastgele vektörün kovaryans matrisi | @sec:sdist-mvn |
| $H$ | Helmert matrisi | @sec:sdist-orthogonal |
| $z_\alpha$ | $\mathcal{N}(0, 1)$ dağılımının üst $\alpha$ noktası | @sec:sdist-chi-squared |
| $\chi^2_{k,\alpha}$ | $\chi^2(k)$ dağılımının üst $\alpha$ noktası | @sec:sdist-chi-squared |
| $P(a, x)$, $Q(a, x)$ | düzenlileştirilmiş eksik gama fonksiyonları | @sec:sdist-chi-squared |
| $t(k)$ | $k$ serbestlik dereceli $t$ dağılımı | @sec:sdist-t |
| $t_{k,\alpha}$ | $t(k)$ dağılımının üst $\alpha$ noktası | @sec:sdist-t |
| $F(m, n)$ | $m$ ve $n$ serbestlik dereceli $F$ dağılımı | @sec:sdist-f |
| $F_{m,n,\alpha}$ | $F(m, n)$ dağılımının üst $\alpha$ noktası | @sec:sdist-f |
| $I_x(a, b)$ | düzenlileştirilmiş eksik beta fonksiyonu | @sec:sdist-f |
