---
title: Özet
source: content/D1-discrete-mathematics/09-graphs/summary.md
source_hash: "e6925a03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Çizge bir modeldir: şeyleri ve aralarındaki bağlantıları tutar, gerisini unutur. Bir çoklu çizgede iki köşe arasında birkaç ayrıt olabilir ve Euler'in tek-çift (parite) argümanı Königsberg köprüleri problemini çözer.
- Bir $G = (V, E)$ basit çizgesi, sonlu bir $V$ köşe kümesi ile $V$'nin 2 elemanlı alt kümelerinden oluşan ve ayrıt adı verilen bir $E$ kümesinden oluşur (@def:simple-graph). Bir köşenin derecesi, komşularının sayısıdır (@def:degree).
- El sıkışma lemması: dereceler toplamı $2m$ eder (@thm:handshake), dolayısıyla derecesi tek sayı olan köşelerin sayısı çifttir (@thm:odd-degree-even). Havel-Hakimi sınaması, bir listenin bir çizgenin derece dizisi olup olmadığına karar verir (@thm:graph-havel-hakimi, @alg:havel-hakimi).
- $K_n$, $P_n$, $C_n$, $K_{p,q}$, $Q_d$ özel çizgeleri ve Petersen çizgesi örnek ve karşı örnek olarak kullanılır. Köşeleri, her ayrıt iki taraf arasında kalacak biçimde iki tarafa ayrılabilen çizgeye iki parçalı çizge denir (@def:bipartite-graph).
- Bir alt çizge bazı köşeleri ve ayrıtları tutar (@def:subgraph). $G[S]$ üretilmiş alt çizgesi, $S$ içindeki bütün ayrıtları tutar (@def:induced-subgraph). $\overline{G}$ tümleyeni, tam olarak $G$'de olmayan köşe çiftlerini içerir, bu yüzden dereceler $n - 1 - \deg v$ olur (@def:complement-graph).
- İzomorfizma, köşeler üzerinde birebir örten bir fonksiyondur ve ayrıtları ayrıtlara, ayrıt olmayan çiftleri ayrıt olmayan çiftlere götürür (@def:graph-isomorphism). İki çizgenin izomorf olmadığını göstermek için farklı olan bir değişmez bulun (@prop:isomorphism-invariants). $n$ köşeli etiketli çizgelerin sayısı $2^{\binom{n}{2}}$'dir.
- Bir program çizgeyi, $n + 2m$ elemanlı komşuluk listeleriyle ya da $n^2$ hücreli bir tabloyla saklar. `examples/D1/graphs` içindeki çizge tipi listeleri kullanır (@alg:graph-type). A1 terimleriyle, komşuluk tablosunun kuvvetleri yürüyüşleri sayar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V(G)$ | bir $G$ çizgesinin köşe kümesi | @sec:simple-graphs |
| $E(G)$ | bir $G$ çizgesinin ayrıt kümesi | @sec:simple-graphs |
| $N(v)$ | bir $v$ köşesinin komşuluğu, yani komşularının kümesi | @sec:simple-graphs |
| $\deg(v)$ | bir köşenin derecesi, yani onu içeren ayrıtların sayısı | @sec:simple-graphs |
| $\delta(G)$ | bir $G$ çizgesinin köşelerinin en küçük derecesi | @sec:simple-graphs |
| $\Delta(G)$ | bir $G$ çizgesinin köşelerinin en büyük derecesi | @sec:simple-graphs |
| $K_n$ | $n$ köşeli tam çizge | @sec:special-graphs |
| $P_n$ | $n$ köşeli yol çizgesi | @sec:special-graphs |
| $C_n$ | $n$ köşeli döngü çizgesi | @sec:special-graphs |
| $K_{p,q}$ | tarafları $p$ ve $q$ köşeli olan tam iki parçalı çizge | @sec:special-graphs |
| $Q_d$ | $d$ boyutlu hiperküp, yani uzunluğu $d$ olan ikili kelimelerin çizgesi | @sec:special-graphs |
| $G[S]$ | $G$'nin bir $S$ köşe kümesi tarafından üretilen alt çizgesi | @sec:subgraphs-complements |
| $\overline{G}$ | bir $G$ çizgesinin tümleyeni | @sec:subgraphs-complements |
| $G \cong H$ | iki çizge izomorftur | @sec:isomorphism |
