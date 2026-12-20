---
title: Notlar
source: content/F6-category-theory/02-functors/notes.md
source_hash: "ed46fb22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Eilenberg ve Mac Lane'in 1945 tarihli makalesinin adı “General theory of natural equivalences”tır [@eilenbergmaclane1945]. Makalenin konusu doğal dönüşümdür. Kategoriler ve funktörler, onu ifade etmek için gereken araçlar olarak devreye girer. İlk örnekleri @thm:fnt-double-dual ve @exr:fnt-character-dual ile verilenlerdi: sonlu boyutlu bir uzay ve onun ikinci duali, sonlu bir değişmeli grup ve onun karakterlerinin karakter grubu. Bunlar, hiçbir seçim gerektirmeyen bir biçimde izomorftur. Bir uzay ile duali ise ancak bir taban seçildikten sonra izomorftur. Makalede ayrıca, bir kategoriden başka bir kategoriye giden funktörlerin kategorisi de vardı ve morfizmaları doğal dönüşümlerdi.

1945'te kontravaryant funktörler, kovaryant olanlardan ayrı tanımlanıyordu. Makale karşıt kategoriyi zaten tanıtmıştı. Ayrıca @def:fnt-contravariant içindeki gibi, kontravaryant bir funktörün karşıt kategori üzerinde kovaryant bir funktör olduğunu not etmişti. Hom-funktörleri ve @thm:fnt-bifunctor içindeki iki değişkenli funktörler de ilk makalede yer alır. Cebirsel topolojideki tensör çarpımı ve homomorfizmalar grubu, Eilenberg ve Mac Lane'in ihtiyaç duyduğu örneklerdi. Doğal dönüşümlerin funktörlerle bileşkesini alma kuralları ve @thm:fnt-interchange içindeki değiş tokuş kuralı, sonraki yıllarda standart araçlar hâline geldi. Mac Lane'in kitabı [@maclane1998], bütün bu konunun klasik anlatımıdır.

## Buradan nereye

Bölüm 3, bir funktörün iki kategoriyi doğal izomorfizma farkıyla ne zaman aynı yaptığını sorar. @prop:fnt-mat-vect ile verilen $\mathrm{Mat}_K \to \mathsf{Vect}_K$ funktörü ilk örnektir: tam sadıktır, kategorilerin izomorfizması değildir ve Bölüm 3 bunun bir denklik olduğunu gösterir. Bölüm 4, @def:fnt-hom-functors içindeki hom-funktörlerini inceler ve bir hom-funktöründen çıkan doğal dönüşümleri betimleyen Yoneda lemmasını ispatlar. Ön demetlerin $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ funktör kategorisi, o bölümün çalışma ortamıdır. Bölüm 5, bir limiti, küçük bir kategoriden çıkan bir funktör üzerindeki doğal bir koni olarak tanımlar. Bu funktör, @ex:fnt-diagrams içindeki gibi bir diyagramdır. Bölüm 6, @sec:fnt-functors içindeki serbest funktörler ve unutkan funktörler gibi eşlenik funktörleri tanımlar. Bölüm 13, kategorilerin, funktörlerin ve doğal dönüşümlerin 2-kategorisine döner.

`functors` paketi, sonlu kategoriler arasındaki bir funktörün yasalarını kontrol eder, doğal dönüşümleri sayar ve bir funktörün tam ya da sadık olup olmadığına karar verir. Sonraki bölümler onu sonlu kategorilerin temsil edilebilir funktörleri, limitleri ve eşlenik funktörleri için kullanır.

Mathlib'de [@mathlib2026] bir funktör `CategoryTheory.Functor` ile gösterilir ve `C ⥤ D` biçiminde yazılır. `F.obj` ve `F.map` ile `Functor.map_id` ve `Functor.map_comp` yasaları ona aittir. Bir doğal dönüşüm `CategoryTheory.NatTrans` ile gösterilir. Bu, `CategoryTheory.Functor.category` funktör kategorisinin bir `F ⟶ G` morfizmasıdır ve `NatTrans.naturality` yasasına sahiptir. Bir doğal izomorfizma, funktör kategorisinin bir `F ≅ G` izomorfizmasıdır. `NatIso.ofComponents` onu, @thm:fnt-componentwise-iso içindeki gibi bileşenlerinden kurar. Yatay bileşke `NatTrans.hcomp`, değiş tokuş kuralı ise `NatTrans.exchange` ile gösterilir. Sadık ve tam funktörler `Functor.Faithful` ve `Functor.Full` sınıflarıdır. `Functor.FullyFaithful` ise hom-kümeleri üzerindeki ters dönüşümleri veren yapıdır. Somut bir kategori `CategoryTheory.ConcreteCategory`, unutkan funktör `CategoryTheory.forget`, @ex:fnt-hom-bifunctor içindeki iki değişkenli hom funktörü `Functor.hom` ve küçük kategoriler kategorisi `CategoryTheory.Cat` ile gösterilir. Bir monoidin $\mathsf{B}M$ kategorisi `CategoryTheory.SingleObj`, bir grubun etki kategorisi `Action` ile gösterilir. Bir uzaydan ikinci dualine giden doğal dönüşüm `Module.Dual.eval`, sonlu boyutta ise izomorfizma `Module.evalEquiv` olur.

## Başka kitaplar

[@maclane1998, Bölüm I ve II], funktörleri ve doğal dönüşümleri, kategorilerin kategorisini ve funktör kategorilerini tanımlar. Cebirden ve topolojiden çok sayıda örnek içerir. [@riehl2016, Bölüm 1] aynı konuyu daha çok örnekle verir ve ikinci duali ve doğallığın başka örneklerini ayrıntılı biçimde sunar. [@leinster2014, Bölüm 1] üçü arasında en yumuşak olanıdır ve funktörler ile doğallık üzerine çok sayıda kısa alıştırma içerir.
