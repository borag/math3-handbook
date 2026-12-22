---
title: Lean'de sayı sistemleri
source: content/F1-proofs/11-n-to-q/07-numbers-in-lean.md
source_hash: "8bafad73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda Lean'de doğal sayıların bir kopyasını kuracak, üzerinde özyinelemeyle toplamayı tanımlayacak ve @sec:nat-arithmetic içindeki iki kuralı ispatlayacağız. Sonra Mathlib'in rasyonel sayıları nasıl sakladığını göstereceğiz ve @prop:rationals-gap içindeki boşluğu ifade edip ispatlayacağız. @sec:cardinality-in-lean içinde olduğu gibi, kısmı Lean çalıştırmadan da okuyabilirsiniz. Bütün kod parçaları Lean 4 ve Mathlib ile kontrol edildi.

## Tümevarımsal tip olarak bir Peano sistemi

Lean'in kendi doğal sayıları vardır: @sec:induction-in-lean içindeki `ℕ` tipi. Aksiyomları iş başında görmek için bu tipin bir kopyasını yeni bir adla yapıyoruz ve Lean'in `ℕ` hakkında bildiği hiçbir şeyi kullanmıyoruz:

```lean
inductive MyNat where
  | zero : MyNat
  | succ (n : MyNat) : MyNat
  deriving Repr
```

`inductive` sözcüğü, `MyNat` elemanlarının tam olarak şu iki satırın kurduğu elemanlar olduğunu söyler: `zero` ve her `n` elemanı için `succ n`. Yani elemanlar `zero`, `succ zero`, `succ (succ zero)` ve böyle devam eder. `deriving Repr` satırı Lean'in elemanları yazdırmasını sağlar.

Başlangıcı `zero`, adımı `succ` olan `MyNat` tipi bir Peano sistemidir (@def:peano-system) ve Lean tanımdan üç aksiyomu ispatlar. İki farklı kurucu farklı elemanlar verir, bu yüzden `succ n ≠ zero`: bu 2. aksiyomdur. Her kurucu birebirdir ve Lean bu lemmayı `MyNat.succ.inj` diye adlandırır: bu 1. aksiyomdur. Lean ayrıca, `induction` taktiğinin kullandığı `MyNat.rec` tümevarım ilkesini üretir: bu 3. aksiyomdur. Lean'de aksiyomlar varsayılmaz. Tipin tanımıyla birlikte gelirler.

## Özyinelemeyle tanımlar

Özyineleme teoremi (@thm:recursion-theorem) de Lean'e yerleşiktir. `MyNat` üzerinde bir fonksiyon, `zero` için bir satırla ve `succ n` için, `n` noktasındaki değeri kullanan bir satırla tanımlanabilir. İşte @eq:nq-add içindeki iki kuralla toplama:

```lean
namespace MyNat

def add : MyNat → MyNat → MyNat
  | m, zero => m
  | m, succ n => succ (add m n)

def toNat : MyNat → Nat
  | zero => 0
  | succ n => toNat n + 1

#eval add (succ (succ zero)) (succ zero)
-- MyNat.succ (MyNat.succ (MyNat.succ (MyNat.zero)))
#eval toNat (add (succ (succ zero)) (succ zero))   -- 3
```

`namespace MyNat` satırı sonraki adları `MyNat` altına koyar. Böylece `add`, tam adı `MyNat.add` olan bir ad olur ve Lean'in kendi toplamasıyla çakışmaz. `toNat` fonksiyonu `MyNat` elemanını olağan bir sayıya çevirir, böylece sonucu okuyabiliriz: $2 + 1 = 3$. Lean her özyinelemeli çağrının daha küçük bir argümanla yapıldığını kontrol eder, burada `succ n` yerine `n`. Sonra iki satırı, özyineleme teoreminin rolünü oynayan `MyNat.rec` kullanımına çevirir.

## Tümevarımla ispatlar

@eq:nq-add içindeki kurallar tanım gereği geçerlidir, bu yüzden Lean onları, iki tarafın aynı şeye hesaplandığını kontrol eden `rfl` ile ispatlar. @lem:nq-add-left ve @prop:nat-add-comm içindeki kurallar tümevarım ister:

