---
title: Seçim aksiyomu, Zorn lemması ve iyi sıralama teoremi
source: content/F3-set-theory/07-axiom-of-choice/index.md
source_hash: "d605da97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dört önerme birbirinden farklı görünür. Boş olmayan kümelerden oluşan her ailenin, her kümeden bir nokta seçen bir fonksiyonu vardır. Her kümenin bir iyi sıralaması vardır. Her zincirinin üst sınırı olan her kısmi sıralamanın bir maksimal elemanı vardır. Herhangi iki kümenin büyüklükleri karşılaştırılabilir. ZF aksiyomları üzerinde bu dört önerme denktir: herhangi birinden diğer üçünü ispatlayabilirsiniz. @fig:cho-opening bu bölümün ispatladığı okları gösteriyor.

::: figure fig:cho-opening {fig=f3-cho-opening width=0.8}
Seçim aksiyomu, iyi sıralama teoremi, Zorn lemması ve kümelerin karşılaştırılabilirliği. Her ok ZF üzerinde bir gerektirmedir ve yanında onu ispatlayan kısım yazılıdır. Her kutudan her diğer kutuya giden bir ok yolu vardır, bu yüzden dört önerme denktir.
:::

Bölüm 1, seçim aksiyomunu ZFC'nin diğer aksiyomlarıyla birlikte ifade etti (@def:zfc-choice). Bu bölüm onun denk biçimlerini ve kullanımlarını verir. Zermelo'nun iyi sıralama teoremi, seçimden sonlu ötesi özyineleme ile çıkar ve Bölüm 6'daki Hartogs teoremi özyinelemenin durmasını sağlar. Zorn lemması da aynı yolla çıkar. Zorn lemması, cebirin çoğunun kullandığı biçimdir: bir kısmi sıralamayı genişleten bir tam sıralama, bir çizgede maksimal bir bağımsız küme ve her vektör uzayının bir tabanı onunla elde edilir. Son kısımlar seçimin daha zayıf biçimlerine, bunların neyi ispatladığına ve seçimin mantığın bir aksiyomu olduğu Mathlib'e bakar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- seçim aksiyomunu bir seçim fonksiyonu olarak, boş olmayan bir çarpım olarak, bir örten fonksiyonun sağ tersi olarak ve ayrık bir ailenin her kümesiyle tek bir noktada kesişen bir küme olarak ifade etmek;
- iyi sıralama teoremini ve Zorn lemmasını seçim aksiyomundan sonlu ötesi özyineleme ile ispatlamak;
- seçimin, iyi sıralamanın, Zorn lemmasının ve karşılaştırılabilirliğin ZF üzerinde denk olduğunu ispatlamak;
- maksimal nesnelerin var olduğunu ispatlamak için Zorn lemmasını, Tukey lemmasını ve Hausdorff maksimallik ilkesini kullanmak;
- @alg:cho-linear-extension ve @alg:cho-maximal-chain ile sonlu bir kısmi sıralı kümenin doğrusal genişlemesini ve maksimal zincirini hesaplamak;
- sayılabilir seçimin ve bağımlı seçimin neyi ispatladığını ve bir ispatın nerede sonsuz sayıda seçim yaptığını söylemek;
- `Classical.choice`, `zorn_le`, `zorn_subset` ve `Function.Embedding.total` Mathlib önermelerini okumak.

## Ön koşullar

F1, Bölüm 6'dan kısmi ve tam sıralamaları, üst sınırları ve maksimal elemanları (@def:partial-order, @def:total-order, @def:upper-bound, @def:maximal-element), F1, Bölüm 5'ten sağ tersleri (@def:left-inverse) bilmeniz gerekir. Bölüm 1'den seçim aksiyomunu (@def:zfc-choice), Bölüm 3'ten iyi sıralamaları ve ordinalleri (@def:wo-well-order, @thm:wo-ordinal-type), Bölüm 4'ten sonlu ötesi özyinelemeyi (@thm:tfr-recursion), Bölüm 6'dan Hartogs teoremini ve kardinalleri (@thm:crd-hartogs, @def:crd-cardinal) bilmeniz gerekir.
