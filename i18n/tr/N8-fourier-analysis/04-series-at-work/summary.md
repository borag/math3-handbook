---
title: "Özet"
source: content/N8-fourier-analysis/04-series-at-work/summary.md
source_hash: "d568d774"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Wirtinger eşitsizliği: $\mathbb{T}$ üzerinde sürekli, parçalı $C^1$ ve ortalaması $0$ olan bir fonksiyon için $\lVert f \rVert_2 \le \lVert f' \rVert_2$ olur ve eşitlik yalnızca $a \cos\theta + b \sin\theta$ için sağlanır (@thm:fwrk-wirtinger). $[0, \pi]$ üzerinde uçlarda sıfır koşuluyla ekstremal fonksiyon $\sin x$'tir (@prop:fwrk-wirtinger-interval).
- $2\pi$ periyotlu kapalı bir $z$ eğrisi için $\frac{1}{2\pi} \int |z'|^2 = \sum n^2 |c_n|^2$'dir ve işaretli alan $\pi \sum n |c_n|^2$'dir (@prop:fwrk-area). Sabit hızla dolaşılan bir eğri için bu, Hurwitz'in $L^2 - 4\pi A = 4\pi^2 \sum (n^2 - n) |c_n|^2$ özdeşliğini ve böylece $4\pi A \le L^2$ izoperimetrik eşitsizliğini verir; eşitlik yalnızca çemberler için sağlanır (@thm:fwrk-isoperimetric).
- Her aralık kesir kısımlarından hak ettiği payı aldığında bir dizi $1$ modülünde düzgün dağılımlıdır (@def:fwrk-uniform-distribution). Weyl ölçütü gereğince $e^{2\pi i k x}$ dalgalarını test etmek yeter (@thm:fwrk-weyl-criterion). İrrasyonel bir $\alpha$'nın $n\alpha$ katları testi bir geometrik toplamla geçer (@thm:fwrk-equidistribution). Weyl bunu, $p$ polinomunun sabit terimden başka bir katsayısı irrasyonel olduğunda $p(n)$ için de ispatladı (@prop:fwrk-polynomial-sequences).
- $2^n$'nin ilk basamağının $d$ olma sıklığının limiti $\log_{10}(1 + \frac1d)$'dir, dolayısıyla kuvvetlerin $\%30.1$'i $1$ ile başlar (@cor:fwrk-benford).
- Çember üzerinde ısı denklemi, katsayılar $e^{-n^2 t}$ ile çarpılarak çözülür (@eq:fwrk-heat-series). Toplanabilir katsayılar için çözüm $t > 0$ iken pürüzsüzdür, başlangıç değerlerini sürekli olarak alır, maksimum ilkesine uyar ve başka çözüm yoktur (@thm:fwrk-heat).
- Çözüm $H_t * f$'dir; burada $H_t = \sum e^{-n^2 t} e^{in\theta}$ çember üzerinde ısı çekirdeğidir (@def:fwrk-heat-kernel). $(H_t)$ ailesi $t \to 0$ iken bir iyi çekirdekler ailesidir (@prop:fwrk-heat-kernel-good), dolayısıyla her sürekli $f$ için $H_t * f \to f$ olur.
- $T_N = 2F_{2N+1} - F_N$ de la Vallée Poussin çekirdeği, $|n| \le N + 1$ olan katsayıları tam olarak korur (@def:fwrk-vallee-poussin). $f$'nin türevi olan bir noktada $(T_N * f)'$ en çok $\log N$ gibi büyür (@prop:fwrk-vallee-poussin). $T_{b^n - 1}$ Weierstrass serisini $n$ indisli teriminden sonra kestiğinden, bir $b \ge 2$ tam sayısı ve $ab > 1$ için Weierstrass fonksiyonunun hiçbir noktada türevi yoktur (@thm:fwrk-nowhere).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{A}(z)$ | kapalı bir $z$ eğrisinin işaretli alanı, $x y' - y x'$ ifadesinin bir periyot üzerindeki integralinin yarısı | @sec:fwrk-isoperimetric |
| $H_t$ | $t$ anında çember üzerinde ısı çekirdeği, $e^{-n^2 t} e^{i n \theta}$'ların bütün $n$'ler üzerinden toplamı | @sec:fwrk-heat-kernel |
| $T_N$ | de la Vallée Poussin çekirdeği $2 F_{2N+1} - F_N$ | @sec:fwrk-nowhere |
