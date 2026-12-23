---
title: "Özet"
source: content/D4-probabilistic-method/06-dependent-random-choice/summary.md
source_hash: "e59ef3a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bağımlı rastgele seçim, birkaç rastgele köşenin ortak komşuluğu $A$'yı alır. Bir $S$ kümesi $(\lvert N(S) \rvert / n)^t$ olasılıkla $A$'nın içindedir, bu yüzden az sayıda ortak komşusu olan kümeler nadiren $A$'nın içindedir.
- $d^t / n^{t-1} - \binom{n}{r} (m/n)^t \ge a$ ise, $n$ köşeli ve ortalama derecesi $d$ olan bir çizgenin, en az $a$ köşeli ve herhangi $r$ köşesinin en az $m$ ortak komşusu olan bir $U$ kümesi vardır. İspat, $A$'daki her kötü kümeden bir köşe siler.
- $\lvert U \rvert \ge \max(a, r)$ olan bir $U$ kümesinin herhangi $r$ köşesinin $a + b$ ortak komşusu varsa, açgözlü bir dönüşüm $H$'yi gömer. Burada $H$, $a$ ve $b$ köşeli parçaları olan iki parçalı bir çizgedir ve ikinci parçanın her köşesinin en çok $r$ komşusu vardır.
- $h$ köşeli böyle bir iki parçalı $H$ çizgesi için $\operatorname{ex}(n, H) < h \, n^{2 - 1/r}$'dir. $K_{s,t}$ için lemma, Kővári, Sós ve Turán'ın sınırını yaklaşık 2 olan sabit bir çarpan farkıyla verir.
- $n$ köşeli ve en büyük derecesi $\Delta$ olan her iki parçalı $H$ çizgesi için $r(H) \le \Delta \, 2^{\Delta + 3} n$'dir. İspat kötü kümeleri tutar ve gömmeyi onların çevresinden dolaştırır. Küpler için $r(Q_d) \le d \, 2^{2d+3}$'tür.
- $n$ köşeli ve $\varepsilon n^2$ ayrıtlı bir çizge, her $k \le \varepsilon^{3/2} \sqrt{n}$ için $K_k$'nin 1-altbölüntüsünü içerir. Alon, Krivelevich ve Sudakov $\varepsilon \sqrt{n}$ mertebesine ulaştı.
- $r = 2$ için lemma, $n^{3/2}/2$'den az ayrıtı olan çizgeler için hiçbir şey vermez. Erdős'ün dejenere çizgeler üzerine sanısı ve $r(Q_d) = O(2^d)$ sınırı hâlâ çözülmemiş sorulardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $N(S)$ | bir S köşe kümesinin ortak komşuluğu | @sec:drch-opening |
| $r(H)$ | bir H çizgesinin Ramsey sayısı | @sec:drch-ramsey |
| $Q_d$ | 2^d köşeli, d boyutlu küp | @sec:drch-ramsey |
