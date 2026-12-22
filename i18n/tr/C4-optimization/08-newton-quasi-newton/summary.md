---
title: Özet
source: content/C4-optimization/08-newton-quasi-newton/summary.md
source_hash: "d5ed3a1b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Newton adımı $f(x_k) + \nabla f(x_k)^{\mathsf T} p + \frac12 p^{\mathsf T} \nabla^2 f(x_k) p$ kuadratik modelini minimize eder. Newton yöntemi değişkenlerin afin değişimleri altında değişmezdir, bu yüzden gradyan inişini yavaşlatan ölçekleme onu etkilemez. Hesse matrisi pozitif tanımlı ve Lipschitz olan bir minimum noktasının yakınında hata her adımda karesi alınarak küçülür (@def:qnwt-newton-step, @prop:qnwt-affine-invariance, @thm:qnwt-local-quadratic).
- Minimum noktasından uzakta saf yöntem yükselebilir, bir maksimuma ya da bir eyer noktasına doğru gidebilir veya ıraksayabilir. Hesse matrisi pozitif tanımlıysa Newton adımı bir iniş yönüdür ve geri izleme yöntemi yakınsatır. Newton azalması $\lambda(x)$, minimum noktasına olan uzaklığı Hesse matrisinin metriğinde ölçer ve $\lambda(x)^2/2$, modelin öngördüğü azalmadır. Hesse matrisi Lipschitz olan kuvvetli dışbükey fonksiyonlarda sönümlü Newton yönteminin, adım başına sabit bir azalma sağlayan bir sönümlü aşaması ve karesel yakınsamalı bir saf aşaması vardır. Toplamda yaklaşık bir sabit artı $\log_2 \log_2 (1/\varepsilon)$ adım gerekir (@prop:qnwt-descent, @def:qnwt-decrement, @alg:qnwt-damped-newton, @thm:qnwt-damped).
- Belirsiz bir Hesse matrisi birim matrisin bir katıyla kaydırılabilir ya da özdeğerleri değiştirilebilir. Bir güven bölgesi yöntemi modeli bir yuvar içinde minimize eder ve yarıçapı, gerçek azalmanın öngörülen azalmaya oranına göre değiştirir. Cauchy noktası modelde garantili bir azalma sağlar ve dogleg adımı bunu iyileştirir (@def:qnwt-trust-region, @prop:qnwt-cauchy-point, @alg:qnwt-trust-region).
- Bir yarı Newton yöntemi, Hesse matrisinin yerine $B_{k+1} s_k = y_k$ kiriş denklemini sağlayan bir $B_k$ matrisi kullanır. BFGS güncellemesi $B_k$ matrisini rankı iki olan bir matrisle değiştirir, ters biçiminin adım başına maliyeti $O(n^2)$'dir ve $s_k^{\mathsf T} y_k > 0$ olduğunda pozitif tanımlılığı korur. Wolfe koşulları bunu garanti eder ve bu koşulları sağlayan adımlar vardır. Hesse matrisi pozitif tanımlı ve Lipschitz olan bir minimum noktasının yakınında BFGS süperlineer yakınsar; ispat Dennis ve Moré koşulunu kontrol eder (@def:qnwt-secant-equation, @def:qnwt-bfgs, @prop:qnwt-bfgs-inverse, @prop:qnwt-bfgs-positive, @def:qnwt-wolfe, @thm:qnwt-wolfe-exists, @prop:qnwt-dennis-more, @thm:qnwt-bfgs-superlinear).
- L-BFGS, son $m$ tane $(s_i, y_i)$ çiftini tutar ve ters matrisi bir vektöre iki döngülü özyineleme ile $O(mn)$ işlemde uygular. Yalnızca değerlere ve gradyanlara ihtiyaç duyar ve orta ve büyük boyutlu pürüzsüz problemler için olağan yöntemdir (@def:qnwt-lbfgs, @prop:qnwt-two-loop, @alg:qnwt-lbfgs).
- $f = \frac12 \lVert r(x) \rVert^2$ için Gauss-Newton yöntemi, $r$'nin ikinci türevlerini atar ve her adımda $J(x)$ Jacobi matrisiyle doğrusal bir en küçük kareler problemi çözer. Çözümdeki artık küçük olduğunda hızlı yakınsar, sıfır olduğunda ise karesel yakınsar. Levenberg-Marquardt yöntemi $J^{\mathsf T} J$ matrisine $\lambda I$ ekler; bu, güven bölgeli Gauss-Newton yöntemidir (@def:qnwt-gauss-newton, @thm:qnwt-gauss-newton, @prop:qnwt-levenberg-marquardt, @alg:qnwt-gauss-newton).
- Minimizasyon için Newton yöntemi, $\nabla f = 0$ sistemi için Newton yöntemidir ve yarı Newton yöntemleri kiriş yöntemini sürdürür. Cholesky ile bir Newton adımı yaklaşık $n^3/3$ işlem, bir BFGS adımı $O(n^2)$ ve bir L-BFGS adımı $O(mn)$ işlem tutar. Kesin olmayan Newton yöntemi, Newton sistemini eşlenik gradyanlarla yaklaşık olarak çözer.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $m_k$ | $f$ fonksiyonunun $x_k$ noktası çevresindeki $m_k(p)$ kuadratik modeli | @sec:qnwt-newton |
| $\lambda(x)$ | $f$ fonksiyonunun $x$ noktasındaki Newton azalması, $\nabla f(x)^{\mathsf T} \nabla^2 f(x)^{-1} \nabla f(x)$ ifadesinin karekökü | @sec:qnwt-damped |
| $\Delta_k$ | $k$. adımdaki güven bölgesinin yarıçapı | @sec:qnwt-modified |
| $\rho_k$ | $k$. adımda $f$ fonksiyonunun gerçek azalmasının, modelin öngördüğü azalmaya oranı | @sec:qnwt-modified |
| $B_k$ | $k$. adımda Hesse matrisinin yarı Newton yaklaşımı | @sec:qnwt-bfgs |
| $H_k$ | $k$. adımda Hesse matrisinin tersinin yarı Newton yaklaşımı | @sec:qnwt-bfgs |
| $s_k$ | bir yarı Newton yönteminin $s_k = x_{k+1} - x_k$ adımı | @sec:qnwt-bfgs |
| $y_k$ | $s_k$ adımı boyunca gradyanın $y_k = \nabla f(x_{k+1}) - \nabla f(x_k)$ değişimi | @sec:qnwt-bfgs |
| $J(x)$ | bir en küçük kareler probleminde $r$ artık dönüşümünün $x$ noktasındaki Jacobi matrisi | @sec:qnwt-gauss-newton |
