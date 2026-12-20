---
title: Alıştırmalar
source: content/F4-formal-mathematics/09-formalizing-linear-maps/exercises.md
source_hash: "369f5027"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bütün alıştırmalar, bu kitabın sabitlediği sürümlerde Mathlib ile Lean kullanır. Bir alıştırma `LinMap` kullanıyorsa, tanımını Kısım 9.2'den kendi dosyanıza kopyalayın.

::: exercise exr:fla-state-five {level=1 lean=true}
Beş biçimsel önermeyi ispatsız, `Prop` tipinde tanımlar olarak yazın ve her birini `#check` ile kontrol edin. (a) @prop:fibers: $T\mathbf{v}_0 = \mathbf{w}$ ise, ancak ve ancak $\mathbf{v} - \mathbf{v}_0$ çekirdekte ise $T\mathbf{v} = \mathbf{w}$ olur. (b) @cor:dimension-bounds sonucunun ilk yarısı. (c) @prop:map-from-basis, `Fin n` ile indekslenen bir taban için. (d) @prop:inverse-linear. (e) @prop:similar-trace, yalnızca iz için. `def Name : Prop := ...` biçimini kullanın ve `K`, `V` ve `W` değişkenlerini açık yazın.
:::

::: exercise exr:fla-read-statement {level=1 lean=true}
Aşağıdaki Lean metni A1'in hangi önermesini biçimselleştirmeye çalışıyor? Bu önerme yanlıştır. Hangi hipotez eksik? Bu hipotez olmadan önermenin yanlış olduğunu gösteren bir dönüşüm verin.

```text
theorem claim (T : V →ₗ[K] V) (h : Function.Injective T) : Function.Surjective T
```
:::

::: exercise exr:fla-eval-matrix {level=1 lean=true}
Her satırın ne yazdıracağını tahmin edin. Sonra üstüne `open Matrix` ekleyerek çalıştırın ve karşılaştırın.

```text
#eval !![1, 2; 3, 4] *ᵥ ![2, -1]
#eval (!![1, 2; 3, 4] * !![0, 1; 1, 0] : Matrix (Fin 2) (Fin 2) ℚ)
#eval (Matrix.mulVecLin !![1, 2; 3, 4] : (Fin 2 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)) ![2, 5]
```
:::

::: exercise exr:fla-ker-member {level=1 lean=true}
`M : (Fin 3 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)`, `Matrix.mulVecLin !![1, -1, 1; 0, 1, 1]` olsun. Kısım 9.3'teki gibi `![2, 1, -1] ∈ LinearMap.ker M` ve `![1, 0] ∈ LinearMap.range M` olduğunu ispatlayın.
:::

::: exercise exr:fla-linear-map-rules {level=2 lean=true}
@prop:linear-map-rules içindeki doğrusal bileşim kuralını `LinMap` için ispatlayın. Önce bir `s` finseti için `T (∑ i ∈ s, f i) = ∑ i ∈ s, T (f i)` eşitliğini, yalnızca `map_add` ve `map_zero` kullanarak, `Finset.induction_on` ile `s` üzerinde tümevarımla ispatlayın. Sonra `c : Fin n → K` ve `v : Fin n → V` için `T (∑ i, c i • v i) = ∑ i, c i • T (v i)` eşitliğini ispatlayın.
:::

::: exercise exr:fla-projection-kernel {level=2 lean=true}
`proj (x, y) = (x, 0)` olacak şekilde `proj : LinMap K (K × K) (K × K)` izdüşümünü tanımlayın. Çekirdeğinin, `{v | proj v = 0}` anlamında, `{p | p.1 = 0}` olduğunu ve görüntüsünün `{p | p.2 = 0}` olduğunu ispatlayın.
:::

::: exercise exr:fla-rotation {level=2 lean=true}
Bir `A` matrisi için, değerleri `A *ᵥ x` olan `ofMatrix A : LinMap K (Fin n → K) (Fin m → K)` dönüşümünü tanımlayın. Sonra satırları $(\cos\theta, -\sin\theta)$ ve $(\sin\theta, \cos\theta)$ olan matrisle düzlemin `rot θ` dönmesini tanımlayın. `rot θ` dönüşümünün `![1, 0]` vektörünü `![Real.cos θ, Real.sin θ]` vektörüne gönderdiğini ve `rot θ (rot φ x) = rot (θ + φ) x` olduğunu ispatlayın.
:::

