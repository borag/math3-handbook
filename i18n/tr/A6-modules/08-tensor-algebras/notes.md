---
title: Notlar
source: content/A6-modules/08-tensor-algebras/notes.md
source_hash: "1024fc1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Grassmann'ın 1844 tarihli genişleme teorisi, değişme yerine ters değişme özelliğine sahip vektör çarpımlarını ve bununla birlikte bir uzayın dış cebirini kurdu [@grassmann1844]. Hamilton kuaterniyonları 1843'te buldu ve 1844'te yayımladı. Bunlar için $i^2 = j^2 = k^2 = ijk = -1$ geçerlidir [@hamilton1844]. Clifford bu iki fikri 1878'de birleştirdi [@clifford1878]. Onun $\operatorname{Cl}(\mathbb{R}^n, -x_1^2 - \dots - x_n^2)$ cebirleri, @exr:talg-clifford1878 alıştırmasında olduğu gibi $\mathbb{R}$, $\mathbb{C}$ ve $\mathbb{H}$ ile kurulur.

Fitting, Smith biçiminin bulunmadığı halkalar için 1936'da minörlerin ideallerini tanıttı [@fitting1936]. Bourbaki, değişmeli bir halka üzerindeki bir modülün tensör, simetrik ve dış cebirlerine bu bölümün biçimini verdi. Taban yerine evrensel özellikler kullandı [@bourbaki1989].

## Buradan nereye

A9, bir $\mathfrak{g}$ Lie cebirinin evrensel sarmalayan cebirini $T(\mathfrak{g})$'nin bir bölüm cebiri olarak kurar. Bu, @def:talg-symmetric-algebra tanımındaki gibidir, yalnızca $0$ yerine Lie parantezi gelir. A10, dış kuvvetleri Koszul kompleksinde kullanır. Bölüm 3'te bu kompleksle $k[x, y]$ için karşılaşmıştık. A18, @def:talg-free-algebra tanımındaki serbest cebirleri ve bunların bölüm cebirlerini, yani üreteçler ve bağıntılarla verilen cebirleri inceler. Fitting idealleri A7'de geri döner. Orada $\operatorname{Fitt}_j$, bir modülün bir asalın yakınında $j$ elemanla üretilip üretilmediğini sınar.

Mathlib'de [@mathlib2026] `TensorAlgebra`, @def:talg-tensor-algebra tanımıdır ve `TensorAlgebra.lift`, @thm:talg-universal teoremidir. `FreeAlgebra`, @def:talg-free-algebra tanımıdır ve `TensorAlgebra.equivFreeAlgebra` ile birlikte gelir. `SymmetricAlgebra`, @def:talg-symmetric-algebra tanımıdır ve `SymmetricAlgebra.equivMvPolynomial`, @thm:talg-polynomials teoreminin 2. maddesidir. `ExteriorAlgebra`, @def:talg-exterior-algebra tanımıdır. `ExteriorAlgebra.ι_sq_zero`, $x \wedge x = 0$ içindir. `ExteriorAlgebra.ι_add_mul_swap`, @eq:talg-anticommute içindir. `Module.Basis.exteriorPower` ise @thm:talg-exterior-basis teoreminin tabanıdır. `Matrix.mul_adjugate` ve `Matrix.adjugate_mul`, @prop:talg-adjugate önermesidir. `Matrix.isUnit_iff_isUnit_det`, @prop:talg-det-unit önermesidir. `Matrix.aeval_self_charpoly`, @thm:talg-cayley-hamilton teoremidir. `OrzechProperty.injective_of_surjective_endomorphism`, değişmeli halkalar için @prop:talg-surjective-injective önermesini verir. `CliffordAlgebra`, @def:talg-clifford-algebra tanımıdır ve `CliffordAlgebra.ι_sq_scalar`, $v^2 = q(v)$ içindir. `CliffordAlgebraComplex.equiv`, $\operatorname{Cl}(\mathbb{R}, -x^2) \cong \mathbb{C}$ izomorfizmasıdır. `CliffordAlgebraQuaternion.equiv` ise $c_1 = c_2 = -1$ ile @prop:talg-clifford-quaternions önermesidir. Bu Mathlib sürümünde Fitting ideali bulamadık, bu yüzden @def:talg-fitting-ideal orada yenidir.

## Başka kitaplar

[@bourbaki1989, Bölüm III], üç cebiri ve bir halka üzerindeki determinantı ele alır. [@eisenbud1995, Bölüm 20], Fitting ideallerini ele alır. [@lang2002, Bölüm XVI ve XIX] ile [@dummitfoote2004, Kısım 11.5], üç cebiri çok sayıda örnekle verir.
