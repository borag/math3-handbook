---
title: "Tümevarımsal aileler ve yapılar"
source: content/F7-type-theory/08-inductive-types/06-indt-families.md
source_hash: "935e06fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektör uzunluğunu tipinde taşır: `Vec α 3`, uzunluğu 3 olan listelerin tipidir ve `cons`, `Vec α n` içindeki bir vektörü `Vec α (n + 1)` içindeki bir vektöre götürür. Bütün `n` değerleri için `Vec α n` tipleri, uzunluk bir indis olarak kullanılarak tek seferde bildirilir.

::: definition def:indt-family (Tümevarımsal aile)
Kurucuları, kurucudan kurucuya farklı olabilen $\vec{e}$ indis terimleri için $T\,\vec{p}\,\vec{e}$ döndüren bir `inductive T (p⃗ : P⃗) : (ı⃗ : I⃗) → Sort u` bildirimine **tümevarımsal aile** (inductive family) denir. $\vec{p}$ parametreleri her kurucuda ve her özyinelemeli argümanda aynıdır. $\vec{\imath}$ indisleri orada herhangi bir değer alabilir ve $T$ onların içinde yer almaz.
:::

::: lean def:indt-family
:::

Bir parametre bütün bildirim boyunca sabittir, bir indis ise kurucuların kurduğu şeyin parçasıdır: `Vec α n` içinde `α` bir parametre, `n` bir indistir. @def:indt-positive indislere zaten izin verir ve @def:indt-recursor tarifi iki yerde değişir. Motif indisleri de alır: $\mathrm{motive} : (\vec{\imath} : \vec{I}) \to T\,\vec{p}\,\vec{\imath} \to \mathrm{Sort}\,v$. Her durum ise kurucunun verdiği indislerle birlikte $\mathrm{motive}\,\vec{e}\,(c\,\vec{a})$ ile biter. `Vec` için `cons` durumu, hem programda hem de `#check @Vec.rec` çıktısında `(a : α) → {n : Nat} → (v : Vec α n) → motive n v → motive (n + 1) (Vec.cons a v)` biçimindedir. @fig:indt-families aileyi çiziyor.

::: figure fig:indt-families {fig=f7-indt-families width=1.0}
ℕ üzerinde bir tip ailesi olarak `Vec α n`. Her $n$ sayısının üstünde `Vec α n` tipi durur. `nil`, `Vec α 0` içine düşer ve `cons a` her tipi bir sonraki sayının üstündeki tipe götürür.
:::

`Vec` yanında bölüm iki aile daha kullanır. `Fin n`, `n`'den küçük sayıları tutar: `zero`, `Fin (n + 1)` içindedir ve `succ`, `Fin n`'i `Fin (n + 1)`'e götürür, böylece `Fin 0` boştur. Çift olma yüklemi `Ev n` bir önerme ailesidir: `Ev 0` için bir ispat ve `Ev n`'den `Ev (n + 2)`'ye bir adım vardır. Lean'in kendi `Vector` tipi diziler üzerinde bir yapıdır ve Mathlib'in `Even n` tanımı `∃ r, n = r + r` biçimindedir, bu yüzden bölüm kendi tiplerini bildirir:

```lean
inductive Vec (α : Type) : Nat → Type where
  | nil : Vec α 0
  | cons (a : α) {n : Nat} (v : Vec α n) : Vec α (n + 1)
def Vec.head {α : Type} {n : Nat} : Vec α (n + 1) → α
  | .cons a _ => a

inductive Fin' : Nat → Type where
  | zero {n : Nat} : Fin' (n + 1)
  | succ {n : Nat} (i : Fin' n) : Fin' (n + 1)
example : Fin' 0 → False := fun i => nomatch i

inductive Ev : Nat → Prop where
  | zero : Ev 0
  | add_two (n : Nat) (h : Ev n) : Ev (n + 2)
example : Ev 4 := .add_two 2 (.add_two 0 .zero)
theorem not_ev_one : ¬ Ev 1 := fun h => nomatch h
```

