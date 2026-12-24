---
title: "Özet"
source: content/N8-fourier-analysis/02-convergence-summability/summary.md
source_hash: "882fc559"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Fourier serisinin kısmi toplamları, $D_N(t) = \frac{\sin ((N + \frac12) t)}{\sin (t/2)}$ Dirichlet çekirdeğiyle $S_N f = D_N * f$'dir (@def:fejr-dirichlet-kernel, @prop:fejr-dirichlet-formula). Çekirdeğin $L_N$ Lebesgue sabitleri, yani $|D_N|$'nin ortalamaları, $\frac{4}{\pi^2} \log N$ gibi büyür ve $L_{10} = 2.2234$'tür (@eq:fejr-lebesgue-bounds).
- Bir noktadaki yakınsaklık yalnızca $f$'nin o nokta yakınındaki değerlerine bağlıdır (@prop:fejr-localization). Dini testi (@thm:fejr-dini) ve sınırlı değişim için Dirichlet ve Jordan'ın testi (@thm:fejr-jordan) yakınsaklık verir; bir sıçramada limit, iki tek yönlü limitin ortalamasıdır.
- İyi bir çekirdeğin ortalaması $1$'dir, $|K_n|$'nin ortalamaları sınırlıdır ve $0$'ın her komşuluğunun dışındaki kütlesi $0$'a yakınsar (@def:fejr-good-kernel). İyi çekirdeklerle evrişim, sürekli $f$ için düzgün, $f \in L^p$ için $L^p$'de ve sınırlı bir $f$'nin her süreklilik noktasında yakınsar (@thm:fejr-good-kernel).
- Kısmi toplamların Cesàro ortalamaları olan $\sigma_N f$ Fejér ortalamaları, $F_N(t) = \frac{1}{N + 1} \frac{\sin^2 ((N + 1) t/2)}{\sin^2 (t/2)}$ pozitif Fejér çekirdeğiyle $F_N * f$'dir (@def:fejr-fejer-kernel, @prop:fejr-fejer-formula).
- Fejér teoremi: sürekli bir fonksiyonun Fejér ortalamaları ona düzgün yakınsar (@thm:fejr-fejer). Demek ki trigonometrik polinomlar yoğundur ve sürekli bir fonksiyon katsayılarıyla belirlenir. Ortalamalar her Lebesgue noktasında, dolayısıyla hemen her yerde yakınsar (@cor:fejr-lebesgue-points).
- Bir Fourier serisinin Abel ortalamaları onun Poisson integralidir, $P_r$ iyi bir çekirdektir ve bu yüzden Poisson integrali diskin Dirichlet problemini çözer (@prop:fejr-poisson-good, @cor:fejr-dirichlet-problem). Cesàro toplanabilir bir seri aynı toplama Abel toplanabilirdir (@prop:fejr-cesaro-abel).
- Kare dalganın kısmi toplamları sıçramayı aşar: maksimumları, $\frac{\pi}{N + 1}$ noktalarında, $\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$'e yakınsar (@thm:fejr-gibbs). Aşma, parçalı pürüzsüz bir fonksiyonun her sıçramasında, sıçramanın yaklaşık $\%9$'udur; Fejér ortalamaları aşma yapmaz.
- Bantları ayrık olan $2 \sin (m\theta) \sum_{k \le n} \frac{\sin k\theta}{k}$ blokları, Fourier serisi $0$'da ıraksayan sürekli bir fonksiyon verir (@thm:fejr-divergent). Kolmogorov'un integrallenebilir fonksiyonunun serisi hemen her yerde ıraksar; Carleson ise $L^2$ için hemen her yerde yakınsaklığı ispatladı (@rem:fejr-kolmogorov, @rem:fejr-carleson).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D_n$ | $n$ mertebeli Dirichlet çekirdeği, $e^{ikt}$'nin $\lvert k \rvert \le n$ üzerinden toplamı | @sec:fejr-dirichlet |
| $L_n$ | $n$ mertebeli $L_n$ Lebesgue sabiti, $\lvert D_n \rvert$'nin çember üzerindeki ortalaması | @sec:fejr-dirichlet |
| $F_n$ | $n$ mertebeli Fejér çekirdeği, $D_0, \dots, D_n$'nin ortalaması | @sec:fejr-fejer |
| $\sigma_N f$ | $f$'nin $N$-inci Fejér ortalaması, $S_0 f, \dots, S_N f$ kısmi toplamlarının ortalaması | @sec:fejr-fejer |
| $\operatorname{Si}$ | sinüs integrali, $\operatorname{Si}(x)$, $\sin(t)/t$'nin 0'dan $x$'e integrali | @sec:fejr-gibbs |
