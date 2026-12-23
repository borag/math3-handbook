---
title: Notlar ve tarihçe
source: content/N16-ergodic-theory/11-multiple-recurrence/notes.md
source_hash: "c49818d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Erdős ve Turán 1936'da $r_3(N)$'nin büyüklüğünü sordu [@erdosturan1936]. Behrend'in alt sınırı 1946'dandır [@behrend1946]. Roth 1953'te $r_3(N)/N$'nin $0$'a yakınsadığını ispatladı [@roth1953]; Szemerédi'nin bütün uzunluklar için olan makalesi 1975'tendir [@szemeredi1975]. Furstenberg'in ispatı 1977'dendir [@furstenberg1977]. Katznelson ve Ornstein ile birlikte yazılan ikinci bir makale ergodik ispatı sunar [@furstenbergkatznelsonornstein1982]. Varnavides 1959'da, yoğun bir kümenin yalnızca bir tane değil, çok sayıda üç terimli aritmetik dizi içerdiğini gösterdi [@varnavides1959] (@exr:fmr-many).

## Buradan nereye

D8 bu tür soruları sonlu toplamlarla ve Fourier dönüşümleriyle inceler. Oradaki Roth teoremi ispatı $r_3(N)$ için bir sınır verir; bizim ispatımız vermez. N43, birbiriyle değişmeli dönüşümleri ve nilpotent grupları inceler.

## Başka kitaplar

Einsiedler ve Ward aynı ispatı daha çok örnekle verir [@einsiedler2011, Bölüm 7]. Furstenberg'in kitabı birbiriyle değişmeli dönüşümleri işler [@furstenberg1981, Bölüm 6 ve 7]. Tao'nun dersleri ergodik ispatı başka ispatlarla karşılaştırır [@tao2009, Bölüm 2].

Mathlib'de Roth teoremi `roth_3ap_theorem_nat` olarak, Behrend'in sınırı da, @prop:fmr-behrend içindekiyle aynı $4$ sabitiyle, `Behrend.roth_lower_bound` olarak vardır [@mathlib2026]. Orada ne Szemerédi teoremini ne de eşleme ilkesini bulduk.
