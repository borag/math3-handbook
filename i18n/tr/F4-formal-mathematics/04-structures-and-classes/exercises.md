---
title: Alıştırmalar
source: content/F4-formal-mathematics/04-structures-and-classes/exercises.md
source_hash: "ecc00246"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cls-point-frac {level=1 lean=true}
(a) $\mathbb{R}$'nin kapalı aralıkları için bir `F4.Interval` yapısı tanımlayın: gerçek sayı değerli iki alan, `lo` ve `hi`, ile `lo ≤ hi` ispatı olsun. $[0, 1]$ aralığını kurun. Bir aralığın `hi - lo` uzunluğunu tanımlayın ve bu uzunluğun hiçbir zaman negatif olmadığını ispatlayın.

(b) Pozitif kesirler için bir `F4.PFrac` yapısı tanımlayın: iki doğal sayı `num` ve `den` ile ikisinin de pozitif olduğunun ispatları olsun. $3/4$ kesrini Kısım 4.1'deki üç yolla yazın.
:::

::: exercise exr:cls-add-zero {level=1 lean=true}
Tam sayı koordinatları `x` ve `y` olan düzlem vektörleri için `deriving Repr` içeren bir `F4.IVec` yapısı tanımlayın. Ona `Add` ve `Zero` örnekleri verin ve $(1, 2)$ ile $(3, 4)$ toplamını `#eval` ile hesaplayın. Sonra bütün vektörler için `v + 0 = v` ve `v + w = w + v` önermelerini ispatlayın.
:::

::: exercise exr:cls-synth-five {level=1 lean=true}
`Mul ℤ`, `LinearOrder ℝ`, `CommRing ℤ`, `Fintype Bool` ve `DecidableEq String` için `#synth` çalıştırın. Her örnek için neyi verdiğini söyleyin ve bu kitaptaki, o örneğe ihtiyaç duyan bir taktiğin ya da komutun adını yazın.
:::

::: exercise exr:cls-read-print {level=1}
Aşağıda `#print Monoid` çıktısı var.

```text
class Monoid.{u_2} (M : Type u_2) : Type u_2
number of parameters: 1
parents:
  Monoid.toOne : One M
  Monoid.toMul : Mul M
  Monoid.toSemigroup : Semigroup M
  Monoid.toMulOneClass : MulOneClass M
  Monoid.toNPow : NPow M
fields:
  One.one : M
  Mul.mul : M → M → M
  Semigroup.mul_assoc : ∀ (a b c : M), a * b * c = a * (b * c)
  MulOneClass.one_mul : ∀ (a : M), 1 * a = a
  MulOneClass.mul_one : ∀ (a : M), a * 1 = a
  NPow.npow : ℕ → M → M :=
    npowRecAuto
  Monoid.npow_zero : ∀ (x : M), x ^ 0 = 1 := by
    intros; rfl
  Monoid.npow_succ : ∀ (n : ℕ) (x : M), x ^ (n + 1) = x ^ n * x := by
    intros; rfl
constructor:
  Monoid.mk.{u_2} {M : Type u_2} [toOne : One M] [toMul : Mul M] (mul_assoc : ∀ (a b c : M), a * b * c = a * (b * c))
    (one_mul : ∀ (a : M), 1 * a = a) (mul_one : ∀ (a : M), a * 1 = a) [toNPow : NPow M]
    (npow_zero : ∀ (x : M), x ^ 0 = 1 := by intros; rfl)
    (npow_succ : ∀ (n : ℕ) (x : M), x ^ (n + 1) = x ^ n * x := by intros; rfl) : Monoid M
field notation resolution order:
  Monoid, One, Mul, Semigroup, MulOneClass, NPow, MulOne
```

(a) Hangi alanlar veridir, hangileri ispattır? (b) Hangi alanların varsayılan bir değeri var ve bu değer nedir? (c) Bir `One M` ve bir `Mul M` üzerinden örnek kurarken `Monoid.mk` için hangi argümanları vermeniz gerekir? (d) $x^n$ kuvveti çarpmadan tanımlanabildiği hâlde neden bir alandır?
:::

::: exercise exr:cls-subtype {level=1 lean=true}
$n$ sayısını $2n$ sayısına götüren bir `F4.double : ℕ → {k : ℕ // Even k}` fonksiyonu tanımlayın ve `F4.double 21` değerini hesaplayın. Sonra `def F4.bad : {k : ℕ // Even k} := ⟨3, by decide⟩` tanımının neden reddedildiğini açıklayın.
:::

::: exercise exr:cls-complex {level=2 lean=true}
Gerçek sayı değerli `re` ve `im` alanları olan ve `@[ext]` özniteliğini taşıyan bir `F4.Complex'` yapısı tanımlayın. Ona `Zero`, `One`, `Add`, `Neg` ve `Mul` örnekleri verin; çarpma $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$ olsun. `i` değerini tanımlayın ve `i * i = -1` önermesini ispatlayın.
:::

::: exercise exr:cls-zmod5 {level=2 lean=true}
`F4.Z5` tipini, `val : Fin 5` alanı olan ve `deriving DecidableEq, Fintype` içeren bir yapı olarak tanımlayın. `Fin 5` toplamını `Z5` çarpması yapın; birim `⟨0⟩`, ters `⟨-a.val⟩` olsun. `Group.ofLeftAxioms` ile bir `Group Z5` örneği verin ve üç aksiyomu `decide` ile ispatlayın. `decide` burada neden işe yarar?
:::