```lean
theorem add_zero (m : MyNat) : add m zero = m := rfl

theorem add_succ (m n : MyNat) : add m (succ n) = succ (add m n) := rfl

theorem zero_add (n : MyNat) : add zero n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih]

theorem succ_add (m n : MyNat) : add (succ m) n = succ (add m n) := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih, add_succ]

theorem add_comm (m n : MyNat) : add m n = add n m := by
  induction n with
  | zero => rw [add_zero, zero_add]
  | succ k ih => rw [add_succ, succ_add, ih]
```

Her ispat metindeki ispattır. `induction n with` taktiği hedefi `zero` başlangıç adımına ve `succ k` adımına böler. Burada `ih`, `k` için tümevarım hipotezidir. `rw` taktiği hedefi bir denklemle soldan sağa yeniden yazar. `zero_add` içinde adımın hedefi `add zero (succ k) = succ k` olur. `add_succ` ile yeniden yazmak onu `succ (add zero k) = succ k` yapar, `ih : add zero k = k` ile yeniden yazmak da `succ k = succ k` yapar ve `rw` bunu kendi başına kapatır. `add_comm` içinde adım, @prop:nat-add-comm ispatının sırasıyla @eq:nq-add, @lem:nq-add-left lemmasının 2. maddesi ve tümevarım hipotezini kullanır.

Çarpma da aynı biçimde, @eq:nq-mul içindeki kurallarla gelir:

```lean
def mul : MyNat → MyNat → MyNat
  | _, zero => zero
  | m, succ n => add (mul m n) m

theorem zero_mul (n : MyNat) : mul zero n = zero := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul zero k) zero = zero
    rw [ih]
    rfl

end MyNat
```

`show` satırı hedefi `mul` tanımının verdiği biçimde yazar, böylece `ih` ile yeniden yazma `mul zero k` ifadesini bulabilir. Alıştırmalar birleşme özelliği, $s(m) \cdot n = mn + n$ kuralı ve sadeleştirme ile devam eder. Doğal Sayı Oyunu (Natural Number Game), @sec:nat-arithmetic içindeki bütün kuralları bu yolla, her seferinde bir seviye olarak ispatlar [@buzzard2023].

## Mathlib'de rasyonel sayılar

Mathlib `ℚ` kümesini bir bölüm kümesi olarak kurmaz. Onun yerine @prop:nq-lowest-terms sonucunu kullanır: bir rasyonel sayı; `num : ℤ` payı, `den : ℕ` paydası, `den ≠ 0` olduğunun ispatı ve `num` ile `den` değerlerinin ortak çarpanı olmadığının ispatı olan bir yapıdır. @def:rat-pair içindeki ikili sınıflarının her birinin tek bir böyle temsilcisi vardır, bu yüzden iki tanım aynı sayıları verir. İndirgenmiş biçim eşitliği test etmeyi kolaylaştırır: iki rasyonel sayının payları ve paydaları eşitse sayılar eşittir. Bedeli, her işlemin sonucunu sadeleştirmesi gerektiğidir:

```lean
#eval (1 : ℚ) / 3 + 1 / 6      -- 1 / 2
#eval ((6 : ℚ) / 8).num        -- 3
#eval ((6 : ℚ) / 8).den        -- 4

example : (2 : ℚ) / 4 = 1 / 2 := by norm_num
```

`norm_num` taktiği sayı terimleriyle hesap yapar ve denklemi ispatlar. Mathlib gerçek sayıları ise gerçekten bir bölüm kümesi olarak kurar: gerçek sayı, @sec:reals-preview içindeki gibi, rasyonel sayıların Cauchy dizilerinin bir sınıfıdır.

## Lean'de boşluk

İşte @prop:rationals-gap Lean'de. `IsLUB S b` ifadesi, `b` sayısının `S` kümesinin en küçük üst sınırı olduğunu söyler. İlk teorem, Mathlib'in `irrational_sqrt_two` sonucundan alınan @thm:no-rational-square-two teoremidir.

