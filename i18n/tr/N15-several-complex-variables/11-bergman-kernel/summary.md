---
title: "Özet"
source: content/N15-several-complex-variables/11-bergman-kernel/summary.md
source_hash: "fe4cc922"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Karesi integrallenebilen holomorf fonksiyonların $A^2(\Omega)$ uzayı, $L^2(\Omega)$'nın kapalı bir alt uzayıdır ve ondaki yakınsama yerel düzgündür (@prop:berg-space).
- Bergman çekirdeği fonksiyonları yeniden üretir: $f(z) = \int_\Omega K_\Omega(z, w) \, f(w) \, d\lambda(w)$. Her tam ortonormal sistem için $\sum_j e_j(z) \overline{e_j(w)}$'dir ve $K_\Omega(z, z)$, $\lVert f \rVert \le 1$ için $\lvert f(z) \rvert^2$'nin en büyük değeridir (@thm:berg-kernel).
- Biholomorf bir $F$ dönüşümü için $K_\Omega(z, w) = \det F'(z) \, K_{\Omega'}(F(z), F(w)) \, \overline{\det F'(w)}$'dir (@thm:berg-transform).
- Bir $e^{-\varphi}$ ağırlığıyla aynı teori geçerlidir ve $\log K_\varphi(z, z)$ çoklu alt harmoniktir (@prop:berg-weight).
- Bir Reinhardt bölgesi üzerinde tek terimliler bir tam ortogonal sistemdir (@prop:berg-reinhardt). Bu, yuvarın ve polidiskin (@prop:berg-ball), bir elipsoidin ve Hartogs üçgeninin çekirdeklerini verir.
- Bergman metriğinin matrisi $\partial_j \bar\partial_k \log K_\Omega(z, z)$'dir. Sınırlı bir açık küme üzerinde pozitiftir ve biholomorf dönüşümler onu korur (@thm:berg-metric). Bütün $f \in A^2(\Omega)$ için sınırda $\lvert f \rvert^2 / K_\Omega(z, z) \to 0$ ise tamdır (@prop:berg-complete).
- Sınırlı ve sözde dışbükey bir kümenin güçlü sözde dışbükey bir sınır noktasında, normal boyunca, Levi formunun özdeğerleriyle $d^{\, n+1} K_\Omega \to \frac{n!}{4 \pi^n} \prod_j \lambda_j$'dir (@thm:berg-boundary). Yalnızca kümenin noktanın yakınındaki parçası önemlidir (@lem:berg-local).
- Bir CR fonksiyonu teğetsel Cauchy-Riemann denklemlerini sağlar (@def:berg-cr). Pürüzsüz bir fonksiyon ancak ve ancak hiperyüzey üzerinde $\bar\partial f_1 = 0$ olan pürüzsüz bir genişlemesi varsa bir CR fonksiyonudur (@prop:berg-cr).
- Levi formu, $[L, \bar L]$'nin karmaşık teğet uzayın dışında kalan parçasıdır (@prop:berg-commutator).
- $n \ge 2$ olsun ve $\overline\Omega$'nın tümleyeni bağlantılı olsun. $\partial\Omega$ üzerindeki her pürüzsüz CR fonksiyonu holomorf bir fonksiyonun sınır değeridir (@thm:berg-bochner).
- $\mathbb{C}^2$'nin, Levi formu pozitif olan bir noktasının yakınında bir CR fonksiyonu $\rho < 0$ yanına genişler (@thm:berg-lewy-extension).
- Sağ tarafı $\psi'(t)$ olan Lewy denkleminin $0$ yakınında bir $C^1$ çözümü varsa $\psi$, $0$ yakınında gerçek analitiktir (@thm:berg-lewy). Demek ki bazı pürüzsüz sağ taraflar için çözüm yoktur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A^2(\Omega)$ | $(g, f) = \int \bar g f$ iç çarpımıyla Bergman uzayı | @sec:berg-kernel |
| $K_\Omega(z, w)$, $K_w$ | Bergman çekirdeği ve $K_\Omega(\cdot, w)$ fonksiyonu | @sec:berg-kernel |
| $P_\Omega$ | Bergman izdüşümü | @sec:berg-kernel |
| $A^2(\Omega, \varphi)$, $K_\varphi$ | $e^{-\varphi}$ ağırlığı için uzay ve çekirdek | @sec:berg-kernel |
| $k_\Omega$ | köşegen üzerinde çekirdek, $k_\Omega(z) = K_\Omega(z, z)$ | @sec:berg-metric |
| $g_{j\bar k}$, $\lvert v \rvert_z$ | Bergman metriği ve $v$'nin $z$'deki uzunluğu | @sec:berg-metric |
| $d_\Omega(z, w)$ | Bergman uzaklığı | @sec:berg-metric |
| $G_\Omega$ | $(g_{j\bar k})$'nin determinantı bölü $k_\Omega$, biholomorf dönüşümlerin bir değişmezi | @sec:berg-metric |
| $H_p$ | bir hiperyüzeyin $p$'deki karmaşık teğet uzayı | @sec:berg-hypersurface |
| $L$ | bir teğetsel Cauchy-Riemann alanı | @sec:berg-hypersurface |
| $\bar\partial_b$ | $\bar\partial$'nin bir hiperyüzey üzerinde verdiği operatör | @sec:berg-lewy |
