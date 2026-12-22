---
title: "Notlar"
source: content/C5-data-analysis/09-spectral-clustering/notes.md
source_hash: "3bc792e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

W. Zachary bir üniversite karate kulübünü, iki kulübe bölünene kadar, üç yıl izledi [@zachary1977]. 34 üyesi arasındaki bağları kaydetti ve bölünmeyi, eğitmen ile yönetici arasındaki bir en küçük kesimle öngördü. Kesimi, biri dışında bütün üyeleri katıldıkları kulübe yerleştirdi; istisna üye 9'du. @sec:spc-opening kısmının verisi onundur.

W. Donath ve A. Hoffman 1973'te bir çizgeyi özvektörleriyle parçalara ayırmayı önerdi ve kesimi özdeğerlerle sınırladı [@donath1973]. Aynı yıl M. Fiedler, Laplasyenin ikinci özdeğerine çizgenin cebirsel bağlantılılığı adını verdi [@fiedler1973]. J. Cheeger 1970'te, kompakt bir Riemann manifoldunun izoperimetrik sabitinin, Laplasyeninin sıfırdan farklı ilk özdeğerini alttan sınırladığını ispatladı [@cheeger1970]. N. Alon ve V. Milman bu türden eşitsizlikleri 1985'te çizgeler için ispatladı [@alon1985]. A. Sinclair ve M. Jerrum 1989'da, bir Markov zincirinin ne kadar hızlı karıştığını sınırlamak için, geçiş matrisine uygulanan @thm:spc-cheeger eşitsizliğiyle iletkenliği kullandı [@sinclair1989]. F. Chung, 1997 tarihli kitabında normalleştirilmiş Laplasyenin teorisini kurdu [@chung1997].

J. Shi ve J. Malik 2000'de, görüntüleri bölütlemek için, $L_{\mathrm{rw}}$'nin özvektörlerini gevşetmesi olarak kullanarak normalleştirilmiş kesimi tanıttı [@shimalik2000]. A. Ng, M. Jordan ve Y. Weiss 2002'de @alg:spc-njw algoritmasını önerdi ve başarısını ideal durum ve bir pertürbasyon sınırıyla açıkladı [@ngjordanweiss2002]. U. von Luxburg 2007 tarihli öğretici makalesinde üç Laplasyeni ve üç çizgeyi karşılaştırdı [@vonluxburg2007].

## Buradan nereye

Bu cildin Bölüm 11'i Gauss ağırlıklarını bir çekirdek olarak okur. C12 Makine Öğreniminin Matematiği cildi, çizge Laplasyenlerini çizgeler üzerinde ve az etiketle öğrenme için kullanır.

## Başka kitaplar

F. Chung [@chung1997], Cheeger eşitsizliğini ve normalleştirilmiş Laplasyen için başka birçok sınırı, ana uygulama olarak rastgele yürüyüşlerle ispatlar. U. von Luxburg [@vonluxburg2007], spektral kümelemenin kesimlerden, rastgele yürüyüşlerden ve pertürbasyon teorisinden üç türetilişiyle ve çizgenin seçimi üzerine pratik öğütlerle birlikte kısa bir taramasını verir.
