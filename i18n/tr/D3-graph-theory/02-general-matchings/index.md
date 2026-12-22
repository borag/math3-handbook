---
title: "Genel çizgelerde eşlemeler: Tutte teoremi ve Gallai-Edmonds ayrışımı"
source: content/D3-graph-theory/02-general-matchings/index.md
source_hash: "074e622b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On iki öğrenci ikişerli çalışmak zorunda ve iki öğrenci birbirini tanıyorsa eşleşebilir. @fig:gmat-opening içindeki çizge kimin kimi tanıdığını gösteriyor. On iki öğrencinin hepsi bir eş bulabilir mi? Hayır. $s$ ve $t$ öğrencileri evde kalırsa diğerleri, her birinde tek sayıda öğrenci olan dört gruba ayrılır. Tek sayıda öğrencisi olan bu grupların her birinde bir öğrencinin $s$ ya da $t$ ile eşleşmesi gerekir, oysa $s$ ve $t$ yalnızca iki kişidir.

::: figure fig:gmat-opening {fig=d3-gmat-opening width=0.8}
On iki öğrenci. $s$ ve $t$ çıkarılınca dört renkte, tek sayıda köşesi olan dört bileşen kalır: $abc$, $def$ ve $hij$ üçgenleri ile $g$ köşesi. Bu yüzden en az iki öğrencinin eşi yoktur.
:::

Tutte teoremi, böyle bir öğrenci kümesinin mükemmel eşleme için tek engel olduğunu söyler. D1 kolay yarısını ispatladı. Bu bölüm teoremi ispatlar, onu en büyük eşlemenin büyüklüğü için bir formüle dönüştürür ve tüm en büyük eşlemelerin paylaştığı yapıyı anlatır. Edmonds'ın çiçek algoritması, bir en büyük eşlemeyi ve onun en büyük olduğunu kanıtlayan kümeyi bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Tutte teoremini ispatlamak ve bir çizgenin mükemmel eşlemesi olduğunu göstermek için kullanmak;
- küçük bir çizgenin eksikliğini hesaplamak ve bir engel, yani bir eşlemenin en büyük olduğunu kanıtlayan bir küme bulmak;
- bir çizgenin faktör-kritik olup olmadığına karar vermek ve faktör-kritik bir çizgenin tek kulak ayrışımını kurmak;
- bir çizgenin $D$, $A$ ve $C$ Gallai-Edmonds kümelerini bulmak ve bunlarla her en büyük eşlemeyi betimlemek;
- Edmonds'ın çiçek algoritmasını elle çalıştırmak: alterne ağaçlar büyütmek, çiçekleri daraltmak ve artırıcı yolları özgün çizgeye yükseltmek;
- Gallai özdeşliklerini kullanarak bir en büyük eşlemeyi bir en küçük ayrıt örtüsüne dönüştürmek.

## Ön koşullar

D1'den [[matching|eşlemeler]], [[perfect-matching|mükemmel eşlemeler]], [[vertex-cover|köşe örtüleri]] ve [[augmenting-path|artırıcı yollar]] ile Hall, Kőnig, Berge, Tutte ve Petersen teoremleri (Bölüm 12) gerekir. @alg:bipartite-matching algoritması ve @pit:match-odd-cycles, @sec:gmat-blossom için başlangıç noktasıdır. Bölüm 1'den [[ear-decomposition|kulaklar ve kapalı kulaklar]] (@def:kcon-ear-decomposition) gerekir. Programlar D1'in çizge tipini kullanır (@alg:graph-type).
