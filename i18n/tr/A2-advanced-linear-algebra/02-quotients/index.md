---
title: Bölüm uzayları
source: content/A2-advanced-linear-algebra/02-quotients/index.md
source_hash: "b7e102a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$W$, düzlemde orijinden geçen bir doğru olsun. $W$'ye paralel doğrular düzlemi doldurur ve her nokta bu doğrulardan tek birinin üzerindedir. @fig:quo-opening içindeki resim bunlardan beşini gösteriyor. Orijinden geçen ve $W$'ye eşit olmayan ikinci bir $L$ doğrusu, her paralel doğruyu tek bir noktada keser. Böylece paralel doğrular $L$'nin noktalarıyla eşleşir ve paralel doğruların kümesi, kesin bir anlamda, bir doğrudur. Bu bölüm o anlamı kesinleştirir. Paralel doğrular $W$'nin yan kümeleridir, bir $V/W$ vektör uzayı oluştururlar ve $L$ ile eşleme bir izomorfizmadır.

::: figure fig:quo-opening {fig=a2-quo-opening width=0.85}
Düzlem, $(2, 1)$ vektörünün gerdiği $W$ doğrusuna paralel doğrulara bölünmüş. Her paralel doğru bir $v + W$ yan kümesidir. Dikey $L$ doğrusu her yan kümeyi bir kez keser. $v$ ve $v'$ noktaları aynı yan kümenin üzerindedir, bu yüzden $v + W$ ve $v' + W$, $\mathbb{R}^2/W$ kümesinin tek bir elemanının iki adıdır.
:::

Bölüm uzayı, bir vektörün $W$ içinde kalan kısmını unutur. “$T$, çekirdeğini yok saydığımızda bire birdir” biçimindeki önermeler için bir araçtır ve A1'deki boyut formüllerine ortak bir ispat verir. Ayrıca bir seçim gerektirmez: A1'in ve Bölüm 1'in aynı amaçla kullandığı $W$ tümleyeni seçilmek zorundadır, oysa $V/W$ yalnızca $V$ ve $W$'ye bağlıdır. Sonraki ciltlerde halkalara, gruplara ve modüllere taşınanın tümleyenler değil, bölüm uzayları olmasının nedeni budur.

Bu bölüm, yan kümeleri ve bölüm uzayını tanımlar, evrensel özelliği ve üç izomorfizma teoremini ispatlar ve $W$'nin $V$ içindeki büyüklüğünü eş boyutla ölçer. Bölüm tam dizilerle biter. Tam diziler, boyut formüllerini yazmanın derli toplu bir yoludur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $u + W$ ve $v + W$ yan kümelerinin ne zaman eşit olduğuna karar vermek ve doğruların ve düzlemlerin yan kümelerini betimlemek;
- $V/W$ bölüm uzayını ve bölüm dönüşümünü tanımlamak ve yan kümeler üzerindeki işlemlerin iyi tanımlı olduğunu ispatlamak;
- her yan küme için bir normal biçim kullanarak $F^n/W$ içinde hesap yapmak;
- $V/W$ üzerinde dönüşümler tanımlamak için evrensel özelliği kullanmak ve birinci, ikinci ve üçüncü izomorfizma teoremlerini ispatlamak;
- bir alt uzayın eş boyutunu, sonsuz boyutta da bulmak;
- doğrusal dönüşümlerin bir dizisinin tam olduğunu kontrol etmek ve boyutları saymak için tam dizileri kullanmak.

## Ön koşullar

A1'den [[subspace|alt uzaylar]], [[subspace-sum|alt uzayların toplamı]] (Bölüm 4), [[basis|tabanlar]] ve [[dimension|boyut]] (Bölüm 5) ile [[kernel|çekirdekler]], [[image|görüntüler]] ve rank-sıfırlık teoremi (Bölüm 6) gerekir. İspatlar üzerine eşlik eden ciltten [[equivalence-relation>|denklik bağıntıları]] ve [[quotient-set>|bölüm kümeleri]] (Bölüm 6) gerekir. Bölüm 1'den sonsuz boyutlu uzayların tabanları ve [[hom-space|doğrusal dönüşümler uzayı]] gerekir.
