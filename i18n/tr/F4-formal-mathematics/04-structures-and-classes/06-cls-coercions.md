---
title: Zorlamalar
source: content/F4-formal-mathematics/04-structures-and-classes/06-cls-coercions.md
source_hash: "50879ee0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kâğıt üzerinde bir doğal sayı aynı zamanda bir gerçek sayıdır ve $\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R} \subseteq \mathbb{C}$ olur. Lean'de bunlar beş ayrı tiptir ve hiçbir terim ikisine birden ait olmaz. Doğal sayı `3 : ℕ` ile gerçek sayı `3 : ℝ` farklı terimlerdir. Bir tipin terimi, başka bir tipin beklendiği yerde kullanılırsa Lean tipler arasına bir fonksiyon koyar. Bu kısım bu fonksiyonları ve onları bir önermenin içinde taşıyan taktikleri gösteriyor.

## Ok

```lean
#check fun (n : ℕ) => (n : ℝ)
set_option pp.coercions false in
#check fun (n : ℕ) => (n : ℝ)
#check @Nat.cast
```

```text
fun n => ↑n : ℕ → ℝ
fun n => n.cast : ℕ → ℝ
@Nat.cast : {R : Type u_1} → [NatCast R] → ℕ → R
```

`(n : ℝ)` tip belirtmesi bir gerçek sayı ister. `n` terimi bir doğal sayıdır, bu yüzden Lean `Nat.cast` koyar ve bunu yukarı ok olarak `↑n` biçiminde yazar. `pp.coercions false` ile Lean fonksiyonu gösterir. `Nat.cast`, `NatCast R` sınıfının izdüşümüdür, bu yüzden `NatCast` örneği olan her tipin `ℕ`'den kendi zorlaması vardır.

::: definition def:cls-coercion (Zorlama) {lean="none: a step of the elaborator, not a declaration"}
$\alpha$ tipinden $\beta$ tipine bir **zorlama** (coercion), $\alpha$ tipinin bir terimi $\beta$ tipinin beklendiği yerde kullanıldığında Lean'in kendiliğinden koyduğu bir $\alpha \to \beta$ fonksiyonudur. Lean onu `Coe α β` ve `NatCast β` gibi sınıflarda örnek arama ile bulur ve `↑` ile gösterir.
:::

Mathlib'in sayıları bu tür zorlamalardan bir zincir oluşturur. `pp.coercions false` ile Lean her birinin adını gösterir:

```lean
set_option pp.coercions false in
#check fun (n : ℕ) => (n : ℤ)
set_option pp.coercions false in
#check fun (z : ℤ) => (z : ℚ)
set_option pp.coercions false in
#check fun (q : ℚ) => (q : ℝ)
set_option pp.coercions false in
#check fun (x : ℝ) => (x : ℂ)
#check fun (n : ℕ) => ((n : ℤ) : ℚ)
```

```text
fun n => n.cast : ℕ → ℤ
fun z => z.cast : ℤ → ℚ
fun q => q.cast : ℚ → ℝ
fun x => Complex.ofReal x : ℝ → ℂ
fun n => ↑↑n : ℕ → ℚ
```

İlk üçü `Nat.cast`, `Int.cast` ve `Rat.cast` fonksiyonlarıdır. Bunlar `NatCast`, `IntCast` ve `RatCast` sınıflarının izdüşümleridir. Son satırda iki ok var: bir doğal sayı önce `ℤ`'ye, sonra `ℚ`'ya gider. `ℕ`'den `ℚ`'ya doğrudan bir zorlama da vardır ve @fig:cls-coercion-arrows iki yolun aynı sonucu verdiğini gösteriyor.

::: figure fig:cls-coercion-arrows {fig=f4-cls-coercion-arrows width=1.0}
Mathlib'in sayı tipleri arasındaki zorlamalar ve her okta Lean'in koyduğu fonksiyon. Üstteki eğri ok `ℕ`'den `ℚ`'ya doğrudan zorlamadır, alttaki ok `ℤ`'den `ℝ`'ye doğrudan zorlamadır. `Int.cast_natCast` lemması birincinin `ℤ` üzerinden giden yola eşit olduğunu, `Rat.cast_intCast` lemması ikincinin `ℚ` üzerinden giden yola eşit olduğunu söyler.
:::

```lean
#check @Int.cast_natCast
#check @Rat.cast_intCast
example (n : ℕ) : ((n : ℤ) : ℝ) = n := Int.cast_natCast n
```

```text
@Int.cast_natCast : ∀ {R : Type u_1} [inst : AddGroupWithOne R] (n : ℕ), ↑↑n = ↑n
@Rat.cast_intCast : ∀ {α : Type u_1} [inst : DivisionRing α] (n : ℤ), ↑↑n = ↑n
```

Bunlar tanım değil, eşitliktir; bu yüzden bir ispat bunları kullanmalıdır. Kâğıt üzerinde bu adımı hiç görmezsiniz, çünkü $\mathbb{N} \subseteq \mathbb{Z}$ iki tarafı aynı sayı yapar.

Genel sınıf `Coe`'dur, `CoeFun` sınıfı ise bir terimin fonksiyon gibi davranmasını sağlar:

```lean
#check @Coe
#check @CoeFun
```

```text
Coe : semiOutParam (Sort u_1) → Sort u_2 → Sort (max (max 1 u_1) u_2)
CoeFun : (α : Sort u_1) → outParam (α → Sort u_2) → Sort (max (max 1 u_1) u_2)
```

