---
title: Ad alanları ve nokta gösterimi
source: content/F4-formal-mathematics/05-mathlib-layout/04-mlib-namespaces.md
source_hash: "e25876b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib'in tam adları uzundur: `LinearMap.finrank_range_add_finrank_ker`, `Nat.Prime.two_le`. Böyle bir adın ilk parçaları bildirimin neyle ilgili olduğunu söyler. Lean'de bu parçaları yazmadan bırakmanızı sağlayan üç araç vardır: ad alanları, `open` komutu ve nokta gösterimi.

## Ad alanları

::: definition def:mlib-namespace (Ad alanı) {lean="none: a part of the names of Lean, not a declaration"}
Adların bir önekine **ad alanı** (namespace) denir. `namespace N` ile `end N` arasında bir `x` bildirimi `N.x` tam adını alır ve `N.y` biçimindeki adlar `y` diye yazılabilir.
:::

Ad alanları iç içe olabilir: `Nat.Prime.two_le`, `Nat` ad alanının içindeki `Nat.Prime` ad alanında bulunan `two_le` bildirimidir. Noktalı bir ad, ad alanının dışında da bildirilebilir: `theorem Nat.foo`, `Nat` içinde `foo` bildirir. Bu kitap kendi bildirimlerini `F4` ad alanına koyar, böylece bu bildirimler Mathlib'in adlarıyla çakışmaz.

```lean
namespace F4

/-- Twice a natural number. -/
def double (n : ℕ) : ℕ := 2 * n

theorem double_add (m n : ℕ) : double (m + n) = double m + double n := by
  unfold double
  ring

#check double_add

end F4

#check F4.double_add
```

```text
F4.double_add (m n : ℕ) : double (m + n) = double m + double n
F4.double_add (m n : ℕ) : F4.double (m + n) = F4.double m + F4.double n
```

Ad alanının içinde Lean `double` diye yazdırır ve `double_add` adını kabul eder. Dışında tam adlar gerekir. Bir ad alanının içindeki ad, dışındaki bir adı gizleyebilir. Mathlib'de her ön sıralama için `lt_irrefl` vardır ve `F4` içinde bildirilen bir `lt_irrefl`, `F4` içinde onu gizler. `_root_` öneki dıştakini adlandırır:

```lean
namespace F4

theorem lt_irrefl (n : ℕ) : ¬ n < n := Nat.lt_irrefl n

#check lt_irrefl
#check _root_.lt_irrefl

end F4
```

```text
F4.lt_irrefl (n : ℕ) : ¬n < n
_root_.lt_irrefl.{u_1} {α : Type u_1} [Preorder α] (a : α) : ¬a < a
```

## Bir ad alanını açmak

`open N` komutu, `section` bloğunun ya da dosyanın sonuna kadar `N` içindeki adları önek olmadan yazmanızı sağlar. `open N in` biçimi yalnızca bir sonraki komutta etkilidir ve `open N (x y)` yalnızca `x` ve `y` adlarını açar. Bir ad alanı, yalnızca açıkken etkili olan gösterimler ve tip sınıfı örnekleri de içerebilir. Bunlara *scoped* denir. `Real.pi` için `π` sembolü `Real` içinde scoped gösterimdir ve `open scoped Real` adları açmadan gösterimi etkinleştirir.

```lean
open F4 in
#check double_add

open Nat (succ_le_iff) in
#check succ_le_iff

open scoped Real in
#check π
```

```text
F4.double_add (m n : ℕ) : double (m + n) = double m + double n
Nat.succ_le_iff {m n : ℕ} : m.succ ≤ n ↔ m < n
π : ℝ
```

Mathlib'deki birçok dosyanın başlarında bir `open` komutu vardır. Örneğin rank-sıfırlık teoreminin dosyasında `open Cardinal Submodule Module Function` bulunur. Kendi dosyalarınızda az sayıda ad alanı açın. Açılan iki ad alanı aynı kısa adı taşıyabilir ve o zaman kısa ad belirsiz olur.

## `section` blokları ve değişkenler

`end` ile biten bir `section`, içindeki komutların etkisini sınırlar: `open`, `variable` ve seçenekler `end`'e kadar etkilidir. `variable` komutu, argümanları `section` bloğunun bütün teoremleri için bir kez bildirir. Bir teorem, önermesinin ya da ispatının kullandığı değişkenleri argüman olarak alır. Sıra ve parantezler aynı kalır.

```lean
section

variable {α : Type*} [LinearOrder α] (a b : α)

theorem F4.max_comm' : max a b = max b a := max_comm a b

end

#check F4.max_comm'
```

```text
F4.max_comm'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : max a b = max b a
```

Mathlib hemen her dosyada `variable` kullanır, bu yüzden bir teoremin kaynak satırı önermesinin bir kısmını gizler. Hepsini görmek için `#check` kullanın.

## Nokta gösterimi

