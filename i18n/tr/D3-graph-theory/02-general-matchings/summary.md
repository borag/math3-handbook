---
title: Özet
source: content/D3-graph-theory/02-general-matchings/summary.md
source_hash: "ea6f4bf0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Eksiklik $\operatorname{def}(G)$, $\operatorname{odd}(G - S) - \lvert S \rvert$ değerinin en büyük değeridir. Bir en büyük eşleme tam olarak $\operatorname{def}(G)$ köşeyi serbest bırakır (Tutte-Berge formülü) ve Tutte teoremi $\operatorname{def}(G) = 0$ durumudur.
- Engel, eksikliğe ulaşan bir $S$ kümesidir. Bir eşlemenin en büyük olduğunu ispatlar ve her en büyük eşleme onu örter.
- Her $v$ için $G - v$'nin bir mükemmel eşlemesi varsa $G$ çizgesi faktör-kritiktir. Bunlar, tek kulak ayrışımı olan çizgelerdir.
- Gallai-Edmonds kümeleri $D$, $A$ ve $C$ bütün en büyük eşlemeleri anlatır: $G[D]$ çizgesinin bileşenleri faktör-kritiktir, $G[C]$ çizgesinin bir mükemmel eşlemesi vardır ve $A$, $G[D]$ çizgesinin farklı bileşenlerine eşlenir.
- Edmonds'ın çiçek algoritması alterne ağaçlar büyütür, uzunluğu tek sayı olan döngüleri daraltır ve $n^3$ ile orantılı sürede bir en büyük eşleme ile bir engel bulur.
- Gallai özdeşlikleri: $\alpha + \beta = n$ ve $\nu + \beta' = n$. Bir en büyük eşleme, en küçük bir ayrıt örtüsüne genişletilebilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{def}(G)$ | bir $G$ çizgesinin eksikliği; köşelerin tüm $S$ kümeleri üzerinde $\operatorname{odd}(G - S) - \lvert S \rvert$ değerinin en büyük değeri | @sec:gmat-odd-components |
| $\beta'(G)$ | bir $G$ çizgesinin ayrıt örtüsü sayısı; bir ayrıt örtüsünün en küçük büyüklüğü | @sec:gmat-gallai-identities |
