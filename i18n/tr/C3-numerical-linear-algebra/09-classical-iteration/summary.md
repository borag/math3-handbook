---
title: Özet
source: content/C3-numerical-linear-algebra/09-classical-iteration/summary.md
source_hash: "ebaf04b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir Z-matris (@def:cit-m-matrix) ancak ve ancak $A^{-1} \ge 0$ ise M-matristir; bu da ancak ve ancak bir $x > 0$ için $Ax > 0$ ise geçerlidir (@thm:cit-m-matrix). 5 noktalı matris bir M-matristir ve tersi pozitiftir (@prop:cit-five-point-m).
- Bir düzenli parçalanış (@def:cit-regular-splitting) ancak ve ancak $A^{-1} \ge 0$ olduğunda yakınsar ve $\rho(G) = \tau/(1 + \tau)$ olur (@thm:cit-regular-splitting). Daha küçük bir $N$ daha küçük bir yarıçap verir (@prop:cit-comparison).
- Köşegeni pozitif bir Z-matris için Jacobi yöntemi ancak ve ancak Gauss-Seidel yöntemi yakınsadığında yakınsar ve Gauss-Seidel en az onun kadar hızlıdır (@thm:cit-stein-rosenberg).
- Tutarlı sıralı bir matris (@def:cit-consistently-ordered) için SOR ve Jacobi özdeğerleri $(\lambda + \omega - 1)^{2} = \lambda \omega^{2} \mu^{2}$ bağıntısını sağlar (@thm:cit-young). Böylece $\rho(G_{GS}) = \rho_J^{2}$ olur ve $\omega_{\mathrm{opt}} = 2/(1 + \sqrt{1 - \rho_J^{2}})$ için $\rho = \omega_{\mathrm{opt}} - 1$ bulunur (@thm:cit-best-omega). Kırmızı-siyah sıralama, A özelliği olan ve köşegeni sıfır olmayan her matris için tutarlı sıralıdır (@prop:cit-red-black).
- En iyi adımla Richardson yinelemesi $(\kappa - 1)/(\kappa + 1)$ hızına sahiptir (@prop:cit-richardson-optimal). Chebyshev yinelemesi (@def:cit-chebyshev-iteration) kaydırılmış Chebyshev polinomunu kullanır ve $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ hızına sahiptir (@thm:cit-chebyshev-semi).
- SSOR, $M^{-1} A$ matrisinin özdeğerleri $(0, 1]$ aralığında olan simetrik bir parçalanıştır (@prop:cit-ssor-split), bu yüzden Chebyshev hızlandırması uygulanabilir. Satır yöntemlerinde 1 ile spektral yarıçap arasındaki fark, nokta yöntemlerindekinin iki katıdır. Klasik yöntemler pürüzsüz bir hata bırakır, bu hatayı çok ızgaralı yöntem giderir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G_J$ | $A = D - L - U$ için Jacobi yineleme matrisi $D^{-1}(L + U)$ | @sec:cit-opening |
| $G_{GS}$ | Gauss-Seidel yineleme matrisi $(D - L)^{-1} U$ | @sec:cit-opening |
| $G_\omega$ | $\omega$ parametreli SOR yineleme matrisi | @sec:cit-opening |
| $\rho_J$ | $G_J$ matrisinin spektral yarıçapı | @sec:cit-opening |
| $B \ge C$, $x > 0$ | matrislerin ve vektörlerin eleman bazında sıralaması | @sec:cit-m-matrices |
| $J(\alpha)$ | $\alpha D^{-1} L + \alpha^{-1} D^{-1} U$ matrisi | @sec:cit-young |
| $\omega_{\mathrm{opt}}$ | en iyi SOR parametresi | @sec:cit-young |
