---
title: Notlar
source: content/A6-modules/09-length-krull-schmidt/notes.md
source_hash: "00b05754"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Remak, 1911'de sonlu bir grubun ayrışmaz gruplardan oluşan bir direkt çarpıma ayrışımının izomorfizma farkıyla tek olduğunu ispatladı [@remak1911]. Krull, 1925'te sonucu iki zincir koşulunu da sağlayan operatörlü değişmeli gruplara genişletti. Bunlar, bu bölümün diliyle sonlu uzunluklu modüllerdir [@krull1925]. Schmidt, 1928'de değişmeli olması gerekmeyen operatörlü gruplar için bir ispat verdi [@schmidt1928]. Noether, 1921'de idealler için artan zincir koşulunu kullanmıştı [@noether1921] ve zincir koşulları teorinin çerçevesi oldu.

Fitting, @thm:flen-fitting içindeki lemmayı 1933'te, grupların endomorfizma halkaları üzerine çalışırken ispatladı [@fitting1933]. Azumaya, 1950'de teklik ispatının yalnızca toplam terimlerinin endomorfizma halkalarının yerel olmasını gerektirdiğini gördü ve teoremi bu biçimde, her büyüklükteki direkt toplamlar için ispatladı [@azumaya1950].

## Buradan nereye

Bölüm 10, basit ve yarı basit modülleri, yani bileşim serileri parçalanan modülleri inceler. Bölüm 11, Artin-Wedderburn teoremini ispatlamak için bir halkanın kendi üzerinde bir modül olarak uzunluğunu kullanır. Bölüm 12 ise sol Artin halkasının sol Noether halkası olduğunu gösterir. A7'de bir Noether yerel halkası üzerindeki modüllerin uzunluğu katlılıkları ölçer ve Artin halkaları sıfır boyutlu halkalardır. A8, bir sonlu grubun temsillerini ayrıştırır. Cismin karakteristiği grubun mertebesini bölüyorsa toplam terimleri ayrışmazdır ama her zaman basit değildir ve @thm:flen-krull-schmidt yine de onları tek yapar.

Mathlib'de [@mathlib2026] `IsArtinian`, @def:flen-artinian-module tanımıdır ve `IsNoetherian` Noether koşuludur. `Module.length`, değerlerini $\mathbb{N} \cup \{\infty\}$ içinden alan @def:flen-length tanımıdır ve `isFiniteLength_iff_isNoetherian_isArtinian`, `IsFiniteLength` yüklemi için @thm:flen-finite-length teoremidir. `Module.length_eq_add_of_exact`, @thm:flen-length-additive teoremidir. `CompositionSeries.jordan_holder`, `JordanHolderLattice` yapısına sahip her kafes için @thm:flen-jordan-holder teoremidir. `LinearMap.eventually_isCompl_ker_pow_range_pow`, @thm:flen-fitting teoremidir ve `IsLocalRing`, @exr:flen-local-one-minus alıştırmasının 1. maddesindeki biçimiyle @def:flen-local-ring tanımıdır. Bu Mathlib'de bir Krull-Schmidt teoremi bulamadık, bu yüzden @thm:flen-krull-schmidt orada yenidir.

## Başka kitaplar

[@lam2001, Kısım 19], yerel halkaları, Fitting lemmasını ve Krull-Schmidt-Azumaya teoremini ele alır. [@andersonfuller1992, Bölüm 3], zincir koşullarını, uzunluğu ve modüllerin ayrışımını ele alır.
