---
title: "Notlar"
source: content/F6-category-theory/12-sheaves/notes.md
source_hash: "8925635c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leray demetleri, faisceaux adıyla, sürekli bir dönüşümün homolojisi üzerine 1946 tarihli notlarında, spektral dizilerle birlikte tanıttı [@leray1946]. Onun demetleri, bir uzayın kapalı kümelerine modüller karşılık getiriyordu. Cartan'ın semineri tanımı açık kümelere taşıdı ve @sec:shv-etale kısmındaki étalé uzayı, bir demeti tanımlamanın standart bir yolu oldu.

Serre'in koherent demetler üzerine makalesi, Zariski topolojisi ve düzenli fonksiyonlar demeti üzerindeki modül demetleriyle, demetleri cebirsel geometriye getirdi [@serre1955]. Godement'ın kitabı demet teorisini ve kohomolojisini standart bir araç yaptı [@godement1958]. @prop:shv-exponential önermesindeki tam dizi, bu kohomolojinin uzun tam dizilerinin standart bir örneğini verir.

## Buradan nereye

G13 şemaları uzaylar üzerindeki halka demetlerinden kurar, G7 ise varyeteler üzerindeki, bir demet oluşturan düzenli fonksiyonları inceler. G4, manifoldlar üzerindeki, yine bir demet oluşturan pürüzsüz fonksiyonlarla çalışır; G5 ise yerel sabit demetleri örtü uzaylarına bağlar. Demet koşulu yalnızca örtülere bağlıdır. Açık kümelerin yerine, bir örtü kavramı olan bir kategorinin nesnelerini koymak, bir site üzerindeki demetleri ve Grothendieck'in toposlarını verir.

`sheaf` paketi bölümün algoritmalarını uygular ve testleri @sec:shv-sheaves kısmındaki sayıları Sierpiński uzayı ve span uzayı üzerinde kontrol eder. Testler, $3$ nokta üzerindeki $29$ topolojinin hepsinde, demetleştirmenin sapları aynı olan bir demet olduğunu kontrol eder.

## Mathlib

Mathlib'de [@mathlib2026] bir uzayın açık kümeleri `TopologicalSpace.Opens`, bir ön demet `TopCat.Presheaf`, bir demet ise koşulu `TopCat.Presheaf.IsSheaf` olan `TopCat.Sheaf` olarak geçer. @thm:shv-equalizer teoreminin eşitleyici biçimi `TopCat.Presheaf.isSheaf_iff_isSheafEqualizerProducts` ile verilir. Yapıştırma biçimi, `TopCat.Sheaf.existsUnique_gluing` ve `TopCat.Sheaf.eq_of_locally_eq` ile birlikte `TopCat.Presheaf.IsSheafUniqueGluing` ile verilir.

Saplar ve filizler `TopCat.Presheaf.stalk` ve `TopCat.Presheaf.germ` ile verilir; @prop:shv-germs-equal, `TopCat.Presheaf.section_ext` teoremidir. @thm:shv-stalks-iso, `TopCat.Presheaf.isIso_iff_stalkFunctor_map_iso` ve `TopCat.Presheaf.app_injective_iff_stalkFunctor_map_injective` teoremleridir. Étalé uzayı `TopCat.Presheaf.EtaleSpace` ile verilir. Demetleştirme, filizlerden kurulan `TopCat.Presheaf.sheafify` ile, `TopCat.Presheaf.toSheafify`, `TopCat.Presheaf.sheafifyStalkIso` ve siteler için `CategoryTheory.sheafificationAdjunction` ile birlikte verilir.

@prop:shv-continuous önermesindeki sürekli dönüşüm demetleri `TopCat.sheafToTypes` ve `TopCat.continuousLocal` ile verilir. Gökdelen demeti `skyscraperSheaf` olarak geçer. Direkt ve ters görüntüler `TopCat.Presheaf.pushforward` ve `TopCat.Presheaf.pullback` ile, eşleniklikleri `TopCat.Presheaf.pullbackPushforwardAdjunction` ile verilir. @prop:shv-finite önermesindeki sağ Kan genişlemesi, bir ön sıralamanın Alexandrov topolojisi için `Topology.IsUpperSet.isSheaf_of_isRightKanExtension` teoremidir.

## Başka kitaplar

[@tennison1975] ön demetlere, demetlere, saplara, étalé uzaylarına ve demetleştirmeye kısa bir giriştir. [@maclanemoerdijk1992, Bölüm II], bir uzay üzerindeki küme demetlerini, direkt ve ters görüntüyle birlikte, toposlara doğru ilk adım olarak ele alır.