::: exercise exr:cls-push-cast {level=2 lean=true}
Her `n : ℕ` için `push_cast` ile ispatlayın:

```lean
example (n : ℕ) : (n : ℝ) * 2 = ((2 * n : ℕ) : ℝ) := sorry
example (n : ℕ) : (((n + 1) ^ 2 : ℕ) : ℝ) = (n : ℝ) ^ 2 + 2 * n + 1 := sorry
```

Sonra aynı yöntemin `((n - 1 : ℕ) : ℝ) = n - 1` için neden başarısız olduğunu söyleyin.
:::

::: exercise exr:cls-decidable-pred {level=2 lean=true}
`F4.IsSmall (n : ℕ) : Prop := n < 10` tanımını yapın. `(List.range 15).filter F4.IsSmall` terimi önce reddedilir. Filtre çalışsın diye `inferInstanceAs` ile bir `DecidablePred F4.IsSmall` örneği verin ve `F4.IsSmall 7` önermesini `decide` ile ispatlayın.
:::

::: exercise exr:cls-coefun {level=2 lean=true}
$x \mapsto ax + b$ dönüşümü için gerçek sayı değerli `a` ve `b` alanları olan bir `F4.Affine` yapısı tanımlayın. `f : F4.Affine` için `f 3` ifadesi anlamlı olsun diye bir `CoeFun` örneği verin ve $a = 2$, $b = 1$ olan dönüşümün $3$'ü $7$'ye götürdüğünü ispatlayın. Zorlamayı `pp.coercions false` ile gösterin.
:::

::: exercise exr:cls-search-fails {level=2 compute=true}
`examples/F4/instances` içindeki arama çözülmüş hedeflerin bir tablosunu tutar ama başarısız hedeflerin tablosunu tutmaz. Bu yüzden `AddCommMonoid ℕ` aramasında `Ring ℕ` hedefini iki kez dener. Başarısız hedeflerin bir tablosunu ekleyin. `AddCommMonoid ℕ` araması şimdi kaç kural dener? Kural tablosunda bir döngü varsa başarısızlık tablosu yanlış bir cevap verebilir mi?
:::

::: exercise exr:cls-monoid-class {level=3 lean=true}
Bir `op` işlemi, bir `e` birimi ve monoidin üç aksiyomu olan bir `F4.MonoidC` sınıfı tanımlayın. `List β` için `List.append` ve boş listeyle bir örnek verin. Sonra örneği olan her tip için birimin tek olduğunu bir kez ispatlayın: her `a` için `op f a = a` ise `f = e`. Lemmayı doğal sayı listelerine uygulayın.
:::

::: exercise exr:cls-module-q2 {level=3 lean=true}
`Module ℚ (Fin 2 → ℚ)` değerini, skaler çarpma `fun i => c * v i` olacak şekilde sınıfın alanlarından kurun. Sonra onu Mathlib'in örneğiyle karşılaştırın: iki değer `rfl` ile eşit mi? Bu, Mathlib'in örneği hakkında size ne söylüyor?
:::

::: exercise exr:cls-diamond {level=3 lean=true}
`ℤ` tipi `Module ℤ ℤ` örneğini iki yolla alır: toplamsal grubundan `AddCommGroup.toIntModule` ile ve halkasından `Semiring.toModule` ile. İkisinin `rfl` ile uyuştuğunu ispatlayın. Sonra her toplamsal grup için, hiçbir hesap yapmadan, uyuşmak zorunda olduklarına dair bir gerekçe bulun.
:::

::: exercise exr:cls-bundled {level=3 lean=true}
`ℝ` üzerindeki iki doğrusal dönüşümün toplamının doğrusal olduğunu iki kez ispatlayın. Paketsiz biçimde, `IsLinearMap ℝ f` ve `IsLinearMap ℝ g` olan `f g : ℝ → ℝ` için `IsLinearMap ℝ (fun x => f x + g x)` önermesini ispatlayın. Paketli biçimde, `f g : ℝ →ₗ[ℝ] ℝ` için toplamı yazın ve `(f + g) x = f x + g x` önermesini ispatlayın. Hangi biçim daha çok iş ister ve iş nereye gitti?
:::

::: exercise exr:cls-forgetful {level=4 lean=true source=affeldt2020}
`AddMonoid` sınıfının, $n \cdot x$ katı için `nsmul : ℕ → M → M` alanı vardır; varsayılan değeri $x$'i kendisine $n$ kez ekler. Mathlib'in bu fonksiyonu neden sınıfın içine koyduğunu, örnek olarak `Module ℕ ℤ` elmasını kullanarak açıklayın. `nsmul_eq_mul` lemmasını ve `Module ℕ ℤ` için tek bir değer olduğu gerçeğini kullanın. Affeldt ve arkadaşlarının makalesi bu örüntüye unutkan kalıtım adını verir.
:::

::: exercise exr:cls-outparam {level=4 lean=true source=avigad2024tpil}
`elems : C → List E` alanı olan bir `F4.Container (C : Type) (E : outParam Type)` sınıfı tanımlayın, elemanları `Char` olan `String` için bir örnek verin ve `F4.Container.elems "abc"` değerini hesaplayın. Sonra `outParam` ifadesini kaldırıp yeniden hesaplayın. Farkı, kendisi de bir `outParam` olan `HAdd` sınıfının üçüncü argümanıyla karşılaştırarak açıklayın.
:::
