---
title: "Özet"
source: content/P4-stochastic-processes/10-brownian-construction/summary.md
source_hash: "7cb57a06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sonlu boyutlu dağılımlar yolların sürekli olup olmadığını belirlemez. Bir modifikasyon, süreçle sabit tutulan her bir anda uyuşur; ayırt edilemez süreçler ise bütün yol boyunca uyuşur. Hemen hemen kesin olarak sağdan sürekli yollar için iki kavram aynıdır (@prop:bmc-indistinguishable).
- $\beta > 0$ ile her $[0, T]$ üzerinde $\mathbb{E} \lvert X_t - X_s \rvert^\alpha \le C_T \lvert t - s \rvert^{1 + \beta}$ ise $X$'in, $[0, T]$ üzerinde $\beta/\alpha$'nın altındaki her mertebeden Hölder sürekli olan sürekli bir modifikasyonu vardır (@thm:bmc-kolmogorov-chentsov). İspat, dyadik ızgaralar boyunca zincirleme yapar.
- Brown hareketi, genişleme teoremi ve $3 \lvert t - s \rvert^2$ dördüncü momenti gereğince vardır (@thm:bmc-existence). Yollarının $[0, T]$ üzerinde $\frac12$'nin altındaki her Hölder mertebesi vardır (@cor:bmc-holder) ve hiçbir aralıkta $\frac12$ ya da daha büyük bir mertebesi yoktur (@prop:bmc-not-holder, @prop:bmc-half).
- Katsayıları bağımsız normal olan Wiener serisi hemen hemen kesin olarak $[0, 1]$ üzerinde düzgün yakınsar ve toplamı bir Brown hareketidir (@thm:bmc-wiener-series).
- Bir ortogonal matris, $d$ boyutlu bir Brown hareketini aynı dağılıma sahip bir Brown hareketine gönderir (@prop:bmc-rotation).
- $C[0, \infty)$ bir Polonya uzayıdır ve Borel kümelerini koordinatlar üretir (@prop:bmc-borel-cylinder).
- $[0, 1]^d$ üzerinde $1 + \beta$'nın yerini $d + \beta$ üssü alır (@thm:bmc-chentsov-fields). Merkezlenmiş bir Gauss alanı için, artımların en çok $c \lvert t - s \rvert^{2H}$ olan bir varyansı, $H$'nin altındaki her mertebeyi verir (@cor:bmc-continuous-examples).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $B$ | bir Brown hareketi | @sec:bmc-opening |
| $\tilde{X}$ | $X$ sürecinin bir modifikasyonu | @sec:bmc-chentsov |
| $\alpha, \beta$ | moment koşulundaki üsler | @sec:bmc-chentsov |
| $\gamma$ | bir Hölder mertebesi | @sec:bmc-chentsov |
| $D_n$ | inceliği $2^{-n}$ olan dyadik ızgara | @sec:bmc-chentsov |
| $M_n$ | bir yolun $D_n$ üzerindeki en büyük adımı | @sec:bmc-chentsov |
| $\xi_k$ | Wiener serisinin normal katsayıları | @sec:bmc-wiener-series |
| $\rho$ | $C[0, \infty)$'un metriği | @sec:bmc-dimensions |
| $\mathcal{C}$ | $C[0, \infty)$ üzerinde koordinatların σ-cebiri | @sec:bmc-dimensions |
| $H$ | artımlar üzerindeki bir sınırın üssü | @sec:bmc-fields |
