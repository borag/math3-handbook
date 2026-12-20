---
title: Doğrusal dönüşümler
source: content/F4-formal-mathematics/09-formalizing-linear-maps/02-fla-maps.md
source_hash: "0eed9b28"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, @def:linear-map ile bir doğrusal dönüşüm tanımlar: $T(\mathbf{u} + \mathbf{v}) = T\mathbf{u} + T\mathbf{v}$ ve $T(c\mathbf{v}) = cT\mathbf{v}$ koşullarını sağlayan bir $T \colon V \to W$ dönüşümü. Mathlib'de doğrusal dönüşümler hazırdır, ama biz önce Bölüm 4'te yapıları kurduğumuz gibi kendi dönüşümlerimizi kuracağız. Bu, kütüphanenin bizim için yaptığı tasarım seçimlerini gösterir. Sonra bizim dönüşümlerimizle Mathlib'in dönüşümlerinin aynı olduğunu ispatlayacağız.

## Kendi yapımız

Bir doğrusal dönüşüm, bir fonksiyon ile iki ispattan oluşur. Bir yapı bu üç parçayı bir arada tutar.

::: definition def:fla-linmap (Doğrusal dönüşüm, kendi sürümümüz) {lean="none: the structure LinMap of this chapter, below"}
`K` bir cisim, `V` ve `W` de `K` üzerinde vektör uzayları olsun. `LinMap K V W` tipindeki bir terim, bir `toFun : V → W` fonksiyonunu ve `map_add` ile `map_smul` adlı iki yasanın ispatlarını taşır. Bu, @def:linear-map tanımını biçimselleştirir.
:::

```lean
variable {K V W U : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W] [AddCommGroup U] [Module K U]

namespace F4

structure LinMap (K V W : Type*) [Field K] [AddCommGroup V] [Module K V]
    [AddCommGroup W] [Module K W] where
  toFun : V → W
  map_add : ∀ u v, toFun (u + v) = toFun u + toFun v
  map_smul : ∀ (c : K) (v : V), toFun (c • v) = c • toFun v

namespace LinMap

instance : CoeFun (LinMap K V W) (fun _ => V → W) := ⟨LinMap.toFun⟩
```

`CoeFun` tip sınıfı örneği, Kısım 4.6'da açıklandığı gibi, `T.toFun v` yerine `T v` yazmamızı sağlar. `K` cismi `LinMap` için açık bir argümandır, çünkü Lean onu `V` ve `W`'den bulamaz: aynı `V` grubu birkaç cisim üzerinde vektör uzayı olabilir.

Değerleri aynı olan iki doğrusal dönüşüm eşittir. İspatlar yapının parçasıdır, ama aynı önermenin iki ispatı ispat ilgisizliği gereğince eşittir, bu yüzden yalnızca fonksiyonlar önem taşır. `@[ext]` özniteliği bu lemmayı `ext` taktiğinin kullanımına açar.

```lean
@[ext] theorem ext {S T : LinMap K V W} (h : ∀ v, S v = T v) : S = T := by
  cases S
  cases T
  congr
  funext v
  exact h v
```

`cases` sonrasında hedef, `LinMap.mk` ile kurulmuş iki yapının eşitliğidir. `congr` taktiği onu fonksiyonların eşitliğine indirger ve ispatların eşitliklerini kendisi kapatır.

## Birim dönüşüm, bileşke ve ilk kurallar

Birim dönüşüm doğrusaldır, bileşke de öyle. Bu, A1'in @prop:composition-linear önermesidir. Lean'de ispat bir tanımdır: bileşke dönüşümü kurarız ve içindeki iki ispat A1'in ispatıdır.

```lean
def id : LinMap K V V where
  toFun v := v
  map_add _ _ := rfl
  map_smul _ _ := rfl

def comp (S : LinMap K W U) (T : LinMap K V W) : LinMap K V U where
  toFun v := S (T v)
  map_add u v := by rw [T.map_add, S.map_add]
  map_smul c v := by rw [T.map_smul, S.map_smul]
```

@prop:linear-map-rules önermesinin ilk maddesi $T\mathbf{0} = \mathbf{0}$ ve $T(-\mathbf{v}) = -T\mathbf{v}$ olduğunu söyler. A1 ikisini de skalerler için olan yasadan, $c = 0$ ve $c = -1$ ile ispatlar. Lean ispatları da aynısını yapar.

```lean
theorem map_zero (T : LinMap K V W) : T 0 = 0 := by
  have h := T.map_smul 0 0
  rwa [zero_smul, zero_smul] at h

theorem map_neg (T : LinMap K V W) (v : V) : T (-v) = -T v := by
  have h := T.map_smul (-1) v
  rwa [neg_one_smul, neg_one_smul] at h

theorem map_sub (T : LinMap K V W) (u v : V) : T (u - v) = T u - T v := by
  rw [sub_eq_add_neg, T.map_add, T.map_neg, ← sub_eq_add_neg]
```

