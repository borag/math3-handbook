---
title: "Notlar"
source: content/A9-lie-algebras/05-semisimple-weyl/notes.md
source_hash: "319d5811"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Weyl, tam indirgenebilirliği 1925'te, kompakt bir grup üzerinden integral alarak ve üniter hileyle, bütün yarı basit gruplar için ispatladı [@weyl1925]. Teorem cebirin bir ifadesidir ve ilk ispatı analiz kullandı. Bir fizik öğrencisi olan Casimir, operatörünü 1931'de bir grup üzerinde bir diferansiyel operatör olarak tanıttı [@casimir1931]. 1935'te Casimir ve van der Waerden onu ilk cebirsel ispat için kullandı [@casimirwaerden1935]. Kısım 5.5'in ispatı, daha sonraki kitapların, önce koboyutu $1$ olan bir alt modülü ele alan daha kısa bir ispatıdır. Kısım 5.6'daki birinci lemma ve Kısım 5.7'deki ikinci lemma J. H. C. Whitehead'in adını taşır.

## Buradan nereye

Bölüm 6 bu bölümün üç sonucunu gerektirir. Soyut Jordan ayrışımı, yarı basit elemanlardan oluşan alt cebirler verir. @thm:ssla-preserve-jordan gereğince bunlar her modül üzerinde köşegenleştirilebilir operatörlerle etki eder. @cor:ssla-integer-eigenvalues gereğince $L$'deki üçlüler tam sayılar verir ve bunlar Cartan matrisinin elemanları olur. Bölüm 11 ve 12, bütün modüllerin incelenmesini indirgenemez olanlara indirgemek için Weyl teoremini, karakter formülü için de Casimir elemanını kullanır.

Mathlib'de [@mathlib2026] Jordan-Chevalley ayrışımı `Module.End.exists_isNilpotent_isSemisimple` teoremidir. Killing formu dejenere olmayan, mükemmel bir cisim üzerindeki bir Lie cebiri için `LieAlgebra.IsKilling.isSemisimple_ad_of_mem_isCartanSubalgebra`, bir Cartan alt cebirinin elemanlarının yarı basit elemanlar olduğunu söyler. Casimir elemanı, @thm:ssla-weyl ve @prop:ssla-whitehead henüz Mathlib'de yoktur.

## Başka kitaplar

[@humphreys1972, Bölüm II], Weyl teoremini Kısım 6'sında aynı yoldan ispatlar ve @prop:ssla-parts-in-l önermesini orada verir. [@erdmannwildon2006, Bölüm 9] soyut Jordan ayrışımını tanıtır ve Weyl teoremini bir ekte ispatlar. [@jacobson1962, Bölüm III] Whitehead lemmalarını ve Levi teoremini karakteristiği $0$ olan herhangi bir cisim üzerinde ispatlar.
