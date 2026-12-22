---
title: Özet
source: content/C1-numerical-analysis/08-iterative-methods/summary.md
source_hash: "886e94e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Model problem, $m \times m$ ızgara üzerindeki beş noktalı ayrık Laplasyendir (@def:itm-discrete-laplacian). Özdeğerleri $\frac{4}{h^{2}} (\sin^{2} \frac{k\pi h}{2} + \sin^{2} \frac{l\pi h}{2})$ biçimindedir, özvektörleri sinüs vektörleridir ve $\kappa_2 \approx 4/(\pi^{2} h^{2})$ olur (@prop:itm-laplacian-eigen).
- $A = M - N$ matris parçalanışı (@def:itm-splitting), $x_{k + 1} = x_k + M^{-1}(b - A x_k)$ yinelemesini verir. Hata $e_k = G^{k} e_0$ olur, burada $G = M^{-1} N$. Yineleme her başlangıç için ancak ve ancak $\rho(G) < 1$ olduğunda yakınsar (@thm:itm-splitting-converges).
- Jacobi yöntemi ($M = D$, @def:itm-jacobi) kesin olarak köşegen baskın matrisler için yakınsar (@thm:itm-jacobi-dominant). Gauss-Seidel yöntemi ($M = D - L$, @def:itm-gauss-seidel) simetrik pozitif tanımlı matrisler için yakınsar (@prop:itm-gauss-seidel-spd). Model problemde spektral yarıçapları $\cos \pi h$ ve $\cos^{2} \pi h$'dir (@prop:itm-model-rates). Bu yüzden ikisi de $O(h^{-2})$ adım ister.
- Ardışık aşırı gevşetme (@def:itm-sor), Gauss-Seidel düzeltmesinin $\omega$ katı kadar ilerler. Yalnızca $0 < \omega < 2$ için yakınsayabilir (@prop:itm-kahan-bound) ve simetrik pozitif tanımlı matrisler için yakınsar (@thm:itm-ostrowski-reich). Model problemde $\omega_{\mathrm{opt}} = 2/(1 + \sin \pi h)$ değeri $\rho \approx 1 - 2\pi h$ verir (@prop:itm-optimal-omega), yani $O(h^{-1})$ adım gerekir.
- Simetrik pozitif tanımlı $A$ için $Ax = b$ sistemini çözmek, $f(x) = \frac{1}{2} x^{\mathsf T} A x - b^{\mathsf T} x$ fonksiyonunu minimize etmek demektir ve $f(y) - f(x^{*}) = \frac{1}{2} \lVert y - x^{*} \rVert_A^{2}$ olur (@prop:itm-quadratic). En dik iniş (@def:itm-steepest-descent) A-normundaki hatayı her adımda $(\kappa - 1)/(\kappa + 1)$ katına ya da daha azına indirir (@thm:itm-descent-rate) ve zikzak çizer.
- Eşlenik gradyan yöntemi, A-normundaki hatayı Krylov uzayı üzerinde minimize eder. Bu yüzden $\lVert e_k \rVert_A \le \min_{p(0) = 1} \max_i \lvert p(\lambda_i) \rvert \, \lVert e_0 \rVert_A$ olur (@prop:itm-cg-polynomial). $d$ farklı özdeğer için $d$ adımda biter (@cor:itm-cg-distinct). Chebyshev sınırı $2((\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1))^{k}$ (@thm:itm-cg-chebyshev) yaklaşık $\frac{1}{2} \sqrt{\kappa} \ln(2/\varepsilon)$ adım verir.
- Ön koşullandırıcı $M$ (@def:itm-preconditioner), tersi ucuza alınabilen ve $M^{-1} A$ matrisinin özdeğerlerini kümelendiren simetrik pozitif tanımlı bir matristir. Ön koşullandırılmış eşlenik gradyan yöntemi yalnızca $M$ ile çözümler ister ve sınırı $\kappa(M^{-1} A)$ ile sağlar (@prop:itm-pcg). GMRES (@def:itm-gmres), simetrik olmayan sistemlerde artığı Krylov uzayı üzerinde minimize eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $h$ | model problemin ızgara aralığı $1/(m + 1)$ | @sec:itm-model |
| $\rho(G)$ | bir yineleme matrisinin spektral yarıçapı | @sec:itm-splitting |
| $\omega$ | ardışık aşırı gevşetmenin gevşetme parametresi | @sec:itm-sor |
| $\lVert v \rVert_A$ | A-normu $(v^{\mathsf T} A v)^{1/2}$ | @sec:itm-descent |
| $\mathcal{P}_k$ | derecesi en çok $k$ olan ve $p(0) = 1$ sağlayan polinomlar | @sec:itm-cg |
