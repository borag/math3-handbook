---
title: "Özet"
source: content/P4-stochastic-processes/11-brownian-paths/summary.md
source_hash: "a2f46e86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sabit tutulan bir $s$ anından sonraki hareket, $\mathcal{F}_{s+}$'dan bağımsız bir Brown hareketidir (@prop:bpth-markov). Dolayısıyla $\mathcal{F}_{0+}$'nın her olayının olasılığı $0$ ya da $1$'dir (@thm:bpth-blumenthal) ve hemen hemen kesin olarak yolun her $(0, \varepsilon)$ aralığında sonsuz sayıda sıfırı vardır (@cor:bpth-zeros-near-zero).
- Hemen hemen kesin olarak $[0, 1]$'de $h$ süresi boyunca en büyük artım, $\sqrt{2 h \log(1/h)}$'ye bölündüğünde, $h \downarrow 0$ iken $1$'e yakınsar (@thm:bpth-levy-modulus).
- Hemen hemen kesin olarak $t \to \infty$ iken $B_t / \sqrt{2 t \log \log t}$'nin üst limiti $1$, alt limiti $-1$'dir (@thm:bpth-lil). Sabit tutulan bir $s$ anında $B_{s+h} - B_s$ artımları $h \downarrow 0$ iken $\sqrt{2 h \log \log(1/h)}$ ile aynı yasaya uyar (@cor:bpth-local-lil).
- Hemen hemen kesin olarak yol, uzunluğu pozitif olan hiçbir aralık üzerinde monoton değildir (@prop:bpth-nowhere-monotone). Hemen hemen kesin olarak her yerel maksimum kesin yerel maksimumdur ve yerel maksimumların anları sayılabilir ve yoğundur (@prop:bpth-local-maxima).
- Hemen hemen kesin olarak yolun hiçbir artış noktası yoktur (@prop:bpth-no-increase, ispatın ana hatları).
- Hemen hemen kesin olarak sıfır kümesi kapalıdır, sınırsızdır ve Lebesgue ölçüsü $0$'dır (@prop:bpth-zero-set).
- Hemen hemen kesin olarak, $t$'ye kadar $2^{-n}$'lik adımlar üzerinden mutlak artımların toplamları bütün $t > 0$ için $\sqrt{2/\pi} \, t \, 2^{n/2}$ gibi büyür (@prop:bpth-infinite-variation). Hemen hemen kesin olarak $\int_0^t B \, dB$ bir Riemann-Stieltjes integrali değildir (@ex:bpth-stieltjes).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $B$ | bir Brown hareketi | @sec:bpth-opening |
| $M(h)$ | $[0, 1]$'de $h$ süresi boyunca en büyük artım | @sec:bpth-opening |
| $\mathcal{F}_{t+}$ | $B$'nin filtrasyonunun $t$'deki sağ limiti | @sec:bpth-blumenthal |
| $g(h)$ | $\sqrt{2 h \log(1/h)}$ fonksiyonu | @sec:bpth-modulus |
| $\omega(h)$ | $[0, 1]$'de en çok $h$ kadar süre boyunca en büyük artım | @sec:bpth-modulus |
| $\psi(t)$ | $\sqrt{2 t \log \log t}$ fonksiyonu | @sec:bpth-lil |
| $M_{a,b}$ | $B$'nin $[a, b]$ üzerindeki maksimumu | @sec:bpth-nowhere |
| $S_k$ | bir rastgele yürüyüşün $k$ adım sonraki konumu | @sec:bpth-increase |
| $\mathcal{Z}$ | $B$'nin sıfır kümesi | @sec:bpth-zeros |
| $V_n(t)$ | $t$'ye kadar $2^{-n}$'lik adımlar üzerinden mutlak artımların toplamı | @sec:bpth-variation |
