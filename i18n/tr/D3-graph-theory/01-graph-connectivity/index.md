---
title: "Bağlantılılık: bloklar, kulak ayrışımları ve Menger teoremi"
source: content/D3-graph-theory/01-graph-connectivity/index.md
source_hash: "8c3c8ff8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:kcon-opening içindeki yol ağı on kasabayı birbirine bağlıyor ve bağlantılıdır. Ama güvenli değildir. $d$ kasabası kapanırsa $a$, $b$ ve $c$ kasabaları ağın geri kalanıyla bağlantısını yitirir. $fh$ yolunun tek başına kapanması da $h$, $i$ ve $j$ kasabalarını ayırır. Bu bölüm bir çizgenin ne kadar iyi bağlantılı olduğunu sorar: ağın parçalanması için kaç kasabanın ya da yolun kapanması gerekir ve iki kasaba arasında hiçbir kasabayı ortak kullanmayan kaç güzergâh vardır?

::: figure fig:kcon-opening {fig=d3-kcon-opening width=1.0}
On kasabalık bir ağ. İçi boş $d$, $f$ ve $h$ kasabaları kesim köşeleridir: bunlardan birinin çıkarılması ağı bağlantısız yapar. $fh$ yolu bir köprüdür. Renkler dört bloku gösterir: kapanan tek bir kasabanın kesemeyeceği parçalar.
:::

Menger teoremi iki soruyu birleştirir: iki köşeyi ayıran en az köşe sayısı, bu iki köşe arasındaki, iç köşe paylaşmayan en çok yol sayısına eşittir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük çizgelerin bağlantılılığını ve ayrıt bağlantılılığını hesaplamak ve $\kappa(G) \le \kappa'(G) \le \delta(G)$ eşitsizliğini ispatlamak;
- bir çizgenin kesim köşelerini ve bloklarını elle ve tek bir derinlik öncelikli aramayla bulmak ve blok-kesim köşesi ağacını çizmek;
- bir çizgenin 2-bağlantılı olduğunu kulak ayrışımıyla ya da köşe çiftlerinden geçen döngülerle ispatlamak;
- ayrıtları daraltmak ve 3-bağlantılı bir çizgede daraltıldığında çizgeyi 3-bağlantılı bırakan bir ayrıt bulmak;
- Menger teoremini ispatlamak ve yerel, global, ayrıt ve yelpaze biçimlerinde kullanmak;
- yönlü bir çizgede artırıcı yollarla ayrık yolların en büyük kümesini bulmak ve bununla $\kappa(G)$ ile $\kappa'(G)$ değerlerini hesaplamak;
- ortalama derecesi en az $4k$ olan bir çizgenin $(k + 1)$-bağlantılı bir alt çizgesi olduğunu ispatlamak.

## Ön koşullar

D1'den [[walk|yürüyüşler]], [[graph-path|yollar]] ve [[graph-cycle|döngüler]], [[connected-graph|bağlantılı çizgeler]] ve [[connected-component|bileşenler]] ile [[bridge|köprüler]] ve [[depth-first-search|derinlik öncelikli arama]] (Bölüm 10) gerekir. Ayrıca [[tree|ağaçlar]] ve [[leaf|yapraklar]] (Bölüm 11) ile iki parçalı eşlemenin [[augmenting-path|artırıcı yolları]] (Bölüm 12) gerekir. $K_n$, $K_{m,n}$, $C_n$, $P_n$ çizgeleri, $Q_d$ küpü ve [[petersen-graph|Petersen çizgesi]] Bölüm 9'dakilerdir. Programlar D1'in çizge tipini kullanır (@alg:graph-type).
