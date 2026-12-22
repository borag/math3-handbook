---
title: Cebirsel hiyerarşi
source: content/F4-formal-mathematics/04-structures-and-classes/05-cls-hierarchy.md
source_hash: "304fb188"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, bir vektör uzayını ve bir cismi tanımladı. İkisi de işlemleri ve aksiyomları olan birer kümeydi. Grupların ve halkaların da böyle tanımları vardır. Mathlib bu yapıların her birini bir sınıf olarak tanımlar ve daha büyük sınıfları `extends` ile daha küçük sınıflardan kurar. Bu kısım bu sınıflardan birkaçını okur ve bunlardan birinin bir örneğinin nasıl yapılacağını gösterir.

## Bir sınıfı okumak

`#print` komutu bir sınıfı gösterir: üst sınıflarını, alanlarını ve kurucusunu. Yarı grup, birleşme özelliği olan bir çarpması bulunan bir tiptir:

```lean
#print Semigroup
```

```text
class Semigroup.{u_2} (G : Type u_2) : Type u_2
number of parameters: 1
parents:
  Semigroup.toMul : Mul G
fields:
  Mul.mul : G → G → G
  Semigroup.mul_assoc : ∀ (a b c : G), a * b * c = a * (b * c)
constructor:
  Semigroup.mk.{u_2} {G : Type u_2} [toMul : Mul G] (mul_assoc : ∀ (a b c : G), a * b * c = a * (b * c)) : Semigroup G
field notation resolution order:
  Semigroup, Mul
```

`Mul G` üst sınıfı işlemi tutar ve `Semigroup` bir aksiyom ekler. `Semigroup.toMul` izdüşümü bir örnektir, bu yüzden her yarı grup örnek arama yoluyla bir çarpma verir. Bir monoidin `One`, `Mul`, `Semigroup`, `MulOneClass` ve `NPow` üst sınıfları ve sekiz alanı vardır. Bir grup, bir monoidi bir tersle genişletir:

```lean
#check @Group.mk
```

```text
@Group.mk : {G : Type u_1} → [toDivInvMonoid : DivInvMonoid G] → (∀ (a : G), a⁻¹ * a = 1) → Group G
```

Bir grup yapmak için bir `DivInvMonoid` verirsiniz. Bu, bir tersi ve bir bölmesi olan bir monoiddir. Bir de aksiyom verirsiniz: ters, bir sol terstir. `Field` sınıfının 54 alanı vardır. Bu alanlar `Zero.zero` ile başlar ve rasyonel sayılardan zorlamanın aksiyomlarına kadar gider. Kimse 54 alanı elle vermez. Büyük sınıflar küçük örneklerden kurulur ve çoğu alanın varsayılan bir değeri vardır.

::: definition def:cls-algebraic-hierarchy (Cebirsel hiyerarşi) {lean="none: a family of classes of Mathlib, not one declaration"}
`Monoid`, `Group`, `Ring`, `Field` ve `Module` gibi cebir sınıflarının ailesine Mathlib'in **cebirsel hiyerarşi**si (algebraic hierarchy) denir. Her sınıf başka sınıfları genişletir ve bir üst sınıfa giden her izdüşüm bir örnektir. Böylece bir sınıfın bir örneği, onun üstündeki her sınıfın örneğini verir.
:::

Hiyerarşi bir ağaç değil, bir çizgedir. Bir halka bir yarı halkayı ve bir toplamsal grubu genişletir. Bir cisim ise bir değişmeli halkayı ve bir bölme halkasını genişletir. @fig:cls-opening bunun bir kısmını göstermişti. Kısım 4.4'teki elmaslar, iki yolun buluştuğu yerlerden gelir.

## Bir grup yapmak

`Group` kurucusu A1'in aksiyomlarından fazlasını ister, çünkü bir bölme ve kuvvetler de ister. Mathlib'de kısa bir aksiyom listesinden bir örnek yapan fonksiyonlar vardır. `Group.ofLeftAxioms` bir çarpmayı, bir tersi ve bir birimi üç aksiyomla alır:

```lean
#check @Group.ofLeftAxioms
```

```text
@Group.ofLeftAxioms : {G : Type u_1} →
  [inst : Mul G] →
    [inst_1 : Inv G] →
      [inst_2 : One G] →
        (∀ (a b c : G), a * b * c = a * (b * c)) → (∀ (a : G), 1 * a = a) → (∀ (a : G), a⁻¹ * a = 1) → Group G
```

Bu aksiyomlar birimi ve tersi yalnızca sola koyar. $a \cdot 1 = a$ ve $a \cdot a^{-1} = 1$ yasaları bunlardan çıkar ve `Group.ofLeftAxioms` bu ispatı içerir. Bununla, her elemanın bir sol tersi olduğunda bir monoid bir grup olur.

::: proposition prop:cls-group-from-monoid (Sol tersleri olan bir monoid bir gruptur) {lean="none: a definition of the text, F4.groupOfMonoid"}
$G$ bir monoid olsun ve $i : G \to G$, her $a$ için $i(a) \cdot a = 1$ olan bir fonksiyon olsun. O zaman $i$ tersiyle birlikte $G$ bir gruptur.
:::

::: proof
```lean
namespace F4
@[instance_reducible]
def groupOfMonoid {G : Type} [Monoid G] (inv : G → G) (h : ∀ a : G, inv a * a = 1) : Group G :=
  letI : Inv G := ⟨inv⟩
  Group.ofLeftAxioms mul_assoc one_mul h
end F4
```

