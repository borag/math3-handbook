---
title: Özet
source: content/C7-combinatorial-optimization/04-flows-cuts/summary.md
source_hash: "921e6ad0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kesirli bir kesim, akış programının bir dual çözümüdür. Bir $\theta$ yüksekliğindeki bir kesim ondan daha pahalı değildir (@thm:fcut-lp-duality).
- Bir akış, en çok $m$ yolun ve döngünün toplamıdır; akış tam değerliyse miktarlar tam sayıdır (@thm:fcut-decomposition).
- İtme ve yeniden etiketleme bir ön akış ve yükseklikler tutar ve $O(n^2 m)$ adımda bir en büyük akış bulur (@thm:fcut-push-relabel).
- Bir akış ancak ve ancak $D_f$'de negatif döngü yoksa en ucuzdur; bu da ancak ve ancak indirgenmiş maliyetlerin işaretlerini doğru yapan fiyatlar varsa doğrudur (@thm:fcut-optimality).
- Ardışık en kısa yollar, yol üzerindeki her değer için bir en ucuz akış verir (@thm:fcut-successive). Atama problemi $n$ en kısa yol gerektirir.
- Ortalaması en küçük olan döngüleri gidermek, bütün gerçek veriler için $O(n m^2 \log n)$ tur gerektirir (@thm:fcut-mean-cycle).
- Kesişen kesimlerin yerine kesişmeyenler konabilir (@lem:fcut-cut-submodular). Demek ki $n - 1$ ayrıtlı bir ağaç, her iki köşe arasında bir en küçük kesim gösterir ve onu $n - 1$ akış bulur (@thm:fcut-gomory-hu).
- En büyük bitişiklik sıraları, akış kullanmadan bir global en küçük kesim bulur (@thm:fcut-stoer-wagner).
- Rastgele daraltma, sabit bir global en küçük kesimi en az $\frac{2}{n(n-1)}$ olasılıkla döndürür. Demek ki bunlardan en çok $\frac{n(n-1)}{2}$ tane vardır (@thm:fcut-karger).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $u(a)$ | $a$ yayının ya da ayrıtının kapasitesi | @sec:fcut-program |
| $\operatorname{ex}_f(v)$ | $v$'nin fazlalığı: $f$'nin getirdiğinden götürdüğü çıkarılınca kalan | @sec:fcut-program |
| $D_f$ | $f$ akışının artık ağı | @sec:fcut-program |
| $\bar a$ | artık ağda $a$ yayının ters yayı | @sec:fcut-program |
| $U_\theta$ | $\theta$ yüksekliğinin altındaki köşelerin kümesi | @sec:fcut-program |
| $h(v)$ | $v$ köşesinin yüksekliği | @sec:fcut-push-relabel |
| $b(v)$ | $v$ köşesinin arzı | @sec:fcut-costs |
| $c(f)$ | bir $f$ akışının maliyeti, yani $c(a) f(a)$ maliyetlerinin toplamı | @sec:fcut-costs |
| $\gamma(k)$ | değeri $k$ olan bir akışın en küçük maliyeti | @sec:fcut-successive |
| $\varepsilon(f)$ | $D_f$'de indirgenmiş maliyetlerin en az $-\varepsilon$ olduğu en küçük $\varepsilon$ | @sec:fcut-mean-cycle |
| $\lambda(x, y)$ | $x$ ile $y$ arasındaki bir en küçük kesimin kapasitesi | @sec:fcut-opening |
| $\lambda(G)$ | $G$'nin bir global en küçük kesiminin kapasitesi | @sec:fcut-global |
