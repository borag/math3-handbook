---
title: Özet
source: content/T4-elliptic-curves/09-isogenies/summary.md
source_hash: "1e831f88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İzojeni, $O \mapsto O'$ koşulunu sağlayan, sabit olmayan bir $E \to E'$ rasyonel dönüşümüdür. Bir homomorfizmadır ve $(r(x), \ y\,s(x))$ biçimindedir (@thm:isog-homomorphism, @lem:isog-form).
- Derece, $r$'nin derecesidir ve çarpımsaldır. Bir izojeni örtendir ve $\#\ker \phi \leq \deg \phi$ olur. Eşitlik ancak ve ancak $\phi$ ayrılabilir ise sağlanır (@thm:isog-kernel-degree). $[n]$ dönüşümü ancak ve ancak $p \nmid n$ ise ayrılabilirdir (@lem:isog-differential).
- Vélu formülleri, sonlu her $G$ alt grubu için $E/G$ eğrisini ve çekirdeği $G$ olan ayrılabilir $E \to E/G$ izojenisini verir. $\mathbb{F}_p$ üzerindeki 2-izojeniler çizgeler oluşturur (@thm:isog-velu).
- Derecesi $m$ olan her izojeninin $\hat{\phi}\phi = [m]$ koşulunu sağlayan bir duali vardır. Böylece $\deg[n] = n^2$ olur, $p \nmid n$ için $E[n] \cong (\mathbb{Z}/n)^2$ olur ve derece bir kuadratik formdur. Anılan sonuçlar verildiğinde bu, Hasse sınırını tamamlar (@thm:isog-dual, @prop:isog-deg-n).
- Her endomorfizma $\alpha^2 - (\alpha + \hat{\alpha})\alpha + \deg \alpha = 0$ eşitliğini sağlar. $\operatorname{End}(E)$ halkası $\mathbb{Z}$, sanal kuadratik bir düzen ya da bir kuaterniyon düzenidir. Sonuncusu yalnızca süpertekil eğrilerde görülür (@thm:isog-endomorphism-classification).
- $p \nmid n$ için Weil eşleşmesi çift doğrusal, alterne, dejenere olmayan ve Galois etkisiyle uyumlu bir eşleşmedir. Çift doğrusallık ve dejenere olmama anılan sonuçlara dayanır. $E[n] \subseteq E(K)$ ise $\mu_n \subseteq K$ olmasını gerektirir (@thm:isog-weil-properties).
- $T_\ell(E) \cong \mathbb{Z}_\ell^2$ Tate modülü, $G_{\mathbb{Q}}$'nun $\det \rho_\ell = \chi_\ell$ koşulunu sağlayan sürekli bir $\rho_\ell$ etkisini taşır (@prop:isog-galois-gl2).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[n]$ | $n$ ile çarpma dönüşümü | @sec:isog-isogenies |
| $\operatorname{Hom}(E, E')$ | $E$ eğrisinden $E'$ eğrisine giden izojeniler ve sıfır dönüşümü | @sec:isog-isogenies |
| $\deg(\phi)$ | bir $\phi$ izojenisinin derecesi | @sec:isog-degree |
| $c_\phi$ | bir $\phi$ izojenisinin $r'/s$ sabiti | @sec:isog-degree |
| $E/G$ | çekirdeği $G$ olan Vélu izojenisinin görüntü eğrisi | @sec:isog-velu |
| $\hat{\phi}$ | bir $\phi$ izojenisinin duali | @sec:isog-dual |
| $\operatorname{End}(E)$ | bir $E$ eliptik eğrisinin endomorfizma halkası | @sec:isog-endomorphisms |
| $e_n$ | $E[n]$ üzerindeki Weil eşleşmesi | @sec:isog-weil |
| $\mu_n$ | bir cebirsel kapanışta 1'in $n$. dereceden köklerinin grubu | @sec:isog-weil |
| $T_\ell(E)$ | $E$'nin $\ell$ asalındaki Tate modülü | @sec:isog-weil |
| $\rho_\ell$ | Tate modülü üzerindeki Galois etkisi | @sec:isog-weil |