```lean
theorem no_rat_sq_two (q : ℚ) : q * q ≠ 2 := by
  intro h
  apply irrational_sqrt_two
  refine ⟨|q|, ?_⟩
  have h2 : (q : ℝ) * q = 2 := by exact_mod_cast h
  rw [Rat.cast_abs, ← Real.sqrt_mul_self_eq_abs, h2]

theorem rationals_gap : ¬ ∃ b : ℚ, IsLUB {q : ℚ | q * q < 2} b := by
  rintro ⟨b, hub, hlub⟩
  have h1 : (1 : ℚ) ≤ b := hub (show (1 : ℚ) * 1 < 2 by norm_num)
  have hb : 0 < b := by linarith
  rcases lt_trichotomy (b * b) 2 with h | h | h
  · -- b is in the set, and 4b/(b^2+2) is a larger element
    have hd : 0 < b * b + 2 := by positivity
    have hp : 4 * b / (b * b + 2) * (4 * b / (b * b + 2)) < 2 := by
      rw [div_mul_div_comm, div_lt_iff₀ (by positivity)]
      nlinarith [mul_pos (sub_pos.mpr h) (sub_pos.mpr h)]
    have hle := hub hp
    rw [div_le_iff₀ hd] at hle
    nlinarith [mul_pos hb (sub_pos.mpr h)]
  · exact no_rat_sq_two b h
  · -- (b^2+2)/(2b) is a smaller upper bound
    have hc0 : 0 < (b * b + 2) / (2 * b) := by positivity
    have hc2 : 2 < (b * b + 2) / (2 * b) * ((b * b + 2) / (2 * b)) := by
      rw [div_mul_div_comm, lt_div_iff₀ (by positivity)]
      nlinarith [mul_pos (sub_pos.mpr h) (sub_pos.mpr h)]
    have hc : (b * b + 2) / (2 * b) ∈ upperBounds {q : ℚ | q * q < 2} := by
      intro q hq
      simp only [Set.mem_ofPred_eq] at hq
      by_contra hqc
      push Not at hqc
      have := mul_lt_mul'' hqc hqc hc0.le hc0.le
      linarith
    have hbc := hlub hc
    rw [le_div_iff₀ (by positivity)] at hbc
    nlinarith
```

`no_rat_sq_two` ispatı, $q^2 = 2$ olan bir rasyonel $q$ sayısını, $\sqrt2 = \lvert q \rvert$ sayısının rasyonel olduğu önermesine çevirir ve Mathlib bunu çürütür. `rationals_gap` ispatı metindeki ispatı izler. Bir en küçük üst sınır `b` varsayar. `hub`, `b` sayısının bir üst sınır olduğunu, `hlub` ise onun en küçük üst sınır olduğunu söyler. $1$ kümede olduğu için $b \geq 1 > 0$ olur. `rcases lt_trichotomy` taktiği $b^2 < 2$, $b^2 = 2$ ve $b^2 > 2$ olmak üzere üç duruma ayırır.

- $b^2 < 2$ ise 2. maddedeki $\frac{4b}{b^2 + 2}$ sayısı kümededir, bu yüzden en çok $b$'dir ve `nlinarith`, $b^2 < 2$ ile çelişkiyi bulur.
- $b^2 = 2$ durumunu `no_rat_sq_two` dışlar.
- $b^2 > 2$ ise 3. maddedeki $c = N(b) = \frac{b^2 + 2}{2b}$ sayısı bir üst sınırdır, bu yüzden `hlub` ile $b \leq c$ olur ve `nlinarith`, $c < b$ ile çelişkiyi bulur.

`positivity`, `linarith` ve `nlinarith` taktikleri cebir adımlarını ispatlar: `positivity` bir ifadenin pozitif olduğunu gösterir, `linarith` doğrusal eşitsizlikleri birleştirir, `nlinarith` ise ayrıca hipotezleri birbiriyle de çarpar. `div_lt_iff₀` lemması ve akrabaları paydaları yok eder. Metnin @eq:nq-newton ile elle yaptığı işi taktikler arayarak yapar.

::: check chk:nq-lean
1. `MyNat.succ.inj` lemması üç Peano aksiyomundan hangisini ifade eder?
2. `succ_add` ispatında, `succ k` adımında ilk yeniden yazmadan önce hedef nedir?
3. `#eval ((10 : ℚ) / (-4)).den` ne yazdırır ve neden $-4$ değildir?
:::
