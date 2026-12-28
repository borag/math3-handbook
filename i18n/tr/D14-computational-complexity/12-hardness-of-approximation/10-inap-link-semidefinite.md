---
title: "Bağlantı: yarı tanımlı programlar"
source: content/D14-computational-complexity/12-hardness-of-approximation/10-inap-link-semidefinite.md
source_hash: "96a15433"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım C4 Optimizasyon cildinin okurları içindir. Bu kitabın başka hiçbir kısmı bu kısma dayanmaz.

## Dual, kesimi sınırlar {#sec:inap-link-dual-bound link=C4}

@ex:inap-five-cycle içinde, hiçbir vektör seçiminin $4.5225$'ten daha iyi olmadığını ispatladık. Her çizge için böyle bir ispat vardır ve dual programdan (@def:ipm-sdp) gelir. $L$ şu koşulu sağlayan simetrik matris olsun:
$$
x^{\mathsf{T}} L x = \sum_{ij \in E} w_{ij} (x_i - x_j)^2 \qquad \text{şu değerler için: } x \in \mathbb{R}^n .
$$
Matrisi $X_{ij} = \langle v_i, v_j \rangle$ olan $v_1, \dots, v_n$ birim vektörleri için @eq:inap-vector-program programının değeri $\frac14 \langle L, X \rangle$'tir. Demek ki program ve duali şunlardır:
$$
\text{en büyükle: } \tfrac14 \langle L, X \rangle, \ X_{ii} = 1, \ X \succeq 0, \qquad \text{en küçükle: } \sum_{i=1}^n y_i, \ \operatorname{diag}(y) - \tfrac14 L \succeq 0 .
$$
Uygun bir $y$ her kesimi doğrudan sınırlar. $x_i$ işaretleri için kesimin ağırlığı $\frac14 x^{\mathsf{T}} L x \leq \sum_i y_i x_i^2 = \sum_i y_i$'dir. Bu, @thm:ipm-sdp-duality teoreminin birinci kısmıdır. İkinci kısım için kesin uygun noktalar gerekir: $X = I$ ve elemanları büyük ve eşit olan bir $y$. Demek ki iki programın da çözümleri vardır ve değerleri eşittir.

$\lambda$, $L$'nin en büyük özdeğeriyse $y_i = \lambda/4$ uygundur. Demek ki
$$
\mathrm{maxcut}(G) \leq \mathrm{sdp}(G) \leq \frac{n \lambda}{4} .
$$ {#eq:inap-eigenvalue-bound}
Beş köşeli döngü için bu sınıra ulaşılır. Başka çizgeler için en iyi $y$'nin elemanları farklı olabilir.

Bu bölümün amacı için dualin ikinci bir yararı vardır. Bir kesimi uygun bir $y$ ile birlikte çıktı veren bir algoritma, cevabının iyi olduğunun bir *ispatını* verir. Kimsenin rastgele bitlere güvenmesi gerekmez: kesimin ağırlığını hesaplayın, $\operatorname{diag}(y) - \frac14 L$'nin pozitif yarı tanımlı olduğunu kontrol edin ve bölün. $w(E) > 0$ ise @thm:inap-goemans-williamson ve güçlü dualite gereğince, oranı en az $0.878$ olan bir kesim ve bir $y$ vardır.

C4 böyle programları iç nokta yöntemleriyle çözer ve Kısım 9.7'sinde pozitif yarı tanımlı matrisler konisi için $-\log \det X$ bariyeri vardır. @eq:inap-accuracy arkasındaki elipsoit yöntemi, girdinin uzunluğuna göre bir zaman sınırına giden daha eski yoldur.

::: check chk:inap-link-semidefinite
1. Ağırlıkları $1$ olan bir üçgen için $L$'yi ve en büyük özdeğerini hesaplayın. @eq:inap-eigenvalue-bound hangi sınırı verir?
2. Bir ayrıtı ve ayrıtı olmayan üçüncü bir köşesi olan bir çizge için, toplamı $1$ olan uygun bir $y$ bulun. $n\lambda/4$ ile karşılaştırın.
:::
