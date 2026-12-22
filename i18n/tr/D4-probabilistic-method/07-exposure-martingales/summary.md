---
title: "Özet"
source: content/D4-probabilistic-method/07-exposure-martingales/summary.md
source_hash: "bd990d6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $G(n, p)$'nin bir $f$ fonksiyonunun ayrıt ve köşe açığa çıkarma martingalleri, ikilileri ya da köşeleri birer birer açığa çıkarır. Bunlar Doob martingalleridir ve Lipschitz olan bir $f$, büyüklüğü en çok 1 olan adımlar verir.
- Sınırlı farklar eşitsizliği: $k$ koordinatının değişmesi $f$'yi en çok $c_k$ değiştiriyorsa, $C = \sum_k c_k^2$ ile $f - \mathbb{E}f$'nin $t$'deki her kuyruğu en çok $e^{-2t^2/C}$'dir. Çizgeler için, ayrıt Lipschitz fonksiyonlarda $\sqrt{N}$, köşe Lipschitz fonksiyonlarda $\sqrt{n}$ büyüklüğünde pencereler verir.
- $\alpha > 5/6$ ile $p = n^{-\alpha}$ için, yüksek olasılıkla küçük kümelerin ürettiği çizgeler 3-boyanabilirdir ve $\chi(G(n, p))$ yüksek olasılıkla ardışık dört değerden birini alır.
- $G(n, p)$'nin bağımsızlık sayısı beklenen değerine $O(\sqrt{n})$ kadar yakındır; bir çarpım uzayında ölçüsü en az $\varepsilon$ olan bir küme verildiğinde, ölçüsü en çok $\varepsilon$ olan bir parça dışındaki bütün noktaların bu kümeye Hamming uzaklığı en çok $\sqrt{2N \ln(1/\varepsilon)}$'dur.
- Talagrand eşitsizliği: $\mathbb{P}(A) \, \mathbb{P}(d_T(\xi, A) \ge t) \le e^{-t^2/4}$; sınırda $N$ yoktur. Lipschitz olan sertifikalanabilir bir fonksiyonun, $m$ ortancası etrafında ölçeği $\sqrt{m}$ olan kuyrukları vardır.
- Rastgele bir permütasyonun en uzun artan alt dizisinin uzunluğu $L_n$ için $\mathbb{E} L_n \ge \sqrt{n}$'dir ve ortanca en çok $3\sqrt{n}$'dir; $0 < s \le n^{1/4}$ için $L_n$'nin ortancasına uzaklığı en az $1 - 4e^{-s^2/16}$ olasılıkla $s n^{1/4}$'ten küçüktür. Gerçek yayılımı $n^{1/6}$ mertebesindedir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d_H(x, A)$ | bir $x$ noktasının bir $A$ kümesine Hamming uzaklığı | @sec:expo-applications |
| $d_T(x, A)$ | bir $x$ noktasından bir $A$ kümesine dışbükey uzaklık | @sec:expo-talagrand |
| $L_n$ | $[n]$'nin rastgele bir permütasyonunun bir en uzun artan alt dizisinin uzunluğu | @sec:expo-lis |
