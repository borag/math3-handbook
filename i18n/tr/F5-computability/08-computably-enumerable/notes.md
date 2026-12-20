---
title: Notlar
source: content/F5-computability/08-computably-enumerable/notes.md
source_hash: "b6e91b5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Post, özyinelemeli sayılabilir kümeleri 1944'te bir inceleme konusu yaptı [@post1944]. Tümleyen teoremini ispatladı, karar verilemeyen her h.s. kümenin $K$ kadar zor olup olmadığını sordu ve bu soruyu yanıtlama çabasında basit kümeler kurdu. Kleene özyineleme teoremini 1938'de, ordinaller için gösterimler üzerine bir makalede ispatladı [@kleene1938] ve kitabı bu teoremi standart bir araç hâline getirdi [@kleene1952]. Rice [@rice1956] ve Shapiro [@shapiro1956], Rice'ın 1953 tarihli teoreminden [@rice1953] sonra, 1956'da h.s. küme sınıflarını ve fonksiyon sınıflarını karakterize etti. Hofstadter 1979'da kendini yazdıran programları adlandırdı [@hofstadter1979]. Thompson derleyicisini, 1984'te yayımlanan Turing Ödülü konuşmasında anlattı [@thompson1984]. Soare 1996'da “özyinelemeli” ve “özyinelemeli sayılabilir” sözcükleri yerine “hesaplanabilir” ve “hesaplanabilir sayılabilir” sözcüklerinin kullanılmasını savundu [@soare1996].

## Buradan nereye

Bölüm 9, F2'nin eksiklik teoremlerini durma probleminden, özyinelemeli ayrılamaz kümelerle ve Tennenbaum teoremiyle ispatlar. Bölüm 10, $\mathrm{Tot}$ ve $\mathrm{Fin}$ gibi kümeleri, tanımlarındaki dönüşümlü niceleyicilerin sayısına göre sınıflandırır. Bölüm 11, h.s. kümeleri bir kâhinle yapılan indirgemelerle karşılaştırır ve Post'un sorusunu öncelik yöntemiyle yanıtlar. Bölüm 13, h.s. kümelerin tam da polinom denklemlerle tanımlanan kümeler olduğunu gösterir.

## Başka kitaplar

[@rogers1967], h.s. kümeleri, indis kümelerini ve özyineleme teoremini, bu bölüme yakın biçimde, gayriresmî algoritmalarla ele alır. [@cutland1980] aynı sonuçları yazmaç programları için ispatlar. Mathlib'de [@mathlib2026] h.s. yüklemler `REPred` olarak, tümleyen teoremi `ComputablePred.computable_iff_re_compl_re` olarak, özyineleme teoremi ise `Nat.Partrec.Code.fixed_point` olarak bulunur.
