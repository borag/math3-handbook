---
title: "Notlar"
source: content/A9-lie-algebras/01-lie-algebras/notes.md
source_hash: "83b7d73d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Sophus Lie, 1870'lerden başlayarak sürekli dönüşüm gruplarını inceledi. Bunların sonsuz küçük dönüşümlerinin bir parantez altında kapalı olduğunu buldu. Teoriyi Friedrich Engel ile birlikte üç ciltte ortaya koydu; birincisi 1888'de yayımlandı [@lie1888]. Wilhelm Killing, inceleme konusu olarak grupları değil, sonsuz küçük dönüşümlerin cebirini aldı. 1888'den 1890'a kadar dört makalede bu cebirlerin yapısını inceledi ve $\mathbb{C}$ üzerinde basit olanları buldu [@killing1888]. “Lie cebiri” sözü 1930'larda geldi; ondan önce bu nesneler sonsuz küçük gruplardı. Hawkins, konuyu Lie ve Killing'den Cartan ve Weyl'e kadar izler [@hawkins2000]; Stillwell ise onu matris gruplarından kurar [@stillwell2008].

## Buradan nereye

Bölüm 2, $\mathfrak{sl}_2$'nin $\mathbb{C}$ üzerindeki sonlu boyutlu bütün modüllerini bulur. Bölüm 3, $\mathfrak{b}_n$, $\mathfrak{n}_n$ ve Heisenberg cebiri gibi çözülebilir ve nilpotent cebirleri inceler. Bölüm 4, Killing formunu tanıtır, yarı basit bir cebirin her türetmesinin bir iç türetme olduğunu ispatlar ve $\mathfrak{so}_3$ ile $\mathfrak{sl}_2(\mathbb{R})$ gerçek cebirlerini birbirinden ayırır. Bölüm 10, sol modülleri Kısım 1.7'nin Lie modülleri olan evrensel zarf cebirini kurar.

Mathlib'de [@mathlib2026] bir Lie cebiri, değişmeli bir halka üzerinde bir `LieAlgebra` yapısı olan bir `LieRing`'dir ve Jacobi özdeşliği `lie_jacobi`'dir. Birleşmeli bir halkanın parantezi `Ring.lie_def`'tir ve @prop:lalg-associative önermesini verir. Vektörel çarpım `crossProduct`'tır; onunla birlikte `jacobi_cross`, `leibniz_cross`, `cross_anticomm` ve `Cross.lieRing` örneği vardır. Klasik cebirler `LieAlgebra.SpecialLinear.sl`, `LieAlgebra.Orthogonal.so` ve `LieAlgebra.Symplectic.sp`'dir. Öteki adlar `LieSubalgebra`, `LieIdeal`, `LieHom`, `LieAlgebra.center`, `LieDerivation` ile `LieDerivation.ad`, `LieModule`, `LieModule.IsIrreducible`, `LieAlgebra.IsSimple` ve `IsLieAbelian`'dır. @thm:lalg-sl2-simple, @prop:lalg-dim-two ve @prop:lalg-so4 Mathlib'de bu biçimde yoktur; Heisenberg cebiri ve yapı sabitleri de yoktur.

## Başka kitaplar

[@humphreys1972, Bölüm 1] bu bölümü on dört sayfada işler. [@erdmannwildon2006, Bölüm 3], @exr:lalg-dim-three alıştırmasının konusu olan, $\mathbb{C}$ üzerinde boyutu en çok $3$ olan Lie cebirlerini sınıflandırır. [@fultonharris1991] gruplardan başlar; [@hall2015, Bölüm 3] ise bir matris Lie grubunun Lie cebirini, Kısım 1.8'deki gibi, üstelle tanımlar.
