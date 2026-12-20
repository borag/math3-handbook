---
title: Notlar
source: content/F4-formal-mathematics/07-automation/notes.md
source_hash: "b7c81a12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Fourier, doğrusal eşitsizliklerden değişkenlerin yok edilmesini 1826 tarihli kısa bir notta anlattı [@fourier1826]. Farkas, mekaniğin eşitsizlikleri üzerine yazdığı daha önceki makalelerden sonra, lemmasını 1902'de yayımladı [@farkas1902]. Motzkin, 1936'da Basel'de yazdığı doktora tezinde Fourier'nin yöntemini yeniden ele aldı [@motzkin1936] ve o zamandan beri yöntem iki adı birlikte taşır. Doğrusal programlama, İkinci Dünya Savaşı'ndan sonra Farkas lemmasını merkezî bir konuma getirdi. `linarith` taktiğinin sertifikalarını bulmak için varsayılan olarak kullandığı simpleks yöntemi de o döneme aittir.

Presburger, 1929'da doğal sayıların toplamalı ama çarpmasız aritmetiğinin karar verilebilir olduğunu ispatladı [@presburger1929]. Yöntemi olan niceleyici yok etme, F8'in konusudur. Pugh, 1991'de Fourier ve Motzkin'in yok etme yöntemini, derleyicilerin bağımlılık çözümlemesi için karanlık ve gri gölgelerle tam sayılara uyarladı [@pugh1991]. Nelson ve Oppen, 1980'de kongrüans kapanışını, fonksiyon sembolleri içeren eşitlik için hızlı bir karar yöntemi olarak sundu [@nelson1980]. Bu yöntem, teorilere göre sağlanabilirlik (satisfiability modulo theories) çözücülerinin temelidir ve `grind` tasarımını onlardan alır.

Aesop, Limperg ve From'un çalışmasıdır. Onlar bunu beyaz kutu en iyi öncelikli arama olarak adlandırır [@limperg2023aesop]: beyaz kutudur, çünkü kullanıcılar kurallarını ekleyebilir ve değiştirebilir. `ring`, `linarith`, `norm_num` ve `positivity` taktikleri Lean 3 için Mathlib'de vardı [@mathlib2020] ve Mathlib'in geri kalanıyla birlikte Lean 4'e taşındı. `omega` ve `grind`, Lean 4'ün kendisinin parçasıdır [@demoura2021].

## Buradan nereye

A1, doğrusal denklem sistemlerini yok etme yöntemiyle çözer. Kısım 7.4 aynısını eşitsizlikler için yapar. Farkas lemması, doğrusal programların dualitesini verdiği optimizasyon konulu C4'te yeniden karşımıza çıkar. F8, Presburger aritmetiğinin niceleyici yok etme ile karar verilebilir olduğunu ispatlar. F5 ise çarpmalı aritmetiğin karar verilebilir olmadığını ispatlar. Kısım 3.7, bu taktiklerin ürettiği her ispatı denetleyen çekirdeği göstermişti. Bölüm 9 taktikleri daha büyük bir ispatta, Bölüm 10 ise çok yazarlı projelerde kullanır.

## Başka kitaplar

*Mathematics in Lean* [@avigad2020mil], ilk bölümlerinde `ring`, `linarith`, `norm_num`, `positivity` ve `gcongr` taktiklerini çok sayıda alıştırmayla tanıtır. Her taktiğin belgesi, editörün fare üzerine gelindiğinde gösterdiği docstring içindedir. Bu belge, bu bölümün kapsamadığı seçenekler için başvuru kaynağıdır.
