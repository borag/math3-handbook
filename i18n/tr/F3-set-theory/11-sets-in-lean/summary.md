---
title: Özet
source: content/F3-set-theory/11-sets-in-lean/summary.md
source_hash: "28ec6db9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Lean kümeler üzerine değil, tipler üzerine kurulmuştur. Bir tip, bir nesne türüdür; `Set α` ise `α` üzerindeki yüklemlerin tipidir. Kümeler üzerindeki işlemler, önermeler üzerindeki işlemlerdir.
- Her tip bir `Type u` evreninde yaşar ve `Type u : Type (u + 1)` olur (@def:stl-universe-level). Evrenler, ZFC'deki öz sınıfların işlevini görür.
- `Cardinal.{u}`, `Type u` tipinin denklik ile bölümüdür (@prop:stl-cardinal-quotient). `Ordinal.{u}` ise iyi sıralamaların izomorfizma ile bölümüdür (@prop:stl-ordinal-quotient). İkisi de `Type (u + 1)` içinde yaşar.
- Burali-Forti paradoksu `not_small_ordinal` olur: `Ordinal.{u}`, `Type u` içindeki hiçbir tipe denk değildir (@prop:stl-not-small).
- Seçim, Lean'in bir aksiyomudur. `propext` ve `Quot.sound` ile birlikte, `#print axioms` komutunun Mathlib'in çoğu için gösterdiği üç aksiyomdan biridir ve üçüncü hâlin olmazlığı ilkesini verir.
- Ön küme, çocukları bir tip ile indislenen bir ağaçtır (@def:stl-pre-set). Onun genişleme anlamında eşitlik ile bölümü olan `ZFSet`, ZFC'nin bir modelidir ve Mathlib her aksiyomu ispatlar (@thm:stl-zfset-axioms).
- Mathlib, $\kappa \cdot \kappa = \kappa$ eşitliğini, König teoremini ve $2^{\aleph_0} \ne \aleph_\omega$ eşitsizliğini ispatlar (@thm:stl-milestone). Sonuncusunun ispatı dört satır sürer.
