---
title: Lean'de kardinalite
source: content/F1-proofs/10-cardinality/09-cardinality-in-lean.md
source_hash: "e602322f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, Lean ve Mathlib'in bu bölümün sonuçlarını nasıl ifade ettiğini gösterir. @sec:functions-in-lean içindeki gibi, Lean'i çalıştırmadan da okuyabilirsiniz ve metin her satırı açıklar. Bütün kod parçaları Lean 4 ve Mathlib ile kontrol edildi.

## Veri olarak bire bir örten fonksiyonlar

Mathlib, `α` ve `β` tipleri arasındaki bire bir örten bir fonksiyonu `α ≃ β` tipinde bir denklik olarak yazar. Denklik dört şeyden oluşan bir pakettir: `α`'dan `β`'ya bir `toFun` fonksiyonu, geri dönen bir `invFun` fonksiyonu ve bu iki fonksiyonun birbirinin tersi olduğunu söyleyen `left_inv` ile `right_inv` ispatları. Bu, @thm:bijective-iff-inverse teoreminin uygulamada en yararlı biçimidir: iki kümenin eşgüçlü olduğunu göstermek için bir fonksiyon ve onun tersini verirsiniz, sonra iki eşitliği kontrol edersiniz.

İşte @ex:card-even-numbers örneğindeki bire bir örten fonksiyon. Lean'de çift sayılar, elemanları bir sayı ile onun çift olduğunu söyleyen bir ispattan oluşan ikililer olan `{n : ℕ // Even n}` alt tipini oluşturur.

```lean
def evenEquiv : ℕ ≃ {n : ℕ // Even n} where
  toFun n := ⟨2 * n, even_two_mul n⟩
  invFun m := m.1 / 2
  left_inv n := by
    show 2 * n / 2 = n
    omega
  right_inv m := by
    obtain ⟨k, hk⟩ := m.2
    ext
    show 2 * (m.1 / 2) = m.1
    omega

#eval (evenEquiv 7).1                    -- 14
#eval evenEquiv.symm ⟨10, by decide⟩     -- 5
```

`toFun` fonksiyonu `n`'yi, `2 * n` ile $2n$'nin çift olduğunu söyleyen Mathlib ispatı `even_two_mul n`'nin ikilisine gönderir. Ters fonksiyon `invFun`, `m` ikilisinin `m.1` sayısını alır ve yarıya böler. `left_inv` ispatı $2n / 2 = n$ der ve @sec:functions-in-lean içindeki `omega` taktiği bunu ispatlar, çünkü doğal sayılarda 2'ye bölmeyi bilir. `right_inv` ispatı, bir çift $m$ sayısını yarıya bölüp iki katını almanın $m$'yi geri verdiğini göstermelidir. `obtain ⟨k, hk⟩ := m.2` satırı, $m$'nin çift olduğunu söyleyen ispatı, `hk : m.1 = k + k` olan bir $k$'ye açar. `ext` satırı ikililerin eşitliğini sayılarının eşitliğine indirger ve `omega`, `hk` ile bitirir. `evenEquiv.symm`, ters denkliğin adıdır.

Mathlib'de hazır birçok denklik vardır. Örneğin `Equiv.intEquivNat : ℤ ≃ ℕ`, @ex:card-integers örneğindeki gibi tam sayılar ile doğal sayılar arasında bir bire bir örten fonksiyondur.

## Güvercin yuvası ilkesi

Sonlu tipler için Mathlib'de eleman sayısı `Fintype.card α` vardır ve `Fin n`, $n$ elemanlı $\{0, 1, \dots, n - 1\}$ tipidir. Güvercin yuvası ilkesi (@cor:card-pigeonhole), `Fintype.exists_ne_map_eq_of_card_lt` lemmasıdır:

```lean
example (f : Fin 5 → Fin 4) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

Lemma, `Fintype.card (Fin 4) < Fintype.card (Fin 5)` hipotezini ister. `simp` taktiği, `Fintype.card_fin` lemmasıyla iki tarafı 4 ve 5 olarak yeniden yazar ve $4 < 5$'i kontrol eder.

## Sayılabilir kümeler

Mathlib'in `Countable α` ifadesi, `α`'dan `ℕ`'ye bire bir bir fonksiyon olduğunu söyler. Bu, @prop:countable-iff-injection önermesindeki 2. maddedir. Bir `s : Set α` kümesi için ifade `s.Countable`'dır. Mathlib birçok sayılabilir tip bilir ve Lean, $\mathbb{Q}$'nun sayılabilir olduğunun ispatını (@thm:rationals-countable) kendisi bulur:

```lean
example : Countable ℚ := inferInstance

example : Countable (ℕ × ℕ) := by
  rw [countable_iff_exists_injective]
  exact ⟨Nat.pairEquiv, Nat.pairEquiv.injective⟩

example {α : Type} (A B : Set α) (hA : A.Countable) (hB : B.Countable) :
    (A ∪ B).Countable :=
  hA.union hB
