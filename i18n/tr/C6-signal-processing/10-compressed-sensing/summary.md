---
title: "Özet"
source: content/C6-signal-processing/10-compressed-sensing/summary.md
source_hash: "c208ac0a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sıkıştırılmış algılama, seyrek bir vektörü az sayıda doğrusal ölçümden, sabit tutulan bir ölçüm matrisiyle, taban takibiyle geri kazanır. $256$ elemanından $8$'i sıfırdan farklı olan süregelen vektör $64$ rastgele ölçümden geri gelir (@ex:cpsr-vector).
- Taban takibi, ancak ve ancak matrisin $k$ mertebeli sıfır uzayı özelliği varsa bütün $k$-seyrek vektörleri geri kazanır (@def:cpsr-null-space-property, @thm:cpsr-null-space).
- $\delta_k$ kısıtlı izometri sabiti, bir matrisin $k$-seyrek vektörlerin uzunluklarını korumaktan ne kadar uzak olduğunu ölçer (@def:cpsr-isometry). Birim sütunlar için $\delta_k \le (k-1)\mu$'dür (@prop:cpsr-coherence). Destekleri ayrık olan seyrek vektörlerin görüntüleri neredeyse ortogonaldir (@lem:cpsr-disjoint).
- $\delta_{2k} < \frac13$ ise taban takibi her $k$-seyrek vektörü geri kazanır (@thm:cpsr-exact-recovery). $\delta_{2k} < \sqrt2 - 1$ ise hata, bütün vektörler ve hatası en çok $\varepsilon$ olan veriler için en çok $C_0 \frac{\sigma_k(x)_1}{\sqrt k} + C_1 \varepsilon$'dur (@thm:cpsr-stable-recovery).
- Rastgele bir matris tek bir vektörün uzunluğunu yüksek olasılıkla korur (@lem:cpsr-concentration). Bir ağ ve birleşim sınırı bunu, $\frac{24}{\delta^2} \big( s \log \frac{9eN}{s} + \log \frac2\eta \big)$ satırla, bütün $s$-seyrek vektörlere genişletir (@lem:cpsr-net, @lem:cpsr-subspace, @thm:cpsr-gaussian). Rastgele işaretler aynı koşulu sağlar (@prop:cpsr-signs).
- Bütün $2k$-seyrek vektörler için taban takibi en az $\frac{1}{\log 9} k \log \frac{N}{4k}$ ölçüm gerektirir (@lem:cpsr-packing, @thm:cpsr-lower-bound). Prony yöntemi yalnızca $2k$ kesin sayı gerektirir, ama kararlı değildir (@prop:cpsr-prony, @alg:cpsr-prony).
- Fourier matrisinin rastgele satırları da işler (@prop:cpsr-fourier). ADMM taban takibini ucuz adımlarla çözer (@alg:cpsr-basis-pursuit), yinelemeli sert eşikleme ise her adımda hatayı $2\delta_{3k}$ ile çarpar (@alg:cpsr-hard-thresholding, @thm:cpsr-hard-thresholding).
- Deneylerde başarı, $m = k \log \frac{eN}{k}$ yakınındaki dar bir bölgede başarısızlığa dönüşür (@fig:cpsr-transition).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $h_S$ | $S$ üzerinde $h$ ile aynı olan ve başka her yerde 0 olan vektör | @sec:cpsr-opening |
| $S^c$ | $S$'de olmayan indislerin kümesi | @sec:cpsr-opening |
| $\delta_k$ | $k$ mertebeli kısıtlı izometri sabiti | @sec:cpsr-isometry |
| $C_0$, $C_1$ | kararlı geri kazanmadaki sabitler | @sec:cpsr-stable |
| $\lVert w \rVert_A$ | görüntüsü $w$ olan bir vektörün en küçük 1-normu | @sec:cpsr-lower |
| $H_n$ | Prony yönteminde $y_{i+j}$ sayılarının matrisi | @sec:cpsr-lower |
| $H_k(u)$ | $u$'nun büyüklüğü en büyük olan $k$ elemanı, ötekilerin yerinde 0 ile | @sec:cpsr-algorithms |
