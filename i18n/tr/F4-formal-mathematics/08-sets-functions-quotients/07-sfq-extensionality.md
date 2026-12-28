---
title: Genişleme
source: content/F4-formal-mathematics/08-sets-functions-quotients/07-sfq-extensionality.md
source_hash: "9eccde2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de her noktada aynı değerleri alan iki fonksiyon eşittir (@prop:fun-equal-functions) ve birbirini gerektiren iki önerme denktir. Tip teorisinde bu iki olgudan hiçbiri kendiliğinden gelmez: iki terim, aynı terime indirgendiklerinde hesaplamayla eşittir ve aynı değerleri alan iki fonksiyon farklı terimler olabilir. Bu kısım aradaki boşluğu kapatan iki ilkeyi ve Lean'in bunlara neden sahip olduğunu gösterir.

## Fonksiyon genişlemesi

`fun x : ℕ => 0 + x` ve `fun x => x` terimleri her sayıda aynı değeri alır. Ama hesaplamayla eşit değildirler. @sec:typ-defeq kısmında gösterildiği gibi, `ℕ` üzerindeki toplama ikinci argümanı üzerinden özyineleme yapar. Bu yüzden `x` bir değişkense `0 + x` indirgenmez:

```text
example : (fun x : ℕ => 0 + x) = (fun x => x) := rfl
```

```text
error: Type mismatch
  rfl
has type
  ?m.11 = ?m.11
but is expected to have type
  (fun x => 0 + x) = fun x => x
```

::: definition def:sfq-funext (Fonksiyon genişlemesi) {lean="none: the theorem funext of Lean core, printed below"}
Her `x : α` için `f x = g x` olduğunda `f g : (x : α) → β x` fonksiyonlarının eşit olduğunu söyleyen ilkeye **fonksiyon genişlemesi** (function extensionality) denir.
:::

Lean'de bu ilke `funext` teoremidir ve `funext x` taktiği onu uygular:

```lean
example : (fun x : ℕ => 0 + x) = (fun x => x) := by
  funext x
  simp
```

`funext x` taktiğinden sonra hedef, tek bir `x` için `0 + x = x` olur ve `simp` bunu `zero_add` lemmasıyla ispatlar. @fig:sfq-funext iki terimi ve değerlerini gösteriyor.

::: figure fig:sfq-funext {fig=f4-sfq-funext width=1.0}
İki terim ve tek bir fonksiyon. `fun x => 0 + x` ve `fun x => x` terimleri farklıdır ve `rfl` bunların eşit olduğunu ispatlamaz. Değer tabloları her sayıda aynıdır ve `funext` terimlerin eşit olduğu sonucunu çıkarır.
:::

Birçok tip teorisinde fonksiyon genişlemesi bir aksiyomdur. Lean'de bir teoremdir ve ispatı Kısım 8.6'daki bölüm tiplerini kullanır:

```lean
#print funext
```

```text
theorem funext.{u, v} : ∀ {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}, (∀ (x : α), f x = g x) → f = g :=
fun {α} {β} {f g} h =>
  let eqv := fun f g => ∀ (x : α), f x = g x;
  let extfunApp := fun f x => f.liftOn (fun f => f x) fun x_1 x_2 h => h x;
  congrArg extfunApp (Quot.sound h)
```

::: proposition prop:sfq-funext-from-quot (Bölüm tiplerinden fonksiyon genişlemesi)
`Quot.sound` ve `Quot.lift` için hesaplama kuralı, fonksiyon genişlemesini ispatlar.
:::

::: proof
`f` ve `g` her noktada aynı değeri alsın. Fonksiyonlar tipi üzerinde “her noktada aynı değeri alır” bağıntısı `r` olsun ve `Quot r` bölüm tipini kurun. `app : Quot r → (x : α) → β x` fonksiyonunu `app q x = Quot.lift (fun h => h x) _ q` ile tanımlayın. Yükseltmeye izin vardır, çünkü bağıntılı fonksiyonlar `x` noktasında aynı değeri alır. Hesaplama kuralına göre `app (Quot.mk r f) = fun x => f x` olur ve Lean bu terimle `f`'yi hesaplamayla eşit sayar (η kuralı). Aynı biçimde `app (Quot.mk r g)` terimi `g`'dir. `f` ve `g` bağıntılı olduğundan `Quot.sound`, `Quot.mk r f = Quot.mk r g` eşitliğini verir. Bu eşitliğin iki tarafına `app` uygulamak `f = g` sonucunu verir.
:::

