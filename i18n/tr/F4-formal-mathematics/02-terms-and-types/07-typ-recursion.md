---
title: Özyineleme ve tümevarım
source: content/F4-formal-mathematics/02-terms-and-types/07-typ-recursion.md
source_hash: "a3e41b5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`ℕ` üzerinde, `0` için bir durumla ve `n + 1` için bir durumla tanımlanan fonksiyon bir özyinelemedir: `n + 1` durumu, `n` noktasındaki değeri kullanır. F1, böyle bir tanımın tek bir fonksiyon verdiğini ispatladı (@thm:recursion-theorem). Lean'de bu teorem her tümevarımsal tipin içine, onun özyineleyicisi olarak yerleştirilmiştir. Bu kısım özyineleyiciyi gösterir ve tümevarımı onun içinde bulur.

## Yapısal özyineleme

Faktöriyelin, `ℕ` tipinin her kurucusu için bir durumu vardır.

```lean
def F4.fact : ℕ → ℕ
  | 0 => 1
  | n + 1 => (n + 1) * F4.fact n

#eval F4.fact 4
```

```text
24
```

İkinci durumdaki `F4.fact n` çağrısı `n` üzerindedir. `n`, `n + 1` örüntüsündeki `succ` kurucusunun argümanıdır. Her çağrısı, örüntünün kurucusunun bir argümanı üzerinde olan özyinelemeye **yapısal özyineleme** (structural recursion) denir. Yapısal özyineleme her zaman durur, çünkü her çağrı argümanın ağacında bir kurucu aşağı iner ve ağaç sonludur. @fig:typ-recursor-flow, `F4.fact 4` hesabını izler.

::: figure fig:typ-recursor-flow {fig=f4-typ-recursor-flow width=1.0}
`F4.fact 4` hesabı. Aşağı inerken her adım `n + 1` durumunu kullanır ve `n` noktasındaki değeri ister. Bu, `0` durumu `1` verene kadar sürer. Yukarı çıkarken her adım çarpar: `1`, `1`, `2`, `6`, `24`.
:::

@sec:typ-inductive kısmındaki `BTree.sum` ve `BTree.mirror` fonksiyonları da yapısaldır: her biri, `node` kurucusunun argümanları olan `l` ve `r` alt ağaçları üzerinde kendini çağırır.

## Özyineleyici

Lean, her tümevarımsal tip için bir fonksiyon üretir. Bu fonksiyon özyineleyicidir ve tip üzerindeki her yapısal özyineleme onunla kurulur. `ℕ` için bu fonksiyon `Nat.rec` olur.

```lean
#check @Nat.rec
```

```text
@Nat.rec : {motive : ℕ → Sort u_1} → motive Nat.zero → ((n : ℕ) → motive n → motive n.succ) → (t : ℕ) → motive t
```

::: definition def:typ-recursor (Özyineleyici) {lean="none: Lean makes a recursor for each inductive type, and no one declaration defines the notion"}
Bir $T$ tümevarımsal tipinin **özyineleyici**si (recursor), `motive : T → Sort u` tip ailesini ve her kurucu için bir fonksiyonu alır. Bir kurucunun fonksiyonu, o kurucuyla kurulmuş bir terimdeki motif değerini, kurucunun $T$ içindeki argümanlarındaki değerlerden verir. Özyineleyici, `(t : T) → motive t` bağımlı fonksiyonunu döndürür. Bir kurucuyla kurulmuş terim üzerinde, o kurucu için verilen fonksiyonla hesap yapar.
:::

`ℕ` için özyineleyici, `0` noktasındaki bir `z` değerini ve bir `s` adımını alır. `f 0 = z` ve `f (n + 1) = s n (f n)` olan `f` fonksiyonunu döndürür. Bu iki eşitlik hesapla geçerlidir. Motif `n`'ye bağlı değilse bir `α` tipidir. Bu durumda elimizdeki, adımı `n`'yi de görebilen F1 özyineleme teoremidir.

