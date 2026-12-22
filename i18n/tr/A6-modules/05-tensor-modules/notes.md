---
title: Notlar
source: content/A6-modules/05-tensor-modules/notes.md
source_hash: "71cb023d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Grassmann 1844'te, her çarpanda toplamsal olan çarpımlarla, çok boyutlu niceliklerin bir hesabını kurdu [@grassmann1844]. Onun dış çarpımı, A2'deki dış çarpımdır ve çarpımları çok doğrusal cebirin erken bir biçimidir. Modüllerin tensör çarpımı çok daha sonra geldi. Whitney 1938'de iki değişmeli grubun tensör çarpımını, ikililer üzerindeki serbest Abel grubunun toplamsallık bağıntılarına göre bölüm grubu olarak tanımladı [@whitney1938]. Bu, @def:tnsm-tensor-product içindeki kurulumun $\mathbb{Z}$ üzerindeki hâlidir ve Whitney bu çarpımları @sec:tnsm-over-z ile ele alınan çerçevede inceledi. Sonraki yazarlar kurulumu herhangi bir halka üzerindeki modüller için yaptı ve evrensel özelliği başlıca araç hâline getirdi. [@lang2002] ve [@dummitfoote2004] gibi ders kitapları kurulumu bu biçimde verir.

## Buradan nereye

Bölüm 6, tensör çarpımının Hom'un sol eşleniği olduğunu ispatlar. Bu, @thm:tnsm-right-exact ve @prop:tnsm-direct-sums için ikinci bir ispat verir. Bölüm 7, $- \otimes_R N$ işleminin birebir dönüşümleri birebir bıraktığı $N$ modüllerini, yani düz modülleri inceler. Ayrıca injektif modülleri de inceler; bunlar $\mathbb{Z}$ üzerinde @sec:tnsm-over-z kısmındaki bölünebilir gruplardır. Bu bölümün son kısmı $K \otimes_k K$ cebirini A5'teki ayrılabilir ve Galois genişlemeleriyle ilişkilendirir. A7, yerelleştirme için $R \to S^{-1}R$ boyunca, bir modülle ilgili soruları doğrusal cebire indirgemek için de $R \to R/\mathfrak{m}$ boyunca baz değişimini kullanır.

Mathlib'de [@mathlib2026] `M ⊗[R] N` biçiminde yazılan `TensorProduct R M N`, saf tensörleri `m ⊗ₜ n` olan @def:tnsm-tensor-product içindeki tensör çarpımıdır. Değişmeli bir $R$ halkası ister, bu yüzden değişmeli olmayan bir halkanın dengeli dönüşümlerinin orada bir karşılığı yoktur. `TensorProduct.lift`, @thm:tnsm-universal içindeki dönüşümdür; `TensorProduct.lid`, @prop:tnsm-unit önermesidir; `TensorProduct.quotTensorEquivQuotSMul`, @thm:tnsm-quotient teoremidir; `rTensor_exact` ve `lTensor_exact`, @thm:tnsm-right-exact teoremidir; `TensorProduct.directSum` ise @prop:tnsm-direct-sums önermesidir. `LinearMap.baseChange`, bir dönüşümün @def:tnsm-extension-of-scalars içindeki baz değişimidir. `Algebra.TensorProduct`, @thm:tnsm-algebra içindeki çarpımı tutar ve $a \mapsto a \otimes 1$ dönüşümü için `Algebra.TensorProduct.includeLeft` vardır. @thm:tnsm-fields Mathlib'de bu biçimde yoktur.

## Başka kitaplar

[@dummitfoote2004, Kısım 10.4], herhangi bir halka üzerindeki modüllerin tensör çarpımını dengeli dönüşümler, çift modüller ve $\mathbb{Z}$ üzerinde birçok örnekle kurar. [@dummitfoote2004, Kısım 11.5] tensör cebirlerini ele alır. [@lang2002, Bölüm XVI], değişmeli bir halka üzerinde tensör çarpımlarını, düz modülleri ve cebirlerin tensör çarpımını ele alır. [@lam1999, Kısım 4], @exr:tnsm-lam1999 alıştırmasının konusu olan düz modülleri birçok örnekle inceler.