::: lean prop:sfq-funext-from-quot
:::

İspat `Quot.sound` kullanır ve başka hiçbir aksiyom kullanmaz. Bu yüzden `funext` kullanan bir teoremin `#print axioms` çıktısında, Kısım 8.6'daki `F4.lift_unique` örneğinde olduğu gibi, `Quot.sound` yer alır. @exr:sfq-funext alıştırmasında bu ispat Lean'de istenir.

## Önerme genişlemesi

İkinci ilke önermelerle ilgilidir.

::: definition def:sfq-propext (Önerme genişlemesi) {lean="none: the axiom propext of Lean core, checked by #check in Section 3.7"}
`a ↔ b` olan `a b : Prop` önermelerinin eşit olduğunu, yani `a = b` olduğunu söyleyen ilkeye **önerme genişlemesi** (propositional extensionality) denir.
:::

Lean'de bu ilke `propext` aksiyomudur ve Kısım 3.7'deki üç aksiyomun ilkidir. Bu aksiyomla bir denklik, her bağlamda bir önermenin yerine başkasını koyabilir:

```lean
theorem F4.and_true' (p : Prop) : (p ∧ True) = p :=
  propext ⟨fun h => h.1, fun h => ⟨h, trivial⟩⟩
```

`rw` taktiği bir denklikle yeniden yazarken `propext` kullanır. Aşağıdaki örnekte `not_lt`, `¬ a < b ↔ b ≤ a` önermesidir:

```lean
theorem F4.rw_iff (a b : ℕ) (h : b ≤ a) : ¬ a < b := by
  rw [not_lt]
  exact h

#print axioms F4.rw_iff
```

```text
'F4.rw_iff' depends on axioms: [propext]
```

Kısım 8.1'deki `Set.ext` ispatı her iki ilkeyi de kullandı. Elemanları aynı olan iki kümenin yüklemleri her `x` için `↔` anlamında uyuşur. `propext` her `↔` işaretini `=` işaretine çevirir ve `funext` her noktadaki eşitlikleri yüklemlerin bir eşitliğine çevirir. `Set` tek alanlı bir yapı olduğundan iki küme eşittir. `#print axioms Set.ext` çıktısında listelenen aksiyomlar bu ikisidir.

## İlkeler neden bedava değildir

Bölüm 2'deki aksiyomsuz tip teorisinde fonksiyon genişlemesi ispatlanamaz. Aynısı Martin-Löf'ün içlemsel (intensional) tip teorisi için de geçerlidir [@martinlof1984]. Bu teorinin, aynı değerleri alan iki fonksiyonun eşit olmadığı modelleri vardır. Bu yüzden her ispat asistanı bir seçim yapmak zorundadır. Lean çekirdeğe `Quot.sound` ile bölüm tiplerini ekler ve fonksiyon genişlemesi bundan çıkar. Başka sistemler fonksiyon genişlemesini bir aksiyom olarak ekler ya da onun başka nedenlerle bir teorem olduğu bir teori alır.

Bedeli, hesaplamanın kaybıdır. `Quot.sound` ya da `propext` kullanan bir eşitlik ispatı `rfl`'ye indirgenmez. Bu yüzden nadir durumlarda `decide` ve `#reduce`, böyle bir ispatta durur. Matematik için bu bedel küçüktür ve Mathlib her iki ilkeyi her yerde kullanır. Örneğin `Equiv.ext`, iki paketli eşlemenin eşit olduğunu değerlerinden ispatlar: dönüşümler için `funext`, ispatlar için de ispat ilgisizliği kullanılır.

::: check chk:sfq-extensionality
1. `rfl` neden `(fun x : ℕ => x + 0) = (fun x => x)` eşitliğini ispatlar ama `(fun x : ℕ => 0 + x) = (fun x => x)` eşitliğini ispatlamaz?
2. İspatı `funext` kullanan ve başka aksiyom kullanmayan bir teorem için `#print axioms` hangi aksiyomu listeler?
3. `Set.ext` ispatı `propext` ilkesini nasıl kullanır?
:::
