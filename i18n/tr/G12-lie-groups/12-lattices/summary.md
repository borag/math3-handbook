---
title: "Özet"
source: content/G12-lie-groups/12-lattices/summary.md
source_hash: "b9ca83c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $G$'de bir kafes, $G/\Gamma$'nın sonlu ve $\ne 0$ olan değişmez bir ölçüsünün bulunduğu ayrık bir $\Gamma$ alt grubudur (@def:mahl-lattice). Kafesi olan bir grup unimodülerdir (@prop:mahl-unimodular).
- Her yan kümeyle kesişen bir Borel kümesinin hacmi en az $\operatorname{covol}(\Gamma)$'dır (@lem:mahl-count).
- $SL(2, \mathbb{Z})$, alanı $\frac\pi3$ olan $\mathcal{F}$ bölgesiyle, $SL(2, \mathbb{R})$'de bir kafestir ve kokompakt değildir (@thm:mahl-modular).
- $\mathbb{R}^n$'deki her kafesin Siegel kümesinde bir tabanı vardır (@thm:mahl-siegel). Siegel kümesinin hacmi sonludur, dolayısıyla $SL(n, \mathbb{Z})$, $SL(n, \mathbb{R})$'de bir kafestir (@thm:mahl-finite-volume).
- Bir unimodüler kafesler kümesinin kapanışı ancak ve ancak sıfırdan farklı vektörlerinin uzunluğu için ortak bir pozitif alt sınır varsa kompakttır (@thm:mahl-mahler).
- $\sum_{v \ne 0} f(v)$'nin bütün unimodüler kafesler üzerinden ortalaması $\int f$'dir ve ilkel vektörler için $\int f/\zeta(n)$'dir (@thm:mahl-siegel-formula). $n = 2$ ve $r \le 1$ için $r$'den kısa bir vektör $3r^2/\pi$ olasılıkla ortaya çıkar (@eq:mahl-short).
- Katsayıları tam sayı olan bir kuadratik formun $\mathbb{Z}^n$'de $0$ dışında sıfırı yoksa, grubunun tam sayı noktaları, grupta kokompakt bir kafestir (@thm:mahl-anisotropic).
- $\alpha$ ancak ve ancak $t \ge 0$ için $g_t\Lambda_\alpha$ yörüngesi $X_2$'de sınırlıysa kötü yaklaşılabilirdir (@thm:mahl-dani).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{covol}(\Gamma)$ | ayrık bir alt grubun eş hacmi | @sec:mahl-lattices |
| $K$ | $SO(n)$ grubu | @sec:mahl-modular |
| $A$ | determinantı $1$ olan pozitif köşegen matrisler | @sec:mahl-modular |
| $N$ | köşegeninde $1$ olan üst üçgen matrisler | @sec:mahl-modular |
| $a_i$ | $g = kan$'deki $a$'nın köşegen elemanları | @sec:mahl-modular |
| $t_i$ | $a_i/a_{i + 1}$ oranları | @sec:mahl-modular |
| $\rho(a)$ | $\prod_{i < j} a_i/a_j$ yoğunluğu | @sec:mahl-modular |
| $\tau(g)$ | düzlemin bir tabanının $v_2/v_1 = x + iy$ biçimi | @sec:mahl-modular |
| $\mathcal{F}$ | modüler bölge | @sec:mahl-modular |
| $\mathfrak{S}$ | Siegel kümesi | @sec:mahl-siegel |
| $X_n$ | kafeslerin $SL(n, \mathbb{R})/SL(n, \mathbb{Z})$ uzayı | @sec:mahl-criterion |
| $\ell(\Lambda)$ | sıfırdan farklı en kısa bir vektörün uzunluğu | @sec:mahl-criterion |
| $\lambda_1$ | $X_n$ üzerindeki değişmez olasılık ölçüsü | @sec:mahl-criterion |
| $\zeta(n)$ | $\sum_{m \ge 1} m^{-n}$ | @sec:mahl-mean-value |
| $H$ | bir $Q$ kuadratik formunun grubu | @sec:mahl-cocompact |
| $H_{\mathbb{Z}}$ | $H$'nin tam sayı noktaları | @sec:mahl-cocompact |
| $\lVert x \rVert$, $c(\alpha)$ | en yakın tam sayıya uzaklık ve $\inf_q q\,\lVert q\alpha \rVert$ | @sec:mahl-dani |
| $\Lambda_\alpha$ | $(q\alpha - p, q)$ vektörlerinin kafesi | @sec:mahl-dani |
| $g_t$ | $\operatorname{diag}(e^t, e^{-t})$ matrisi | @sec:mahl-dani |
