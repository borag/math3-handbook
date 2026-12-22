---
title: "Notlar"
source: content/A8-representations-of-finite-groups/01-representations-modules/notes.md
source_hash: "39addfc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Temsiller bir determinanttan doğdu. Dedekind, düzenli temsilin matrisini her eleman için bir $x_g$ değişkeniyle aldı ve determinantının nasıl çarpanlara ayrıldığını inceledi. Bunu 1896 tarihli mektuplarında Frobenius'a anlattı [@hawkins1971]. Bu determinantın yönlendirmesiyle Frobenius aynı yıl sonlu bir grubun karakterlerini, sınıflarının çarpımlarının sabitlerinden tanımladı ve ortogonalliklerini ispatladı [@frobenius1896b]. 1896 tarihli ikinci bir makale karakterleri determinantın çarpanlarına bağladı. Frobenius karakterleri matris temsillerinin izleri olarak ancak ertesi yıl betimledi. Burnside'ın 1897 tarihli kitabı [@burnside1897] sonlu gruplar teorisini karakterlerden önceki hâliyle verdi. 1911 tarihli ikinci baskısı [@burnside1911] temsilleri ve karakterleri ekledi ve onları grupların kendileri hakkında sonuçlar ispatlamak için kullandı. Schur 1905'te teoriyi, @exr:rgal-schur1905 alıştırmasındaki gibi, kendi lemmasından yeniden kurdu [@schur1905]. Noether 1929'da temsilleri grup cebiri üzerinde modüllere dönüştürdü [@noether1929]; bu, @thm:rgal-modules teoremidir.

## Buradan nereye

Bölüm 2 Maschke teoremini ispatlar: $\mathbb{C}$ üzerinde ve karakteristiği $|G|$'yi bölmeyen her cisim üzerinde her alt temsilin değişmez bir tümleyeni vardır, dolayısıyla her temsil indirgenemez temsillerin toplamıdır. @sec:rgal-small kısmındaki kayma, karakteristik üzerindeki koşulun neden gerekli olduğunu gösterir. Bölüm 3, @sec:rgal-opening kısmındaki izleri karakterlere dönüştürür ve bunların $\mathbb{C}$ üzerinde denkliği belirlediğini ispatlar. İlk aracı, @exr:rgal-schur1905 alıştırmasındaki ortalama almadır.

Mathlib'de [@mathlib2026] bir temsil `Representation k G V`'dir; bu, bir `G →* (V →ₗ[k] V)` monoit homomorfizmasıdır. Örgüleyen dönüşümler `Representation.IntertwiningMap`'tir. @thm:rgal-modules teoreminin sözlüğü `Representation.ofModule` ile birlikte `Representation.asModule`'dür; indirgenemezlik ise `Representation.irreducible_iff_isSimpleModule_asModule` ile birlikte `Representation.IsIrreducible`'dır. @thm:rgal-abelian-degree-one, `Representation.IsIrreducible.finrank_eq_one_of_isMulCommutative`'dir. Permütasyon temsili `Representation.ofMulAction`, dual `Representation.dual`, tensör çarpımı `Representation.tprod`, değişmezler ise `Representation.invariants`'tır. @thm:rgal-hom-invariants için Mathlib'de `Representation.linHom` ve `Representation.invariantsEquivIntertwiningMap` vardır. @prop:rgal-linear-abelianization bu biçimiyle henüz Mathlib'de yoktur.

## Başka kitaplar

[@serre1977, Bölüm 1] temsilleri, alt temsilleri, indirgenemez temsilleri ve tensör çarpımlarını birkaç sayfada ele alır; aynı kitabın Kısım 6.1'i temsilleri modüller olarak işler. [@fultonharris1991, Ders 1] aynı tanımlarla başlar ve @sec:rgal-small kısmındaki gibi değişmeli grupların ve $S_3$'ün temsillerini bulur. [@jamesliebeck2001, Bölüm 3-9] grup temsillerinden $FG$-modüllerine, grup cebirlerine, homomorfizmalara, Maschke teoremine ve Schur lemmasına yavaş yavaş ve birçok çözülmüş örnekle ilerler.
