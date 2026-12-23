---
title: "Notlar"
source: content/G8-riemannian-geometry/02-levi-civita-connection/notes.md
source_hash: "d45f3923"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Christoffel 1869'da, bir değişken değişiminin, diferansiyellere göre bir kuadratik formu ne zaman bir başkasına dönüştürdüğünü sordu [@christoffel1869]. Onun adını taşıyan semboller orada ortaya çıkar. Ricci bu semboller üzerine bir tensör hesabı kurdu ve öğrencisi Levi-Civita ile birlikte 1900'de bunun bir anlatımını yazdı [@riccilevicivita1900].

Geometrik anlam 1917'de geldi. Levi-Civita, bir Öklid uzayı içindeki bir manifoldu ele aldı ve bir vektörü bir eğri boyunca, türevi manifolda normal kalacak biçimde hareket ettirdi [@levicivita1917]. Bu, @fig:lcc-opening içindeki resimdir. Sonucun yalnızca metriğe bağlı olduğunu gösterdi ve eğriliği küçük bir paralelkenarın çevresindeki taşımadan okudu. Bir yıl sonra Weyl taşımayı ilk nesne olarak aldı ve hangi taşımaların bir metriğe bir çarpan farkıyla uyduğunu sordu [@weyl1918] (@exr:lcc-weyl). Cartan, @thm:lcc-cartan-first teoremindeki gibi, hareketli çatıları ve formları, ayrıca burulması olan koneksiyonları kullandı. Koszul, @def:lcc-connection içindeki iki kuralla tanımı 1950 dolaylarında verdi. Ambrose ve Singer holonomi üzerine teoremlerini 1953'te ispatladı [@ambrosesinger1953].

## Buradan nereye

Bölüm 3 $D_t c' = 0$ olan eğrileri, Bölüm 4 Levi-Civita koneksiyonunun $R$ tensörünü inceler. Bölüm 5, @eq:lcc-symmetry ile eğri aileleri boyunca türev alır. Bölüm 11, @prop:lcc-biinvariant önermesindeki gibi, bir simetrik uzayın koneksiyonunu Lie cebirinden bulur. G11 karakteristik sınıfları eğrilikten kurar. C15, @rem:lcc-nondegenerate gereğince, @thm:lcc-levi-civita teoremini pozitif olmayan metrikler için kullanır.

## Başka kitaplar

[@lee2018, Bölüm 4 ve 5] vektör demetleri üzerinde koneksiyonları, taşımayı ve Levi-Civita koneksiyonunu içerir. [@docarmo1992, Bölüm 2] teğet demet üzerine kısa bir anlatımdır. [@kobayashinomizu1963, Bölüm 2 ve 3] asli demetlerden başlar ve Ambrose ve Singer teoremini eksiksiz ispatlar. Kitapları karşılaştırırken işaretlere ve indislere dikkat edin: bazıları $\Gamma$'nın birinci alt indisini alanın indisi olarak alır, bazıları da $R$'yi karşıt işaretle tanımlar.

Mathlib'de vektör demetleri üzerinde koneksiyonlar `CovariantDerivative` olarak, yerel koşul `IsCovariantDerivativeOn` ile vardır [@mathlib2026]. İki koneksiyonun farkı, @prop:lcc-affine önermesindeki gibi, `CovariantDerivative.difference` tensörüdür. Mathlib'de `CovariantDerivative.torsion` ve Levi-Civita koneksiyonu için `CovariantDerivative.leviCivitaConnection` vardır. Bunun tekliği `CovariantDerivative.IsLeviCivitaConnection.uniqueness`'tır. Mathlib'de paralel taşıma ve bir koneksiyonun eğriliği henüz yoktur.
