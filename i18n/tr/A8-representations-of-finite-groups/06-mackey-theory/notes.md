---
title: "Notlar"
source: content/A8-representations-of-finite-groups/06-mackey-theory/notes.md
source_hash: "2263f771"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Frobenius iki alt grubun çift yan kümelerini 1887'de inceledi [@frobenius1887]. Clifford 1937'de, indirgenemez bir temsilin normal bir alt gruba kısıtlamasının, hepsinin katlılığı aynı olan eşleniklerin bir toplamı olduğunu ispatladı; bu, @thm:mck-clifford teoremidir [@clifford1937]. Mackey 1951'de indüklenmiş bir temsilin kısıtlamasını çift yan kümeler üzerinden ayrıştırdı ve @thm:mck-criterion testini verdi [@mackey1951]. Jordan ve Schur 1907'de sonlu cisimler üzerindeki, derecesi $2$ olan doğrusal grupların karakterlerini hesapladı [@jordan1907; @schur1907]. Steinberg 1951'de sonlu bir cisim üzerindeki genel doğrusal grubun, derecesi $q^{n(n-1)/2}$ olan temsilini, grubun alt uzay bayrakları üzerindeki etkisinden kurdu [@steinberg1951]. 1956 ve 1957 tarihli makaleleri bunu başka gruplara genişletti.

## Buradan nereye

Bölüm 7, Mackey formülünü, bütün $s \notin H$ için $H \cap sHs^{-1} = 1$ olan bir $H$ alt grubu için kullanır ve böyle gruplar üzerine Frobenius teoremini ispatlar. Bölüm 8, Mackey formülünü Young alt grupları için, Clifford teorisini de $S_n$'den $A_n$'ye kısıtlama için kullanır. Kısım 6.6'nın torlar, parabolik alt gruplar ve kuspidal karakterlerle çalışan yöntemi, Lie tipi sonlu grupların karakter teorisinin başlangıcıdır.

Mathlib'de [@mathlib2026] $HaK$ çift yan kümesi `DoubleCoset.doubleCoset a H K`, $H \backslash G / K$ kümesi ise `DoubleCoset.Quotient`'tir; `DoubleCoset.iUnion_quotToDoubleCoset` çift yan kümelerin $G$'yi örttüğünü söyler. @exr:mck-lean-double-coset, `DoubleCoset.mem_doubleCoset_self` lemmasını kullanır. Mackey formülü, Clifford teoremi ve sonlu bir cisim üzerindeki $\mathrm{GL}_2$'nin karakterleri henüz Mathlib'de yoktur.

## Başka kitaplar

[@serre1977, Kısım 7.3, 7.4, 8.1 ve 8.2] Mackey formülünü, ölçütü, Clifford'un normal alt gruplar üzerine sonuçlarını ve küçük gruplar yöntemini ispatlar. [@fultonharris1991, Kısım 5.2] sonlu bir cisim üzerindeki $\mathrm{GL}_2$'nin tablosunu dört ailenin hepsiyle ve değerleriyle kurar. [@isaacs1976, Bölüm 6] Clifford teorisini daha ileri götürür. [@curtisreiner1962] Mackey'nin kısıtlama ve tensör çarpımları üzerine teoremlerini herhangi bir cisim üzerindeki modüller için ispatlar.
