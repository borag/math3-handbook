---
title: Alt tipler ve paketli veri
source: content/F4-formal-mathematics/04-structures-and-classes/02-cls-subtypes.md
source_hash: "0ae22318"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yapı tek bir değeri ve bu değer hakkında tek bir ispatı tutabilir. Bu durum o kadar yaygındır ki Lean'in bunun için bir gösterimi vardır: alt tip. Mathlib aynı fikri daha büyük ölçekte kullanır: doğrusal dönüşüm, bir fonksiyonu ve fonksiyonun doğrusal olduğunu gösteren ispatları tutan bir yapıdır.

## Alt tipler

Bir `α` tipi ve bir `p : α → Prop` yüklemi için, `{x : α // p x}` tipinin değerleri, bir `x : α` ile `p x` ispatından oluşan ikililerdir.

::: definition def:cls-subtype (Alt tip)
Alanları `val : α` ve `property : p val` olan `Subtype p` yapısına, yani `{x : α // p x}` tipine **alt tip** (subtype) denir. Bir değer `⟨a, h⟩` biçiminde yazılır; burada `h : p a` olur.
:::

::: lean def:cls-subtype
:::

```lean
#check ({n : ℕ // n.Prime})
def F4.seven : {n : ℕ // n.Prime} := ⟨7, by norm_num⟩
#check F4.seven.val
#check F4.seven.property
#eval F4.seven.val
```

```text
{ n // Nat.Prime n } : Type
↑F4.seven : ℕ
F4.seven.property : Nat.Prime ↑F4.seven
7
```

Lean `F4.seven.val` ifadesini `↑F4.seven` olarak gösterir. Ok bir zorlamadır: bir doğal sayı gereken yerde Lean, alt tipin bir değerinin çevresine `val` koyar ve yukarı ok bu yeri işaretler (Kısım 4.6). Alt tip bir alt küme değildir. `{n | n.Prime}` alt kümesi `ℕ` üzerinde bir yüklemdir, `Set ℕ` tipinde bir terimdir ve elemanları doğal sayılardır. Alt tip ise yeni bir tiptir ve elemanları ikililerdir. Mathlib ikisini de kullanır ve gerektiğinde bir kümeyi tipe çevirir: `S : Set α` için `↥S` tipi `{x : α // x ∈ S}` tipidir.

Mathlib'in bazı tipleri alt tiptir. Pozitif doğal sayılar bunlardan biridir:

```lean
#print PNat
```

```text
def PNat : Type :=
{ n // 0 < n }
```

Bir alt tip üzerindeki fonksiyon, değeriyle birlikte bir ispat da vermelidir. İki çift sayının toplamı çifttir ve ispat sonucun içine girer:

```lean
def F4.addEven (m n : {k : ℕ // Even k}) : {k : ℕ // Even k} :=
  ⟨m.val + n.val, m.property.add n.property⟩
#eval (F4.addEven ⟨4, by decide⟩ ⟨6, by decide⟩).val
```

```text
10
```

## Paketli ve paketsiz

$V$'den $W$'ye bir doğrusal dönüşüm, iki özelliği olan bir fonksiyondur. Mathlib bunu iki biçimde ifade edebilir. Paketsiz biçimde dönüşüm bir `f : V → W` fonksiyonudur ve iki özelliği ayrı bir `hf : IsLinearMap ℝ f` hipotezi tutar. Paketli biçimde dönüşüm, `V →ₗ[ℝ] W` yapısının tek bir değeridir ve bu değer fonksiyonu ile iki ispatı tutar.

::: definition def:cls-bundled (Paketli ve paketsiz) {lean="none: a design of definitions, not a declaration"}
Bir kavram, tek bir yapı veriyi ve özelliklerinin ispatlarını tuttuğunda **paketli** (bundled) olur; veri sade bir değerse ve özellikler ayrı hipotezlerse paketsiz olur.
:::

```lean
#print LinearMap
```

```text
structure LinearMap.{u_14, u_15, u_16, u_17} {R : Type u_14} {S : Type u_15} [Semiring R] [Semiring S] (σ : R →+* S)
  (M : Type u_16) (M₂ : Type u_17) [AddCommMonoid M] [AddCommMonoid M₂] [Module R M] [Module S M₂] :
  Type (max u_16 u_17)
number of parameters: 11
parents:
  LinearMap.toAddHom : M →ₙ+ M₂
  LinearMap.toMulActionHom : M →ₑ[⇑σ] M₂
fields:
  AddHom.toFun : M → M₂
  AddHom.map_add' : ∀ (x y : M), self.toFun (x + y) = self.toFun x + self.toFun y
  MulActionHom.map_smul' : ∀ (m : R) (x : M), self.toFun (m • x) = σ m • self.toFun x
constructor:
  LinearMap.mk.{u_14, u_15, u_16, u_17} {R : Type u_14} {S : Type u_15} [Semiring R] [Semiring S] {σ : R →+* S}
    {M : Type u_16} {M₂ : Type u_17} [AddCommMonoid M] [AddCommMonoid M₂] [Module R M] [Module S M₂]
    (toAddHom : M →ₙ+ M₂) (map_smul' : ∀ (m : R) (x : M), toAddHom.toFun (m • x) = σ m • toAddHom.toFun x) : M →ₛₗ[σ] M₂
field notation resolution order:
  LinearMap, AddHom, MulActionHom
```

Bu yapı, A1'in ihtiyaç duyduğundan daha geneldir. `M`'nin skalerlerinden `M₂`'nin skalerlerine giden bir halka dönüşümü `σ` vardır ve `V →ₗ[ℝ] W`, `σ`'nın `ℝ` üzerindeki özdeşlik dönüşümü olduğu durumdur. Üç alan, A1'in bir doğrusal dönüşümden istediği şeylerdir: bir fonksiyon ve iki kural. @fig:cls-bundled iki biçimi yan yana koyuyor.

::: figure fig:cls-bundled {fig=f4-cls-bundled width=0.95}
İki biçimde bir doğrusal dönüşüm. Paketsiz biçimde bir fonksiyon ve onun hakkındaki bir hipotez iki ayrı değerdir. Paketli biçimde `V →ₗ[ℝ] W` yapısının tek bir değeri fonksiyonu ve iki ispatı tutar ve Lean onu uyguladığınızda bir fonksiyona zorlar.
:::

Mathlib sık sık bileşkesini aldığı dönüşümleri paketler: doğrusal dönüşümler, halka dönüşümleri, sürekli dönüşümler ve aralarındaki izomorfizmalar. Böylece `f.comp g` ve `f + g` yine paketli dönüşümlerdir ve ispatlar kütüphanede bir kez yapılır. `f : V →ₗ[ℝ] W` alan bir lemma bir argüman ister, paketsiz biçim ise iki argüman ister. Bedeli şudur: her yeni dönüşüm türü yeni bir yapı gerektirir ve lemmaların bunlar arasında geçiş yapması gerekir. `Continuous f` ya da `Injective f` gibi bileşke almakla ilgili olmayan özellikler paketsiz kalır. @exr:cls-bundled iki biçimi doğrusal dönüşümlerin bir toplamı üzerinde karşılaştırır.

::: check chk:cls-subtypes
1. `F4.seven` teriminin tipi nedir ve `F4.seven.val` teriminin tipi nedir?
2. `{n : ℕ // n.Prime}`, `Set ℕ` tipinde bir terim midir? `{n : ℕ | n.Prime}` ile farkı nedir?
3. `F4.addEven` neden yalnızca `m.val + n.val` döndüremez?
:::
