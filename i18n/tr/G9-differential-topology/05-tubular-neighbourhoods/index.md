---
title: Tüp komşuluklar
source: content/G9-differential-topology/05-tubular-neighbourhoods/index.md
source_hash: "dcdd8503"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kâğıt şerit kesin ve uçlarını birleştirin. Bir yarım dönüşle bir Möbius şeridi, yarım dönüş olmadan bir dairesel halka elde edersiniz. @fig:tubn-opening her ikisini de orta eğriyle birlikte gösteriyor. Şimdi resimleri öbür yönde okuyun: bir yüzeyde bir eğri alın ve yalnızca onun çevresindeki ince bir şeride bakın. Şerit yüzey hakkında ne bilir, onu başka bir yere kaydırabilir misiniz ve kenarı boyunca kesip yeniden yapıştırırsanız ne kurabilirsiniz?

::: figure fig:tubn-opening {fig=g9-tubn-opening width=0.95}
Kapalı bir eğrinin çevresinde iki şerit. (a) Bir dairesel halka. Kenarı iki çemberden oluşur. (b) Bir Möbius şeridi. Kenarı, iki kez dolanan tek bir çemberdir.
:::

Bu bölüm kesme ve yapıştırma için gereken araçları kurar. Bir altmanifoldun, normal demetinin bir kopyası olan bir komşuluğu vardır. Kompakt bir altmanifoldun bir hareketi, bütün manifoldun bir hareketine genişler. Bu yüzden bir tüpün, bir yakanın ve gömülü bir diskin her biri böyle bir hareket farkıyla biriciktir. Bu nedenle yapıştırılmış manifoldlar, çiftlenmiş manifoldlar ve bağlantılı toplamlar iyi tanımlıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir altmanifoldun çevresinde bir tüp bulmak ve normal demeti aşikâr olan bir altmanifoldu bir seviye kümesi olarak yazmak;
- bir izotopiyi bütün manifolda genişletmek ve bunu iki altmanifoldun tümleyenlerinin difeomorf olduğunu ispatlamak için kullanmak;
- iki manifoldu sınırları boyunca yapıştırmak ve hangi yapıştırma dönüşümlerinin aynı sonucu verdiğine karar vermek;
- bir bağlantılı toplamın homolojisini hesaplamak ve parçaların yönlendirmelerinin ne zaman önemli olduğunu söylemek;
- sınırı olan iki manifoldun çarpımının bir köşesini yuvarlamak;
- has bir batırmanın bir lif demeti olduğunu ispatlamak ve verilen bir batırma lif demeti değilse bunun nedenini bulmak;
- bir tüpün en büyük yarıçapını eğriliklerden ve darboğazlardan hesaplamak ve onu bir programla sınırlamak.

## Ön koşullar

Bölüm 1'den Whitney'nin gömme teoremi (@thm:msrd-whitney) gerekir. Bölüm 2'den bir altmanifold üzerine retraksiyon (@lem:trnv-retraction) ve kompakt bir altmanifoldun tüpü (@lem:trnv-compact-tube), Bölüm 3'ten de tek yanlı eğriler (@prop:mint-one-sided) gerekir. G4'ten [[normal-bundle|normal demet]] ve $\mathbb{R}^N$ içindeki [[tubular-neighbourhood|tüpler]] (@thm:vbd-tubular), bir vektör alanının [[flow-of-vector-field|akışı]] (@thm:vff-fundamental-flows) ve [[smooth-partition-of-unity|birimin ayrışımları]] (@thm:pou-partition-exists) gerekir. G5'ten Mayer ve Vietoris dizisiyle (@thm:exc-mayer-vietoris) birlikte [[homology-group|homoloji grupları]] ve yüzeylerin [[connected-sum|bağlantılı toplamı]] gerekir. İki alıştırma, Bölüm 4'teki Poincaré ve Hopf teoremini ve kenetlenme sayılarını kullanır.
