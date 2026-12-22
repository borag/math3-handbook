---
title: Lean'de ikililer, fonksiyonlar ve omega
source: content/F3-set-theory/02-relations-naturals/08-zrel-lean.md
source_hash: "828c985b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 1.8, aksiyomları Mathlib'in `ZFSet` tipi hakkındaki teoremler olarak gösterdi. Bu kısım, bu bölümdeki kurulumları orada gösterir: Kuratowski ikilisi, çarpım, fonksiyonlar kümesi ve von Neumann ordinalleri olarak doğal sayılar. Daha önce olduğu gibi, bu kısmı Lean çalıştırmadan da okuyabilirsiniz. Bütün kod listeleri Lean 4 ve Mathlib ile kontrol edilmiştir.

## İkililer ve çarpımlar

```lean
example (a b : ZFSet) : ZFSet.pair a b = {{a}, {a, b}} :=
  rfl

example (a b c d : ZFSet) : ZFSet.pair a b = ZFSet.pair c d ↔ a = c ∧ b = d :=
  ZFSet.pair_inj

example (A B z : ZFSet) : z ∈ ZFSet.prod A B ↔ ∃ a ∈ A, ∃ b ∈ B, z = ZFSet.pair a b :=
  ZFSet.mem_prod

example (A B : ZFSet) :
    ZFSet.prod A B = ZFSet.pairSep (fun _ _ => True) A B :=
  rfl
```

İlk satır, Mathlib'in ikilisinin @def:zrel-kuratowski-pair içindeki Kuratowski ikilisi olduğunu söyler. `rfl` ispatı, iki tarafın tanım gereği eşit olduğu, ispatlanacak bir şey kalmadığı anlamına gelir. İkinci satır, @thm:zrel-pair ile aynıdır. Üçüncü satır ise `ZFSet.prod A B` kümesinin elemanlarının, birinci koordinatı `A` içinde ve ikinci koordinatı `B` içinde olan ikililer olduğunu söyler, tıpkı @def:zrel-product içinde olduğu gibi.

Son satır, Mathlib'in çarpımı nasıl kurduğunu gösterir. `ZFSet.pairSep p A B` kümesi $\{(a, b) : a \in A, b \in B, p(a, b)\}$ kümesidir. Mathlib onu, $\mathcal{P}(\mathcal{P}(A \cup B))$ kümesi olan `ZFSet.powerset (ZFSet.powerset (A ∪ B))` kümesinden ayırma ile tanımlar. Bu, @prop:zrel-product-set ispatıdır. Çarpım, `p` özelliğinin her zaman sağlandığı durumdur.

## Fonksiyonlar

```lean
example (A B f : ZFSet) :
    f ∈ ZFSet.funs A B ↔ f ⊆ ZFSet.prod A B ∧ ∀ z ∈ A, ∃! w, ZFSet.pair z w ∈ f :=
  ZFSet.mem_funs

example (A B : ZFSet) : ZFSet.funs A B = ZFSet.sep (ZFSet.IsFunc A B) (ZFSet.powerset (ZFSet.prod A B)) :=
  rfl

example (B : ZFSet) : (∅ : ZFSet) ∈ ZFSet.funs ∅ B := by
  rw [ZFSet.mem_funs]
  constructor
  · intro z hz
    exact absurd hz (ZFSet.notMem_empty z)
  · intro z hz
    exact absurd hz (ZFSet.notMem_empty z)
```

`ZFSet.funs A B` kümesi $B^A$ kümesidir. İlk liste, elemanlarının, her `z ∈ A` için $(z, w) \in f$ koşulunu sağlayan tek bir `w` bulunan $A \times B$ alt kümeleri `f` olduğunu söyler. Bu, tanım kümesi ve değer kümesi adlandırılmış hâliyle @def:zrel-function içindeki tanımdır. Özellik `ZFSet.IsFunc A B f` ifadesidir. İkinci satır, @prop:zrel-functions-set ispatındaki gibi, `ZFSet.funs A B` kümesinin bu özellikle ayırma yoluyla $\mathcal{P}(A \times B)$ kümesinden ayrıldığını gösterir.

Üçüncü liste, @ex:zrel-small-exponents içindeki madde 2'dir: boş küme, $\emptyset$ kümesinden $B$ kümesine bir fonksiyondur. İspat kısa bir taktik ispatıdır. `rw` taktiği elemanlık ifadesinin yerine `IsFunc` özelliğini koyar, `constructor` ise onu iki parçaya ayırır. Her parça, $\emptyset$ kümesinin `z` elemanları hakkında bir önermedir ve `ZFSet.notMem_empty z` bu elemanların bulunmadığını söyler.

## Doğal sayılar

Mathlib'de Bölüm 3'ün incelediği ordinallerin `Ordinal` tipi ve her ordinali von Neumann kümesine gönderen `Ordinal.toZFSet` dönüşümü vardır. Doğal sayılar üzerinde Kısım 2.4'teki kümeleri verir.

```lean
example : Ordinal.toZFSet 0 = ∅ :=
  Ordinal.toZFSet_zero

example : Ordinal.toZFSet 1 = {∅} := by
  rw [show (1 : Ordinal) = 0 + 1 by simp, Ordinal.toZFSet_add_one, Ordinal.toZFSet_zero]
  rfl

example (o : Ordinal) : Ordinal.toZFSet (o + 1) = insert o.toZFSet o.toZFSet :=
  Ordinal.toZFSet_add_one o

example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b :=
  Ordinal.toZFSet_mem_toZFSet_iff

example : ZFSet.IsOrdinal (Ordinal.toZFSet 3) :=
  ZFSet.isOrdinal_toZFSet 3

example : (Ordinal.toZFSet 3).IsTransitive :=
  (ZFSet.isOrdinal_toZFSet 3).isTransitive
```

İlk üç satır doğal sayıların tanımıdır: $0 = \emptyset$, $1 = \{\emptyset\}$ ve $o + 1$'in kümesi `insert o o` kümesidir, yani $o \cup \{o\} = S(o)$. $1$ için ispat, $1$'i $0 + 1$ olarak yeniden yazar ve sonra kendinden önceki iki satırı kullanır. Dördüncü satır, bütün ordinaller için @prop:zrel-order-membership içindeki madde 1'dir: $a < b$ ancak ve ancak $a$'nın kümesi $b$'nin kümesinin bir elemanı ise.

Son iki satır, $3 = \{0, 1, 2\}$ kümesinin Mathlib'in `ZFSet.IsOrdinal` anlamında bir ordinal olduğunu ve bu yüzden @prop:zrel-nat-transitive içinde söylendiği gibi geçişken olduğunu söyler. Bölüm 3 ordinalleri tanımlar ve onun Lean kısmı `ZFSet.IsOrdinal` ifadesini tam olarak gösterir. Kısım 1.8'deki `ZFSet.omega` kümesi, bu doğal sayıların kümesi olan $\omega$ kümesidir.

::: check chk:zrel-lean
1. Şunu söyleyen Lean önermesini yazın: $(a, b) \in A \times B$ ancak ve ancak $a \in A$ ve $b \in B$ ise. Mathlib bunu `ZFSet.pair_mem_prod` olarak ispatlar.
2. `ZFSet.funs` tanımı, kuvvet kümesi dışında, Bölüm 1'in hangi aksiyomunu kullanır?
3. `Ordinal.toZFSet 2` neye eşittir? `∅` ve küme parantezleriyle yazın.
:::
