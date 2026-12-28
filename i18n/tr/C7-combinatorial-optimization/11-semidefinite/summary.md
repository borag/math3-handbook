---
title: Özet
source: content/C7-combinatorial-optimization/11-semidefinite/summary.md
source_hash: "e5425885"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Pozitif yarı tanımlı bir matris bir iç çarpım tablosudur ve rankı boyutların sayısıdır (@prop:sdpr-gram).
- Bir kesimin işaretlerinin yerine birim vektörler koyun. Programın değeri her kesim için bir üst sınırdır; dualin her olurlu çözümünün değeri de öyledir (@prop:sdpr-cut-duality).
- Rastgele bir düzlem iki birim vektörü, açının $\pi$'ye oranı olan olasılıkla ayırır (@lem:sdpr-angle).
- $w \ge 0$ ağırlıkları için rastgele düzlem, ortalama olarak programın değerinin en az $\alpha_{\mathrm{GW}} > 0.878$ katını verir (@thm:sdpr-goemans-williamson). Negatif ağırlıklar için bu geçerli değildir.
- Sabit, 133.56 derecelik açıdan gelir (@prop:sdpr-constant). Bu programla hiçbir ispat daha iyisini yapamaz.
- Laplace matrisinin en büyük özdeğeri $\frac{n\lambda}{4}$ sınırını verir. Döngülerde olduğu gibi (@prop:sdpr-cycle), simetriler her köşeyi her öbür köşeye götürüyorsa bu sınır kesindir (@prop:sdpr-eigenvalue-bound).
- Küçük bir hatası olan bir cevap onarılabilir ve onarım az şeye mal olur (@prop:sdpr-accuracy). En az bir optimal çözümün rankı $\sqrt{2n}$'nin altındadır (@thm:sdpr-low-rank).
- Pozitif yarı tanımlı her matris için oran $\frac2\pi$'dir (@thm:sdpr-nesterov). “Doğru” için bir vektörle $\alpha_{\mathrm{GW}}$ sabiti en çok iki literalli tümceler için de geçerlidir (@thm:sdpr-max-2sat).
- Bir çizgenin üç renkle bir boyaması varsa rastgele düzlemler $O(\Delta^{0.631} \log n)$ renkli bir boyama bulur (@thm:sdpr-coloring).
- Satır adımları vektörler verir ve dual sayıların kesin bir testi, yuvarlama hatalarının bozamadığı bir sınır verir (@alg:sdpr-low-rank).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $w_{ij}$, $W$ | $ij$ ayrıtının ağırlığı ve bütün ağırlıkların toplamı | @sec:sdpr-opening |
| $\delta(U)$, $\operatorname{opt}$ | tam olarak bir ucu $U$'da olan ayrıtların kümesi ve optimal değer, burada bir kesimin en büyük ağırlığı | @sec:sdpr-opening |
| $v_i$, $v_i \cdot v_j$ | $i$ köşesinin birim vektörü ve bir iç çarpım | @sec:sdpr-opening |
| $\operatorname{sdp}(G, w)$ | vektör programının değeri | @sec:sdpr-vectors |
| $L$, $d_i$ | ağırlıklı Laplace matrisi ve ağırlıklı derece | @sec:sdpr-vectors |
| $s_i$ | $i$'nin komşularının vektörlerinin ağırlıklı toplamı | @sec:sdpr-vectors |
| $g$ | elemanları bağımsız standart normal olan bir vektör | @sec:sdpr-rounding |
| $\theta_{ij}$ | $v_i$ ile $v_j$ arasındaki açı | @sec:sdpr-rounding |
| $\alpha_{\mathrm{GW}}$, $\theta^*$ | $0.87856\ldots$ sabiti ve ona ulaşılan açı | @sec:sdpr-bound |