`letI` satırı, terimin geri kalanı için `inv` fonksiyonunu `Inv G` örneği yapar. Böylece üçüncü aksiyomun tipindeki `a⁻¹`, `inv a` anlamına gelir. Aksiyomlar, monoidin `mul_assoc` ve `one_mul` önermeleri ile `h` hipotezidir.
:::

`@[instance_reducible]` özniteliği Lean'e, örnek arama sırasında tanımı bir örneği açtığı gibi açabileceğini söyler. Bu öznitelik olmazsa Lean, sınıf tipindeki bir tanımın yarı indirgenebilir olduğu konusunda uyarır. `groupOfMonoid` gibi bir tanım kendisi bir örnek değildir, bu yüzden onu `letI` ile ya da bir `instance` bildiriminde kullanırsınız. @exr:cls-zmod5 alıştırmasında beş elemanlı bir grup bu yolla yapılır ve her aksiyom `decide` ile ispatlanır.

## Vektör uzayları

A1, bir vektör uzayını bir $V$ kümesi, bir toplama, bir skaler çarpma ve sekiz aksiyom olarak tanımladı (@def:vector-space). Sonra skalerlerin herhangi bir cisimden gelmesine izin verdi (@def:field). Mathlib'de `VectorSpace` sınıfı yoktur. Bir yarı halka olan `R` ve bir değişmeli toplamsal monoid olan `M` için `Module R M` vardır:

```lean
#print Module
```

```text
class Module.{u, v} (R : Type u) (M : Type v) [Semiring R] [AddCommMonoid M] : Type (max u v)
number of parameters: 4
parents:
  Module.toDistribMulAction : DistribMulAction R M
fields:
  SMul.smul : R → M → M
  SemigroupAction.mul_smul : ∀ (x y : R) (b : M), (x * y) • b = x • y • b
  MulAction.one_smul : ∀ (b : M), 1 • b = b
  DistribMulAction.smul_zero : ∀ (a : R), a • 0 = 0
  DistribMulAction.smul_add : ∀ (a : R) (x y : M), a • (x + y) = a • x + a • y
  Module.add_smul : ∀ (r s : R) (x : M), (r + s) • x = r • x + s • x
  Module.zero_smul : ∀ (x : M), 0 • x = 0
constructor:
  Module.mk.{u, v} {R : Type u} {M : Type v} [Semiring R] [AddCommMonoid M] [toDistribMulAction : DistribMulAction R M]
    (add_smul : ∀ (r s : R) (x : M), (r + s) • x = r • x + s • x) (zero_smul : ∀ (x : M), 0 • x = 0) : Module R M
field notation resolution order:
  Module, DistribMulAction, MulAction, SemigroupAction, SMul
```

Sınıf bir cisim ya da bir grup istemez. Aynı sınıf, `ℤ` üzerinde modül olarak değişmeli gruplar gibi bir halka üzerindeki modülleri de, vektör uzaylarını da verir. Bir `K` cismi üzerindeki bir vektör uzayı `[Field K] [AddCommGroup V] [Module K V]` diye yazılır: bir tanımın yerine üç örnek argümanı.

::: proposition prop:cls-module-is-vector-space (Bir cisim üzerindeki modül bir vektör uzayıdır) {lean="none: eight lemmas of Mathlib, not one declaration"}
$K$ bir cisim, $V$ bir toplamsal değişmeli grup olsun ve `Module K V` bir örnek olsun. O zaman `•` skaler çarpmasıyla birlikte $V$, skalerleri @sec:other-fields kısmındaki gibi $K$'den olmak üzere @def:vector-space içindeki sekiz aksiyomu sağlar.
:::

::: proof
Her aksiyom, örnek aramanın `V` için uyguladığı bir Mathlib lemmasıdır:

```lean
section
variable {K V : Type} [Field K] [AddCommGroup V] [Module K V]
example (u v : V) : u + v = v + u := add_comm u v
example (u v w : V) : u + v + w = u + (v + w) := add_assoc u v w
example (v : V) : v + 0 = v := add_zero v
example (v : V) : v + -v = 0 := add_neg_cancel v
example (v : V) : (1 : K) • v = v := one_smul K v
example (a b : K) (v : V) : (a * b) • v = a • b • v := mul_smul a b v
example (a : K) (u v : V) : a • (u + v) = a • u + a • v := smul_add a u v
example (a b : K) (v : V) : (a + b) • v = a • v + b • v := add_smul a b v
end
```

İlk dördü `AddCommGroup V` sınıfından, son dördü `Module K V` sınıfından gelir.
:::

`add_comm` lemması her toplamsal değişmeli magma için, `smul_add` ise dağılmalı bir skaler etkisi olan her tip için ifade edilmiştir. Örnek arama, `AddCommGroup V` sınıfından bu küçük sınıflara giden yolu bulur. İhtiyaç duyduğu en küçük sınıf için bir kez ispatlanan bir lemma, onun altındaki her sınıfa uygulanır. Hiyerarşide çok sayıda küçük sınıf olmasının nedeni budur.

::: check chk:cls-hierarchy
1. `Group.mk` için hangi alanları vermelisiniz?
2. Mathlib'de neden `Module` var da vektör uzayları için bir sınıf yok?
3. `add_comm` lemması bir `AddCommMagma` ister. Lean bir `V` vektör uzayı için bunu nasıl bulur?
:::
