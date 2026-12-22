---
title: Notlar
source: content/F6-category-theory/04-yoneda/notes.md
source_hash: "3b557c2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Cayley 1854'te, @thm:yon-cayley teoremindeki sol çarpmalarla her grubun bir permütasyon grubu olduğunu gösterdi [@cayley1854]. Bir nesnenin, ona giden morfizmalarla bilindiğinin ispatı, genel bir kategoride aynı argümandır. Yoneda bunu 1950'lerin başında buldu. Modüllerin homolojisi üzerine 1954 tarihli makalesi, @exr:yon-ext alıştırmasındaki gibi, $\operatorname{Ext}^n$ gruplarını tam dizi sınıflarıyla tanımladı ve @thm:yon-lemma teoremindeki birebir örten fonksiyon, modüller üzerindeki funktörler için orada ortaya çıkar [@yoneda1954]. Mac Lane lemmayı Paris'te Yoneda'dan duydu ve ona adını verdi; kitabı lemmayı @thm:yon-lemma teoremindeki biçimde ifade eder [@maclane1998]. Grothendieck, temsil edilebilir funktörleri cebirsel geometrinin başlıca aracı yaptı. Bu geometride bir uzay, noktalarının funktörü aracılığıyla incelenir. Kelly lemmayı, @exr:yon-enriched alıştırmasındaki doğrusal kategoriler gibi zenginleştirilmiş kategoriler için ispatladı [@kelly1982].

Evrensel özellikler lemmadan daha eskidir. @ex:yon-universal örneğindeki serbest grupların, tensör çarpımlarının ve kesirler cisimlerinin her biri 1950'den önce bir evrensel özellikle tanımlanmıştı ve her birinin teklik ispatı yeniden yazılmıştı. @thm:yon-unique hepsini kapsayan tek ispattır.

## Buradan nereye

Bölüm 5, limitleri ve kolimitleri temsil olarak tanımlar: bir diyagramın limiti, o diyagram üzerindeki konilerin ön demetini temsil eder. @sec:yon-elements kısmındaki elemanlar kategorisi, temsil edilebilir ön demetlerden bir ön demet kuran kolimitin indeksidir. Bölüm 6, eşlenik funktörleri hom-kümeleri arasındaki doğal birebir örten fonksiyonlarla tanımlar ve Yoneda lemması bir eşleniğin doğal izomorfizma farkıyla tek olduğunu gösterir. Bölüm 12, @ex:yon-presheaves örneğindeki sürekli fonksiyonların ön demeti gibi yapıştırma koşulu taşıyan ön demetler olan demetleri inceler. Bölüm 13, bu bölümdeki Mathlib adlarını okur.

`yoneda` paketi sonlu kategoriler üzerinde ön demetler kurar, doğal dönüşümleri bir aramayla listeler ve elemanlar kategorisini kurar. Bu paketle @thm:yon-lemma ve @thm:yon-elements sonlu testlere dönüşür.

Mathlib'de [@mathlib2026] Yoneda gömmesi `CategoryTheory.yoneda : C ⥤ Cᵒᵖ ⥤ Type v` olarak geçer ve `Yoneda.fullyFaithful`, @thm:yon-embedding teoremindeki gibi onun tam sadık olduğunu söyler. @thm:yon-lemma teoremindeki birebir örten fonksiyon, bir dönüşümü `𝟙 X` noktasındaki değerine gönderen `yonedaEquiv` fonksiyonudur ve her iki değişkende doğallığı `yonedaLemma` izomorfizmasıdır. Kovaryant sürümler `coyoneda` ve `coyonedaEquiv` olarak geçer. Bir `F` ön demetinin `X` ile temsili, `homEquiv` doğal birebir örten fonksiyonuyla birlikte `F.RepresentableBy X` yapısıdır ve `F.IsRepresentable` böyle bir temsilin var olduğunu söyler. @thm:yon-unique teoremi `RepresentableBy.uniqueUpToIso` olarak geçer. Elemanlar kategorisi `Functor.Elements` olarak geçer ve `obj` ile `val` alanları vardır. Mathlib okları ters çevirir: bir ön demet için `F.Elements` içinde `(X, x)`'ten `(Y, y)`'ye bir morfizma, `C` içinde bir `Y ⟶ X` morfizmasıdır. Bu yüzden @thm:yon-elements teoremindeki son nesneler Mathlib'de başlangıç nesneleridir ve teorem, `Functor.Elements.isInitialOfRepresentableBy` ile birlikte `Functor.Elements.hasInitial_iff_isRepresentable` olarak geçer.

## Başka kitaplar

[@maclane1998, Kısım III.2] Yoneda lemmasını ispatlar ve evrensel elemanları tartışır, Kısım III.1 ise evrensel okları ele alır. [@riehl2016, Bölüm 2], temsil edilebilir funktörlerin, Yoneda lemmasının ve elemanlar kategorisinin birçok örnekle uzun bir incelemesidir. [@leinster2014, Bölüm 4], bu bölümdekiyle aynı örnekleri kullanan temel bir anlatım sunar. [@kelly1982], lemmayı zenginleştirilmiş kategoriler için verir.