::: definition def:mlib-dot-notation (Nokta gösterimi) {lean="none: a rule of the elaborator, not a declaration"}
`e` bir terim olsun ve tipi, açıldıktan sonra, bir `C` sabiti için `C a₁ a₂ ... aₖ` biçiminde olsun. O zaman `e.f`, `C.f` anlamına gelir. Burada `e`, `C.f`'nin tipinin başı `C` olan ilk açık argümanı olarak verilir. Buna *nokta gösterimi* denir.
:::

`a < b` önermesinin bir `h` ispatının tipi `LT.lt a b` olduğundan `h.le`, `LT.lt.le h` demektir ve `h.trans h'`, `LT.lt.trans h h'` demektir. Bir `f : V →ₗ[ℝ] W` doğrusal dönüşümünün tipi `LinearMap (RingHom.id ℝ) V W` olduğundan `f.ker`, `LinearMap.ker f` demektir. @fig:mlib-dot-notation iki adımı gösteriyor.

::: figure fig:mlib-dot-notation {fig=f4-mlib-dot-notation width=0.9}
Lean'in nokta gösterimini okuyuşu. Noktadan önceki terimin tipinin başını alır, noktadan sonraki adı ekler ve terimi argüman olarak yerleştirir. Aşağıda `rfl` ile biten örnekler iki sonucu da kontrol eder.
:::

```lean
section

variable (a b c : ℕ) (h : a < b) (h' : b < c)

#check h.le
#check h.trans h'
example : h.trans h' = LT.lt.trans h h' := rfl

end

section

variable {V W : Type} [AddCommGroup V] [Module ℝ V] [AddCommGroup W] [Module ℝ W]
variable (f : V →ₗ[ℝ] W)

#check f.ker
example : f.ker = LinearMap.ker f := rfl

end
```

```text
LT.lt.le h : a ≤ b
LT.lt.trans h h' : a < c
f.ker : Submodule ℝ V
```

Lean `h.le` terimini ayrıntılandırılmış biçimiyle `LT.lt.le h` diye yazdırır, ama `f.ker` terimini yine noktalı yazdırır. Lean'in yazdırıcısı bazı terimlerde nokta gösterimini kullanır, bazılarında kullanmaz. İki biçim aynı anlama gelir. `rfl` ispatları gösterimin anlamı gereği geçerlidir: iki taraf aynı terimdir. Mathlib'de `LT.lt.le`, `le_of_lt` için bir takma addır ve `Mathlib/Order/Basic.lean` dosyasında şu satırla bildirilir:

```text
@[to_dual self] alias LT.lt.le := le_of_lt
```

Böylece `h.le` ve `le_of_lt h` aynı ispattır.

::: proposition prop:mlib-dot-notation (`h.le`, `le_of_lt h` terimidir)
`a b` bir ön sıralamanın elemanları ve `h : a < b` olsun. O zaman `h.le`, `le_of_lt h` terimidir.
:::

::: proof
@def:mlib-dot-notation gereğince `h`'nin tipi `LT.lt a b` olup başı `LT.lt` olduğundan `h.le`, `LT.lt.le h` demektir. Takma ad, aynı bildirimin ikinci bir adıdır: `LT.lt.le`, `le_of_lt` olarak açılır. Böylece `h.le`, `le_of_lt h` olarak açılır.
:::

```lean
example {α : Type*} [Preorder α] {a b : α} (h : a < b) : h.le = le_of_lt h := rfl
```

Burada `rfl`, ispat ilgisizliği gereğince (@prop:typ-proof-irrelevance) `a ≤ b` önermesinin herhangi iki ispatı için de geçerli olurdu. Bu yüzden örnek, önermenin söylediğinden daha azını kontrol eder. Yukarıdaki `LT.lt.le h` çıktısı ilk adımı gösterir. Bu biçimdeki takma adlar, nokta gösteriminin sıralamaya ilişkin genel lemmalarla çalışmasını sağlar. `h : a ≤ b` ispatının tipi `LE.le a b` olduğundan `h.trans_lt h'`, `lt_of_le_of_lt` için bir takma ad olan `LE.le.trans_lt h h'` demektir. Ad, `h`'nin tipini size söyler ve `h`'den sonra gelen bir nokta, genel adı aramaktan sizi kurtarır.

```lean
example (a b c : ℝ) (h : a ≤ b) (h' : b < c) : a < c := h.trans_lt h'
example (a b c : ℝ) (h : a ≤ b) (h' : b < c) : a < c := lt_of_le_of_lt h h'
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := hp.two_le
example (n : ℕ) : n.succ ≤ n + 1 := le_refl n.succ
```

Son iki satır, nokta gösterimini ispat olmayan terimlerde gösterir. `p`'nin tipi `ℕ` yani `Nat` olduğundan `p.Prime`, `Nat.Prime p` demektir. `hp`'nin tipi `Nat.Prime p` olduğundan `hp.two_le`, `Nat.Prime.two_le hp` demektir.

::: check chk:mlib-namespaces
1. `F4` ad alanının içinde `double` adı ne anlama gelir ve aynı adı dışında nasıl yazarsınız?
2. `hf : Function.Injective f` olsun. `hf.comp hg` neyin yerine geçer?
3. `h.trans h'` için neden `lt_trans` adına gerek yoktur?
:::
