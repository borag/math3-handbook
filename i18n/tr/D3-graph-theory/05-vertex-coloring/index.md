---
title: "Köşe boyama: Brooks teoremi, Mycielski çizgeleri ve kritik çizgeler"
source: content/D3-graph-theory/05-vertex-coloring/index.md
source_hash: "70217657"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üçgen için üç renk gerekir, $K_4$ için ise dört. Bir çizge, çok rengi yalnızca büyük bir klik içerdiğinde mi gerektirir? @fig:vcol-opening hayır diyor. İçindeki çizgenin 11 köşesi var ve üçgeni yok, yani en büyük kliğinin iki köşesi var. Yine de üç renkli uygun bir boyama yoktur ve resim dört renkli bir boyama gösteriyor.

::: figure fig:vcol-opening {fig=d3-vcol-opening width=0.5}
Dört renkle uygun biçimde boyanmış Grötzsch çizgesi. Çizgede üçgen yoktur ve üç renkli bütün $3^{11}$ boyamanın taranması uygun bir boyama bulmaz.
:::

D1, [[chromatic-number|kromatik sayı]] $\chi(G)$ için ilk sınırları verdi ve Brooks teoremini ifade etti. Bu bölüm Brooks teoremini ispatlar ve $\chi(G)$'nin bu sınırlardan ne kadar uzak olabileceğini sorar. Mycielski ve Erdős, kısa döngüsü olmayan ve kromatik sayısı büyük olan çizgeler verir. Sonra kritik çizgeler gelir. Ardından boyamaları sayan kromatik polinom ve klik sınırının tam olduğu mükemmel çizgeler ele alınır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\chi(G)$'yi bir alt çizgenin en küçük derecesinin en büyük değeriyle sınırlamak ve aralık çizgelerini en az sayıda renkle boyamak;
- Brooks teoremini ispatlamak ve $\Delta(G)$ renkli bir boyamayı bir programla bulmak;
- kromatik sayısı istenen değerde olan üçgensiz çizgeler kurmak ve çevresi büyük, kromatik sayısı büyük çizgelerin neden var olduğunu açıklamak;
- kritik çizgelerin en küçük derecesinin büyük olduğunu, ayırıcı bir klik içermediğini ve ayrıt bağlantılılığının yüksek olduğunu ispatlamak;
- kromatik polinomları silme ve daraltma yoluyla hesaplamak;
- kirişli çizgeleri mükemmel eleme sıralamasıyla tanımak ve onları $\omega(G)$ renkle boyamak.

## Ön koşullar

D1'den şunlara ihtiyacınız var: [[coloring|boyamalar]], alt sınırlarıyla birlikte kromatik sayı (@prop:col-lower-bounds), [[greedy-coloring|açgözlü boyama]] (@alg:greedy-coloring, @thm:greedy-bound), @thm:brooks içinde ifade edilen Brooks teoremi ve @prop:col-brooks-nonregular durumu, ayrıca Kőnig teoremi (@thm:konig). Kısım 5.4, D1, Bölüm 15'teki sonlu olasılığı kullanır: beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) ve Markov eşitsizliği (@prop:dp-markov). Bölüm 1'den [[cut-vertex|kesim köşeleri]], [[graph-block|bloklar]] ve yaprak blokları, [[edge-connectivity|ayrıt bağlantılılığı]] ve [[edge-contraction|daraltma]] $G/e$ gerekir.
