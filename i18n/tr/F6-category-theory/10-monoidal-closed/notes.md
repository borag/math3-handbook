---
title: "Notlar"
source: content/F6-category-theory/10-monoidal-closed/notes.md
source_hash: "65da54ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bénabou, çarpması olan kategorileri 1963'te tanımladı. Aynı yıl Mac Lane beşgeni ve altıgenleri ifade etti ve bunların bütün öteki diyagramları gerektirdiğini ispatladı [@maclane1963natural]. Kelly 1964'te Mac Lane'in aksiyomlarından bazılarının ötekilerden çıktığını gösterdi; geriye @def:mcc-monoidal tanımındaki beşgen ve üçgen kaldı.

Eilenberg ve Kelly 1966'da, iç hom iki değişkenli bir funktör olmak üzere, kapalı kategorileri tanımladı [@eilenbergkelly1966]. Lawvere eşlenik funktörleri mantığın temeline koydu ve Kartezyen kapalı bir kategorinin üstelini gerektirme olarak okudu [@lawvere1969]. Lambek sonraki yıllarda tipli $\lambda$-hesabının ve Kartezyen kapalı kategorilerin aynı şeyi betimlediğini gösterdi; Scott ile yazdığı kitap konuyu bütünüyle anlatır [@lambek1986].

## Buradan nereye

F14 cildi monoidal kategorileri geliştirir: dizgi diyagramları, monoid nesnesi olarak Hopf cebirleri, örgü gruplarından gelen örgüler ve zenginleştirilmiş kategoriler. Bölüm 12, bir uzayın açık kümeleri üzerindeki ön demetlere döner. F10 cildi, Kartezyen kapalı olan toposları inceler. A6 cildi, değişmeli bir halka üzerindeki modüllerin kapalı yapısını, yani tensör-Hom eşlenikliğini ispatlar.

`monoidal` paketi @alg:mcc-kronecker, @alg:mcc-pentagon ve @alg:mcc-curry algoritmalarını gerçekler. Testleri $\mathbb{Q}^2 \otimes \mathbb{Q}^3$'ün takasını, $1$, $2$, $2$ ve $3$ boyutları üzerindeki beşgeni ve $4$ elemanlı bir kümeden $3$ elemanlı bir kümeye giden $81$ fonksiyonu kontrol eder.

## Mathlib

Mathlib'de [@mathlib2026] monoidal bir kategori, `tensorObj`, `tensorUnit`, `associator`, `leftUnitor` ve `rightUnitor` ile birlikte `MonoidalCategory` sınıfıdır. Aksiyomlar `MonoidalCategory.pentagon` ve `MonoidalCategory.triangle`'dır. Tutarlılık teoremi, `FreeMonoidalCategory` serbest monoidal kategorisindedir; orada `FreeMonoidalCategory.subsingleton_hom`, iki kelime arasında en çok bir morfizma olduğunu söyler. Gevşek ve güçlü monoidal funktörler `Functor.LaxMonoidal` ve `Functor.Monoidal`'dır.

Örgülü ve simetrik kategoriler `BraidedCategory` ve `SymmetricCategory`'dir. Bir monoid nesnesi `MonObj`'dir ve @thm:mcc-endofunctor-monads teoremi `Monad.monadMonEquiv`'dir. Kapalı bir monoidal kategori, `ihom`, `ihom.adjunction` ve `ihom.ev` ile birlikte `MonoidalClosed`'dur. @thm:mcc-vect-closed teoreminin vektör uzayları `ModuleCat.monoidalClosedHomEquiv`'i verir.

Mathlib'in Kartezyen kapalı bir kategori için ayrı bir sınıfı yoktur. Çarpımların monoidal yapısı olan `CartesianMonoidalCategory`'yi `MonoidalClosed` ile birlikte kullanır ve üstellenebilir bir nesne `Closed`'dur. Örnekler `Cat.cartesianClosed`, `Type`'ın kapalı yapısı ve @thm:mcc-presheaf-ccc için `FunctorToTypes.monoidalClosed`'dur. Dağılma özelliği `isMonoidalDistrib.of_symmetric_monoidal_closed`'dur.

## Başka kitaplar

[@maclane1998, Bölüm VII ve XI] monoidal kategorileri, tutarlılığı, monoid nesnelerini ve kapalı kategorileri ele alır. [@lambek1986, Kesim I] tipli $\lambda$-hesapları ile Kartezyen kapalı kategorilerin denkliğini ispatlar.