`f : ℝ →ₗ[ℝ] ℝ` doğrusal dönüşümü, Kısım 4.2'de gösterildiği gibi, bir yapıdır ama `f 3` ifadesini bir fonksiyondaki gibi yazarsınız. Lean, fonksiyonu yapının içinden çıkaran `DFunLike.coe` zorlamasını koyar:

```lean
set_option pp.coercions false in
#check fun (f : ℝ →ₗ[ℝ] ℝ) => f 3
```

```text
fun f => DFunLike.coe f (OfNat.ofNat 3) : (ℝ →ₗ[ℝ] ℝ) → ℝ
```

Aynı düzenek bir alt tipi kendi temel tipine çevirir: `x : {n : ℕ // Even n}` için `(x : ℕ)` terimi `x.val`'dır.

## Zorlamalar ve işlemler

Doğal sayılar hakkında bir önermenin ispatı, bölmek ya da kök almak için çoğu zaman gerçek sayılara ihtiyaç duyar. O zaman önermedeki her işlem zorlamadan geçmelidir. Toplama geçer:

::: proposition prop:cls-cast-add (Zorlama toplamayı korur) {lean="none: Mathlib's Nat.cast_add"}
$R$, bir toplaması, bir sıfırı ve bir birimi olan ve bunlarla birimli toplamsal bir monoid oluşturan bir tip olsun. Her $m$ ve $n$ doğal sayısı için $R$ içinde $\uparrow(m + n) = \uparrow m + \uparrow n$ olur.
:::

::: proof
Zorlama özyinelemeyle tanımlanır: $\uparrow 0 = 0$ ve $\uparrow(n + 1) = \uparrow n + 1$. $n$ üzerinde tümevarım kullanın. $n = 0$ için iki taraf da $\uparrow m$'dir, çünkü $\uparrow 0 = 0$ ve $0$ toplamanın sağ birimidir. Adım için $\uparrow(m + (n + 1)) = \uparrow((m + n) + 1) = \uparrow(m + n) + 1 = \uparrow m + \uparrow n + 1 = \uparrow m + \uparrow(n + 1)$ olur. Üçüncü adımda hipotez, sonuncu adımda birleşme özelliği kullanılır.
:::

Mathlib bunu `Nat.cast_add` olarak ifade eder:

```lean
#check @Nat.cast_add
example (m n : ℕ) : ((m + n : ℕ) : ℝ) = m + n := Nat.cast_add m n
```

```text
@Nat.cast_add : ∀ {R : Type u_1} [inst : AddMonoidWithOne R] (m n : ℕ), ↑(m + n) = ↑m + ↑n
```

Çarpma, kuvvetler, sıralama ve öbür zorlamalar için de böyle lemmalar vardır. Bunların adını nadiren yazarsınız. `push_cast` taktiği hepsini kullanarak zorlamaları içeriye, değişkenlere doğru iter. `norm_cast` taktiği onları dışarıya taşır ve mümkünse hedefi kapatır. `exact_mod_cast h` ise zorlamalar dışında `h` ile aynı olan bir hedefi kapatır.

```lean
example (m n : ℕ) : ((m + n : ℕ) : ℝ) = m + n := by push_cast; ring
example (a b : ℕ) : ((a * b : ℕ) : ℝ) = (a : ℝ) * b := by norm_cast
example (m n : ℕ) (h : (m : ℝ) < n) : m < n := by exact_mod_cast h
```

Üçüncü örnek yaygın durumdur: `ℝ` içinde ispatlanan bir olgu `ℕ`'ye geri getirilir. Bir doğal sayının zorlaması sıralamayı korur ve bire birdir, bu yüzden `exact_mod_cast` onu iki taraftan da kaldırabilir.

## Çıkarma

Bir işlem zorlamadan geçmez. `ℕ` üzerinde çıkarma sıfırda durur, yani `5 - 7 = 0` olur:

```lean
#eval ((5 - 7 : ℕ) : ℤ)
#eval (5 - 7 : ℤ)
```

```text
0
-2
```

`b - a` ifadesinin zorlaması yalnızca `a ≤ b` iken `↑b - ↑a` olur. Hipotezi verirseniz `push_cast` bu olguyu kullanır:

```lean
example (a b : ℕ) (h : a ≤ b) : ((b - a : ℕ) : ℝ) = b - a := by push_cast [h]; ring
```

Hipotez olmadan zorlama hareket etmez, çünkü önerme yanlış olabilir. $n = 0$ için aşağıdaki önermenin sol tarafı $-1$, sağ tarafı $0$'dır:

```text
example (n : ℕ) : (n - 1 : ℤ) = ((n - 1 : ℕ) : ℤ) := by
  push_cast
```

```text
error: unsolved goals
n : ℕ
⊢ ↑n - 1 = ↑(n - 1)
```

Kalan hedef önermenin kendisidir: `n`'nin zorlaması taşınmış, `n - 1`'in zorlaması olduğu gibi kalmıştır. Zorlama içeren bir hedef kapanmadığında önce doğal sayıların bir çıkarmasına ya da bölmesine bakın.

::: check chk:cls-coercions
1. `n : ℕ` için `((n : ℤ) : ℚ)` ifadesinde Lean hangi fonksiyonu koyar?
2. Bir yapı olan `f` doğrusal dönüşümü için `f 3` neden çalışır?
3. `a b : ℕ` için `((b - a : ℕ) : ℝ) = b - a` ne zaman doğrudur?
:::
