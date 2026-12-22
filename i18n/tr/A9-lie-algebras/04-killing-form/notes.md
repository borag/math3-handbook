---
title: "Notlar"
source: content/A9-lie-algebras/04-killing-form/notes.md
source_hash: "132da481"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Killing, $\operatorname{ad} x$'in karakteristik denklemini ve katsayılarının verdiği değişmezleri inceledi [@killing1888]. $L = [L, L]$ olduğunda ikinci katsayı $-\tfrac12\kappa(x, x)$'tir (@exr:kill-char-poly). Cartan'ın 1894 tarihli tezi, Killing'in basit cebirleri sınıflandırmasının tam ispatlarını verdi. Bu bölümün iki ölçütü için bu kuadratik formu kullandı [@cartan1894]. Cartan daha sonra gerçek formları da sınıflandırdı [@hawkins2000].

## Buradan nereye

Bölüm 5, Casimir elemanını kurmak ve Weyl teoremini ispatlamak için başka modüllerin iz formlarını kullanır. Bölüm 6, $\kappa$'yı bir Cartan alt cebirine kısıtlar ve köklerin Öklid uzayını elde eder.

Mathlib'de [@mathlib2026] formlar `LieModule.traceForm` ve `killingForm`'dur. `LieModule.isNilpotent_derivedSeries_of_traceForm_eq_zero` teoremi @thm:kill-cartan-solvable teoremine yakındır. İz formunun tamamının $0$ olduğunu varsayar ve $[L, L]$'nin nilpotent dönüşümlerle etki ettiği sonucuna varır. @cor:kill-solvable-killing, `LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero` teoremidir. `LieAlgebra.IsKilling` sınıfı $\kappa$'nın dejenere olmadığını söyler ve @thm:kill-cartan-semisimple, `LieAlgebra.hasTrivialRadical_iff_isKilling` teoremidir. @thm:kill-derivations-inner, `LieDerivation.IsKilling.exists_eq_ad` teoremidir. @prop:kill-sl-n ve @prop:kill-solvable-converse henüz Mathlib'de yoktur.

## Başka kitaplar

[@humphreys1972, Bölüm II], Kısım 4.4-4.7'nin sonuçlarını kendi Kısım 4 ve 5'inde, aynı iz lemmasıyla ispatlar. [@erdmannwildon2006, Bölüm 9] Cartan ölçütlerini $\mathbb{C}$ üzerinde, @exr:kill-trace-lemma alıştırmasındaki gibi karmaşık eşlenikle verir. [@jacobson1962, Bölüm III] karakteristiği $0$ olan herhangi bir cisim üzerinde çalışır.
