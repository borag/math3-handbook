---
title: Mathlib'in düzeni ve adlandırma kuralları
source: content/F4-formal-mathematics/05-mathlib-layout/index.md
source_hash: "932dc13c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 ile 4'teki ispatlar `Nat.succ_le_iff`, `mul_comm` ve `Finset.sum_range_succ` gibi lemmaları kullandı ve `import Mathlib` ile başladı. Bu bölüm, bu adların arkasındaki kütüphane hakkındadır. Mathlib, 8712 dosyada 270 000'den fazla teorem içerir ve hiçbir insan hepsini bilmez. Ama bir düzeni vardır: birkaç üst klasör, hangi dosyanın hangisini kullanabileceğini söyleyen bir içe aktarma çizgesi ve bir lemmanın adını önermesinden tahmin etmenizi sağlayan adlandırma kuralları. @fig:mlib-opening üst klasörleri ve boyutlarını gösteriyor.

::: figure fig:mlib-opening {fig=f4-mlib-opening width=1.0}
Bu kitabın sabitlemesindeki Mathlib'in üst klasörleri; alanlar dosya sayısıyla orantılıdır. Cebir ve kategori teorisi en büyükleridir. A1'in çoğunu barındıran doğrusal cebir klasörü renkli gösterilmiştir. `FieldTheory` ve ondan aşağıdakiler, yani en küçük 15 klasör, tek bir dikdörtgeni paylaşır. Uzun bir ad iki satıra bölünmüştür.
:::

Kısım 5.1 Mathlib'in ne olduğunu, ne kadar büyük olduğunu, nasıl geliştiğini ve bir değişikliğin ona nasıl girdiğini anlatır. Kısım 5.2 klasörleri gezer ve A1'in bölümlerinden içeriklerini barındıran klasörlere giden bir harita verir. Kısım 5.3 bir dosyanın içe aktarmalarını ve kütüphanenin içe aktarma çizgesini, her dosyanın derinliğini hesaplayan bir Go programıyla birlikte okur. Kısım 5.4 uzun adları kısaltan ad alanlarını ve nokta gösterimini açıklar. Kısım 5.5 adlandırma kurallarını, Kısım 5.6 ise kütüphaneyi tek biçimli tutan stil kurallarını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Mathlib'in ne olduğunu söylemek, sabitlemedeki boyutunu vermek ve bir değişikliğin bir daldan master dalına giden yolunu anlatmak;
- Mathlib'in ana klasörlerini adlandırmak ve verilen bir adı bildiren modülü bulmak;
- bir Mathlib dosyasının başlığını okumak ve bir içe aktarmanın neye mal olduğunu açıklamak;
- ad alanlarını, `open` komutunu, `section` bloklarını ve `variable` komutunu kullanmak ve `h.trans h'` gibi nokta gösterimini okumak;
- bir lemmanın adını önermesinden tahmin etmek ve bir addan önerme yazmak;
- linter'ların çıktısını okumak ve kullanımdan kaldırılmış bir adı değiştirmek.

## Ön koşullar

Bu kitabın Bölüm 1 ile 4'ünü bilmeniz gerekir: bir Lean dosyası, infoview, taktik ispatları, yapılar ve tip sınıfları. Kısım 5.3 yönlü çizgeleri (@def:kcon-directed-graph) ve onlarda yol fikrini kullanır. Örnekler F1'den ve A1'den, çoğunlukla da doğrusal dönüşümlerin rank-sıfırlık teoreminden gelir (@thm:rank-nullity-maps).
