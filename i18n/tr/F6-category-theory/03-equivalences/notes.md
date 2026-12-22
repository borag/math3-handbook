---
title: Notlar
source: content/F6-category-theory/03-equivalences/notes.md
source_hash: "669990a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kategoriler üzerine ilk makale, 1945'te Eilenberg ve Mac Lane tarafından yazılmıştı ve @def:eqv-isomorphism içindeki kategorilerin izomorfizmasını zaten içeriyordu [@eilenbergmaclane1945]. Bir uzay ile onun ikinci duali gibi doğal izomorfizma örnekleri, @sec:eqv-duality içindeki dualitelere sözcüğü anmadan yer veriyordu. Yalnızca doğal izomorfizma farkıyla ters olan funktörlerle tanımlanan denklik kavramı, homolojik cebirin ve demetlerin kategorileri geliştikçe izleyen yıllarda kullanılmaya başlandı. Mac Lane'in kitabı [@maclane1998], @thm:eqv-criterion ölçütünü ve iskeletleri bugünkü biçimleriyle verir.

Dualiteler kategorilerden daha eskidir. Stone 1936'da her Boole cebirinin bir küme cebiri olduğunu ispatladı ve Boole cebirlerini, @exr:eqv-stone içindeki gibi, halkalar olarak inceledi [@stone1936]. 1937'de temsilin uzaylarını, yani hem kapalı hem açık kümelerden oluşan bir tabana sahip kompakt Hausdorff uzaylarını betimledi [@stone1937]. Gelfand'ın fonksiyon cebirleri için dualitesi ve Pontryagin'in değişmeli gruplar için dualitesi aynı yıllarda ortaya çıktı. Bu bölümün diliyle bu sonuçların her biri bir dual denkliktir. Morita 1958'de, @exr:eqv-morita içindeki gibi, iki halkanın izomorf olmadan denk modül kategorilerine sahip olabileceğini gösterdi.

## Buradan nereye

Bundan sonra denk olan iki kategori aynı sayılır ve bir yapı, bir denklik onu koruyorsa iyidir. Bölüm 4, her kategoriden bir funktör kategorisine tam sadık bir funktör veren Yoneda lemmasını ispatlar. Böylece her kategori, bir funktör kategorisinin tam alt kategorisine denktir. Bölüm 5 limitleri tanımlar ve @prop:eqv-preserves onlara genişler. Bölüm 6 eşlenik funktörleri tanımlar ve bir denklik, bir eşleniklik çiftinin özel bir durumudur. Bölüm 13 bu bölümün Mathlib adlarını okur.

`equiv` paketi, sonlu bir kategorinin nesnelerini sınıflara ayırır, bir iskelet kurar ve bir funktörün @thm:eqv-criterion içindeki iki koşulu sağlayıp sağlamadığına karar verir. Onunla @thm:eqv-criterion ölçütü sonlu bir hesaplamaya dönüşür.

Mathlib'de [@mathlib2026] bir denklik, `C ≌ D` biçiminde yazılan `CategoryTheory.Equivalence` yapısıdır. Funktörü, tersini ve `unitIso : 𝟭 C ≅ functor ⋙ inverse` ile `counitIso` doğal izomorfizmalarını içerir. Bunlar @def:eqv-equivalence içindeki $\eta$ ve $\varepsilon$'dur. Ayrıca bunları birbirine bağlayan bir üçgen yasası da içerir. Bu yüzden Mathlib'in denklikleri eşlenik denkliklerdir ve bu kavram Bölüm 6'daki eşleniklik çiftleriyle birlikte gelir. Her denklik, $\varepsilon$ değiştirilince eşlenik bir denkliğe dönüşür, bu yüzden hiçbir şey kaybedilmez. Ters denklik `Equivalence.symm`, bileşke ise `Equivalence.trans` ile verilir, tıpkı @prop:eqv-inverse ve @prop:eqv-compose gibi. `Functor.IsEquivalence` sınıfı, bir funktörün sadık ve tam olduğunu ve her nesneye izomorfizma farkıyla ulaştığını söyler. `Functor.asEquivalence` yapıyı bu sınıftan kurar, tıpkı @thm:eqv-criterion gibi. İkinci koşul `Functor.EssSurj`'dir. İskeletsel bir kategori `CategoryTheory.Skeletal`, iskelet `skeletonEquivalence : Skeleton C ≌ C` ile birlikte `CategoryTheory.Skeleton`, bir ön sıralamanın iskeleti ise `ThinSkeleton`'dır. Karşıt kategoriler için @ex:eqv-isomorphisms içindeki izomorfizma `opOpEquivalence : Cᵒᵖᵒᵖ ≌ C`'dir.

## Başka kitaplar

[@maclane1998, Kısım IV.4] denklikleri tanımlar, ölçütü ispatlar ve iskeletleri tartışır. [@riehl2016, Bölüm 1] denklikleri, aralarında matrisler ile uzayların denkliğinin de bulunduğu birçok örnekle ele alır. [@leinster2014, Bölüm 1] alıştırmalı temel bir anlatıma sahiptir. [@andersonfuller1992], @exr:eqv-morita içindeki Morita teorisi için standart kaynaktır.
