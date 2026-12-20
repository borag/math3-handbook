---
title: Notlar
source: content/F6-category-theory/06-adjunctions/notes.md
source_hash: "80d78dab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kan, eşlenik funktörleri 1958'de ortaya koydu [@kan1958]. Ana örneği, @exr:adj-kan alıştırmasındaki gibi, değişmeli gruplarda tensör çarpımı ile Hom ikilisiydi. Limitleri ve kolimitleri de köşegen funktörün eşlenikleri olarak tanımladı. Serbest gruplar, serbest modüller ve değişmelileştirme daha eskiydi, ama her birinin kendi evrensel özelliği vardı. Kan'ın tanımı hepsinin aynı biçimde olduğunu gösterdi.

Galois bağlantıları, eşleniklikten daha eskidir. Ore bunları 1944'te adlandırdı ve bunların verdiği kapanış operatörlerini ve kapalı elemanları inceledi [@ore1944]. Galois teorisinin alt gruplar ile ara cisimler arasındaki karşılığı ilk örnektir. @exr:adj-polarity alıştırmasındaki bir bağıntının kutupluluğu ise genel biçimdir. Birkhoff aynı yıllarda tam kafesler kurmak için kutuplulukları kullandı.

Lawvere, eşleniklik kavramının matematiğin temelleri için temel bir kavram olduğunu savundu [@lawvere1969]. $\exists$ ve $\forall$ niceleyicilerini, @exr:adj-lawvere alıştırmasındaki gibi, yerine koymanın sol ve sağ eşleniği olarak okudu. Küme teorisindeki kavramayı da bir eşleniklikle tanımladı. Freyd, Abel kategorileri üzerine kitabında genel eşlenik funktör teoremini ispatladı [@freyd1964]. Ayrıca bazı doğal kategorilerin $\mathsf{Set}$'e giden sadık bir funktörünün olmadığını gösterdi [@freyd1970]. Demek ki unutkan funktör her zaman bulunmaz. Mac Lane'in kitabı, eşlenik funktörlerin her yerde ortaya çıktığı sloganıyla eşleniklikleri konunun merkezî kavramı yaptı [@maclane1998].

## Buradan nereye

Bölüm 7 eşlenik funktör teoremlerini ispatlar: limitleri koruyan ve büyüklük üzerine bir koşulu sağlayan bir funktörün sol eşleniği vardır. Serbest grupları ve @prop:adj-stone-cech önermesindeki Stone-Čech kompaktlaştırmasını bu yolla, kelimeler ve küp kullanmadan kurar. Bölüm 8, her eşlenikliğin bir $G F$ monadı verdiğini gösterir. @sec:adj-galois kısmındaki kapanış operatörleri ise bir kısmi sıralı küme üzerindeki monadlardır. Bölüm 10, @prop:adj-exponential önermesindeki gibi $- \times Y$ funktörünün sağ eşleniği olan kategorileri ve monoidal bir kategoride modüllerin tensör-Hom eşlenikliğini inceler. Bölüm 11, Kan genişletmelerini bir funktör boyunca kısıtlamanın eşlenikleri olarak tanımlar. Bölüm 12 ise bir ön demetin demetini bir yansıma olarak kurar.

`galois` paketi, sonlu kısmi sıralı kümeler arasındaki monoton fonksiyonların alt ve üst eşleniklerini @alg:adj-galois algoritmasıyla hesaplar. Bir Galois bağlantısının kapanış operatörünü de hesaplar. Ayrıca sonlu kategoriler arasındaki bir eşlenikliğin üçgen özdeşliklerini kontrol eder. Testleri taban fonksiyonunu, sonlu kümeler arasındaki fonksiyonların görüntülerini, $3$ nokta üzerindeki bütün topolojilerin Kuratowski kapanışını ve kısa kelimeler üzerinde serbest monoid eşlenikliğini kontrol eder.

## Mathlib

Mathlib'de [@mathlib2026] bir `F ⊣ G` eşlenikliği, `unit` ve `counit` alanları ile @def:adj-unit-counit tanımındaki `left_triangle_components` ve `right_triangle_components` üçgen özdeşliklerini içeren `CategoryTheory.Adjunction` yapısıdır. @def:adj-adjunction tanımındaki hom-kümeleri arasındaki bire bir örten fonksiyon `Adjunction.homEquiv` ile verilir. `Adjunction.homEquiv_unit` ve `Adjunction.homEquiv_counit` ise @eq:adj-transpose eşitliğidir. @thm:adj-unit-counit teoreminin iki inşası `Adjunction.mkOfHomEquiv` ve `Adjunction.mkOfUnitCounit` ile verilir. @thm:adj-unique teoremi `Adjunction.leftAdjointUniq`, @prop:adj-compose önermesi `Adjunction.comp`, @thm:adj-preserves-limits teoremi ise `Adjunction.rightAdjoint_preservesLimits` ile `Adjunction.leftAdjoint_preservesColimits` adlı teoremlerdir. Serbest grup eşlenikliğine `GrpCat.adj`, değişmelileştirmeye `abelianizeAdj`, @prop:adj-discrete-indiscrete önermesine ise `TopCat.adj₁` ile `TopCat.adj₂` karşılık gelir. Yansıtıcı bir alt kategori, içerme funktörü üzerindeki `CategoryTheory.Reflective` sınıfıdır; `compHausToTop.reflective`, `topToCompHaus` yansımasıyla birlikte @prop:adj-stone-cech önermesidir. Bir Galois bağlantısı `GaloisConnection` ile verilir ve `GaloisConnection.adjunction` onu ön sıralamaların bir eşlenikliği yapar. @prop:adj-exponential önermesindeki curry biçimi `ContinuousMap.curry` ile verilir. @thm:adj-adjoint-equivalence teoremi, `Equivalence.toAdjunction` inşasıdır. Birimi, üçgen özdeşliklerini sağlayan bir birimle değiştiren `Equivalence.adjointifyη` de bu inşayla birlikte kullanılır.

## Başka kitaplar

[@maclane1998, Bölüm IV], eşleniklikleri hom-kümeleriyle, birimler ve kobirimlerle ve evrensel oklarla tanımlar. @thm:adj-adjoint-equivalence ile @thm:adj-preserves-limits teoremlerini ispatlar. [@riehl2016, Bölüm 4] çok sayıda örnek içerir ve eşleniklerin tekliğini, @thm:adj-unique teoremindeki gibi, Yoneda lemmasıyla ispatlar. [@leinster2014, Bölüm 2], bu bölümün serbest funktörlerini ve Galois bağlantılarını içeren temel bir giriştir.
