---
title: Özet
source: content/D3-graph-theory/01-graph-connectivity/summary.md
source_hash: "86ab7abf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bağlantılılık $\kappa(G)$, bir ayırıcı kümenin en küçük büyüklüğüdür; $K_n$ için $n - 1$'dir. Ayrıt bağlantılılığı $\kappa'(G)$, bir ayrıt kesiminin en küçük büyüklüğüdür. Whitney eşitsizliği $\kappa \le \kappa' \le \delta$ der.
- Blok, kesim köşesi içermeyen maksimal bağlantılı alt çizgedir. Bağlantılı bir çizgenin blokları ve kesim köşeleri bir ağaç oluşturur ve tek bir derinlik öncelikli arama bunları bulur.
- En az üç köşesi olan bir çizge, ancak ve ancak herhangi iki köşesi ortak bir döngü üzerinde ise 2-bağlantılıdır; ayrıca ancak ve ancak bir kulak ayrışımı varsa 2-bağlantılıdır. Kapalı kulaklar 2-ayrıt-bağlantılı çizgeleri tanımlar.
- $K_4$ dışındaki her 3-bağlantılı çizgede, $G/e$ çizgesi 3-bağlantılı olacak biçimde bir $e$ ayrıtı vardır.
- Menger teoremi: $A$'yı $B$'den ayıran bir kümenin en küçük büyüklüğü, ayrık $A$-$B$ yollarının en büyük sayısına eşittir.
- Artık çizgedeki artırıcı yollar, yay ayrık yönlü yolların en büyük sayısını ve aynı büyüklükte bir kesimi bulur.
- Ortalama derecesi en az $4k$ olan bir çizge, $(k + 1)$-bağlantılı bir alt çizge içerir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\kappa(G)$ | bir $G$ çizgesinin bağlantılılığı; çıkarılınca $G$'yi bağlantısız yapan ya da geriye tek köşe bırakan en az köşe sayısı | @sec:kcon-separators |
| $\kappa'(G)$ | bir $G$ çizgesinin ayrıt bağlantılılığı; çıkarılınca $G$'yi bağlantısız yapan en az ayrıt sayısı | @sec:kcon-separators |
| $G/e$ | $G$'nin $e$ ayrıtının daraltılmasıyla elde edilen $G/e$ çizgesi | @sec:kcon-three-connected |
| $\deg^{+}(v)$ | yönlü bir çizgenin $v$ köşesinin çıkış derecesi; $v$'den çıkan yay sayısı | @sec:kcon-directed |
| $\deg^{-}(v)$ | yönlü bir çizgenin $v$ köşesinin giriş derecesi; $v$'ye giren yay sayısı | @sec:kcon-directed |
