---
title: Özet
source: content/F4-formal-mathematics/08-sets-functions-quotients/summary.md
source_hash: "530c60fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- `s : Set α` biçimindeki bir küme, `α` tipi üzerinde bir yüklemdir (@def:sfq-set-as-predicate) ve `x ∈ s`, bu yüklemin `x` noktasındaki değeridir. Küme özdeşliklerini önce `ext` ile, sonra `rintro` ve adsız kurucularla ya da `simp` ve `tauto` ile ispatlayın.
- `f '' s` görüntüsü ve `f ⁻¹' t` ters görüntüsü, `∃` ile ve `f x` elemanının üyeliğiyle tanımlanan kümelerdir. `⟨x, hx, rfl⟩` örüntüsü, bir görüntüdeki üyelikleri hem ayırır hem kurar (@thm:sfq-image-preimage).
- `Function.Injective`, `Function.Surjective` ve `Function.Bijective` birer önermedir. Bir `Equiv` (@def:sfq-equiv) veridir: bir dönüşüm, onun tersi ve iki ispat. Bire bir örten bir dönüşüm yalnızca `Classical.choice` ile bir `Equiv` verir (@thm:sfq-bijective-equiv) ve sonuç `noncomputable` olur.
- Bir `Finset` (@def:sfq-finset), tekrarsız bir çoklu kümedir ve çoklu küme, listelerden kurulan bir bölüm tipidir. Finsetlerle hesap yapılır; toplamlar, büyüklükler ve güvercin yuvası ilkesi (@prop:sfq-pigeonhole) onlar üzerinde işler. `Fintype`, bütün terimlerinden oluşan bir finseti olan bir tiptir ve `Set.Finite` bir önermedir.
- Bir küme, `↥s` zorlamasıyla bir tipe dönüşür. Bu tipin terimleri, bir değerle üyeliğinin bir ispatından oluşan ikililerdir. Bir küme üzerindeki özellikleri `Set.InjOn` ve `Set.MapsTo` ile ifade edin ve bir tipin gerektiği yerde alt tipi kullanın.
- Bir setoid (@def:sfq-setoid), `Quotient.mk` ve `Quotient.sound` ile bir bölüm tipi (@def:sfq-quotient-type) verir. Bir bölüm tipi üzerindeki fonksiyon bir yükseltmedir (@def:sfq-quotient-lift) ve Lean, onun iyi tanımlı olduğunun ispatını ister. Sınıflar üzerinde bu değerleri alan tek dönüşüm yükseltmedir (@thm:sfq-lift).
- Fonksiyon genişlemesi (@def:sfq-funext), Lean'de `Quot.sound` ile ispatlanan bir teoremdir (@prop:sfq-funext-from-quot). Önerme genişlemesi (@def:sfq-propext), `propext` aksiyomudur. `Set.ext` ikisini de kullanır.