::: exercise exr:fla-zero-map {level=2 lean=true}
Sıfır dönüşümünü bir `LinMap K V W` olarak tanımlayın. Çekirdeğinin `Set.univ`, görüntüsünün `{0}` olduğunu ispatlayın. Bu iki olguyu A1'in hangi örneği söyler? Bunlar rank-sıfırlık teoreminde ne verir?
:::

::: exercise exr:fla-equiv-id {level=2 lean=true}
Kısım 9.2'deki `toLinearMap` dönüşümünün `LinMap.id` öğesini `LinearMap.id` öğesine gönderdiğini ve `ofLinearMap` dönüşümünün `S ∘ₗ T` öğesini `(ofLinearMap S).comp (ofLinearMap T)` öğesine gönderdiğini ispatlayın. `rfl` ifadesinin neden ikisini de ispatladığını açıklayın.
:::

::: exercise exr:fla-dimension-bounds {level=3 lean=true}
@cor:dimension-bounds sonucunun iki yarısını da Kısım 9.6'daki rank-sıfırlık teoreminden, Mathlib'in bire bir ve örten dönüşümler hakkındaki lemmalarını kullanmadan ispatlayın: `T` bire bir ise `finrank K V ≤ finrank K W`; `T` örten ise `finrank K W ≤ finrank K V`.
:::

::: exercise exr:fla-map-from-basis {level=3 lean=true}
@prop:map-from-basis önermesini ispatlayın: bir `b : Module.Basis (Fin n) K V` tabanı ve `w : Fin n → W` vektörleri için, her `i` için `T (b i) = w i` olacak şekilde tek bir `T : V →ₗ[K] W` vardır. `Module.Basis.constr`, `Module.Basis.constr_basis` ve `Module.Basis.ext` kullanın.
:::

::: exercise exr:fla-matrix-rank-nullity {level=3 lean=true}
Bir `A : Matrix (Fin m) (Fin n) K` matrisi için `A.rank + finrank K (LinearMap.ker A.mulVecLin) = n` eşitliğini ispatlayın. Önce `Matrix.rank` tanımına `#print` ile bakın. Bu, A1, Bölüm 2'nin hangi teoremidir?
:::

::: exercise exr:fla-nonzero-kernel {level=3 lean=true}
İspatlayın: `finrank K W < finrank K V` ise her `T : V →ₗ[K] W` dönüşümü bir `v ≠ 0` vektörünü `0` vektörüne gönderir. Rank-sıfırlık teoremini ve `Submodule.exists_mem_ne_zero_of_ne_bot` kullanın. Bu, bilinmeyen sayısı denklem sayısından fazla olan bir homojen sistem hakkında ne söylüyor?
:::

::: exercise exr:fla-inverse-linear {level=3 lean=true}
@prop:inverse-linear önermesini `LinMap` için ispatlayın: `T : LinMap K V W` ve `h : Function.Bijective T` için `toFun := Function.surjInv h.2` ile `inverse T h : LinMap K W V` dönüşümünü kurun. İki yasayı da `h.1` bire birliğini uygulayarak ispatlayın.
:::

::: exercise exr:fla-change-of-basis {level=4 source=axler2024 lean=true}
@thm:change-of-basis teoremini biçimselleştirin. `V` uzayının `Fin n` ile indekslenen iki tabanı `b` ve `b'` ile bir `T : V →ₗ[K] V` operatörü için, `A` matrisi `T` operatörünün `b` tabanındaki matrisi olsun ve `P = b.toMatrix b'` alın. `T` operatörünün `b'` tabanındaki matrisinin `P⁻¹ A P` olduğunu ispatlayın. `T` operatörünün matrisleri için `LinearMap.toMatrix` kullanın. Gereken lemmaları Bölüm 6'daki aramalarla bulun.
:::

::: exercise exr:fla-section-six {level=4 source=mathlib2020 lean=true}
A1, Kısım 6.6'nın tamamını biçimselleştirin: @def:isomorphism, @prop:inverse-linear, @thm:isomorphic-iff-dimension ve @thm:invertible-matrix teoreminin A1'in @cor:injective-iff-surjective ile ispatladığı kısmı. Sonra her önermenin Mathlib'deki biçimini bulun ve kendi biçiminizle karşılaştırın: adını, hipotezlerini ve genelliğini.
:::
