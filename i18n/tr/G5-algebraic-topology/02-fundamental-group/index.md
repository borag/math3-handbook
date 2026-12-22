---
title: "Temel grup"
source: content/G5-algebraic-topology/02-fundamental-group/index.md
source_hash: "71e2f0cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çöreğin yüzeyine bir lastik bant geçirin ve kaymasına izin verin, ama bandı yüzeyde tutun. Yüzeyin bir parçasını çevreleyen küçük bir bant bir noktaya büzülür. Tüpün çevresindeki bir bant, yani meridyen, büzülmüyor gibi görünür. Deliğin çevresinde bir kez dolanan bir bant, yani boylam da meridyene dönüşmüyor gibi görünür. @fig:fgrp-opening içindeki resim bu üç bandı gösteriyor. Bu bölüm bu gözlemleri teoremlere dönüştürür. Bir uzaya ve bir noktaya bir grup bağlar: elemanları, deformasyon farkıyla o noktadaki ilmekler olan temel grup. Simit için bu grup $\mathbb{Z}^2$'dir ve meridyen ile boylam onun iki üretecidir.

::: figure fig:fgrp-opening {fig=g5-fgrp-opening width=0.95}
Simit üzerinde üç ilmek. (a) $x_0$ taban noktasının yakınındaki küçük $c$ ilmeği $x_0$ noktasına büzülür. (b) $a$ meridyeni tüpün çevresinde bir kez dolanır. (c) $b$ boylamı çöreğin deliğinin çevresinde bir kez dolanır. Ne $a$ ne de $b$ yüzey üzerinde bir noktaya büzülür ve $a$, $b$'ye deforme olmaz.
:::

Kısım 2.1 soruyu sorar ve yolları hatırlatır. Kısım 2.2, uçları sabit yolların homotopisini tanımlar. Kısım 2.3, ilmek sınıflarının bir grup oluşturduğunu ve taban noktası hareket ettiğinde bu grubun yalnızca izomorfizma farkıyla değiştiğini gösterir. Kısım 2.4, dönüşümlerin homomorfizmalar indüklediğini ve homotopi denk uzayların gruplarının izomorf olduğunu gösterir. Kısım 2.5, ilmekleri gerçek doğruya yükselterek çemberin grubunu, onunla birlikte de simidin grubunu hesaplar. Bir çokgen ilmeğin derecesini hesaplayan iki programla biter. Kısım 2.6 ilk sonuçları çıkarır. Diskin sınırı üzerine bir retraksiyonu yoktur ve düzlemde Brouwer sabit nokta teoremi geçerlidir. Cebirin temel teoremi ve $S^2$ küresi için Borsuk-Ulam teoremi de elde edilir. Kısım 2.7, bir ilmeğin derecesini N2'deki dolanım sayısına bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yol homotopilerini formüllerle yazmak ve ilmekler için grup kurallarını yeniden parametrizasyonla ispatlamak;
- dışbükey kümelerin, çemberin, simidin, delinmiş düzlemin ve kürelerin temel gruplarını hesaplamak;
- diskin çember üzerine bir retraksiyonunda olduğu gibi, bir dönüşümün var olmadığını göstermek için indüklenmiş homomorfizmaları kullanmak;
- bir çokgen ilmeğin derecesini açı adımlarıyla ve işaretli kesişmelerle, elle ve Go paketi `winding` ile hesaplamak.

## Ön koşullar

Bölüm 1'den [[homotopy-rel|bir alt uzaya göre homotopilere]] (@def:htpy-rel), [[homotopy-equivalence|homotopi denkliklerine]] ve [[contractible-space|büzülebilir uzaylara]] (@def:htpy-equivalence, @def:htpy-contractible), [[topological-retraction|retraksiyonlara]] (@def:htpy-retraction) ve doğru homotopisine (@prop:htpy-convex) ihtiyacınız var. G1'den [[path-connected-space|yol bağlantılı uzaylara]] (@def:tcon-path-connected), bölüm uzayları olarak çembere ve simide (@prop:spq-circle), [[product-topology|çarpımlara]] (@thm:spq-product-universal) ve [[topological-group|topolojik gruplara]] (@def:spq-topological-group) ihtiyacınız var. N3'ten yolları (@def:mcon-path) ve [[lebesgue-number|Lebesgue sayısı]] lemmasını (@thm:cpt-lebesgue-number) bilmeniz gerekir. A3'ten [[group|gruplara]], [[group-homomorphism|homomorfizmalara]] ve [[group-isomorphism|izomorfizmalara]] ihtiyacınız var. Kısım 2.7, N2'deki dolanım sayısını kullanır; N5'teki indisi ve N10'daki bir çember dönüşümünün derecesini de anar.
