---
title: Sonuçlar ve bütün dosya
source: content/F4-formal-mathematics/09-formalizing-linear-maps/07-fla-corollaries.md
source_hash: "775caf79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rank-sıfırlık teoremi elimizde olunca A1'in sonuçları kısadır. Bu kısım bunlardan ikisini ve boyutları eşit olan uzayların izomorf olduğunu söyleyen teoremi ispatlar. Sonra bütün dosyaya bakar: dosya ne kadar uzun, uzunluk nereye gidiyor ve dosyayı kitaba bağlamak için ne gerekir.

Bu kısım tek başına derlenir, bu yüzden rank-sıfırlık teoreminin Kısım 9.6'daki beş satırlık ispatını yineler. Bölümün dosyasında bu teorem zaten vardır.

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega
```

## Bire bir olmak örten olmaktır

::: corollary cor:fla-injective-iff-surjective (Bire bir olmak örten olmaktır, biçimsel) {lean="none: the theorem injective_iff_surjective of this chapter, below"}
`V` ve `W` sonlu boyutluysa ve `finrank K V = finrank K W` ise her `T : V →ₗ[K] W` ancak ve ancak örtense bire birdir. Bu, @cor:injective-iff-surjective sonucunun biçimselleştirmesidir.
:::

```lean
theorem injective_iff_surjective [FiniteDimensional K V] [FiniteDimensional K W]
    (T : V →ₗ[K] W) (hd : finrank K V = finrank K W) :
    Function.Injective T ↔ Function.Surjective T := by
  have h := rank_nullity T
  rw [← LinearMap.ker_eq_bot, ← LinearMap.range_eq_top]
  constructor
  · intro hk
    rw [hk, finrank_bot] at h
    exact Submodule.eq_top_of_finrank_eq (by omega)
  · intro hr
    rw [hr, finrank_top] at h
    exact Submodule.finrank_eq_zero.mp (by omega)
```

İlk `rw`, hedefi `LinearMap.ker T = ⊥ ↔ LinearMap.range T = ⊤` biçimine getirir. Bunun için Kısım 9.3'teki lemmayı ve örten dönüşümler için olan eşini kullanır. Sonra A1'in ispatı izlenir. Çekirdek sıfırsa `h` denklemi, görüntünün boyutunun `V`'nin boyutu, yani `W`'nin boyutu olduğunu söyler. Tam boyutlu bir alt uzay, `Submodule.eq_top_of_finrank_eq` ile bütün uzaydır. Görüntü bütün uzaysa `h`, çekirdeğin boyutunun sıfır olduğunu söyler. O zaman çekirdek, `Submodule.finrank_eq_zero` ile $\{\mathbf{0}\}$ alt uzayıdır. Her iki durumda da `omega`, lemmanın istediği boyut denklemini ispatlar.

## İzomorf uzaylar

A1, eşleme olan bir doğrusal dönüşüme izomorfizma der. Mathlib, Kısım 8.3'te `Equiv`'in bir eşlemeyi paketlediği gibi, böyle bir dönüşümü tersiyle birlikte bir `V ≃ₗ[K] W` doğrusal denkliği olarak paketler. İki uzayın izomorf olduğu önermesi `Nonempty (V ≃ₗ[K] W)` biçimindedir: en az bir doğrusal denklik vardır.

::: theorem thm:fla-isomorphic-iff-dimension (İzomorf uzaylar, biçimsel) {lean="none: the theorem isomorphic_iff_dimension of this chapter, below"}
`V` ve `W` sonlu boyutluysa `Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W` olur. Bu, @thm:isomorphic-iff-dimension teoreminin biçimselleştirmesidir.
:::

```lean
theorem isomorphic_iff_dimension [FiniteDimensional K V] [FiniteDimensional K W] :
    Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W := by
  constructor
  · rintro ⟨e⟩
    exact e.finrank_eq
  · intro hd
    let b := Module.finBasis K V
    let c := Module.finBasisOfFinrankEq K W hd.symm
    let T : V →ₗ[K] W := b.constr K c
    have hs : Function.Surjective T := by
      rw [← LinearMap.range_eq_top, eq_top_iff, ← c.span_eq, Submodule.span_le]
      rintro _ ⟨i, rfl⟩
      exact ⟨b i, b.constr_basis K c i⟩
    have hi : Function.Injective T := (injective_iff_surjective T hd).mpr hs
    exact ⟨LinearEquiv.ofBijective T ⟨hi, hs⟩⟩