```

`inferInstance` sözcüğü, Lean'den olguyu tipler hakkındaki bilinen olgular listesinde aramasını ister. İkinci ispat @prop:card-pairing önermesini izler: `countable_iff_exists_injective`, hedefi “`ℕ`'ye bire bir bir fonksiyon var” hâline getirir ve `Nat.pairEquiv : ℕ × ℕ ≃ ℕ` eşlemesi bir tane verir. Üçüncü ispat, `Set.Countable.union` lemmasıyla @prop:card-union-two önermesidir.

Mathlib'in `Nat.pair` eşlemesi, @sec:countable-sets içindeki Cantor eşlemesi değildir. Izgarayı köşegenlerle değil, kare kabuklarla doldurur: `Nat.pair 3 4` değeri 19, `Nat.unpair 100` değeri `(0, 10)`'dur. İkisi de bire bir örten fonksiyonlardır ve `Nat.unpair_pair` lemması, `Nat.unpair`'in `Nat.pair`'i geri aldığını söyler.

## Köşegen yöntemi ve Cantor teoremi

0 ve 1'lerden oluşan bir dizi, 0 ve 1 için `false` ve `true` kullanılarak `ℕ → Bool` fonksiyonudur ve böyle dizilerin bir listesi `f : ℕ → ℕ → Bool` fonksiyonudur. İşte @thm:cantor-diagonal teoremi:

```lean
theorem diagonal (f : ℕ → ℕ → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨k, hk⟩ := hf (fun n => !f n n)
  have h := congrFun hk k
  simp at h
```

İspat, metindeki ispattır. Bir değillemeyi ispatlamak için `intro hf`, `f`'nin örten olduğunu varsayar ve hedef `False` olur. `fun n => !f n n` dizisi $d$'dir: `!` sembolü `true` ile `false`'u çevirir, bu yüzden $n$. terimi, köşegen elemanı $f(n)_n$'nin çevrilmişidir. `f` örten olduğundan `obtain`, `hk : f k = fun n => !f n n` olan bir `k` verir. `congrFun` lemması, iki tarafı `k`'ya uygulayarak `h : f k k = !f k k` verir. Hiçbir Boolean değer kendi çevrilmişine eşit değildir ve `simp` bu çelişkiyi bulur.

Cantor teoremi (@thm:cantor-power-set), Mathlib'de `Function.cantor_surjective` olarak bulunur. İşte metindeki gibi durum durum, elle yapılmış bir ispat:

```lean
theorem cantor {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf {x | x ∉ f x}
  by_cases h : a ∈ f a
  · have h' : a ∉ f a := by
      rw [ha] at h
      exact h
    exact h' h
  · have h' : a ∈ f a := by
      rw [ha]
      exact h
    exact h h'
```

Satır satır okuyun.

- `obtain ⟨a, ha⟩ := hf {x | x ∉ f x}`, `ha : f a = {x | x ∉ f x}` olan bir $a$ elemanı verir, yani $f(a) = D$.
- `by_cases h : a ∈ f a`, ispatı metindeki iki duruma ayırır. Her durum bir noktayla başlar.
- İlk durumda `rw [ha] at h`, `h : a ∈ f a` ifadesini $a \notin f(a)$ anlamına gelen `a ∈ {x | x ∉ f x}` hâline getirir. Böylece hem $a \in f(a)$ hem de $a \notin f(a)$ elimizde olur ve `exact h' h`, değillemeyi önermeye uygulayarak `False`'u ispatlar.
- İkinci durumda `h`, $a \notin f(a)$ der. O zaman `rw [ha]`, `a ∈ f a` hedefini `h` olan `a ∈ {x | x ∉ f x}` hâline getirir. Yine bir önerme ve onun değillemesi elimizdedir.

Mathlib'in lemmasıyla ispat tek satırdır ve sayılabilir kümelerin liste biçimiyle $\mathcal{P}(\mathbb{N})$'nin sayılamaz olduğunu (@cor:card-power-nat-uncountable) verir:

```lean
example {α : Type} (f : α → Set α) : ¬ Function.Surjective f :=
  Function.cantor_surjective f

example : ¬ Countable (Set ℕ) := by
  intro h
  obtain ⟨f, hf⟩ := (countable_iff_exists_surjective).mp h
  exact Function.cantor_surjective f hf
```

## Schröder-Bernstein teoremi

Mathlib, @thm:schroeder-bernstein teoremini `Function.Embedding.schroeder_bernstein` olarak ispatlar:

```lean
example {α β : Type} (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg
```

Mathlib'in ispatı $C$ kümesini, $C_n$ kümelerinin birleşimi olarak değil, kümeler üzerinde bir dönüşümün sabit noktası olarak bulur. Küme ve bire bir örten fonksiyon aynıdır: $C$ üzerinde $f$, geri kalanda $g$'nin tersi. Mathlib'de ayrıca @sec:continuum-choice içindeki kardinal sayılar `Cardinal` tipi olarak vardır. Orada Cantor teoremi `Cardinal.cantor`'dır ve her $\kappa$ kardinali için $\kappa < 2^\kappa$ der.

::: check chk:card-lean
1. `evenEquiv` içinde `evenEquiv.symm ⟨10, by decide⟩` değeri nedir ve tanımın hangi satırı onu hesaplar?
2. `diagonal` ispatında, `fun n => !f n n` dizisinin `n` terimi, metindeki gösterimle nedir?
3. `cantor` ispatında `intro hf` satırından sonra hangi hedef kalır?
:::
