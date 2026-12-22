---
title: Özet
source: content/D11-olympiad-combinatorics/02-invariants/summary.md
source_hash: "efd03382"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir sürecin durumları ve hamleleri vardır. Sürecin [[state-graph|durum çizgesi]], her durumdan bir hamle uzaktaki her duruma giden bir ok içerir (@def:ivt-state-graph). Bir duruma ancak ve ancak bir yürüyüş oraya götürüyorsa ulaşabiliriz. Her hamle geri alınabiliyorsa bileşenler bir denklik bağıntısının sınıflarıdır.
- Bir sürecin değişmezi, hiçbir hamlenin değiştirmediği bir niceliktir (@def:ivt-invariant). Başlangıçta ve hedefte farklı değerler alıyorsa hiçbir hamle dizisi hedefe ulaşamaz (@prop:ivt-unreachable). Bir değişmez, bir duruma ulaşabileceğimizi asla ispatlamaz.
- İlk bakılacak yer paritedir. Hamleleri $\lvert a - b \rvert$ olan tahtadaki toplam, dik duran bardaklar, bir çizgenin tek sayı olan dereceleri ve bir sıradaki lambalar (@prop:ivt-lamps) için bir pariteye ya da iki pariteye ihtiyaç vardır.
- Kalanlar ve ağırlıklı toplamlar daha ileri götürür. Bukalemunlar farklarını 3 modülünde korur, beşgen oyunu 5 modülünde ağırlıklı bir toplamı korur (@prop:ivt-pentagon-unique) ve MIU bulmacası I harflerinin sayısını 3 modülünde 0'dan uzak tutar (@prop:ivt-miu).
- Sayılardan oluşan bir tahtada değişmez, simetrik bir ifadedir. $g(a) + g(b) = g(c)$ ya da $g(a) g(b) = g(c)$ olacak şekilde bir $g$ arayın. $a + b + ab$ hamlesi $1 + x$ değerlerinin çarpımını korur (@prop:ivt-product-board), bir dönme ise karelerin toplamını korur.
- Bir takas, bir permütasyonun inversiyon sayısını değiştirir ve değişim tek sayıdır (@thm:ivt-swap-parity). Bu yüzden bir permütasyonu oluşturan takasların sayısının paritesi sabittir (@cor:ivt-swap-count).
- On beş bulmacasında inversiyon sayısı ile boşluğun kendi köşesine uzaklığının toplamının paritesi bir değişmezdir. Bu yüzden 14 ile 15'in yer değiştirdiği konumu hiç kimse çözemez (@thm:ivt-fifteen).
- Eşit değerler aynı bileşen anlamına geliyorsa bir değişmez tamdır. Bunu ispatlamak için hamleler verin: lambalar için bir tarama (@prop:ivt-lamps-complete), 8 bulmacası için genişlik öncelikli arama (@alg:ivt-bfs-states) ve USAMO 2015 taşları için azalan bir nicelik (@ex:ivt-stones).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{inv}(p)$ | bir $p$ permütasyonunun inversiyon sayısı | @sec:ivt-permutations |
