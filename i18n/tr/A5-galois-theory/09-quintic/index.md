---
title: Beşinci dereceden denklem ve Abel-Ruffini teoremi
source: content/A5-galois-theory/09-quintic/index.md
source_hash: "73c413fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8, Galois ölçütünü ispatladı: bir polinom, ancak ve ancak Galois grubu çözülebilir ise köklerle çözülebilirdir. Bu bölüm, ölçütü beşinci dereceden denkleme uygular. Üç beşinci dereceden polinom, olabileceklerin yelpazesini gösteriyor (@fig:quin-opening). $x^5 - 4x + 2$ polinomunun grubu $S_5$'tir ve bu grup çözülebilir değildir, bu yüzden köklerini veren köklü bir formül yoktur. $x^5 - 2$ polinomu $\sqrt[5]{2}$ ve beşinci dereceden birim köklerle çözülür. $2\cos(2\pi/11)$ sayısının minimal polinomunun beş gerçek kökü ve mertebesi 5 olan devirli bir grubu vardır.

::: figure fig:quin-opening {fig=a5-quin-opening width=0.95}
Üç beşinci dereceden polinomun karmaşık düzlemdeki kökleri. Solda: $x^5 - 4x + 2$, üç gerçek kök ve bir çift eşlenik kök, grubu $S_5$. Ortada: $x^5 - 2$, düzgün bir beşgenin köşeleri, grubu mertebesi 20 olan $F_{20}$. Sağda: $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$, beş gerçek kök $2\cos(2\pi k/11)$, grubu mertebesi 5 olan devirli grup. Yalnızca son ikisi köklerle çözülebilir.
:::

Resimler hangi beşinci dereceden polinomların çözülebilir olduğunu göstermez. Gruplar gösterir. Bölümün ilk yarısı, türleri farklı iki önermeyi ispatlar. Abel-Ruffini teoremi, katsayıları bağımsız belirsizler olan genel beşinci dereceden polinomun köklerle bir formülünün olmadığını söyler. Bu teorem, beşinci ve daha yüksek dereceler için Cardano'nunki gibi bir formülü dışarıda bırakır. İkinci önerme tek bir rasyonel katsayılı polinom hakkındadır: $x^5 - 4x + 2$ polinomu $\mathbb{Q}$ üzerinde köklerle çözülebilir değildir. Böylece A3'ün (@sec:solv-galois) verdiği söz tutulur; A3 orada bu ciltten iki olguyu hazır almıştı.

İkinci yarı, hangi beşinci dereceden polinomların çözülebilir olduğunu sorar. $S_5$'in her geçişli alt grubu beş gruptan birine eşleniktir ve çözülebilir olanlar $F_{20}$ içinde kalanlardır. Galois bunu köklere uygulanan bir teste dönüştürdü: indirgenemez bir beşinci dereceden polinom, ancak ve ancak köklerinden herhangi ikisi parçalanma cismini üretiyorsa köklerle çözülebilirdir. Bölüm, köklerin ötesinde kalanlarla sona erer: Bring biçimi $x^5 + x + a$, Hermite ve Kronecker'in modüler fonksiyonlarla çözümü ve Klein'ın ikosahedronu.

Bölüm boyunca cisimlerin karakteristiği 0'dır. $\mathbb{Q}$ üzerindeki bir polinomun kökleri $\mathbb{C}$ içinde alınır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $n$ dereceli genel polinomun Galois grubunu hesaplamak ve bunun neden $S_n$ olduğunu açıklamak;
- Abel-Ruffini teoremini ifade etmek ve tek bir polinom hakkında ne söylediğini ve ne söylemediğini belirtmek;
- $x^5 - 4x + 2$ ve benzeri beşinci dereceden polinomların grubunun $S_5$ olduğunu, gerçek kökleri ara değer teoremi, Rolle teoremi ya da Sturm dizileriyle sayarak ispatlamak;
- herhangi bir asal $p$ derecesi için grubu $S_p$ olan indirgenemez bir polinom kurmak;
- $S_5$'in geçişli alt gruplarını listelemek ve hangilerinin çözülebilir olduğuna karar vermek;
- bir beşinci dereceden polinomun çözülebilirliğini, iki kök üzerinde Galois'nın ölçütüyle test etmek;
- Bring biçiminin ve ikosahedronun, beşinci dereceden denklemin başka yollarla çözümüne nasıl girdiğini açıklamak.

## Ön koşullar

Bölüm 8'den [[solvable-by-radicals|köklerle çözülebilirlik]] (@def:kumm-solvable-radicals), [[galois-criterion|Galois ölçütü]] (@thm:kumm-criterion) ve $x^5 - 2$ polinomunun $F_{20}$ grubu (@prop:kumm-x5-minus-2) gerekir. Bölüm 6'dan [[galois-group-of-polynomial|bir polinomun Galois grubu]], Artin teoremi (@thm:ftgt-artin), temel teorem (@thm:ftgt-fundamental) ve indirgenemez bir polinomun grubunun geçişli olduğu (@prop:ftgt-transitive) gerekir. Bölüm 2'den [[elementary-symmetric-polynomial|temel simetrik polinomlar]] ve [[symmetric-polynomial|simetrik polinomlar]] üzerine temel teorem (@thm:splf-symmetric-fundamental) gerekir. A3'ten [[transitive-action|geçişli etkiler]] (@def:act-fixed-points), [[transposition|transpozisyonlar]] ve bunların $S_n$'yi ürettiği (@prop:alt-transpositions-generate), Cauchy teoremi (@thm:act-cauchy), yörünge-sabitleyen teoremi (@thm:act-orbit-stabilizer) ve alt grupların normalleyenleri gerekir. A3'ten ayrıca Sylow teoremleri (@thm:syl-second, @thm:syl-third), $A_5$'in [[simple-group|basitliği]] (@thm:alt-a5-simple) ve çözülebilir simetrik gruplar (@thm:solv-sn) gerekir. A4'ten [[eisenstein-criterion|Eisenstein ölçütü]] (@thm:irrt-eisenstein) gerekir. N1'den ara değer teoremi (@thm:intermediate-value) ve Rolle teoremi (@thm:rolle) gerekir.
