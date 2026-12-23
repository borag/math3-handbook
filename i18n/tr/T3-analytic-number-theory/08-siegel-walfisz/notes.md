---
title: "Notlar"
source: content/T3-analytic-number-theory/08-siegel-walfisz/notes.md
source_hash: "b8bb2976"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss sınıf sayılarının sınırsız büyüdüğü sanısını ortaya attı [@gauss1801]. E. Landau 1918'de iki karakterin gerçek sıfırlarını karşılaştırdı ve dört fonksiyonlu ispatın kökü budur. E. Hecke sanıyı genelleştirilmiş Riemann hipotezinden çıkarmıştı [@landau1918b]. H. Heilbronn 1934'te, hipotez yanlışsa da sanının çıktığını gösterdi, dolayısıyla sanı doğrudur [@heilbronn1934]. C. L. Siegel 1935'te tam gücü buldu [@siegel1935]. Aynı yıl A. Page olası tek bir istisnayla bir formül verdi [@page1935].

T. Estermann 1931'de büyük her sayının bir asal artı bir karesiz sayı olduğunu ispatladı [@estermann1931]. A. Walfisz bu sayımdaki hatayı keskinleştirmek için Siegel teoremini kullandı [@walfisz1936]. Estermann [@estermann1948] ve D. Goldfeld [@goldfeld1974], Siegel teoreminin kısa ispatlarını verdi. T. Tatuzawa tek bir istisnayla geçerli olan sınırı buldu [@tatuzawa1951].

## Buradan nereye

Bölüm 9, @thm:ansg-siegel-walfisz teoremini, paydası küçük bir kesrin yakınında asallar üzerinden toplamlar için kullanır. Bölüm 11 onu küçük modüller için kullanır, gerisini ise hemen hemen $\sqrt x$'e kadar büyük elek yapar. Orada sabitler, buradakiyle aynı nedenle etkin değildir. İstisnai sıfırların var olmadığının bir ispatı bütün bu teoremleri bir anda onarırdı.

## Başka kitaplar

[@davenport2000, Bölüm 20-22] bu bölüme örnek alınmıştır. [@montgomeryvaughan2007, Kısım 11.3] Siegel teoremini ve sonuçlarını benzer bir yolla ispatlar. [@iwanieckowalski2004, Bölüm 5 ve 22] istisnai sıfırlar ve sınıf sayıları üzerine daha çok şey içerir.

Mathlib [@mathlib2026], $\chi \neq \chi_0$ için $L(1, \chi) \neq 0$ olduğunu `DirichletCharacter.LFunction_apply_one_ne_zero` olarak bilir. Orada ne Siegel teoremini ne de Siegel ve Walfisz teoremini bulduk. Bu bölüm için bir Lean modülü `Math3/T3/Ch08SiegelWalfisz.lean` olurdu.
