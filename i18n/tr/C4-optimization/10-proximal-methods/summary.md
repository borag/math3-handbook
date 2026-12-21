---
title: Özet
source: content/C4-optimization/10-proximal-methods/summary.md
source_hash: "bc55bc2a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $x_k = x_{k-1} - \alpha_k g_{k-1}$ alt gradyan yöntemi bir iniş yöntemi değildir. Önceden seçilmiş $k$ adım için $R/(G\sqrt{k})$ sabit adımıyla en iyi değer $f^*$'den en çok $RG/\sqrt{k}$ uzaktadır. Yalnızca alt gradyanları kullanan hiçbir yöntem, bunun bir sabit katından daha iyisini yapamaz (@def:cvxf-subgradient, @alg:prox-subgradient, @thm:prox-subgradient-rate).
- $\operatorname{prox}_{\lambda f}(v)$ proksimal operatörü $f(x) + \lVert x - v \rVert^2/(2\lambda)$ ifadesini minimize eder. $(v - p)/\lambda \in \partial f(p)$ ile karakterize edilir ve sabit noktaları $f$'nin minimum noktalarıdır. Bir gösterge fonksiyonu için izdüşümdür, 1-normu için ise yumuşak eşiklemedir (@def:prox-operator, @prop:prox-well-defined, @prop:prox-characterization, @prop:prox-fixed-points, @prop:prox-indicator-projection, @def:prox-soft-thresholding, @prop:prox-soft-thresholding, @prop:prox-separable).
- Proksimal operatörler sıkıca genişlemeyendir. $M_{\lambda f}$ Moreau zarfı, $(v - \operatorname{prox}_{\lambda f}(v))/\lambda$ gradyanıyla $\frac{1}{\lambda}$-pürüzsüzdür ve minimum noktaları $f$'ninkilerle aynıdır. Ayrıca $v = \operatorname{prox}_f(v) + \operatorname{prox}_{f^*}(v)$ olur (@def:prox-firmly-nonexpansive, @thm:prox-firmly-nonexpansive, @def:prox-moreau-envelope, @thm:prox-moreau-smooth, @prop:prox-huber, @prop:prox-moreau-decomposition).
- $f$ L-pürüzsüz olmak üzere $F = f + g$ için proksimal gradyan yöntemi, $f$ üzerinde bir gradyan adımı ve $g$ üzerinde bir proksimal adım atar. Hızı $L \lVert x_0 - x^* \rVert^2/(2k)$'dır. Lasso için bu yöntem ISTA'dır ve çözüm ancak ve ancak $\lambda \ge \lambda_{\max}$ ise $0$'dır (@def:prox-gradient-method, @thm:prox-gradient-rate, @def:prox-lasso, @prop:prox-lasso-zero, @alg:prox-ista, @alg:prox-lasso-path).
- FISTA, Nesterov'un momentumunu ekler ve mümkün olan en iyi mertebe olan $2L \lVert x_0 - x^* \rVert^2/(k + 1)^2$ hızına sahiptir (@def:prox-fista, @thm:prox-fista-rate, @alg:prox-fista).
- ADMM, $Ax + Bz = c$ kısıtıyla $f(x) + g(z)$ ifadesini, $x$ ve $z$ üzerinde tek bir tarama ve çarpanın bir güncellemesiyle minimize eder. Lagrange fonksiyonunun bir eyer noktası varsa her $\rho > 0$ için yakınsar (@def:prox-admm, @prop:prox-scaled-admm, @thm:prox-admm-convergence, @alg:prox-admm).
- Sütunlar ortonormal olduğunda ridge regresyonu en küçük kareler kestirimini $1/(1 + \lambda)$ ile çarpar. Lasso ise ona $S_\lambda$ uygular ve böylece değişken seçer.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\alpha_k$ | alt gradyan yönteminin $k$ numaralı adımdaki $\alpha_k$ adımı | @sec:prox-subgradient |
| $\operatorname{prox}_{\lambda f}$ | $\lambda f$'nin proksimal operatörü, $f(x) + \lVert x - v \rVert^2/(2\lambda)$ ifadesinin minimum noktası | @sec:prox-operator |
| $S_\lambda$ | $\lambda$ eşiğinde yumuşak eşikleme, $S_\lambda(v) = \operatorname{sign}(v) \max(\lvert v \rvert - \lambda, 0)$ | @sec:prox-operator |
| $H_\lambda$ | sert eşikleme $H_\lambda(v)$, $\lvert v \rvert > \lambda$ ise $v$'ye, değilse $0$'a eşittir | @sec:prox-operator |
| $M_{\lambda f}$ | $f$'nin $\lambda$ parametreli Moreau zarfı | @sec:prox-moreau |
| $G_{1/L}(x)$ | proksimal gradyan yönteminin gradyan dönüşümü $L (x - \operatorname{prox}_{g/L}(x - \nabla f(x)/L))$ | @sec:prox-gradient |
| $\lambda_{\max}$ | çözümü $0$ olan lasso probleminin en küçük ağırlığı, $\lVert A^{\mathsf T} b \rVert_\infty$ | @sec:prox-gradient |
| $x^\circ$ | bir lasso probleminin $b$ verisini üreten, az sayıda sıfırdan farklı elemanı olan $x^\circ$ vektörü | @sec:prox-gradient |
| $t_k$ | FISTA'nın $t_k$ dizisi, $t_0 = 1$ ve $t_{k+1} = (1 + \sqrt{1 + 4 t_k^2})/2$ | @sec:prox-fista |
| $E_k$ | Nesterov yönteminin Bölüm 7'deki $E_k$ enerjisi | @sec:prox-fista |
| $\rho$ | ADMM'deki genişletilmiş Lagrange fonksiyonunun $\rho > 0$ parametresi | @sec:prox-admm |
| $\mathcal{L}_\rho$ | ADMM probleminin $\mathcal{L}_\rho(x, z, y)$ genişletilmiş Lagrange fonksiyonu; $\mathcal{L}_0$ onun Lagrange fonksiyonudur | @sec:prox-admm |
| $u_k$ | ADMM'nin ölçekli çarpanı $u_k = y_k/\rho$ | @sec:prox-admm |
| $r_k$ | ADMM'nin primal artığı $r_k = Ax_k + Bz_k - c$ | @sec:prox-admm |
| $s_k$ | ADMM'nin dual artığı $s_k = \rho A^{\mathsf T} B (z_k - z_{k-1})$ | @sec:prox-admm |
| $V_k$ | ADMM'nin yakınsama ispatındaki $V_k$ enerjisi | @sec:prox-admm |
