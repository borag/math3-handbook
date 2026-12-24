---
title: Özet
source: content/P8-high-dimensional-probability/02-random-vectors/summary.md
source_hash: "1c1e7c8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{R}^n$ içindeki standart bir Gauss vektörünün uzunluğunun beklenen değeri $\sqrt n$'ye yakındır, varyansı ise $1$'in altındadır ve $\frac12$'ye yakınsar (@ex:rvd-gaussian-length).
- $\mathbb{E}[X_i^2] = 1$ koşulunu sağlayan ve normları en çok $K$ olan bağımsız koordinatlar için $\big\lVert \lvert X \rvert - \sqrt n \big\rVert_{\psi_2} \le C K^2$ olur (@thm:rvd-norm).
- $\mathbb{E}[X X^{\mathsf T}] = I_n$ ise $X$ izotroptur (@def:rvd-isotropic). Bu durumda $\mathbb{E} \langle X, x \rangle^2 = \lvert x \rvert^2$, $\mathbb{E} \lvert X \rvert^2 = n$ ve bağımsız, izotrop bir $Y$ için $\mathbb{E} \langle X, Y \rangle^2 = n$ olur (@prop:rvd-isotropic).
- $g$'nin yönü küre üzerinde düzgün dağılımlıdır ve uzunluktan bağımsızdır (@lem:rvd-direction). Küre, küp, Gauss dağılımı, ölçeklenmiş bir taban ve $\sum u_i u_i^{\mathsf T} = A I_n$ eşitliğini sağlayan aileler izotrop dağılımlar verir (@prop:rvd-gallery).
- $\lVert X \rVert_{\psi_2}$ normu, izdüşümler üzerinden alınan supremumdur (@def:rvd-sub-gaussian). Bağımsız koordinatlar için (@prop:rvd-product) ve küre için (@thm:rvd-sphere) $n$'den bağımsız olarak sınırlıdır. Tabanın rastgele bir vektörü için $\sqrt{n/\log(n+1)}$ olur.
- $\sqrt n \, \theta$'nın sabit sayıda koordinatı standart bir Gauss vektörüne yakınsar (@thm:rvd-maxwell) ve $k$ koordinat için hata $k/n$ mertebesindedir (@rem:rvd-diaconis-freedman).
- $\mathbb{R}^n$ içinde, bütün çarpımları mutlak değerce $\varepsilon$'un altında olan $e^{n \varepsilon^2/4}$ birim vektör vardır (@prop:rvd-almost-orthogonal).
- $\langle g, u \rangle$ ile $\langle g, v \rangle$'nin işaretlerinin çarpımının beklenen değeri $\frac2\pi \arcsin \langle u, v \rangle$'dir (@lem:rvd-sign-identity). Bu, Krivine sabitiyle Grothendieck eşitsizliğini (@thm:rvd-grothendieck) ve en büyük kesim için $0.8786$ çarpanını (@prop:rvd-rounding) verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $g$ | $\mathbb{R}^n$ içinde standart bir Gauss vektörü | @sec:rvd-opening |
| $\Sigma$ | ikinci momentlerin $\mathbb{E}[X X^{\mathsf T}]$ matrisi | @sec:rvd-isotropic |
| $\sigma_{n-1}$ | $S^{n-1}$ üzerindeki düzgün olasılık ölçüsü | @sec:rvd-gallery |
| $\theta$ | dağılımı $\sigma_{n-1}$ olan rastgele bir nokta | @sec:rvd-gallery |
| $\lVert X \rVert_{\psi_2}$ | bir rastgele vektörün alt Gauss normu | @sec:rvd-sub-gaussian |
| $c_n$ | $\sqrt n \, \theta_1$'in yoğunluğunun $n \ge 3$ için en büyük değeri | @sec:rvd-maxwell |
| $\varphi_k$ | $\mathbb{R}^k$ içindeki standart bir Gauss vektörünün yoğunluğu | @sec:rvd-maxwell |
| $x^{\otimes q}$ | $x$'in koordinatlarının bütün $q$'lu çarpımlarından oluşan vektör | @sec:rvd-grothendieck |
