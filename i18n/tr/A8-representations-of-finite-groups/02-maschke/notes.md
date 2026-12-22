---
title: "Notlar"
source: content/A8-representations-of-finite-groups/02-maschke/notes.md
source_hash: "a99398e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Maschke, tam indirgenebilirliğin özel bir durumunu, doğrusal yerine koymaların sonlu gruplarının katsayıları hakkındaki 1898 tarihli bir makalede [@maschke1898], karmaşık sayılar üzerindeki genel durumu ise 1899'da ispatladı [@maschke1899]. Makalesinin başlığı, matrislerinin ortak bir sıfır katsayılar bloğu olan sonlu bir grubun intransitif olduğunu, yani @exr:msk-maschke1899 alıştırmasındaki gibi ayrıştığını söyler. 1898'de Moore ve ondan bağımsız olarak Loewy, doğrusal yerine koymaların sonlu bir grubunun pozitif tanımlı bir Hermitsel formu koruduğunu gösterdi [@moore1898]; bu, @thm:msk-invariant-inner-product teoremidir. Bir yıl önce Hurwitz, $SO(n)$ ve $U(n)$ grupları üzerinde integral alarak değişmezler üretmişti [@hurwitz1897]. Schur, 1924'te dönme gruplarının tam indirgenebilirliğini ispatlamak için Hurwitz'in integralini kullandı. 1925'te Weyl bunu kompakt yarı basit Lie gruplarına, üniter hilesiyle de karmaşık yarı basit gruplara genişletti [@weyl1925]. Schur 1905'te karakterler teorisini, ana aracı grup üzerinden toplamlar olmak üzere, kendi lemmasından yeniden kurdu [@schur1905].

## Buradan nereye

Bölüm 3, @sec:msk-averaging kısmındaki ortalama almayı $\operatorname{Hom}(V, W)$'ye uygular ve karakterlerin ortogonalliğini ispatlar. Kısım 3.5'i, @def:msk-fourier tanımındaki Fourier dönüşümünün tersini bulur; Kısım 3.6'sı, izotipik bileşenler üzerine izdüşümleri karakterlerle verir. Bölüm 10 gerçek temsilleri sınıflandırır, Bölüm 11 ise karakteristiğin $|G|$'yi böldüğü durumu inceler. A6, Bölüm 10 ve 11'deki yarı basit halkalar, @cor:msk-semisimple sonucunun çerçevesidir. A2, Bölüm 8 ve 9'daki iç çarpımlar, üniter operatörler ve spektral teorem, @sec:msk-unitary kısmının araçlarıdır.

Mathlib'de [@mathlib2026] @thm:msk-maschke, `MonoidAlgebra.Submodule.exists_isCompl`'dir ve `MonoidAlgebra k G` üzerindeki her modül için `IsSemisimpleModule` örneğini (instance) verir. @cor:msk-semisimple, `IsSemisimpleRing` örneğidir. Ortalama alma elemanı `GroupAlgebra.average`, ortalama alma operatörü `Representation.averageMap`'tir ve `Representation.isProj_averageMap` onun değişmezler üzerine bir izdüşüm olduğunu söyler. @prop:msk-invariants-dim, `FDRep.average_char_eq_finrank_invariants`'tır. @thm:msk-invariant-inner-product, @thm:msk-regular ve @prop:msk-converse bu biçimleriyle henüz Mathlib'de yoktur.

## Başka kitaplar

[@serre1977, Bölüm 1] Maschke teoremini iki ortalamayla da, bir izdüşümün ve bir iç çarpımın ortalamasıyla, ispatlar; [@serre1977, Bölüm 2] düzenli temsili bulur. [@fultonharris1991, Ders 1] tam indirgenebilirliği birkaç satırda ispatlar ve hemen karakterlere geçer. [@jamesliebeck2001, Bölüm 8] Maschke teoremini birçok örnekle ispatlar ve karakteristik $|G|$'yi böldüğünde nerede geçerli olmadığını gösterir.
