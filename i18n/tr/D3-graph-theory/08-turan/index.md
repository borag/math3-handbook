---
title: "Mantel ve Turán teoremleri"
source: content/D3-graph-theory/08-turan/index.md
source_hash: "fe0cac27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ köşeli bir çizge üçgen içermiyorsa en çok kaç ayrıtı olabilir? Köşeleri iki yarıya bölün ve bir yarının her köşesini öbür yarının her köşesine bağlayın. Bu çizgenin $n^2/4$ ayrıtı vardır ve üçgen içermez. Mantel 1907'de, hiçbir çizgenin bundan daha iyisini yapamayacağını ispatladı. Turán aynı soruyu üçgenin yerine $K_{r+1}$ için sordu. Cevap, @fig:tur-opening içindeki çizge ve onun akrabalarıdır: köşeleri neredeyse eşit büyüklükte $r$ parçaya bölün ve farklı parçalardaki her köşe çiftini bağlayın.

::: figure fig:tur-opening {fig=d3-tur-opening width=0.42}
$T_3(9)$ Turán çizgesi: üçer köşeli üç parça ve farklı parçalar arasındaki 27 ayrıtın tamamı. $K_4$ içermez ve dokuz köşeli, daha çok ayrıtlı her çizge $K_4$ içerir.
:::

Bu iki teorem ekstremal çizge teorisini başlatır. Sabit bir $H$ çizgesi için ekstremal sayı $\operatorname{ex}(n, H)$, $n$ köşeli ve $H$'nin hiçbir kopyasını içermeyen bir çizgenin sahip olabileceği en büyük ayrıt sayısıdır. Bu bölüm $\operatorname{ex}(n, K_{r+1})$ değerini beş yolla bulur, sonra ekstremal çizgelerin yakınında ve başka $H$ çizgeleri için ne olduğunu sorar. Cevap $H$'nin kromatik sayısına bağlıdır. $\chi(H) \ge 3$ ise Erdős-Stone teoremi $\operatorname{ex}(n, H)$ değerini $o(n^2)$ hatayla verir. $H$ iki parçalı ise ekstremal sayı $o(n^2)$'dir ve gerçek mertebesi çoğu zaman bilinmez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Mantel teoremini üç yolla, eşitlik durumuyla birlikte ispatlamak ve sınırın üstündeki üçgenleri saymak;
- $T_r(n)$ Turán çizgesini ve $t_r(n)$ ayrıt sayısını hesaplamak, Turán teoremini tümevarımla ve Zykov simetrileştirmesiyle ispatlamak;
- Caro-Wei sınırını rastgele bir sıralamayla ispatlamak ve Turán teoremini ondan ve Motzkin-Straus teoreminden elde etmek;
- üçgen içermeyen ve en küçük derecesi $2n/5$'in üstünde olan bir çizgenin iki parçalı olduğunu ispatlamak;
- $\operatorname{ex}(n, K_{s,t})$ değerini çifte sayımla sınırlamak ve bir projektif düzlemden 4-döngü içermeyen çizgeler kurmak;
- Erdős-Stone teoremini ifade etmek ve onunla $\operatorname{ex}(n, H)$ değerini $o(n^2)$ hatayla bulmak.

## Ön koşullar

D1'den şunlara ihtiyacınız var: [[subgraph|alt çizgeler]], [[clique|klikler]] ve $\omega(G)$, $\alpha(G)$ ile [[independent-set|bağımsız kümeler]] (@def:col-clique-independent), bir çizgenin tümleyeni (@def:complement-graph), [[complete-bipartite-graph|tam iki parçalı çizgeler]] (@def:graph-complete-bipartite) ve iki parçalı çizgeler için uzunluğu tek sayı olan döngü testi (@thm:bipartite-odd-cycle). Ayrıca bir rastgele değişkenin beklenen değerini, doğrusallığını ve birinci moment ilkesini bilmeniz gerekir (@thm:linearity-expectation-finite, @prop:dp-first-moment). A1'den Cauchy-Schwarz eşitsizliği (@thm:cauchy-schwarz), kuadratik formlar (@def:quadratic-form) ve cisimler (@def:field) gerekir. Bölüm 5'ten, kararlılık teoremiyle karşılaştırmak için çok renkli, üçgen içermeyen çizgeler (@cor:vcol-triangle-free) gerekir.