end F4
```

A1'in ispatı da aynı yoldan gider. Bir yön `LinearEquiv.finrank_eq` lemmasıdır: izomorfizma boyutu korur. Öbür yön için A1, $V$'nin $\mathbf{v}_1, \dots, \mathbf{v}_n$ tabanını ve $W$'nin $\mathbf{w}_1, \dots, \mathbf{w}_n$ tabanını alır. Lean'de `Module.finBasis K V`, `Fin (finrank K V)` ile indekslenmiş bir `V` tabanıdır. `Module.finBasisOfFinrankEq` ise boyutlar eşit olduğu için aynı indeks tipine sahip bir `W` tabanı verir. Sonra A1, @prop:map-from-basis ile $T\mathbf{v}_i = \mathbf{w}_i$ olan doğrusal dönüşümü alır. Mathlib'de bu dönüşüm `b.constr K c`'dir ve `b.constr_basis`, onun `b i`'yi `c i`'ye gönderdiğini söyler. Görüntüsü her `c i`'yi içerir ve `c i` elemanları `W`'yi gerer, bu yüzden `T` örtendir. Bir önceki alt başlıktaki sonucumuz onu bire bir yapar ve `LinearEquiv.ofBijective` onu bir izomorfizma olarak paketler.

## Bütün dosya

Kısım 9.2 ile 9.7 arasındaki parçalar tek bir dosya oluşturur. @fig:fla-file-size içindeki resim, her parçanın uzunluğunu onun biçimselleştirdiği A1 kısmının uzunluğuyla karşılaştırır. Listelerde boş satırlar hariç 244 satır Lean vardır ve biçimselleştirdikleri A1, Bölüm 6'nın beş kısmı yaklaşık 8500 sözcüktür. Metnine göre en uzun parça, yaklaşık 1300 sözcüğe karşılık 67 satırla Kısım 9.3'tür. Çekirdeği ve görüntüyü tanımlar, bunların alt uzay olduğunu ispatlar ve onları Mathlib'in alt uzayları olarak yeniden kurar. Kısım 9.2 de aynı nedenle uzundur. Kısım 9.4'teki matrisler ve bu kısmın sonuçları, Mathlib işin büyük bölümünü yaptığı için metinlerine göre kısadır. Kısım 9.5'in yanında A1'den bir kısım yoktur, çünkü A1, Bölüm 5'in boyut teorisini Mathlib'den alır.

::: figure fig:fla-file-size {fig=f4-fla-file-size width=1.0}
Koyu çubuklar: bu bölümün dosyasının her parçasının Lean satırı olarak uzunluğu. Açık çubuklar: parçanın biçimselleştirdiği A1, Bölüm 6 kısmının yüz sözcüklük birimlerle uzunluğu. Kısım 9.5, Bölüm 6'dan hiçbir kısmı biçimselleştirmez. Kendi tanımları olan parçalar, A1'deki metinlerine göre uzundur. Mathlib'e dayanan parçalar kısadır.
:::

Mathlib aynı işi daha az satırda, daha genel halkalar için ve birçok dosyada yapar: `LinearMap.ker` ve `LinearMap.range` `Mathlib/Algebra/Module/Submodule/Ker.lean` ve `Range.lean` dosyalarında, matrisler `Mathlib/LinearAlgebra/Matrix/ToLin.lean` dosyasında, rank-sıfırlık teoremi de `Mathlib/LinearAlgebra/FiniteDimensional/Lemmas.lean` dosyasında bulunur. Bizim dosyamız okuyucunun kendi çalışmasıdır. Kütüphanenin gizlediği adımları göstermek için Mathlib'i bilerek yineler. Günlük çalışmada bir biçimselleştirme, A1, Bölüm 6'nın math3-lean dosyasında olduğu gibi doğrudan kütüphanedeki biçimleri kullanır.

## Dosyayı kitaba bağlamak

Biçimsel bir önerme, kitabın okuyucusuna ancak okuyucu onu kâğıttaki önermeden bulabilirse yarar sağlar. Bu bölümün dosyası, her önerme bloğunda A1'in etiketini belirtir. math3-lean kütüphanesi bir adım daha ileri gider. Kitaptan bir şeyi ifade eden her tanım ve teorem `@[book "label"]` özniteliğini taşır, örneğin `@[book "thm:rank-nullity-maps"]`. `lake exe bookexport` programı bu öznitelikleri, önerme, ispatın aksiyomları ve ispatın tamamlanıp tamamlanmadığı bilgisiyle birlikte `book.json` dosyasında toplar. Kitabın derlemesi bu dosyayı okur ve bağı olan her önermenin ardına bir Lean işareti koyar. Kütüphanenin `checkaxioms` denetimi, bir ispat `sorry` ya da Kısım 3.7'deki üç aksiyomdan başka bir aksiyom kullanırsa başarısız olur. Bunun nasıl çalıştığını Bölüm 11 gösterir.

Dosyamızı kitaba bağlamak için her teoreme özniteliği ekler, dosyayı math3-lean içine koyar ve denetimi derlemeye bırakırdık. Dosya Mathlib'i bilerek yinelediği için A1'in bağları, Mathlib adlarını kullanan math3-lean dosyasının daha kısa biçimlerinde kalır. Bu bölümün dosyası öğrenmek içindir. math3-lean dosyası kitap içindir.

::: check chk:fla-corollaries
1. “`V` ve `W` izomorftur” önermesi neden `V ≃ₗ[K] W` biçiminde değil de `Nonempty (V ≃ₗ[K] W)` biçiminde yazılır?
2. `isomorphic_iff_dimension` içinde ispat neden `Module.finBasis K W` yerine `Module.finBasisOfFinrankEq` ister?
3. Dosyanın hangi parçası A1'deki metnine göre en uzundu ve neden?
:::