`Vec.head` fonksiyonunun `nil` için bir durumu yoktur, çünkü `nil` indisi `0`'dır ve argümanın indisi `n + 1`'dir. `nomatch` ile yapılan ispatlar da aynı biçimde çalışır: `Fin'` kurucularından hiçbiri 0 indisini vermez, `Ev` kurucularından hiçbiri de 1 indisini vermez. Her birinin arkasında, imkânsız indiste başarısız olan bir motifle özyineleyici vardır: `fun k _ => k ≠ 1` motifiyle `Ev.rec`, `zero` için $0 \ne 1$ ve `add_two n h` için $n + 2 \ne 1$ ister. `Ev`'in `Prop` içine giden özyineleyicisi, mantıktaki kural tümevarımıdır.

## Yapılar

Yapı, tek kurucusu olan ve özyinelemeli argümanı bulunmayan bir tümevarımsal tiptir. Argümanları alanlardır.

::: proposition prop:indt-projection (İzdüşümler) {lean="none: this library has only the case of two components, not the general number of components"}
`S` tipinin tek kurucusu $\mathrm{mk} : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to S$ olsun ve özyinelemeli argüman bulunmasın. $j = 1, \dots, m$ için sırayla şunu tanımlayın:
$$ \mathrm{proj}_j = \lambda s.\,S.\mathrm{rec}\,(\lambda a_1 \cdots a_m.\,a_j)\,s : (s : S) \to A_j[a_1 := \mathrm{proj}_1\,s, \dots, a_{j-1} := \mathrm{proj}_{j-1}\,s], $$
motif $\lambda s.\,A_j[a_i := \mathrm{proj}_i\,s]$ olsun. O zaman tanımın bir tipi vardır, $\mathrm{proj}_j\,(\mathrm{mk}\,\vec{a}) \to_\iota a_j$ olur ve her $s : S$ için $\mathrm{mk}\,(\mathrm{proj}_1\,s) \cdots (\mathrm{proj}_m\,s) = s$ olur.
:::

::: proof
$j$ üzerinde tümevarımla. $\lambda \vec{a}.\,a_j$ durumunun tipi $(\vec{a} : \vec{A}) \to A_j$'dir ve özyineleyici $(\vec{a} : \vec{A}) \to A_j[a_i := \mathrm{proj}_i\,(\mathrm{mk}\,\vec{a})]$ ister. $i < j$ için önceki adım $\mathrm{proj}_i\,(\mathrm{mk}\,\vec{a}) \to_\iota a_i$ verir, bu yüzden iki tip tanımsal olarak eşittir ve $\mathrm{proj}_j$ belirtilen tiptedir. Onun ι-adımı $S.\mathrm{rec}\,(\lambda \vec{a}.\,a_j)\,(\mathrm{mk}\,\vec{a}) \to (\lambda \vec{a}.\,a_j)\,\vec{a} \to_\beta a_j$ olur. Son iddia için, $\lambda s.\,\mathrm{mk}\,(\mathrm{proj}_1\,s) \cdots (\mathrm{proj}_m\,s) = s$ motifiyle önermeler içine giden özyineleyiciyi kullanın. $s = \mathrm{mk}\,\vec{a}$ noktasında sol taraf ι-adımlarıyla $\mathrm{mk}\,\vec{a}$ ifadesine indirgenir, bu yüzden bu durum yansıma ile $\mathrm{mk}\,\vec{a} = \mathrm{mk}\,\vec{a}$ eşitliğinin bir ispatıdır.
:::

F4'teki yapılar ([[structure-type|yapı tipleri]]) bu tiplerdir. Lean izdüşümleri ilkel yapar: `#print Point.x` çıktısı `fun self => self.1` gösterir ve çekirdek, yukarıdaki ι-adımının yaptığı gibi `(Point.mk x y).1` ifadesini `x`'e indirger. @prop:indt-projection önermesinin son iddiası Lean'de tanım gereği geçerlidir. Bu kurala yapılar için η denir:

```lean
structure Point where
  x : Nat
  y : Nat
example (p : Point) : Point.mk p.x p.y = p := rfl
```
