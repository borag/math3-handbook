---
title: "Notlar"
source: content/A8-representations-of-finite-groups/09-young-tableaux/notes.md
source_hash: "3f3c41eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Young, 1900'den başlayarak yerine koymaların analizi (substitutional analysis) hakkındaki makalelerinde $1, \dots, n$ sayılarını diyagramlara yazdı [@young1901]. Frobenius karakterleri aynı yıl hesaplamıştı [@frobenius1900]. Specht, $S^\lambda$ modüllerini 1935'te polinom uzayları olarak kurdu [@specht1935]. Politabloitler, bunların James'e ait biçimidir [@james1978]. Garnir, adını taşıyan bağıntıları 1950'de buldu [@garnir1950]. James alt modül teoremini ispatladı ve herhangi bir cisim üzerindeki teoriyi ders notlarında yazdı [@james1978]. Frame, Robinson ve Thrall kanca uzunluğu formülünü 1954'te buldu [@frame1954]; Greene, Nijenhuis ve Wilf ise kanca yürüyüşüyle ispatı 1979'da verdi [@greenenijenhuiswilf1979]. Murnaghan [@murnaghan1937] ve Nakayama [@nakayama1940] @sec:ytab-mn kısmındaki kuralı buldu. Vershik ve Kerov [@vershik1977] ile Logan ve Shepp [@logan1977], bağlantı kısmındaki limit şeklini buldu. Okounkov ve Vershik, teoriyi @exr:ytab-jucys-murphy alıştırmasındaki Jucys-Murphy elemanlarından yeniden kurdu [@okounkovvershik1996].

## Buradan nereye

Bölüm 10, her $\chi^\lambda$'nın Frobenius-Schur göstergesinin $1$ olduğunu göstermek için @cor:ytab-rational sonucundaki rasyonel matrisleri kullanır ve böylece karesi $1$ olan permütasyonları $\sum_\lambda f^\lambda$ olarak sayar. Bölüm 11, karakteristiği $|G|$'yi bölen bir $p$ olan bir cisim üzerindeki temsilleri inceler; bunların arasında $S_3$ ve $S_4$'ünkiler de vardır ve orada @sec:ytab-submodule kısmındaki ispatlar, @exr:ytab-submodule-field alıştırmasındaki gibi, geçersiz olur. Kostka sayıları ve $\chi^\lambda$ karakterleri D6'da Schur fonksiyonlarının katsayıları olarak geri gelir; A15'te $\mathrm{GL}_n$'nin temsilleri aynı diyagramlarla indislenir.

Mathlib'de [@mathlib2026] diyagramlar `YoungDiagram`'dır; eşlenik `YoungDiagram.transpose`, @exr:ytab-lean-transpose alıştırmasındaki lemma da `YoungDiagram.transpose_transpose`'dur. @def:ytab-kostka tanımındaki doldurmalar `SemistandardYoungTableau`'dur. Standart tablolar, Specht modülleri, kanca uzunluğu formülü ve Murnaghan-Nakayama kuralı henüz Mathlib'de yoktur.

## Başka kitaplar

[@sagan2001, Bölüm 2] Specht modüllerini politabloitlerden kurar. Alt modül teoremini, standart tabanı, dallanma kuralını ve Young kuralını ispatlar. [@sagan2001, Bölüm 3] kanca uzunluğu formülünü ve Robinson-Schensted karşılıklılığını ispatlar. [@james1978] aynı nesneleri herhangi bir cisim üzerinde ele alır. [@fultonharris1991, Ders 4] grup cebirindeki Young simetrikleştiricileriyle çalışır ve kanca uzunluğu formülünü Frobenius'un formülünden türetir.
