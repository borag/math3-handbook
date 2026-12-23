---
title: "Notlar"
source: content/G13-schemes/11-flat-morphisms/notes.md
source_hash: "bcf83ee5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Düz modüller, Serre'in cebirsel ve analitik geometri üzerine 1956 makalesinde ortaya çıkar [@serre1956]. Makalenin eki onları tensör çarpımlarıyla ve tam dizilerle tanımlar. Ayrıca $B$ ve $B/A$'nın $A$ üzerinde düz olduğu $(A, B)$ “düz çiftlerini” inceler. Ana örnek şudur: bir karmaşık varyetenin yerel halkası ile holomorf fonksiyonların filizlerinin halkası böyle bir çift oluşturur.

Éléments düz morfizmaların geometrisini kurar [@grothendieck1965]. Orada Teorem 2.4.6, @thm:flm-open teoremidir, Sonuç 6.1.2 boyutlar için formüldür ve Teorem 6.9.1 jenerik düzlüktür. Önerme 2.8.1, boyutu $1$ olan düzenli bir taban üzerindeki kuazi koherent modüller için, düz kapanışlar üzerine teoremdir.

@sec:flm-descent kısmının kompleksi adını, Amitsur'un basit cebirler ve cisimlerin kohomoloji grupları üzerine 1959 tarihli bir makalesinden alır [@amitsur1959]. SGA 1 seminerinin Exposé VIII'inin başlığı “Descente fidèlement plate”tır [@grothendieck1971]. Onun Teorem 1.1'i, kuazi koherent demetler ve bütün sadık düz kuazi kompakt morfizmalar için @thm:flm-descent teoremidir. Seminer, Galois genişlemeleri için inişe “Weil'in Galois inişi” der (Sonuç 7.6'dan önce).

## Buradan nereye

Modüller için bu bölüm A6'nın Bölüm 5'ini ve A7'nin Bölüm 9 ve 12'sini sürdürür.

$\mathbb{P}^n$'nin, $T$ üzerinde düz olan bir kapalı alt şemalar ailesi, Hilbert şemasının bir $T$-noktasıdır. @thm:flm-hilbert gereğince bu şema, her Hilbert polinomu için tek bir parçası olan bir ayrık birleşimdir (Bölüm 12). Düz bir projektif ailede liflerin Euler karakteristiği sabittir ve bu, kohomolojiyle, @thm:flm-hilbert teoreminin ikinci bir ispatıdır. İniş, afin olduklarında ya da uyumlu bir bol doğru demetleri olduğunda, şemalar için de işler. Bir projektif uzayın formları Severi-Brauer varyeteleridir ve Galois grubunun bir kohomoloji grubu onları sınıflandırır. $Q$ koniği ilk örnektir.

Mathlib'de [@mathlib2026] düz morfizmalar `AlgebraicGeometry.Flat`'tir; yerel halkalar için `AlgebraicGeometry.Flat.iff_flat_stalkMap` vardır ve `Module.FaithfullyFlat` modüller için olan kavramdır. `PrimeSpectrum.isOpenMap_comap_of_hasGoingDown_of_finitePresentation` teoremi @thm:flm-open teoremini verir ve `AlgebraicGeometry.Smooth.of_smooth_fiberToSpecResidueField`, @thm:flm-smooth teoreminin bir yarısıdır. Öteki yarısı bir örnektir (instance). Genel bir iniş verisi kavramı vardır: `CategoryTheory.Pseudofunctor.DescentData`. Jenerik serbestliği, düz limitleri, Amitsur kompleksinin ilk iki dönüşümünden ötesini ve vektör uzayları için Galois inişini orada bulamadık.

## Başka kitaplar

Hartshorne düz morfizmaları Bölüm III, Kısım 9'da, düz limitlerle ve Hilbert polinomları üzerine teoremle ele alır [@hartshorne1977]. Eisenbud ve Harris'in Bölüm II'sinde düz limitlerin birçok resmi ve örneği vardır [@eisenbudharris2000]. Cebir için Eisenbud'un Bölüm 6 ve 14'ünü okuyun [@eisenbud1995]. Görtz ve Wedhorn düz morfizmaları ve inişi Bölüm 14'te ele alır [@gortzwedhorn2010]. Vakil'de düzlük üzerine, iyi alıştırmaları olan bir bölüm vardır [@vakil2025].
