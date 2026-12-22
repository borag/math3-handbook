---
title: "Notlar"
source: content/F6-category-theory/11-kan-extensions/notes.md
source_hash: "2b2e712d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kan, adını taşıyan genişlemeleri eşlenik funktörler üzerine 1958 tarihli makalesinde, @sec:kan-pointwise kısmındaki gibi, bugün virgül kategorileri denen kategoriler üzerinden limitlerle kurdu [@kan1958]. Frobenius'un indüklenmiş temsilleri daha eski örneklerdir ve @sec:kan-induced kısmı bunların $G$-kümeleri için benzerini verir.

Gabriel ve Ulmer, Kan genişlemelerini ve yoğun funktörleri, yerel olarak sunulabilir kategoriler üzerine kitaplarında inceledi [@gabrielulmer1971]. @sec:kan-density kısmındaki yoğunluk teoremi onların araçlarından biridir. Mac Lane, kitabının Kan genişlemeleri üzerine bölümünü, @sec:kan-adjoints kısmındaki listeyle “Bütün kavramlar Kan genişlemesidir” adlı bir kapanış kısmıyla bitirdi [@maclane1998, Kısım X.7].

## Buradan nereye

Bölüm 12, bir topolojik uzay üzerindeki ön demetleri ve demetleri inceler. Yoneda gömmesi boyunca genişletme, simpleksel bir kümenin geometrik gerçeklemesini verir. $[n]$'yi bir kategori olarak $[n]$ zincirine gönderen funktör için genişlemenin sağ eşleniği bir kategorinin siniridir ve G5 bu simpleksel yöntemleri geliştirir. A6 cildi, bir kouç olan modüllerin tensör çarpımını ele alır.

`kan` paketi @sec:kan-compute kısmındaki algoritmaları gerçekler ve testleri bu bölümün sonuçlarını küçük kategoriler ve gruplar üzerinde kontrol eder.

## Mathlib

Mathlib'de [@mathlib2026] `F`'nin `L` boyunca bir sol Kan genişlemesi bir `Functor.LeftExtension`'dır ve `Functor.IsLeftKanExtension` onun evrensel olduğunu söyler. Seçilmiş genişleme, birimi `Functor.leftKanExtensionUnit` olan `Functor.leftKanExtension`'dır; dualleri `Functor.RightExtension`, `Functor.IsRightKanExtension` ve `Functor.rightKanExtension`'dır. `Functor.lan` ve `Functor.ran` funktörleri, `Functor.lanAdjunction` ve `Functor.ranAdjunction` yoluyla @thm:kan-adjoint teoremini verir.

Bir nesne üzerindeki virgül kategorileri `CostructuredArrow` ve `StructuredArrow`'dur. @def:kan-pointwise tanımındaki noktasal genişlemeler `Functor.LeftExtension.IsPointwiseLeftKanExtension` ve `Functor.HasPointwiseLeftKanExtension`'dır. @eq:kan-pointwise formülü `Functor.leftKanExtensionObjIsoColimit`'tir ve @prop:kan-preserve önermesi `Functor.PreservesLeftKanExtension`'ı kullanır.

Yoğunluk teoremi `Functor.Elements.isColimitYonedaCocone`'dur ve `denseAtYoneda` onu virgül kategorileriyle ifade eder. @thm:kan-yoneda-extension teoremindeki eşleniklik `Presheaf.restrictedULiftYonedaAdjunction`'dır. Uçlar ve kouçlar, `Limits.Wedge` ve `Limits.Cowedge` ile birlikte `Limits.end_` ve `Limits.coend`'dir. Sinir `nerve`'dir ve `nerveAdjunction`, `nerveFunctor`'ı bir sağ eşlenik yapar.

## Başka kitaplar

[@maclane1998, Bölüm X] Kan genişlemelerini, kouçları, noktasal formülü ve yoğunluğu ele alır. [@riehl2016, Bölüm 6] noktasal formülü ispatlar ve topolojiden birçok örnekle, Kan genişlemesi olan kavramları listeler.
