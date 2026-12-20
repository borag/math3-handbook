---
title: Özet
source: content/C4-optimization/04-lagrange-duality/summary.md
source_hash: "a12668de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $q(\lambda, \nu)$ dual fonksiyonu, Lagrange fonksiyonunun $x$ üzerinden infimumudur. Her problem için içbükeydir; doğrusal ve kuadratik programlar için ve $f$'nin eşleniği aracılığıyla bir formülle verilir (@def:ldual-dual-function, @prop:ldual-concave, @prop:ldual-lp-dual, @prop:ldual-conjugate-form, @alg:ldual-dual-value).
- Zayıf dualite: $\lambda \ge 0$ için $q(\lambda, \nu) \le p^*$'dır, dolayısıyla $d^* \le p^*$'dır. Olurlu bir $x$ ve boşluğu küçük olan bir dual nokta, $x$'in optimale yakın olduğunu ispatlar. Bölüntüleme için bir özdeğer bir sınır verir (@def:ldual-dual-problem, @thm:ldual-weak, @def:ldual-gap, @cor:ldual-certificate, @prop:ldual-partition-bound).
- Primal problem $\inf_x \sup_{\lambda \ge 0, \nu} \mathcal{L}$ ile verilir ve dual problem bu iki işlemin yerini değiştirir. $\mathcal{L}$'nin bir eyer noktası, aralarında boşluk bulunmayan bir optimal nokta çiftiyle aynı şeydir. Matris oyunlarında iki taraf eşittir (@prop:ldual-sup-lagrange, @prop:ldual-minimax-inequality, @def:ldual-saddle-point, @thm:ldual-saddle, @thm:ldual-von-neumann).
- Bir Slater noktası bulunan ve $p^*$ değeri sonlu olan bir dışbükey problemde $d^* = p^*$ olur ve dual problemin bir optimal noktası vardır. Boşluk yoksa KKT noktaları ile optimal çiftler aynıdır. Dışbükeylik ya da Slater koşulu yoksa boşluk pozitif olabilir (@thm:ldual-strong-duality, @prop:ldual-kkt-gap, @prop:ldual-positive-gap).
- Optimal değer fonksiyonu $p^*(u, v)$, dışbükey bir problem için dışbükeydir ve $-(\lambda^*, \nu^*)$ onun bir alt gradyanıdır: çarpanlar kısıtların fiyatlarıdır (@def:ldual-value-function, @prop:ldual-value-convex, @thm:ldual-sensitivity).
- Fenchel dualitesi $\inf_x f(x) + g(Ax)$ problemini $\sup_y -f^*(A^{\mathsf T} y) - g^*(-y)$ problemiyle eşler ve norm yaklaşımının, lassonun ve ridge regresyonunun duallerini verir (@thm:ldual-fenchel).
- Destek vektör makinesi dualiyle çözülür. Bu dual yalnızca destek vektörlerine ve yalnızca iç çarpımlara bağlıdır. Ortalamaları verilmiş en büyük entropili dağılım bir Gibbs dağılımıdır. Bu dağılım, her ortalama için bir değişkeni olan bir dual üzerinde Newton yöntemiyle bulunur (@def:ldual-svm, @prop:ldual-svm-dual, @prop:ldual-support-vectors, @alg:ldual-svm-coordinate, @prop:ldual-max-entropy, @alg:ldual-max-entropy).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $q(\lambda, \nu)$ | dual fonksiyon; $\mathcal{L}(x, \lambda, \nu)$ Lagrange fonksiyonunun $x$ üzerinden infimumu | @sec:ldual-function |
| $d^*$ | dual problemin optimal değeri; $q$'nun $\lambda \ge 0$ üzerinden supremumu | @sec:ldual-weak |
| $p^*(u, v)$ | optimal değer fonksiyonu; $g_i(x) \le u_i$ ve $h_j(x) = v_j$ kısıtlarıyla verilen problemin değeri | @sec:ldual-sensitivity |
| $H(p)$ | bir $p$ dağılımının entropisi, $H(p) = -\sum_k p_k \log p_k$ | @sec:ldual-applications |
| $Z(\theta)$ | $p_\theta$ Gibbs dağılımlarının normalleştirici toplamı $\sum_k e^{\langle \theta, f_k \rangle}$ | @sec:ldual-applications |
