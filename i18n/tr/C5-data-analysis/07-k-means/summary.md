---
title: "Özet"
source: content/C5-data-analysis/07-k-means/summary.md
source_hash: "e0a102c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- k-ortalamalar problemi, en çok $k$ kümeye bölüntüler üzerinde en küçük küme içi kareler toplamı $W_k$'yi ister (@def:kmc-objective). Ortalama en iyi merkezdir (@prop:kmc-mean) ve $T = W + B$'dir (@eq:kmc-total).
- Verilen merkezler için Voronoi bölüntüsü en iyisidir ve $\min_M \varphi(M) = W_k$'dir (@prop:kmc-voronoi). Problem NP-zordur.
- Lloyd algoritması maliyeti hiçbir zaman yükseltmez ve durur. Eşitlik yoksa $\varphi$'nin bir yerel minimumunda durur (@alg:kmc-lloyd, @thm:kmc-lloyd-terminates). Yerel minimum kötü olabilir.
- k-ortalamalar++, $D^2$ örneklemesiyle, $E \, \varphi(M) \le 8 (\ln k + 2) W_k$ olacak biçimde tohumlar (@alg:kmc-plusplus, @thm:kmc-plusplus).
- Birleştirici kümeleme, Lance-Williams güncellemesiyle, bir bağlantı ölçütüne göre en yakın iki kümeyi birleştirir (@def:kmc-linkage, @thm:kmc-lance-williams, @prop:kmc-ward). Tek bağlantı, en küçük kapsayan ağacın kesimidir (@thm:kmc-single-mst).
- Siluet ve boşluk istatistiği $k$'yi seçer, düzeltilmiş Rand indeksi iki bölüntüyü karşılaştırır (@def:kmc-silhouette, @eq:kmc-gap, @def:kmc-ari).
- Hiçbir kümeleme fonksiyonu aynı anda ölçek değişmez, zengin ve tutarlı değildir (@thm:kmc-kleinberg). k-ortalamalar, yayılımları benzer olan yuvarlak kümeleri yeğler.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W(\mathcal{C})$ | bir bölüntünün ya da bir kümenin küme içi kareler toplamı | @sec:kmc-problem |
| $W_k$ | en çok $k$ kümeye bölüntüler üzerinde en küçük küme içi kareler toplamı | @sec:kmc-problem |
| $V_j$ | $m_j$ merkezinin Voronoi hücresi: ondan daha yakın merkezi olmayan noktalar | @sec:kmc-problem |
| $\varphi(M)$ | $M$ merkezlerinin k-ortalamalar maliyeti: noktaların en yakın merkezlerine uzaklıklarının kareleri toplamı | @sec:kmc-problem |
| $D(x)$ | bir $x$ noktasının o ana kadar seçilen en yakın merkeze uzaklığı | @sec:kmc-plusplus |
| $d(A, B)$ | $A$ ve $B$ ayrık kümelerinin bağlantı benzemezliği | @sec:kmc-hierarchical |
| $s(i)$ | $x_i$ noktasının bir bölüntüdeki silueti | @sec:kmc-validity |
| $\operatorname{Gap}(k)$ | boşluk istatistiği: düzgün dağılımlı referans kümelerinin ortalama $\log W_k$'si eksi verinin $\log W_k$'si | @sec:kmc-validity |
| $\operatorname{ARI}(\mathcal{U}, \mathcal{V})$ | aynı noktaların iki bölüntüsünün düzeltilmiş Rand indeksi | @sec:kmc-validity |
