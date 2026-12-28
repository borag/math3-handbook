---
title: "Bilgi eşitsizlikleri: Han, Shearer ve kombinatorikte entropi"
source: content/P5-information-theory/03-entropy-inequalities/index.md
source_hash: "be9cb005"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$m$ ayrıtı olan bir çizgenin kaç üçgeni olabilir? $N$ köşesi olan ve bütün dereceleri eşit olan bir çizgenin kaç bağımsız kümesi olabilir? Her biri yalnızca bazı koltukları kabul ediyorsa, $n$ kişi $n$ koltuğa kaç biçimde oturabilir? Bağımsız küme, aralarında ayrıt bulunmayan köşelerden oluşan bir kümedir. @fig:shea-cube küpün 35 bağımsız kümesinden birini gösteriyor.

::: figure fig:shea-cube {fig=p5-shea-cube width=0.6}
Küp çizgesi ve 35 bağımsız kümesinden biri, yani dolu köşeler. Çizgenin iki tarafı çemberler ve kareler olarak çizilmiştir. Her ayrıt bir çemberi bir kareyle birleştirir.
:::

Bunlar sayma sorularıdır ve içlerinde rastlantı yoktur. Bu bölüm onları entropiyle cevaplar.

Yöntem hep aynıdır. Nesnelerden birini, hepsi eşit olasılıklı olmak üzere, rastgele seçin. Seçimin entropisi, aradığımız sayının logaritmasıdır. Sonra nesneyi parçalara ayırın ve bütünün entropisini parçaların entropileriyle karşılaştırın. Bu karşılaştırma için $H(X_S)$ sayıları arasında eşitsizliklere ihtiyacımız vardır; burada $X_S$, indis kümesi $S$ olan parçadır.

Bu eşitsizliklerin hepsi tek bir özellikten gelir: yeni bir değişken, bir listeye, o listenin bir parçasına eklediğinden daha fazla entropi eklemez. Han eşitsizliği ve Shearer eşitsizliği birkaç satırda çıkar. Birçok sayma problemi için bunlar kesin cevabı ya da üssü doğru olan bir cevabı verir. @sec:shea-beyond bu özelliğin entropi için bütün eşitsizlikleri açıklamadığını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- altmodülerliği, Han eşitsizliğini ve Shearer eşitsizliğini zincir kuralından ispatlamak;
- bir kümenin büyüklüğünü izdüşümlerinin büyüklükleriyle sınırlamak ve kümeleri ve ağırlıklarını seçmek;
- $m$ ayrıtı olan bir çizgede küçük bir çizgenin kopyalarının sayısını sınırlamak;
- bağımsız kümeler ve mükemmel eşlemeler için verilen sınırların entropi ispatlarını izlemek ve bu ispatların nesneyi neden seçilmiş ya da rastgele bir sırayla açığa çıkardığını söylemek;
- bir toplamın ya da farkın entropisini terimlerinin entropileriyle karşılaştırmak;
- dört değişkenin alt kümeleri üzerindeki bir fonksiyonun Shannon eşitsizliklerini sağlayıp sağlamadığını test etmek ve bunun bir entropi olmak için neden yetmediğini açıklamak.

## Ön koşullar

Bölüm 1: @lem:entr-gibbs, @thm:entr-bounds, @def:entr-conditional, @thm:entr-chain-rule, @thm:entr-conditioning, @cor:entr-subadditivity, @prop:entr-functions. @sec:shea-beyond, Bölüm 2'deki @def:mutu-information ve @def:mutu-conditional tanımlarının $I(X; Y \mid Z)$ bilgisini kullanır.

D1: @def:simple-graph, @def:degree, @def:graph-complete-path-cycle, @def:bipartite-graph, @def:perfect-matching, @def:col-clique-independent ve bir alıştırma için @prop:ie-derangement-limit ile birlikte @thm:derangement-count. N1: @thm:intermediate-value ve bir alıştırma için @prop:jensen-finite. N3: @thm:cpt-heine-borel ve @thm:mcont-extreme-value. A2: değişmeli gruplar, alt gruplar ve yan kümeler.

Önceki gibi bütün alfabeler sonludur, $\log$ 2 tabanında logaritma, $\ln$ ise doğal logaritmadır. Bir $p$ olasılığı için bir bitin entropisi $h(p)$'dir. Çizgeler basit ve sonludur. Bir çizgenin köşe kümesi $V(G)$, ayrıt kümesi $E(G)$'dir ve $uv$, $u$ ile $v$ arasındaki ayrıttır.

Programlar `examples/P5/shearer/` klasöründedir.
