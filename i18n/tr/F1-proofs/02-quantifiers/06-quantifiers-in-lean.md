---
title: Lean'de niceleyiciler
source: content/F1-proofs/02-quantifiers/06-quantifiers-in-lean.md
source_hash: "5a6e390a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:lean kısmında $p \wedge q$ önermesinin ispatı bir ikiliydi, $p \Rightarrow q$ önermesinin ispatı ise $p$'nin bir ispatını $q$'nun bir ispatına çeviren bir makineydi. Niceleyiciler de aynı fikri izler. “Her” önermesinin ispatı, bir nesne alıp onunla ilgili bir ispat döndüren bir makinedir. “Vardır” önermesinin ispatı, bir tanığın ve tanıkla ilgili bir ispatın oluşturduğu bir ikilidir. Bu kısım her ikisini de kısa Lean satırlarıyla gösterir. Daha önceki gibi, satırlar okumak içindir. Lean'in onları kabul ettiğini görmek için web düzenleyicisine yazabilirsiniz.

## “Her” bir fonksiyondur

Lean'de $\forall n \in \mathbb{N}, \; P(n)$ ifadesi `∀ n : ℕ, P n` diye yazılır. Lean, $P(n)$ yerine `P n` yazar, yani boşluk kullanır ve iki nokta üst üste harfin nerede yaşadığını söyler. `∀` simgesini `\forall` ile, `ℕ` simgesini `\N` ile yazarsınız. İşte bir önerme ve ispatı:

```lean
example : ∀ n : ℕ, n + 0 = n := fun n => rfl
```

`fun n => rfl` ispatı bir fonksiyondur. Bir `n` doğal sayısı verildiğinde, `n + 0 = n` önermesinin hesaplama yoluyla ispatı olan `rfl` değerini döndürür. Bu, “her” içeren bir önerme için @sec:for-all-there-exists kısmında anlatılan ispattır: keyfî bir `n` alın ve iddiayı onun için ispatlayın. Lean'de keyfî nesne, fonksiyonun girdisidir. @fig:quant-lean-forall içindeki resim, `∀ n, P n` önermesinin bir `h` ispatını, her sayıyı bir ispata gönderen bir makine olarak gösterir.

::: figure fig:quant-lean-forall {fig=f1-lean-forall width=0.75}
$\forall n, \; P\,n$ önermesinin bir `h` ispatı bir fonksiyondur: her $n$ doğal sayısını $P\,n$ önermesinin bir ispatına gönderir. $\exists n, \; n \cdot n = 49$ önermesinin bir ispatı, bir tanığın, yani 7'nin, ve tanığın işe yaradığını gösteren bir ispatın oluşturduğu ikilidir.
:::

“Her” önermesinin bir ispatını kullanmak için, bir fonksiyonu bir sayıya uyguladığınız gibi onu bir nesneye uygulayın. `h`, `∀ n : ℕ, 0 < n + 1` önermesini ispatlıyorsa, `h 5` ifadesi `0 < 5 + 1` önermesini ispatlar:

```lean
example (h : ∀ n : ℕ, 0 < n + 1) : 0 < 5 + 1 := h 5
```

## “Vardır” bir ikilidir

`∃ n : ℕ, P n` önermesinin ispatı, açılı parantez içinde bir ikilidir: önce tanık, sonra tanığın özelliğe sahip olduğunu gösteren bir ispat.

```lean
example : ∃ n : ℕ, n * n = 49 := ⟨7, rfl⟩
```

Tanık 7'dir ve `rfl`, `7 * 7 = 49` önermesini hesaplama yoluyla ispatlar. “Vardır” önermesinin bir `h` ispatını kullanmak için ikiliyi ayırın. `let ⟨n, hn⟩ := h` satırı tanığa `n` adını, onun ispatına `hn` adını verir. `n` hakkında `hn`'nin söylediğinden başka hiçbir şey bilmezsiniz. İşte @prop:exists-forall-implies-forall-exists önermesi Lean'de, herhangi iki `α` ve `β` tanım kümesi üzerinde iki harfli bir `P` yüklemi için:

```lean
theorem exists_forall_imp {α β : Type} (P : α → β → Prop)
    (h : ∃ y, ∀ x, P x y) : ∀ x, ∃ y, P x y :=
  let ⟨y, hy⟩ := h
  fun x => ⟨y, hy x⟩
```

