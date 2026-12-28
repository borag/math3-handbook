---
title: "Özet"
source: content/C7-combinatorial-optimization/09-submodular-functions/summary.md
source_hash: "8e551e2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Küme büyüdüğünde bir elemanın ek değeri büyümüyorsa kümeler üzerindeki bir fonksiyon alt modülerdir (@def:subm-submodular, @prop:subm-diminishing). Kesimler, kapsama, ranklar ve entropi örneklerdir (@ex:subm-families).
- Açgözlü algoritma, taban politopu üzerindeki en büyük $wx$'i bulur. Politopun köşeleri elemanların sıralarından gelir ve $f$ tam sayılıysa onlar da tam sayılıdır (@thm:subm-greedy).
- Lovász genişlemesi ancak ve ancak $f$ alt modüler ise dışbükeydir ve küp üzerindeki en küçük değeri, $f$'nin kümeler üzerindeki en küçük değeriyle aynıdır (@thm:subm-convex).
- En küçük $f(S)$, taban politopu üzerindeki en büyük $x^-(E)$'dir. Demek ki bir $x$ noktası, bir kümenin bir en küçük küme olduğunu ispatlar (@thm:subm-min-max). Kaynağıyla ifade edilen bir teorem gereğince bir en küçük küme polinom zamanda bulunabilir (@prop:subm-polynomial).
- En küçük normlu noktanın elemanlarının işaretleri, en küçük kümelerin en küçüğünü ve en büyüğünü verir (@thm:subm-minimum-norm).
- Ona yakın bir noktanın sıralanmış elemanları, değeri minimumun en çok $\sqrt{n \varepsilon / 2}$ üzerinde olan bir küme verir (@prop:subm-rounding). Tam sayılarla bu, sonucu kesin olarak bulan bir yöntem verir (@alg:subm-minimum-norm).
- İki alt modüler fonksiyon için en büyük ortak toplam, en küçük $f_1(S) + f_2(E \setminus S)$'dir (@thm:subm-polymatroid-intersection).
- Alt modüler bir fonksiyon ile daha küçük olan süpermodüler bir fonksiyonun arasında modüler bir fonksiyon vardır ve ikisi de tam sayılıysa o da tam sayılıdır (@thm:subm-discrete-separation).
- En çok $k$ elemanla ulaşılan en büyük değeri bulmak zordur (@prop:subm-coverage-hard). Monoton bir $f$ için açgözlü seçim onun $1 - 1/e$ katına ulaşır (@thm:subm-greedy-max).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P(f)$ | bütün $S$'ler için $x(S) \le f(S)$ olan $x$ vektörleri | @sec:subm-base |
| $B(f)$ | $f$'nin taban politopu: $P(f)$'de $x(E) = f(E)$ olan $x$'ler | @sec:subm-base |
| $E_i$ | $E$'nin bir sırasının ilk $i$ elemanının kümesi | @sec:subm-base |
| $\hat f$ | $f$'nin Lovász genişlemesi | @sec:subm-lovasz-extension |
| $x^-(S)$ | $e \in S$ olan negatif $x_e$'lerin toplamı | @sec:subm-minimization |
| $x^*$ | $B(f)$'nin en küçük normlu noktası | @sec:subm-minimum-norm |
| $\varepsilon$ | $B(f)$'nin bir noktasının dualite boşluğu | @sec:subm-minimum-norm |
| $\operatorname{opt}$ | $S$'de en çok $k$ eleman varken en büyük $f(S)$ | @sec:subm-maximization |
