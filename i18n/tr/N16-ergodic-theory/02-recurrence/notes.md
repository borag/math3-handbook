---
title: "Notlar"
source: content/N16-ergodic-theory/02-recurrence/notes.md
source_hash: "dce06bb5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré teoremi 1890'da üç cisim problemi üzerine makalesinde ispatladı [@poincare1890]. Zermelo onu 1896'da mekanik ısı teorisine karşı kullandı ve Boltzmann aynı yıl cevap verdi [@zermelo1896; @boltzmann1896]. Kac ortalama dönüş zamanını 1947'de, rastgele değişkenlerin durağan dizileri için buldu [@kac1947]. İndüklenmiş dönüşüm Kakutani'nin 1943 tarihli makalesindendir [@kakutani1943]. Halmos ve Rokhlin 1944 ve 1948'de “genel” ölçü koruyan dönüşümü inceledi [@halmos1944; @rokhlin1948] ve kuleler üzerine lemma Rokhlin'in adını taşır. Hopf ayrışımı, ergodik teori üzerine 1937 tarihli erken bir kitabın yazarının adını taşır [@hopf1937].

Van der Waerden teoremini 1927'de sonlu boyamalar üzerinde çifte bir tümevarımla ispatladı [@waerden1927]. Tekrarlamayla yapılan ispat Furstenberg ve Weiss'ındır; 1978 tarihli makaleleri birbiriyle değişmeli olan birkaç dönüşümü de ele alır [@furstenbergweiss1978].

## Buradan nereye

Bir küme üzerindeki sütunlar Bölüm 6'da sürekli kesirler için geri gelir. Bölüm 8 kuleleri entropi için, Bölüm 9 izomorfizmalar için kullanır. Bölüm 11 bir ölçüyle çoklu tekrarlamayı ve onunla birlikte Szemerédi teoremini ispatlar.

## Başka kitaplar

[@petersen1983, Kısım 2.3] bir ölçüyle tekrarlamayı, aynı kitabın Kısım 4.3'ü ise van der Waerden teoremini ele alır. [@einsiedler2011, Bölüm 2] tekrarlamayı ve ergodikliği tek bir bölümde içerir. [@furstenberg1981, Bölüm 1 ve 2], kompakt uzaylarda tekrarlamanın ve bunun boyamalar için kullanılışının kaynağıdır. Sayarak yapılan ispatlar için bkz. [@graham1990].

Mathlib'de Poincaré teoremi, korunumlu dönüşümler için `MeasureTheory.Conservative.ae_mem_imp_frequently_image_mem` olarak, sonlu ölçüler için olan `MeasureTheory.MeasurePreserving.conservative` ile birlikte bulunur. @prop:prc-soon, `MeasureTheory.MeasurePreserving.exists_mem_iterate_mem_of_measure_univ_lt_mul_measure` teoremine yakındır ve @thm:prc-vdw, `Combinatorics.exists_mono_homothetic_copy` teoreminden çıkar [@mathlib2026].