Bunu sözlerle yazılmış ispat gibi okuyun. `h` ispatından `y` tanığını ve `∀ x, P x y` önermesinin bir `hy` ispatını elde ederiz. Şimdi `∀ x, ∃ y, P x y` önermesini ispatlamalıyız, bu yüzden `x`'in bir fonksiyonunu veririz. Her `x` için bu fonksiyon, `y` tanığı ile `P x y` önermesinin `hy x` ispatından oluşan ikiliyi döndürür. `y` tanığı her `x` için aynıdır. Açılıştaki ana kart budur.

@ex:quant-game-integers örneğindeki oyun da kısa bir satırdır. İspatçı'nın kuralı, yani $-x$ cevabını vermek, ispattaki fonksiyondur ve `by ring`, $x + (-x) = 0$ cebirini kontrol eder:

```lean
example : ∀ x : ℤ, ∃ y : ℤ, x + y = 0 := fun x => ⟨-x, by ring⟩
```

## Değilleme ve push Not

Mathlib, @sec:negating-quantifiers kısmındaki yer değiştirme kuralını `not_forall` ve `not_exists` adları altında içerir:

```lean
example (P : ℕ → Prop) : (¬ ∀ n, P n) ↔ ∃ n, ¬ P n := not_forall

example (P : ℕ → Prop) : (¬ ∃ n, P n) ↔ ∀ n, ¬ P n := not_exists
```

Daha uzun önermeler için Mathlib'in `push Not` adlı bir taktiği vardır. Bu taktik, her niceleyicide yer değiştirme kuralını uygulayarak her `¬` işaretini gidebildiği kadar içeri iter. Mathlib'in eski sürümleri bu taktiğe `push_neg` der. Taktik, hedefi, yani ispatlanması kalan önermeyi değiştiren bir komuttur. `by` sözcüğü bir taktik listesi başlatır. İşte “her doğal sayı 5'ten küçüktür” önermesinin yanlış olduğunun ispatı:

```lean
example : ¬ ∀ n : ℕ, n < 5 := by
  push Not
  exact ⟨5, le_refl 5⟩
```

`push Not` sonrasında hedef `∃ n, 5 ≤ n` olur. `exact` satırı ikiliyi verir: 5 tanığı ve `5 ≤ 5` önermesinin `le_refl 5` ispatı. Aynı biçimde, @ex:quant-game-integers örneğindeki ikinci oyun, her $x$ için $x + y = 0$ olacak şekilde hiçbir $y$ tam sayısının bulunmadığının ispatına dönüşür:

```lean
example : ¬ ∃ y : ℤ, ∀ x : ℤ, x + y = 0 := by
  push Not
  intro y
  exact ⟨1 - y, by omega⟩
```

`push Not` sonrasında hedef `∀ y, ∃ x, x + y ≠ 0` olur. `intro y` taktiği keyfî bir `y` alır. Sonra `exact`, Şüpheci'nin $x = 1 - y$ cevabını verir ve tam sayılar üzerinde doğrusal aritmetik için bir taktik olan `omega`, $(1 - y) + y \ne 0$ ifadesini kontrol eder. Bölüm 3 taktikler hakkında daha fazlasını söyler.

## Tek bir tane

Lean, $\exists! \, x$ ifadesini `∃! x` diye yazar. Bir ispat; bir tanıktan, onun işe yaradığını gösteren bir ispattan ve başka her çözümü tanığa eşit olduğunun ispatına çeviren bir fonksiyondan oluşur:

```lean
example : ∃! x : ℕ, x + 2 = 5 := ⟨3, rfl, fun y hy => by omega⟩
```

Üç parça @def:unique-existence tanımıyla uyuşur: 3 tanığı, `3 + 2 = 5` önermesinin `rfl` ispatı ve `hy : y + 2 = 5` olan her `y` için `omega` ile verilen `y = 3` ispatı.

::: check chk:quant-lean
1. `∀ x : ℤ, ∃ y : ℤ, y > x` önermesini bu kitabın simgeleriyle yazın. Doğru mu?
2. `⟨4, rfl⟩ : ∃ n : ℕ, n + n = 8` ifadesinde tanık nedir?
3. `push Not` sonrasında `¬ ∃ n : ℕ, ∀ m : ℕ, m ≤ n` önermesinin hedefi nedir?
:::