::: theorem thm:typ-nat-rec (ℕ'nin özyineleyicisi)
`α` bir tip, `z : α` ve `s : ℕ → α → α` olsun. `f = Nat.rec z s` fonksiyonu her `n` için `f 0 = z` ve `f (n + 1) = s n (f n)` eşitliklerini sağlar. Her `n` için `g 0 = z` ve `g (n + 1) = s n (g n)` olan her `g : ℕ → α` fonksiyonu `f`'ye eşittir.
:::

::: proof
İki eşitlik hesapla geçerlidir, bu yüzden `rfl` onları ispatlar. Teklik için, `n` üzerinde tümevarımla her `n` için `g n = f n` olduğunu gösterin. `0` noktasında iki taraf da `z`'dir. `g k = f k` ise `g (k + 1) = s k (g k) = s k (f k) = f (k + 1)` olur. Sonra `funext`, her `n` noktasındaki eşitliği fonksiyonların eşitliğine çevirir.

```lean
theorem F4.nat_rec_unique {α : Type} (z : α) (s : ℕ → α → α)
    (g : ℕ → α) (h0 : g 0 = z) (hs : ∀ n, g (n + 1) = s n (g n)) :
    g = fun n => Nat.rec (motive := fun _ => α) z s n := by
  funext n
  induction n with
  | zero => exact h0
  | succ k ih => exact (hs k).trans (congrArg (s k) ih)
```
:::

::: lean thm:typ-nat-rec
:::

Faktöriyel `Nat.rec 1 (fun n r => (n + 1) * r)` ifadesidir. Lean, `F4.fact` tanımını iki durumdan, araya birkaç adım koyarak özyineleyiciyle kurar. Özyineleyiciyle yapılan bir tanımı söylemek kısadır ama okumak zordur. Eşitlikleri okumak kolaydır. Bu yüzden durumları siz yazarsınız, özyineleyiciyi Lean yazar.

## Tümevarım, Prop içine özyinelemedir

Değerleri önerme olan bir motif alın: `P : ℕ → Prop` için `motive = P`. O zaman `Nat.rec`, `P 0` ispatını ve her `n` için `P n` ispatından `P (n + 1)` ispatına giden bir fonksiyonu alır. Her `n` için bir `P n` ispatı döndürür. Bu, F1, Bölüm 7'deki tümevarım ilkesidir.

```lean
theorem F4.induction (P : ℕ → Prop) (h0 : P 0)
    (hs : ∀ n, P n → P (n + 1)) : ∀ n, P n :=
  fun n => Nat.rec (motive := P) h0 hs n
```

Yani tümevarımla ispat, değerleri ispat olan bir özyinelemedir. F1'deki `induction` taktiği bu terimi kurar: `zero` durumu ilk argümanı, `succ` durumu ise `k` noktasındaki değer olarak `ih` ile adımı verir. Her tümevarımsal tipin kendi tümevarım ilkesi aynı biçimde vardır. `BTree` özyineleyicisi ağaçlar üzerinde bir tümevarımdır. `leaf` için bir durumu, `node` için de her alt ağaç başına bir tane olmak üzere iki hipotezli bir durumu vardır.

## Bir ölçüyle özyineleme

Bir kurucu aşağı inmeyen özyinelemeler de vardır. Öklid algoritması kendini `n % m` üzerinde çağırır. Bu sayı `m`'den küçüktür ama onun bir parçası değildir. Bu durumda Lean bir ölçü ister: her çağrıda azalan bir doğal sayı ve onun azaldığının ispatı.

```lean
def F4.gcd : ℕ → ℕ → ℕ
  | 0, n => n
  | m + 1, n => F4.gcd (n % (m + 1)) (m + 1)
termination_by m _ => m
decreasing_by exact Nat.mod_lt _ (Nat.succ_pos m)

#eval F4.gcd 84 36
```

```text
12
```

`termination_by` satırı ölçüyü, yani ilk argümanı adlandırır. `decreasing_by` satırı, çağrının ilk argümanı olan `n % (m + 1)` sayısının `m + 1`'den küçük olduğunu ispatlar. Lean sonra fonksiyonu ölçü üzerinde bir özyinelemeyle, sonunda bir yapısal özyinelemeyle kurar. Lean'in bulduğu ya da sizin verdiğiniz bir ölçü yoksa Lean tanımı reddeder: Lean'deki her fonksiyon her argümanda durmalıdır, yoksa `False` ispatlayabilir. @exr:typ-ackermann, önce ilkine sonra ikincisine göre sıralanan iki sayılı bir ölçü ister.

::: check chk:typ-recursion
1. `BTree` üzerindeki bir yapısal özyineleme, `BTree.node l a r` kurucusunun hangi argümanları üzerinde kendini çağırabilir?
2. $n \mapsto 2^n$ fonksiyonu için motifi ve `Nat.rec`'in iki argümanını yazın.
3. Lean'deki her fonksiyon neden her argümanda durmalıdır?
:::
