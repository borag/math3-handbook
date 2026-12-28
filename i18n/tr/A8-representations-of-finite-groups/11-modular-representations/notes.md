---
title: "Notlar"
source: content/A8-representations-of-finite-groups/11-modular-representations/notes.md
source_hash: "ddf4c250"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Richard Brauer modüler temsil teorisini 1930'lardan başlayarak kurdu [@curtis1999]. Cecil Nesbitt ile birlikte, bu bölümün karakterlerini inceleyen “On the modular characters of groups” makalesini [@brauernesbitt1941] yazdı. Curtis, Frobenius, Burnside, Schur ve Brauer'in hikâyesini, Brauer'in modüler teorisiyle birlikte anlatır [@curtis1999].

## Buradan nereye

A26 Lie Tipi Sonlu Grupların Temsilleri blokları, eksiklik gruplarını ve Brauer'in ana teoremlerini ele alır.

Mathlib'de [@mathlib2026] Maschke teoremi `MonoidAlgebra.Submodule.exists_isCompl`'dir; varsayımı `NeZero (Nat.card G : k)`'dir ve burada geçersiz olan tam olarak budur. $(x + y)^p = x^p + y^p$ özdeşliği `add_pow_char`, $\mathbb{Z}/p$'de $p = 0$ olması ise `ZMod.natCast_self`'tir. @prop:modr-cyclic-p, @thm:modr-number-simples, @thm:modr-cdc ve @thm:modr-defect-zero henüz Mathlib'de yoktur.

## Başka kitaplar

[@serre1977, Kesim III] @thm:modr-brauer-nesbitt ve @thm:modr-cdc teoremlerini ve kafeslerin varlığını, tam ayrık değerleme halkalarıyla ispatlar. [@webb2016] projektif modülleri, Brauer karakterlerini, $D$ ve $C$ matrislerini ve blokları birçok küçük örnekle ele alır. [@alperin1986] radikalden başlar ve köşelere, kaynaklara, Green karşılıklılığına ve eksiklik gruplarına ulaşır.