`map_zero` içinde `h` hipotezi `T (0 • 0) = 0 • T 0` biçimindedir. İlk `zero_smul` solda `0 • 0` ifadesini `0` yapar, ikincisi sağda `0 • T 0` ifadesini `0` yapar. Sonra `h` hedefin kendisi olur ve `rwa` onu kapatır. @prop:linear-map-rules önermesinin son maddesi olan doğrusal bileşimler kuralı @exr:fla-linear-map-rules alıştırmasıdır.

## Mathlib'in doğrusal dönüşümleri

Mathlib doğrusal dönüşümlerin tipini `V →ₗ[K] W` diye yazar. O da aynı üç parçalı bir yapıdır. `#print LinearMap` komutu alanlarını listeler; Lean'in yazdırdığı hâliyle şunlardır.

```text
fields:
  AddHom.toFun : M → M₂
  AddHom.map_add' : ∀ (x y : M), self.toFun (x + y) = self.toFun x + self.toFun y
  MulActionHom.map_smul' : ∀ (m : R) (x : M), self.toFun (m • x) = σ m • self.toFun x
```

`LinMap`'ten iki fark, büyük bir kütüphanenin tasarımını gösterir. Birincisi, `LinearMap` daha küçük yapıları genişletir: toplamları koruyan dönüşümler için `AddHom`, bir skaler etkiyi koruyan dönüşümler için `MulActionHom`. Bu küçük yapılar için bir kez ispatlanan lemmalar böylece doğrusal dönüşümler için de geçerli olur. İkincisi, skalerler için olan yasada bir halka dönüşümü `σ` vardır: yasa $T(m\mathbf{x}) = \sigma(m)\,T\mathbf{x}$ der. Bu tür dönüşümlere yarı doğrusal denir ve karmaşık eşlenik alma bunun başlıca örneğidir. `V →ₗ[K] W` gösterimi, `σ`'nın `K`'nın birim dönüşümü olduğu durumdur; yani `σ m` ifadesi `m`'dir.

## İkisi aynıdır

İki türden dönüşümler birbirine karşılık gelir. Bir yönde bir `LinMap`'in alanlarını bir `LinearMap`'e koyarız. Öbür yönde onları çıkarırız. `σ m` hesaplamayla `m`'ye indirgendiği için `T.map_smul` ispatı `map_smul'` alanına değiştirilmeden uyar.

```lean
def toLinearMap (T : LinMap K V W) : V →ₗ[K] W where
  toFun := T
  map_add' := T.map_add
  map_smul' := T.map_smul

def ofLinearMap (T : V →ₗ[K] W) : LinMap K V W where
  toFun := T
  map_add := T.map_add
  map_smul := T.map_smul

def equivLinearMap : LinMap K V W ≃ (V →ₗ[K] W) where
  toFun := toLinearMap
  invFun := ofLinearMap
  left_inv _ := rfl
  right_inv _ := rfl
```

İki `rfl` ispatı, gidiş dönüşün hesaplamayla aynı yapıyı geri verdiğini söyler. @fig:fla-two-definitions içindeki resim iki yapıyı ve aralarındaki `Equiv`'i gösterir. `Equiv` işlemleri de korur. `LinMap` bileşkesi Mathlib'in `∘ₗ` bileşkesine gider ve ispat yine `rfl`'dir.

::: figure fig:fla-two-definitions {fig=f4-fla-two-definitions width=1.0}
Solda: bu kısımdaki `LinMap K V W` yapısı ve üç alanı. Sağda: Mathlib'in `V →ₗ[K] W` yapısı; aynı üç alana sahiptir ve bunlardan ikisi `AddHom` ile `MulActionHom` ata yapılarından gelir. `toLinearMap` ve `ofLinearMap` okları alanları bir yandan ötekine taşır ve `equivLinearMap` adlı `Equiv`'i oluşturur.
:::

```lean
example (S : LinMap K W U) (T : LinMap K V W) :
    (S.comp T).toLinearMap = S.toLinearMap ∘ₗ T.toLinearMap := rfl

end LinMap

end F4
```

## Hangisini kullanmalı

Bundan sonra dosya `V →ₗ[K] W` ile çalışır. `Equiv`, hiçbir şeyin kaybolmadığını gösterir: `LinMap` hakkındaki her önerme `→ₗ[K]`'ye ve geri taşınabilir. Karşılığında Mathlib her `T : V →ₗ[K] W` için `map_zero`, `map_neg`, `map_sub`, `map_sum` ve daha birçok lemma sunar ve `simp` taktiği bunları bilir. Bir biçimselleştirmenin olağan yolu budur. Bir kavramı neye ihtiyaç duyduğunu görmek için bir kez elle kurun, kütüphaneyle örtüştüğünü ispatlayın, sonra kütüphaneyi kullanın.

::: check chk:fla-maps
1. `LinMap K V W` tipi neden `K` cismini adlandırır? İki farklı cisim üzerinde vektör uzayı olan bir grup verin.
2. `ext` içinde `map_add` ve `map_smul` alanları hakkında neden bir hipoteze gerek yoktur?
3. `V →ₗ[K] W` içinde `σ` nedir ve `σ m` neye indirgenir?
:::
