---
title: Özet
source: content/F14-monoidal-categories/07-enriched-categories/summary.md
source_hash: "60a9df30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $\mathcal{V}$ monoidal kategorisi üzerinde zenginleştirilmiş bir kategorinin hom nesneleri $\mathcal{V}$ içindedir (@def:enrc-category). Küçük olanlar, funktörler ve dönüşümlerle bir 2-kategori oluşturur (@prop:enrc-two-category). Karşıtlar ve çarpımlar bir örgü gerektirir (@prop:enrc-opposite).
- Toplam ile $[0, \infty]$ üzerinde küçük zenginleştirilmiş kategoriler Lawvere metrik uzaylarıdır, zenginleştirilmiş funktörler ise uzaklığı büyütmeyen dönüşümlerdir (@prop:enrc-metric).
- Bir gevşek monoidal funktör tabanı değiştirir ve örgü gerekmez (@thm:enrc-change).
- Bir kapalı monoidal kategori kendi içinde zenginleştirilmiştir (@thm:enrc-self). Simetri ve küçük limitler varsa, küçük bir kategori üzerindeki iki funktör arasındaki dönüşümler $\mathcal{V}$'nin bir nesnesini oluşturur (@prop:enrc-functor-category).
- Zayıf Yoneda lemması, $I \to F(a)$ noktalarıyla birebir bir eşlemedir (@thm:enrc-weak-yoneda). Güçlüsü $\mathcal{V}$'nin bir izomorfizmasıdır (@thm:enrc-strong-yoneda). Uzaklıklar için $d(x, y) = \sup_z (d(z, y) - d(z, x))^+$'dır (@cor:enrc-kuratowski).
- Çarpımlar ve eşitleyiciler konik olduğunda, bir ağırlıklı limit, kotensörlerin çarpımlarının bir eşitleyicisidir (@thm:enrc-weighted).
- Bir metrik uzay üzerindeki eşlenik çiftler, onun tamlamasının noktalarıdır (@thm:enrc-cauchy).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{A}(a, b)$ | $\mathcal{V}$ üzerinde zenginleştirilmiş bir $\mathcal{A}$ kategorisinin hom nesnesi | @sec:enrc-categories |
| $f \cdot g$ | hom nesnelerine giden iki morfizmanın $M \circ (f \otimes g)$ bileşkesi | @sec:enrc-categories |
| $j_a$ | bir zenginleştirilmiş kategorinin $I \to \mathcal{A}(a, a)$ birimi | @sec:enrc-categories |
| $(v - u)^+$ | $[0, \infty]$'un iç hom'u; $\max(v - u, 0)$'a, $u = \infty$ için $0$'a eşittir | @sec:enrc-lawvere |
| $F_* \mathcal{A}$ | $\mathcal{A}$'nın bir $F$ gevşek monoidal funktörü boyunca zenginleştirme değişimi | @sec:enrc-base |
| $\mathcal{A}_0$ | $\mathcal{A}$'nın altta yatan kategorisi | @sec:enrc-base |
| $f^\flat$ | bir $f \colon X \to [Y, Z]$ morfizmasının $X \otimes Y \to Z$ devriği | @sec:enrc-self |
| $X \pitchfork b$ | $b$ nesnesinin $\mathcal{V}$'nin $X$ nesnesiyle kotensörü | @sec:enrc-self |
| $X \odot b$ | $b$ nesnesinin $\mathcal{V}$'nin $X$ nesnesiyle tensörü | @sec:enrc-self |
| $[\mathcal{A}, \mathcal{B}](F, G)$ | iki zenginleştirilmiş funktör arasındaki dönüşümlerin nesnesi | @sec:enrc-self |
| $\{\phi, G\}$ | $G$'nin $\phi$ ağırlıklı limiti | @sec:enrc-weighted |
