---
title: "Notlar"
source: content/A9-lie-algebras/07-root-systems/notes.md
source_hash: "9f0aa007"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Killing, basit Lie cebirlerini 1888'de başlayan bir makale dizisinde sınıflandırdı [@killing1888]. $\langle\beta, \alpha\rangle$ diye yazdığımız tam sayılar ikinci makalededir [@killing1888b], klasik serilerin dışındaki ilk cebir olan $G_2$ de öyle. @exr:rsys-killing-g2 rank $2$ durumunu bu tam sayılarla ele alır. Hawkins bu tarihi [@hawkins2000] içinde anlatır.

Yansımalar daha sonra başlı başına bir konu oldu. Coxeter, yansımaların bütün boyutlarda ürettiği ayrık grupları inceledi [@coxeter1934] ve @exr:rsys-coxeter düzlem durumudur. Bir kök sisteminin @def:rsys-root-system tanımındaki biçimiyle aksiyomları Bourbaki'nindir [@bourbaki1968]. Bourbaki başta (R2)'yi varsaymaz ve (R2)'yi sağlayan kök sistemlerine indirgenmiş der. Basit köklerin, $G_2$'de $\alpha_1$ kısa olmak üzere, numaralanması da bu kitaptandır. Tiplerin harfleri daha eskidir. Killing'e kadar uzanırlar ve Cartan onun gösterimini biraz değiştirdi [@coleman1989]. Örneğin $G_2$, Killing'in gösteriminde IIC idi.

## Buradan nereye

Bölüm 8, $s_\alpha$ yansımalarının ürettiği grubu inceler. Bu grup odalar üzerinde etki eder ve bu, onların sayısını açıklar. Bölüm 9, bir tabanın $\langle\alpha_i, \alpha_j\rangle$ tam sayılarını bir matriste toplar, indirgenemez kök sistemlerini sınıflandırır ve Lie cebirlerine geri döner. Bölüm 11 ve 12'de temel oda ve kök kafesi, bütün modüllerin ağırlıklarını betimler.

Mathlib'de [@mathlib2026] bir `RootPairing`'in, herhangi bir değişmeli halka üzerinde iki modülde kökleri ve eş kökleri vardır. `RootPairing.IsRootSystem`, `RootPairing.IsCrystallographic` ve `RootPairing.IsReduced` koşulları, kökler ve eş kökler için (R1)'in germe kısmına, (R4)'e ve (R2)'ye karşılık gelir. Bir Lie cebirinin kökleri `LieAlgebra.IsKilling.rootSystem`, @thm:rsys-simple-irreducible ise `LieAlgebra.IsKilling.isSimple_iff_isIrreducible`'dır. Tabanlar `RootPairing.Base`'dir ve `RootPairing.nonempty_base` bunların var olduğunu söyler. Tabanların odalarla eşlemesi ve @thm:rsys-rank-two teoremindeki biçimiyle rank $2$ listesi henüz Mathlib'de yoktur.

## Başka kitaplar

[@humphreys1972, Bölüm III] aynı aksiyomları kullanır ve bizim Bölüm 7, 8 ve 9'umuzun konularını tek bir bölümde ele alır. [@erdmannwildon2006, Bölüm 11] aynı konuyu düzlem resimleriyle yavaş yavaş işler. [@serre1966] kısadır ve bir iç çarpım olmadan yansımalardan başlar.
